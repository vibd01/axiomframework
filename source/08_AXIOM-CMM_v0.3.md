# AXIOM-CMM

Publication 08 | Context and Memory Management / Informative | v0.3 working draft

Atomic eXpression of Intent and Outcome Management

Context and Memory Management

December 15, 2026. Working draft for review.

## 1. What should carry forward?

An appointment is 18 hours away. A support specialist remembers a 24-hour cutoff. A colleague remembers a recent pilot with a 12-hour cutoff. Both recollections may be accurate. Which one governs this request?

To answer, the specialist needs the booking’s eligibility, the effective rule, the applicable population and permission to act. To explain an older refusal, the same specialist may need a different revision. A search for the most recent mention cannot settle either question.

### Two families of primitives

Structural Primitives organize product knowledge. An Atom expresses a single governable meaning. A Molecule references Atoms. A Composition orders referenced artifacts. These relationships remain intact across changes in what people remember.

Cognitive Primitives explain continuity and selection. Memory is information deliberately retained for reuse. Context is the bounded selection of information available for a particular purpose. People and agents can apply both without sharing a storage system.

> A useful memory can explain a decision without having authority to make the next one.

### Reading this guide

Sections 2 to 4 define the memory levels, associations and records. Sections 5 to 8 describe selection, consolidation, stale memory and removal. Sections 9 to 11 apply the model to an evolving rule, a handoff and a review.

**Reference.** Informative companion to AXIOM v0.3. Applicable obligations and tests are in Publications 04 and 05. All cases are fictional.

## 2. The eight memory levels

Each level identifies a type of contribution to reasoning. Persistence describes the expected useful life of that contribution. The governing retention policy decides what may actually be kept.

|Level and type|Meaning and typical persistence|
|---|---|
|M01   Semantic|Facts, concepts and domain meanings. Usually long-lived. Revalidate when the definition, domain or supporting source changes.|
|M02   Episodic|An event or experience in time. Historical. Preserve who observed what, when and under which conditions, within retention limits.|
|M03   Procedural|A method for performing work. Often long-lived. Review on process, dependency or environment changes.|
|M04   Decision|A choice with alternatives, rationale and consequences. Historical. Record supersession explicitly and retain the original scope.|
|M05   Constraint|A restriction, obligation or boundary. Applicable until expiry, revocation or replacement within scope. Recheck the governing source.|
|M06   Working|Temporary information for unfinished work. Expire at the defined checkpoint or closure. Consolidate only what has continuing value.|
|M07   Preference|An individual or organizational preference. Configurable. Respect the current preference holder, purpose, updates and withdrawal.|
|M08   Learning|A lesson inferred from experience. Potentially long-lived. Validate against new evidence and preserve uncertainty and counterexamples.|

### Combining levels

Eight independent presence flags permit 256 combinations, including none. A feature might carry M01 terminology, M04 rationale and M05 constraints. Three independent constraints still count as one level present. The number of entries is independent of the number of levels.

> A new lesson can challenge an old procedure. A reviewed change to the procedure is a separate act.

**Reference.** CMM-01 and CMM-04. Codes classify function. They imply no priority, permission, maturity or mandatory sequence.

## 3. Where Memory applies

An Atom, Molecule, Composition or other governed artifact may carry any combination of memory levels. A Memory Entry has an identity independent of the subjects that reference it.

### Three association types

|Association|How the entry reaches a subject|
|---|---|
|Intrinsic|An explicit direct association. A record of why the cutoff was chosen is attached to the applicable Business Rule revision.|
|Inherited|An explicit propagation rule permits memory to flow from a defined scope to an eligible member. A pilot condition applies only inside its declared baseline.|
|Related|An approved traversal follows a relevant link. A test author sees rationale associated with the rule the test evaluates.|

### Effective Memory

Collect the permitted intrinsic, inherited and related candidates. Keep only entries that satisfy current access, purpose, authority, validity, state, baseline and conflict checks. The result is effective Memory for this request. Context also includes live state, explicit intent and required inputs.

### Shared members and conflicting parents

A rule can appear in two release Compositions. A pilot restriction inherited under release B stays in that path. It cannot follow the shared Atom into release A. Resolve the requested baseline first. If the baseline matters and is unknown, request clarification before applying the rule.

### Bound traversal

Declare eligible links, direction, scope and stopping conditions. Track visited subject, revision and policy path. Stop cycles. Collapse duplicate entry revisions only after path checks. Retain permissible provenance. A prohibited path conveys no permission or visible metadata.

**Reference.** CMM-01 and CMM-02. Association modes do not add canonical v0.3 relationship names. See AX-012 to 014.

## 4. Records that support review

These logical fields can be represented in different systems. Store references to authoritative material wherever practical. Separate the entry, its association and a particular use of it.

|Record|Information needed for review|
|---|---|
|Memory Entry|Stable ID, revision, parents, level, assertion or protected reference, origin, exact sources, author, owner, recorded time, confidence and basis, limitations.|
|Applicability|Permitted purpose and population, authority source and status, effective interval, review trigger, last validation, access policy, retention policy and disposition.|
|Association|Entry revision, subject ID and revision, intrinsic, inherited or related mode, qualifying path, link direction, propagation rule and baseline.|
|Context record|ID, subject, intent, Task if applicable, actor, role, policy, baseline, state reference, effective and retrieval times, selected revisions, material gaps and expiry.|
|Maintenance event|Event ID, actor or policy, timestamp, affected revisions and stores, cause, prior state, action, result, evidence, failures and next owner.|

### Example of a constraint entry

E-24 r1 is M05. It points to BR-01 r1 in the standard cancellation baseline. Its assertion is “at least 24 hours.” The policy owner is accountable. The source supplies the rule. The summary alone has no approval authority. Review is triggered by a policy change or a scope change.

### Two clocks

Record when information was known and when it applied. A correction recorded on Friday may affect an event on Monday. A reviewer must distinguish what was known on Monday from what later evidence establishes about Monday.

**Reference.** CMM-01, 02 and 07. Short IDs in examples are aliases. See AX-006 to 008, 017 and 018.

## 5. Constructing Context

Context depends on the subject, Memory, relationships, State, intent, actor, role and time. A reproducible selection identifies the inputs used and the limits on their use.

### 1   Frame the decision

Distinguish explanation, exploration, verification and action. Resolve the subject revision, requested effective time, baseline and applicable policy. Identify required facts before retrieving optional background.

### 2   Establish permission

Authenticate the actual actor and check purpose, scope and field restrictions. Apply restrictions before exposing candidate content, counts or source names. Evaluate current access even when answering a historical question.

### 3   Resolve dependencies

Read current state and governing inputs. Resolve intrinsic, inherited and related entries. Check source availability, time intervals, policy and scope. Treat uncertainty as a limitation. Preserve an unresolved conflict when no governing precedence rule settles it.

### 4   Select the minimum useful set

Include applicable obligations, exceptions and necessary evidence first. Add relevant rationale or preferences only where useful and allowed. When space is limited, drop optional narrative first. If a required condition is missing, identify the gap and defer the affected decision.

### 5   Bind and recheck

Record permitted references, policy revision, selection time and expiry. Recheck immediately before a consequential action. If the policy, actor, state or dependency changed, rebuild the affected selection. Record the outcome in the proper operational record.

> A summary can suggest where to look. Only the applicable authority can settle a binding conflict.

**Reference.** CMM-02, 03 and 07. For a Task, retain material history under AX-025 to 027 without recording private reasoning.

## 6. Memory consolidation

Consolidation turns scattered entries into a smaller, reviewable statement while preserving the evidence, exceptions and limits needed to check it.

### When to consolidate

Consider a review at Task closure, handoff, repeated observation, release change or retirement. Start with a stated purpose and a set of eligible source revisions. Avoid collecting unrelated material merely because it is accessible.

### How to consolidate

|Step|Review decision|
|---|---|
|1   Group|Compare meaning, scope, time, authority and origin. Separate similar statements about different populations or rules.|
|2   Reconcile|Distinguish copies of the same event from independent observations. Preserve exceptions, uncertainty and contrary evidence. Escalate unresolved binding conflicts.|
|3   Synthesize|Create a proposed revision. Retain source links, transformation method, author, time, scope and limitations. Keep each independently governed obligation accessible.|
|4   Review|Compare the synthesis with its sources for lost qualifiers, invented claims and access leakage. Reject, revise or accept for a stated purpose. Apply the required authority policy.|
|5   Publish and monitor|Expose only to eligible users. Register dependencies and a review trigger. Redirect current retrieval only after review. Apply source retention separately.|

### A test for information loss

Could a reviewer recover the contrary case, distinguish the number of independent events and explain where the conclusion ceases to apply? If any answer is missing, revise the synthesis before relying on it.

> Repeated summaries of a single event provide one evidentiary basis. Consolidation cannot manufacture independent support.

**Reference.** CMM-04. See AX-015, AX-018 and AX-027. Consolidation does not authorize source destruction.

## 7. Removing stale memory from use

Staleness is a loss of applicability or support for a purpose. An old event can remain accurate historical evidence. A newly written summary can already be obsolete.

|Trigger|Immediate response and resolution|
|---|---|
|Rule superseded|Suppress the affected scope at the effective time. Find summaries, procedures and pending decisions that used it. Rebuild against the successor.|
|Source disputed or missing|Withhold reliance on the affected claim. Request review. Mark dependent conclusions unsupported if the gap cannot be resolved.|
|Task closed|Expire temporary M06 notes. Preserve required history. Review any proposed lesson independently.|
|Access revoked|Stop disclosure immediately for that actor. Recheck stored contexts, caches and exports. Other authorized uses may remain valid.|
|Preference withdrawn|Stop applying the preference. Apply the relevant removal policy to copies and inferred preferences.|
|Review overdue|Flag the entry for revalidation. Block reliance where currency is required. A missed review alone does not prove an assertion false.|

### Follow the dependency chain

Trace source revision to entry, consolidated memory, retrieval index, Context and pending action. Invalidate before the next use, even if background cleanup takes longer. Where dependency tracking is incomplete, restrict the affected scope until it can be checked.

### Return to use

An authorized reviewer or policy checks the exact source, audience, time and purpose. Record validation or issue a successor revision. Rebuild affected contexts and test the stale path. Do not restore a revoked permission by revalidating content.

**Reference.** CMM-05. Distinguish revision currency, evidentiary sufficiency, access and retention. See AX-021 to 023.

## 8. Deliberate forgetting and erasure

Three different outcomes require separate evidence. A stale answer may disappear from current work while its source remains available for a permitted historical inquiry.

|Disposition|What completion means|
|---|---|
|Withdraw from use|The old entry no longer contributes to current selection, including cached results, generated summaries and queued work.|
|Restrict to history|Only authorized historical uses remain. The record retains its time and scope. Required holds are tracked to review or release.|
|Erase or redact|Covered content is removed or irreversibly redacted within the authorized boundary. Retain only permitted minimal metadata where allowed.|

### Removal procedure

Confirm the instruction, authority, subject, scope, deadline and applicable holds. For conflicting obligations, suppress ordinary reuse and escalate to the designated owner. Distinguish held content from content eligible for removal.

Inventory source copies, summaries, indexes, embeddings, caches, logs, context snapshots, exports, replicas and backups. Suppress retrieval first. Remove or regenerate derivatives from permitted inputs. Track recipients outside direct control separately.

Prevent restored data from re-entering service before removal instructions are reapplied. Where backups expire on a schedule, report the residual copy, safeguards, owner and due date. Do not claim complete erasure while any required disposition is unverified.

### Verify the negative result

Test direct retrieval, search, generated output, replay, restoration and downstream access with approved synthetic probes. Reconcile every target with its disposition. Retry failures and record only permitted evidence. Reassess any claim that depended on unavailable evidence.

**Reference.** CMM-06 and 08. Apply the governing policy under AX-038 and AX-045. No universal retention period is prescribed.

## 9. A rule changes during a pilot

The Publication 04 example uses BR-01 r1 with a 24-hour minimum. This fictional extension introduces r2 with a 12-hour minimum for a pilot. Assume all other eligibility conditions are satisfied.

### Make scope and time explicit

Baseline A continues to use r1. Baseline B adopts r2 for enrolled bookings from 1 June at 00:00 UTC up to, but excluding, 1 July at 00:00 UTC. Outside that interval the pilot authorizes no change. A separately confirmed fallback applies r1. Evaluate the cutoff at request time.

|Request with 18 hours remaining|Expected result|
|---|---|
|31 May, enrolled|The pilot has not started. The 24-hour cutoff applies. The request does not qualify.|
|1 June at 00:00 UTC, enrolled|The pilot has begun. The 12-hour cutoff applies. The request qualifies under the time rule.|
|15 June, outside the pilot|The standard cutoff still applies. A shared feature reference does not carry the pilot across populations.|
|1 July at 00:00 UTC, enrolled|The pilot has ended. Rebuild the selection using the confirmed fallback. The request does not qualify.|
|Later review of 1 June|With current permission, explain the decision using the effective pilot rule. Do not reactivate the pilot.|

### What becomes stale?

The general summary “all bookings require 24 hours” is too broad during the pilot. Replace it with scoped guidance. Keep r1 available for standard bookings. At pilot closure, withdraw pilot guidance from active use and evaluate any surviving obligations.

> If enrollment is unknown and the distinction changes the decision, resolve enrollment before acting.

**Reference.** Base example from Publication 04, section 16. The pilot, dates, outputs and fallback are illustrative additions.

## 10. From experience to learning

A team investigates inconsistent explanations near the cancellation cutoff. Each transition below creates a separately attributable contribution. No entry automatically gains a new authority level.

|Contribution|What changes|
|---|---|
|M06   Working|A reviewer notes that a boundary case needs investigation. The note expires when the review closes.|
|M02   Episodic|Two tickets cite the same refusal. A third documents a different booking that succeeded. Retain two independent events with their conditions.|
|M08   Learning|The reviewer proposes testing both sides of the cutoff, the exact boundary and pilot membership. Two events do not establish a failure rate or cause.|
|M04   Decision|An authorized owner records whether to adopt the tests, alternatives considered and the reason. A decision to improve testing leaves the customer rule unchanged.|
|M03   Procedural|A reviewed procedure adds the boundary checks. Test results still require actual execution and evidence.|
|M05   Constraint|Only a separately authorized obligation can make a check mandatory. Record the exact source and affected release scope.|

### Closing the loop

The next contributor retrieves the approved procedure and current rule. The original working note no longer appears as an open action. If an event is corrected, review the lesson and any dependent decision. Reconsider the procedure under change control.

### Avoiding overgeneralization

M01 defines what “at least” means in this policy. An M07 preference for concise explanations may shape wording. Neither can erase the distinction between the standard and pilot populations.

**Reference.** CMM-03 to 05. This is one possible path through the levels. No ordered promotion process is required.

## 11. Operational review

Assign responsibility for Memory wherever it influences work. The following roles describe responsibilities that an organization can allocate through its existing authority model.

### Who acts?

The source owner resolves meaning and authority. The memory steward coordinates review, consolidation and expiry. The access administrator applies permissions. The records owner reconciles retention and removal. The assessor examines evidence independently where required.

### What should be measured?

|Measure|Definition for a declared period and scope|
|---|---|
|Stale use rate|Reviewed current decisions relying on inapplicable memory divided by all reviewed current decisions. Report sampling method.|
|Suppression delay|Elapsed time from an invalidating event becoming effective to confirmed exclusion across affected retrieval paths. Report unresolved paths separately.|
|Removal completion|Requests due with all required dispositions verified by deadline divided by all requests due. List partial and overdue cases.|
|Consolidation fidelity|Reviewed summaries preserving all material conditions and exceptions divided by all summaries reviewed. Capture critical omissions separately.|
|Required input omissions|Contexts missing a required input divided by contexts reviewed. Distinguish blocked decisions from actions that proceeded.|

### Before widening use

Set thresholds according to consequence. Record a zero denominator as unavailable. Review a correction, an access change, a conflicting source, a failed deletion and a restore. Retest after changes. Preserve the test boundary and outstanding obligations.

> End a Memory Entry’s active use when its purpose expires. Close its maintenance record only when the required disposition is verified.

**Reference.** See Publication 05, T01 to T13. The proposed measures are operational aids. They do not certify conformance.
