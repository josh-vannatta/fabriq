# FabrIq Development Phases

## Phase 0 — RepoTrace foundation

### Goal

Prove that repository intent, evidence, bounded context, and reconciliation improve AI-assisted development.

### Deliverables

* RepoTrace authored-intent workflow
* evidence-backed assertions
* repository baselines
* change transactions
* MCP integration
* reconciliation
* measured efficiency and consistency results

### Exit condition

RepoTrace demonstrates useful repository context and catches meaningful implementation drift.

---

## Phase 1 — Concept workspace

### Goal

Create and version a conceptual model without generating code.

### Deliverables

* workspace
* system purpose
* capabilities
* boundaries
* concepts
* behaviors
* invariants
* responsibilities
* goals
* proposal and approval workflow
* conceptual revision history
* simple visual explorer
* AI-assisted design conversation

### Exit condition

A user can create, inspect, revise, compare, and approve a coherent system model.

---

## Phase 2 — Repository realization mapping

### Goal

Connect FabrIq concepts to existing repositories through RepoTrace.

### Deliverables

* workspace-to-repository registration
* concept-to-repository mapping
* concept-to-implementation evidence
* implementation coverage view
* missing realization detection
* repository context from selected concepts
* read-only visual trace from concept to code and tests

### Exit condition

A user can select a concept and see where and how it is implemented.

---

## Phase 3 — Executable contracts

### Goal

Generate stable contracts from approved conceptual models.

### Deliverables

* service definitions
* commands and queries
* API operations
* events
* schemas
* validation rules
* state transitions
* authorization rules
* OpenAPI or JSON Schema generation
* contract versioning
* contract diff

### Exit condition

An approved conceptual revision can produce deterministic, reviewable contracts.

---

## Phase 4 — Implementation planning

### Goal

Translate conceptual changes into repository-specific implementation plans.

### Deliverables

* conceptual change analysis
* affected service identification
* affected repository identification
* required contract changes
* implementation task graph
* migration requirements
* verification plan
* RepoTrace-backed repository context

### Exit condition

FabrIq can explain what must change before any code is modified.

---

## Phase 5 — AI implementation execution

### Goal

Allow an implementation agent to execute an approved plan.

### Deliverables

* implementation-agent orchestration
* repository task execution
* code and test changes
* contract implementation
* migration generation
* build and test execution
* change transaction integration
* agent progress reporting

### Exit condition

A conceptual revision can produce a working implementation change under human supervision.

---

## Phase 6 — Full reconciliation loop

### Goal

Verify that concepts, contracts, and implementation remain aligned.

### Deliverables

* concept-to-contract reconciliation
* contract-to-code reconciliation
* RepoTrace repository reconciliation
* missing implementation detection
* stale concept mappings
* drift findings
* automated repair proposals
* conceptual update proposals
* approval workflow

### Exit condition

FabrIq can identify and explain drift across every layer.

---

## Phase 7 — Conceptual development environment

### Goal

Make the conceptual layer the primary development interface.

### Deliverables

* visual capability editing
* domain model editing
* behavior-flow editing
* state-machine editing
* conversational modeling
* conceptual diff review
* implementation status overlays
* verification status overlays
* one-click plan and implementation execution

### Exit condition

Most routine development can begin and complete without direct human source editing.

---

## Phase 8 — Multi-service and multi-repository systems

### Goal

Model and implement systems spanning several services and repositories.

### Deliverables

* service ownership
* cross-service contracts
* cross-repository realization
* dependency maps
* distributed workflows
* coordinated implementation plans
* multi-repository reconciliation

### Exit condition

FabrIq can manage a complete distributed feature across repository boundaries.

---

## Deferred until the core loop is proven

* autonomous design approval
* production deployment control
* infrastructure orchestration
* multi-tenant hosting
* enterprise permissions
* broad plugin ecosystem
* generic low-code UI generation
* replacement of all direct source-code work
