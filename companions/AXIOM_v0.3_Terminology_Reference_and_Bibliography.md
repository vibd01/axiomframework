# AXIOM v0.3 Terminology Reference and Bibliography

**Atomic eXpression of Intent and Outcome Management**

Informative companion to the v0.3 working draft | December 15, 2026

## Purpose and how to use this reference

This document explains the existing AXIOM vocabulary. It is not a new Specification, a terminology change proposal, an approval record or a conformance standard. The names, meanings, aliases, relationship identifiers and reference states of AXIOM v0.3 are retained. The original Specification (Publication 04) and Conformance Standard (Publication 05) remain authoritative for requirements within the working draft. All examples are fictional or illustrative, not evidence of a real product or project.

Each artifact entry contains its original catalog purpose, minimum semantic content and example, followed by explanatory guidance about when to use it and distinctions from related concepts. The minimum content is not a complete machine-readable schema; registered project schemas determine exact fields, kinds and relationship constraints. Optional aliases are not permanent identities. State and disposition examples are not a new universal enumeration or state machine.

**Reading order:** start with Disposition and document decomposition, then the key vocabulary, artifact types, lifecycle activities, relationships, state dimensions, Task progress, governance and conformance. A source reference follows each entry or table. P01 through P08 identify the eight v0.3 publications in the bibliography at the end. AX-001 through AX-045 refer to clauses in P04.

The baseline is the December 15, 2026 editable v0.3 publication manuscripts supplied in the project release package. The live website was not independently checked for this companion document.

## Structural and Cognitive Primitives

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

Source note: Extends Framework sections 3, 5 and 7. See Specification AX-003 to AX-005 and AX-014.

## Memory levels and types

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

Source note: Illustrations extend the fictional journey in Framework section 8. See Publication 08, sections 2 and 3.

## From Memory to Context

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

Source note: Extends Framework sections 4, 6, 8 and 9. See Publication 08, sections 4 to 9.

Additional reference: Publication 08, AXIOM-CMM, v0.3, sections 1 to 11. See also the CMM sections of Publications 04 and 05.


## 1. Disposition and document decomposition

**Disposition** means the documented result of handling a particular subject, decision or event. The precise meaning depends on what is being handled. It is not a fourth artifact kind, a universal state, or a particular kind of Source. The Specification uses the term in multiple contexts, each explained below and in the catalog.

### Source, source locator, provenance and disposition

| Term | What it answers | Example |
| --- | --- | --- |
| Source | Where did this information come from? | A customer interview transcript, a PRD, or a dated support report. |
| Source locator | Where exactly in the source is the relevant information? | PRD revision 3, section 2, paragraph 4. |
| Provenance | What is the origin and recorded history of this information or revision? | Interview source, original passage, author of the proposed artifact and creation time. |
| Disposition | How was this relevant piece of information accounted for? | It was mapped to two Requirement artifacts, or it remains unresolved. |
| Inference | What conclusion was drawn from the information, and why? | Several interviews indicate difficulty cancelling outside office hours. |
| Artifact | What identifiable unit of information, intent, work, decision or evidence was recorded? | A proposed Need to cancel without contacting support. |

These concepts complement one another. Source identifies the origin of information; disposition accounts for what happened to a material statement. Provenance preserves the origin and history. Inference is an interpretation, not the source text itself.

### Source statement dispositions

AX-015 explicitly specifies five categories of accounting for each material source statement within scope. AX-016 separates completeness of source accounting from correctness of interpretation and readiness for delivery.

| Existing v0.3 category | Meaning | Fictional example |
| --- | --- | --- |
| mapped to one or more artifacts | The source statement is represented by one or more identifiable artifacts. | "Customers must be able to cancel online" is represented by a proposed Requirement; multiple independently changeable obligations may be split into separate records. |
| retained as context | The information remains relevant background but is not established as a separate obligation. | "The current process uses telephone support." The context remains available for understanding the problem. |
| deferred | The information is recorded for possible future consideration, with the relevant decision/basis. It is not discarded or accepted work. | "Online rescheduling may be considered in a later release." |
| excluded with rationale | The information is not within the declared scope, and the reason is recorded. Exclusion cannot erase a source or waive a mandatory obligation. | A statement about a separate product is outside the cancellation project's scope. |
| unresolved | The meaning, applicability or decision is not yet established. Clarification or review remains necessary. | "Cancellation should be fast" lacks an agreed evaluation criterion. |

These are categories of source statement accounting, not a global artifact lifecycle. The fact that every statement is accounted for does not prove that the proposed artifacts are correct, approved, implemented, verified or ready.

### How to infer an artifact from a document

Consider a fictional document containing the following statements:

1. "Cancellation-related support contacts appear to have increased."
2. "The recorded support log contains 42 cancellation-related requests in the pilot period."
3. "Allow customers to cancel online rather than calling support."
4. "Customers must be able to cancel only their own eligible appointments."
5. "We might consider rescheduling later."

A Document View can show each original statement and its Source and locator. A Decomposition View can show the reasoned interpretation at every node, while a Knowledge View can show the resulting proposed artifacts and their valid relationships. These views are educational representations, not three kinds of artifacts.

| Statement | Proposed artifact or handling | Reasoning and distinction | Disposition |
| --- | --- | --- | --- |
| 1 | Signal | An apparent change that may warrant investigation; it is uncertain. | mapped |
| 2 | Observation | A recorded count for a defined period; identify method and source. Do not claim a trend from a single count. | mapped |
| 3 | Idea, possibly a Need after review | In this fictional context the sentence is a suggestion, not an approved obligation. If its source and authority establish a binding obligation, a Requirement may instead be appropriate. Review the intended need separately. | mapped to proposed artifact(s), subject to interpretation |
| 4 | Requirement and possibly separate Business Rule | The obligation restricts who can cancel and under what conditions. Review whether separate independently changeable obligations or rules are appropriate. | mapped to proposed artifact(s) |
| 5 | Idea retained for consideration, or deferred source statement | A possible future capability is not in the accepted scope unless authorized. | deferred, if a review decision sets it aside |

Each mapped artifact retains traceability to exact source information where feasible. An inferred or proposed item must be identified as such; the reasoning explains **why that kind of artifact is appropriate**, not that the inference is automatically true. A visual tree can help navigate the document and candidate artifacts, but a parent/child drawing does not itself assert a stored relation. Relationship direction, revision and meaning still apply.

### Disposition in other AXIOM contexts

| Subject | Meaning of disposition in that context | Examples or constraints | Source |
| --- | --- | --- | --- |
| Signal | Decision about how to respond to an indication. | Pursue, monitor, defer or dismiss; preserve basis and authority where required. Investigation is a possible Task, not an automatic commitment. | P04 §3, AX-043; P05 L05 |
| Change Proposal | How the proposed change is handled or decided. | Illustrative: under review, accepted or rejected with rationale and impact. AXIOM does not impose a universal set of Change Proposal states in v0.3. | P04 §3, AX-021 |
| Bug or Defect | How an observed discrepancy is being handled. | Illustrative: investigation needed, corrective Task identified, or resolved after appropriate verification. Task closure alone cannot establish resolution. | P04 §3, AX-025 |
| Support Issue | How a customer support problem is addressed. | Illustrative: assistance provided, escalated, or pending investigation. Retain affected scope. No universal enum is specified. | P04 §3 |
| Task attempt or activity | Recorded outcome of a particular attempt, retry, interruption or action. | Illustrative: stopped because required input was unavailable, completed with an output, or failed with an error. Attempt outcome is independent of Task acceptance. | P04 AX-026; P06 §3; P05 A03 |
| Task closure or cancellation | How the work ended and the applicable reason, decision and history. | Closed retains outputs and applicable history; cancelled is an authorized terminal transition in the reference progression. Neither erases prior events. | P04 §10 |
| Verification Record | Explicit evaluation result or statement that evaluation did not occur. | pass, fail, inconclusive, not_run. not_run is not an observed evaluation or an evaluates assertion. | P04 AX-029, §6 |
| Evidence applicability | Assessment of whether earlier evidence still applies to current conditions. | Mark stale or exclude if applicability cannot be established; historical evidence remains preserved. Reuse requires justification and authority. | P03 principle 13; P04 AX-022 |
| Change impact | Reviewed result of assessing a candidate impact. | Identify actual impact, unresolved questions, owners and follow-up. A graph candidate is not necessarily actual impact. | P04 AX-021; P05 G02 |
| Gate | Authorized decision required under the relevant policy. | A readiness check can identify whether conditions are satisfied; a policy-bound decision authorizes the transition when required. | P04 §3, AX-042 |
| Conformance assessment | Overall profile result, nonconformities and conditions for retesting. | Not a substitute for per-test results; missing mandatory evidence is not a pass. | P05 §6 |
| Retirement transition | Recorded result of the actual retirement transition and its incomplete or continuing obligations. | Partial or failed retirement is recorded and reconciled; planned retirement is not actual discontinuation. | P04 §8, AX-045 |
| Data disposition | Applicable requirements for handling data during retirement. | Retention, lawful deletion, redaction, transfer or other handling as applicable; these examples are not a prescribed enum. | P04 AX-038, AX-045; P05 L06; P06 §5; P07 §2 |

The term is deliberately contextual. AXIOM v0.3 does not define one shared list of disposition values for every artifact type. Where the Specification establishes a specific set, retain it. Elsewhere the project schema and applicable policy govern the recorded values. No new values in this reference are normative.

## 2. Foundational vocabulary


### Artifact

**Specification definition:** A persistent, identifiable representation of information, intent, work, a decision or evidence.

**Explanation:** The basic identifiable record, whether it represents research, intent, work, a decision or evidence. An artifact is not merely a document or file boundary.

*Source: P04 §2.*


### Artifact type

**Specification definition:** The registered semantic category of an artifact, with defined purpose, permitted kinds, payload constraints and relationship rules.

**Explanation:** Answers what the record means, such as Requirement, Signal or Test Case. The registered schema governs its allowed kinds and required content.

*Source: P04 §2.*


### Artifact kind

**Specification definition:** The organization of an artifact as an Atom, Molecule or Composition.

**Explanation:** Answers how the information is organized, independently of its semantic type. A Requirement may be an Atom; a registered Feature may be a Molecule.

*Source: P04 §2.*


### Atom

**Specification definition:** An artifact representing one coherent unit that can be independently governed.

**Explanation:** The smallest independently governable coherent unit for its purpose. A complete Use Case may include alternative flows; separate independently changeable obligations, not every sentence.

*Source: P04 §2.*


### Molecule

**Specification definition:** A reusable artifact grouping related Atoms to express one coherent purpose.

**Explanation:** References related Atoms as a coherent reusable grouping. The member records retain identity and revisions. A Molecule contains Atoms, not other Molecules.

*Source: P04 §2.*


### Composition

**Specification definition:** A structured, ordered representation of Atoms, Molecules and, where applicable, nested Compositions for a defined audience or scope.

**Explanation:** References Atoms, Molecules and permitted nested Compositions in an ordered representation. A PRD can be generated from a Composition; it is not a competing canonical source.

*Source: P04 §2.*


### Identity

**Specification definition:** The permanent reference that distinguishes an artifact within its declared exchange scope, independent of mutable location or classification.

**Explanation:** A stable permanent reference independent of title, path and owner. A different revision does not necessarily mean a different artifact.

*Source: P04 §2.*


### Alias

**Specification definition:** An optional unambiguous human-readable name in a declared scope; it does not replace permanent identity in accepted references.

**Explanation:** An optional human-readable name, such as REQ-01, unambiguous in its stated scope. Not a replacement for permanent identity in accepted references.

*Source: P04 §2.*


### Revision

**Specification definition:** An immutable representation of an artifact at a defined point in its history.

**Explanation:** A committed representation at a particular point in the artifact's history. A change creates a new revision, with parent reference(s), rather than altering committed history.

*Source: P04 §2.*


### Baseline

**Specification definition:** A selected set of exact artifact and implementation revisions controlled as a unit.

**Explanation:** A selected exact revision set controlled together. A Release identifies an accepted baseline. A proposed baseline does not automatically constitute a Release. Metric baseline is a different use of the word.

*Source: P04 §2.*


### Relationship

**Specification definition:** A registered assertion made by a source artifact about a target artifact. Material accepted references resolve to exact revisions.

**Explanation:** A directional assertion with registered meaning between identified artifacts; e.g. a Test Case plans_evaluation_of a Requirement. Historical reference endpoints remain exact.

*Source: P04 §2.*


### Actor

**Specification definition:** A human, AI agent or automated system participating in an activity. For material work and authority decisions the accountable actor is identified, not inferred from a persona or title.

**Explanation:** An identified human, AI agent or automated system participating in work or a decision. A role or a Persona does not authenticate an Actor.

*Source: P04 §2.*


### Interaction actor

**Specification definition:** The participant in a product interaction, described at the appropriate level of abstraction, such as a customer or external service. A User Story or Use Case need not identify a particular authenticated individual.

**Explanation:** The participant as described in a product interaction, such as a booked customer or external service. It need not name an actual authenticated person in a Use Case.

*Source: P04 §2.*


### Persona

**Specification definition:** A representation of target user context. It describes a user group or representative user, not authenticated participant identity or authority.

**Explanation:** A representation of target user context, not a live participant or authorization record. Defined again as a standard artifact type in section 3 of the Specification.

*Source: P04 §2.*


### Role

**Specification definition:** Defined responsibilities, input and output boundaries, and authority constraints that an eligible actor may fulfill. Role prose alone does not enforce permissions.

**Explanation:** A contract for responsibilities and boundaries. Actual permission enforcement is independent of the Role description; see the Role artifact entry.

*Source: P04 §2.*


### Owner

**Specification definition:** The accountable role or principal responsible for an artifact or decision. Ownership is not necessarily authorship or unrestricted approval authority.

**Explanation:** The accountable role or principal responsible for the particular artifact or decision. Ownership does not automatically grant all authoring or approval rights.

*Source: P04 §2.*


### Author

**Specification definition:** The principal responsible for recording or proposing a particular revision. Authorship is part of provenance, not approval.

**Explanation:** The principal who records or proposes a specific revision. Authorship is provenance, not acceptance or permission to act.

*Source: P04 §2.*


### Authority

**Specification definition:** The applicable permission to make a decision or perform an action, established by policy and enforceable identity and capabilities where required.

**Explanation:** The permission to perform an action or make a decision under applicable policy, established using actual enforcement and authenticated identity where required.

*Source: P04 §2.*


### Deliverable

**Specification definition:** An output of work, such as an artifact revision, implementation or native document. The output is not automatically accepted.

**Explanation:** An output of work, such as a proposed artifact revision, code or native file. Submission and authorized acceptance are distinct.

*Source: P04 §2.*


### Verification

**Specification definition:** An activity that evaluates an obligation against an appropriate method and observable criterion.

**Explanation:** The activity of evaluating an obligation using an appropriate method and observable criterion. Record the actual evaluation separately from the planned test.

*Source: P04 §2.*


### Verification Record

**Specification definition:** An artifact recording an actual evaluation, exact subjects, applicable conditions, actual result and evidence.

**Explanation:** The artifact recording actual evaluation or an explicitly not-run result. See AX-029 and the catalog entry; passing does not imply approval.

*Source: P04 §2.*


### Evidence

**Specification definition:** Identifiable information supporting a claim or evaluation, with provenance and applicable integrity metadata.

**Explanation:** Information that supports a claim or evaluation with appropriate provenance and integrity. Its current applicability and adequacy must be assessed.

*Source: P04 §2.*


### Approval

**Specification definition:** An authorized decision under a defined policy about an identified subject.

**Explanation:** A policy-bound authorized decision about an exact subject. A passed check, author statement or Task completion cannot substitute for approval.

*Source: P04 §2.*


### Approval Record

**Specification definition:** An artifact recording the approval decision, exact subject, authority, applicable policy and supporting authentication information.

**Explanation:** The identifiable artifact that records an actual authorized decision and authentication information; it binds the exact subject and digest.

*Source: P04 §2.*


### Release

**Specification definition:** An artifact identifying an accepted baseline and associated outputs.

**Explanation:** An accepted baseline and associated outputs, not a deployment. See catalog and AX-032.

*Source: P04 §2.*


### Deployment

**Specification definition:** An artifact recording actual delivery of a release to a target environment, with result and time.

**Explanation:** The actual delivery event/result for a particular Release and environment. See catalog and AX-032–033.

*Source: P04 §2.*


### Outcome

**Specification definition:** A realized effect or result in the customer, business or operational context. Not a standalone standard artifact type in v0.3. Represent intent, measurement, interpretation and follow-up using the appropriate distinct artifacts.

**Explanation:** A realized effect in customer, business or operational context. A successful delivery may still miss its Objective. Outcome is not a standalone v0.3 artifact type.

*Source: P04 §2.*


### View

**Specification definition:** A representation derived from identified artifact revisions and, where applicable, authorized state records. It is not a competing authoritative copy.

**Explanation:** A derived presentation of exact referenced records and applicable authorized state; generated documentation, list and graph are examples. It does not replace canonical records.

*Source: P04 §2.*


### Signal

**Specification definition:** An identifiable indication of a condition, change, event or pattern that may warrant attention.

**Explanation:** A possible indication worth attention; uncertainty and disposition matter. See the artifact entry and AX-043.

*Source: P04 §2.*


### Idea

**Specification definition:** A conceived possibility, not yet a commitment or established opportunity.

**Explanation:** A possibility before commitment, possibly independent of a Signal. See AX-043 and the artifact entry.

*Source: P04 §2.*


### Task

**Specification definition:** A bounded assignment with purpose, inputs, permitted scope, deliverables, dependencies, criteria, role and authority.

**Explanation:** A bounded assignment of permitted work, exact inputs and expected output. Identity persists across eligible contributors and retries; see AX-025–026.

*Source: P04 §2.*


### Task history

**Specification definition:** Auditable, attributable records of material participation, attempts, transitions and outcomes linked to a Task. History entries are records, not a fourth artifact kind or a standalone Execution type.

**Explanation:** An auditable set of attributable material events and attempts associated with the Task. It preserves prior attempts; it is neither an additional artifact kind nor standalone Execution type.

*Source: P04 §2.*


### Bug

**Specification definition:** A discrepancy between expected and observed software behavior. Corrective work is a Task.

**Explanation:** A software-specific observed discrepancy. Investigating or correcting it is a Task; Task closure alone does not establish resolution.

*Source: P04 §2.*


### Defect

**Specification definition:** A broader discrepancy in a product or deliverable; Bug is the software-specific type. Do not create duplicate authoritative records for the same discrepancy.

**Explanation:** A general product/deliverable discrepancy. Bug specializes the concept. Avoid two competing records for the same discrepancy.

*Source: P04 §2.*


### Workflow

**Specification definition:** A coordinated arrangement of activities and participants for a defined goal.

**Explanation:** A coordinated arrangement of activities for a goal. It can include Orchestration and Collaboration, with declared behavior and authority boundaries.

*Source: P04 §2.*


### Orchestration

**Specification definition:** A Workflow specification with coordination logic defined in advance. Runtime inputs may select permitted branches.

**Explanation:** A specification in which coordination logic is defined in advance; runtime inputs may choose allowed branches. It does not require a compiled language.

*Source: P04 §2.*


### Collaboration

**Specification definition:** A Workflow specification whose eligible participants dynamically determine coordination within predefined goals, authority, contracts and constraints.

**Explanation:** A specification in which eligible participants determine permitted coordination dynamically within agreed goals, contracts, authority and constraints.

*Source: P04 §2.*


### Retirement

**Specification definition:** The controlled cessation of a product or capability, including transition and residual obligations.

**Explanation:** Controlled discontinuation including transition and continuing obligations. Intent to retire and actual retirement are different.

*Source: P04 §2.*


### Retirement Record

**Specification definition:** An artifact recording actual retirement scope, result, evidence and residual obligations.

**Explanation:** The artifact representing actual retirement scope, result, evidence and residual obligations. It is not the retirement plan.

*Source: P04 §2.*


### PESTLE

**Specification definition:** An optional external-environment lens: political, economic, social, technological, legal and environmental factors. AXIOM governs the response, not the external environment.

**Explanation:** Optional lens for considering Political, Economic, Social, Technological, Legal and Environmental factors. It is not the AXIOM lifecycle, an artifact type or the only source of Signals.

*Source: P04 §2.*


## 3. Standard artifact types

The following catalog preserves all 83 named types in P04 §3 and their optional alias prefixes. Entries are grouped by the original catalog areas, not a required linear lifecycle. The source purpose, minimum content and example are reproduced from the AXIOM v0.3 manuscript. The explanatory context is informative.


### Sensing and discovery


#### Signal (SIG)

- **Purpose:** Identify an indication that may warrant attention.
- **Minimum content:** Indication, origin, detection time where known, context, basis, uncertainty, disposition; see AX-043.
- **Illustrative example:** Rising cancellation-related support contacts warrant investigation.
- **Application and distinctions:** Use when a change, event or pattern may deserve attention, whether detected through research or during operations. Record uncertainty and the decision about what to do next. A Signal is not necessarily a verified fact, a Problem or a commitment to build something.
- **Source:** P04 §3, Signal (SIG).


#### Idea (IDE)

- **Purpose:** Capture a conceived possibility before commitment.
- **Minimum content:** Possibility, beneficiaries or context, rationale and open assumptions; see AX-043.
- **Illustrative example:** Consider self-service cancellation outside business hours.
- **Application and distinctions:** Use to capture a possible future solution or direction while retaining assumptions. An Idea may arise without a Signal. It becomes an Objective, approved Requirement or Task only through the appropriate separate decisions and artifacts.
- **Source:** P04 §3, Idea (IDE).


#### Research Question (RQ)

- **Purpose:** Frame what needs investigation.
- **Minimum content:** Question and scope.
- **Illustrative example:** Why do customers struggle to cancel appointments?
- **Application and distinctions:** Use to define the question that research will answer and the boundaries of that inquiry. Do not put the assumed answer in the question. A Task performs the research; a Finding expresses the conclusion.
- **Source:** P04 §3, Research Question (RQ).


#### Source (SRC)

- **Purpose:** Identify where information comes from.
- **Minimum content:** Source identity, locator, date if known, retrieval and access context.
- **Illustrative example:** Fictional interview notes for the cancellation study.
- **Application and distinctions:** Use to identify the original information, not to reproduce it as an unquestioned requirement. A source locator identifies the relevant passage; a disposition records how that passage was accounted for. Source is distinct from Evidence, which supports a specific claim or evaluation.
- **Source:** P04 §3, Source (SRC).


#### Observation (OBS)

- **Purpose:** Record what was observed, distinct from interpretation or measurement definition.
- **Minimum content:** Observed assertion or value and source or method; measurement context and metric reference where applicable.
- **Illustrative example:** In a fictional pilot, median cancellation time is 75 seconds for the stated population.
- **Application and distinctions:** Use for what was actually seen, reported or measured, with the conditions and method. That a customer reported a problem is an observation, not proof that the reported cause is true. A Metric defines the measurement; a Finding or Insight interprets it.
- **Source:** P04 §3, Observation (OBS).


#### Finding (FND)

- **Purpose:** Express a reasoned conclusion from a basis.
- **Minimum content:** Conclusion, basis, limitations and confidence rationale.
- **Illustrative example:** Cancellation outside business hours presents friction.
- **Application and distinctions:** Use for a reasoned interpretation of recorded information. Explain how the basis supports the conclusion and where uncertainty remains. A Finding is not merely an Observation and need not be a causal conclusion.
- **Source:** P04 §3, Finding (FND).


#### Hypothesis (HYP)

- **Purpose:** State a proposition that can be challenged.
- **Minimum content:** Testable proposition and disconfirmation condition.
- **Illustrative example:** Self-service cancellation reduces customer effort; reject if the defined comparison does not improve.
- **Application and distinctions:** Use when a proposed explanation or expected effect can be tested. State what would count against it. Do not present the expected effect as established merely because a Hypothesis exists.
- **Source:** P04 §3, Hypothesis (HYP).


#### Experiment (EXP)

- **Purpose:** Define a method to evaluate a proposition.
- **Minimum content:** Method, population, measure and evaluation criterion.
- **Illustrative example:** Compare completion time for eligible users before and after self-service.
- **Application and distinctions:** Use to design a way to test a Hypothesis or other proposition. It defines the evaluation method, not the observed result. Record actual observations and evaluation evidence separately.
- **Source:** P04 §3, Experiment (EXP).


#### Problem (PRB)

- **Purpose:** Define the gap or difficulty affecting a population.
- **Minimum content:** Affected population, need or gap, and basis.
- **Illustrative example:** Customers with booked appointments cannot easily cancel outside office hours.
- **Application and distinctions:** Use to express the difficulty the affected group experiences, independent of the solution. A Need describes what the group requires; an Opportunity is a possible improvement; a Feature is a particular product function.
- **Source:** P04 §3, Problem (PRB).


#### Opportunity (OPP)

- **Purpose:** Identify a potential improvement worth considering.
- **Minimum content:** Opportunity, beneficiaries, rationale and uncertainty.
- **Illustrative example:** Offer self-service cancellation; adoption and effort reduction remain uncertain.
- **Application and distinctions:** Use to describe a potential benefit worth pursuing or researching, with uncertainty. Unlike a Problem, it focuses on possible improvement; unlike an Objective, it does not imply a chosen commitment.
- **Source:** P04 §3, Opportunity (OPP).


### Strategy and value


#### Objective (OBJ)

- **Purpose:** Define the outcome the initiative seeks.
- **Minimum content:** Desired outcome, owner and horizon.
- **Illustrative example:** Reduce customer effort to cancel during the pilot period.
- **Application and distinctions:** Use to establish the desired business, customer or operational outcome and the accountable owner. A Metric measures progress toward it. Completing a Task or releasing a Feature does not prove the Objective has been achieved.
- **Source:** P04 §3, Objective (OBJ).


#### Metric (KPI)

- **Purpose:** Define how an outcome or behavior is measured; not an observed measurement.
- **Minimum content:** Definition, unit, baseline, target, population, method, period and owner; see AX-034.
- **Illustrative example:** Median cancellation completion time in seconds for eligible users.
- **Application and distinctions:** Use to define the measurement consistently, including population, units and method. An Observation records an actual value. A target is a desired value, not a measured result; a baseline is a reference value for comparison in this context.
- **Source:** P04 §3, Metric (KPI).


#### Market Segment (MKT)

- **Purpose:** Identify a market population and its needs.
- **Minimum content:** Population, needs and scope.
- **Illustrative example:** Customers using scheduled appointment services.
- **Application and distinctions:** Use to describe a market group and its needs at the relevant scope. A Persona represents target user context; Market Segment identifies the population considered for strategy, positioning or offerings.
- **Source:** P04 §3, Market Segment (MKT).


#### Positioning (POS)

- **Purpose:** Describe intended differentiation for an audience.
- **Minimum content:** Audience, differentiation and basis.
- **Illustrative example:** Convenient independent appointment management for booked customers.
- **Application and distinctions:** Use to articulate how an offering is intended to differ for a particular audience. It is not proof of market perception. A Value Proposition describes the value offered; a Claim makes a scoped assertion requiring support.
- **Source:** P04 §3, Positioning (POS).


#### Value Proposition (VAL)

- **Purpose:** Describe promised value and its beneficiary.
- **Minimum content:** Promised value and beneficiary.
- **Illustrative example:** Convenient online appointment management for booked customers.
- **Application and distinctions:** Use to articulate why an offering is valuable and to whom. It explains intended or promised benefit rather than proving realized value. Commercial Claims and observed outcomes establish different things.
- **Source:** P04 §3, Value Proposition (VAL).


### Product definition


#### Persona (PER)

- **Purpose:** Describe target user context; not an authenticated actor or role.
- **Minimum content:** Target user context.
- **Illustrative example:** Maya represents customers with an existing booking and limited time to call support.
- **Application and distinctions:** Use to represent the context and characteristics of target users. A Persona may guide a User Story or design, but does not authenticate a real person, establish product permissions or authorize work.
- **Source:** P04 §3, Persona (PER).


#### Need (NEED)

- **Purpose:** Express a specific user or stakeholder need.
- **Minimum content:** Specific need and basis.
- **Illustrative example:** Cancel a booked appointment without contacting support.
- **Application and distinctions:** Use to capture a specific stakeholder need and its basis. A Need says what is required from the stakeholder's perspective; a Requirement expresses an independently governable obligation, possibly derived from that need.
- **Source:** P04 §3, Need (NEED).


#### Capability (CAP)

- **Purpose:** Describe an ability the product must provide.
- **Minimum content:** Ability purpose, scope and intended beneficiaries; member references when grouped.
- **Illustrative example:** Customers can manage their appointments independently.
- **Application and distinctions:** Use for an ability the product must provide, at a useful scope. A Capability can encompass several Features. It is not evidence that the product currently provides the ability, and differs from an actor's system permissions.
- **Source:** P04 §3, Capability (CAP).


#### Feature (FTR)

- **Purpose:** Describe a scoped product function or offering.
- **Minimum content:** Feature purpose, scope and intended beneficiaries; member references when grouped.
- **Illustrative example:** Self-service cancellation for eligible customers.
- **Application and distinctions:** Use for a scoped product function or offering. A Feature may group related Atoms if its registered schema permits that kind. A Feature is not the same as a Release or a Task that implements it.
- **Source:** P04 §3, Feature (FTR).


#### User Story (US)

- **Purpose:** Express a user's desired goal and value.
- **Minimum content:** Actor, goal and value.
- **Illustrative example:** As a customer with a booked appointment, I want to cancel online so that I do not have to contact support.
- **Application and distinctions:** Use to express a user's goal and why it matters. It captures intent, not all system behavior. A Use Case elaborates interaction; Requirements state independently governable obligations.
- **Source:** P04 §3, User Story (US).


#### Use Case (UC)

- **Purpose:** Describe a coherent goal-oriented interaction with a system.
- **Minimum content:** Goal, actors, preconditions, main flow, alternatives and outcome.
- **Illustrative example:** Authenticated customer selects an appointment, confirms an eligible cancellation and sees updated status; ineligible requests are denied.
- **Application and distinctions:** Use to specify a coherent interaction from preconditions through main and alternative flows to outcome. A complete goal-oriented flow may be one Atom; separate independently changeable obligations into identifiable records.
- **Source:** P04 §3, Use Case (UC).


#### Requirement (REQ)

- **Purpose:** State one independently governable obligation.
- **Minimum content:** Single obligation, subject, applicability and evaluation method.
- **Illustrative example:** The service shall permit authorized cancellation of eligible appointments.
- **Application and distinctions:** Use to state one obligation that can be evaluated and independently changed. Specify subject, applicability and method; approval and implementation must be separately demonstrated. A User Story is intent, a Business Rule constrains behavior.
- **Source:** P04 §3, Requirement (REQ).


#### Business Rule (BR)

- **Purpose:** Express a condition governing behavior or decisions.
- **Minimum content:** Condition, rule and effect.
- **Illustrative example:** Cancellation requires at least 24 hours' notice; otherwise the request is ineligible.
- **Application and distinctions:** Use to express conditional behavior or decision logic. A 24-hour cutoff rule can constrain several Requirements or Use Cases without duplicating the rule in each. A rule is not a test result or permissions grant.
- **Source:** P04 §3, Business Rule (BR).


#### Entitlement (ENT)

- **Purpose:** Define access to a capability under stated conditions.
- **Minimum content:** Actor or package, capability and conditions.
- **Illustrative example:** A booked customer may use self-service cancellation for their own eligible bookings.
- **Application and distinctions:** Use to define access to a capability for an actor or package under conditions. Distinguish what a customer is entitled to do from role authority and enforced authorization of a particular authenticated request.
- **Source:** P04 §3, Entitlement (ENT).


#### Acceptance Criterion (AC)

- **Purpose:** Identify an observable acceptance condition for a subject.
- **Minimum content:** Observable acceptance condition and subject.
- **Illustrative example:** An authorized eligible cancellation changes the booking status to cancelled.
- **Application and distinctions:** Use to define an observable condition for accepting a subject. The criterion is not a Test Case, actual verification or Approval Record; these may evaluate or authorize acceptance against the criterion.
- **Source:** P04 §3, Acceptance Criterion (AC).


### Experience and behavior


#### Journey (UJ)

- **Purpose:** Represent a participant's path toward a goal.
- **Minimum content:** Goal, participants and stages.
- **Illustrative example:** Find booking, request cancellation, receive confirmation.
- **Application and distinctions:** Use to describe a participant's progression toward a goal across relevant stages. A Journey may span multiple interactions or product surfaces. A Workflow specifies coordination, while a Journey expresses the participant's path.
- **Source:** P04 §3, Journey (UJ).


#### Stage (JS)

- **Purpose:** Describe a bounded part of a journey.
- **Minimum content:** Stage goal, entry conditions and exit conditions.
- **Illustrative example:** Review the cancellation request before confirming it.
- **Application and distinctions:** Use to identify a bounded part of a Journey with its own entry and exit conditions. This is not a universal product lifecycle stage or an artifact state such as approved.
- **Source:** P04 §3, Stage (JS).


#### Scenario (SC)

- **Purpose:** Describe an interaction or evaluation context.
- **Minimum content:** Context, actor and trigger.
- **Illustrative example:** Customer attempts cancellation shortly before the cutoff.
- **Application and distinctions:** Use to describe circumstances, actor and trigger for an interaction or evaluation. A Scenario is not automatically a test specification. A Playground scenario version is a separate use of the word, not the canonical Scenario artifact type.
- **Source:** P04 §3, Scenario (SC).


#### Interaction (IX)

- **Purpose:** Describe an actor action and the product's response.
- **Minimum content:** Actor, action and response.
- **Illustrative example:** Customer confirms; service displays the resulting booking status.
- **Application and distinctions:** Use to specify an actor's action and the product's response within an experience. It is more focused than a Use Case or Journey; an Interface supplies the surface on which it occurs.
- **Source:** P04 §3, Interaction (IX).


#### Experience (UX)

- **Purpose:** Express an experience-related obligation.
- **Minimum content:** Experience obligation. May be a requirement subtype as defined by the applicable schema.
- **Illustrative example:** The confirmation must be understandable without contacting support.
- **Application and distinctions:** Use to specify an experience-related obligation, not simply narrative about user experience. A registered schema may define it as a requirement subtype; it must still be identifiable and evaluable as defined.
- **Source:** P04 §3, Experience (UX).


#### Interface (UI)

- **Purpose:** Specify a user-facing or interaction surface.
- **Minimum content:** Surface, behavior and states.
- **Illustrative example:** Cancellation screen with loading, confirmation and ineligibility states.
- **Application and distinctions:** Use for a user-facing or interaction surface, its behavior and states. An Interface Contract specifies the operations and compatibility of a system interface; a visual mockup alone is not proof of implemented behavior.
- **Source:** P04 §3, Interface (UI).


#### Design Rule (DS)

- **Purpose:** Define an applicable design constraint.
- **Minimum content:** Applicable design constraint.
- **Illustrative example:** Status must be conveyed through readable text, not color alone.
- **Application and distinctions:** Use to state applicable design constraints reused across surfaces. For example, a status must be readable in text. Evaluate whether designs or implementation conform; do not mistake the rule for a design artifact itself.
- **Source:** P04 §3, Design Rule (DS).


#### Usability Finding (UR)

- **Purpose:** Record a usability issue or observed experience outcome.
- **Minimum content:** Observed issue or outcome, method and evidence.
- **Illustrative example:** A participant cannot identify the confirmation control during a fictional usability exercise.
- **Application and distinctions:** Use to record an observed usability outcome or problem and the evaluation basis. Distinguish the evidence from a proposed Experience obligation or a Task to fix the problem.
- **Source:** P04 §3, Usability Finding (UR).


#### Workflow (WF)

- **Purpose:** Specify a coordinated arrangement of activities for a goal; may reference Orchestrations and Collaborations.
- **Minimum content:** Goal, activity boundaries, role allocation, prerequisites, coordination and transition rules, outputs, completion, return and escalation paths; see AX-024.
- **Illustrative example:** Standard cancellation workflow with an optional exception collaboration.
- **Application and distinctions:** Use for an overall coordinated goal, participants and boundaries. A Workflow may represent organizational work or product behavior and may reference both Orchestration and Collaboration. Specify which behavior is being described.
- **Source:** P04 §3, Workflow (WF).


#### Orchestration (ORC)

- **Purpose:** Specify coordination logic determined before performance.
- **Minimum content:** Goal, triggers, referenced behavior, activities, transitions, conditions, dependencies, input and output contracts, errors and completion criteria; see AX-044.
- **Illustrative example:** Authorize, check cutoff, request customer confirmation, cancel and display confirmation; deny ineligible requests.
- **Application and distinctions:** Use when coordination logic is defined before execution, including permitted branches at runtime. Not necessarily compiled code. It is a specification of behavior, not proof of performance or the Task implementing it.
- **Source:** P04 §3, Orchestration (ORC).


#### Collaboration (COL)

- **Purpose:** Specify goal-directed coordination dynamically determined during performance.
- **Minimum content:** Goal, eligible participants, capabilities, contracts, authority, information constraints, escalation and termination criteria; see AX-044.
- **Illustrative example:** Customer, support representative and billing specialist resolve a permitted exception.
- **Application and distinctions:** Use when eligible participants decide permitted coordination during performance within predefined goals, contracts and authority. Dynamic coordination is not unlimited autonomy. Record consequential actual behavior separately.
- **Source:** P04 §3, Collaboration (COL).


### Architecture and engineering


#### Architecture Decision (ADR)

- **Purpose:** Record a technical decision and its rationale.
- **Minimum content:** Context, decision, alternatives, rationale and consequences.
- **Illustrative example:** Evaluate cancellation eligibility on the server rather than relying on the interface.
- **Application and distinctions:** Use to record a technical decision, alternatives and consequences. It makes rationale recoverable and can inform downstream design. A Decision may concern any domain; Architecture Decision is the technical catalog type.
- **Source:** P04 §3, Architecture Decision (ADR).


#### Domain (DOM)

- **Purpose:** Define a bounded area of system responsibility.
- **Minimum content:** Boundary, responsibilities and interfaces.
- **Illustrative example:** Appointment management domain.
- **Application and distinctions:** Use to define a bounded area of system responsibility and its interfaces. A Component realizes part of the system within or across those boundaries as appropriate; a Domain is not a folder or lifecycle classification by itself.
- **Source:** P04 §3, Domain (DOM).


#### Component (CMP)

- **Purpose:** Describe a system component and its responsibilities.
- **Minimum content:** Component purpose, responsibilities and dependencies.
- **Illustrative example:** Appointment service owns booking state transitions.
- **Application and distinctions:** Use to describe a system component's purpose, responsibilities and dependencies. Its description is not the actual implementation. An Implementation Binding identifies the exact implementation target satisfying an obligation.
- **Source:** P04 §3, Component (CMP).


#### Interface Contract (CTR)

- **Purpose:** Define a system interface and its semantics.
- **Minimum content:** Interface, operations, semantics and compatibility.
- **Illustrative example:** Cancellation operation and documented result semantics.
- **Application and distinctions:** Use to define a system interface's operations, meaning and compatibility expectations. It provides a contract for dependent components. It is distinct from the user-facing Interface type.
- **Source:** P04 §3, Interface Contract (CTR).


#### Data Model (DM)

- **Purpose:** Specify the structure and invariants of data.
- **Minimum content:** Data structure, invariants and constraints.
- **Illustrative example:** Appointment identity, owner, status and scheduled time.
- **Application and distinctions:** Use to record data structure, invariants and constraints. A schema may enforce structural constraints, but a Data Model can also specify semantic rules that require domain review or verification.
- **Source:** P04 §3, Data Model (DM).


#### Security Control (SEC)

- **Purpose:** Specify a security objective and protective mechanism.
- **Minimum content:** Control objective and mechanism.
- **Illustrative example:** Enforce booking ownership authorization on the server.
- **Application and distinctions:** Use to describe a protective objective and mechanism. A Risk describes the potential harm; a Mitigation describes a response; a Security Control specifies protection. An implementation and evidence are needed to demonstrate the control works.
- **Source:** P04 §3, Security Control (SEC).


#### Risk (RSK)

- **Purpose:** Describe a risk and its assessment basis.
- **Minimum content:** Risk scenario and likelihood and impact basis.
- **Illustrative example:** Unauthorized booking cancellation.
- **Application and distinctions:** Use to record potential adverse events and their likelihood and impact basis. A Risk is not an Incident that already occurred or a Bug that has been observed. Avoid unsupported precision in assessment.
- **Source:** P04 §3, Risk (RSK).


#### Mitigation (MIT)

- **Purpose:** Describe a response to an identified risk.
- **Minimum content:** Response and owner.
- **Illustrative example:** Enforce authorization checks and review negative cases.
- **Application and distinctions:** Use to describe a response that reduces or manages an identified risk, with an owner. A Task can implement the response; evidence demonstrates its effect. Risk acceptance and mitigation are not the same.
- **Source:** P04 §3, Mitigation (MIT).


#### Dependency (DEP)

- **Purpose:** Identify an external or internal dependency and its version constraints.
- **Minimum content:** Dependency identity and version constraints.
- **Illustrative example:** Supported version of an appointment service dependency.
- **Application and distinctions:** Use to identify a dependency and its applicable version constraints. The depends_on relationship represents a prerequisite assertion between records. An identified dependency does not establish that it has been satisfied.
- **Source:** P04 §3, Dependency (DEP).


#### Migration (MIG)

- **Purpose:** Specify a controlled transition of data or configuration.
- **Minimum content:** Preconditions, postconditions and recovery.
- **Illustrative example:** Migrate booking status data while preserving ownership and recovery.
- **Application and distinctions:** Use to plan a controlled transition of data or configuration, including recovery. Actual migration results and evidence must be distinguished from the plan. A specification-version migration also preserves historical identities and explicit mappings.
- **Source:** P04 §3, Migration (MIG).


#### Configuration (CFG)

- **Purpose:** Express a configuration obligation for an environment.
- **Minimum content:** Configuration obligation and environment scope.
- **Illustrative example:** Enable the approved cancellation policy in the intended environment.
- **Application and distinctions:** Use to express a configuration obligation for a specific environment. An active setting observed in an environment is a different fact. Implementation and deployment records must establish what was actually applied.
- **Source:** P04 §3, Configuration (CFG).


#### Task (TASK)

- **Purpose:** Define bounded work to be performed and evaluated.
- **Minimum content:** Objective, inputs, scope, deliverables, role, dependencies, criteria, authority; assignment and material activity history per AX-025 and AX-026.
- **Illustrative example:** Implement booking ownership authorization against the approved requirement.
- **Application and distinctions:** Use for scoped work with inputs, permitted writes/actions, role, authority, criteria and deliverables. Retain identity through retries and reassignment. Task history records performance; a completed task is not automatically accepted work.
- **Source:** P04 §3, Task (TASK).


#### Implementation Binding (IMP)

- **Purpose:** Bind an obligation to an immutable implementation target.
- **Minimum content:** Obligation references, immutable target revision, locator and scope of satisfaction.
- **Illustrative example:** Bind the authorization requirement to a specific service revision and operation.
- **Application and distinctions:** Use to identify exactly which implementation revision, location and scope realize an obligation. This makes traceability concrete. The binding is not itself proof of verification or authorization; coverage and evidence must be assessed separately.
- **Source:** P04 §3, Implementation Binding (IMP).


#### Change Proposal (CHG)

- **Purpose:** Describe a proposed governed change.
- **Minimum content:** Proposed changes, affected revisions, rationale, impact and disposition.
- **Illustrative example:** Propose changing the cancellation window from 24 hours to 2 hours.
- **Application and distinctions:** Use to propose changes to identified revisions with reason, scope, impact and disposition. Candidate impacts are leads for review, not confirmed impacts. Approval and actual implementation of the proposal are separate.
- **Source:** P04 §3, Change Proposal (CHG).


#### Defect (DEF)

- **Purpose:** Record a discrepancy in a non-software deliverable or a general defect not classified as a Bug.
- **Minimum content:** Expected and observed behavior or quality, affected subject and version, reproduction or assessment basis, severity basis and disposition.
- **Illustrative example:** A published help article contradicts the approved cancellation policy.
- **Application and distinctions:** Use for a discrepancy in a product or deliverable that is not classified as a software Bug, or a general defect at the applicable scope. Record expected versus observed result. A corrective Task is separate; avoid duplicate defect records.
- **Source:** P04 §3, Defect (DEF).


#### Bug (BUG)

- **Purpose:** Record incorrect software behavior; a software-specific Defect.
- **Minimum content:** Expected behavior, observed behavior, affected version, reproduction or investigation basis, severity basis, origin and disposition.
- **Illustrative example:** A different customer can cancel another customer's appointment.
- **Application and distinctions:** Use for observed incorrect software behavior, including affected version and discovery/evidence basis. A failed Task is not necessarily a Bug. Closing a corrective Task does not prove the Bug has been resolved.
- **Source:** P04 §3, Bug (BUG).


### Assurance and acceptance


#### Test Plan (TP)

- **Purpose:** Organize an evaluation strategy and its cases.
- **Minimum content:** Scope, strategy and cases.
- **Illustrative example:** Plan authorization, cutoff-boundary and confirmation evaluations.
- **Application and distinctions:** Use to organize evaluation strategy and relevant Test Cases. A plan does not demonstrate results. Its scope identifies which obligations or behavior will be evaluated.
- **Source:** P04 §3, Test Plan (TP).


#### Test Case (TC)

- **Purpose:** Specify a planned evaluation, not a result.
- **Minimum content:** Subject, preconditions, actions, expected result and evaluation criteria; see AX-028.
- **Illustrative example:** Attempt cancellation as a different customer; expect denial and unchanged booking state.
- **Application and distinctions:** Use to specify the planned evaluation, with an observable expected result. Use plans_evaluation_of to connect a planned evaluation to an obligation where applicable. Actual outcomes belong in a Verification Record.
- **Source:** P04 §3, Test Case (TC).


#### Verification Record (VFY)

- **Purpose:** Record an actual evaluation or an explicit not-run disposition.
- **Minimum content:** Subject and evaluation revisions, conditions, evaluator, disposition, evidence and limitations; see AX-029.
- **Illustrative example:** Illustrative verification: unauthorized request denied under recorded conditions.
- **Application and distinctions:** Use to record evaluation against exact subjects and conditions, including the result and supporting evidence, or explicitly record not_run. A passing record is not the same as a policy-bound Approval Record.
- **Source:** P04 §3, Verification Record (VFY).


#### Evidence (EV)

- **Purpose:** Identify information supporting an evaluation or claim.
- **Minimum content:** Source, locator, digest where applicable, and provenance.
- **Illustrative example:** Identified test output supporting the recorded authorization result.
- **Application and distinctions:** Use to identify the information substantiating a claim, evaluation or recorded result with provenance and integrity where applicable. The mere existence of Evidence does not establish its relevance, quality or current applicability.
- **Source:** P04 §3, Evidence (EV).


#### Audit Finding (AUD)

- **Purpose:** Record an observation evaluated against an audit criterion.
- **Minimum content:** Criterion, observation and evidence.
- **Illustrative example:** Review identifies an incomplete approval record in a fictional baseline.
- **Application and distinctions:** Use for an observation assessed against an audit criterion. Record criterion and evidence, not just an opinion. A corrective action or exception requires a separate decision and relevant work.
- **Source:** P04 §3, Audit Finding (AUD).


#### Exception (EXC)

- **Purpose:** Record a scoped authorized exception to an obligation.
- **Minimum content:** Obligation, rationale, scope, approver, expiry and compensating controls.
- **Illustrative example:** A permitted temporary exception to a non-mandatory internal review condition.
- **Application and distinctions:** Use for an authorized, scoped departure from an obligation when policy permits. Record authority, expiry and compensating controls where applicable. An Exception never turns a failed or unrun check into a pass.
- **Source:** P04 §3, Exception (EXC).


#### Approval Record (APR)

- **Purpose:** Record an authorized decision about an exact subject.
- **Minimum content:** Subject revision and digest, decision, actor, policy, scope, timestamp and authentication evidence.
- **Illustrative example:** Approval of a particular proposed requirement revision under the applicable policy.
- **Application and distinctions:** Use to record an authenticated authorized decision about an exact revision, digest, policy and scope. Unlike a passing Verification Record, it establishes the decision of an authorized approver. Approval does not follow edited revisions.
- **Source:** P04 §3, Approval Record (APR).


### Release, operations and support


#### Build (BLD)

- **Purpose:** Identify a produced build output and its provenance.
- **Minimum content:** Build inputs, output digest and provenance.
- **Illustrative example:** Immutable service build from a specified source revision.
- **Application and distinctions:** Use for a produced output and its immutable identity and provenance. A Build is neither an accepted Release nor a record of deployment. An output may be produced without acceptance.
- **Source:** P04 §3, Build (BLD).


#### Release (REL)

- **Purpose:** Identify an accepted baseline and its associated outputs.
- **Minimum content:** Exact member reference set, build or deliverables, applicable policies, verification, exceptions and acceptance decisions; see AX-032.
- **Illustrative example:** Release identifies the approved cancellation obligations, service build and current evidence.
- **Application and distinctions:** Use to identify the exact approved baseline and its associated outputs. Release owns includes membership links. It does not itself prove deployment or measured customer value.
- **Source:** P04 §3, Release (REL).


#### Deployment (DPL)

- **Purpose:** Record actual delivery of a Release to an environment.
- **Minimum content:** Exact Release, target environment, immutable output reference, actor, time, result; see AX-032 and AX-033.
- **Illustrative example:** Illustrative delivery of the cancellation release to a named environment.
- **Application and distinctions:** Use for actual delivery of an exact Release to a named environment, with result and time. The deploys relation points from Deployment to Release. A failed deployment is still recorded; acceptance does not establish deployment.
- **Source:** P04 §3, Deployment (DPL).


#### Rollback (RBK)

- **Purpose:** Specify a controlled recovery procedure.
- **Minimum content:** Preconditions, recovery steps and validation.
- **Illustrative example:** Restore the previous supported release and verify booking state.
- **Application and distinctions:** Use for a controlled recovery procedure, such as restoring a prior Release. Distinguish the planned procedure from actual rollback execution and evidence. Do not infer recovery success from the existence of a plan.
- **Source:** P04 §3, Rollback (RBK).


#### Runbook (RUN)

- **Purpose:** Define an operational response procedure.
- **Minimum content:** Trigger, procedure, permissions and escalation.
- **Illustrative example:** Investigate elevated cancellation failures using authorized actions.
- **Application and distinctions:** Use for an operational response procedure under defined permissions, such as incident investigation. A Runbook is not an Incident or evidence that the procedure ran; actual activity and results must be recorded appropriately.
- **Source:** P04 §3, Runbook (RUN).


#### Service Level Objective (SLO)

- **Purpose:** Define a service-level objective for an indicator.
- **Minimum content:** Indicator, objective, window and scope.
- **Illustrative example:** Target successful cancellation operation availability over a defined window.
- **Application and distinctions:** Use for an objective of a defined service indicator over a defined scope and time window. It is not measured service performance. Observations and applicable metrics show actual performance.
- **Source:** P04 §3, Service Level Objective (SLO).


#### Monitoring (MON)

- **Purpose:** Define what is monitored and how to respond.
- **Minimum content:** Monitored indicator or signal condition, response and owner.
- **Illustrative example:** Monitor cancellation operation errors and notify the operations owner when threshold is exceeded.
- **Application and distinctions:** Use to specify what will be observed, thresholds/conditions where applicable, who owns response and what to do. A Monitoring record is not an Observation or an Incident; those describe actual facts or events.
- **Source:** P04 §3, Monitoring (MON).


#### Incident (INC)

- **Purpose:** Record an operational event and its impact.
- **Minimum content:** Event, impact, timeline and status.
- **Illustrative example:** Cancellation operation unavailable during a recorded fictional interval.
- **Application and distinctions:** Use for an operational event and actual impact, status and timeline. An Incident may involve Bugs or other causes. A Root Cause Finding is a separate assessed conclusion or hypothesis.
- **Source:** P04 §3, Incident (INC).


#### Root Cause Finding (RCA)

- **Purpose:** Express an assessed causal conclusion or hypothesis.
- **Minimum content:** Causal conclusion or hypothesis, basis and uncertainty.
- **Illustrative example:** Investigate whether a configuration change caused rejected cancellations.
- **Application and distinctions:** Use to capture an assessed explanation or causal hypothesis with uncertainty. Do not label it confirmed root cause without adequate basis. A Bug records discrepancy; an Incident records operational event and impact.
- **Source:** P04 §3, Root Cause Finding (RCA).


#### Support Issue (SUP)

- **Purpose:** Record a customer support problem and its scope.
- **Minimum content:** Problem, affected scope and disposition.
- **Illustrative example:** Customer asks for help cancelling inside the accepted cutoff.
- **Application and distinctions:** Use for a particular customer support problem, affected scope and disposition. A Support Issue can be resolved through authorized actions or lead to research or corrective work. Do not conflate it with feedback or a software Bug.
- **Source:** P04 §3, Support Issue (SUP).


#### Feedback (FBK)

- **Purpose:** Record contextual feedback from a source.
- **Minimum content:** Feedback, context, source and privacy treatment.
- **Illustrative example:** Customer suggests a shorter cancellation window.
- **Application and distinctions:** Use to preserve what a source communicated, its context and appropriate privacy treatment. Feedback can give rise to a Signal, Observation or Idea. It is not automatically factual proof, Requirement or approval.
- **Source:** P04 §3, Feedback (FBK).


#### Knowledge Item (KB)

- **Purpose:** Provide an applicable support answer.
- **Minimum content:** Support answer and applicability.
- **Illustrative example:** Explain the accepted cancellation policy for the relevant release.
- **Application and distinctions:** Use for a support answer and the conditions under which it applies. A Knowledge Item can explain an accepted policy for a specific Release. It is not the originating support request or a new policy by itself.
- **Source:** P04 §3, Knowledge Item (KB).


#### Insight (INS)

- **Purpose:** Express a measured inference supported by evidence.
- **Minimum content:** Measured inference, evidence and relevant uncertainty or limitations.
- **Illustrative example:** Observed cancellation time exceeds the 60-second target; causal explanation remains unknown.
- **Application and distinctions:** Use to interpret measured evidence, with uncertainty and limits. It differs from a raw Observation and the Metric definition; measured association alone does not establish causal effect.
- **Source:** P04 §3, Insight (INS).


#### Improvement Action (ACT)

- **Purpose:** Define the intended improvement response, not the work assignment.
- **Minimum content:** Action, rationale, owner and evaluation criterion; corrective work may be represented by Tasks.
- **Illustrative example:** Investigate and improve cancellation friction using the agreed success measure.
- **Application and distinctions:** Use to record an intended improvement response, rationale, owner and evaluation criterion. Tasks are the bounded assignments to perform the improvement. The Improvement Action is not evidence it was completed.
- **Source:** P04 §3, Improvement Action (ACT).


#### Retirement Record (RET)

- **Purpose:** Record actual discontinuation of a product or capability.
- **Minimum content:** Retired scope, date, decision, applicable release references, actual result, evidence and residual obligations; see AX-045.
- **Illustrative example:** Retire phone-only cancellation after verified migration and customer notice.
- **Application and distinctions:** Use only to record actual discontinuation scope, result, evidence and ongoing obligations. A retirement proposal or plan is represented with applicable decisions, requirements, Tasks and other artifacts. Partial or failed retirement is not actual complete cessation.
- **Source:** P04 §3, Retirement Record (RET).


### Commercialization


#### Pricing Rule (PRC)

- **Purpose:** Define conditions governing price.
- **Minimum content:** Price conditions.
- **Illustrative example:** Define whether an appointment package includes a cancellation fee.
- **Application and distinctions:** Use to define conditions governing price, such as fees or package discounts. A Pricing Rule specifies terms; observed revenue or invoices are different records or evidence.
- **Source:** P04 §3, Pricing Rule (PRC).


#### Package (PKG)

- **Purpose:** Define the included capabilities and entitlements.
- **Minimum content:** Capability and entitlement membership.
- **Illustrative example:** Booking package includes eligible self-service cancellation.
- **Application and distinctions:** Use to define the commercial bundle of capabilities and entitlements. A Package is not a Release; commercial availability claims need applicable product scope and evidence.
- **Source:** P04 §3, Package (PKG).


#### Campaign (CAM)

- **Purpose:** Define a commercial campaign and intended measures.
- **Minimum content:** Goal, audience and measures.
- **Illustrative example:** Inform booked customers about an available cancellation feature.
- **Application and distinctions:** Use to describe a commercial initiative, its audience, goal and intended measures. Do not equate campaign intent with observed uptake or proven value.
- **Source:** P04 §3, Campaign (CAM).


#### Claim (CLM)

- **Purpose:** Record a scoped assertion requiring support.
- **Minimum content:** Assertion, scope and evidence.
- **Illustrative example:** Eligible customers can cancel online in the identified available release.
- **Application and distinctions:** Use to record a scoped commercial assertion that requires support. It is not a roadmap promise represented as a current fact. Identify the relevant capability or obligation, exact release scope, evidence and limitations where applicable.
- **Source:** P04 §3, Claim (CLM).


### Governance


#### Policy (POL)

- **Purpose:** State a normative obligation and its applicability.
- **Minimum content:** Normative obligation and applicability.
- **Illustrative example:** Define the authority required to accept release changes.
- **Application and distinctions:** Use to state a governing obligation and its applicability. Policy defines authority, transitions or other constraints; actual enforcement and authorized decisions must be established separately.
- **Source:** P04 §3, Policy (POL).


#### Standard (STD)

- **Purpose:** Identify a referenced or locally defined rule set.
- **Minimum content:** Referenced or local rule set.
- **Illustrative example:** An applicable accessibility standard or internal rule set.
- **Application and distinctions:** Use to identify a referenced or locally defined rule set. Specify the applicable version and scope as appropriate. Naming a Standard does not establish conformance.
- **Source:** P04 §3, Standard (STD).


#### Decision (DEC)

- **Purpose:** Record a decision distinct from the activity that implements it.
- **Minimum content:** Decision, rationale, authority and alternatives.
- **Illustrative example:** Decide whether to investigate a shorter cancellation window.
- **Application and distinctions:** Use to record an intentional choice, its rationale, alternatives and authority. A Decision is not the Task that carries it out or an Approval Record with its precise authentication and subject binding.
- **Source:** P04 §3, Decision (DEC).


#### Role (ROLE)

- **Purpose:** Specify responsibilities and authority boundaries.
- **Minimum content:** Responsibility, authority, inputs and outputs; see AX-024.
- **Illustrative example:** Product Manager proposes product intent within defined authority.
- **Application and distinctions:** Use to define responsibilities, authority boundaries, inputs and outputs for eligible actors. A Role is not an authenticated person or actual permission grant. Enforce capabilities outside role descriptions.
- **Source:** P04 §3, Role (ROLE).


#### Gate (GATE)

- **Purpose:** Define criteria governing a decision or transition.
- **Minimum content:** Conditions, evidence and approval policy.
- **Illustrative example:** Release readiness criteria and required authorized disposition.
- **Application and distinctions:** Use to define the criteria, evidence and approval policy governing a decision or transition. A Gate evaluation checks criteria; an actual authorization must be separately established. For example, a passing review does not independently grant release or deployment permission.
- **Source:** P04 §3, Gate (GATE).


### Catalog index

| Catalog area | Types |
| --- | ---: |
| Sensing and discovery | 10 |
| Strategy and value | 5 |
| Product definition | 10 |
| Experience and behavior | 11 |
| Architecture and engineering | 16 |
| Assurance and acceptance | 7 |
| Release, operations and support | 15 |
| Commercialization | 4 |
| Governance | 5 |
| Total | 83 |


**Alphabetical index:** Acceptance Criterion, Approval Record, Architecture Decision, Audit Finding, Bug, Build, Business Rule, Campaign, Capability, Change Proposal, Claim, Collaboration, Component, Configuration, Data Model, Decision, Defect, Dependency, Deployment, Design Rule, Domain, Entitlement, Evidence, Exception, Experience, Experiment, Feature, Feedback, Finding, Gate, Hypothesis, Idea, Implementation Binding, Improvement Action, Incident, Insight, Interaction, Interface, Interface Contract, Journey, Knowledge Item, Market Segment, Metric, Migration, Mitigation, Monitoring, Need, Objective, Observation, Opportunity, Orchestration, Package, Persona, Policy, Positioning, Pricing Rule, Problem, Release, Requirement, Research Question, Retirement Record, Risk, Role, Rollback, Root Cause Finding, Runbook, Scenario, Security Control, Service Level Objective, Signal, Source, Stage, Standard, Support Issue, Task, Test Case, Test Plan, Usability Finding, Use Case, User Story, Value Proposition, Verification Record, Workflow.


## 4. Lifecycle activities

The activity names and governing questions come from P02 §4. They overlap and repeat. Governance, security, privacy, accessibility and constraints apply throughout; the sequence is an explanatory reading order, not a prescribed waterfall or universal workflow.


### Sensing

**Governing question:** What is changing?

**Application:** Detect and account for Signals from external or internal conditions, record their origin and uncertainty. This may happen throughout the lifecycle and does not imply a fixed first stage.

**Representative artifacts:** Signal, Source, Observation.

*Source: P02 §4; P06 §5.*


### Ideation and discovery

**Governing question:** What is worth investigating?

**Application:** Capture possibilities, frame Research Questions, investigate Sources and Observations, draw Findings and assess Problems, Opportunities or Hypotheses. Review before making commitments.

**Representative artifacts:** Idea, Research Question, Finding, Hypothesis, Experiment, Problem, Opportunity.

*Source: P02 §4; P06 §5.*


### Strategy

**Governing question:** What value should we pursue?

**Application:** Choose the desired Objective, define Metric and evaluate market context, intended positioning and value. A strategy choice is not implementation evidence.

**Representative artifacts:** Objective, Metric, Market Segment, Positioning, Value Proposition, Decision.

*Source: P02 §4; P06 §5.*


### Product definition

**Governing question:** Who needs what and what must the product satisfy?

**Application:** Express product intent as independently governed artifacts such as User Stories, Use Cases, Requirements, Business Rules and Acceptance Criteria. Preserve traceability and clarify ambiguity.

**Representative artifacts:** Persona, Need, Capability, Feature, User Story, Use Case, Requirement, Business Rule, Entitlement, Acceptance Criterion.

*Source: P02 §4; P06 §5.*


### Experience and behavior

**Governing question:** How should the product behave and be experienced?

**Application:** Describe participant Journeys, Interactions, Interfaces and behavior contracts. Orchestration and Collaboration express distinct coordination semantics. Evaluate usability and behavior.

**Representative artifacts:** Journey, Scenario, Interaction, Interface, Orchestration, Collaboration.

*Source: P02 §4; P06 §5.*


### Architecture

**Governing question:** How will obligations be realized?

**Application:** Determine how obligations will be realized by technical decisions, components, interfaces, models and controls. Preserve alternatives, risks and dependencies.

**Representative artifacts:** Architecture Decision, Component, Interface Contract, Data Model, Security Control.

*Source: P02 §4; P06 §5.*


### Realization

**Governing question:** What work must be done?

**Application:** Perform scoped work; produce implementation or non-code deliverables and bind them to exact obligations. Record work history separately from acceptance.

**Representative artifacts:** Task, Bug, Implementation Binding, Configuration, Migration.

*Source: P02 §4; P06 §5.*


### Assurance

**Governing question:** What has actually been demonstrated?

**Application:** Evaluate actual subjects and their applicable criteria, retain evidence and limitations, and record authorized approval decisions separately. Planning a test is not assurance of a result.

**Representative artifacts:** Test Case, Verification Record, Evidence, Approval Record.

*Source: P02 §4; P06 §5.*


### Release and delivery

**Governing question:** What was accepted and actually delivered?

**Application:** Identify the exact accepted baseline and outputs, apply Gate criteria, record actual Deployment, and plan or assess recovery as appropriate.

**Representative artifacts:** Build, Release, Deployment, Rollback.

*Source: P02 §4; P06 §5.*


### Commercialization

**Governing question:** What can we legitimately offer?

**Application:** Define pricing, packages, entitlements, campaigns and Claims with evidence supporting availability and behavior. Noncommercial scope can be explicitly inapplicable.

**Representative artifacts:** Package, Pricing Rule, Entitlement, Campaign, Claim.

*Source: P02 §4; P06 §5.*


### Operations and support

**Governing question:** What is happening in use?

**Application:** Observe operational behavior and customer feedback; record incidents, support issues, relevant releases and evidence. Maintain applicable support answers.

**Representative artifacts:** Monitoring, Incident, Support Issue, Feedback, Knowledge Item, Observation.

*Source: P02 §4; P06 §5.*


### Evolution

**Governing question:** What have we learned and what should change?

**Application:** Use measured outcomes, Signals, Insights and other evidence to propose improvements and assess changes across exact affected revisions. Preserve historical baselines.

**Representative artifacts:** Signal, Insight, Improvement Action, Change Proposal.

*Source: P02 §4; P06 §5.*


### Retirement

**Governing question:** How can we discontinue responsibly?

**Application:** Plan authorized transition, communication, continuity and data handling; record actual discontinuation separately with evidence and responsible owners of residual obligations.

**Representative artifacts:** Decision, Migration, Task, Verification Record, Retirement Record.

*Source: P02 §4; P06 §5.*


## 5. Canonical relationships

The direction in each example is from the source artifact making the assertion to its referenced target. "Source" in this context is graph direction, not necessarily the Source artifact type. Inverse navigation is derived. The accepted relationship must resolve exact material revisions; never redirect an old link to a later revision. Draft links may omit revision for discovery under AX-012. A visual tree may show relationships but cannot create assertions just by grouping cards. The registered project endpoint rules may narrow applicability, but cannot redefine canonical meanings.


### `derived_from`

**Canonical meaning:** The target is a material origin of the source intent or content. Derivation does not prove factual validity.

**Canonical direction:** Requirement → User Story.

**Application:** Use for the material origin of intent or content. A proposed Requirement can draw intent from a User Story. Do not infer correctness merely from lineage; not every artifact needs the same upstream chain.

*Source: P04 §6, AX-012–013.*


### `refines`

**Canonical meaning:** The source provides a more specific interpretation of upstream intent without unrelated obligations.

**Canonical direction:** Use Case → User Story.

**Application:** Use when a record gives a more specific interpretation of upstream intent without introducing unrelated obligations. Use Case refinement is not just copying a User Story.

*Source: P04 §6, AX-012–013.*


### `supported_by`

**Canonical meaning:** The source indication, finding, inference or claim has a reasoned basis in the target Source, Observation, Finding or other applicable supporting record.

**Canonical direction:** Finding → Observation.

**Application:** Use for the basis of a reasoned indication, inference or claim, such as a Finding supported by an Observation. Distinguish from evidenced_by, whose target is an identifiable Evidence record.

*Source: P04 §6, AX-012–013.*


### `evidenced_by`

**Canonical meaning:** The source claim, evaluation or recorded result is substantiated by an identifiable Evidence record.

**Canonical direction:** Verification Record → Evidence.

**Application:** Use to bind the substantiating Evidence record to a recorded evaluation, result or claim. Evidence must be applicable; a link alone does not establish a pass.

*Source: P04 §6, AX-012–013.*


### `addresses`

**Canonical meaning:** The source intent, solution or corrective Task addresses a target Need, Problem, Objective, Bug or Defect. It is not proof of resolution.

**Canonical direction:** Task → Bug.

**Application:** Use when intent, a solution or corrective Task addresses an identified Need, Problem, Objective, Bug or Defect. It shows the intended response, not proven resolution.

*Source: P04 §6, AX-012–013.*


### `contains`

**Canonical meaning:** The source Molecule or Composition references a member; Atom membership and acyclic containment follow AX-004.

**Canonical direction:** Feature Molecule → Requirement.

**Application:** Use for canonical referenced membership of a Molecule or Composition, not for Release membership. No copying of authoritative member text and no containment cycles.

*Source: P04 §6, AX-012–013.*


### `depends_on`

**Canonical meaning:** The source requires the target as a prerequisite or dependency. Mandatory dependency cycles are prohibited.

**Canonical direction:** Task → prerequisite Task.

**Application:** Use for a prerequisite or dependency; mandatory dependency cycles are forbidden. A visual arrangement in lifecycle order does not prove dependency.

*Source: P04 §6, AX-012–013.*


### `constrained_by`

**Canonical meaning:** The source must comply with the target obligation, rule, policy or constraint.

**Canonical direction:** Requirement → Business Rule.

**Application:** Use when a source must comply with an applicable rule or policy. A Requirement constrained by a cutoff Business Rule may need review if that rule changes.

*Source: P04 §6, AX-012–013.*


### `conflicts_with`

**Canonical meaning:** The endpoints have known or suspected incompatibility requiring assessment; store symmetric conflict once.

**Canonical direction:** Business Rule → incompatible Business Rule.

**Application:** Use when endpoints have a known or suspected incompatibility requiring assessment. It is symmetric, stored once, and can be navigated from either endpoint. A suspected conflict is not proof of a resolved contradiction.

*Source: P04 §6, AX-012–013.*


### `implements`

**Canonical meaning:** The source Implementation Binding realizes the target obligation or control within a declared scope.

**Canonical direction:** Implementation Binding → Requirement.

**Application:** The Implementation Binding, not a generic Task or a passed Test Case, realizes the identified obligation or control within declared scope. The binding identifies the exact implementation target; actual verification remains separate.

*Source: P04 §6, AX-012–013.*


### `plans_evaluation_of`

**Canonical meaning:** The source Test Case or registered evaluation specification plans evaluation of the target obligation or acceptance condition. No actual evaluation is asserted.

**Canonical direction:** Test Case → Requirement.

**Application:** Use for a Test Case or registered evaluation specification planning an evaluation of an obligation or criterion. Do not draw an actual-evaluation relation for a planned test.

*Source: P04 §6, AX-012–013.*


### `evaluates`

**Canonical meaning:** The source Verification Record identifies an obligation or criterion actually evaluated; its recorded disposition states the result. No pass is implied. For not_run use an explicit typed subject reference, not an evaluates assertion.

**Canonical direction:** Verification Record → Requirement.

**Application:** Use for a Verification Record of an actual evaluation, regardless of pass, fail or inconclusive. Do not assert evaluates for not_run; use an explicit typed subject reference instead.

*Source: P04 §6, AX-012–013.*


### `supersedes`

**Canonical meaning:** The source revision or artifact replaces an earlier subject, with recorded rationale. The relation does not itself authorize the replacement.

**Canonical direction:** Rule revision 2 → rule revision 1.

**Application:** Use to identify replacement with rationale, without changing or erasing earlier revisions. Approval is a separate authorized decision.

*Source: P04 §6, AX-012–013.*


### `includes`

**Canonical meaning:** The source Release or registered baseline record owns exact membership references to its constituent records. This is not Molecule containment.

**Canonical direction:** Release → Build.

**Application:** Use for exact membership owned by a Release or registered baseline, not for Molecule containment. Do not mutate older members when a later Release includes them.

*Source: P04 §6, AX-012–013.*


### `deploys`

**Canonical meaning:** The source Deployment records delivery of the target exact Release; its result and environment remain explicit.

**Canonical direction:** Deployment → Release.

**Application:** Use in the Deployment-to-Release direction for actual delivery records. Result and environment remain explicit. A Release is not proof of delivery.

*Source: P04 §6, AX-012–013.*


### `triggered_by`

**Canonical meaning:** The source Task, Defect, Bug or Improvement Action responds to an originating artifact or event.

**Canonical direction:** Task → Support Issue.

**Application:** Use for the origin of a Task, Bug, Defect or Improvement Action responding to an artifact or event. It identifies what prompted the response, not proof of resolution.

*Source: P04 §6, AX-012–013.*


## 6. States and outcomes

AXIOM v0.3 distinguishes multiple independent dimensions of state. A record may have an approved specification, work in progress, no current verification and no acceptance of a deliverable at the same time. The Specification requires independently represented dimensions where applicable, rather than a single "done" flag. Reference progressions are illustrative. A project declares its applicable transitions and authority; state changes identify actor or policy evaluation, subject revision, prior and new state, timestamp and basis. [P04 AX-017–020, §8]

### Specification maturity

This dimension expresses the status of the artifact's specification or intent, not the state of implementing it.

| v0.3 reference label | Meaning and example |
| --- | --- |
| draft | A proposed specification is being prepared or revised. Example: draft cancellation policy. |
| in_review | The specification is undergoing applicable review; approval is not yet established. |
| approved | Applicable authorized approval has established acceptance of the exact specification revision. An edited revision does not inherit it. |
| rejected | A proposed specification has not been accepted; it returns to draft via revision under the applicable policy. |
| superseded | An authorized event establishes replacement by another subject; history remains intact. The supersedes relation alone grants no authority. |
| retired | An authorized event removes the specification from applicable use; do not confuse this with actual product retirement. |

The latter two are authorized events affecting an approved specification in the reference progression. [P04 §8, AX-017–018]

### Realization

Realization describes whether and how the intended obligation or design has been put into practice. It applies beyond software implementation, such as a revised support procedure.

| v0.3 reference label | Meaning and example |
| --- | --- |
| not_started | Work to realize the obligation has not started. |
| planned | Realization has been planned. This alone does not authorize or complete the work. |
| in_progress | Work toward realization is underway. |
| submitted | The relevant implementation or deliverable has been submitted for evaluation; not automatically accepted. |
| implemented | The obligation has been realized in the applicable implementation scope, under project rules. Do not infer verification, acceptance or deployment from this label. |
| rejected or returned for revision | Submitted work requires rejection or revision under the applicable policy. The reference text describes these outcomes, not a mandatory additional enum. |

Example: a cancellation ownership Requirement is approved; a service revision implementing it is submitted; evaluation remains pending. [P04 §8, AX-017, AX-025, AX-028]

### Verification

| v0.3 reference label | Meaning and example |
| --- | --- |
| not_evaluated | No applicable evaluation has been established for the obligation or subject. |
| passed | Applicable evaluation supports a passing result for the identified subject and conditions. |
| failed | Evaluation establishes failure to meet the relevant criterion. |
| inconclusive | Evaluation does not establish a sufficiently supported result. Not a pass. |
| stale | Prior evidence is no longer established as applicable to the relevant revision set, method, policy or conditions. Retain historical evidence; review applicability. |

Exceptions are tracked separately. A valid exception may authorize an otherwise non-passing obligation under policy; it does not create a passing verification. [P04 §8, AX-022, AX-029–031]

### Evaluation disposition

This belongs to an individual Verification Record. It is distinct from the aggregate verification status or coverage classification.

| Exact AX-029 value | Meaning |
| --- | --- |
| pass | Actual evaluation demonstrates the relevant criterion under the recorded conditions. |
| fail | Actual evaluation demonstrates that the criterion was not met. |
| inconclusive | Evaluation occurred, but the result does not support a decisive pass or fail. |
| not_run | Explicit record that no evaluation occurred. Record disposition time and reason, with conditions and evidence only where applicable. No actual measured result or evaluates relation is asserted. |

Example: a Test Case expects an unauthorized cancellation to be denied. A Verification Record with pass establishes that evaluation result against exact recorded conditions; it does not authorize release. [P04 AX-029, AX-031, §6]

### Verification coverage

Coverage measures how applicable mandatory obligations are accounted for in the claimed accepted baseline. It is not the same as source coverage or the percentage of all Test Cases executed.

| AX-030 classification | Meaning |
| --- | --- |
| passed | All required evaluations for the applicable obligation have current passing evidence and the obligation is classified as passed under the rule. |
| failed | Required evaluation has a failed outcome. |
| stale | Required evidence is no longer established as applicable. |
| inconclusive | Required evaluation does not establish a decisive result. |
| not evaluated | Required evaluation has not been established. |
| excepted | A valid authorized exception applies under the classification rule; retain the underlying non-pass result separately. An exception never increases passing coverage. |

AX-030 requires denominator, exclusions, baseline and policy to be reported, counts each obligation once, identifies valid exceptions and retains underlying non-pass results. Unexcepted non-pass precedence is failed > stale > inconclusive > not evaluated. Otherwise classify as excepted if a valid exception applies, or passed if all required evaluations pass. The illustrative example in P04 is 68 passed, 8 failed, 12 stale, 7 not evaluated, 3 inconclusive and 2 valid exceptions out of 100 applicable obligations: passing coverage is 68%, not 70% or 100%. Release acceptance still depends on the applicable policy.

### Task progress

Task progress records the work lifecycle, independently of specification maturity, realization, verification and acceptance of other artifacts. The exact reference labels below are retained from P04 §10. A Task retains its identity across reassignment and retries; authorized scope changes require an applicable revision.



| State | Specification meaning | Example |
| --- | --- | --- |
| `proposed` | Need for work identified; not authorized merely by proposal. | Someone identifies the need to implement cancellation ownership checks; no authorization is implied. |
| `specified` | Inputs, scope, criteria and deliverables defined. | The Task identifies approved inputs or exploration scope, expected output, constraints and criteria. |
| `ready` | Mandatory prerequisites and authorization conditions satisfied. | The required API contract is available and the applicable permission and other mandatory prerequisites have been satisfied. |
| `assigned` | Eligible actor allocated. | An eligible contributor is assigned; the Actor identity and applicable Role are recorded. |
| `in_progress` | Work underway; material activity attributable. | The contributor is implementing the scoped change; attributable material activity is recorded. |
| `submitted` | Deliverables identified and immutable subject available. | An immutable service revision and expected deliverables are submitted for evaluation. |
| `under_verification` | Applicable evaluation underway against the submitted subject. | An evaluator runs or otherwise performs applicable evaluation against the exact submitted subject. |
| `accepted` | Authorized acceptance under applicable policy. | The authorized acceptance decision is made under policy; a passed test alone is not this state. |
| `closed` | Outputs and applicable history retained; disposition recorded. | Applicable outputs and history have been retained and the disposition is recorded. Closure does not prove a related Bug is resolved. |
| `blocked` | Reason and owner recorded; may return to ready. | A required contract or permission is unavailable; the reason and owner are recorded. The Task may return to ready. |
| `rejected` | Reason and owner recorded; returns to specified or revised work under policy. | The submitted deliverable fails required review; record reason and owner, and return to specified or revised work per policy. |
| `cancelled` | Authorized cancellation and disposition recorded; terminal under this reference progression. | An authorized decision ends the Task and records its disposition. It is terminal in this reference progression, not an erased Task. |


### Task history

AX-026 requires material attempts, retries, reassignments, interruptions and consequential actions to remain separately identifiable. Applicable records include the exact Task revision, Actor identity and type, Role revision, effective permissions, input revisions, environment/runtime reference, start and end times when known, outputs, errors and disposition. A project policy determines materiality, so routine actions need not each be a record. Keep authenticated attribution and integrity; do not retain secrets or require hidden reasoning. History entry identity is not a new artifact identity.

Illustration: Jeff starts a Task, is blocked by a missing contract, and later an eligible AI agent continues it. The Task identity remains constant. The first and second attempts retain distinct input revisions, actors and outcomes. A reviewer evaluates the submitted immutable output, and an authorized approver makes the separate acceptance decision.

Optional labels from v0.3:

| Label | Meaning |
| --- | --- |
| H-Task | Human assignment or contribution. |
| A-Task | AI agent assignment or contribution. |
| H-Bug | Bug discovered by a human. |
| A-Bug | Bug discovered by an AI agent. |
| T-Bug | Bug detected by a test. |

These describe classification, not additional artifact types, identity or authority. An agent running a test can yield both A-Bug and T-Bug. [P04 §10; P06 §3]

### Acceptance, release, deployment, outcomes and retirement

| Dimension | What it establishes | What it does not establish |
| --- | --- | --- |
| Acceptance | An authorized decision about an exact subject, scope and policy. | Completion, deployment or customer value by itself. |
| Release acceptance | Authorized acceptance of the exact baseline under the applicable Gate. Release membership belongs to the Release. | Actual deployment; separate deployment authority may be needed. |
| Deployment result | Actual delivery of an exact Release to an environment, with result, actor and time. Failed or ambiguous outcomes must be recorded and reconciled. | Market adoption, achieved Objective or successful rollback without evidence. |
| Measured outcome | Actual Observation under a Metric or documented qualitative method; interpreted separately, e.g. via Insight. | Causation from correlation alone. |
| Retirement result | Actual cessation scope, result, evidence and continuing obligations. Partial or failed retirement remains distinguishable. | An intent or plan to retire. |

No universal enum for these latter dimensions is specified in v0.3. A project declares applicable transitions and rules. [P04 AX-017–018, AX-032–035, AX-045]

### Example: one requirement, independent dimensions

Imagine that REQ-01 revision 2 (ownership authorization) is approved. TASK-01 is submitted, the implementation is submitted, and a Verification Record explicitly records not_run for the Test Case. The artifact specification is approved, Task progress is submitted, realization is submitted and verification is not_evaluated. No new deliverable acceptance or Release is established. After a real passing evaluation and authorized acceptance, a Release may identify the exact accepted revision set. Only an actual Deployment demonstrates delivery. A later Observation is needed to assess whether customer effort improved.

## 7. Identity, record representation and governance vocabulary

### Portable representation

| Term | Detailed explanation and use | Source |
| --- | --- | --- |
| Semantic atomicity | Organize an Atom around one coherent independently governable purpose. A record is not atomic merely because it is a short sentence or file. A Use Case can contain its necessary flows; separately changeable obligations must be identifiable. | P03 principle 02; P04 AX-003 |
| Semantic adequacy | Whether an artifact's meaning adequately captures the relevant intended obligation or purpose. Structural validation alone cannot establish correctness or completeness of meaning. | P04 AX-003, AX-016, AX-041 |
| Structural validation | Checks explicit form and rules, such as required fields, registered kinds, allowed relationship endpoints and exact reference resolution. It does not prove semantic adequacy or product correctness. | P04 AX-005, AX-009, AX-013, AX-041 |
| Artifact schema | A versioned definition of a type's allowed kinds, payload constraints and applicable relationships. The Specification catalog is not itself the entire machine-readable registry. | P04 AX-005, AX-008–009 |
| Registry | Registered type, schema and relationship rules used by an implementation; the project may adopt a subset and register extensions. Rules may narrow applicability but cannot redefine canonical relationships. | P04 AX-001, AX-005, AX-013 |
| Canonical record | The authoritative stored representation of an artifact revision. Views and rendered documents must not become competing authoritative copies. | P04 AX-008–014 |
| Canonicalization | The defined processing of JSON into the representation used for integrity calculation. The v0.3 digest procedure uses RFC 8785 as specified in AX-010. | P04 AX-010 |
| Digest | Content integrity fingerprint; AX-010 specifies SHA-256 over the canonical artifact record when used to bind approvals, baselines or verification, and an external file's byte digest where required. It does not authenticate an actor or confer approval. | P04 AX-010, AX-018 |
| Provenance | Recorded origin and history of an artifact or evidence, including author and creation time and applicable source and Task history references. Source, provenance and approval are distinct. | P04 AX-008, AX-015, AX-029 |
| Revision ancestry | Parent references between revisions of the same artifact. Branches may preserve competing proposals and merges record incorporated parents; ancestry cannot contain cycles. | P04 AX-007 |
| Accepted head | A reference/index to the currently accepted revision(s), maintained under authorized conflict-detecting transitions. It is not the canonical historical record and cannot silently erase alternate or accepted work. | P04 AX-011, AX-023 |
| Pinned revision | A reference to an exact revision rather than an unspecified/latest revision. Accepted obligations, baselines and evidence resolve material dependencies exactly. Historical links must not be redirected. | P04 AX-011–012 |
| Source and target | The source artifact makes the registered relationship assertion concerning the target artifact. This use of source refers to graph direction, not necessarily the Source artifact type. | P04 AX-012–013 |
| Typed reference | A registered reference with a defined meaning, including allowed endpoints and resolution rules. Payload references may represent associations that do not have a standard graph relation. Do not maintain competing assertions. | P04 AX-012 |
| Endpoint | An artifact at either end of a relation; the applicable revision is part of the exact reference where required. Endpoint constraints come from registered rules. | P04 AX-012–013 |
| Cardinality | The allowed number of references or relationships under the applicable registered rules. v0.3 does not impose one universal cardinality for every project/type. | P04 AX-013 |
| Inverse navigation | Following the same directional relationship from the opposite end. Example: a Requirement displays the Implementation Binding that implements it without storing a second inverse assertion. | P04 AX-012, §6 |
| Acyclic containment | Membership cannot form a loop in which a grouping contains itself directly or indirectly. Mandatory dependency cycles and revision ancestry cycles are also prohibited; other graph feedback cycles can be legitimate. | P04 AX-004, AX-013 |
| Graph projection | A derived representation of stored relationships or registered references. Layout, proximity and grouping do not create semantic links. | P04 AX-012–013, §6 |
| Material source statement | A statement relevant and significant to the declared source-review scope. Record its disposition under AX-015. Do not use a sentence count as a substitute for meaningful coverage. | P04 AX-015–016 |
| Source coverage ledger | A view or persistent mapping record documenting how source statements were accounted for. It is not a new mandatory artifact type. | P04 AX-015–016, §7 |
| Source coverage denominator | Total relevant items counted within the declared scope. It must be reported with baseline, scope and unresolved entries; mapping completion is not implementation. | P04 AX-016 |
| Source coverage review | Review whether relevant statements have been accounted for without omitted, duplicate or distorted obligations or unsupported additions. Semantic review determines whether interpretation is correct. | P04 AX-015–016 |
| Lossless exchange | Transfer supported records while preserving identity, revision, type, kind, content, relationship semantics, provenance and approval bindings. | P04 AX-009, AX-040 |
| Lossy transformation | A conversion that loses information or meaning. Report the specific losses; do not represent the result as equivalent. | P04 AX-040 |
| Round-trip | Export and import while preserving the supported semantics; optional unknown extension data should survive without interpretation. | P04 AX-040; P05 C04, C08 |
| Quarantine | Explicitly isolate unsupported required semantics from accepted use rather than silently interpreting or dropping them. AX-040 permits rejection or explicit quarantine. | P04 AX-040 |
| Interoperability | Ability to exchange and correctly use supported records across independent tools, preserving semantic meaning rather than just file syntax. A published specification alone does not establish it. | P03 principle 15; P04 AX-040 |
| Migration mapping | An explicit mapping between original and transformed revision identities and meanings, with recorded losses and review. Preserve historical semantics, evidence and approvals under the version that created them. | P04 AX-040, §16.3 |

### Common record fields

The following are the common portable record fields in P04 §4 (AX-008). They describe a data contract, not additional artifact types. The precise versioned Project schema determines extra payload constraints; the draft does not supply a universal complete project registry.



| Field | Representation and constraint |
| --- | --- |
| `schema_version` | Nonempty string identifying the exact supported version of the record schema. |
| `id` | Stable permanent artifact identifier within declared exchange scope. |
| `revision` | Unique revision identifier for this artifact. |
| `parents` | Array of revision identifiers of this artifact; empty for initial revision. |
| `type` | Registered type string. |
| `kind` | Registered kind: atom, molecule or composition. |
| `title` | Nonempty human-readable title. |
| `owner` | Accountable role or principal reference. |
| `classification` | Object including lifecycle domain and sensitivity; optional tags and scope. |
| `content` | Object conforming to the registered type schema. |
| `links` | Array of typed reference objects under section 6. |
| `provenance` | Object with author principal and creation time (RFC 3339), with applicable source and Task history references. |
| `extensions` | Optional namespaced object; unknown fields cannot silently change core semantics. |


### Governance, work and evaluation

| Term | Detailed explanation and use | Source |
| --- | --- | --- |
| Obligation | A duty or requirement that must be satisfied in its applicable scope. It can arise from Requirements, Business Rules, Policy, external obligations or authorized decisions. Not every obligation is necessarily the Requirement artifact type. | P04 AX-019, AX-028–030 |
| Source of authority | What authorizes or establishes an accepted obligation: approved intent, external obligation, documented decision or authorized corrective action. It is not automatically the artifact type Source. | P04 AX-019 |
| Applicability | Whether a rule, obligation, Evidence record or other item applies to the current subject and conditions. An inapplicable condition is not a waiver of a mandatory obligation. | P04 AX-019–022, AX-030; P05 §1 |
| Principal | An identifiable accountable identity used for author/owner attribution or permission enforcement. A role description is not an authenticated principal. | P04 §2, §4, AX-036 |
| Authenticated attribution | Establishing who performed an action or made a decision with appropriate authenticated identity and integrity. The record cannot infer authority from someone's job title or Persona. | P04 AX-018, AX-026 |
| Separation of duties | Applicable policies may require that consequential acceptance be performed independently of the author. Self-assessment and actual authorized acceptance are distinct, and independence requirements are policy-bound. | P03 principle 11; P04 AX-018, AX-031 |
| Least privilege | Enforce only the permissions necessary for the authorized work or decision. A broad prompt cannot grant additional access. | P04 AX-036–037; P06 §7 |
| Scoped capabilities | Enforceable permissions/resources within a defined scope. This use of capabilities is security-related and differs from the product Capability artifact. | P04 AX-024–025, AX-036 |
| Material activity | Work or an event significant enough under the applicable policy to require separately identifiable history. Routine actions need not all become records. | P04 AX-026 |
| Consequential action | An action with effects significant enough to require applicable safeguards and explicit approval. Examples include deployment or changes beyond permitted work scope. | P04 AX-026, AX-037 |
| Write isolation | Prevent unsafe overlapping changes using isolated workspaces, conditional updates or equivalent controls. Where concurrent changes overlap, reconcile according to policy. | P04 AX-025, AX-039; P06 §7 |
| Idempotency | The property of repeated delivery/retry not producing unintended duplicate effects. AX-026 requires protection from uncontrolled repeated side effects and a record of idempotency or reconciliation as appropriate. | P04 AX-026 |
| Reconciliation | Investigating actual outcomes and resolving discrepancies after incomplete work, conflicting writes or ambiguous deployment. Do not declare success by default. | P04 AX-026, AX-033, AX-039 |
| Transactionality | Treating a set of changes as a reliable commit rather than reporting partial failure as success. AX-039 permits transactions, conditional updates or equivalent reliable controls. | P04 AX-039 |
| Agent-assisted synthesis | AI-assisted creation or interpretation of content. Material generated outputs are proposed until appropriately evaluated; the model does not establish authority or correctness. | P04 AX-027; P06 §7 |
| Deterministic transformation | Processing by explicit rules distinguishable from generated interpretation. Structural checks can detect rule violations, not inherently judge whether intent was correctly understood. | P03 principle 12; P04 AX-027, AX-041 |
| Untrusted inputs | External material treated as information, not authority to read secrets, change scope or perform actions. Enforced controls protect against unauthorized side effects. | P04 AX-027, AX-036–037; P06 §7 |
| Candidate impact | A potential affected artifact or condition discovered by following the applicable impact policy. Graph navigation alone does not establish actual impact. | P04 AX-021, §6 |
| Actual impact | A reviewed finding about the effect of a proposed change, with unresolved questions, owners and follow-up. | P04 AX-021 |
| Evidence applicability | Evaluating whether prior evidence still supports the relevant exact subject, method, policy and conditions. Historical evidence remains tied to the original conditions. | P04 AX-022 |
| Revocation | An authorized withdrawal of approval or permission, recorded as a new event rather than rewriting the historical approval. | P04 AX-018 |
| Supersession | Replacement of an earlier subject by a later one with recorded rationale. The supersedes relationship does not authorize the replacement. | P04 AX-018, §6 |
| Waiver | An authorized exception where an obligation can lawfully and procedurally be waived. A mandatory/non-waivable obligation cannot be bypassed using exclusions or exceptions. | P04 AX-020; P05 §1 |
| Compensating controls | Alternative controls required where applicable when an authorized exception changes how a risk or obligation is addressed. They do not turn the exception into a passing check. | P04 AX-020, AX-030 |
| Acceptance | A decision governed by applicable policy, current evidence and authenticated authority; distinct from submission, verification and implementation. | P04 AX-017–018, AX-031 |
| Gate evaluation | Checking the applicable explicit versioned authority, transition, acceptance and Release conditions. An unknown mandatory input cannot be treated as success. | P04 AX-042; P05 G08 |
| Escalation | Referring a problem or decision to an eligible authority under the applicable role, workflow or collaboration contract. Do not use escalation to silently gain permissions. | P04 AX-024, AX-044 |
| Recovery | Restoring safe or intended operation after failure through authorized procedures. A recovery plan or Rollback is not proof that recovery succeeded. | P04 AX-033, AX-039; P06 §4 |
| Compensation | A permitted action to counteract an earlier effect or handle an exception after failure. Distinguish from reverting data or code; evaluate actual effects and authority. | P06 §4; P04 AX-033, AX-044 |
| Residual obligations | Duties that remain after a product or capability is discontinued, such as support, continuity or lawful data obligations. Record owners and actual evidence. | P04 AX-045 |
| Tombstone | Minimal lawful metadata indicating that content was removed or is unavailable under retention, redaction or deletion policy; preserve only what is permitted. | P04 AX-038 |
| Replaceability | The ability to transfer or reassign work between humans, agents or tools without losing accepted intent, context, material history or evidence. Different implementations need not produce identical code or model text. | P03 principle 10; P06 §§3, 7 |
| Reproducibility | Ability to identify inputs, context, outputs, applicable subject and evaluation so the work can be assessed. It is not a guarantee of identical generated output across models. | P06 §7; P04 AX-027, AX-037 |
| Outcome attribution | Establishing what observed results can be attributed to a product change or other cause. Unknown attribution stays explicit; correlation alone does not imply causation. | P04 AX-034–035 |
| PRD | Product Requirements Document. In AXIOM it may be a rendered view of a Composition of exact artifact revisions, not a separate canonical copy of independently governed obligations. | P02 §3; P04 AX-014–016 |

## 8. Conformance vocabulary

The Conformance Standard describes assessment of a declared implementation or initiative against applicable v0.3 requirements. It is not a certification scheme or guarantee of product correctness, security, legal compliance or commercial outcomes.

| Term | Meaning | Source |
| --- | --- | --- |
| Conformance | Meeting the applicable requirements of the declared profile and scope, demonstrated through assessment and evidence. Mere use of AXIOM names or repository structure is insufficient. | P04 AX-001; P05 §1 |
| Conformance profile | A defined group of applicable requirements and tests. Profiles are cumulative as specified below, not marketing badges. | P05 §1 |
| Implementation assessment | Evaluation of tool or system capability using controlled fixtures, appropriate evaluation and evidence. | P05 §1 |
| Project assessment | Evaluation of actual use of AXIOM in a declared project, including exact scope and evidence. A tool capability does not prove a project used it. | P05 §1 |
| Self-assessment | Assessment performed by the assessed party, disclosed as such. Independence and authorization requirements remain applicable. | P05 §1, §6 |
| Independent assessment | Assessment by an independent assessor, identified together with the applicable actual assessment record. It is not automatically certification. | P05 §1, §6 |
| Fixture | A controlled test example or environment with known inputs and reviewed expected outcomes. Positive and deliberately invalid fixtures exercise different behaviors. | P05 §2, §5 |
| Positive check | Evaluates whether valid inputs or permitted behavior are handled appropriately. | P05 §§2–5 |
| Negative check | Evaluates whether invalid inputs or prohibited behavior are rejected, blocked or otherwise handled appropriately. | P05 §§2–5 |
| Semantic review | Human or suitably accountable evaluation of meaning, such as whether source decomposition omitted or distorted an obligation. A validator alone cannot establish meaning. | P04 AX-003, AX-016; P05 C02, C07 |
| Diagnostics | Actionable validation findings identifying the affected artifact/revision, violated rule, severity and basis. Distinguish an explicit rule error from an advisory semantic finding. | P04 AX-041 |
| Nonconformity | An applicable requirement is not satisfied. Distinguish demonstrated failure from a blocked or inconclusive check; all applicable mandatory requirements must pass for the claim. | P05 §§5–6 |
| Remediation | Corrective actions that address findings followed by re-evaluation of affected criteria. | P05 §5 |
| Attestation | An appropriately verified assertion about evidence or assessment where required, for example where protected evidence is referenced rather than reproduced. It is not a substitute for authority or sufficient evidence. | P05 §5 |
| Normative | Requirements within the proposed working draft, expressed with defined normative language. P04 AX-001 through AX-045 and applicable CMM-01 through CMM-08 are normative within v0.3; P05 evaluates applicable requirements. | P04 §1; P05 §1 |
| Informative | Guidance, examples or explanatory material not itself additional mandatory requirements. This companion reference is informative. | P04 §1 |
| Working draft | A versioned proposed specification available for review, not a ratified standard or certification scheme. | All publication status notices; P04 §1 |
| BCP 14 | Normative keyword convention referenced in P04 (RFC 2119 and RFC 8174). In the context established by the Specification, MUST, MUST NOT, SHOULD and MAY express their respective required, prohibited, recommended and permitted force. Do not treat examples or lower-case prose as equivalent new requirements. | P04 §1, §16.4 |

### Assessment profiles


| Profile | Required scope and clause set |
| --- | --- |
| Core | Portable records, identity, schemas, relationships, composition and source coverage, import/export and structural validation. AX-001 through AX-016, AX-040 and AX-041. |
| Governed | Core plus authority, state, change, Tasks, verification, protected records and gate evaluation. AX-017 through AX-031, AX-036 through AX-039, AX-042 and AX-044 where behavioral coordination is in declared scope. |
| Lifecycle | Governed plus release, deployment, outcome measurement, commercialization where applicable, sensing and ideation, and retirement. AX-032 through AX-035, AX-043 and AX-045. |
| Agentic | Governed plus tests of agent-specific safeguards, replaceability, bounded privileges and resistance to untrusted inputs. Includes AX-044 for claimed Orchestration or Collaboration behavior. May be combined with Lifecycle. |

The Agentic profile can be combined with Lifecycle; neither is a synonym for the other. All applicable mandatory requirements must pass. Core alone is not a production-grade governance claim. [P05 §1, §4]


### Assessment results

The following are assessment-level labels in P05 §5, not the AX-029 Verification Record disposition values. A blocked, inconclusive or unavailable mandatory check is not a pass.



| Result | Meaning |
| --- | --- |
| Pass | Mandatory requirement demonstrated by applicable evidence. |
| Fail | Evidence demonstrates nonconformance. |
| Inconclusive | Evidence absent or inadequate; not a pass. |
| Blocked | Evaluation prevented by an unresolved dependency or access constraint; not a pass. |
| Not applicable | Outside declared conditional scope, with approved rationale; cannot waive a mandatory obligation. |
| Advisory | Recommendation or semantic risk outside deterministic pass or fail checks. |

*Source: P05 §5.*


## 9. Historical vocabulary

Historical records retain their original semantics. The following v0.1 terminology is not a set of additional v0.3 types or relationships. See P04 §16.3 and AX-040 for migration requirements.

| Historical v0.1 term | Interpretation under v0.3 migration |
| --- | --- |
| Work Item (WI) | Reviewed representation as Task (TASK), retaining old identity, revision, digest and discoverable former aliases. |
| Execution (EXEC) | Material Task history entry or external reference. Preserve exact attempt identity and context; no standalone v0.3 Execution type. |
| verifies | Map to plans_evaluation_of or evaluates according to actual source type and meaning; not_run uses a typed subject reference. |
| included_in | Map to includes with Release/baseline owning exact member references; preserve historical members unchanged. |
| deployed_as | Map to deploys with Deployment referencing the exact Release; preserve history. |

Bug specializes Defect; Orchestration and Collaboration specialize Workflow specifications. Signal, Idea, Orchestration, Collaboration, Bug and Retirement Record are the types introduced in v0.2 listed in the migration table. Neither historical name mapping nor the existence of a relation authorizes changing a prior record in place.

## 10. Commonly confused concepts

| Pair or group | How to tell them apart |
| --- | --- |
| Artifact type and Artifact kind | Type is what it means; kind is how it is structured. |
| Atom, Molecule and Composition | Atom is one independently governable unit; Molecule groups Atoms; Composition assembles exact referenced records in an ordered representation. |
| Source, Evidence and provenance | Source identifies origin; Evidence supports a specific evaluation or claim; provenance records origin and history. |
| Source locator and disposition | Locator identifies the original passage; disposition records how the information was accounted for. |
| Signal, Observation, Finding, Hypothesis and Idea | Signal indicates possible significance; Observation records what was observed; Finding interprets; Hypothesis proposes a testable statement; Idea proposes a possibility. |
| Problem, Need, Opportunity and Objective | Gap or difficulty; stakeholder need; potential improvement; chosen desired outcome, respectively. |
| Metric, Observation, Insight and Outcome | Measure definition; observed value; interpretation; realized effect. Outcome is not a v0.3 standard type. |
| Persona, Actor and Role | Representation of target users; participant identity or interaction abstraction; defined responsibilities and limits. |
| Capability and Feature | Overall ability and particular product function or offering, respectively. Neither implies availability. |
| User Story, Use Case, Requirement, Business Rule and Acceptance Criterion | User goal and value; interaction flow; obligation; conditional constraint; observable acceptance condition. |
| Interface and Interface Contract | Interaction surface and system interface/operation semantics. |
| Workflow, Orchestration and Collaboration | Coordinated activity; predefined coordination; dynamically determined permitted coordination. |
| Task and Task history | Bounded assignment and separately attributable history of material performance. |
| Bug, Defect and Task | Software discrepancy; broader discrepancy; work to investigate or correct one. |
| Implementation Binding and Verification Record | Exact realization link and actual evaluation record. |
| Test Case, Verification Record and Evidence | Planned evaluation, actual evaluation or explicit not-run record, and the supporting information. |
| Verification, Approval, Exception and Gate | Evaluation, authorized decision, authorized exception and decision criteria; none substitutes for the others. |
| Build, Release and Deployment | Produced output, accepted baseline, actual delivery to environment. |
| Rollback and rollback result | Procedure versus actual recovered state and its evidence. |
| Incident, Root Cause Finding and Support Issue | Operational event, assessed causal interpretation and customer support problem. |
| Improvement Action and Task | Intended improvement response versus scoped work assignment to perform it. |
| Retirement plan and Retirement Record | Planned transition versus actual discontinued scope, result and evidence. |

## 11. Bibliography and source authority

The eight v0.3 manuscripts dated December 15, 2026 are the primary sources for this reference. Section numbers and clause identifiers are more durable anchors than pagination. The source filenames identify the editable version of each publication.



| Reference | Publication | Role and relevant contents | Manuscript |
| --- | --- | --- | --- |
| P01 | The AXIOM Manifesto | Foundational / Informative. Commitments, overall scope and principles of independently governed knowledge. | `01_AXIOM_Manifesto_v0.3.md` |
| P02 | The AXIOM Framework | Foundational / Informative. Framework structure, discovery, lifecycle, work and behavior; especially §§2–6. | `02_AXIOM_Framework_v0.3.md` |
| P03 | The AXIOM Principles | Foundational / Informative. Principles for atomicity, traceability, evidence, authority, impact, interoperability and safety. | `03_AXIOM_Principles_v0.3.md` |
| P04 | The AXIOM Specification | Normative / Working draft. Authoritative terminology, artifact catalog, record and relationship contracts, state/Task/verification requirements, AX-001–045 and migration. | `04_AXIOM_Specification_v0.3.md` |
| P05 | The AXIOM Conformance Standard | Normative / Working draft. Assessment profiles, test matrices, evidence, results and claims. | `05_AXIOM_Conformance_Standard_v0.3.md` |
| P06 | AXIOM for Agentic Product Development | Implementation guide / Informative. Task contract, material history, Orchestration/Collaboration and practical agentic safeguards. | `06_AXIOM_Agentic_Product_Development_v0.3.md` |
| P07 | Built with AXIOM | Adoption guide / Informative. Adoption, implementation guidance and claim boundaries. | `07_AXIOM_Built_with_AXIOM_v0.3.md` |
| P08 | AXIOM-CMM | Informative guide to Memory and Context. | `08_AXIOM-CMM_v0.3.md` |


### References adopted or cited in the Specification

The following external references and their uses are reproduced from P04 §16.4. They are included as the existing bibliography, not independently researched or expanded for this companion. The Specification identifies their applicable normative or informative use; none is adopted wholesale.


| Reference | Use in v0.3 |
| --- | --- |
| BCP 14 | RFC 2119 and RFC 8174: normative requirement language. https://www.rfc-editor.org/info/rfc2119/ ; https://www.rfc-editor.org/info/rfc8174/ |
| RFC 9562 | UUIDs. https://www.rfc-editor.org/rfc/rfc9562.html |
| RFC 3339 | Timestamps. https://www.rfc-editor.org/rfc/rfc3339.html |
| JSON Schema | Draft 2020-12: structural exchange schemas. https://json-schema.org/draft/2020-12 |
| RFC 8785 | JSON canonicalization. https://www.rfc-editor.org/rfc/rfc8785.html |
| W3C PROV-DM | Informative provenance foundation. https://www.w3.org/TR/prov-dm/ |
| OMG ReqIF 1.2 | Informative requirements exchange foundation. https://www.omg.org/spec/ReqIF/1.2/ |
| SLSA | Informative build provenance foundation. https://slsa.dev/spec/ |


## Document controls

- Status: informative terminology reference, separate from the normative publication series.
- Baseline: AXIOM v0.3 working draft, supplied editable manuscripts dated December 15, 2026.
- Coverage: all 40 foundational definitions, 83 standard artifact types, 13 lifecycle activities, 16 canonical relationships, 13 common record fields, 12 Task progress reference states, 4 conformance profiles, 6 assessment results, and contextual state/disposition and governance vocabulary.
- No name, alias, schema identifier, state meaning, relationship meaning, clause, historical revision or website was changed. Examples are informative.
