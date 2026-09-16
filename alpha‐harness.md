# Alpha Harness Backend Architecture

This document describes the current backend as a local-first FastAPI application. The backend owns BRAIN credentials and platform communication; the frontend communicates with it through HTTP and one multiplexed WebSocket.

## Runtime Architecture

<!-- mermaid-checked: no \n, no em-dash/en-dash, no {} in labels, subgraphs are id["label"], arrows are -->|"label"|, all subgraphs closed by end, ids unique -->
```mermaid
flowchart TD
    subgraph ClientLayer["Client Layer"]
        Browser["React frontend"]
    end
    subgraph ApiLayer["API Layer"]
        FastAPI["FastAPI application"]
        Rest["REST routers"]
        Socket["WebSocket router"]
        Errors["Exception mapping"]
    end
    subgraph DomainLayer["Domain Layer"]
        State["AppState composition root"]
        Engine["Simulation engine"]
        Labs["Research labs"]
        Vault["Alpha vault"]
        Plans["Planning and optimization"]
        Llm["LLM services"]
    end
    subgraph DataLayer["Data Layer"]
        SQLite[("SQLite operational state")]
        DuckDB[("DuckDB catalog and alpha data")]
        Key["AES key file"]
    end
    subgraph ExternalLayer["External Services"]
        Brain["WorldQuant BRAIN API"]
        Models["Configured LLM providers"]
    end

    Browser -->|"HTTP commands and queries"| FastAPI
    Browser -->|"live telemetry"| Socket
    FastAPI -->|"routes requests"| Rest
    Rest -->|"resolves shared state"| State
    Socket -->|"subscribes to Hub"| State
    Rest -->|"maps typed failures"| Errors
    State -->|"coordinates"| Engine
    State -->|"coordinates"| Labs
    State -->|"coordinates"| Vault
    State -->|"coordinates"| Plans
    State -->|"coordinates"| Llm
    Engine -->|"simulation records"| SQLite
    Engine -->|"submit and poll"| Brain
    Vault -->|"alpha metadata and PnL"| DuckDB
    Labs -->|"read catalog and alpha data"| DuckDB
    Plans -->|"read and queue work"| SQLite
    Llm -->|"sealed keys and usage"| SQLite
    Llm -->|"text generation"| Models
    State -->|"encrypted secrets"| Key
    State -->|"catalog sync"| Brain
```

### Technology Stack Summary

| Layer | Technology | Version | Purpose |
|---|---|---|---|
| API | FastAPI | `>=0.141.1` | HTTP and WebSocket application surface |
| Runtime | Python | `>=3.14` | Async application runtime |
| Validation | Pydantic | `>=2.13.5` | Request, response, and BRAIN schema validation |
| HTTP client | HTTPX | `>=0.28.1` | Async communication with BRAIN and model providers |
| Operational persistence | SQLAlchemy async with SQLite | `>=2.0.52`, `aiosqlite>=0.22.1` | Credentials, sessions, simulations, templates, studies, and quotas |
| Analytical persistence | DuckDB | `>=1.5.5` | Data-field catalog, alpha metadata, and daily PnL |
| Analytical interchange | PyArrow | `>=25.0.1` | Batched DuckDB writes |
| Secret encryption | Cryptography AES-GCM | `>=50.0.1` | Encrypts credentials and API keys before storage |
| Logging | Structlog | `>=26.1.0` | Structured application logs |
| Tests | Pytest and AnyIO | `pytest>=9.1.1`, `anyio>=4.15.1` | Async unit and integration tests |

### Data Storage And External Services

SQLite stores transactional operational state that must survive restarts, including simulation lifecycle records and encrypted credentials. DuckDB stores the large, re-fetchable catalog and alpha datasets, including one `alpha` row per alpha and many `alpha_pnl` rows per alpha. The encryption key is a separate file under the configured data directory. The WorldQuant BRAIN API is the source for authentication, catalog data, simulations, alpha metadata, checks, and returns. LLM providers are accessed through the LLM service and its configured provider registry.

### Key Architectural Decisions

- `AppState` is the composition root: long-lived resources are created once and injected into routers and domain services through FastAPI dependencies.
- REST is used for commands and queries; the `Hub` sends simulation, sync, study, session, and task updates over one server-to-client WebSocket.
- The simulation engine writes durable state before external requests, while background trackers reconcile in-flight work after restart.
- BRAIN-specific failures are typed in the brain layer and translated to stable HTTP error envelopes in `api/deps.py`.

## Component Relationships

<!-- mermaid-checked: no \n, no em-dash/en-dash, no {} in labels, subgraphs are id["label"], arrows are -->|"label"|, all subgraphs closed by end, ids unique -->
```mermaid
flowchart LR
    subgraph Presentation["Presentation"]
        cMain["main.py"]
        cRouters["api routers"]
        cDeps["api deps"]
        cWs["api ws"]
    end
    subgraph Coordination["Coordination"]
        cState["state.py"]
        cTasks["TaskRegistry"]
        cHub["realtime Hub"]
    end
    subgraph Platform["Platform Boundary"]
        cClient["BrainClient"]
        cEndpoints["BrainEndpoints"]
        cAuth["AuthService"]
    end
    subgraph Research["Research Services"]
        cEngine["BatchEngine"]
        cTracker["SimulationTracker"]
        cCatalog["CatalogQueries and Sync"]
        cVault["AlphaVault and Backfill"]
        cLabs["Lab services"]
        cPlanning["Planning and Optimizer"]
        cLlm["LLM and Chat"]
    end
    subgraph Persistence["Persistence"]
        cSqlite["db sqlite and models"]
        cDuck["db duck Catalog"]
        cSecurity["security Vault"]
    end

    cMain -->|"creates and mounts"| cRouters
    cMain -->|"starts lifespan"| cState
    cRouters -->|"depends on"| cDeps
    cDeps -->|"gets"| cState
    cWs -->|"reads and broadcasts"| cHub
    cState -->|"owns"| cTasks
    cState -->|"owns"| cHub
    cState -->|"wires"| cAuth
    cState -->|"wires"| cEngine
    cState -->|"wires"| cCatalog
    cState -->|"wires"| cVault
    cState -->|"wires"| cLabs
    cState -->|"wires"| cPlanning
    cState -->|"wires"| cLlm
    cAuth -->|"uses"| cEndpoints
    cEndpoints -->|"calls"| cClient
    cEngine -->|"submits and tracks"| cTracker
    cTracker -->|"uses"| cEndpoints
    cEngine -->|"persists lifecycle"| cSqlite
    cTracker -->|"persists lifecycle"| cSqlite
    cCatalog -->|"reads and writes"| cDuck
    cVault -->|"stores alpha data"| cDuck
    cLabs -->|"uses"| cCatalog
    cLabs -->|"uses"| cVault
    cPlanning -->|"queues and reads"| cSqlite
    cPlanning -->|"uses"| cLabs
    cLlm -->|"stores usage and keys"| cSqlite
    cSecurity -->|"seals secrets"| cSqlite
    cTasks -.->|"change events"| cHub
    cTracker -.->|"simulation events"| cHub
    cCatalog -.->|"sync events"| cHub
```

### Component Inventory

| Component | Layer | Type | Responsibility |
|---|---|---|---|
| `main.py` | Presentation | FastAPI factory | Creates the app, middleware, exception handlers, routers, and lifespan. |
| `api/*` | Presentation | Routers | Expose authentication, simulations, catalog, alphas, labs, plans, templates, LLM, tasks, and WebSocket endpoints. |
| `api/deps.py` | Presentation | Dependency and error adapter | Resolves `AppState` and converts typed domain errors into stable HTTP responses. |
| `state.py` | Coordination | Composition root | Owns and wires all long-lived services and resources. |
| `tasks.py` | Coordination | In-memory registry | Tracks progress for long-running jobs while the process is alive. |
| `realtime.py` | Coordination | Event fan-out | Replays the latest topic state and broadcasts live updates to WebSocket clients. |
| `brain/client.py` | Platform boundary | HTTP client | Handles transport, retries, pacing, and response handling for BRAIN. |
| `brain/endpoints.py` | Platform boundary | API adapter | Defines authenticated BRAIN operations in application terms. |
| `services/auth.py` | Platform boundary | Service | Restores and manages the local BRAIN session. |
| `engine/slots.py` | Research services | Execution engine | Packs and dispatches simulations within available slots and quotas. |
| `engine/tracker.py` | Research services | Background tracker | Polls simulations, persists status, reconciles restarts, and emits updates. |
| `catalog/*` | Research services | Catalog services | Synchronizes and queries data fields, datasets, categories, and scopes. |
| `vault/*` | Research services | Alpha services | Stores alpha metadata and PnL, backfills BRAIN results, and computes mixing candidates. |
| `labs/*` | Research services | Domain services | Generate, repair, harden, diversify, relocate, pair, and search alpha ideas. |
| `plan/*` | Research services | Planning services | Harvest seeds, plan daily work, manage yields, allocate labs, and dispatch tasks. |
| `optimize/*` | Research services | Study services | Runs optimization studies and connects them to simulation and alpha backfill workflows. |
| `llm/*` | Research services | Model services | Manage model providers, prompts, budgets, chat, and assistant-supported planning. |
| `templates/*` | Research services | Template services | Seed, store, and edit reusable Fast Expression templates. |
| `db/sqlite.py` and `db/models.py` | Persistence | Relational persistence | Async SQLAlchemy database for durable operational records. |
| `db/duck.py` | Persistence | Analytical persistence | Serialized async facade over DuckDB for catalog and alpha datasets. |
| `security/vault.py` | Persistence | Encryption utility | Encrypts secrets at rest with AES-256-GCM and a local key file. |

## Important Flows

### Simulation Submission And Tracking

1. A router accepts a simulation or lab request and resolves `AppState`.
2. The engine writes a local simulation record before calling BRAIN.
3. `BrainEndpoints` sends the request through `BrainClient`.
4. `SimulationTracker` polls active records and updates their lifecycle in SQLite.
5. Completion invokes alpha capture and publishes a WebSocket update through `Hub`.

### Alpha Backfill

1. The vault lists alpha metadata from BRAIN in pages.
2. `AlphaVault` upserts metadata into DuckDB.
3. `Backfill` optionally downloads checks and daily PnL in background work.
4. `Mixer` and lab services read stored metadata and aligned PnL series for local analysis.

### Startup And Shutdown

1. FastAPI lifespan constructs `AppState`.
2. SQLite schema migration runs and DuckDB opens its catalog schema.
3. Cached authentication is restored, in-flight simulations are reconciled, and stale sync state is repaired.
4. On shutdown, background work and external clients are closed through `AppState.shutdown()`.

## Change Boundaries

- Add a new endpoint in the appropriate `api` router and obtain dependencies through `State`; do not construct database or HTTP clients inside a route.
- Add BRAIN behavior in `brain/endpoints.py` and `brain/client.py`; preserve typed errors so `api/deps.py` can map them consistently.
- Add durable operational data to `db/models.py` and its additive migrator. Add catalog or alpha data to the DuckDB schema and facade only when it belongs to analytical, re-fetchable data.
- For long-running work, report through `TaskRegistry` and publish user-visible state through the existing `Hub` topics.