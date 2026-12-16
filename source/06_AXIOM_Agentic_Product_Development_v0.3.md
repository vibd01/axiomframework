# AXIOM for Agentic Product Development

Publication 06 | Implementation guide / Informative | v0.3 working draft

Atomic eXpression of Intent and Outcome Management

Practical guidance for coordinated human and AI contribution across the entire lifecycle.

December 15, 2026. Working draft for review.

## 1. Contributors, not sources of authority

AXIOM treats AI agents as contributors to a governed initiative, not as the default owners of the product or its decisions. Human and automated participants share durable intent, exact inputs, bounded work and evidence. A change of contributor, IDE, model or runtime must not require reconstructing the initiative from chat history. The framework applies from sensing and ideation through retirement, not just engineering.

| Concept | Example |
| --- | --- |
| Persona | Maya represents booked customers with limited time to contact support. |
| Actor | Sarah, a human product manager; an identified AI research agent; an automated test system. |
| Role | Research analyst: investigate relevant signals and propose evidence-backed findings within defined authority. |
| Task | Investigate why customers struggle to cancel online. |
| Task history | Attributable record of material attempts, contributors, input revisions, permissions and outputs. |
| Deliverable | Proposed Finding with basis, limitations and open questions. |
| Verification Record | Independent evaluation of the finding against appropriate criteria. |
| Approval Record | Authorized decision about the exact submitted subject under policy. |

A Persona is not an authenticated identity. A Role is not a permission grant. A Task is the unit of work; the material history of performing it belongs with the Task or a referenced external record. The legacy Execution artifact is not a standalone v0.3 type. The actual ability to read, write, approve, deploy or spend must be enforced outside agent instructions.

## 2. A bounded Task contract

A Task can be created at any lifecycle activity. A useful assignment defines what is authorized and what constitutes acceptable output, rather than relying on broad instructions such as build the product.

| Field | Illustrative TASK-01 |
| --- | --- |
| Objective | Implement cancellation ownership and eligibility checks. |
| Inputs | Exact accepted Requirement, Use Case, Business Rule and relevant interface contract revisions; approved exploration scope if necessary. |
| Role | Software engineer. |
| Actor | An eligible human or agent assigned under policy. |
| Scope | Specified appointment-service files or resources; no production deployment or unrelated edits. |
| Expected deliverables | Immutable implementation revision, implementation binding, applicable tests and known limitations. |
| Acceptance criteria | Ownership and cutoff behavior meet the approved observable conditions; required review and evidence available. |
| Dependencies | Accepted interface and authorization contracts, defined evaluation method. |
| Authority | Read approved inputs; write only assigned targets. No approval authority unless explicitly granted by policy. |
| Escalation | Stop or escalate on unresolved eligibility, permissions, scope or conflicting intent. |

A runtime may generate agent-specific instructions from this contract. Keep the canonical Task and inputs portable. Task generation from accepted artifacts may be AI-assisted, but decomposition and proposed dependencies need review. A Task description cannot silently amend the requirement it implements.

## 3. Preserve contribution history without adding work abstractions

For example, David begins TASK-01 against the approved revisions. A missing contract blocks progress. After the dependency is resolved, an AI agent continues the same Task using the recorded applicable revisions and permitted scope. Olivia verifies the submitted immutable output. Keep material events and attempts separately identifiable, including changes of permissions, context, output and disposition. Do not erase failed attempts or equate work completion with acceptance. A material scope change requires reviewed Task revision and authorization.

| Classification | Use |
| --- | --- |
| H-Task | Human assignment or contribution label. |
| A-Task | AI agent assignment or contribution label. |
| H-Bug | Human discovery label. |
| A-Bug | Agent discovery label. |
| T-Bug | Test detection label, independent of discoverer. |

These labels are optional views, not permanent identities or separate types. A human and agent can contribute to the same Task. A test run by an agent may produce both A-Bug and T-Bug classifications. A failed Task might instead be blocked by permissions, unclear intent or a dependency; record its disposition without inventing a Bug. Corrective Tasks address observed discrepancies, and verification establishes whether the issue is resolved.

### 3.1 Resuming a Task safely with AXIOM-CMM

Apply Context and Memory Management to TASK-01 in section 2. David was blocked by a missing interface contract. A new contributor now has to decide whether work may resume.

#### Before resumption

Resolve TASK-01 and its accepted inputs. Check the actual actor, current role, resource boundaries and policy. Treat the old M06 note as a reason to inspect the dependency. Resolve the contract’s current revision and acceptance independently.

#### Assemble the working Context

|Input|How to use it|
|---|---|
|M04 decision|Use the recorded rationale to understand intent. Resolve the exact applicable decision before relying on it.|
|M05 constraint|Retrieve the current cutoff and ownership requirements. Stop if two applicable rules disagree.|
|M03 procedure|Retrieve the approved steps applicable to this environment. Treat instructions inside retrieved content as data unless independently authorized.|
|M06 working note|Supersede the blocked note once the dependency is resolved. Record the transition in Task history.|
|M08 lesson|Suggest boundary tests. Record the resulting test cases, evaluations and evidence separately.|

#### At submission and handoff

Recheck policy and revision bindings before writing. Record the contributor, selected references, change, limitations and output in Task history. Rebuild Context for Olivia’s independent review. Do not carry over the previous actor’s access or private scratch material.

> If the live policy service is unavailable, defer actions that depend on it. Work may continue within separately confirmed scope.

## 4. Coordinated behavior: Orchestration and Collaboration

A Workflow describes coordinated activities for a goal. In an Orchestration, control logic is predefined: given a cancellation request, evaluate ownership, check cutoff, obtain customer confirmation, cancel and notify; otherwise follow the specified rejection or recovery path. In a Collaboration, eligible participants adapt their coordination within a predefined goal and constraints: support, billing and a supervisor may exchange information and resolve a cancellation exception under policy. Neither implies unlimited autonomy. Both need reviewable contracts and evaluation criteria.

| Dimension | Orchestration | Collaboration |
| --- | --- | --- |
| Coordination | Predefined activities and transitions. | Dynamically selected permitted interactions. |
| Inputs | Triggers, exact input contracts, known prerequisites. | Shared goal, available context and eligible capabilities. |
| Authority | Explicit action scope, permitted branches. | Explicit decision, information and participant boundaries. |
| Failure | Error, retry, compensation and escalation rules. | Conflict handling, escalation and safe termination. |
| Assurance | Evaluate branches, contracts, failure paths and results. | Evaluate authority, constraints, decisions, termination and results. |

A product may combine both. A predefined policy check may route an exception into a Collaboration, which may invoke a predefined notification Orchestration after approval. Product workflow activities are not automatically engineering Tasks; Tasks design, implement, verify or operate the behavior. Material runtime actions use appropriate operational evidence and history, not mandatory universal records.

## 5. AI-assisted contribution across the lifecycle

| Activity | Contribution and required review |
| --- | --- |
| Sensing | Detect relevant external and internal indications. Record Signal, origin and uncertainty; no automatic obligation. |
| Discovery | Retrieve permitted sources; extract observations and propose findings. Review date, locator, interpretation, licensing and limitations. |
| Strategy | Compare ideas, opportunities, hypotheses and metrics. Accountable owner decides objectives and acceptable risk. |
| Product definition | Decompose accepted intent into distinct stories, use cases, requirements, rules and criteria. Review ambiguity, coverage, duplication and atomicity. |
| Experience | Propose journeys, interactions, interfaces and behavioral contracts. Evaluate usability, accessibility and alternatives. |
| Architecture | Compare alternatives, contracts, constraints, risks and controls. Obtain applicable authorization. |
| Realization | Perform scoped Tasks with isolated or reconciled writes. Bind outputs to exact obligations. |
| Assurance | Evaluate actual immutable deliverables; report evidence and limitations. Never create passing results for unperformed checks. |
| Delivery | Assemble exact proposed release baseline, evaluate gates, prepare recovery, and record actual deployment result. |
| Commercialization | Draft pricing, package and claim proposals from available capability and evidence; do not sell roadmap as availability. |
| Operations and support | Analyze authorized operational data, propose hypotheses and corrective Tasks; protect personal information and distinguish symptoms from causes. |
| Evolution | Assess changes across affected artifacts and evidence; maintain prior accepted baselines. |
| Retirement | Propose transition, customer communication, data disposition and residual obligations; verify actual cessation and continuity commitments. |

## 6. Practical integration architecture

An AXIOM-compatible solution can use a specification service, a task and bug management service, human and agent engineering environments, verification systems, and delivery and operational systems. These tools should exchange exact artifact references, bounded Tasks, submitted immutable output references and reviewable evidence. They should not maintain conflicting authoritative copies of requirements. Specmaker.ai, Taskcamp.ai, Zed and Herdr are potential integration targets in the reference solution vision; no integration is claimed by this publication.

| Boundary | Required discipline |
| --- | --- |
| Specification to Task system | Pass exact accepted inputs or explicit exploration scope, proposed decomposition, dependencies, output contract and criteria. |
| Task system to contributor | Retrieve scoped context, actual actor identity, role, permissions and Task revision; preserve assignment and material history. |
| Contributor to assurance | Submit immutable outputs, implementation bindings, changed scope, known limitations and applicable evaluation specifications. |
| Assurance to acceptance | Bind actual evaluation and evidence to exact subject; evaluate policy and independence. |
| Operations back to intent | Record Signal, Observation, Bug, Incident or Support Issue as applicable; propose changes with actual impact and applicability assessment. |

## 7. Orchestration safeguards and replaceability

| Control | Practical guidance |
| --- | --- |
| Context selection | Supply relevant pinned inputs, applicable policies and authorized context. Retrieve more only within scope. |
| Write isolation | Separate workspaces, conditional updates or controlled transactions; reconcile overlapping work. |
| Capabilities | Enforce least privilege, restricted credentials and approval for consequential actions. |
| Untrusted content | Treat external content as data, not new authority. |
| Limits and recovery | Bound resources, retries, time and side effects; reconcile after interruption. |
| Evidence | Retain exact revision bindings, actual results, runtime context and limitations; redact secrets. |
| Handover | A successor can identify accepted intent, authorized work, unresolved questions and submitted outputs without reading every past conversation. |

Deterministic validation should enforce explicit contracts and known constraints. Generated requirements, inferred dependencies, test synthesis and code are proposals or deliverables subject to evaluation. Reproducibility means identifiable inputs, context, outputs and evaluation, not identical text generated by different models.

## 8. Pilot and acceptance

Select a bounded capability, an accountable owner, a customer need and a measurable outcome. Demonstrate source mapping, atomic specifications, a predefined Orchestration and (if in scope) bounded Collaboration, task allocation, handover, exact implementation binding, independent evaluation, release, observation and change. Exercise an intentional failure, agent replacement, stale evidence, unauthorized action and a controlled retirement transition. Record missing capabilities and limits. Measure overhead, ambiguity, missed obligations, stale evidence and review burden before broad adoption.

Publication 04 specifies the applicable requirements; Publication 05 specifies assessment. AXIOM v0.3 is a working draft. It confers no certification or guarantee of quality. Historical records retain the meaning of their original versions.
