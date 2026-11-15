# 1flowbase logical architecture and crate layers

[中文](Architecture-CN)

Layering, crate ownership and source navigation were checked against **beta@`2cd98f7d614536d9c323fe5dafcf9b08472ea827`** on **2026-11-15**. Repository architecture documents and AGENTS files own the contracts; this Wiki is a reading guide. Historical acceptance retains its own candidate and scope.

Read by topic: [logical layers](#logical-layers) · [crate groups](#crate-groups) · [API dependencies](#api-crate-dependencies) · [stable contracts](#stable-contracts).

## Design principles

Prefer established algorithms, data structures and mathematical models, using existing PostgreSQL, Rust, Node.js and shared SDK capabilities. Do not infer business capacity from assumed client behavior or a development machine. Preserve functionality before reliability, performance and extensibility. Reducing a page's size must not remove access to subsequent pages.

The Host and shared SDK own generic message dispatch, child-process notifications, cancellation and lifecycle management. Plugins own their business/provider adaptation.

<a id="logical-layers"></a>

## Logical layers

The main business-call path is **ingress → invocation governance → business → execution/storage**. `api-server` composes these responsibilities. Solid arrows below show major calls and execution paths; the dotted arrow shows startup composition. This is a responsibility view, not a complete Cargo dependency graph or a requirement to traverse every box. Protocol and operational control endpoints retain their own classification.

```mermaid
flowchart TB
    U["Browser / API client / AI agent"]
    subgraph APIHOST["API Host process"]
        R["Startup and composition<br/>api-server"]
        A["1. Protocol adapters<br/>HTTP / MCP / WebMCP / SSE / WebSocket"]
        I["2. Canonical invocation<br/>Binding, frozen Plan, identity<br/>timeout, cancellation and finalization"]
        B["3. Business use cases<br/>authorization, state and transaction intent"]
        E["4. Runtime execution<br/>workflow / agent / model capabilities"]
        D["5. Data access<br/>Repository and Storage Ports"]
        H["Runtime Host<br/>workers, transport and lifecycle"]
        J["JavaScript execution<br/>isolated QuickJS calls"]
        A --> I --> B
        B --> E
        B --> D
        E --> D
        E --> H
        E --> J
    end
    S["PostgreSQL / ephemeral / object storage"]
    W["Managed plugin worker<br/>runtime-extension-sdk"]
    U --> A
    R -. constructs and injects .-> A
    R -. binds runtime Host .-> H
    D --> S
    H <-->|managed protocol| W
```

The API adapters and Host libraries are compiled into the same API Host executable. Managed workers may run as child processes owned by `runtime-extension-host`. SDK protocol participation does not imply that every worker uses the same implementation language.

<a id="crate-groups"></a>

## Crate responsibility groups

At this source snapshot, the Rust workspace contains **31 packages**. The groups below cover each package once; they classify ownership rather than deployment units.

| Group | Crates | Ownership |
| --- | --- | --- |
| Startup and composition | `api-server` | Creates state, binds implementations, publishes routes and registries, and owns startup/shutdown. |
| Protocol adapters and HTTP Host | `api-host-kernel`, `api-public-gateway`, `api-applications`, `api-console-settings`, `api-mcp`, `api-plugins-models`, `api-console-interaction` | Parses requests, extracts identity and parameters, projects responses, and shares Host state, middleware and contracts. |
| Invocation governance and authorization rules | `interface-runtime`, `access-control` | Owns invocation identity, frozen plans, cancellation/finalization, permission catalogs, roles and authorization rules. |
| Business use cases | `control-plane` | Business authorization, application policies, state transitions, transaction intent, audit and business events. |
| Execution | `orchestration-runtime`, `runtime-core`, `runtime-extension-host`, `sync-js-runtime` | Orchestrates workflows and agents, provides runtime capabilities, manages workers and executes isolated JavaScript calls. |
| Plugin declarations, artifacts and author integration | `plugin-framework`, `extension-package-runtime`, `runtime-extension-sdk` | Compiles contributions and extension graphs, parses/loads artifacts, and exposes typed Host protocol clients to plugin authors. |
| Domain and stable contracts | `domain`, `control-plane-contracts`, `extension-contracts`, `storage-durable` | Domain invariants, repository contracts, Host/Runtime wire protocols and database-independent durable contracts. |
| Storage implementations | `storage-durable-postgres`, `storage-ephemeral`, `storage-object` | PostgreSQL repositories, SQL and transaction implementations; short-lived session/cache/lease state; object storage. |
| Observability and runtime profiles | `observability`, `runtime-profile` | Logs, traces, metrics, runtime targets, environment snapshots and resource profiles. |
| Dedicated test support | `api-test-selection`, `control-plane-test-support`, `postgres-test-support`, `control-plane-postgres-tests` | Test partitioning, fixtures, isolated PostgreSQL setup and cross-layer acceptance; no production ownership. |

<a id="api-crate-dependencies"></a>

## API crate ownership and dependencies

The API layer consists of **one composition root plus seven libraries: six adapter domains and one shared HTTP Kernel**. In this diagram, arrows mean direct Cargo dependencies **among these eight packages**; lower-level libraries, third-party dependencies and test-support edges are omitted.

```mermaid
flowchart TB
    R["api-server"]
    subgraph DOMAINS["Six adapter domains"]
        P["api-public-gateway"]
        A["api-applications"]
        S["api-console-settings"]
        M["api-mcp"]
        G["api-plugins-models"]
        C["api-console-interaction"]
    end
    K["api-host-kernel"]
    R --> P
    R --> A
    R --> S
    R --> M
    R --> G
    R --> C
    R --> K
    P --> K
    A --> K
    S --> K
    M --> K
    G --> K
    C --> K
```

| Crate / path below `api/crates/api/` | Ownership |
| --- | --- |
| `api-public-gateway` / `public-gateway/` | Public application APIs, compatibility protocols, SSE/WebSocket and agent logs. |
| `api-applications` / `applications/` | Application management, orchestration, runs, debugging, archives and log exchange. |
| `api-console-settings` / `console-settings/` | Settings, backup/restore, i18n and data-model documentation. |
| `api-mcp` / `mcp/` | MCP management/protocols, OAuth, WebMCP and resource import. |
| `api-plugins-models` / `plugins-models/` | Plugins, model providers, models, data sources and managed services. |
| `api-console-interaction` / `console-interaction/` | Frontstage pages, identity/session, assistants, networking, communication/notifications, terminals, files and events. |
| `api-host-kernel` / `kernel/` | `ApiState`, HTTP errors/responses, configuration, authentication middleware, Host infrastructure, shared contracts and stable handles. |

```text
R = api-server
K = api-host-kernel
D = {the six adapter domains}

R -> K; R -> Di; Di -> K
Di -/-> Dj   (i != j)
K  -/-> R or Di
```

The domains have no Cargo edges to one another, and the HTTP Kernel does not depend on the root or domains. Domains, the HTTP Kernel and the root also directly depend on lower-level business/runtime/storage libraries. The API-only graph does not make `api-host-kernel` an exclusive gateway to those libraries. Declared optional and test-only dependencies remain separate from active production ownership.

<a id="stable-contracts"></a>

## Stable contracts and shared runtime ownership

The following arrows are **Cargo dependencies**, illustrating implementations depending on contracts. Runtime service calls go through injected implementations; call direction is distinct from source dependency direction.

```mermaid
flowchart LR
    B["control-plane"] --> C["control-plane-contracts"]
    P["storage-durable-postgres"] --> C
    C --> D["domain"]
    H["runtime-extension-host"] --> E["extension-contracts"]
    S["runtime-extension-sdk"] --> E
    I["interface-runtime"] --> D
```

- `api-host-kernel` owns HTTP Host state and shared boundaries; `interface-runtime` owns the protocol-independent invocation Kernel. The latter's internal production crate dependency is `domain`; the former can depend on approved business/runtime/storage libraries.
- `control-plane` owns business decisions; `orchestration-runtime` owns execution orchestration; `runtime-core` owns registry/model CRUD/Slot capability foundations and Backend Ports; `runtime-extension-host` owns worker communication and lifecycle.
- Production startup creates one shared `Arc<ApiState>` and binds one backend through `RuntimeBackendSlot`. Orchestration consumes narrow runtime ports projected from that backend. HTTP domains do not create independent Host or backend instances.
- Routes, Endpoint Catalog contributions, typed handlers and OpenAPI fragments are compiled in their domains. The root composes their outputs, preserving category order and collision precedence; crossing crate boundaries must not create a second routing inventory.

Source navigation: [workspace](https://github.com/taichuy/1flowbase/blob/2cd98f7d614536d9c323fe5dafcf9b08472ea827/api/Cargo.toml) · [crate owners](https://github.com/taichuy/1flowbase/blob/2cd98f7d614536d9c323fe5dafcf9b08472ea827/api/crates/AGENTS.md) · [API boundaries](https://github.com/taichuy/1flowbase/blob/2cd98f7d614536d9c323fe5dafcf9b08472ea827/api/crates/api/AGENTS.md) · [startup](https://github.com/taichuy/1flowbase/blob/2cd98f7d614536d9c323fe5dafcf9b08472ea827/api/apps/api-server/src/internal/startup_assembly.rs) · [ApiState](https://github.com/taichuy/1flowbase/blob/2cd98f7d614536d9c323fe5dafcf9b08472ea827/api/crates/api/kernel/src/contracts/app_state.rs).

## Requests and plugins

- [Request, plugin and event lifecycles](Event-Lifecycle)

- [Request and invocation lifecycle](Request-Architecture-and-Invocation-Lifecycle)
- [Plugin composition](Plugin-Composition-Architecture)
- [Plugin lifecycle contracts](https://github.com/taichuy/1flowbase/blob/4f227b292886cb21497488066fd0a01880a901a3/docs/architecture/plugin-lifecycle-contracts.en.md)
- [Managed data models](https://github.com/taichuy/1flowbase/blob/2cd98f7d614536d9c323fe5dafcf9b08472ea827/docs/architecture/plugin-managed-data-model.md)

Protocol adapters consume compiled registries, bindings and authorization projections. Calls freeze identity instead of assembling routes dynamically. UI visibility is not authorization.

HostExtensions are trusted startup extensions. RuntimeExtension and CapabilityPlugin contributions use managed transports and supported contracts. Managed subscribers support Invocation / WorkspaceAssignment scopes with exact event contract/version and contribution grants; User scope is not open and authentication factories remain trusted Host responsibilities.

Governance history uses keyset continuation, preserving `deliveries` and `deliveries_truncated` and adding `next_cursor`. The default 256 candidates is a page size, not a history limit. Continue even after a filtered empty page if a cursor remains. Cursors bind installation/workspace and grant no authority.

Current workspace snapshots, retained snapshots, frozen references and retirement markers no longer reject work at arbitrary 256/4096 counts. Closing, reference draining, explicit retirement and durable-backlog checks remain. Markers prevent shared-generation resurrection and remain until Host shutdown; they are not evicted by count. This is not a constant-memory guarantee. Other execution-lane concurrency, frame protections and shutdown budgets remain separate controls and were not comprehensively redesigned here.

## Runtime and recovery

- [Runtime Backend and its six Ports](https://github.com/taichuy/1flowbase/blob/2cd98f7d614536d9c323fe5dafcf9b08472ea827/docs/architecture/runtime-extension-backend-evolution.en.md) (Chinese)
- [AI Gateway observation](https://github.com/taichuy/1flowbase/blob/2cd98f7d614536d9c323fe5dafcf9b08472ea827/docs/architecture/ai-gateway-observation.en.md) (Chinese)
- [Hot replay and cold recovery](https://github.com/taichuy/1flowbase/blob/2cd98f7d614536d9c323fe5dafcf9b08472ea827/docs/architecture/runtime-replay/README.en.md)

The sole composition root, `api-server`, owns an in-process Host. Business code uses stable Ports; Host/SDK own worker correlation, backpressure, cancellation and exit. Gateway protocol mapping, AI Native execution and provider adaptation remain separate.

Required facts must commit before the matching generation terminal and reclamation proof. A background flush timer is not a commit barrier. Cold recovery reads existing durable facts without repeating completed tools or making each plugin implement Host logging and recovery infrastructure.

## Data and consumers

- [PostgreSQL trees and cursor pagination](Ordered-Tree-Tables)
- [MCP return controls](https://github.com/taichuy/1flowbase/blob/2cd98f7d614536d9c323fe5dafcf9b08472ea827/docs/architecture/mcp/return-controls.md) (Chinese)
- [Orchestration diagnostics](https://github.com/taichuy/1flowbase/blob/2cd98f7d614536d9c323fe5dafcf9b08472ea827/docs/architecture/orchestration/validation-diagnostics.en.md)
- [Schema UI layering](Schema-UI-Layering-CN) (Chinese)

The backend owns data, permissions and state. Frontends consume canonical DTO field names without output compatibility layers. PostgreSQL handles transactions and relational queries; pagination and on-demand details preserve complete access. Outbox claiming and fencing retain their transaction owner rather than relying on a new message broker to establish correctness.

## Evidence and maintenance

The [repository index](https://github.com/taichuy/1flowbase/blob/2cd98f7d614536d9c323fe5dafcf9b08472ea827/docs/architecture/README.md) contains current topics. [Archives](https://github.com/taichuy/1flowbase/tree/dev/docs/architecture/archive) preserve historical scope, commands and candidate evidence. Research is not an implementation claim. Documentation publication is separate from deployment; #2325 records the frozen candidate and centralized QA.

Historical #2325 acceptance: [CI 38019783631](https://github.com/taichuy/1flowbase/actions/runs/38019783631): 73 Rust tests and 8 Node tests passed. This evidence covers the finite #2325 matrix, not full-repository or production-deployment acceptance.

## Documentation maintenance

The [repository index](https://github.com/taichuy/1flowbase/blob/2cd98f7d614536d9c323fe5dafcf9b08472ea827/docs/architecture/README.md) separates current contracts, research and historical evidence. Phase permissions belong to lifecycle contracts; diagnostic capture belongs to AI Gateway evidence. Research adoption notes and the #2228 evidence index retain their historical scope. This documentation update does not claim a new product test run.
