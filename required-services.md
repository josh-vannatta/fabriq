# FabrIq Required Services / Architectural Quanta

FabrIq should begin as a modular system with a small number of logically distinct architectural quanta.

These are **logical ownership boundaries**, not necessarily independently deployed microservices.

The minimum viable architecture requires the following quanta.

## 1. Workspace

Owns the FabrIq project boundary.

Responsibilities:

- workspace identity
- registered repositories
- active conceptual model
- active revisions
- environment configuration
- implementation plans
- active agent sessions
- links to RepoTrace repositories

Why it must exist:

FabrIq needs one place that binds concepts, repositories, contracts, plans, and execution into a coherent unit of work.

## 2. Concept Model

Owns the system's approved conceptual definition.

Responsibilities:

- purpose
- capabilities
- boundaries
- domain concepts
- behaviors
- invariants
- responsibilities
- non-responsibilities
- principles
- goals
- conceptual relationships

Why it must exist:

This is the source of design intent. Without it, FabrIq becomes another repository-analysis or code-generation tool.

## 3. Revision and Approval

Owns conceptual change control.

Responsibilities:

- design proposals
- conceptual diffs
- approval and rejection
- immutable revisions
- supersession
- rollback references
- audit history

Why it must exist:

Concept-first development requires a formal distinction between proposed design and approved design.

## 4. Design Conversation

Owns AI-assisted conceptual development.

Responsibilities:

- convert user ideas into model proposals
- ask clarifying questions
- expose ambiguity
- propose concepts and boundaries
- detect contradictions
- compare alternatives
- explain consequences

Why it must exist:

The user should primarily develop the system through concepts and conversation rather than direct source editing.

## 5. Visual Modeling

Owns visual exploration and editing of the conceptual model.

Responsibilities:

- capability views
- domain views
- behavior flows
- state-machine views
- responsibility maps
- contract maps
- change-impact views
- implementation realization views

Why it must exist:

Concept-first development requires a visual surface that is more comprehensible than a raw graph or YAML document.

## 6. Contract

Owns the executable boundary between concepts and implementation.

Responsibilities:

- API contracts
- event contracts
- command and query contracts
- data schemas
- validation rules
- authorization rules
- state-transition contracts
- service dependencies

Why it must exist:

Contracts convert conceptual intent into stable, reviewable implementation constraints.

## 7. Implementation Planning

Owns translation from approved conceptual change to repository-specific work.

Responsibilities:

- conceptual impact analysis
- affected-service identification
- affected-repository identification
- contract-change planning
- implementation task graph
- migration requirements
- verification plan
- implementation sequencing

Why it must exist:

AI implementation should be driven by an explicit approved plan rather than by direct free-form code generation.

## 8. Agent Orchestration

Owns implementation execution.

Responsibilities:

- select and invoke coding agents
- provide approved plans and context
- coordinate repository tasks
- track execution state
- collect outputs
- handle retries and repair work
- prevent agents from silently changing conceptual authority

Why it must exist:

FabrIq needs a controlled boundary between approved design and autonomous implementation activity.

## 9. RepoTrace

Owns repository truth and repository-level reconciliation.

Responsibilities:

- repository identity
- repository snapshots
- implementation evidence
- evidence-backed assertions
- concept-to-code mappings
- bounded repository context
- change transactions
- verification records
- stale-evidence detection
- repository reconciliation

Why it must exist:

FabrIq owns conceptual truth, but it needs RepoTrace to understand how concepts are actually realized in source repositories.

## 10. Verification

Owns observed implementation validation.

Responsibilities:

- builds
- tests
- contract validation
- schema validation
- static analysis
- architecture rules
- policy checks
- migration validation
- scenario validation

Why it must exist:

FabrIq must distinguish generated code from verified implementation.

## 11. Reconciliation

Owns alignment across design, contracts, and implementation.

Responsibilities:

- concept-to-contract reconciliation
- contract-to-code reconciliation
- repository evidence reconciliation
- missing realization detection
- drift detection
- stale mapping detection
- repair proposals
- conceptual update proposals

Why it must exist:

The system only becomes concept-first if implementation can be continuously checked against approved intent.

## 12. Artifact Registry

Owns generated and approved development artifacts.

Responsibilities:

- conceptual model exports
- diagrams
- API and event contracts
- schemas
- decisions
- implementation plans
- verification reports
- reconciliation reports
- generated documentation
- provenance and revision relationships

Why it must exist:

FabrIq produces durable artifacts that must remain versioned, attributable, and reusable across sessions.

# Minimum dependency flow

```text
Workspace
  ├── Concept Model
  ├── Revision and Approval
  ├── Design Conversation
  ├── Visual Modeling
  ├── Contract
  ├── Implementation Planning
  ├── Agent Orchestration
  ├── Verification
  ├── Reconciliation
  ├── Artifact Registry
  └── RepoTrace integration
```

Primary lifecycle:

```text
User idea
→ Design Conversation
→ Concept Proposal
→ Approval
→ Concept Revision
→ Contract Generation
→ Implementation Plan
→ Agent Execution
→ Verification
→ RepoTrace Reconciliation
→ FabrIq Reconciliation
```

# Deployment guidance

These quanta should not initially become twelve independently deployed services.

Recommended first implementation:

```text
FabrIq modular monolith
├── Workspace module
├── Concept module
├── Revision module
├── Conversation module
├── Visualization module
├── Contract module
├── Planning module
├── Orchestration module
├── Verification module
├── Reconciliation module
└── Artifact module

External supporting service
└── RepoTrace
```

RepoTrace remains independently usable and may run as a local MCP/service process.

The other quanta should remain modules until scaling, isolation, security, or ownership requirements justify independent deployment.

# Core authority boundaries

| Quantum | Owns authoritative truth about |
|---|---|
| Workspace | Which project, repositories, revisions, and activities belong together |
| Concept Model | What the system means and is intended to do |
| Revision and Approval | Which conceptual changes are approved |
| Contract | How components are allowed to interact |
| Implementation Planning | What repository work is required |
| Agent Orchestration | How approved work is executed |
| RepoTrace | How concepts are realized in repositories |
| Verification | What implementation checks actually ran and passed |
| Reconciliation | Whether concepts, contracts, and implementation remain aligned |
| Artifact Registry | Which generated and approved artifacts exist and where they came from |

# Explicitly not required initially

The following are not mandatory architectural quanta for the first FabrIq implementation:

- deployment orchestration
- production runtime control
- team collaboration
- identity and access management
- plugin marketplace
- generic workflow engine
- graph database
- separate event bus
- cross-workspace analytics
- autonomous design approval
