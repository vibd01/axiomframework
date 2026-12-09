# AXIOM Framework

**Atomic eXpression of Intent and Outcome Management**

Every outcome traces back to intent.

[Website](https://axiomframework.org) | [Complete Publication Series](publications/AXIOM_Complete_Publication_Series_v0.2.pdf) | [Specification](publications/04_AXIOM_Specification_v0.2.pdf) | [Conformance Standard](publications/05_AXIOM_Conformance_Standard_v0.2.pdf)

**Version:** v0.2 Working Draft  
**Author and Architect:** Tarun Gaur

## About AXIOM

AXIOM is an independent, platform-agnostic framework for human and AI agent collaboration throughout the product journey, from idea to retirement.

It aims to reduce ambiguity and improve the coherence, accountability and quality of product development. It connects intent, product knowledge, behavior, coordinated work, decisions, evidence and outcomes across the lifecycle. It is not a documentation framework, an engineering-only methodology or a mandate to use any particular tool, model, programming language or development process.

## Foundational abstractions

| Abstraction | Meaning |
|---|---|
| Atom | One coherent, independently governable artifact. |
| Molecule | A reusable grouping of related Atoms for a coherent purpose. |
| Composition | A structured assembly of Atoms, Molecules and, where appropriate, other Compositions. |

Artifacts retain stable identities, revision history and provenance. Typed relationships preserve their meaning across contexts. Atomicity is semantic, not a measure of file size or sentence count.

## From idea to retirement

AXIOM covers sensing and ideation, research, strategy, product definition, design, architecture, behavioral coordination, engineering, verification, release, deployment, commercialization, operations, customer support, improvement and retirement. These activities can overlap and recur. The framework does not prescribe a mandatory waterfall sequence.

PESTLE is an optional lens on the external environment. AXIOM governs the interpretation of signals and the response to them.

## What changed in v0.2

- Separate User Story from Use Case, Actor from Role, and other independently meaningful concepts.
- Introduce Signal and Idea, Orchestration and Collaboration, Bug and Retirement Record.
- Define Task as the universal unit of work, with attributable material Task history instead of a standalone Execution artifact.
- Separate planned evaluations, recorded results and evidence.
- Clarify canonical relationships, revision-aware traceability and retirement obligations.

The working draft contains 83 artifact types, 16 canonical relationship names, 19 principles and 45 normative clauses. The three foundational structural kinds remain unchanged.

## Publications

| No. | Publication | Purpose | Authority |
|---|---|---|---|
| 01 | [The AXIOM Manifesto](publications/01_AXIOM_Manifesto_v0.2.pdf) | Mission, values and commitments | Informative |
| 02 | [The AXIOM Framework](publications/02_AXIOM_Framework_v0.2.pdf) | Conceptual model and lifecycle methodology | Informative |
| 03 | [The AXIOM Principles](publications/03_AXIOM_Principles_v0.2.pdf) | Foundational design principles | Informative |
| 04 | [The AXIOM Specification](publications/04_AXIOM_Specification_v0.2.pdf) | Normative requirements AX-001 through AX-045 | Normative within the draft |
| 05 | [The AXIOM Conformance Standard](publications/05_AXIOM_Conformance_Standard_v0.2.pdf) | Conformance profiles, assessment and evidence | Normative within the draft |
| 06 | [AXIOM for Agentic Product Development](publications/06_AXIOM_Agentic_Product_Development_v0.2.pdf) | Human and AI agent collaboration | Informative |
| 07 | [Built with AXIOM](publications/07_AXIOM_Built_with_AXIOM_v0.2.pdf) | Adoption guidance and responsible claims | Informative |

[Read the complete publication series (PDF)](publications/AXIOM_Complete_Publication_Series_v0.2.pdf). The combined edition is a convenience copy, not an additional normative publication.

## How to use the framework

- **New readers:** Begin with the Manifesto, Framework and Principles.
- **Product leaders, designers and architects:** Read the Framework and Principles, then consult the Specification for exact semantics.
- **Engineering teams and tool developers:** Use the Specification and Conformance Standard.
- **Human and AI agent teams:** Read the Agentic Product Development guide alongside the normative publications.
- **Adopters and reviewers:** Consult Built with AXIOM and the Conformance Standard before making claims.

## Repository guidance

- [Publication PDFs](publications/)
- [Editable manuscripts and structured editorial content](source/)
- [Project-wide semantic and delivery rules](AXIOM_RULES.md)
- [Change log and website migration guidance](AXIOM_v0.2_Change_Log_and_Website_Migration.md)
- [Publication verification report](AXIOM_v0.2_Publication_Verification.md)
- [Previous v0.1 edition in Git history](https://github.com/vibd01/axiomframework/tree/1771fea1172730830aaccc726df1d82d79ff2bd8)

The editorial JSON is a publication content projection, not an executable schema, canonical record registry or accepted scenario fixture.

## Project status and conformance

v0.2 supersedes v0.1 as the current working draft in this repository. It is not a ratified or independently implementation-validated standard. The four conformance profiles remain Core, Governed, Lifecycle and Agentic. Consult Publication 05 for the applicable assessment requirements.

Adoption is not evidence of conformance. Full executable schemas, endpoint registries, executable conformance tests, independent semantic review and implementation validation remain future work. Prospective integrations are not claims of completed functionality.

## Feedback

Constructive criticism, independent evaluation and adoption feedback are welcome. Identify the publication, version and clause or section, and explain the issue, impact and supporting rationale.

## Licensing and use

See the [AXIOM Dual License](LICENSE) and [Commercial Authorization Template](COMMERCIAL_AUTHORIZATION_TEMPLATE.md). Public accessibility is not unrestricted permission to use the framework commercially. The existing license terms govern use.

## Author and architect

**Tarun Gaur**  
[LinkedIn](https://www.linkedin.com/in/appliedagi) | [AXIOM Framework](https://axiomframework.org)
