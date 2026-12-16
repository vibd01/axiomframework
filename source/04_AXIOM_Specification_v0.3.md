# The AXIOM Specification

Publication 04 | Normative / Working draft | v0.3 working draft

Atomic eXpression of Intent and Outcome Management

Portable semantic, behavioral, lifecycle, task and assurance contracts.

December 15, 2026. Working draft for review.

## 1. Scope and normative language

AXIOM specifies a portable model for the journey from idea to retirement, including relevant signals, intent, product behavior, work, governance, realization, verification, commercialization, operation, support, improvement and responsible cessation. It establishes observable records and constraints, not a particular repository, runtime, language, IDE, AI provider, business domain or lifecycle cadence.

The requirements AX-001 through AX-045 and, where applicable, CMM-01 through CMM-08 are normative within this v0.3 working draft. Projects and implementations MUST declare whether Context and Memory Management applies and identify the decisions and stores in scope. The uppercase words MUST, MUST NOT, SHOULD and MAY are interpreted according to BCP 14 (RFC 2119 and RFC 8174). Examples, reading orders and descriptive guidance are informative. AXIOM v0.3 is a working draft. It confers no certification or guarantee of quality. Historical records retain the meaning of their original versions.

**AX-001.** A conforming implementation MUST declare the specification version, supported conformance profile(s), artifact types, extensions, validation behavior and supported import/export capabilities. It MUST NOT claim capabilities it has not demonstrated. It MUST distinguish the structural artifact kinds from semantic types and declare the supported behavioral coordination contracts.

**AX-002.** A conforming project MUST declare its product scope, applicable activities from sensing and ideation through retirement, authority policy, artifact types and any additional obligations or exclusions. Exclusions MUST be explicit and justified; they MUST NOT waive mandatory requirements of the claimed profile.

| Section | Subject |
| --- | --- |
| 2 | Terminology and semantic atomicity |
| 3 | Independent artifact type catalog |
| 4-5 | Identity, canonical records and integrity |
| 6-7 | Relationships, compositions and source coverage |
| 8-9 | Lifecycle state, authority and change |
| 10-11 | Roles, Tasks, behavior and verification |
| 12-13 | Delivery, outcomes, security and reliability |
| 14 | Interoperability and validation |
| 15 | Sensing, behavioral coordination and retirement |
| 15.1 and 15.2 | Context and Memory Management |
| 16 | Worked example, migration and references |

## 2. Terminology and semantic atomicity

The following concepts are defined independently. Some are standard artifact types; others are identities, activities, roles in a model, or governance concepts. The catalog in section 3 identifies the standard types. The three artifact kinds remain Atom, Molecule and Composition.

| Term | Definition |
| --- | --- |
| Artifact | A persistent, identifiable representation of information, intent, work, a decision or evidence. |
| Artifact type | The registered semantic category of an artifact, with defined purpose, permitted kinds, payload constraints and relationship rules. |
| Artifact kind | The organization of an artifact as an Atom, Molecule or Composition. |
| Atom | An artifact representing one coherent unit that can be independently governed. |
| Molecule | A reusable artifact grouping related Atoms to express one coherent purpose. |
| Composition | A structured, ordered representation of Atoms, Molecules and, where applicable, nested Compositions for a defined audience or scope. |
| Identity | The permanent reference that distinguishes an artifact within its declared exchange scope, independent of mutable location or classification. |
| Alias | An optional unambiguous human-readable name in a declared scope; it does not replace permanent identity in accepted references. |
| Revision | An immutable representation of an artifact at a defined point in its history. |
| Baseline | A selected set of exact artifact and implementation revisions controlled as a unit. |
| Relationship | A registered assertion made by a source artifact about a target artifact. Material accepted references resolve to exact revisions. |
| Actor | A human, AI agent or automated system participating in an activity. For material work and authority decisions the accountable actor is identified, not inferred from a persona or title. |
| Interaction actor | The participant in a product interaction, described at the appropriate level of abstraction, such as a customer or external service. A User Story or Use Case need not identify a particular authenticated individual. |
| Persona | A representation of target user context. It describes a user group or representative user, not authenticated participant identity or authority. |
| Role | Defined responsibilities, input and output boundaries, and authority constraints that an eligible actor may fulfill. Role prose alone does not enforce permissions. |
| Owner | The accountable role or principal responsible for an artifact or decision. Ownership is not necessarily authorship or unrestricted approval authority. |
| Author | The principal responsible for recording or proposing a particular revision. Authorship is part of provenance, not approval. |
| Authority | The applicable permission to make a decision or perform an action, established by policy and enforceable identity and capabilities where required. |
| Deliverable | An output of work, such as an artifact revision, implementation or native document. The output is not automatically accepted. |
| Verification | An activity that evaluates an obligation against an appropriate method and observable criterion. |
| Verification Record | An artifact recording an actual evaluation, exact subjects, applicable conditions, actual result and evidence. |
| Evidence | Identifiable information supporting a claim or evaluation, with provenance and applicable integrity metadata. |
| Approval | An authorized decision under a defined policy about an identified subject. |
| Approval Record | An artifact recording the approval decision, exact subject, authority, applicable policy and supporting authentication information. |
| Release | An artifact identifying an accepted baseline and associated outputs. |
| Deployment | An artifact recording actual delivery of a release to a target environment, with result and time. |
| Outcome | A realized effect or result in the customer, business or operational context. Not a standalone standard artifact type in v0.3. Represent intent, measurement, interpretation and follow-up using the appropriate distinct artifacts. |
| View | A representation derived from identified artifact revisions and, where applicable, authorized state records. It is not a competing authoritative copy. |
| Signal | An identifiable indication of a condition, change, event or pattern that may warrant attention. |
| Idea | A conceived possibility, not yet a commitment or established opportunity. |
| Task | A bounded assignment with purpose, inputs, permitted scope, deliverables, dependencies, criteria, role and authority. |
| Task history | Auditable, attributable records of material participation, attempts, transitions and outcomes linked to a Task. History entries are records, not a fourth artifact kind or a standalone Execution type. |
| Bug | A discrepancy between expected and observed software behavior. Corrective work is a Task. |
| Defect | A broader discrepancy in a product or deliverable; Bug is the software-specific type. Do not create duplicate authoritative records for the same discrepancy. |
| Workflow | A coordinated arrangement of activities and participants for a defined goal. |
| Orchestration | A Workflow specification with coordination logic defined in advance. Runtime inputs may select permitted branches. |
| Collaboration | A Workflow specification whose eligible participants dynamically determine coordination within predefined goals, authority, contracts and constraints. |
| Retirement | The controlled cessation of a product or capability, including transition and residual obligations. |
| Retirement Record | An artifact recording actual retirement scope, result, evidence and residual obligations. |
| PESTLE | An optional external-environment lens: political, economic, social, technological, legal and environmental factors. AXIOM governs the response, not the external environment. |

**AX-003.** Each Atom MUST have one coherent semantic purpose, stable identity, accountable owner and a means of evaluation or acceptance appropriate to its type. Independently changeable obligations MUST be separately identifiable. Content essential to understanding one unit MAY remain together. Semantic atomicity MUST be reviewed; a structural validator MUST NOT assert semantic adequacy based on syntax alone.

**AX-004.** A Molecule or Composition MUST reference member artifacts rather than establish competing authoritative copies. A Molecule's member list MUST contain Atoms; Compositions MAY include Atoms, Molecules and other Compositions, subject to acyclic containment. A member's identity and revision are preserved. Generated views MUST identify their source revision set.

Semantic atomicity is not sentence length or file size. A coherent Use Case may include flows; independently changeable obligations remain separate. A Feature, Journey, Test Plan or Workflow may be grouped when its versioned schema permits the kind and its purpose is coherent. A PRD is one possible rendered representation of a Composition.

### Structural and Cognitive Primitives

Atom, Molecule and Composition are the Structural Primitives. Memory and Context are the Cognitive Primitives. Memory is information deliberately retained for later use. Context is the selection of applicable information for an actor, purpose, subject, state and time. A Memory Entry records a contribution to Memory. Neither a Memory Entry nor a Context is a new structural kind.

The memory level identifies function. The permitted codes are M01 Semantic, M02 Episodic, M03 Procedural, M04 Decision, M05 Constraint, M06 Working, M07 Preference and M08 Learning. Intrinsic associations attach directly to the subject. Inherited associations use explicitly authorized scope or containment paths. Related associations follow applicable links. These modes confer no permissions. See sections 15.1 and 15.2.

## 3. Artifact types

**AX-005.** Artifact types MUST declare their semantic purpose, permitted kind(s), payload fields and validation constraints, and applicable relationship rules. The catalog in section 3 is the standard vocabulary of this version. A standard type MUST NOT be represented as an interchangeable alias for another type. A view that represents an individual artifact MUST identify that artifact and its type independently. A project MAY use a subset or register extensions. For each adopted type, the payload MUST contain the minimum semantic content described below; additional fields and precise constraints are defined in the project's versioned type schema. Fields MAY use structured objects or references instead of duplicated text.

The catalog provides 83 individually defined standard artifact types. The alias prefixes are optional human-readable identifiers, not permanent identity or proof of type. Each adopted type requires a registered versioned schema that specifies permitted kinds, field constraints and applicable relationships. The illustrative examples are not mandatory fields or universal constraints. The catalog is not a complete machine-readable schema registry.

### Sensing and discovery

| Type and alias | Purpose, minimum semantic content and example |
| --- | --- |
| **Signal**<br>SIG | **Purpose:** Identify an indication that may warrant attention.<br>**Minimum:** Indication, origin, detection time where known, context, basis, uncertainty, disposition; see AX-043.<br>**Example:** Rising cancellation-related support contacts warrant investigation. |
| **Idea**<br>IDE | **Purpose:** Capture a conceived possibility before commitment.<br>**Minimum:** Possibility, beneficiaries or context, rationale and open assumptions; see AX-043.<br>**Example:** Consider self-service cancellation outside business hours. |
| **Research Question**<br>RQ | **Purpose:** Frame what needs investigation.<br>**Minimum:** Question and scope.<br>**Example:** Why do customers struggle to cancel appointments? |
| **Source**<br>SRC | **Purpose:** Identify where information comes from.<br>**Minimum:** Source identity, locator, date if known, retrieval and access context.<br>**Example:** Fictional interview notes for the cancellation study. |
| **Observation**<br>OBS | **Purpose:** Record what was observed, distinct from interpretation or measurement definition.<br>**Minimum:** Observed assertion or value and source or method; measurement context and metric reference where applicable.<br>**Example:** In a fictional pilot, median cancellation time is 75 seconds for the stated population. |
| **Finding**<br>FND | **Purpose:** Express a reasoned conclusion from a basis.<br>**Minimum:** Conclusion, basis, limitations and confidence rationale.<br>**Example:** Cancellation outside business hours presents friction. |
| **Hypothesis**<br>HYP | **Purpose:** State a proposition that can be challenged.<br>**Minimum:** Testable proposition and disconfirmation condition.<br>**Example:** Self-service cancellation reduces customer effort; reject if the defined comparison does not improve. |
| **Experiment**<br>EXP | **Purpose:** Define a method to evaluate a proposition.<br>**Minimum:** Method, population, measure and evaluation criterion.<br>**Example:** Compare completion time for eligible users before and after self-service. |
| **Problem**<br>PRB | **Purpose:** Define the gap or difficulty affecting a population.<br>**Minimum:** Affected population, need or gap, and basis.<br>**Example:** Customers with booked appointments cannot easily cancel outside office hours. |
| **Opportunity**<br>OPP | **Purpose:** Identify a potential improvement worth considering.<br>**Minimum:** Opportunity, beneficiaries, rationale and uncertainty.<br>**Example:** Offer self-service cancellation; adoption and effort reduction remain uncertain. |

### Strategy and value

| Type and alias | Purpose, minimum semantic content and example |
| --- | --- |
| **Objective**<br>OBJ | **Purpose:** Define the outcome the initiative seeks.<br>**Minimum:** Desired outcome, owner and horizon.<br>**Example:** Reduce customer effort to cancel during the pilot period. |
| **Metric**<br>KPI | **Purpose:** Define how an outcome or behavior is measured; not an observed measurement.<br>**Minimum:** Definition, unit, baseline, target, population, method, period and owner; see AX-034.<br>**Example:** Median cancellation completion time in seconds for eligible users. |
| **Market Segment**<br>MKT | **Purpose:** Identify a market population and its needs.<br>**Minimum:** Population, needs and scope.<br>**Example:** Customers using scheduled appointment services. |
| **Positioning**<br>POS | **Purpose:** Describe intended differentiation for an audience.<br>**Minimum:** Audience, differentiation and basis.<br>**Example:** Convenient independent appointment management for booked customers. |
| **Value Proposition**<br>VAL | **Purpose:** Describe promised value and its beneficiary.<br>**Minimum:** Promised value and beneficiary.<br>**Example:** Convenient online appointment management for booked customers. |

### Product definition

| Type and alias | Purpose, minimum semantic content and example |
| --- | --- |
| **Persona**<br>PER | **Purpose:** Describe target user context; not an authenticated actor or role.<br>**Minimum:** Target user context.<br>**Example:** Maya represents customers with an existing booking and limited time to call support. |
| **Need**<br>NEED | **Purpose:** Express a specific user or stakeholder need.<br>**Minimum:** Specific need and basis.<br>**Example:** Cancel a booked appointment without contacting support. |
| **Capability**<br>CAP | **Purpose:** Describe an ability the product must provide.<br>**Minimum:** Ability purpose, scope and intended beneficiaries; member references when grouped.<br>**Example:** Customers can manage their appointments independently. |
| **Feature**<br>FTR | **Purpose:** Describe a scoped product function or offering.<br>**Minimum:** Feature purpose, scope and intended beneficiaries; member references when grouped.<br>**Example:** Self-service cancellation for eligible customers. |
| **User Story**<br>US | **Purpose:** Express a user's desired goal and value.<br>**Minimum:** Actor, goal and value.<br>**Example:** As a customer with a booked appointment, I want to cancel online so that I do not have to contact support. |
| **Use Case**<br>UC | **Purpose:** Describe a coherent goal-oriented interaction with a system.<br>**Minimum:** Goal, actors, preconditions, main flow, alternatives and outcome.<br>**Example:** Authenticated customer selects an appointment, confirms an eligible cancellation and sees updated status; ineligible requests are denied. |
| **Requirement**<br>REQ | **Purpose:** State one independently governable obligation.<br>**Minimum:** Single obligation, subject, applicability and evaluation method.<br>**Example:** The service shall permit authorized cancellation of eligible appointments. |
| **Business Rule**<br>BR | **Purpose:** Express a condition governing behavior or decisions.<br>**Minimum:** Condition, rule and effect.<br>**Example:** Cancellation requires at least 24 hours' notice; otherwise the request is ineligible. |
| **Entitlement**<br>ENT | **Purpose:** Define access to a capability under stated conditions.<br>**Minimum:** Actor or package, capability and conditions.<br>**Example:** A booked customer may use self-service cancellation for their own eligible bookings. |
| **Acceptance Criterion**<br>AC | **Purpose:** Identify an observable acceptance condition for a subject.<br>**Minimum:** Observable acceptance condition and subject.<br>**Example:** An authorized eligible cancellation changes the booking status to cancelled. |

### Experience and behavior

| Type and alias | Purpose, minimum semantic content and example |
| --- | --- |
| **Journey**<br>UJ | **Purpose:** Represent a participant's path toward a goal.<br>**Minimum:** Goal, participants and stages.<br>**Example:** Find booking, request cancellation, receive confirmation. |
| **Stage**<br>JS | **Purpose:** Describe a bounded part of a journey.<br>**Minimum:** Stage goal, entry conditions and exit conditions.<br>**Example:** Review the cancellation request before confirming it. |
| **Scenario**<br>SC | **Purpose:** Describe an interaction or evaluation context.<br>**Minimum:** Context, actor and trigger.<br>**Example:** Customer attempts cancellation shortly before the cutoff. |
| **Interaction**<br>IX | **Purpose:** Describe an actor action and the product's response.<br>**Minimum:** Actor, action and response.<br>**Example:** Customer confirms; service displays the resulting booking status. |
| **Experience**<br>UX | **Purpose:** Express an experience-related obligation.<br>**Minimum:** Experience obligation. May be a requirement subtype as defined by the applicable schema.<br>**Example:** The confirmation must be understandable without contacting support. |
| **Interface**<br>UI | **Purpose:** Specify a user-facing or interaction surface.<br>**Minimum:** Surface, behavior and states.<br>**Example:** Cancellation screen with loading, confirmation and ineligibility states. |
| **Design Rule**<br>DS | **Purpose:** Define an applicable design constraint.<br>**Minimum:** Applicable design constraint.<br>**Example:** Status must be conveyed through readable text, not color alone. |
| **Usability Finding**<br>UR | **Purpose:** Record a usability issue or observed experience outcome.<br>**Minimum:** Observed issue or outcome, method and evidence.<br>**Example:** A participant cannot identify the confirmation control during a fictional usability exercise. |
| **Workflow**<br>WF | **Purpose:** Specify a coordinated arrangement of activities for a goal; may reference Orchestrations and Collaborations.<br>**Minimum:** Goal, activity boundaries, role allocation, prerequisites, coordination and transition rules, outputs, completion, return and escalation paths; see AX-024.<br>**Example:** Standard cancellation workflow with an optional exception collaboration. |
| **Orchestration**<br>ORC | **Purpose:** Specify coordination logic determined before performance.<br>**Minimum:** Goal, triggers, referenced behavior, activities, transitions, conditions, dependencies, input and output contracts, errors and completion criteria; see AX-044.<br>**Example:** Authorize, check cutoff, request customer confirmation, cancel and display confirmation; deny ineligible requests. |
| **Collaboration**<br>COL | **Purpose:** Specify goal-directed coordination dynamically determined during performance.<br>**Minimum:** Goal, eligible participants, capabilities, contracts, authority, information constraints, escalation and termination criteria; see AX-044.<br>**Example:** Customer, support representative and billing specialist resolve a permitted exception. |

### Architecture and engineering

| Type and alias | Purpose, minimum semantic content and example |
| --- | --- |
| **Architecture Decision**<br>ADR | **Purpose:** Record a technical decision and its rationale.<br>**Minimum:** Context, decision, alternatives, rationale and consequences.<br>**Example:** Evaluate cancellation eligibility on the server rather than relying on the interface. |
| **Domain**<br>DOM | **Purpose:** Define a bounded area of system responsibility.<br>**Minimum:** Boundary, responsibilities and interfaces.<br>**Example:** Appointment management domain. |
| **Component**<br>CMP | **Purpose:** Describe a system component and its responsibilities.<br>**Minimum:** Component purpose, responsibilities and dependencies.<br>**Example:** Appointment service owns booking state transitions. |
| **Interface Contract**<br>CTR | **Purpose:** Define a system interface and its semantics.<br>**Minimum:** Interface, operations, semantics and compatibility.<br>**Example:** Cancellation operation and documented result semantics. |
| **Data Model**<br>DM | **Purpose:** Specify the structure and invariants of data.<br>**Minimum:** Data structure, invariants and constraints.<br>**Example:** Appointment identity, owner, status and scheduled time. |
| **Security Control**<br>SEC | **Purpose:** Specify a security objective and protective mechanism.<br>**Minimum:** Control objective and mechanism.<br>**Example:** Enforce booking ownership authorization on the server. |
| **Risk**<br>RSK | **Purpose:** Describe a risk and its assessment basis.<br>**Minimum:** Risk scenario and likelihood and impact basis.<br>**Example:** Unauthorized booking cancellation. |
| **Mitigation**<br>MIT | **Purpose:** Describe a response to an identified risk.<br>**Minimum:** Response and owner.<br>**Example:** Enforce authorization checks and review negative cases. |
| **Dependency**<br>DEP | **Purpose:** Identify an external or internal dependency and its version constraints.<br>**Minimum:** Dependency identity and version constraints.<br>**Example:** Supported version of an appointment service dependency. |
| **Migration**<br>MIG | **Purpose:** Specify a controlled transition of data or configuration.<br>**Minimum:** Preconditions, postconditions and recovery.<br>**Example:** Migrate booking status data while preserving ownership and recovery. |
| **Configuration**<br>CFG | **Purpose:** Express a configuration obligation for an environment.<br>**Minimum:** Configuration obligation and environment scope.<br>**Example:** Enable the approved cancellation policy in the intended environment. |
| **Task**<br>TASK | **Purpose:** Define bounded work to be performed and evaluated.<br>**Minimum:** Objective, inputs, scope, deliverables, role, dependencies, criteria, authority; assignment and material activity history per AX-025 and AX-026.<br>**Example:** Implement booking ownership authorization against the approved requirement. |
| **Implementation Binding**<br>IMP | **Purpose:** Bind an obligation to an immutable implementation target.<br>**Minimum:** Obligation references, immutable target revision, locator and scope of satisfaction.<br>**Example:** Bind the authorization requirement to a specific service revision and operation. |
| **Change Proposal**<br>CHG | **Purpose:** Describe a proposed governed change.<br>**Minimum:** Proposed changes, affected revisions, rationale, impact and disposition.<br>**Example:** Propose changing the cancellation window from 24 hours to 2 hours. |
| **Defect**<br>DEF | **Purpose:** Record a discrepancy in a non-software deliverable or a general defect not classified as a Bug.<br>**Minimum:** Expected and observed behavior or quality, affected subject and version, reproduction or assessment basis, severity basis and disposition.<br>**Example:** A published help article contradicts the approved cancellation policy. |
| **Bug**<br>BUG | **Purpose:** Record incorrect software behavior; a software-specific Defect.<br>**Minimum:** Expected behavior, observed behavior, affected version, reproduction or investigation basis, severity basis, origin and disposition.<br>**Example:** A different customer can cancel another customer's appointment. |

### Assurance and acceptance

| Type and alias | Purpose, minimum semantic content and example |
| --- | --- |
| **Test Plan**<br>TP | **Purpose:** Organize an evaluation strategy and its cases.<br>**Minimum:** Scope, strategy and cases.<br>**Example:** Plan authorization, cutoff-boundary and confirmation evaluations. |
| **Test Case**<br>TC | **Purpose:** Specify a planned evaluation, not a result.<br>**Minimum:** Subject, preconditions, actions, expected result and evaluation criteria; see AX-028.<br>**Example:** Attempt cancellation as a different customer; expect denial and unchanged booking state. |
| **Verification Record**<br>VFY | **Purpose:** Record an actual evaluation or an explicit not-run disposition.<br>**Minimum:** Subject and evaluation revisions, conditions, evaluator, disposition, evidence and limitations; see AX-029.<br>**Example:** Illustrative verification: unauthorized request denied under recorded conditions. |
| **Evidence**<br>EV | **Purpose:** Identify information supporting an evaluation or claim.<br>**Minimum:** Source, locator, digest where applicable, and provenance.<br>**Example:** Identified test output supporting the recorded authorization result. |
| **Audit Finding**<br>AUD | **Purpose:** Record an observation evaluated against an audit criterion.<br>**Minimum:** Criterion, observation and evidence.<br>**Example:** Review identifies an incomplete approval record in a fictional baseline. |
| **Exception**<br>EXC | **Purpose:** Record a scoped authorized exception to an obligation.<br>**Minimum:** Obligation, rationale, scope, approver, expiry and compensating controls.<br>**Example:** A permitted temporary exception to a non-mandatory internal review condition. |
| **Approval Record**<br>APR | **Purpose:** Record an authorized decision about an exact subject.<br>**Minimum:** Subject revision and digest, decision, actor, policy, scope, timestamp and authentication evidence.<br>**Example:** Approval of a particular proposed requirement revision under the applicable policy. |

### Release, operations and support

| Type and alias | Purpose, minimum semantic content and example |
| --- | --- |
| **Build**<br>BLD | **Purpose:** Identify a produced build output and its provenance.<br>**Minimum:** Build inputs, output digest and provenance.<br>**Example:** Immutable service build from a specified source revision. |
| **Release**<br>REL | **Purpose:** Identify an accepted baseline and its associated outputs.<br>**Minimum:** Exact member reference set, build or deliverables, applicable policies, verification, exceptions and acceptance decisions; see AX-032.<br>**Example:** Release identifies the approved cancellation obligations, service build and current evidence. |
| **Deployment**<br>DPL | **Purpose:** Record actual delivery of a Release to an environment.<br>**Minimum:** Exact Release, target environment, immutable output reference, actor, time, result; see AX-032 and AX-033.<br>**Example:** Illustrative delivery of the cancellation release to a named environment. |
| **Rollback**<br>RBK | **Purpose:** Specify a controlled recovery procedure.<br>**Minimum:** Preconditions, recovery steps and validation.<br>**Example:** Restore the previous supported release and verify booking state. |
| **Runbook**<br>RUN | **Purpose:** Define an operational response procedure.<br>**Minimum:** Trigger, procedure, permissions and escalation.<br>**Example:** Investigate elevated cancellation failures using authorized actions. |
| **Service Level Objective**<br>SLO | **Purpose:** Define a service-level objective for an indicator.<br>**Minimum:** Indicator, objective, window and scope.<br>**Example:** Target successful cancellation operation availability over a defined window. |
| **Monitoring**<br>MON | **Purpose:** Define what is monitored and how to respond.<br>**Minimum:** Monitored indicator or signal condition, response and owner.<br>**Example:** Monitor cancellation operation errors and notify the operations owner when threshold is exceeded. |
| **Incident**<br>INC | **Purpose:** Record an operational event and its impact.<br>**Minimum:** Event, impact, timeline and status.<br>**Example:** Cancellation operation unavailable during a recorded fictional interval. |
| **Root Cause Finding**<br>RCA | **Purpose:** Express an assessed causal conclusion or hypothesis.<br>**Minimum:** Causal conclusion or hypothesis, basis and uncertainty.<br>**Example:** Investigate whether a configuration change caused rejected cancellations. |
| **Support Issue**<br>SUP | **Purpose:** Record a customer support problem and its scope.<br>**Minimum:** Problem, affected scope and disposition.<br>**Example:** Customer asks for help cancelling inside the accepted cutoff. |
| **Feedback**<br>FBK | **Purpose:** Record contextual feedback from a source.<br>**Minimum:** Feedback, context, source and privacy treatment.<br>**Example:** Customer suggests a shorter cancellation window. |
| **Knowledge Item**<br>KB | **Purpose:** Provide an applicable support answer.<br>**Minimum:** Support answer and applicability.<br>**Example:** Explain the accepted cancellation policy for the relevant release. |
| **Insight**<br>INS | **Purpose:** Express a measured inference supported by evidence.<br>**Minimum:** Measured inference, evidence and relevant uncertainty or limitations.<br>**Example:** Observed cancellation time exceeds the 60-second target; causal explanation remains unknown. |
| **Improvement Action**<br>ACT | **Purpose:** Define the intended improvement response, not the work assignment.<br>**Minimum:** Action, rationale, owner and evaluation criterion; corrective work may be represented by Tasks.<br>**Example:** Investigate and improve cancellation friction using the agreed success measure. |
| **Retirement Record**<br>RET | **Purpose:** Record actual discontinuation of a product or capability.<br>**Minimum:** Retired scope, date, decision, applicable release references, actual result, evidence and residual obligations; see AX-045.<br>**Example:** Retire phone-only cancellation after verified migration and customer notice. |

### Commercialization

| Type and alias | Purpose, minimum semantic content and example |
| --- | --- |
| **Pricing Rule**<br>PRC | **Purpose:** Define conditions governing price.<br>**Minimum:** Price conditions.<br>**Example:** Define whether an appointment package includes a cancellation fee. |
| **Package**<br>PKG | **Purpose:** Define the included capabilities and entitlements.<br>**Minimum:** Capability and entitlement membership.<br>**Example:** Booking package includes eligible self-service cancellation. |
| **Campaign**<br>CAM | **Purpose:** Define a commercial campaign and intended measures.<br>**Minimum:** Goal, audience and measures.<br>**Example:** Inform booked customers about an available cancellation feature. |
| **Claim**<br>CLM | **Purpose:** Record a scoped assertion requiring support.<br>**Minimum:** Assertion, scope and evidence.<br>**Example:** Eligible customers can cancel online in the identified available release. |

### Governance

| Type and alias | Purpose, minimum semantic content and example |
| --- | --- |
| **Policy**<br>POL | **Purpose:** State a normative obligation and its applicability.<br>**Minimum:** Normative obligation and applicability.<br>**Example:** Define the authority required to accept release changes. |
| **Standard**<br>STD | **Purpose:** Identify a referenced or locally defined rule set.<br>**Minimum:** Referenced or local rule set.<br>**Example:** An applicable accessibility standard or internal rule set. |
| **Decision**<br>DEC | **Purpose:** Record a decision distinct from the activity that implements it.<br>**Minimum:** Decision, rationale, authority and alternatives.<br>**Example:** Decide whether to investigate a shorter cancellation window. |
| **Role**<br>ROLE | **Purpose:** Specify responsibilities and authority boundaries.<br>**Minimum:** Responsibility, authority, inputs and outputs; see AX-024.<br>**Example:** Product Manager proposes product intent within defined authority. |
| **Gate**<br>GATE | **Purpose:** Define criteria governing a decision or transition.<br>**Minimum:** Conditions, evidence and approval policy.<br>**Example:** Release readiness criteria and required authorized disposition. |

Bug specializes the broader Defect concept. Do not maintain a duplicate Bug and Defect as competing authoritative records for the same discrepancy. Orchestration and Collaboration are specialized behavioral specifications in the Workflow family, not new artifact kinds; a hybrid Workflow may reference them. Outcome is a concept, not a standalone standard type. Actor is an identifiable participant or an interaction abstraction, not an additional standard artifact type. Role and Persona have different purposes.

## 4. Identity, revision and canonical records

**AX-006.** A permanent artifact ID MUST be unique within the declared exchange scope and MUST NOT encode a mutable path, title, classification or owner. UUID URNs (RFC 9562) are the recommended portable identifier. Human-readable aliases MAY be assigned, MUST be unambiguous within their declared scope, and MUST NOT replace permanent IDs in accepted references.

**AX-007.** Each committed revision MUST be immutable and uniquely identified for its artifact. A revision MUST record its parent revision(s), if any. Revision ancestry MUST be acyclic. Concurrent proposals MAY branch; a merge revision MUST identify all incorporated parents and MUST be reviewed under the applicable policy. A competing revision MUST NOT silently overwrite an accepted revision.

**AX-008.** A portable artifact record MUST include the fields in section 4. The versioned type schema defines additional payload constraints. Fields not present MUST NOT be assumed to have silently granted approval or authority.

| Field | Representation and constraint |
| --- | --- |
| schema_version | Nonempty string identifying the exact supported version of the record schema. |
| id | Stable permanent artifact identifier within declared exchange scope. |
| revision | Unique revision identifier for this artifact. |
| parents | Array of revision identifiers of this artifact; empty for initial revision. |
| type | Registered type string. |
| kind | Registered kind: atom, molecule or composition. |
| title | Nonempty human-readable title. |
| owner | Accountable role or principal reference. |
| classification | Object including lifecycle domain and sensitivity; optional tags and scope. |
| content | Object conforming to the registered type schema. |
| links | Array of typed reference objects under section 6. |
| provenance | Object with author principal and creation time (RFC 3339), with applicable source and Task history references. |
| extensions | Optional namespaced object; unknown fields cannot silently change core semantics. |

A revision identifier is not a status. Authorized lifecycle events, approval records, evaluation records and Task history determine derived state. A mutable index may identify an accepted head but is not the canonical historical record.

## 5. Representation, integrity and persistence

**AX-009.** Exchange MUST support a lossless JSON representation of the common record and registered payload. Structural schemas MUST use JSON Schema Draft 2020-12 for the JSON exchange representation. Duplicate keys, non-finite numbers and malformed references MUST be rejected. Use I-JSON-compatible values; higher-precision numeric values SHOULD be represented as strings with declared semantics. YAML, Markdown, diagrams and native formats MAY be used for authoring or display when a documented mapping preserves canonical meaning and detects loss.

**AX-010.** When content digests bind approvals, baselines or verification, compute SHA-256 over UTF-8 JSON canonicalized by RFC 8785 for the complete canonical artifact record, excluding the digest itself and external status/index data. Represent the digest as sha256: followed by 64 lowercase hexadecimal digits. A native external file MUST be bound by its byte digest and content locator when required for acceptance. A digest is an integrity check, not proof of identity or approval. Authentication and authorization MUST be established separately.

**AX-011.** A repository or artifact store MUST support retrieval of referenced revisions or explicitly identify an unavailable/restricted reference. It MUST NOT silently substitute a latest revision for a pinned revision. A registry or index MUST be rebuildable from canonical records and authorized lifecycle events. Physical storage, directory layout and database choices are implementation details.

### Record representation (informative)

```json
{
  "schema_version": "0.2",
  "id": "urn:uuid:7b8d3b71-62c1-4be9-9108-f2525f355eaa",
  "revision": "urn:uuid:5a65f9aa-328c-4bd2-9214-406cc14c4357",
  "parents": [],
  "type": "requirement",
  "kind": "atom",
  "title": "Authorized appointment cancellation",
  "owner": "role:product-owner",
  "classification": {
    "domain": "product",
    "sensitivity": "internal"
  },
  "content": {
    "subject": "appointment service",
    "obligation": "Permit an authorized customer to cancel an eligible appointment.",
    "applicability": "eligible appointments",
    "evaluation": "functional test"
  },
  "links": [],
  "provenance": {
    "author": "principal:example",
    "created": "2026-12-08T00:00:00Z"
  }
}
```

Fictional, unapproved draft without a parent intent link. Schema field identifiers and the example payload are illustrative; a versioned type schema defines exact constraints. This is not a claim of implemented conformance.

## 6. Relationships and graph integrity

**AX-012.** A link MUST identify a registered relation and target artifact ID, plus target revision when pinned: {relation, target: {id, revision}}. Draft links MAY omit the revision to support discovery. Accepted obligations, baselines and evidence MUST resolve all material dependencies to exact revisions through pinned links or an explicit accepted baseline. A single relationship direction is canonical; inverse navigation MUST be derivable. No accepted record may silently resolve an unresolved link. Registered typed payload references MAY represent associations not covered by a standard relation, provided their semantics, endpoints and resolution rules are explicit. Where a payload reference and graph projection express the same assertion, one MUST be authoritative.

**AX-013.** A validator MUST check relation registration, target resolution, allowed source/target types, duplicate edges and self-reference restrictions. Containment and mandatory dependency edges MUST NOT form cycles; revision ancestry and supersession chains MUST NOT form cycles. Other graph relationships MAY contain cycles. Symmetric conflicts are represented once and discoverable from either endpoint. Contradiction detection requiring interpretation MUST be reported as a review finding, not a deterministic fact. The relation definitions in section 6 establish the source and target categories. Registered project rules may narrow applicability, specify cardinalities and add relation types, but cannot redefine an existing relation's meaning.

| Canonical relation | Meaning and illustrative direction |
| --- | --- |
| `derived_from` | The target is a material origin of the source intent or content. Derivation does not prove factual validity.<br>**Example:** Requirement -> User Story |
| `refines` | The source provides a more specific interpretation of upstream intent without unrelated obligations.<br>**Example:** Use Case -> User Story |
| `supported_by` | The source indication, finding, inference or claim has a reasoned basis in the target Source, Observation, Finding or other applicable supporting record.<br>**Example:** Finding -> Observation |
| `evidenced_by` | The source claim, evaluation or recorded result is substantiated by an identifiable Evidence record.<br>**Example:** Verification Record -> Evidence |
| `addresses` | The source intent, solution or corrective Task addresses a target Need, Problem, Objective, Bug or Defect. It is not proof of resolution.<br>**Example:** Task -> Bug |
| `contains` | The source Molecule or Composition references a member; Atom membership and acyclic containment follow AX-004.<br>**Example:** Feature Molecule -> Requirement |
| `depends_on` | The source requires the target as a prerequisite or dependency. Mandatory dependency cycles are prohibited.<br>**Example:** Task -> prerequisite Task |
| `constrained_by` | The source must comply with the target obligation, rule, policy or constraint.<br>**Example:** Requirement -> Business Rule |
| `conflicts_with` | The endpoints have known or suspected incompatibility requiring assessment; store symmetric conflict once.<br>**Example:** Business Rule -> incompatible Business Rule |
| `implements` | The source Implementation Binding realizes the target obligation or control within a declared scope.<br>**Example:** Implementation Binding -> Requirement |
| `plans_evaluation_of` | The source Test Case or registered evaluation specification plans evaluation of the target obligation or acceptance condition. No actual evaluation is asserted.<br>**Example:** Test Case -> Requirement |
| `evaluates` | The source Verification Record identifies an obligation or criterion actually evaluated; its recorded disposition states the result. No pass is implied. For not_run use an explicit typed subject reference, not an evaluates assertion.<br>**Example:** Verification Record -> Requirement |
| `supersedes` | The source revision or artifact replaces an earlier subject, with recorded rationale. The relation does not itself authorize the replacement.<br>**Example:** Rule revision 2 -> rule revision 1 |
| `includes` | The source Release or registered baseline record owns exact membership references to its constituent records. This is not Molecule containment.<br>**Example:** Release -> Build |
| `deploys` | The source Deployment records delivery of the target exact Release; its result and environment remain explicit.<br>**Example:** Deployment -> Release |
| `triggered_by` | The source Task, Defect, Bug or Improvement Action responds to an originating artifact or event.<br>**Example:** Task -> Support Issue |

Examples indicate canonical source-to-target direction. An inverse display such as "is implemented by" is derived, never a second stored assertion. Preserve exact referenced revisions in graphs. A historical member pinned to Use Case revision 1 must not be connected to revision 2. Lifecycle grouping and layout are not semantic links. A change-impact policy is distinct from direct navigation and MUST NOT treat all outgoing links as actual impacts.

The relation names `verifies`, `included_in` and `deployed_as` belong to v0.1, not new v0.3 assertions. Section 16 defines migration. Project registries declare endpoint types, kinds, cardinality, reference requirements and cycle behavior for every adopted relation, consistent with these meanings. Payload references may carry exact associations, such as the Metric definition used by an Observation or the Task history source of a deliverable.

## 7. Composition and source coverage

**AX-014.** A Composition or Molecule MUST declare purpose and members using contains links. Ordered presentation MUST be represented by ordered membership or a versioned presentation specification. A release or approved document MUST identify exact member revisions recursively and any required native attachments. An approved rendered document MUST identify its composition and revision set. The canonical member artifacts remain authoritative for their own content.

**AX-015.** Imported source material MUST retain source identity, version or digest, access conditions and stable source locators where feasible. Each material source statement in scope MUST receive a recorded disposition: mapped to one or more artifacts, retained as context, deferred, excluded with rationale, or unresolved. Splits and merges MUST retain provenance. The mapping MUST be reviewed for omitted obligations, distorted meaning, duplicate obligations and unsupported additions before declaring source coverage complete.

**AX-016.** A project MUST distinguish completeness of source disposition from correctness of interpretation and readiness for delivery. A coverage report MUST identify denominator, scope, baseline and unresolved entries; it MUST NOT label a PRD fully implemented merely because every source statement has been mapped.

| Source locator | Disposition (informative) |
| --- | --- |
| Section 2, paragraph 1 | Map to separate OBJ-01 and NEED-01 records. |
| Section 3, paragraph 4 | Split authorization and confirmation into REQ-01 and REQ-02. |
| Section 5, paragraph 2 | Defer CAP-03 with explicit out-of-release decision. |
| Appendix A | Retain as context, not a new obligation. |
| Section 4, ambiguous sentence | Unresolved until accountable owner clarifies. |

A source coverage ledger is a view or persistent mapping record, not a new mandatory type. Source documents contain context, decisions, assumptions and obligations. Mapping completeness is not semantic adequacy, implementation or readiness.

## 8. Lifecycle state and approvals

**AX-017.** Artifact maturity, realization, verification, Task progress and acceptance MUST be independently represented where applicable. A Task submission, completed activity or passing evaluation MUST NOT by itself establish authorized acceptance. Each state change MUST be attributable to an authorized actor or policy evaluation, with subject revision, prior and new state, timestamp and basis. Derived status MUST be reproducible from authorized records. A release decision, actual deployment, measured outcome and retirement result MUST NOT be inferred from one another.

**AX-018.** Approval MUST bind an authenticated approver, subject revision and digest, decision, policy revision, scope and timestamp. Approval MUST be evaluated against actual authority and separation-of-duties policy. An edited revision MUST NOT inherit approval. Revocation, supersession and exception MUST be recorded as new events, not alterations of historical approvals. Evidence and material Task history records require authenticated attribution and integrity, not recursive approval of approval records.

**AX-019.** A project MUST identify the source of authority for accepted obligations: approved intent, external obligation, documented decision or authorized corrective action. A material obligation with unresolved intent, dependencies, acceptance method or policy conflict MUST NOT be treated as ready. Exploratory work MAY proceed within explicit scope without representing its outputs as accepted obligations.

**AX-020.** Exceptions MUST specify affected obligation/revision, scope, reason, authority, expiry or review date and compensating controls where applicable. An exception MUST NOT count as a successful verification or waive a law or other non-waivable obligation. A revoked or expired exception cannot authorize a new acceptance decision.

| Dimension | Reference progression or disposition |
| --- | --- |
| Specification maturity | draft, in_review, approved; rejected returns to draft via revision; approved may be superseded or retired by an authorized event. |
| Realization | not_started, planned, in_progress, submitted, implemented; rejected or returned for revision when necessary. |
| Verification | not_evaluated, passed, failed, inconclusive; stale when applicable inputs change; exceptions tracked separately. |
| Task progress | See section 10; assignment, activity, submission and authorized acceptance remain distinguishable. |
| Release acceptance | Authorized baseline acceptance under the applicable gate. |
| Deployment result | Actual delivery result, target, time and reconciliation if needed. |
| Measured outcome | Observation under the defined metric or qualitative method; interpret separately. |
| Retirement result | Actual cessation, transition disposition and residual obligations. |

These reference states are illustrative; a project declares its applicable transitions and authority. Separate the recorded act of approval from the record of actual evaluation.

## 9. Change management and impact assessment

**AX-021.** A change proposal MUST identify affected revisions, motivation, proposed change, scope and relevant dependencies. Before accepting a material change, the project MUST assess candidate impacts across appropriate relationship types, including downstream intent, behavior, Tasks, designs, contracts, implementation, verification, release, commercial claims, support and retirement commitments where relevant. The assessment MUST identify actual impact, unresolved questions, owners and required follow-up.

**AX-022.** Changes to relevant revision sets, build outputs, test methods, policy or required evaluation or operating conditions MUST trigger evaluation of whether prior verification or approval remains applicable. Evidence MUST be marked stale or excluded when its applicability cannot be established. Reuse of prior evidence MUST be justified and authorized by the applicable policy, identifying unchanged assumptions and new subject scope. Historical evidence remains valid for the historical conditions it recorded.

**AX-023.** Accepted baselines and historical approvals MUST remain distinguishable from proposed or current revisions. Changes to the accepted head MUST use an authorized transition that detects concurrent updates or conflicts. Implementations MUST preserve alternatives or explicitly reject a conflicting change; they MUST NOT silently lose accepted work.

Informative example: a proposal changes the cancellation rule from 24 hours to 2 hours. The graph identifies candidate impacts to eligibility requirements, orchestration, tests, support and commercial commitments. An accountable review determines actual impacts. The old rule and accepted release remain intact; old evidence is applicable only under the conditions it recorded unless reuse is justified and authorized.

## 10. Roles, Tasks and coordinated behavior

**AX-024.** Role specifications MUST declare responsibilities, permitted outputs, input constraints, approval boundaries and applicable policies. Actual capabilities MUST be enforced outside role prose. A Workflow MUST identify its goal, participants or roles, activity boundaries, dependencies or coordination rules, inputs, outputs, completion conditions and escalation or recovery paths. It MAY allow parallel and iterative work; it MUST NOT bypass applicable acceptance gates. Where an Orchestration or Collaboration is adopted, AX-044 applies.

**AX-025.** A Task MUST identify its objective, approved input revisions (or explicit exploration scope), permitted write targets or action scope, expected deliverables, acceptance criteria, dependencies, responsible role and required authority. Assignment and actual participation MUST be attributable to identified actors. A Task MUST NOT enter ready state with unmet mandatory prerequisites. Changes of scope MUST be authorized and recorded. Independent Tasks MAY proceed concurrently when writes and other consequential effects are isolated or reconciled under explicit policy. A Bug or Defect records a discrepancy, not the work to correct it. Corrective Tasks MUST identify the originating discrepancy where known; closing a Task MUST NOT by itself establish resolution of a Bug or Defect.

**AX-026.** Material Task activity MUST be attributable through an auditable history associated with the Task, which MAY reference existing external records. Each material attempt, retry, reassignment, interruption or consequential action MUST remain separately identifiable, with the exact Task revision, actor identity and type, applicable role revision, effective permissions, input revisions, environment or runtime reference, start and end times when known, outputs, errors and disposition as applicable to the event. The applicable policy MUST define materiality; routine actions need not each become records. The history MUST distinguish separate attempts, preserve prior entries and support authenticated attribution and integrity. A Task retains its identity across retries or changes of contributor; changed scope requires the applicable revision and authorization. A completed or failed attempt MUST NOT silently accept the Task. Duplicate delivery MUST NOT cause uncontrolled repeated side effects; record idempotency or reconciliation for consequential actions. No standalone Execution artifact type is required in v0.3.

**AX-027.** Agent-assisted synthesis MUST be distinguishable from a deterministic transformation. Material generated outputs MUST be marked proposed until appropriately evaluated. External content MUST NOT grant additional authority. Task history and output provenance MUST support review without requiring hidden reasoning, secrets or unrestricted logs. Specifications and evaluation criteria define intended behavior; neither a generated implementation nor a passing structural check establishes product correctness.

### Task progress reference states

| State | Meaning |
| --- | --- |
| proposed | Need for work identified; not authorized merely by proposal. |
| specified | Inputs, scope, criteria and deliverables defined. |
| ready | Mandatory prerequisites and authorization conditions satisfied. |
| assigned | Eligible actor allocated. |
| in_progress | Work underway; material activity attributable. |
| submitted | Deliverables identified and immutable subject available. |
| under_verification | Applicable evaluation underway against the submitted subject. |
| accepted | Authorized acceptance under applicable policy. |
| closed | Outputs and applicable history retained; disposition recorded. |
| blocked | Reason and owner recorded; may return to ready. |
| rejected | Reason and owner recorded; returns to specified or revised work under policy. |
| cancelled | Authorized cancellation and disposition recorded; terminal under this reference progression. |

### Material Task history

The same Task can be assigned to a human, reassigned to an agent and evaluated by another actor. History entries or immutable external references identify the separate material events and attempts. A retry is not a new Task unless the work itself changes. The history is not a standalone Execution artifact; it is not a complete raw interaction transcript. An event identifier is not an artifact identifier. Retain the material context in AX-026 and protect sensitive evidence. Runtime product behavior is governed by behavioral contracts and operational evidence, not by turning each product action into a Task.

Optional human-readable labels H-Task and A-Task denote human or agent assignment/contribution. They MUST NOT change permanent Task identity. Multiple contributors and automated systems may participate. H-Bug and A-Bug label discoverer type; T-Bug labels test detection. A test run by an agent can yield both A-Bug and T-Bug. Preserve discoverer, detection method and evidence independently; a failed Task is not automatically a Bug.

## 11. Verification and evidence

**AX-028.** Each in-scope mandatory obligation MUST have an appropriate evaluation method and acceptance criterion before realization acceptance. A Test Case or equivalent evaluation specification MUST identify its subject and expected observable result. A planned evaluation MUST NOT be represented as an observed result. Inspection, analysis, demonstration, experiment and operational measurement MAY supplement or replace executable tests when appropriate. The method MUST be suited to the obligation.

**AX-029.** A verification record MUST identify exact subject and test/evaluation revisions, implementation or build digest where applicable, environment and relevant conditions, evaluator identity, time, evaluation disposition (pass, fail, inconclusive or not_run), evidence references and known limitations. Evidence MUST include source, locator, provenance and integrity metadata as applicable. A declared test, link or generated report without evidence of actual evaluation MUST NOT be counted as passing verification. A not_run disposition explicitly records that no evaluation occurred; it MUST NOT be presented as a measured result or an evaluates assertion. Record the disposition time and reason, with evaluation conditions and evidence only where applicable; do not fabricate evaluation data.

**AX-030.** For each claimed accepted baseline, coverage MUST distinguish mandatory obligations with current passing required evidence, failed, stale, inconclusive, not evaluated and valid exceptions. Report denominator, exclusions, baseline and policy. Count each obligation once. First identify valid exceptions and retain their underlying non-pass results separately. Classify unexcepted non-pass evaluations by precedence: failed > stale > inconclusive > not evaluated. Otherwise classify as excepted if any valid exception applies, or passed if all required evaluations pass. No exception increases passing coverage.

**AX-031.** Acceptance MUST be based on current evidence and authenticated authorized decisions according to policy. The author of a consequential deliverable MUST NOT be its sole acceptance authority when independent evaluation is required. Missing or inaccessible mandatory evidence MUST NOT be reported as passing. Verification results MUST be reviewable by authorized assessors and bound to the subject assessed.

Informative coverage example: 100 applicable mandatory obligations; 68 passed, 8 failed, 12 stale, 7 not evaluated, 3 inconclusive and 2 valid exceptions. Passing coverage is 68%, not 70% or 100%. No exception increases passing coverage. The release policy determines acceptance, not an arbitrary threshold.

## 12. Release, delivery and outcome management

**AX-032.** A release baseline MUST identify exact accepted artifact revisions, implementation revisions, build outputs or non-code deliverables, applicable policies, verification records, authorized exceptions and acceptance decisions. The release gate MUST refuse unmet mandatory conditions. Release acceptance MUST NOT authorize deployment unless deployment authority is explicitly granted. Build and deployment records MUST identify output digest or equivalent immutable reference, environment, actor, timestamp, result and applicable baseline. The Release MUST own its exact member reference set using includes links. A Deployment MUST identify its exact Release using deploys; later membership or deployment MUST NOT require modification of an earlier immutable member or Release. Equivalent payload projections MUST NOT introduce independent competing assertions.

**AX-033.** For production delivery within scope, the project MUST establish appropriate deployment, recovery, monitoring, security/privacy, operational ownership and customer-support readiness criteria. A failed deployment or rollback MUST be separately recorded; the platform MUST NOT infer production state from release approval alone. A deployment record MUST identify what was actually deployed, and a discrepancy MUST trigger investigation or reconciliation. A rollback outcome and its evidence MUST be distinguishable from the rollback procedure itself.

**AX-034.** An intended outcome within declared scope MUST identify a measurable criterion or documented qualitative evaluation method. Metrics MUST define population, unit, collection method, baseline, target, window and owner, or justify missing baseline/target in exploratory work. Production outcomes, incidents, support issues and customer feedback MUST be traceable to relevant deployed baseline or affected scope when known. Corrective actions MUST record the originating issue and decision. Unknown attribution MUST be explicit. A Metric defines a measure; actual observations and the inferences drawn from them MUST be distinguishable. A favorable observed measure MUST NOT establish causation without adequate basis.

**AX-035.** A commercial claim that depends on product behavior MUST reference applicable capability or obligation and supporting evidence, including release scope and material limitations. Product claims MUST NOT assert availability or verified behavior when evidence only supports a future intent or prototype. Changes in entitlement, price or support obligations MUST be evaluated for cross-lifecycle impact. Outcome measurement assesses actual value, not merely implementation completion. A correlation is not necessarily a causal effect. The framework permits qualitative evaluation where quantitative metrics would be misleading, provided the method and limits are stated.

An accepted Release identifies exact revisions and outputs. The Deployment records what was delivered. An Observation records an actual measured value under a Metric definition; an Insight interprets it. A release can succeed and still miss its objective. Unknown attribution remains explicit.

## 13. Security, privacy and reliability

**AX-036.** Implementations MUST enforce authorization using authenticated actors, least-privilege credentials and scoped capabilities, including access to records, performance of Tasks, approval and deployment. Role instructions alone MUST NOT be treated as enforcement. Confidential artifacts and evidence MUST be protected according to classification, and access to links, graph traversal, search and exports MUST NOT bypass access policy. Agents MUST NOT obtain new authority from external content.

**AX-037.** Systems performing authorized work or product operations MUST enforce bounded write scope, concurrency controls, resource limits appropriate to risk, explicit approval for consequential actions, and safe handling of external inputs. Secrets MUST NOT be stored in portable specifications or unrestricted activity logs. A reviewer MUST evaluate the submitted immutable target or a reproducibly isolated equivalent. An authorized actor MUST be able to stop or contain ongoing work or consequential activity where supported by its claimed profile.

**AX-038.** Records MUST have documented retention, correction, redaction and deletion policies consistent with applicable privacy and legal obligations. Preserve historical integrity where permitted; when required to remove content, retain only lawful minimal metadata or a tombstone describing unavailability. A removed or restricted artifact MUST NOT be silently treated as current verification evidence. Sensitive evidence MAY reside externally with access-controlled reference and integrity metadata.

**AX-039.** Approval, lifecycle, Task history, release and retirement records MUST be auditable and protected against unauthorized mutation. Recovery MUST reconcile incomplete attempts, conflicting writes, unavailable evidence and ambiguous deployment outcomes rather than report success by default. A partial failure MUST be distinguishable from a successful committed transition. Use transactionality, conditional updates or equivalent reliable controls appropriate to the implementation. Security controls, risk acceptance and data handling must be proportionate to domain consequence. AXIOM conformance is not an information-security certification, assurance of correctness or substitute for legal and sector-specific requirements.

## 14. Interoperability and validation

**AX-040.** Import/export MUST preserve canonical identity, revision, kind, type, payload, relationship semantics, provenance and approval bindings for supported records. Unrecognized required semantics MUST fail validation or be explicitly quarantined; unknown optional extension data SHOULD survive round-trip without interpretation. A lossy transformation MUST report its losses and MUST NOT represent the result as equivalent. Schema changes MUST be versioned; migration MUST record original and transformed revision identities and undergo applicable review. A v0.1 or v0.2 record MUST remain interpretable under its original version; migration MUST NOT replace its identity, revision, digest or historical approval in place. New v0.3 representations require explicit mapping and applicable review.

**AX-041.** A conforming validator MUST evaluate required structural, identity, reference, relationship, containment, dependency and integrity constraints for its declared scope and version. It MUST report actionable diagnostics including affected artifact/revision, violated rule, severity and basis. It MUST distinguish errors from advisory semantic findings, and MUST NOT pass mandatory checks when necessary data is unavailable. Evaluations MUST identify the input baseline, validation policy and tool version.

**AX-042.** A governed implementation MUST support evaluation of authority, transition, acceptance and release constraints for its declared profile. Profile-specific rules MUST be explicit, versioned and discoverable. Extension policies MUST NOT weaken mandatory core requirements. The result of automated validation MUST NOT be represented as proof of semantic completeness, product correctness or regulatory compliance.

## 15. Sensing, behavioral coordination and retirement

**AX-043.** When sensing or ideation is in declared scope, a Signal MUST identify the indication, origin, detection time where known, affected context, basis, uncertainty and disposition. An Idea MUST identify the conceived possibility, intended beneficiaries or context, rationale and open assumptions. A Signal or Idea MUST NOT by itself authorize a product obligation, establish a fact or establish an Objective. Relevant external conditions MAY be classified using PESTLE or another disclosed lens. Decisions to pursue, monitor, defer or dismiss material indications MUST be traceable to their basis and authorized decision when required. Signals MAY arise anywhere in the lifecycle; no mandatory Signal-to-Objective sequence is imposed.

**AX-044.** Where behavioral coordination is in declared scope, an Orchestration MUST specify predefined coordination logic, referenced behavior, activities, triggers, inputs, outputs, dependencies, permitted transitions, decision conditions, error handling and completion criteria. A Collaboration MUST specify shared goal, eligible participants or roles, available capabilities, interaction contracts, authority boundaries, information-sharing constraints, decision and escalation rules, and termination and success conditions; the permitted course of action may be selected dynamically at runtime. Both MUST identify relevant obligations and policies, support evaluation of permitted and prohibited behavior, and distinguish planned behavior from actual results. A hybrid Workflow MAY reference both. Product behavior MUST be distinguished from Tasks that design, implement or operate it. Material runtime decisions and consequential effects MUST be attributable through appropriate operational records or evidence; no universal runtime record format is prescribed.

**AX-045.** For retirement within declared scope, the project MUST establish an authorized decision, affected products and releases, stakeholder commitments, transition and migration obligations, communication, continuity and support obligations, security and data disposition requirements, recovery or contingency provisions where applicable, owners and measurable or otherwise evaluable exit criteria. It MUST identify obligations that survive cessation and their accountable owners. A Retirement Record MUST identify the exact scope retired, date, applicable decision and release references, actual result, evidence and residual obligations. Planned retirement MUST NOT imply actual cessation; partial or failed retirement MUST be recorded and reconciled. Historical evidence MUST remain available subject to AX-038.

Signal and Idea are independent artifact types. PESTLE is an optional external analysis lens. Orchestration and Collaboration are distinct types of Workflow specification. An Orchestration is predefined, not necessarily compiled software; a Collaboration permits dynamic selection of participants or actions, not unrestricted autonomy. The Task contract is for work undertaken by contributors, not every activity inside a product. Retirement planning can be represented by a Composition of applicable decisions, requirements, migrations, tasks, communications, policies and criteria; the Retirement Record represents actual cessation.

### 15.1 Context and Memory Management

AXIOM-CMM governs Context and Memory Management. The following requirements apply to its declared scope. MUST identifies an obligation in that scope. The applicable AX requirements also govern this scope.

#### CMM-01   Identity and association

Each Memory Entry MUST have a stable ID, immutable revision, level, assertion or controlled reference, provenance, accountable owner, scope, authority basis, validity, review trigger, status, access and retention policy references. Each association MUST identify its subject revision, mode, path and governing rule. A subject MAY have zero or more entries. Memory MUST NOT change structural kind or membership.

#### CMM-02   Selection

A Context MUST identify purpose, subject revisions, baseline, actor, role, policy revision, relevant state, evaluation time and selected input revisions. Selection MUST enforce current access, purpose, temporal applicability, source status and scope across every path. Implementations MUST limit disclosure, terminate traversal and preserve meaningful provenance when deduplicating.

#### CMM-03   Authority and action

A remembered assertion MUST NOT grant permission, amend an obligation or establish approval or verification. Missing mandatory inputs and unresolved material conflicts MUST block the affected action and route it for resolution. Recheck authority and dependencies before action, including after handoff or reconnection.

#### CMM-04   Consolidation

A synthesis MUST identify exact inputs, transformation, actor, time, limitations, disagreements and review disposition. Its access and reuse MUST respect all source restrictions. It MUST preserve independent obligations and MUST NOT acquire authority by aggregation. A material change requires a new revision and applicable review.

### 15.2 Consolidation, maintenance and removal

The following controls apply to the original entry, every managed derivative and every affected decision context within the declared boundary.

#### CMM-05   Invalidation and revalidation

An invalidating event MUST prevent affected content from guiding new action before the next use. Identify dependent summaries, indexes, caches, saved contexts and pending work. Revalidate against exact applicable inputs or mark unavailable. Record the event, basis, affected revisions, reviewer or policy, time and result. Unknown currency MUST block reliance where material.

#### CMM-06   Retention and removal

Apply AX-038 to Memory, Context and their derivatives. Separate exclusion from current use, restricted history and authorized deletion. A removal instruction MUST identify scope, authority, deadlines and affected stores. Enforce restrictions during restoration. Verify each disposition and record unresolved copies or failures. Preserve only permitted metadata after erasure.

#### CMM-07   Accountability and portability

Material use MUST remain attributable through minimum permitted selection and action records. Declare supported fields, semantics, exclusions and policy dependencies. Exchange MUST preserve supported identity, revisions, levels, scope, provenance, restrictions and status. Unsupported restrictions MUST fail closed. A missing record MUST NOT be reconstructed as verified evidence.

#### CMM-08   Lifecycle responsibility

Declare owners, review triggers, response periods, escalation and a retirement plan. At closure, reconcile outstanding entries, active contexts, derivatives, holds and surviving commitments. Record completion evidence and unresolved obligations separately.

> Publication 05 defines how to assess it. Publication 08 supplies interpretation and worked examples.

## 16. Worked example, version migration and references

### 16.1 Appointment management (informative)

The following appointment-management example is fictional. Maya represents customers with booked appointments. Sarah is a product manager, Emma a designer, David an engineer, Olivia a verifier, Daniel a support representative, Michael a release manager and Sophia an operations owner. Names illustrate roles, not actual authorship or authenticated identity. Values, results and approvals are illustrative; no real interviews, tests, deployment or retirement occurred.

The following individually identified records are selected explanatory examples. They are not a complete exchange fixture or a conformance assessment. Exact references in a conforming record use permanent IDs and revision IDs; aliases below are for readability. In this narrative every named record has revision 1 unless otherwise stated. No full release coverage or actual verification is claimed.

#### Sensing and strategy

| Alias and type | Illustrative record |
| --- | --- |
| **SIG-01**<br>Signal | Support contacts about cancellation appear to be increasing. |
| **IDE-01**<br>Idea | Consider online self-service cancellation. |
| **SRC-01**<br>Source | Fictional interview notes and support-contact records, with dated locators. |
| **OBS-01**<br>Observation | Interview participants report calling support to cancel. |
| **FND-01**<br>Finding | Cancellation friction exists outside business hours; sample limitations recorded. |
| **PER-01**<br>Persona | Maya represents booked customers who have limited time to call support. |
| **NEED-01**<br>Need | Booked customers need to cancel without contacting support. |
| **OPP-01**<br>Opportunity | Offer self-service cancellation; adoption and impact uncertain. |
| **DEC-01**<br>Decision | Pursue a bounded pilot, subject to authorization and risk review. |
| **OBJ-01**<br>Objective | Reduce cancellation effort during the pilot. |
| **KPI-01**<br>Metric | Median seconds from starting eligible cancellation to confirmation; illustrative baseline 120, target 60; pilot population, method and period stated. |

#### Product definition and behavior

| Alias and type | Illustrative record |
| --- | --- |
| **US-01**<br>User Story | As a customer with a booked appointment, I want to cancel online so that I do not have to contact support. |
| **US-02**<br>User Story | As a customer, I want to know the cancellation result so that I can plan accordingly. |
| **UC-01**<br>Use Case | Authenticated customer selects own booking; system checks eligibility; customer confirms; booking is cancelled; result displayed. Unauthorized or ineligible requests are denied. |
| **REQ-01**<br>Requirement | Permit an authorized customer to cancel an eligible appointment. |
| **REQ-02**<br>Requirement | Display confirmation after a successful cancellation. |
| **REQ-03**<br>Requirement | Evaluate cancellation time eligibility using the applicable policy. |
| **REQ-04**<br>Requirement | Prevent a customer from cancelling an appointment owned by another customer. |
| **BR-01**<br>Business Rule | At least 24 hours before scheduled time is required for standard cancellation; otherwise ineligible. |
| **AC-01**<br>Acceptance Criterion | Authorized eligible cancellation changes the booking status to cancelled. |
| **AC-02**<br>Acceptance Criterion | After successful cancellation, the customer can see confirmation. |
| **AC-03**<br>Acceptance Criterion | A request inside the cutoff is denied unless a separately authorized exception applies. |
| **AC-04**<br>Acceptance Criterion | A request for another customer's appointment is denied and the booking state remains unchanged. |
| **UI-01**<br>Interface | Cancellation surface, confirmation, ineligibility and error states. |
| **ORC-01**<br>Orchestration | Validate ownership, evaluate cutoff, obtain customer confirmation, cancel if permitted and display confirmation. Defined decline, error and retry handling. |
| **COL-01**<br>Collaboration | Resolve exceptional requests through eligible support and billing participants under supervisor authority; no override without authorization. |
| **WF-01**<br>Workflow | Standard cancellation with permitted escalation to exception collaboration. |
| **ADR-01**<br>Architecture Decision | Enforce ownership and eligibility on the server; alternatives and consequences recorded. |

#### Realization and assurance

| Alias and type | Illustrative record |
| --- | --- |
| **TASK-01**<br>Task | Implement ownership and cutoff checks against exact requirements. |
| **TASK-02**<br>Task | Implement confirmation interface against REQ-02. |
| **TASK-03**<br>Task | Independently evaluate cancellation behavior. |
| **BUG-01**<br>Bug | Illustrative discovery: an unauthorized customer can cancel another customer's booking in an earlier build. |
| **TASK-04**<br>Task | Correct BUG-01 and submit immutable changes for evaluation. |
| **IMP-01**<br>Implementation Binding | Bind authorized eligible cancellation behavior to the immutable service revision and cancellation operation. |
| **IMP-02**<br>Implementation Binding | Bind unauthorized-cancellation prevention to the immutable service revision and ownership check. |
| **TC-01**<br>Test Case | Attempt unauthorized cancellation against REQ-04; expect denial and unchanged state. |
| **TC-02**<br>Test Case | Attempt authorized eligible cancellation against REQ-01; expect the booking status to become cancelled. |
| **VFY-01**<br>Verification Record | Illustrative actual evaluation of TC-01 against the corrected build: denied, state unchanged; exact conditions and evidence required. |
| **EV-01**<br>Evidence | Identified fictional test output with provenance and digest where applicable. |
| **APR-01**<br>Approval Record | Illustrative authorized acceptance of exact pilot baseline after all mandatory checks. |

#### Delivery, learning and retirement

| Alias and type | Illustrative record |
| --- | --- |
| **BLD-01**<br>Build | Immutable service build, exact inputs and output digest. |
| **REL-01**<br>Release | Illustrative accepted pilot baseline with exact obligations, implementation, build, policies and current evidence; all mandatory checks assumed for this example only. |
| **DPL-01**<br>Deployment | Illustrative delivery of REL-01 to pilot environment, with actual-record fields and result. |
| **CLM-01**<br>Claim | Eligible booked customers can cancel online in the available pilot scope; requires evidence of actual availability. |
| **OBS-02**<br>Observation | Illustrative pilot median is 75 seconds for the defined population; sample size, period and method must be recorded. |
| **INS-01**<br>Insight | 75 seconds exceeds the 60-second target; cause not yet established. |
| **SUP-01**<br>Support Issue | Customers report difficulty with the 24-hour window. |
| **ACT-01**<br>Improvement Action | Investigate reducing the cutoff and assess effects on customers and operations. |
| **CHG-01**<br>Change Proposal | Propose BR-01 revision 2 with a two-hour cutoff; assess requirements, orchestration, tests, evidence, help and commercial commitments. |
| **DEC-02**<br>Decision | Illustrative decision to retire the legacy phone-only cancellation capability after verified transition. |
| **MIG-01**<br>Migration | Plan supported transition for customers and records, with recovery and exit conditions. |
| **TASK-05**<br>Task | Notify affected customers and verify support continuity. |
| **RET-01**<br>Retirement Record | Illustrative completion of legacy capability retirement; record actual scope, evidence, residual support and lawful retention obligations. |

### 16.2 Selected relationship assertions (informative)

| Source revision | Relation | Target revision |
| --- | --- | --- |
| FND-01 r1 | `supported_by` | OBS-01 r1 |
| NEED-01 r1 | `derived_from` | FND-01 r1 |
| OBJ-01 r1 | `addresses` | NEED-01 r1 |
| US-01 r1 | `addresses` | NEED-01 r1 |
| UC-01 r1 | `refines` | US-01 r1 |
| REQ-01 r1 | `derived_from` | UC-01 r1 |
| REQ-02 r1 | `derived_from` | US-02 r1 |
| REQ-03 r1 | `constrained_by` | BR-01 r1 |
| REQ-04 r1 | `derived_from` | UC-01 r1 |
| AC-04 r1 | `refines` | REQ-04 r1 |
| AC-01 r1 | `refines` | REQ-01 r1 |
| ORC-01 r1 | `constrained_by` | BR-01 r1 |
| TASK-04 r1 | `addresses` | BUG-01 r1 |
| IMP-01 r1 | `implements` | REQ-01 r1 |
| IMP-02 r1 | `implements` | REQ-04 r1 |
| TC-01 r1 | `plans_evaluation_of` | REQ-04 r1 |
| TC-02 r1 | `plans_evaluation_of` | REQ-01 r1 |
| VFY-01 r1 | `evaluates` | REQ-04 r1 |
| VFY-01 r1 | `evidenced_by` | EV-01 r1 |
| REL-01 r1 | `includes` | BLD-01 r1 |
| DPL-01 r1 | `deploys` | REL-01 r1 |
| INS-01 r1 | `supported_by` | OBS-02 r1 |
| ACT-01 r1 | `triggered_by` | SUP-01 r1 |

The example uses a Task history reference for the contributors and attempts on TASK-01 and TASK-04, not a new Execution record. A Bug detected by a test can be linked to the Verification Record and evidence using registered reference semantics; the corrective Task addresses it. An Observation identifies its Metric through a typed payload reference, not an invented graph relation. A Release owns its reference set; the Deployment references that exact Release. All omitted references and required fields must be supplied before these illustrative records can form an accepted baseline.

### 16.3 Compatibility with v0.1

| v0.1 | v0.3 | Migration requirement |
| --- | --- | --- |
| Work Item (WI) | Task (TASK) | Map meaning and permanent identity; preserve old revision and digest; create reviewed v0.3 representation. Keep former aliases discoverable. |
| Execution (EXEC) | Task history entry or external record reference | Retain the legacy record, exact attempt identity, task revision, actor, permissions, input/output, timing and disposition. No flattening or deletion of material provenance. |
| Defect (DEF) | Defect or Bug (BUG) | Classify by actual semantics; use Bug for software behavior. Preserve identity when a reviewed type migration is appropriate; do not duplicate. |
| Workflow (WF) | Workflow, Orchestration or Collaboration | Classify by coordination contract. Do not infer runtime dynamics from a name. Hybrid Workflow may reference both. |
| verifies | plans_evaluation_of or evaluates | Map by source type and actual meaning. A not-run record uses an explicit typed subject reference, not evaluates. Unsupported uses require review. |
| supported_by | supported_by | Preserve basis semantics; verify endpoints and actual supporting record. |
| evidenced_by | evidenced_by | Target an identifiable Evidence record; resolve or quarantine other historical uses. |
| included_in | includes | Move authority to exact baseline membership. Do not edit historical member records; migrate Release representation as a reviewed new revision. |
| deployed_as | deploys | Make the new Deployment representation reference the exact Release; do not edit historical releases. |
| Types introduced in v0.2 | Signal, Idea, Orchestration, Collaboration, Bug, Retirement Record | Add only with independent purpose and registered schema; no synthetic historic approval or evidence. |

All other v0.1 standard types are retained as separately defined entries. Existing records MUST be interpreted using the version that created them. A transformed record is not the historical record; mappings, losses and applicable approval must be documented under AX-040. Preserve historical approvals and release sets. Do not infer that a historical verification applies to new revisions.

#### Migration from v0.2

Preserve prior artifact identities, revisions, approvals and assessment records. Declare CMM applicability separately for each affected scope. No retroactive Memory Entry is required. Review any inferred entry before use and bind it to the exact source. Do not infer authority from historical context or treat an earlier assessment as evidence for new CMM obligations.

### 16.4 References and open implementation work

| Reference | Use in this draft |
| --- | --- |
| BCP 14 | RFC 2119 and RFC 8174: normative requirement language. https://www.rfc-editor.org/info/rfc2119/ ; https://www.rfc-editor.org/info/rfc8174/ |
| RFC 9562 | UUIDs. https://www.rfc-editor.org/rfc/rfc9562.html |
| RFC 3339 | Timestamps. https://www.rfc-editor.org/rfc/rfc3339.html |
| JSON Schema | Draft 2020-12: structural exchange schemas. https://json-schema.org/draft/2020-12 |
| RFC 8785 | JSON canonicalization. https://www.rfc-editor.org/rfc/rfc8785.html |
| W3C PROV-DM | Informative provenance foundation. https://www.w3.org/TR/prov-dm/ |
| OMG ReqIF 1.2 | Informative requirements exchange foundation. https://www.omg.org/spec/ReqIF/1.2/ |
| SLSA | Informative build provenance foundation. https://slsa.dev/spec/ |

The references are retained from v0.1 as normative or informative where explicitly stated; they are not collectively adopted in their entirety. The publication series is a human-readable working draft. Complete machine-readable per-type schemas, full endpoint registry, wire-level exchange manifest, reference validator, executable conformance vectors, security review, governance and licensing remain open. No interoperable or conforming implementation is established by these documents alone.
