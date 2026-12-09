# AXIOM v0.2 | Change log and website migration

Status: Proposed coordinated working draft, December 8, 2026. Owner acceptance and publication remain separate.

## Scope

The seven publications retain their original names, numbers and normative/informative roles. The filename suffix changes from v0.1 to v0.2. Preserve v0.1 as an immutable historical draft; do not overwrite old URLs or archived records in place. The combined PDF is a convenience edition.

## Decisions implemented in this draft

- Retain the broad, platform-independent Idea to Retirement positioning. PESTLE is an optional external environmental lens; AXIOM governs interpretation and response. Engineering and the PLC are important parts, not the boundaries.
- Atom, Molecule and Composition remain the only structural kinds. One term per definition, one artifact type per catalog entry, one canonical relation per definition, one identifiable artifact revision per diagram node. Groupings must remain explicitly groupings.
- All 78 original catalog types are accounted for: 76 retained under their existing names, Work Item renamed Task, and Execution removed as a standalone type. Six types added: Signal, Idea, Orchestration, Collaboration, Bug and Retirement Record. Total 83. Bug is a software-specific Defect; do not duplicate the same discrepancy. Retirement Record records actual cessation; planning uses existing decisions, requirements, migration, Tasks and a Composition where appropriate.
- Task is a universal unit of work. Material history entries remain independently identifiable and attributable but are not a fourth artifact kind or a standalone Execution type. Optional H-Task and A-Task labels describe participation, not type or identity. H-Bug and A-Bug describe discovery; T-Bug describes detection method. A failed Task does not automatically imply a Bug.
- Workflow remains a general type. Orchestration means coordination logic defined in advance; Collaboration means dynamic coordination within a predefined contract. A hybrid Workflow may reference both. Both operate at runtime; compile-time is informal shorthand, not a language-dependent requirement.
- Replace verifies with plans_evaluation_of and evaluates; narrow evidenced_by to Evidence records and clarify supported_by. Replace member-to-baseline included_in with baseline-owned includes; replace release-to-deployment deployed_as with Deployment-to-Release deploys. These are contract changes, not just display labels. No historical revisions rewritten.
- Preserve original AX-001 through AX-042 identifiers, add AX-043 (sensing and ideation), AX-044 (behavioral coordination), AX-045 (retirement). Preserve profile names; extend assessment scope with G09, L05, L06 and A05 where applicable.
- Reference integrations with Specmaker.ai, Taskcamp.ai, Zed and Herdr are explicitly prospective and informative. No tool integration or conformance claimed.

## Clause disposition

The Specification retains every original clause identifier. The following existing clauses were materially revised or clarified; AX-004 and AX-016 are included because adjacent informative explanation was relocated. All others retain their extracted normative text.

AX-001, AX-002, AX-004, AX-005, AX-008, AX-012, AX-013, AX-016, AX-017, AX-018, AX-021, AX-022, AX-024, AX-025, AX-026, AX-027, AX-028, AX-029, AX-032, AX-033, AX-034, AX-036, AX-037, AX-039, AX-040.

New clauses AX-043 through AX-045 extend coverage; the corresponding Conformance Standard profiles, test matrix and scope declarations were aligned. See Publication 04, section 16.3, for record and relation migration.

## Website migration sequence

1. Archive the existing v0.1 publication set, site-extracted JSON and version-bound routes. Add v0.2 with a clear version selector and working-draft status; mark v0.1 superseded after owner approval. Do not discard historical content or change its semantics.
2. Replace the active publication content from the seven new PDFs and the corresponding editable source manuscripts. The JSON in source/AXIOM_v0.2_Publication_Content.json is a content projection, not a canonical record registry or a fixture. Derive the catalog, glossary and relationship reference from it and check all entries against the PDF. Preserve the original site shell and brand.
3. Correct every active diagram, catalog entry and learning explanation. Never combine a User Story with a Use Case, an Actor with a Role, a Test Case with a Verification Record, or a Release with a Deployment. Remove standalone Execution from active v0.2 navigation; explain Task history and preserve v0.1 views. Distinguish the environment from the system; add Signal, Idea, behavioral contracts and Retirement.
4. Review the shared Playground scenario against v0.2. Do not silently repoint existing revisions or pretend the old fixture conforms. Version the scenario and registry, document mapped, deferred, excluded and unresolved records, preserve legacy history, independently review exact relationships and new evidence applicability. The illustrative record examples in this package are not complete accepted machine records.
5. Update the project rules (included as a proposed v0.2 revision) and AGENTS.md project-owned instructions. Preserve managed blocks and unrelated behavior. Retain all valid historical tests, revise active semantic expectations independently of generated data, and exercise the actual website in browser preview.
6. Before making v0.2 the default, verify every publication link, extracted text, catalog, diagrams, visible examples, mobile experience, artifact identity and exact relation direction. Obtain owner acceptance. No production publication or Playground implementation is authorized merely by this package.

## Verification and limitations

The publication build checks all 83 catalog entries, all 45 clause IDs and 16 separate relation names, and accounts for every legacy type. PDF extraction and visual review are publication QA, not independent framework assessment. Full schemas, endpoint registry, canonical scenario fixtures, executable conformance tests, independent semantic review and live site migration remain open. No changes made to the connected repository.
