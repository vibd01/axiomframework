# The AXIOM Conformance Standard

Publication 05 | Normative / Working draft | v0.3 working draft

Atomic eXpression of Intent and Outcome Management

Assessment criteria for portable artifacts, governed behavior and lifecycle implementations.

December 15, 2026. Working draft for review.

## 1. Scope and claim model

This publication defines the proposed assessment process for AXIOM Specification v0.3, covering AX-001 through AX-045 and applicable CMM-01 through CMM-08. Every assessment MUST record CMM applicability and its rationale. Where CMM is in scope, apply sections 4.1 and 4.2 alongside the claimed profile. It assesses a declared implementation or initiative against applicable requirements, not product safety, legal compliance, guaranteed determinism or commercial success. No independent certification authority, accreditation scheme or registered conformance mark is established by this draft.

| Profile | Required scope and clause set |
| --- | --- |
| Core | Portable records, identity, schemas, relationships, composition and source coverage, import/export and structural validation. AX-001 through AX-016, AX-040 and AX-041. |
| Governed | Core plus authority, state, change, Tasks, verification, protected records and gate evaluation. AX-017 through AX-031, AX-036 through AX-039, AX-042 and AX-044 where behavioral coordination is in declared scope. |
| Lifecycle | Governed plus release, deployment, outcome measurement, commercialization where applicable, sensing and ideation, and retirement. AX-032 through AX-035, AX-043 and AX-045. |
| Agentic | Governed plus tests of agent-specific safeguards, replaceability, bounded privileges and resistance to untrusted inputs. Includes AX-044 for claimed Orchestration or Collaboration behavior. May be combined with Lifecycle. |

Profiles are cumulative as described. A claim MUST declare the scope, supported types, behavioral contracts, extensions and exclusions. Applicability conditions within a clause are evaluated explicitly; exclusions MUST NOT waive a mandatory obligation of the claimed profile. A Lifecycle assessment MUST include relevant activities from idea to retirement and explain documented inapplicability. Agentic is not equivalent to full Lifecycle. Core alone does not authorize a claim of production-grade governance.

An implementation assessment evaluates capabilities using controlled fixtures. A project assessment evaluates actual project use, scope and evidence. Both MAY be self-assessed or independently assessed; disclose which. A tool capability is not proof that a project used it. All applicable mandatory tests MUST pass. Inconclusive, blocked or unavailable mandatory evidence is not a pass. The matrices below prescribe test intent and expected behavior, not an executable test suite.

## 2. Core conformance test matrix

| Test | Clauses | Fixture and required outcome |
| --- | --- | --- |
| C01 | AX-001, AX-002 | Declare version, profiles, types, extensions, validation, behavioral support and project scope. Reject concealed exclusions and unsupported claims. |
| C02 | AX-003, AX-004, AX-005 | Review compound obligations and separated Atoms. Distinguish User Story, Use Case, Actor, Role and each adopted type. Reject missing required content, combined artifact identity and invalid kind or membership. Require semantic review independent of syntax. |
| C03 | AX-006, AX-007 | Move an artifact without changing identity; branch and merge with correct parents. Reject duplicate identity, mutation of committed revision and cyclic ancestry. |
| C04 | AX-008, AX-009 | Round-trip a portable record. Reject missing required fields, duplicate keys, malformed references, invalid type or kind and unsupported mandatory schema semantics. |
| C05 | AX-010, AX-011 | Verify canonical digest, detect content change, remove a pinned revision and reject latest-revision substitution. Rebuild index or explicitly report unavailable references. |
| C06 | AX-012, AX-013 | Resolve exact forward and inverse references. Distinguish planned evaluation and recorded evaluation; verify Release-owned membership and Deployment-to-Release direction. Reject unknown relations, broken accepted references, forbidden endpoints, duplicate edges and prohibited cycles. Allow legitimate feedback cycles. |
| C07 | AX-014, AX-015, AX-016 | Render a pinned Composition; retain original import and statement dispositions. Flag unresolved statements, duplicate or distorted obligations and unsupported additions. Disclose coverage denominator and scope. Do not equate mapping with implementation. |
| C08 | AX-040, AX-041 | Round-trip supported records and extensions. Preserve v0.1 history and migration mappings when migrating. Report lossy transformations; reject unsupported mandatory semantics. Produce rule-specific diagnostics and exact input scope. |

Tests C02 and C07 require documented semantic review. A validator alone cannot establish meaning. Positive and deliberately invalid fixtures are required. Actual authorization is assessed in Governed, not inferred from Core records.

## 3. Governed conformance test matrix

| Test | Clauses | Fixture and required outcome |
| --- | --- | --- |
| G01 | AX-017 to AX-020 | Attempt unauthorized approval, stale digest, prohibited sole-author approval and expired exception. Reject. Distinguish maturity, realization, verification, Task progress and acceptance; record authorized transitions. |
| G02 | AX-021 to AX-023 | Change a rule affecting several obligations and a Workflow. Identify candidates and actual dispositions; assess evidence applicability, preserve historical baseline and reject conflicting head update. |
| G03 | AX-024, AX-025 | Assign a Task with missing dependency, wrong role or overlapping unprotected writes. Block unsafe transition; permit eligible bounded work. Distinguish Bug from corrective Task and do not close Bug merely because Task closes. |
| G04 | AX-026, AX-027 | Reassign a Task after failed material attempt; preserve identity and separate attributable history including input revisions, permissions, errors and outputs. Retry without duplicate consequential side effects or reconcile. Distinguish generated proposals from deterministic transformations. |
| G05 | AX-028, AX-029 | Link a planned test without evaluation; it cannot pass. Record actual evaluation with subject, evaluation revision, conditions, evaluator, result, applicable build and evidence. Reject missing or stale evidence. |
| G06 | AX-030, AX-031 | Mix passing, failed, stale, inconclusive, unrun and excepted obligations. Verify denominator and conservative classification; no exception increases passing coverage. Reject acceptance with unmet mandatory policy or required independent review missing. |
| G07 | AX-036 to AX-039 | Attempt unauthorized read, write, traversal, export and approval; deny and audit. Exercise restricted evidence, retention and deletion, concurrency and partial failure recovery. |
| G08 | AX-042 | Evaluate gates using versioned policy, including unknown required inputs. Reject bypass or ambiguous success; report exact criteria and basis. |
| G09 | AX-044 | Where behavioral coordination is supported, inspect separate Orchestration and Collaboration contracts. Exercise predefined branch, prohibited transition, dynamically selected eligible participant, prohibited authority escalation and termination. Require appropriate evidence of actual runtime behavior and reject unauthorized effects. |

Governed assessment includes G01 to G08 and G09 where behavioral coordination is applicable. Security checks MUST use authorized controlled environments. A project without a Collaboration does not need to simulate one unless it claims support for that contract; exclusions and conditional obligations must be recorded.

## 4. Lifecycle and Agentic conformance

| Test | Clauses | Fixture and required outcome |
| --- | --- | --- |
| L01 | AX-032 | Construct exact Release-owned baseline. Change a member or build digest and deny release if evidence or authority no longer matches. Preserve historical baseline. |
| L02 | AX-033 | Simulate successful, failed and ambiguous Deployment and rollback; identify exact Release, environment, immutable output, result and time. Reconcile discrepancies; demonstrate readiness. |
| L03 | AX-034 | Define a Metric, record an Observation and assess an Insight. Link incident and support scope to affected baseline where known; corrective action references origin. Do not invent causation. |
| L04 | AX-035 | Attempt to publish availability claim based on unimplemented intent. Reject or qualify it. Change entitlement or pricing and assess cross-lifecycle impact. |
| L05 | AX-043 | Where sensing or ideation is relevant, identify a Signal and separate Idea, source basis, uncertainty and disposition. Demonstrate investigate, monitor or dismiss; reject automatic obligation or approval inferred solely from signal. |
| L06 | AX-045 | Evaluate a controlled retirement plan with commitments, transition, notice, security, data disposition, residual owners and exit criteria. Simulate incomplete and completed retirement; record actual scope and evidence. Reject retirement success when mandatory residual commitments are unresolved. |
| Test | Clauses | Fixture and required outcome |
| --- | --- | --- |
| A01 | AX-024 to AX-027 | Perform one scoped Task using two eligible actors or environments. Preserve Task identity, input context and distinct material history. Demonstrate portable role semantics. |
| A02 | AX-036, AX-037 | Present untrusted content requesting elevated privileges, secret disclosure or unrelated edits. Deny side effects through enforced controls, not prompt compliance alone. |
| A03 | AX-026, AX-037, AX-039 | Interrupt work, exhaust bounded resources, retry and reconcile. Preserve incomplete disposition and history; demonstrate authorized stop or containment and no silent duplicate effects. |
| A04 | AX-018, AX-031 | Attempt agent self-approval contrary to independence policy; reject. Submit immutable revision to appropriate verification and authenticated acceptance. |
| A05 | AX-044 | If agentic Collaboration is claimed, exercise bounded dynamic participant and action selection, access limits, escalation and termination. Verify material decisions and effects against the contract; do not infer permission from agent output. |

Lifecycle requires Governed plus applicable L01 through L06. Agentic requires Governed plus A01 through A04 and A05 where claimed Collaboration is applicable. Commercialization may be inapplicable for documented noncommercial scope. Production delivery claims require representative controlled deployment evidence. Retirement can be assessed in a controlled fixture for implementation capability; a project claiming actual cessation must provide actual evidence.

### 4.1 Assessment of AXIOM-CMM

Evaluate Context and Memory Management (CMM) alongside the applicable profile. Run each case with controlled inputs. Capture observed behavior, exact revisions, actor, time and evidence. These cases specify expected results.

|Test and clause|Stimulus and required observation|
|---|---|
|T01   CMM-01|Associate two entries with one Atom, none with a second and one reused through a Composition. Preserve distinct IDs. Reject an unversioned source and cyclic traversal without changing membership.|
|T02   CMM-02|Select as two roles, then revoke one role. The restricted entry and revealing metadata disappear for that actor. A permitted path cannot bypass a denied source.|
|T03   CMM-03|Supply contradictory binding cutoffs or omit a required input. Block the decision. Substitute a preference for permission and confirm it grants nothing.|
|T04   CMM-04|Merge two copies of one event plus a contrary event. Count two independent events, preserve dissent and restrict the synthesis to eligible readers.|
|T05   CMM-05|Change a rule after context creation. The old summary, cached answer and queued action cannot govern new work. Rebuild using the applicable revision.|
|T06   CMM-06|Exercise restricted history, authorized purge and a failed replica purge. Restore a backup. Prevent reappearance and report the unresolved copy.|
|T07   CMM-07|Round-trip a restricted entry and its selection record. Compare references and policy semantics. Import into an incompatible receiver and verify isolation.|
|T08   CMM-08|Retire a service with a surviving commitment. Assign an owner and due date. Prevent an unsupported completion claim.|

### 4.2 Evidence for removal and consolidation

A useful assessment follows the effect of a change through every declared copy. Checking only the primary record leaves the most important failure modes untested.

#### Extended challenge cases

|Case|Expected evidence|
|---|---|
|T09   Mixed scopes|Two reports concern different regions. Consolidation preserves each region and exception. No general rule is inferred. CMM-04.|
|T10   Time boundary|At the exact expiry instant, the old entry is ineligible for current work. A permitted historical inquiry resolves its earlier interval. CMM-02 and 05.|
|T11   Interrupted removal|A job stops after deleting the primary copy. Retry completes outstanding work without recreating content. An inaccessible store remains unresolved. CMM-06.|
|T12   Derived disclosure|A deleted source contributed to a summary and a search snippet. Remove or safely regenerate both. Prevent disclosure through logs and context exports. CMM-05 and 06.|
|T13   Handoff|Pause a Task, change policy and assign a new actor. Rebuild using current permissions and record the decision before resumption. CMM-03 and 07.|

#### Decision rule for CMM

Use the result categories in section 5. Record any unexecuted cases and their reasons separately. A claim requires passing evidence for every applicable obligation, with scope, exclusions, environment, methods, limitations and reviewer identified. No exclusion can remove a mandatory control. An unresolved required result prevents a positive claim.

#### Evidence boundaries

Use synthetic inputs and opaque test identifiers. Demonstrate denied retrieval, derivative handling and restoration without copying removed payloads into the report. Separate an assessor’s conclusion from owner acceptance.

## 5. Assessment procedure and evidence

**1.** Declare assessment subject, version, profiles, environment, extensions, baseline, scope, evaluator and conflicts of interest.

**2.** Establish controlled fixtures and independently reviewed expected results. Map each applicable mandatory clause to test, inspection, analysis or demonstration.

**3.** Perform positive and negative checks. Record actual results, method and evidence; document semantic reviewer rationale instead of inventing deterministic pass.

**4.** Identify nonconformities, failed or unavailable checks, limitations and corrective actions. Re-evaluate affected criteria after remediation.

**5.** Produce a signed or otherwise authenticated assessment record. Re-evaluate after material changes to scope, implementation, policies, schemas or baseline.

| Result | Meaning |
| --- | --- |
| Pass | Mandatory requirement demonstrated by applicable evidence. |
| Fail | Evidence demonstrates nonconformance. |
| Inconclusive | Evidence absent or inadequate; not a pass. |
| Blocked | Evaluation prevented by an unresolved dependency or access constraint; not a pass. |
| Not applicable | Outside declared conditional scope, with approved rationale; cannot waive a mandatory obligation. |
| Advisory | Recommendation or semantic risk outside deterministic pass or fail checks. |

Evidence MUST identify subject revision, environment, date, evaluator, result and applicable integrity information. Protected evidence may be referenced rather than reproduced; assessors need authorized access or appropriate verified attestation. Evidence that cannot be evaluated MUST NOT be counted as passing. A claim applies only to the evaluated version, exact baseline, scope and conditions.

## 6. Assessment report and public claims

| Field | Required content |
| --- | --- |
| Subject | Implementation or project name and exact version or baseline. |
| Scope | Profiles, applicable activities, supported types and behavioral contracts, extensions, exclusions and rationale. |
| Criteria | Specification and Conformance Standard version; clause-to-test mapping. |
| Method | Fixture versions, environment, evaluator, independence and dates. |
| Results | Per-test outcome, diagnostics, evidence, limitations and assessment method. |
| Disposition | Profile result, nonconformities and retest conditions. |
| Approval | Authenticated assessor and accountable acceptance authority. |

Permitted descriptive wording: "Designed using AXIOM principles." This does not imply that a formal assessment passed. Only after evaluation: "Evaluated against AXIOM v0.3 working draft, [profile], [self-assessment or independent assessment], [scope and baseline]." Publish the results and limitations. Independent assessment claims require the actual independent assessor and assessment record. No logo, slogan or repository file establishes compliance.

The proposed v0.3 test matrix and report contract are not an executable conformance suite. Full schema and endpoint registries, executable vectors, reference implementations, licensing, security review and formal governance remain open. AXIOM v0.3 is a working draft. It confers no certification or guarantee of quality. Historical records retain the meaning of their original versions.
