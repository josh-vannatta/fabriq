# FabrIq — Logical Architecture

FabrIq is a concept-first software development environment.

Its purpose is to let a person design, explore, version, and modify a system primarily at the conceptual level while AI handles most implementation work.

The conceptual model remains the source of intent.

Code, contracts, tests, schemas, and infrastructure are treated as realizations of that model and are continuously reconciled against it.

```text
Concepts
→ behaviors
→ contracts
→ implementation
→ verification
→ reconciliation
```

## Core logical services

### 1. Concept Model Service

Owns the conceptual definition of a system.

Responsibilities:

* system purpose
* capabilities
* bounded contexts
* domain concepts
* responsibilities
* non-responsibilities
* behaviors
* states
* invariants
* policies
* goals
* conceptual relationships
* versioned conceptual revisions

Primary outputs:

* approved concept model
* proposed concept changes
* conceptual diffs
* unresolved design questions

This is the primary source of design intent in FabrIq.

---

### 2. Design Conversation Service

Provides the AI-assisted modeling interaction.

Responsibilities:

* translate natural-language ideas into model proposals
* ask clarifying questions
* expose ambiguity
* propose concepts, boundaries, and responsibilities
* detect conceptual contradictions
* compare design alternatives
* explain consequences of model changes

It does not approve design changes automatically.

It produces proposals for the Concept Model Service.

---

### 3. Visual Modeling Service

Renders and edits conceptual views.

Views may include:

* capability map
* bounded-context map
* concept relationships
* behavior flows
* state machines
* responsibility map
* contract map
* change-impact view
* implementation realization view

The visual layer should be opinionated rather than a generic graph canvas.

---

### 4. Contract Service

Transforms approved concepts and behaviors into explicit system contracts.

Responsibilities:

* API contracts
* event contracts
* command and query contracts
* data schemas
* validation rules
* authorization policies
* state-transition contracts
* service dependencies

Potential outputs:

* OpenAPI
* AsyncAPI
* JSON Schema
* Protocol Buffers
* GraphQL schemas
* database schemas
* policy definitions

Contracts form the stable boundary between conceptual design and implementation.

---

### 5. Implementation Planning Service

Converts a conceptual revision into a repository-specific implementation plan.

Responsibilities:

* identify affected services
* identify affected repositories
* identify required contract changes
* locate existing implementation artifacts
* identify migrations
* identify test requirements
* identify sequencing constraints
* estimate implementation risk
* create implementation work units

It consumes:

* conceptual delta
* contracts
* repository context from RepoTrace

It produces:

* implementation plan
* repository task graph
* required verification plan

---

### 6. Implementation Agent Service

Executes approved implementation plans.

Responsibilities:

* modify source code
* generate adapters and handlers
* generate or update tests
* update schemas
* produce migrations
* update configuration
* update documentation
* run build and verification commands
* respond to reconciliation findings

This service may use one or more coding agents.

It does not own conceptual authority.

---

### 7. RepoTrace Service

Provides repository memory, implementation evidence, and reconciliation.

Responsibilities:

* repository identity
* repository snapshots
* approved repository intent
* evidence-backed assertions
* implementation mappings
* bounded repository context
* change transactions
* verification records
* reconciliation
* stale-evidence detection
* conceptual-impact suggestions

RepoTrace answers:

* where is this concept implemented?
* what evidence supports that mapping?
* what changed in the repository?
* which conceptual claims were affected?
* did implementation drift from approved intent?

RepoTrace is the bridge between FabrIq’s conceptual model and existing repositories.

---

### 8. Verification Service

Coordinates implementation verification.

Responsibilities:

* builds
* tests
* contract validation
* schema validation
* static analysis
* architecture rules
* policy checks
* migration validation
* scenario tests

It records actual observed results.

It does not infer that unexecuted verification passed.

---

### 9. Reconciliation Service

Compares approved design, contracts, and implementation.

Responsibilities:

* conceptual-to-contract reconciliation
* contract-to-code reconciliation
* repository evidence reconciliation
* implementation drift detection
* missing realization detection
* unsupported concept detection
* stale documentation detection
* proposed repairs
* proposed conceptual updates

RepoTrace may implement repository-level reconciliation while FabrIq coordinates reconciliation across the complete system.

---

### 10. Revision and Approval Service

Owns review and authority.

Responsibilities:

* design proposals
* conceptual diffs
* contract diffs
* approval policies
* revision history
* supersession
* rollback
* audit trail

Human approval should remain required for:

* purpose
* capabilities
* boundaries
* responsibilities
* non-responsibilities
* critical invariants
* public contracts
* destructive data changes
* security policies

---

### 11. Workspace Service

Coordinates a FabrIq development workspace.

Responsibilities:

* project identity
* repositories
* conceptual model
* service map
* active revisions
* implementation plans
* agent sessions
* transaction state
* environment configuration

A workspace may contain several repositories and services.

---

### 12. Artifact Registry

Stores generated and approved design artifacts.

Possible artifacts:

* concept models
* diagrams
* contracts
* schemas
* decision records
* implementation plans
* verification reports
* reconciliation reports
* generated documentation

The Artifact Registry should preserve provenance and revision relationships.

---

## Simplified component relationship

```text
Design Conversation
        ↓
Concept Model
        ↓
Contract Service
        ↓
Implementation Planning
        ↓
Implementation Agent
        ↓
Repositories

RepoTrace observes and reconciles repositories.

Verification checks implementation.

Reconciliation compares:
Concept Model ↔ Contracts ↔ Implementation.
```

## Early deployment model

FabrIq should begin as a modular local application, not as twelve independently deployed microservices.

Recommended initial shape:

```text
FabrIq application
├── Concept module
├── Conversation module
├── Visualization module
├── Contract module
├── Planning module
├── Orchestration module
├── Revision module
└── RepoTrace integration

External processes
├── RepoTrace MCP/service
├── coding agent
├── Git
├── CodeGraph
└── build/test tools
```

The items above are logical service boundaries. They do not imply independent deployment.
