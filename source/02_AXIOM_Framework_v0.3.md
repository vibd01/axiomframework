# The AXIOM Framework

Publication 02 | Foundational / Informative | v0.3 working draft

Atomic eXpression of Intent and Outcome Management

An integrated operating model from idea to retirement.

December 15, 2026. Working draft for review.

## 1. Purpose and boundaries

AXIOM connects the complete journey from an idea or relevant signal to measured outcomes and responsible retirement. The Product Lifecycle is an important part of that journey; it is not a synonym for the whole framework. Research, strategy, product definition, experience, architecture, engineering, assurance, commercialization, delivery, operations, support, change and retirement share the same model of independently governed knowledge and accountable action.

AXIOM is independent of organizational structure, industry, implementation language, AI provider, repository, development cadence and tooling. It does not prescribe a waterfall, a task board, an IDE, a database, a runtime or an agent orchestration system. It reduces ambiguity by establishing shared semantic and behavioral contracts and by connecting outcomes to their intent and evidence.

## 2. Environment, signals and ideas

The external environment can be considered through PESTLE: political, economic, social, technological, legal and environmental factors. This is an optional lens for external analysis; it is not an AXIOM lifecycle or an exclusive list of sources. Competitive, market and internal organizational conditions can also generate signals. AXIOM governs the organization's interpretation and response, not the environment itself.

| Concept | Distinct purpose | Fictional cancellation example |
| --- | --- | --- |
| Signal | An indication that warrants attention; it may be uncertain. | Support contacts appear to be increasing. |
| Idea | A conceived possibility. | Consider self-service cancellation. |
| Source | Where information originates. | Dated support records. |
| Observation | What was actually observed. | Customers reported calling support. |
| Finding | Reasoned conclusion with basis and limits. | Cancellation friction outside business hours. |
| Problem | A difficulty or gap affecting a population. | Booked customers cannot easily cancel online. |
| Need | What a stakeholder requires. | Cancel without contacting support. |
| Opportunity | Potential value worth evaluating. | Self-service may reduce friction. |
| Objective | An intended outcome the organization chooses to pursue. | Reduce cancellation effort. |
| Metric | How success will be evaluated. | Median cancellation completion time. |

These are distinct concepts, not steps that every initiative must follow. An idea may originate without a prior signal. A credible signal may be monitored or dismissed, trigger research, identify a risk or lead to a decision to pursue an objective. Signals can also emerge during operations, improvement and retirement. Preserve the basis of the decision and its uncertainty.

## 3. How knowledge is structured

| Concept | Meaning and application |
| --- | --- |
| Artifact | A persistent, identifiable representation of knowledge, intent, work, a decision or evidence. Its type describes its semantic purpose. |
| Atom | One coherent, independently governable unit. A Requirement may be an Atom; a Use Case with main and alternate flows can also be one Atom when it describes one goal. |
| Molecule | A reusable grouping of related Atoms. A cancellation Feature may reference its User Stories, Use Cases, Requirements, Business Rules and Acceptance Criteria. |
| Composition | An ordered representation of referenced Atoms, Molecules and nested Compositions. A release-specific PRD or retirement specification can be rendered from a Composition. |
| Identity | Permanent reference independent of name, owner and location. |
| Revision | Immutable representation of an artifact at a point in its history. |
| Baseline | Exact revision set controlled as a unit. |
| Relationship | Typed assertion between artifacts; inverse navigation is derived. |

Kind answers how a record is organized. Type answers what it means. A Requirement is a type; Atom is a kind. The permitted kinds and fields are declared by the type schema. A grouping in a diagram is not automatically a Molecule; a document is not automatically a Composition. Generated views must identify the source revision set rather than create competing authority.

### Two families of primitives

The Structural Primitives are Atom, Molecule and Composition. The Cognitive Primitives are Memory and Context. They govern how knowledge persists and how it informs a particular decision. Sections 10 to 12 describe AXIOM-CMM across the lifecycle. Publication 08 explains consolidation, revalidation and removal.

## 4. The journey from idea to retirement

| Activity | Governing question | Representative artifact types |
| --- | --- | --- |
| Sensing | What is changing? | Signal, Source, Observation |
| Ideation and discovery | What is worth investigating? | Idea, Research Question, Finding, Hypothesis, Experiment, Problem, Opportunity |
| Strategy | What value should we pursue? | Objective, Metric, Market Segment, Positioning, Value Proposition, Decision |
| Product definition | Who needs what and what must the product satisfy? | Persona, Need, Capability, Feature, User Story, Use Case, Requirement, Business Rule, Entitlement, Acceptance Criterion |
| Experience and behavior | How should the product behave and be experienced? | Journey, Scenario, Interaction, Interface, Orchestration, Collaboration |
| Architecture | How will obligations be realized? | Architecture Decision, Component, Interface Contract, Data Model, Security Control |
| Realization | What work must be done? | Task, Bug, Implementation Binding, Configuration, Migration |
| Assurance | What has actually been demonstrated? | Test Case, Verification Record, Evidence, Approval Record |
| Release and delivery | What was accepted and actually delivered? | Build, Release, Deployment, Rollback |
| Commercialization | What can we legitimately offer? | Package, Pricing Rule, Entitlement, Campaign, Claim |
| Operations and support | What is happening in use? | Monitoring, Incident, Support Issue, Feedback, Knowledge Item, Observation |
| Evolution | What have we learned and what should change? | Signal, Insight, Improvement Action, Change Proposal |
| Retirement | How can we discontinue responsibly? | Decision, Migration, Task, Verification Record, Retirement Record |

This is an explanatory reading order, not a prescribed process. Activities overlap and repeat. Dependencies and authority determine readiness. Commercialization and support may start before launch; research may continue during operation. Governance, security, privacy, accessibility and applicable constraints span the journey. Not every initiative uses every type.

## 5. People, intent and behavioral coordination

| Concept | Purpose |
| --- | --- |
| Persona | Represent target user context, such as Maya, a representative booked customer. |
| Actor | An actual participant or an abstract interaction participant in the appropriate context. Actual consequential work is attributed to an identified actor. |
| Role | Define responsibilities, inputs, permitted outputs and authority boundaries. A role is not an authenticated identity. |
| Owner | Accountable role or principal for a particular artifact or decision. |
| Task | Bounded assignment of work. It persists through reassignment and retries. |
| Bug | Incorrect software behavior. Investigation or correction is a Task, not the Bug itself. |
| Defect | Broader discrepancy in a product or deliverable. A software Bug is a specialized type, not a duplicate record. |

A User Story expresses actor, goal and value. A Use Case describes a coherent goal-oriented interaction with preconditions, flow, alternatives and outcome. A Requirement states an obligation. A Business Rule constrains behavior. An Acceptance Criterion describes an observable condition. Each remains independently identifiable even when assembled in a Feature Molecule or a PRD Composition.

| Behavioral concept | Distinct coordination semantics |
| --- | --- |
| Workflow | A coordinated arrangement of activities for a goal. It may represent product behavior or organizational work; declare which. |
| Orchestration | Coordination logic defined in advance, with triggers, branches, dependencies, error handling, contracts and completion criteria. Actual paths may depend on runtime inputs. |
| Collaboration | Eligible participants determine or adapt coordination during performance within a predefined goal, capabilities, contracts, authority, constraints and termination criteria. |

Orchestration is sometimes described as compile-time workflow and Collaboration as runtime workflow. In AXIOM the distinction is when the coordination logic is determined, not whether a programming language compiles or whether the workflow runs. Both require a design-time contract and both can operate at runtime. A hybrid Workflow may refer to both. A User Story provides intent; the workflow coordinates behaviors that realize it, not executable stories. Engineering Tasks that implement a Workflow are distinct from its product runtime activities.

## 6. Governed work and assurance

| Responsibility | Accountable behavior |
| --- | --- |
| Intent ownership | Define objectives, obligations and acceptable risk. |
| Realization | Perform authorized Tasks with exact inputs, scope, dependencies and expected outputs. |
| Verification | Evaluate against appropriate criteria; record actual result and supporting evidence. |
| Approval | Make an authorized, policy-bound acceptance decision about exact revisions. |

Human and AI contributors may perform the same Task. Classifications such as H-Task and A-Task are optional views of assignment or contribution, not different Task identities. Material attempts and consequential actions remain attributable in Task history or external records. A failed attempt need not become a Bug; a Bug requires observed incorrect behavior. An agent-discovered bug may also be test-detected; discoverer and detection method are independent properties.

A Task submitted is not necessarily implemented, a passing check is not necessarily authorized acceptance, a Release is not a Deployment, and delivery is not a successful product outcome. Keep those states independent. A gate evaluates versioned criteria and evidence under actual authority; no prompt alone grants permission.

## 7. A graph, not a rigid hierarchy

A relationship records an assertion from the source artifact about the target. For example, a Requirement derives from a User Story; a Use Case may refine a User Story; an Implementation Binding implements a Requirement. A Test Case plans evaluation of a Requirement and a Verification Record evaluates it. Inverse navigation is derived. Related artifacts do not prove satisfaction. Never merge separate types or invent edges because cards are adjacent in a diagram.

A change to a cancellation cutoff may affect a Requirement, an Orchestration, a Test Case, a help article and a commercial claim. A versioned policy identifies candidate impacts; an accountable assessment records actual impact, owners, evidence applicability and unresolved questions. Historical releases remain unchanged.

## 8. One illustrative journey

The following appointment-management example is fictional. Maya represents customers with booked appointments. Sarah is a product manager, Emma a designer, David an engineer, Olivia a verifier, Daniel a support representative, Michael a release manager and Sophia an operations owner. Names illustrate roles, not actual authorship or authenticated identity. Values, results and approvals are illustrative; no real interviews, tests, deployment or retirement occurred.

### From signal to intent

| Alias and type | Illustrative meaning |
| --- | --- |
| **SIG-01**<br>Signal | Support contacts about cancellation appear to be increasing. |
| **IDE-01**<br>Idea | Consider online self-service cancellation. |
| **FND-01**<br>Finding | Cancellation friction exists outside business hours; sample limitations recorded. |
| **PER-01**<br>Persona | Maya represents booked customers who have limited time to call support. |
| **NEED-01**<br>Need | Booked customers need to cancel without contacting support. |
| **OBJ-01**<br>Objective | Reduce cancellation effort during the pilot. |
| **KPI-01**<br>Metric | Median seconds from starting eligible cancellation to confirmation; illustrative baseline 120, target 60; pilot population, method and period stated. |

### From intent to behavior

| Alias and type | Illustrative meaning |
| --- | --- |
| **US-01**<br>User Story | As a customer with a booked appointment, I want to cancel online so that I do not have to contact support. |
| **US-02**<br>User Story | As a customer, I want to know the cancellation result so that I can plan accordingly. |
| **UC-01**<br>Use Case | Authenticated customer selects own booking; system checks eligibility; customer confirms; booking is cancelled; result displayed. Unauthorized or ineligible requests are denied. |
| **REQ-01**<br>Requirement | Permit an authorized customer to cancel an eligible appointment. |
| **REQ-02**<br>Requirement | Display confirmation after a successful cancellation. |
| **REQ-04**<br>Requirement | Prevent a customer from cancelling an appointment owned by another customer. |
| **BR-01**<br>Business Rule | At least 24 hours before scheduled time is required for standard cancellation; otherwise ineligible. |
| **AC-01**<br>Acceptance Criterion | Authorized eligible cancellation changes the booking status to cancelled. |
| **AC-04**<br>Acceptance Criterion | A request for another customer's appointment is denied and the booking state remains unchanged. |
| **ORC-01**<br>Orchestration | Validate ownership, evaluate cutoff, obtain customer confirmation, cancel if permitted and display confirmation. Defined decline, error and retry handling. |
| **COL-01**<br>Collaboration | Resolve exceptional requests through eligible support and billing participants under supervisor authority; no override without authorization. |

### From behavior to realization

| Alias and type | Illustrative meaning |
| --- | --- |
| **TASK-01**<br>Task | Implement ownership and cutoff checks against exact requirements. |
| **BUG-01**<br>Bug | Illustrative discovery: an unauthorized customer can cancel another customer's booking in an earlier build. |
| **TASK-04**<br>Task | Correct BUG-01 and submit immutable changes for evaluation. |
| **IMP-01**<br>Implementation Binding | Bind authorized eligible cancellation behavior to the immutable service revision and cancellation operation. |
| **IMP-02**<br>Implementation Binding | Bind unauthorized-cancellation prevention to the immutable service revision and ownership check. |
| **TC-01**<br>Test Case | Attempt unauthorized cancellation against REQ-04; expect denial and unchanged state. |
| **TC-02**<br>Test Case | Attempt authorized eligible cancellation against REQ-01; expect the booking status to become cancelled. |
| **VFY-01**<br>Verification Record | Illustrative actual evaluation of TC-01 against the corrected build: denied, state unchanged; exact conditions and evidence required. |
| **EV-01**<br>Evidence | Identified fictional test output with provenance and digest where applicable. |

### From delivery to value and retirement

| Alias and type | Illustrative meaning |
| --- | --- |
| **REL-01**<br>Release | Illustrative accepted pilot baseline with exact obligations, implementation, build, policies and current evidence; all mandatory checks assumed for this example only. |
| **DPL-01**<br>Deployment | Illustrative delivery of REL-01 to pilot environment, with actual-record fields and result. |
| **OBS-02**<br>Observation | Illustrative pilot median is 75 seconds for the defined population; sample size, period and method must be recorded. |
| **INS-01**<br>Insight | 75 seconds exceeds the 60-second target; cause not yet established. |
| **SUP-01**<br>Support Issue | Customers report difficulty with the 24-hour window. |
| **ACT-01**<br>Improvement Action | Investigate reducing the cutoff and assess effects on customers and operations. |
| **DEC-02**<br>Decision | Illustrative decision to retire the legacy phone-only cancellation capability after verified transition. |
| **RET-01**<br>Retirement Record | Illustrative completion of legacy capability retirement; record actual scope, evidence, residual support and lawful retention obligations. |

These selected records are an illustrative adaptation, not a complete accepted baseline. Publication 04 provides expanded records and separate relation assertions. The narrative order is not a canonical dependency graph. No fictional outcome is a real measurement.

## 9. Adoption, interoperability and retirement

Start with a bounded initiative. Establish scope, owners, intended value and applicable types. Map source intent, review obligations and behavioral contracts, allocate authorized Tasks, evaluate deliverables, release under policy, observe outcomes and adapt. For retirement, identify affected commitments, migration and customer notice, residual obligations, security and lawful data treatment; record actual cessation and evidence.

A reference implementation can integrate structured specifications with task systems, IDEs, agent runtimes, verification tools, deployment and support systems. Specmaker.ai, Taskcamp.ai, Zed and Herdr are possible integration targets, not requirements or claims of current implementation. The framework defines contracts and boundaries, not a mandatory tool stack.

Deterministic validation is appropriate for identifiers, schema constraints, exact references, policy rules and explicit behavioral conditions. Semantic judgments, AI-assisted decomposition and generated code require appropriate evaluation. Identical source code is not the objective; implementations can differ while satisfying the same accepted obligations.

## 10. Structural and Cognitive Primitives

AXIOM-CMM means Context and Memory Management. It applies wherever people or agents use prior knowledge to interpret an artifact, undertake a Task or evaluate an outcome.

### How is knowledge organized?

|Structural Primitive|Role in the framework|
|---|---|
|Atom|One independently governable meaning, such as the cancellation cutoff rule.|
|Molecule|A reusable grouping of Atoms, such as the rule, requirement and acceptance criterion for a feature.|
|Composition|An ordered assembly of referenced Atoms, Molecules or Compositions, such as a release-specific PRD.|

### What should inform this decision?

|Cognitive Primitive|Role in the framework|
|---|---|
|Memory|Information deliberately retained for later use, with its origin, scope, authority and conditions of validity.|
|Context|The selection of applicable information assembled for an actor, intent, subject, state and time. It can include live inputs as well as Memory.|

### Knowledge, Memory, State and Context

Knowledge includes available information. Memory is what is deliberately carried forward. State describes the condition of a subject at a given time. Context brings relevant knowledge, Memory and State together for a particular purpose.

A rule can be known, its rationale remembered and a booking currently cancelled. A support agent explaining that booking needs the applicable historical rule and booking state. A developer changing eligibility needs the accepted change and the relevant tests.

> Memory is associated with an artifact. It adds no fourth structural kind, changes no membership rule and confers no authority to act.

## 11. Memory levels and types

The eight levels describe the function of a memory. The codes carry no ranking. A single artifact can have no entries, several entries at one level or a combination across levels.

|Level and type|Question and cancellation example|
|---|---|
|M01   Semantic|What does it mean? Eligibility refers to the applicable cancellation conditions.|
|M02   Episodic|What happened? A specific request was refused under an earlier rule.|
|M03   Procedural|How is it done? Check ownership, eligibility and confirmation in the approved order.|
|M04   Decision|Why was this chosen? Retain the decision, alternatives, rationale and scope of the selected cutoff.|
|M05   Constraint|What limits apply? Standard cancellation requires at least 24 hours under BR-01 r1.|
|M06   Working|What is in progress? TASK-01 is waiting for an interface contract. Recheck before resuming.|
|M07   Preference|What is preferred? A reviewer prefers a concise change summary. Mandatory evidence still applies.|
|M08   Learning|What was learned? Boundary errors suggest testing just below, at and above each cutoff. Keep the supporting cases and limitations.|

### Three ways Memory applies

Intrinsic Memory is attached directly to the subject. Inherited Memory reaches it through an explicitly permitted scope or containment path. Related Memory comes from another linked subject under an applicable retrieval rule. The path describes how an entry was reached. Its level describes what it contributes.

> An M04 rationale can be intrinsic to a decision and related to a Task. Reusing the reference preserves one identity and one source of correction.

## 12. From Memory to Context

An actor’s effective memory for a subject is the eligible subset of intrinsic, inherited and related entries. Context adds current inputs, intent and state to that selection.

### Build the selection

Start with the subject revision, intent, actual actor, role, authorized scope and evaluation time. Resolve the applicable baseline and current permissions. Retrieve only permitted candidates. Check source revisions, validity, conflicts and relevance. Preserve the reason for each material inclusion or omission where allowed.

### Apply knowledge across the lifecycle

|Activity|Memory and Context in use|
|---|---|
|Discovery and strategy|Keep uncertainty attached to a signal. Carry a reviewed finding into an objective discussion without turning it into a mandate.|
|Definition and design|Connect decisions, alternatives and constraints to the affected use cases and interfaces. Revisit assumptions when conditions change.|
|Realization and assurance|Resume Tasks from current status. Bind verification to exact revisions and actual results. A lesson can suggest a test.|
|Launch and operations|Check released scope and actual deployment before using a remembered capability in support or sales.|
|Improvement and retirement|Consolidate recurring feedback with its limits. Withdraw obsolete instructions while preserving applicable commitments.|

### Maintain the selection

Consolidation produces a traceable synthesis. A change to a dependency triggers review of affected entries, summaries and contexts. Exclude stale material from current work, retain history where permitted and remove content where required. Rebuild before consequential action.

> A historical question changes the time being examined. The requester’s right to see the answer is evaluated now.

The established foundations retained from v0.1 include OMG ReqIF, W3C PROV, JSON Schema and SLSA. Publication 04 provides references and limits. Publication 05 defines proposed assessment profiles. AXIOM v0.3 is a working draft. It confers no certification or guarantee of quality. Historical records retain the meaning of their original versions.
