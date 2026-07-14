RE# FabrIq

FabrIq is a concept-first software development environment for designing systems through models, conversations, and visual relationships while AI handles most implementation work.

The name reflects its purpose: weaving concepts, services, contracts, repositories, and evidence into one coherent fabric.

## Vision

Software development usually begins and ends in source files.

FabrIq moves the primary development surface upward:

```text
Purpose
→ capabilities
→ concepts
→ behaviors
→ invariants
→ contracts
→ implementation
```

A developer works mainly with the conceptual system.

AI translates approved conceptual changes into contracts and repository-specific implementation plans, modifies the implementation, runs verification, and reconciles the result against the approved design.

The code remains important, but it is treated as a continuously verified realization of the conceptual model.

## Core principle

> The conceptual model is the source of intent. Contracts and code are reconciled realizations of that intent.

FabrIq does not assume that diagrams are executable code.

Instead:

* concepts define what the system means
* contracts define how components interact
* code defines how behavior is realized
* evidence shows why FabrIq believes the realization is correct
* reconciliation detects drift

## Example interaction

A user proposes:

```text
Add shared task lists.
```

FabrIq may respond:

```text
Proposed capability:
  Shared task collaboration

Proposed concepts:
  Collaborator
  Invitation
  Membership

Proposed behaviors:
  Invite collaborator
  Accept invitation
  Remove collaborator

Proposed invariants:
  Only owners may invite collaborators.
  A user may not join the same list twice.

Unresolved decisions:
  Can collaborators invite other users?
  Can ownership be transferred?
```

After the conceptual revision is approved, FabrIq:

1. derives required API and event contracts
2. maps the change to existing repositories
3. creates an implementation plan
4. asks an implementation agent to modify the code
5. runs tests and contract validation
6. uses RepoTrace to reconcile the repository changes
7. reports any remaining design or implementation drift

## Main components

* Concept Model
* AI Design Conversation
* Visual Model Explorer
* Contract Generation
* Implementation Planning
* Implementation Agents
* RepoTrace repository intelligence
* Verification
* Reconciliation
* Revision and Approval

## Role of RepoTrace

RepoTrace is FabrIq’s repository-understanding and reconciliation service.

It provides:

* durable repository identity
* implementation evidence
* concept-to-code mappings
* bounded agent context
* change transactions
* verification records
* reconciliation findings

FabrIq defines the conceptual system.

RepoTrace determines how that system is currently represented in repositories.

## Initial product boundary

The first FabrIq version should support:

* one workspace
* one conceptual model
* manually approved revisions
* simple capability and domain views
* API contract generation
* one implementation repository
* RepoTrace integration
* one coding agent
* explicit implementation plans
* verification and reconciliation

It should not initially include:

* autonomous design approval
* hosted team collaboration
* arbitrary code generation frameworks
* universal language support
* a generic graph database
* a plugin marketplace
* production deployment orchestration
* automatic infrastructure provisioning

## Status

FabrIq is currently a product and architecture concept.

RepoTrace is the first supporting service being implemented.
