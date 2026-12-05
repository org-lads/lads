# Architecture — LADS: Libre Agentic Development Software

Dec 4, 2026 · @Xavier

## Vision and principles

LADS (Libre Agentic Development Software) is a 100% MIT-licensed orchestration platform for coding agents, where the spec is the central object: a ticket carries a specification, agents execute it in isolated sandboxes, and every action is traced. It runs on a workstation via Docker and scales out on Kubernetes without code changes.

- **Fully MIT**: SSO, audit, RBAC and integrations are part of the core, not of an enterprise edition. This is the difference from OpenHands, Coder or Archestra.
- **Small core, everything else in modules**: the core knows nothing about GitHub, Jira or Claude Code. It exposes interfaces that modules implement.
- **The spec is the source of truth**: ticket → spec → plan → tasks → code → PR, with a traceable link at each step.
- **Agnostic**: git forge (GitHub, GitLab, Bitbucket, Gitea), agent (Claude Code, Codex, OpenCode, in-house agent), model (API or self-hosted).
- **Zero trust toward the agent**: it never holds the LLM or forge secrets, has no network access by default, and every write goes through a PR.
- **Same code, two topologies**: a single process with SQLite for local use, separate services with Postgres and a message queue on K8s.
- **A single language**: TypeScript from the core to the UI, SDK and Kubernetes integration included.

## Overview

Four layers: interfaces, core, modules and execution. Agents never directly touch secrets or external services: everything goes through the egress proxy.

```mermaid
flowchart TB
  subgraph IF["Interfaces"]
    direction LR
    UI["Web UI"]
    CLI["CLI"]
    EXT["Third-party integrations"]
  end

  API["Public API<br/>REST + OpenAPI · SSE / WebSocket"]

  subgraph CORE["Core"]
    direction LR
    ID["Identity and SSO"]
    AUTHZ["Authorization"]
    AUDIT["Audit"]
    BUS["Event bus"]
    RUNS["Run engine"]
    SEC["Secrets"]
  end

  subgraph MOD["Base modules"]
    direction LR
    SPECS["Specs & tickets<br/>SpecStore · TrackerProvider"]
    WS["Code workspace<br/>WorkspaceProvider"]
    SCM["Git forges<br/>ScmProvider"]
    PLAN["Planner<br/>Planner"]
    AGT["Agent adapters<br/>AgentAdapter"]
    LLM["LLM gateway<br/>ModelProvider"]
    OBS["Observability<br/>Exporter"]
  end

  subgraph EXE["Execution"]
    direction LR
    SB["Ephemeral sandboxes<br/>container · gVisor · Kata"]
    PX["Egress proxy<br/>credential injection"]
  end

  EXTS["External services<br/>forges · trackers · LLM providers"]

  IF --> API --> CORE
  CORE <--> MOD
  CORE --> EXE
  SB --> PX --> EXTS

  classDef focus fill:#ffe6b3,stroke:#d48a00,stroke-width:2px
  class SPECS focus
```

The Specs & tickets module (highlighted) is the functional heart of the product; the others are replaceable building blocks behind the core's interfaces.

## The core

The core does only six things, and every module goes through it to do them. It must stay small, stable and strictly versioned (semver on its interfaces).

| Service | Role | Proposed choice |
| --- | --- | --- |
| Identity and SSO | OIDC and SAML login, SCIM provisioning, service accounts for agents | Native OIDC + SAML via Dex or Keycloak as an option |
| Authorization | RBAC per organization, project and module; fine-grained policies (who can run which agent on which repository) | RBAC model + policy engine (OPA/Cedar) |
| Audit | Append-only log of every mutation and every agent action (tool called, file modified, command), with the human identity that triggered it | Hash-chained table + SIEM export (OTLP, syslog, S3) |
| Event bus | All modules communicate through typed events (`ticket.ready`, `run.finished`, `pr.merged`) | Locally: in-process; on K8s: NATS JetStream |
| Run engine | Lifecycle of each run and rules no module can bypass (see below); durable execution: crash recovery, timeouts, retries, human approvals | Temporal or Restate; Postgres table for the MVP |
| Secrets | Encrypted vault (AES-256-GCM), on-the-fly injection on the proxy side, never in the sandbox | Native + Vault, AWS/GCP Secret Manager connectors |

On top sits a single **public API** (REST + OpenAPI, plus an SSE or WebSocket stream for real time) serving the UI, the CLI and third-party integrations. Nothing bypasses the API: that is what makes the audit reliable.

### The run engine

The run lifecycle lives in the core because its rules are product and security guarantees: a third-party module must not be able to bypass them. The engine, however, contains no strategy: splitting a spec into tasks and choosing agents are delegated to the Planner module, through the `Planner` interface.

For each spec, the engine always runs the same steps:

1. **Entry check**: via `SpecStore`, it checks that the spec is `validated`, that it is not flagged as drifted, and that all its dependencies (`depends_on`) are `implemented`. Otherwise, it refuses to start.
2. **Plan**: it asks the Planner for the task breakdown, the agent for each task and their order (parallel or sequential).
3. **Branch**: via `ScmProvider`, it creates the working branch and commits the spec to it, under the service account, before any agent action.
4. **Execution**: it launches each task in its sandbox via `AgentAdapter`, enforcing quotas and token budget.
5. **Steps and checks**: it runs the registered `WorkflowStep`s and hooks (`pre-run`, `pre-merge`…), as well as human approvals.
6. **PR**: it has `ScmProvider` open the code PR.

The run engine is the only source of truth for a run's state. Docker or Kubernetes are only executors: no run state is stored anywhere else (no Kubernetes custom resource).

Spec state remains owned by the Specs & tickets module, which the core queries through the `SpecStore` interface. It is distinct from `TrackerProvider`, which is reserved for synchronization with external trackers (Jira, Linear, forge issues).

## Base modules

Seven modules shipped out of the box, each replaceable by a third-party implementation that honors the same interface.

| Module | What it does | Implemented interface |
| --- | --- | --- |
| **Specs & tickets** | Epics, tickets, Markdown spec editor (drafts in the database, final versions in the repository; mandatory frontmatter, free-form body with optional templates, EARS for example), Confluence-style knowledge pages, ticket ↔ spec ↔ PR links | `SpecStore`, `TrackerProvider` |
| **Code workspace** | Clone, file tree, file reading and editing, diff, search (ripgrep + symbol index via LSP/tree-sitter), terminal; usable by a human in the UI as well as by an agent | `WorkspaceProvider` |
| **Git forges** | GitHub, GitLab, Bitbucket Cloud and Data Center, Gitea: app/OAuth auth, webhooks, branches, PR/MR, CI statuses, review comments | `ScmProvider` |
| **Planner** | Splits a spec into tasks, chooses the agent for each task, decides the order (parallel or sequential); launches nothing itself: it returns a plan to the core's run engine | `Planner` |
| **Agent adapters** | Drive Claude Code, Codex, OpenCode, Gemini CLI or an in-house agent through a common protocol (ACP or equivalent) | `AgentAdapter` |
| **LLM gateway** | Single access point to models: keys kept server-side, quotas, per-project budget, call log | `ModelProvider` |
| **Observability** | OpenTelemetry traces of runs, token costs, merge rate, dashboards | `Exporter` |

The Specs & tickets module is the most differentiating: it can run standalone (internal tracker) or sync bidirectionally with Jira, Linear, GitLab Issues or GitHub Issues through `TrackerProvider` connectors.

### Spec lifecycle: validated in LADS, committed with its implementation

The spec is validated in the Specs & tickets module, and only enters the repository when its implementation starts, in the same branch as the code.

1. **Draft (`draft`)**: the spec lives in the Specs & tickets module's database. The UI editor saves it to the database, with its history and comments. Nothing is written to the repository.
2. **Optional draft sync**: a per-project option publishes draft specs to the associated forge's ticketing system (GitHub Issues, GitLab Issues…), through its `TrackerProvider` connector. The sync is one-way, from LADS to the forge: LADS remains the owner of the content, and nothing is re-imported from the issue.
3. **Validation (`validated`)**: an explicit human action in the module, restricted to authorized roles. It is blocked as long as the frontmatter is invalid, unresolved comments remain, a declared dependency does not exist, or the dependencies form a cycle. This is the first checkpoint of the flow, and the only validation of the spec: no spec PR is opened. After validation, the spec no longer changes.
4. **Implementation start (`in_progress`)**: only possible once every spec listed in `depends_on` is implemented. The core's run engine creates the working branch and first commits the spec to it (for example `specs/<id>.md`), under the service account and before any agent action. The agent thus finds it in its workspace, and the spec reaches the main branch with the code PR.
5. **Implemented (`implemented`)**: the code PR is merged, the spec is now in the main branch. It also stays in the database on the editor side, with the path and commit of its version in the repository. If the PR is closed without merging, the spec goes back to `validated` and can be relaunched.
6. **Consistency check**: a scheduled job (cron) in the module regularly checks that each implemented spec in the database is identical to its version in the repository's main branch. No webhook: the cron alone is enough. On a mismatch, nothing is overwritten automatically: the spec is flagged as drifted in the UI, a `spec.drifted` event is emitted (and audited), and new runs on this spec or its dependents are blocked until a human chooses which version to keep.
7. **Evolution**: a validated spec no longer changes. Evolving a feature means writing a new spec that replaces the old one (`supersedes: <id>`), as with ADRs; it follows the same lifecycle. The decision history stays readable in the repository.

The tracking status (`in_progress`, `implemented`, `superseded`) lives only in the database: the committed file keeps `status: validated`, which avoids modifying the spec in the repository at every step.

### Dependencies between specs

A spec declares the specs that must be implemented before it (`depends_on`). The module builds the project's dependency graph:

- **At validation**: each dependency must exist, and the graph must not contain a cycle.
- **At start**: the run engine refuses to launch the implementation of a spec as long as one of its dependencies is not `implemented`. Specs with no dependency between them can be implemented in parallel.
- **In the UI**: the graph is visible, with blocked specs and what blocks them.
- **Same repository only**: a spec can only depend on specs from the same repository. Cross-repository dependencies are not supported; validation rejects them.
- **Superseded dependency**: if a dependency X is superseded by X′ (`supersedes`), the dependency remains satisfied by X's implementation; it is not automatically carried over to X′. The spec-writing agent decides case by case whether to depend on X′ and adds it if needed.

### Spec format

Only the YAML frontmatter is mandatory; it is validated on save and on validation. The body is free-form Markdown: the module offers templates (EARS, acceptance criteria…) without imposing any.

```markdown
---
id: SPEC-042             # format customizable per project
title: CSV export of runs
status: validated        # draft | validated (tracking beyond that lives in the database)
ticket: LADS-118
depends_on: [SPEC-031, SPEC-038]   # mandatory, empty list if none
supersedes: SPEC-017     # optional
---

(free-form body)
```

Identifiers are customizable: the spec `id` format is configured per project, and any internal identifiers (requirements, criteria) are up to the team, with no platform enforcement.

This split gives:

- **For the implementation agent**: the spec is in the workspace from the branch's first commit, with no extra API call; the specs it depends on are already in the main branch.
- **For the repository**: only specs that are actually implemented enter it, together with the code that realizes them, in the same PR.
- **For traceability**: from a line of code to the spec via git (commit → PR → spec), down to the requirement when the team uses identifiers, and from the ticket to the drafting history in the database.
- **For the editor**: all specs, whatever their status, remain viewable in the UI without reading the repository.

## Module system

A module = a declarative manifest + code implementing one or more core interfaces. It only requests the permissions it declares, and the core denies everything else.

```yaml
# module.yaml
id: acme/tracker-jira
version: 1.2.0
core: ">=1.0 <2.0"
runtime: grpc            # in-process | grpc | wasm
implements:
  - TrackerProvider@v1
permissions:
  events: [subscribe: "ticket.*", publish: "ticket.synced"]
  secrets: [jira_api_token]
  network: ["*.atlassian.net"]
config_schema: ./config.schema.json
ui:
  panels: [./ui/ticket-sidebar.js]
migrations: ./migrations/
```

Three execution modes, from most integrated to most isolated:

1. **In-process (TypeScript)**: reserved for built-in modules, packages loaded by the core at startup.
2. **Separate gRPC process**: the default mode for third-party modules, in any language. The core embeds a module host inspired by go-plugin (HashiCorp): it launches the process, negotiates the interface version and monitors its health. On K8s, each module becomes a Deployment declared in the Helm chart.
3. **WebAssembly (Extism)**: for small untrusted extensions (rules, transformations, hooks), in a sandbox without network access.

Proposed extension points:

- **Providers**: implementations of core interfaces (specs, planner, forge, tracker, agent, model, secrets, storage).
- **Workflow steps**: new steps pluggable into a pipeline (security scan, review by a second agent, doc generation).
- **Hooks**: reactions to events, with the right to block an action (`pre-merge`, `pre-run`).
- **UI panels**: web components loaded into defined slots of the interface.
- **MCP tools**: each module can expose tools to agents through an MCP server filtered by the gateway.

Modules are published as signed OCI images (cosign), which also serves as the distribution registry.

## Agent sandboxing

Each run executes in its own ephemeral sandbox, destroyed at the end, and only sees the repository it works on. The isolation level is chosen per project according to risk.

| Level | Technology | Use |
| --- | --- | --- |
| Standard | Container + seccomp + non-root user + read-only filesystem outside the workspace | Local, trusted internal repositories |
| Hardened | gVisor (runsc) | Default on K8s |
| Strong | Kata Containers or Firecracker microVM | Multi-tenant, external code, untrusted agents |

Rules applied at every level:

- **No secrets in the sandbox**: LLM and forge calls go through an egress proxy that injects credentials. The agent only sees a short-lived token scoped to this run.
- **Network closed by default**: egress only to the proxy, with a per-project allowlist (npm, PyPI, Maven registries…). NetworkPolicies on K8s.
- **No direct push**: the agent commits to a dedicated branch; only the Forges module opens the PR, under a service account.
- **Quotas**: CPU, memory, disk, maximum duration and token budget per run; exceeding them = clean stop and an audit event.
- **Full traceability**: every executed command and every tool call is recorded in the audit log, tied to the person who launched the run.
- **Signed base images**: environments defined by devcontainer.json, built and scanned by the platform.

Locally, gVisor also works with Docker Engine on Linux; on macOS and Windows, the Standard level remains the default.

## End-to-end spec-driven flow

No agent touches the code before a human has validated the spec. After that, three checks guard the loop: spec validation in the Specs & tickets module, CI, and human review of the code PR.

```mermaid
flowchart TB
  T["Ticket"] --> D["Draft spec<br/>draft, in database"]
  D --> V{{"① Human spec validation"}}
  V -->|validated| G["Run engine:<br/>dependencies implemented, no drift"]
  G --> B["Working branch<br/>+ spec commit"]
  B --> P["Planner:<br/>tasks and agents"]
  P --> R["Agent runs in sandbox"]
  R --> PR["Code PR<br/>service account"]
  PR --> CI{{"② CI"}}
  CI --> H{{"③ Human PR review"}}
  H -->|merge| I["Spec implemented<br/>in main branch"]
  H -.->|PR closed without merge:<br/>back to validated| G

  classDef check fill:#ffe6b3,stroke:#d48a00,stroke-width:2px
  class V,CI,H check
```

Each object keeps its links: from a ticket, you can find its spec, its runs (with their audit log) and its PR; from a merged line of code, you can trace back to the spec that motivated it.

## Deployment

The same code deploys in two topologies: a single container to get started with one command, separate services to scale up.

|  | Local (Docker Engine) | Scale (Kubernetes) |
| --- | --- | --- |
| Installation | `docker compose up` | Helm chart |
| Processes | One "all-in-one" Node process (API, workers, UI) | API, workers, scheduler, LLM gateway, modules: separate Deployments |
| Database | SQLite or Postgres in a container | Managed Postgres or CloudNativePG |
| Event bus | In-memory | NATS JetStream |
| Sandboxes | Sibling containers via the Docker socket (or Sysbox / gVisor) | One pod per run, created by workers via the Kubernetes API, gVisor or Kata RuntimeClass |
| Storage | Local volume | S3-compatible bucket (artifacts, logs, snapshots) |
| SSO | Local user or OIDC | OIDC / SAML + SCIM |
| Scaling | Vertical | Worker autoscaling based on the queue (KEDA) |

No operator or custom resources (CRDs): workers directly create each run's pod and its NetworkPolicy via the Kubernetes API, and third-party modules are Deployments declared in the Helm chart. The run engine thus remains the only source of truth for run state, with no duplicate state in etcd.

A pool of pre-warmed sandboxes cuts run startup to a few seconds. It can rely on agent-sandbox (a `kubernetes-sigs` project, Apache 2.0, designed for agent sandboxes and their pre-warmed pools) if its evaluation is conclusive, or on a pod pool maintained by the scheduler.

To plan from the start: an air-gap-compatible chart (mirrored images, self-hosted models via vLLM or Ollama), and a namespace-based multi-tenant mode.

## Recommended tech stack

TypeScript everywhere, on Node.js LTS: a single language for the core, the UI, the SDKs and the Kubernetes integration. Three reasons:

- **The agent ecosystem is in TypeScript**: reference MCP SDK, ACP, Claude Agent SDK, OpenCode. LADS drives these agents, so it may as well speak their language.
- **End-to-end shared types**: the same schema (a spec's frontmatter, for example) serves the editor, the API and the generated OpenAPI.
- **The largest contributor pool**, with no second toolchain to maintain.

The core's workload is mostly network waiting (API, forges, LLMs), which suits Node's model. Heavy processing runs in external binaries (ripgrep) or worker threads (tree-sitter indexing).

| Layer | Choice | Why |
| --- | --- | --- |
| Core, API, workers | TypeScript on Node.js LTS | A single language, distributed as a Docker image |
| Web UI | TypeScript + React, Monaco editor | Monaco for the Code module, rich Markdown editor (Tiptap) for specs |
| Contracts | Zod for the API and frontmatter, protobuf for module interfaces | OpenAPI generated from Zod schemas |
| Module host | gRPC (Connect-RPC) + in-house host inspired by go-plugin | Launch, handshake, interface version, health |
| Module SDKs | TypeScript, Python, Go | Generated from the interfaces' protobuf files; only the TypeScript SDK supports in-process mode |
| WASM extensions | Extism (JS SDK) | Network-less sandbox for untrusted extensions |
| Kubernetes | `@kubernetes/client-node` | Sandbox pods created directly by workers, no operator |
| Database | Postgres (SQLite locally) | Migrations with Atlas, queries with Kysely or Drizzle |
| Durable workflows | Temporal or Restate | First-class TypeScript SDK; crash recovery, long human approvals |
| Bus | NATS JetStream (nats.js client) | Lightweight; locally, in-memory in-process bus |
| Authentication | Native OIDC (openid-client), SAML via Dex | Dex is Apache 2.0, MIT-compatible |
| Policies | Cedar (WASM package) or OPA (sidecar) | Access rules versioned as code |
| Observability | OpenTelemetry (JS SDK) | Export to Prometheus, Grafana, Langfuse |

License caveat: every dependency must be MIT-compatible (MIT, Apache 2.0, BSD). AGPL, SSPL or BSL components (Coder, Redis 7.4 and later, Terraform) must be excluded from the core; Temporal Server, NATS and Dex are compatible. An automated CI check (license-checker) enforces this from the first commit.

Supply-chain caveat: a "zero trust" project cannot import from npm without rules. In the core: few direct dependencies, pnpm with a frozen lockfile and install scripts disabled, verified npm provenance, automated auditing in CI and reviewed updates.

## Roadmap and open questions

The MVP must prove the full ticket → spec → PR loop on a single forge before expanding.

1. **MVP**: core (OIDC, simple RBAC, audit), internal tracker with Markdown specs (validated in the database, committed when implementation starts), spec dependencies, Code module with read and diff, GitHub, a Claude Code adapter and an OpenCode adapter, container sandbox, Docker Compose.
2. **v0.5**: GitLab and Bitbucket, gVisor, Helm chart, LLM gateway with budgets, published gRPC SDK, first third-party module (Jira sync).
3. **v1.0**: SAML + SCIM, pre-warmed sandbox pools on K8s, Kata/Firecracker, SIEM export, multi-tenancy, signed module registry, code editing in the UI.
4. **After v1**: import into the Specs & tickets module, to sync and rebuild specs from forge issues or from specs already present in a repository.

All initial open questions are settled. Still to evaluate: agent-sandbox's maturity for pre-warmed pools on K8s.

Decisions made:

- **Governance**: LADS remains a free, collaborative project, with no backing company and no managed offering. Funding relies on donations.
- **Name**: LADS, for *Libre Agentic Development Software*, the repository name.
- **Specs**: written and validated in the Specs & tickets module (drafts in the database, optional one-way LADS → forge sync). Validation happens only in LADS, with no spec PR. The spec is committed to the repository when its implementation starts, as the first commit of the working branch, and reaches the main branch with the code PR. It also stays in the database, and a cron checks that they match (on mismatch: spec flagged as drifted, runs blocked, human arbitration). A validated spec no longer changes: any evolution goes through a new spec (`supersedes`).
- **Dependencies**: `depends_on` is mandatory in the frontmatter; a spec only starts once its dependencies are implemented. Dependencies are limited to the same repository; a superseded dependency remains satisfied, and the spec-writing agent decides whether to depend on the new version.
- **Orchestration**: the run lifecycle lives in the core (run engine), with its non-bypassable rules (dependencies, spec committed first, service account, quotas, mandatory PR). Strategy (task breakdown, agent choice) remains a replaceable module: the Planner, which implements `Planner`. The core reads spec state through the `SpecStore` interface, distinct from `TrackerProvider`.
- **Kubernetes**: no operator or CRDs. The run engine is the only source of truth for run state; Kubernetes is only an executor.
- **Agents**: no in-house agent; LADS only drives existing agents via `AgentAdapter` (OpenCode covers self-hosted models).
- **Spec format**: only the frontmatter (`id`, `title`, `status`, `ticket`, `depends_on`, and optionally `supersedes`) is mandatory; free-form Markdown body with optional templates; identifiers customizable per project.
