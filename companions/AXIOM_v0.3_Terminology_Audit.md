# AXIOM v0.3 | Terminology audit

December 15, 2026 | Editorial review

## Cognitive and Structural Primitives

| Term | Editorial treatment |
|---|---|
| Structural Primitive | Retain exactly three structural kinds. |
| Cognitive Primitive | Use Memory and Context. Neither is a structural kind. |
| Memory level | M01 to M08 identify function. No implied ranking or approval. |
| Association type | Intrinsic, inherited or related. An association does not grant access. |
| State | Condition at a specified time. A working note may be outdated. |
| Context | Distinguish a selected decision context from the source disposition “retained as context” in AX-015. |
| Consolidation | Derived synthesis with traceable inputs and review. Distinguish from approval and deletion. |
| Stale | Unfit for a specified present use. Historical validity is evaluated separately. |
| Withdrawal, restriction, erasure | Record each disposition separately. Unverified deletion remains unresolved. |

Historical counts apply to v0.2. CMM adds no artifact type or canonical relationship name. See Publication 08, sections 2 to 8.

## Earlier terminology review retained for traceability

The following findings concern the v0.2 baseline. Their historical counts and recommendations describe that review.


Reviewed the seven editable v0.2 manuscripts in the local release package (19,495 whitespace-delimited words), including Specification sections 1–16 (AX-001–045), 83 artifact type names and 16 canonical relationship names, and Conformance Standard assessment matrices. Also reviewed the project Rules v0.2 and Vision as downstream governance documents, not normative publications. The combined PDF and content JSON are derived representations, not additional independent publications. Prior v0.1 publications remain historical; this audit does not propose editing them. The current live site/source revision has not been independently fetched; the audit baseline is the December 8 v0.2 manuscripts, not a verified live copy.

Criteria: use ordinary professional language; preserve a distinction only if it changes meaning, authority, behavior, evidence, or interpretation. Avoid overloading one term across contexts. Retain stable machine identifiers, exact revisions, mandatory conditions and technical terms where simplification would change meaning. This report proposes alternatives, not revised normative text.

Codes: **R** replace in prose; **E** retain formal term and explain plainly at first use; **C** use different plain wording depending on context; **D** name or definition change needs explicit decision and compatibility assessment. References P01–P07 denote publication numbers; AX references denote P04 clauses; C/G/L/A references denote P05 tests. Representative locations are not exhaustive occurrence indexes except the disposition appendix.

## 1. Editorial decisions recommended first

1. Preserve Atom, Molecule, Composition; they are the only distinctive structural abstractions. Explain artifact as an identifiable record of product knowledge, work, decisions or evidence.
2. Say **Source of Information** when presenting where knowledge came from. Keep Source as a registered artifact type unless a formal name change is approved. Source origin is not the record of how information was accounted for.
3. Replace disposition contextually. Do not create a new umbrella noun such as Source Treatment. In interfaces ask “What happened to this information?” Use direct, meaningful labels.
4. Prefer Implementation for realization; identify implementation status separately from Task progress, verification and approval. Preserve the broader non-software meaning with “putting the design into practice” where helpful.
5. Replace lifecycle activity labels Sensing → Signal detection; Ideation and discovery → Idea development and discovery; Evolution → Product improvement. Treat Assurance carefully: evaluation, verification and approval remain distinct; use “Verification and acceptance” where that is the precise scope.
6. Do not replace established terminology (User Story, Use Case, Requirement, Test Case, Workflow, Orchestration, Collaboration, Baseline, Verification, Approval, etc.) with synonyms that erase meaning.
7. Use concrete examples before technical definitions. First-use terms must answer what it means, why needed and a real example. Use familiar language in Manifesto, Framework, Principles, Built with AXIOM and Playground; retain necessary formal contracts in Specification and Conformance Standard.
8. Do not change standard type names, JSON fields, enum values, relation IDs, aliases, normative clause IDs, historical records or published archives by automated text replacement.

## 2. Vocabulary register: meaning, discovery and structure

| ID | Existing wording | Proposed plain wording | Decision / safeguard | Source |
|---|---|---|---|---|
| T01 | coherent semantic purpose | one clear purpose | R; retain all parts essential to that purpose | P01; AX-003 |
| T02 | independently governable | can be managed, changed and reviewed independently | R; independence includes ownership and evaluation | P01–03; AX-003 |
| T03 | semantic atomicity | one independently manageable purpose; explain atomicity | E; Atom not sentence length | P03 principle 02; P04 §2 |
| T04 | semantic adequacy | correctness and completeness of meaning | R; not structural validity | AX-003,016,042 |
| T05 | semantic judgment | judgment about meaning | R | P02 §9; P05 C02/C07 |
| T06 | semantic review | review of meaning | E; not just syntax | P04 §3; P05 C02/C07 |
| T07 | semantic type/category | artifact type; what the artifact represents | R; not structural kind | AX-001,005 |
| T08 | structural kind | artifact kind: Atom, Molecule or Composition | E | AX-001,004 |
| T09 | persistent identifiable representation | identifiable record retained over time | R | P02 §3; P04 §2 |
| T10 | durable knowledge/context | knowledge retained and available over time | R | P01; P06 §1 |
| T11 | canonical record/content | authoritative record/content | E; canonical serialization remains technical | AX-008–011 |
| T12 | competing authoritative copies | conflicting sources of truth | R; no silent duplication | P01; AX-004,014 |
| T13 | rendered representation | generated document or view | R; not necessarily on-screen or a document | P02 §3; AX-014 |
| T14 | composition membership | artifacts included in the Composition | R; retain exact identity and revision | AX-004,014 |
| T15 | acyclic containment | groups cannot contain themselves directly or indirectly | E; technical graph constraint unchanged | AX-004,013 |
| T16 | lifecycle cadence | pace or schedule of product development | R | P02 §1; P04 §1 |
| T17 | sensing | identifying signals / signal detection | R/D for activity label | P02 §4; AX-043 |
| T18 | ideation | developing ideas | R/D for activity label | P02 §4; AX-043 |
| T19 | external-environment lens | way to examine external factors | R | P02 §2; AX-043 |
| T20 | conceived possibility | possible idea or course of action | R; not a commitment | P04 §2/3; AX-043 |
| T21 | indication | sign that something may need attention | E; preserve uncertainty | AX-043 |
| T22 | reasoned conclusion from a basis | conclusion drawn from recorded information | R; retain basis, limits and confidence | P04 §3 Finding |
| T23 | confidence rationale | reasons for the level of confidence | R; no invented confidence number | P04 §3 Finding |
| T24 | testable proposition; disconfirmation condition | testable statement; what would show it is wrong | R | P04 §3 Hypothesis |
| T25 | affected population | people, customers or group affected | C; retain technical statistical population in metrics | P04 §3 Problem; AX-034 |
| T26 | beneficiaries | people or organizations that benefit | R | P04 §3 Idea, Capability |
| T27 | horizon | intended time frame | R | P04 §3 Objective |
| T28 | goal-oriented interaction | interaction to achieve a specific goal | R | P02 §5; P04 §3 Use Case |
| T29 | preconditions/postconditions | conditions before/required after | E; retain technical labels in contracts | P04 §3 Use Case, Migration |
| T30 | applicability | when or to whom it applies | C; in evidence use “still applies” | AX-005,022,030 |
| T31 | obligation | requirement or duty that must be satisfied | E; umbrella includes rules, policies and external duties, not only Requirement type | AX-019,028,030 |
| T32 | evaluation criterion | condition used to judge the result | E; do not imply automated testing | AX-028 |
| T33 | coherent context | information needed to understand the same purpose | R | AX-003 |
| T34 | source of authority | where permission or obligation comes from | E; not Source of Information by default | AX-019 |

## 3. Source, mapping and inference

| ID | Existing wording | Proposed plain wording | Decision / safeguard | Source |
|---|---|---|---|---|
| T35 | Source | Source of Information (display explanation) | E/D; preserve Source artifact type and SRC alias unless separately approved | P02 §2; P04 §3 |
| T36 | provenance | origin and history (who, when, source, relevant work history) | E; source alone does not replace authorship or integrity | AX-008,015,029,040 |
| T37 | locator / source locator | exact location in the source | R; preserve stable reference if feasible | AX-015,029 |
| T38 | retrieval and access context | how the information was obtained and who may access it | R | P04 §3 Source |
| T39 | material source statement | source statement that matters to the stated scope | R; do not lose important obligations | AX-015 |
| T40 | source disposition | record what happened to each source statement | C; no new umbrella jargon | AX-015,016; P05 C07 |
| T41 | mapped | represented by one or more artifacts | E; mapping does not mean approval | AX-015 |
| T42 | retained as context | kept as background information | R | AX-015 |
| T43 | deferred | set aside for future consideration, with reason | E; not a commitment | AX-015 |
| T44 | excluded with rationale | outside scope, with reason | R; do not erase source | AX-015 |
| T45 | unresolved | needs clarification or remains undecided | C; distinguish unknown from rejected | AX-015–016 |
| T46 | source coverage ledger | source-to-artifact review / source mapping record | R; not new mandatory artifact type | P04 §7 |
| T47 | completeness of source disposition | whether all relevant source statements have been accounted for | R; separate interpretation correctness | AX-016 |
| T48 | coverage denominator | total relevant items being counted | R; preserve declared scope, exclusions and distinct counts | AX-016,030 |
| T49 | mapping completeness | all source statements accounted for | R; not semantic correctness or readiness | AX-016 |
| T50 | inferred / inference | conclusion drawn from information | E; distinguish explicit source, inference and proposal | P03 principle 12; AX-027,034 |
| T51 | agent-assisted synthesis | AI-assisted creation or analysis | R; mark material output proposed pending evaluation | AX-027 |
| T52 | deterministic transformation | transformation governed by explicit rules | E; reproducible for same inputs/rules | AX-027 |
| T53 | unsupported addition | new content not supported by the source | R; can be disclosed as proposal, not attributed to source | AX-015 |
| T54 | semantic distortion | changed or misrepresented meaning | R | AX-015; P05 C07 |
| T55 | information origin vs graph source | Source of Information vs starting artifact of a relationship | E; graph “source” is not always an information source | AX-012; P04 §6 |

### Example: clear source accounting
Original: “Customers must be able to cancel online. Online rescheduling may be considered later. Responses should be prompt.”
- Cancellation: represented by proposed Requirement; link exact source location. Specify missing details only as questions/proposals.
- Rescheduling: considered for future work, not approved.
- Prompt response: needs clarification; no fabricated latency.
Display each reason, exact original passage and proposed artifacts. Do not label the entire document correctly interpreted merely because every passage has an entry.

## 4. Identity, relationships, exchange and implementation language

| ID | Existing wording | Proposed plain wording | Decision / safeguard | Source |
|---|---|---|---|---|
| T56 | permanent identity | permanent artifact ID | E; distinct from name, path and revision | AX-006 |
| T57 | alias | short readable identifier | E; never substitute in accepted references | AX-006 |
| T58 | declared exchange scope | agreed scope in which records are shared | R; identity uniqueness remains scoped | AX-006 |
| T59 | immutable | cannot be changed after being committed | E; retain term for committed records | AX-007 |
| T60 | revision ancestry / cyclic ancestry | revision history and parent relationships; no loops | E | AX-007 |
| T61 | accepted head | current accepted revision or revision set | C; concurrency semantics preserved | AX-011,023 |
| T62 | pinned revision | exact referenced revision | E; cannot silently follow latest | AX-011–012 |
| T63 | target resolution | finding and loading the exact referenced record | R | AX-011,013 |
| T64 | typed assertion | relationship with a defined meaning | E; source asserts meaning about target | AX-012 |
| T65 | endpoints | artifacts at both ends of a relationship, with exact revisions where required | E | AX-013 |
| T66 | cardinality | allowed number of relationships or references | E | AX-013 |
| T67 | inverse navigation | follow the same relationship in the opposite direction | R; do not store duplicate inverse | AX-012 |
| T68 | graph projection | derived visual or data representation of relationships | R; distinguish canonical records | AX-012,032 |
| T69 | symmetric conflict | conflict applies in both directions | E; store once | AX-013 |
| T70 | downstream intent | related later or dependent decisions and requirements | C; do not infer lifecycle ordering as dependency | AX-021 |
| T71 | candidate impact | potential impact | R; requires defined traversal policy | AX-021 |
| T72 | actual impact | confirmed impact | R; assessed by accountable reviewer | AX-021 |
| T73 | payload | artifact content | E; retain field names and wire semantics | AX-005,008,009 |
| T74 | registry | catalog of supported types, rules and definitions | E; machine registry differs from prose catalog | AX-005 |
| T75 | schema | defined structure and validation rules | E; keep JSON Schema formal | AX-005,009 |
| T76 | digest | content fingerprint (cryptographic hash) | E; integrity, not identity/approval | AX-010 |
| T77 | canonicalized JSON | JSON converted to a precisely defined standard representation | E; RFC 8785 unchanged | AX-010 |
| T78 | lossless / lossy exchange | transfer without loss / transfer that loses information | E; preserve all supported semantics | AX-009,040 |
| T79 | quarantine unsupported semantics | isolate unsupported records from accepted use | E; do not silently discard | AX-040 |
| T80 | round-trip | export and re-import without losing meaning | E; formal exchange behavior retained | AX-040; P05 C04/C08 |
| T81 | portable artifact | record usable across supported tools/environments | E; not guaranteed compatibility | AX-008–009,040 |
| T82 | interoperability | ability of independent tools to exchange and use records correctly | E | P03 principle 15; AX-040 |
| T83 | implementation binding | link between an obligation and its exact implementation | E/D; possible type name Implementation Reference only after assessing exact realization scope and alias migration | P04 §3 IMP |
| T84 | native deliverable | output in its original format | R | AX-014,032 |
| T85 | invariants | conditions that must always hold | E; keep engineering term | P04 §3 Data Model |
| T86 | scoped assertion | statement limited to identified subject and conditions | R | P04 §3 Claim |

## 5. Work, authority, quality and delivery

| ID | Existing wording | Proposed plain wording | Decision / safeguard | Source |
|---|---|---|---|---|
| T87 | realization | implementation; putting design into practice | C/D for state/activity label; includes non-software work | P01–02; AX-017,028 |
| T88 | assurance | verification and quality assurance; verification and acceptance where that is the scope | C/D; never conflate evaluation and approval | P02 §4; P04 §3 |
| T89 | specification maturity | specification status | R; independent of implementation | AX-017 |
| T90 | reference progression | example state progression | R; illustrative not mandatory universal state machine | P04 §8,10 |
| T91 | bounded work/Task | work/Task with defined limits and scope | R | AX-025; P06 §2 |
| T92 | material activity / materiality | significant activity / what is significant enough to record under policy | C; preserve mandatory material records | AX-026 |
| T93 | consequential action/effect | action/effect with significant consequences | R; preserve risk-specific approval requirements | AX-025–026,037 |
| T94 | attributable / authenticated attribution | record who did it; verify identity when required | C; evidence may require authenticated attribution | AX-018,026 |
| T95 | principal | identifiable person, agent, system or security identity | E; keep exact security reference semantics | P04 §2,4 |
| T96 | role prose | written role description | R; not permission enforcement | AX-024 |
| T97 | authority boundaries | limits of what someone is authorized to do | R | AX-024,044 |
| T98 | eligible actor | participant permitted and qualified under the applicable rules | R; actor not necessarily human | AX-024–025 |
| T99 | enforceable capabilities | permissions enforced by the system | C; “capability” also product ability, do not collapse | AX-024,036 |
| T100 | least privilege | minimum permissions necessary | E; established security term | AX-036 |
| T101 | bounded privileges | permissions limited to approved actions | R | P05 Agentic |
| T102 | permitted write targets | records, files or resources allowed to be changed | R | AX-025 |
| T103 | write isolation / reconciled writes | prevent overlapping changes or resolve them safely | E; not equivalent to mere collaboration | AX-025,039; P06 §7 |
| T104 | idempotency | retry without repeating unintended effects | E; retain technical property and alternatives | AX-026 |
| T105 | reconciliation | check actual outcomes and resolve discrepancies | C; work/recovery/operations context | AX-026,033,039 |
| T106 | disposition of Task/attempt | attempt outcome or closure/cancellation outcome and reason | C; separate Task progress and acceptance | AX-026; P04 §10,16.3 |
| T107 | Bug/Defect disposition | current status and handling decision | C; resolution not inferred from Task completion | P04 §3; AX-025 |
| T108 | Signal disposition | decision or next action (investigate, monitor, defer, dismiss as appropriate) | C; no automatic obligation | AX-043 |
| T109 | Change Proposal disposition | decision on proposed change, or pending decision | C; retain reason, scope and authority | P04 §3; AX-021 |
| T110 | support issue disposition | current status and how issue is handled | C | P04 §3 Support Issue |
| T111 | gate | decision checkpoint and its criteria | E/D; keep Gate type unless approved | AX-042; P04 §3 |
| T112 | gate evaluation | check whether decision conditions are met | R; check is not actual permission | AX-042 |
| T113 | approval binds subject | approval applies to exact identified revision and associated digest | E; approver, policy, scope, timestamp retained | AX-018 |
| T114 | separation of duties | separate responsibilities to prevent conflicts of interest | E; policy-specific independence | AX-018,031 |
| T115 | sole-author approval | author approving their own work without independent approval | R; only prohibited when independence required | AX-031 |
| T116 | revocation | withdrawal of approval or permission | E; new event not edit | AX-018 |
| T117 | supersession | replacement by a later revision/record | E; not automatic authorization | AX-018; P04 §6 |
| T118 | compensating controls | alternative safeguards that address the risk | E; not merely optional substitutes | AX-020 |
| T119 | waiver / non-waivable | authorized exception / requirement that cannot be waived | E; legal constraints unchanged | AX-020 |
| T120 | verification disposition | recorded evaluation result or not-run status | C; not-run not observed result | AX-029 |
| T121 | stale evidence | evidence no longer established as applicable to current conditions | E; historical evidence not invalidated retroactively | AX-022,030 |
| T122 | evidence applicability | whether evidence still supports this exact subject and conditions | R | AX-022 |
| T123 | excepted | covered by a valid authorized exception | R display; enum unchanged | AX-030 |
| T124 | passing coverage | proportion of applicable obligations with all required current passing evidence | E; exceptions never increase passes | AX-030 |
| T125 | implementation readiness | whether required conditions to begin implementation are met | E; distinguish release readiness | AX-019,032–033 |
| T126 | positive/negative fixtures | valid and deliberately invalid test examples | R | P05 §2 |
| T127 | controlled fixture | controlled test example with known inputs and expected results | R | P05 §1,5 |
| T128 | deterministic pass | pass established by an explicit rule-based check | R; human semantic review distinct | P05 §5 |
| T129 | diagnostics | validation errors, warnings and explanations | C; keep severity, rule and exact subject | AX-041 |
| T130 | nonconformity | requirement not met | E; distinguish missing evidence/inconclusive | P05 §5–6 |
| T131 | remediation | corrective action | R; re-evaluation retained | P05 §5 |
| T132 | attestation | verified statement by an identified party | E; retain verified/authenticated qualification | P05 §5 |
| T133 | assessment profile | defined group of requirements used for assessment | E; Core, Governed, Lifecycle, Agentic stable | P05 §1 |
| T134 | conformance | meeting the applicable framework requirements within declared scope | E; not certification or legal compliance | P04 AX-001; P05 §1 |
| T135 | normative / informative | required within the draft / explanatory guidance | E; preserve formal distinction and BCP 14 keywords | P04 §1; P05 |
| T136 | ratified | formally approved as a standard | E; distinguish publication and working draft | All publication status notices |
| T137 | cessation | actual discontinuation | R; no planned retirement treated as actual | AX-045 |
| T138 | residual/surviving obligations | obligations that continue after retirement | R | AX-045 |
| T139 | data disposition | decisions and requirements for retention, transfer or disposal of data | C; privacy/security/legal duties remain | AX-045; P05 L06; P06 §5; P07 §2 |
| T140 | tombstone | minimal record explaining why content is unavailable | E; only lawful metadata retained | AX-038 |
| T141 | transactionality | changes committed together or not at all | E; alternatives allowed under AX-039 | AX-039 |
| T142 | proportional governance | controls appropriate to risk, sensitivity and consequences | R | P03 principle 16; AX-039 |
| T143 | termination criteria | conditions for ending activity | R | AX-044 |
| T144 | predefined coordination logic | steps, rules and permitted choices defined in advance | R | AX-044; P02 §5 |
| T145 | dynamically determined during performance | participants decide how to coordinate while doing the work | R; predefined authority and boundaries unchanged | AX-044 |
| T146 | compile-time/runtime workflow | planned coordination / coordination decided during work | C; avoid compile-time analogy outside technical explanation | P02 §5 |
| T147 | escalation | refer a problem or decision to someone with appropriate authority | E | AX-024,044 |
| T148 | recovery/compensation | restore safe operation / counteract an earlier effect where appropriate | E; compensation not identical to rollback | P06 §4; AX-033 |
| T149 | actual causation / attribution | whether one thing caused the observed result / what it can be linked to | C; correlation not proof | AX-034–035 |
| T150 | evolution | product improvement and change | R/D activity label | P02 §4; P06 §5 |
| T151 | commercialization | bringing the product to market and offering it to customers | E; preserve noncommercial scope exception | AX-035; P02 §4 |
| T152 | agentic contributors | people and AI agents contributing to work | C; automated systems also supported | P01; P06 §1 |
| T153 | replaceability | ability to change contributors without losing knowledge or work history | R | P03 principle 10; P06 §7 |
| T154 | untrusted inputs | information from sources that cannot grant authority | E; retain security term in technical contexts | AX-027,036–037 |
| T155 | material provenance | important origin/history details | R; preserve exact historic attempt metadata | P04 §16.3 |
| T156 | actual dispositions (impact) | assessed impacts, decisions and required follow-up | C | P05 G02 |
| T157 | profile result / assessment disposition | overall assessment result and outstanding corrections | C | P05 §6 |
| T158 | transition disposition | result of the retirement transition | C | P04 §8 |
| T159 | authorized disposition (Gate example) | required authorized decision | C | P04 §3 Gate |
| T160 | executable vectors | executable test cases / test data with expected results | E; preserve machine-test semantics | P05 §6, P04 §16.4 |
| T161 | exchange manifest | list of records and metadata included in an exchange | E | P04 §16.4 |
| T162 | bounded dynamic coordination | participants choose permitted actions together within defined limits | R | P03 principle 17; AX-044 |
| T163 | source coverage review vs implementation | check source information is accounted for vs check product behavior is implemented | E; separate claims | AX-016 |
| T164 | independent assessment | evaluation by a suitably independent assessor | E; not automatically certification | P05 §1,6 |
| T165 | baseline | selected exact revisions managed as a set | E; keep well-established term, distinguish proposed vs accepted and metric baseline | P04 §2, AX-017,032,034 |
| T166 | evidence | information supporting a claim or evaluation | E; distinct Source and Evidence types | AX-029 |
| T167 | verification / validation | evaluate an obligation; check rules or structure as applicable | E; define locally, do not conflate | AX-028,041 |
| T168 | accountable | identified role/person responsible for the decision or work | E; not necessarily author or approver | P04 §2 |
| T169 | reference implementation | example implementation used to demonstrate and test the framework | E; no normative authority | P02 §9; P07 §6 |
| T170 | explicit loss in exchange | identify information or meaning that could not be preserved | R | AX-040; P03 principle 15 |

## 6. Artifact catalog: all 83 names reviewed
Default: keep existing names and aliases. Simplify definitions and UI descriptions first. Only the flagged alternatives are proposals; no new standard types or schema renames.

| Catalog area | Retain established type names | Flag for display clarification or optional name decision |
|---|---|---|
| Sensing and discovery (10) | Signal, Idea, Research Question, Observation, Finding, Hypothesis, Experiment, Problem, Opportunity | Source → display “Source of Information”; keep SRC canonical pending decision |
| Strategy and value (5) | Objective, Metric, Market Segment, Positioning, Value Proposition | Metric alias KPI is optional; don't imply all metrics are KPIs |
| Product definition (10) | Persona, Need, Capability, Feature, User Story, Use Case, Requirement, Business Rule, Acceptance Criterion | Entitlement → explain “what a customer/participant is entitled to access”; retain contractual distinction |
| Experience and behavior (11) | Journey, Stage, Scenario, Interaction, Experience, Interface, Design Rule, Usability Finding, Workflow, Orchestration, Collaboration | Explain Stage as part of Journey; Scenario as situation/context; interface here interaction surface vs Interface Contract. Keep Orchestration/Collaboration distinct. |
| Architecture and engineering (16) | Architecture Decision, Domain, Component, Interface Contract, Data Model, Security Control, Risk, Mitigation, Dependency, Migration, Configuration, Task, Change Proposal, Defect, Bug | Implementation Binding flagged separately below (area total 16 including it) |
| Assurance and acceptance (7) | Test Plan, Test Case, Verification Record, Evidence, Audit Finding, Exception, Approval Record | Explain Verification Record as actual evaluation or expressly not run, never merely test definition. |
| Release, operations and support (15) | Build, Release, Deployment, Rollback, Runbook, Service Level Objective, Monitoring, Incident, Root Cause Finding, Support Issue, Feedback, Knowledge Item, Insight, Improvement Action, Retirement Record | Knowledge Item: “support knowledge or answer”; Root Cause Finding may be hypothesis, not only confirmed cause; Improvement Action is intent, not Task. Retirement Record: actual discontinuation. |
| Commercialization (4) | Pricing Rule, Package, Campaign | Claim → possible display “Commercial Claim”; type CLM remains unchanged, scope still as defined. |
| Governance (5) | Policy, Standard, Decision, Role | Gate → “Decision checkpoint” display with conditions and policy; type unchanged. |

Count reconciliation: 10+5+10+11+16+7+15+4+5 = 83. Implementation Binding is the most technical type name: recommended display “Implementation Link” or “Implementation Reference” with exact obligation, implementation revision, location and scope; retain canonical IMP type until approved. No names merged. Some names are inherently precise and need examples, not replacements: Persona vs Actor vs Role; Capability vs Feature; Need vs Objective; Finding vs Insight; Hypothesis vs Root Cause Finding; Requirement vs Business Rule vs Acceptance Criterion; Test Case vs Verification Record vs Evidence; Build vs Release vs Deployment; Bug vs Defect vs Task; Orchestration vs Collaboration. Outcome is not a standalone standard type; Actor is not a standard artifact type.

## 7. All 16 v0.2 relationship names
No machine keyword rename recommended. Plain labels can improve reading without altering source/target or reversing canonical direction. Inverse navigation is derived, never stored twice.

| Canonical relation | Plain reading (source → target) |
|---|---|
| derived_from | draws its intent or content from |
| refines | gives a more specific interpretation of |
| supported_by | has a reasoned basis in |
| evidenced_by | is supported by this Evidence record |
| addresses | responds to or aims to address |
| contains | contains these member artifacts |
| depends_on | requires |
| constrained_by | must follow |
| conflicts_with | is or may be incompatible with |
| implements | implements the obligation or control |
| plans_evaluation_of | defines a planned evaluation of |
| evaluates | records evaluation of (not necessarily pass) |
| supersedes | replaces (not automatically authorized) |
| includes | includes as exact baseline member |
| deploys | records delivery of this exact Release |
| triggered_by | arose in response to |

Retain v0.1 historical relationship names and semantics. P04 §6, §16.3. Display labels must not redirect a pinned revision or assert a relationship not stored.

## 8. Publication-level rewriting priorities
| Publication | Locations and issue | Recommended treatment |
|---|---|---|
| P01 Manifesto | Commitments, common foundation and living system: realization, governable, durable, agentic contributors, cessation, deterministic checks | Start with ordinary explanation and familiar examples, retain three kinds and important distinctions. No technical vocabulary list in manifesto. |
| P02 Framework | §1 shared semantic/behavioral contracts; §2 lens/indication; §3 identity and kinds; §4 activity labels; §5 compile-time analogy; §§6–9 governed work, graph, example, adoption | Use everyday questions and active verbs. Explain technical terms once, preserve idea-to-retirement non-waterfall nature. Avoid misleading compile-time analogy. |
| P03 Principles | Principles 02,05–08,12–17,19: semantic atomicity, typed, provenance, bound, applicability dispositions, interoperability, cessation | Plain principle titles, precise explanations. Example: “One Atom, one clear purpose”; “Show where information came from”; “Use explicit rules; review interpretations.” |
| P04 Specification | §§1–16: overloaded disposition, realization, material, semantic, canonical, graph language, state, authority and evidence | Reword clause-by-clause. Keep AX-001–045, BCP 14 force, exact required fields and relationships, history and state meanings. Add examples. |
| P05 Conformance Standard | §§1–6: profile, fixtures, endpoint, nonconformity, vectors, assessment disposition, attestation | Define profile once, explain checks, preserve pass/fail/inconclusive/blocked/not applicable/advisory and no-pass rules. Keep Conformance Standard title. |
| P06 Agentic Product Development | §§1–8: bounded Tasks, material attempts, synthesis, implementation bindings, coordination, write isolation, safeguards | Describe who does what, what they are allowed to do, what gets recorded, and how results are checked. Technical safety terms with explanations. |
| P07 Built with AXIOM | §§1–6: source mapping, atomicity, realization, affected population, applicability, data disposition, formal claims | Plain adoption checklist, clear public claim boundaries, no jargon for adopting organizations. |
| Project Rules and Vision (downstream) | Rules 03–15, Vision alignment gate and strategic direction; disposition, semantic integrity, reference scope, candidate impacts | Update after owner approves publication terminology; retain project rules and Vision gate. No change to authority hierarchy. |
| Website/Playground (downstream) | Glossary, artifact catalog, lifecycle, Explorer inspector, source review and PG-R02 | Use Source of Information, reasoning, actual origin, and plain accounting labels. Preserve historical versions and canonical data. |

## 9. Proposed sample textual amendments (not enacted)
AX-015: “Imported source material MUST retain its source identity, version or content fingerprint, access conditions and stable locations within the source where feasible. For each significant source statement within scope, a project MUST record what happened to that information: it was represented by one or more artifacts, retained as context, deferred, excluded with a reason, or remains unresolved. Splitting or merging statements MUST preserve their origin and history. Before declaring source coverage complete, the mapping MUST be reviewed for omitted obligations, changed meaning, duplicate obligations and unsupported additions.”

AX-016: “A project MUST distinguish whether all source statements have been accounted for from whether their meaning has been correctly interpreted and whether the product is ready for delivery. A coverage report MUST identify the total items counted, scope, baseline and unresolved entries. It MUST NOT label a PRD fully implemented merely because every source statement has been mapped.”

AX-043 (excerpt wording proposal): replace Signal's “disposition” with “recorded decision or next action”; do not remove requirement to record origin, detection time where known, affected context, supporting information and uncertainty. Preserve decisions to pursue, monitor, defer or dismiss and authorization requirements.

Principle 12 title: “Automate explicit checks; review interpretations.”
Principle 06 title: “Show where information came from before trusting conclusions.” Preserve uncertainty and source history; do not imply that provenance alone establishes confidence.

These are examples of wording changes for review, not approved replacement clauses. Technical terms (including digest and baseline) remain available with definitions. Formal verification of equivalence requires a clause-by-clause review.

## 10. Exact occurrence inventory: disposition
Case-insensitive whole-word singular/plural search across seven manuscripts. P01 0, P02 0, P03 1, P04 23, P05 6, P06 3, P07 1 = 34 occurrences. The separate appendix records every occurrence-bearing line and context, including repeated occurrences on a single line. Replace contextually rather than globally.

## 11. Decisions and safeguards
- Approve plain-language replacement principle (R/C) and formal term explanations (E).
- Decide whether to change lifecycle activity labels and artifact type display names (D). Recommendation: display changes only initially; do not change canonical IDs or schema values.
- Preserve all 83 artifact types, 16 relations, three kinds, 45 clause IDs, terminology distinctions, references and publication roles unless a separate substantive change is approved.
- Prepare a next version only after decision review. Maintain v0.2 published archive and exact historical records; no replacement in place.
- Review every MUST/MUST NOT/SHOULD/MAY for unchanged force, conditions, scope and evaluation. Confirm code identifiers and examples are not inadvertently updated. Record old wording, proposed wording, rationale, source locator and decision in a versioned change ledger.
- Compare all assessment criteria and glossary entries. Check website navigation/search/examples and Playground mapping; do not start general website or PG-R02 implementation until authorized.
- Re-test readability with a reader who has not studied AXIOM, especially the differences between Source, source mapping, inference, approval, verification, and actual outcomes.

## 12. Audit limits and Vision alignment
This is a source-based editorial audit, not a verified rewrite, live-site audit, conformance assessment, or human comprehension study. Alternatives are editorial recommendations. Current production registry and exact live website text were not independently inspected in this task. A review of every term in every line is qualitative, not a claim that every difficult expression is objectively discovered. The occurrence inventory is exact for the supplied seven manuscripts. V-01/02/04/05/07/08 pass at proposal level (scope, independence, portability, authority, historical protection, learning); V-03 and V-06 unresolved until owner confirms semantic equivalence and actual readability/verification. No source publications modified.

## Appendix A: exact disposition occurrence locations

Line numbers refer to the supplied editable manuscripts. Repeated words on one line are counted individually. Excerpts identify the context; consult the source for full clauses.

| Publication | Line | Count | Context excerpt |
|---|---:|---:|---|
| P03 | 93 | 1 | d actual impact; preserve historical baselines and applicability dispositions. |
| P04 | 97 | 1 | origin, detection time where known, context, basis, uncertainty, disposition; see AX-043. **Example:** Rising cancellation-related support |
| P04 | 166 | 1 | m:** Proposed changes, affected revisions, rationale, impact and disposition. **Example:** Propose changing the cancellation window from 2 |
| P04 | 167 | 1 | nd version, reproduction or assessment basis, severity basis and disposition. **Example:** A published help article contradicts the approv |
| P04 | 168 | 1 |  reproduction or investigation basis, severity basis, origin and disposition. **Example:** A different customer can cancel another custome |
| P04 | 176 | 2 |  **Purpose:** Record an actual evaluation or an explicit not-run disposition. **Minimum:** Subject and evaluation revisions, conditions, e; imum:** Subject and evaluation revisions, conditions, evaluator, disposition, evidence and limitations; see AX-029. **Example:** Illustrat |
| P04 | 195 | 1 | oblem and its scope. **Minimum:** Problem, affected scope and disposition. **Example:** Customer asks for help cancelling inside the ac |
| P04 | 219 | 1 | >**Example:** Release readiness criteria and required authorized disposition. \| |
| P04 | 308 | 1 | fies an obligation or criterion actually evaluated; its recorded disposition states the result. No pass is implied. For not_run use an explic |
| P04 | 322 | 1 |  Each material source statement in scope MUST receive a recorded disposition: mapped to one or more artifacts, retained as context, deferred, |
| P04 | 324 | 1 | **AX-016.** A project MUST distinguish completeness of source disposition from correctness of interpretation and readiness for delivery. A |
| P04 | 326 | 1 | \| Source locator \| Disposition (informative) \| |
| P04 | 346 | 1 | \| Dimension \| Reference progression or disposition \| |
| P04 | 355 | 1 | \| Retirement result \| Actual cessation, transition disposition and residual obligations. \| |
| P04 | 375 | 1 | e reference, start and end times when known, outputs, errors and disposition as applicable to the event. The applicable policy MUST define ma |
| P04 | 391 | 1 | \| closed \| Outputs and applicable history retained; disposition recorded. \| |
| P04 | 394 | 1 | \| cancelled \| Authorized cancellation and disposition recorded; terminal under this reference progression. \| |
| P04 | 406 | 3 | nt and relevant conditions, evaluator identity, time, evaluation disposition (pass, fail, inconclusive or not_run), evidence references and k; valuation MUST NOT be counted as passing verification. A not_run disposition explicitly records that no evaluation occurred; it MUST NOT be p; ented as a measured result or an evaluates assertion. Record the disposition time and reason, with evaluation conditions and evidence only wh |
| P04 | 446 | 1 | ction time where known, affected context, basis, uncertainty and disposition. An Idea MUST identify the conceived possibility, intended benef |
| P04 | 450 | 1 | unication, continuity and support obligations, security and data disposition requirements, recovery or contingency provisions where applicabl |
| P04 | 570 | 1 | ity, task revision, actor, permissions, input/output, timing and disposition. No flattening or deletion of material provenance. \| |
| P05 | 36 | 1 | ender a pinned Composition; retain original import and statement dispositions. Flag unresolved statements, duplicate or distorted obligations  |
| P05 | 46 | 1 | veral obligations and a Workflow. Identify candidates and actual dispositions; assess evidence applicability, preserve historical baseline and |
| P05 | 65 | 1 | entify a Signal and separate Idea, source basis, uncertainty and disposition. Demonstrate investigate, monitor or dismiss; reject automatic o |
| P05 | 66 | 1 | rement plan with commitments, transition, notice, security, data disposition, residual owners and exit criteria. Simulate incomplete and comp |
| P05 | 71 | 1 | aust bounded resources, retry and reconcile. Preserve incomplete disposition and history; demonstrate authorized stop or containment and no s |
| P05 | 109 | 1 | \| Disposition \| Profile result, nonconformities and retest conditions. \| |
| P06 | 49 | 1 | ntifiable, including changes of permissions, context, output and disposition. Do not erase failed attempts or equate work completion with acc |
| P06 | 59 | 1 | ocked by permissions, unclear intent or a dependency; record its disposition without inventing a Bug. Corrective Tasks address observed discr |
| P06 | 91 | 1 | \| Retirement \| Propose transition, customer communication, data disposition and residual obligations; verify actual cessation and continuity |
| P07 | 47 | 1 | e relevant; protect customers, residual commitments, lawful data disposition and evidence. |

Total: 34 occurrences.
