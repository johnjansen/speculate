# SFSS Desktop App — Design Specification

## Overview

The Software Factory Spec System (SFSS) is a graph-native specification platform for LLM-driven software generation. This spec defines a desktop application built with **Wails (Go backend) + D3.js (frontend) + KuzuDB (embedded graph database via CGO)** that implements the full SFSS pipeline: spec authoring, graph visualization, LLM-based code generation via Ollama, validation, and schema drift detection.

The central thesis: LLMs fail at large systems because they lose consistency across context windows. The spec graph is the persistent memory that grounds every generation step in the same source of truth.

## Technology Stack

| Component | Technology | Rationale |
|---|---|---|
| Desktop Framework | Wails v2 | Go backend + webview frontend, single binary output |
| Graph Database | KuzuDB (embedded, CGO) | Cypher-native, no infrastructure overhead, embedded in binary |
| Graph Renderer | D3.js + dagre | Hierarchical layout, rich interaction model |
| Code Editor | Monaco Editor | YAML editing with schema autocomplete |
| LLM Provider | Ollama (local only) | Self-contained, no external API dependencies |
| Schema Validation | JSON Schema (Go library) | Language-agnostic, stored naturally as graph properties |

## Architecture

Single Wails binary. Go backend handles all graph operations, generation pipeline, and filesystem access. TypeScript frontend renders the UI in an embedded webview.

```
┌─────────────────────────────────────────────────┐
│                  Wails Frontend                  │
│  ┌───────────┐ ┌───────────┐ ┌───────────────┐  │
│  │ D3 Graph  │ │  Property │ │  YAML Editor  │  │
│  │  Canvas   │ │  Inspector│ │  (Monaco)     │  │
│  └───────────┘ └───────────┘ └───────────────┘  │
│  ┌───────────┐ ┌───────────┐ ┌───────────────┐  │
│  │ Generation│ │ Validation│ │  Drift        │  │
│  │  Console  │ │  Report   │ │  Overlay      │  │
│  └───────────┘ └───────────┘ └───────────────┘  │
├─────────────────────────────────────────────────┤
│              Wails Bridge (JSON-RPC)             │
├─────────────────────────────────────────────────┤
│                   Go Backend                     │
│  ┌───────────┐ ┌───────────┐ ┌───────────────┐  │
│  │ Spec Store│ │Decomposer │ │Prompt Compiler│  │
│  │ (KuzuDB)  │ │           │ │               │  │
│  └───────────┘ └───────────┘ └───────────────┘  │
│  ┌───────────┐ ┌───────────┐ ┌───────────────┐  │
│  │ Validator │ │  Ollama   │ │  Drift        │  │
│  │           │ │  Client   │ │  Scanner      │  │
│  └───────────┘ └───────────┘ └───────────────┘  │
│  ┌─────────────────────────────────────────────┐ │
│  │         YAML Ingestion / Export              │ │
│  └─────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────┤
│              KuzuDB (embedded, CGO)              │
└─────────────────────────────────────────────────┘
```

## Graph Data Model (KuzuDB Schema)

### Node Tables

| Table | Key Properties | Purpose |
|---|---|---|
| `Actor` | name, description, team, sla | Who or what does things |
| `Process` | name, description, type (task/job/workflow/step/handler) | What happens |
| `Interface` | name, description, protocol, direction (inbound/outbound) | Where boundaries are crossed |
| `Schema` | name, description, format (json_schema/avro/protobuf), body (JSON) | What flows across boundaries |
| `Requirement` | name, description, type (functional/nonfunctional/sla/rule), priority | What must be true |
| `Decision` | name, description, status (proposed/accepted/superseded), date | Why things are the way they are |
| `Constraint` | name, description, enforcement_mechanism | Rules that bound behaviour |

Every node carries: `id (UUID)`, `version (int)`, `created_at (timestamp)`, `updated_at (timestamp)`.

### Relationship Tables

| Relationship | From → To | Properties |
|---|---|---|
| `CALLS` | Actor/Process → Interface | protocol, timeout, error_contract |
| `SENDS` | Actor/Process → Interface | transport, delivery_guarantee, schema_ref |
| `OWNS` | Actor → Process | team, sla |
| `IMPLEMENTS` | Process → Requirement | coverage_evidence |
| `DEPENDS_ON` | Actor/Process → Actor/Process | criticality, version_constraint |
| `SUPERSEDES` | Decision → Decision | reason, date |
| `CONSTRAINED_BY` | Process → Constraint | enforcement_mechanism |
| `PRODUCES` | Interface → Schema | direction=outbound |
| `CONSUMES` | Interface → Schema | direction=inbound |

## UI Layout — Tabbed Workspace

Five top-level tabs. Each tab is a full workspace.

### Graph Tab

- **Center:** D3 dagre-laid-out canvas with zoom/pan
- **Right (collapsible):** Property inspector showing selected node/edge details, editable fields
- **Toolbar:** Add node, add edge, filter by type, zoom controls
- **Interactions:**
  - Click node → inspector shows details, fields are editable
  - Click edge → inspector shows interface declaration, schema refs
  - Hover node → tooltip with validation warnings (unschematised interfaces, missing requirements)
  - Right-click → context menu (delete, duplicate, connect to...)
  - Drag from node edge handle → create new relationship
- **Visual encoding:**
  - Node color by type: Actor (blue), Process (green), Interface (yellow), Schema (red), Requirement (purple), Decision (teal), Constraint (orange)
  - Warning badges on nodes/edges with validation issues or schema drift
  - Edge labels show relationship type and key properties

### YAML Tab

- **Left:** Monaco editor with SFSS YAML schema autocomplete
- **Right:** Live preview/validation panel showing parse errors and graph diff (what would change if applied)
- **Actions:**
  - Import: load .yaml file from disk
  - Export: serialize current graph to YAML
  - "Apply to Graph": parse YAML and merge into KuzuDB (existing nodes updated, new nodes created, removed nodes flagged but not auto-deleted)

### Generation Tab

- **Top:** Generation DAG view — shows decomposed generation units and dependency order
- **Bottom:** Streaming output console — real-time LLM output
- **Controls:**
  - "Decompose" button → runs the Decomposer, renders the DAG
  - "Generate" button → runs Prompt Compiler + Ollama for selected units
  - Ollama model selector dropdown
- **Per-unit status indicators:** pending, generating, validating, passed, failed

### Validation Tab

- Layered validation results grouped by check type:
  - Schema validation (declared vs actual)
  - Interface existence (all declared interfaces implemented?)
  - Requirement coverage (all requirements have implementing processes?)
  - Symmetry checks (if A calls B, does B declare the inbound interface?)
- Each issue is clickable → navigates to Graph tab and highlights the offending node/edge
- "Run Validation" button + auto-run after generation

### Drift Tab

- Project directory selector (native file picker)
- Scan results: side-by-side comparison of declared schemas vs codebase schemas
- Per-interface drift status: clean, drifted, missing
- Clickable → jumps to Graph tab with affected edge highlighted
- "Scan" button + option for background continuous scanning

## Generation Pipeline

### Step 1: Decompose

The Decomposer runs Cypher queries against KuzuDB to identify generation units.

A **generation unit** = one Actor + its owned Processes + all inbound/outbound Interfaces + referenced Schemas + applicable Requirements/Constraints.

Dependencies between units are derived from `CALLS`/`SENDS`/`DEPENDS_ON` edges. Output is a generation DAG. Topological sort gives the generation order. Independent nodes are candidates for parallel generation.

### Step 2: Compile Prompts

For each unit in topological order, the Prompt Compiler builds a structured prompt with four sections:

1. **Context** — system description, actor role, relevant Decisions
2. **Contracts** — all Interfaces this actor must honor, with full Schema bodies (JSON Schema)
3. **Requirements** — functional and non-functional requirements attached to this actor's Processes
4. **Verification** — exact checks the Validator will run against the output

Prompts are deterministic: same graph state → same prompt output. Compiled prompts are stored in memory so users can inspect them before generation.

### Step 3: Generate via Ollama

- Compiled prompt sent to Ollama's `/api/generate` endpoint
- Model is user-selectable from the Generation tab dropdown
- Response streams via Ollama's streaming API → displayed in real time in the console
- Generated output (code, tests, config) written to a configurable output directory
- Independent units (no dependency edges) can generate in parallel

### Step 4: Validate

After each unit generates, the Validator runs automatically:

1. **Schema validation** — parse generated code, extract message types, validate against declared JSON Schemas
2. **Interface existence** — every declared Interface has a corresponding handler/endpoint in the generated code
3. **Requirement coverage** — generated tests cover declared Requirements
4. **Symmetry** — if Actor A calls Actor B via Interface X, both sides have compatible implementations

### Correction Loop

On validation failure:
1. Append failure details to the prompt
2. Re-submit to Ollama
3. Max 3 retries before flagging for human intervention
4. Each retry logged in the Generation console

## YAML Spec Format

```yaml
sfss: "0.1"
project: "my-project"

actors:
  UserService:
    description: "Handles user authentication and profile management"
    team: "platform"
    sla: "99.9%"
    owns:
      - Login
      - Register

processes:
  Login:
    type: handler
    description: "Authenticates user credentials and issues tokens"
    implements:
      - auth-latency-requirement
    constrained_by:
      - rate-limit-auth

interfaces:
  PostAuthLogin:
    protocol: REST
    direction: inbound
    description: "POST /auth/login"
    produces: LoginResponse
    consumes: LoginRequest

schemas:
  LoginRequest:
    format: json_schema
    body:
      type: object
      required: [email, password]
      properties:
        email: { type: string, format: email }
        password: { type: string, minLength: 8 }
  LoginResponse:
    format: json_schema
    body:
      type: object
      required: [token, expires_at]
      properties:
        token: { type: string }
        expires_at: { type: string, format: date-time }

requirements:
  auth-latency-requirement:
    type: nonfunctional
    description: "Authentication must complete in under 200ms at p99"
    priority: high

decisions:
  jwt-over-sessions:
    description: "Use JWT tokens instead of server-side sessions"
    status: accepted
    date: "2026-04-01"

constraints:
  rate-limit-auth:
    description: "Max 10 auth attempts per minute per IP"
    enforcement_mechanism: "middleware"

edges:
  - type: CALLS
    from: UserService
    to: PostAuthLogin
    properties:
      timeout: "5s"
      error_contract: "401 Unauthorized"
  - type: DEPENDS_ON
    from: UserService
    to: AuthService
    properties:
      criticality: high
```

Relationships declared inline (`owns`, `implements`, `constrained_by`, `produces`, `consumes`) are expanded into graph edges on ingestion. Explicit edges can also be declared in the `edges` section.

"Apply to Graph" does a merge: existing nodes updated, new nodes created, removed nodes flagged (not auto-deleted).

## Deletion Semantics

When a node is deleted from the graph (via UI or YAML merge):
- All edges connected to that node are also deleted (cascade)
- The deletion is recorded in the version history so it appears in snapshot diffs
- In YAML merge mode, nodes removed from the YAML are flagged with a warning in the merge preview but not auto-deleted — the user must confirm

When an edge is deleted, only the edge is removed. The connected nodes are unaffected.

## Versioning

- Every node and edge carries `version (int)` and `updated_at (timestamp)`
- On any mutation (UI edit or YAML apply), the affected node's version increments
- `SpecSnapshot` table in KuzuDB records graph state at each save point (hash of all node/edge versions)
- Diffing two snapshots produces: added nodes/edges, removed, modified (with field-level delta)
- The diff drives incremental regeneration — only units whose interfaces changed need regeneration

## Drift Detection

- User sets a project directory in the Drift tab via native file picker
- Scanner walks the codebase looking for:
  - Struct/class definitions corresponding to declared Schemas
  - API endpoint registrations corresponding to declared Interfaces
  - Test files corresponding to declared Requirements
- **Matching strategy:** annotation-based primary (`// @sfss:schema LoginRequest` comments in generated code), name-based fallback
- For each declared Schema, the scanner extracts the actual type definition, converts to JSON Schema, diffs against the declared body
- Results surface in the Drift tab and as warning badges on the Graph tab

## Generated Code Annotations

Generated code includes annotations for drift scanner matching:
- `// @sfss:actor UserService`
- `// @sfss:schema LoginRequest`
- `// @sfss:interface PostAuthLogin`
- `// @sfss:requirement auth-latency-requirement`

If annotations are stripped or code is hand-edited, the scanner falls back to name matching.

## Go Backend Package Structure

```
speculate/
├── main.go                  # Wails app entry point
├── app.go                   # Wails app struct, binds all services
├── internal/
│   ├── graph/
│   │   ├── store.go         # KuzuDB connection, init, schema creation
│   │   ├── nodes.go         # CRUD for all node types
│   │   ├── edges.go         # CRUD for all edge types
│   │   ├── queries.go       # Cypher query library
│   │   └── versioning.go    # Snapshot, diff, version tracking
│   ├── yaml/
│   │   ├── parser.go        # YAML spec parsing
│   │   ├── exporter.go      # Graph → YAML serialization
│   │   └── merger.go        # Merge-on-apply logic
│   ├── decomposer/
│   │   ├── decomposer.go    # Generation unit extraction
│   │   └── dag.go           # Generation DAG construction, topo sort
│   ├── compiler/
│   │   └── compiler.go      # Deterministic prompt compilation
│   ├── generator/
│   │   ├── ollama.go        # Ollama HTTP client, streaming
│   │   └── runner.go        # Generation orchestration, parallelism
│   ├── validator/
│   │   ├── schema.go        # JSON Schema validation
│   │   ├── interface.go     # Interface existence checks
│   │   ├── coverage.go      # Requirement coverage checks
│   │   ├── symmetry.go      # Symmetry checks
│   │   └── validator.go     # Orchestrates all validation layers
│   └── drift/
│       ├── scanner.go       # Filesystem walker, annotation parser
│       ├── extractor.go     # Type definition → JSON Schema extraction
│       └── differ.go        # Schema diff engine
├── frontend/
│   ├── src/
│   │   ├── App.tsx          # Root component, tab container
│   │   ├── tabs/
│   │   │   ├── GraphTab.tsx
│   │   │   ├── YamlTab.tsx
│   │   │   ├── GenerationTab.tsx
│   │   │   ├── ValidationTab.tsx
│   │   │   └── DriftTab.tsx
│   │   ├── components/
│   │   │   ├── D3Graph.tsx       # D3 dagre graph renderer
│   │   │   ├── Inspector.tsx     # Property inspector panel
│   │   │   ├── MonacoEditor.tsx  # YAML editor wrapper
│   │   │   ├── GenerationDAG.tsx # Generation unit DAG view
│   │   │   └── DriftReport.tsx   # Side-by-side schema diff
│   │   ├── graph/
│   │   │   ├── layout.ts         # Dagre layout engine
│   │   │   ├── render.ts         # D3 node/edge rendering
│   │   │   ├── interactions.ts   # Click, hover, drag handlers
│   │   │   └── types.ts          # TypeScript types for graph data
│   │   └── wailsjs/              # Auto-generated Wails bindings
│   ├── index.html
│   ├── package.json
│   └── vite.config.ts
├── wails.json
└── go.mod
```

## Wails Bindings (Go → Frontend API)

The Go backend exposes these method groups to the frontend:

**SpecStore:**
- `CreateNode(nodeType, properties) → Node`
- `UpdateNode(id, properties) → Node`
- `DeleteNode(id) → void`
- `GetNode(id) → Node`
- `CreateEdge(edgeType, fromId, toId, properties) → Edge`
- `DeleteEdge(id) → void`
- `QueryGraph(cypher) → []Node/Edge`
- `GetFullGraph() → {nodes, edges}`

**YAML:**
- `ImportYAML(filePath) → ImportResult`
- `ExportYAML() → string`
- `ApplyYAML(yamlContent) → MergeResult`
- `ValidateYAML(yamlContent) → []ValidationError`

**Generation:**
- `Decompose() → GenerationDAG`
- `CompilePrompt(unitId) → CompiledPrompt`
- `Generate(unitIds, model) → stream<GenerationEvent>`
- `GetOllamaModels() → []string`

**Validation:**
- `RunValidation() → ValidationReport`
- `ValidateUnit(unitId) → UnitValidationResult`

**Drift:**
- `SetProjectDirectory(path) → void`
- `ScanForDrift() → DriftReport`
- `StartContinuousScan(intervalSeconds) → void`
- `StopContinuousScan() → void`

**Versioning:**
- `CreateSnapshot(label) → Snapshot`
- `DiffSnapshots(fromId, toId) → SpecDiff`
- `GetHistory() → []Snapshot`
