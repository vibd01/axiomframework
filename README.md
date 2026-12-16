# AXIOM Framework

**Atomic eXpression of Intent and Outcome Management**

Every outcome traces back to intent.

**v0.3 working draft** · December 15, 2026 · Tarun Gaur

[Complete series (80-page PDF)](publications/AXIOM_Complete_Publication_Series_v0.3.pdf) · [Original documentation package (ZIP)](AXIOM_v0.3_Documentation.zip) · [Website](https://axiomframework.org)

AXIOM helps people and AI agents trace a product decision from its original intent through design, implementation, verification, operation and retirement. Teams can use it across tools and delivery methods.

## Start here

- Read [The AXIOM Framework](source/02_AXIOM_Framework_v0.3.md) for the model and [AXIOM-CMM](source/08_AXIOM-CMM_v0.3.md) for examples of Context and Memory Management.
- Use the [Specification](source/04_AXIOM_Specification_v0.3.md) to implement the requirements and the [Conformance Standard](source/05_AXIOM_Conformance_Standard_v0.3.md) to assess a declared scope.
- For an existing project, follow the [migration guidance](AXIOM_v0.3_Migration.md). Earlier records retain the meaning of their original editions.

## What changed in v0.3

AXIOM now describes two families of primitives.

| Family | Question | Primitives |
|---|---|---|
| Structural | How is product knowledge organized? | An Atom expresses one independently governable meaning. A Molecule groups referenced Atoms. A Composition orders referenced artifacts. |
| Cognitive | What should inform this decision? | Memory retains information for reuse. Context selects what applies to a particular actor, purpose, subject, state and time. |

For example, a team remembers a standard 24-hour cancellation cutoff and a 12-hour pilot. For a booking 18 hours away, the answer depends on enrollment, the effective date and the applicable policy revision. Permission to act must be checked separately. [Explore the pilot in Publication 08, section 9](source/08_AXIOM-CMM_v0.3.md#9-a-rule-changes-during-a-pilot).

The draft covers eight Memory levels and three association types. It adds five principles for responsible recall, including how to preserve disagreement when consolidating information and how to withdraw stale guidance.

## Publications

Publications 04 and 05 are normative within this working draft. The other six are informative.

| No. | Publication | PDF | Markdown |
|---|---|---|---|
| 01 | The AXIOM Manifesto | [PDF](publications/01_AXIOM_Manifesto_v0.3.pdf) | [Source](source/01_AXIOM_Manifesto_v0.3.md) |
| 02 | The AXIOM Framework | [PDF](publications/02_AXIOM_Framework_v0.3.pdf) | [Source](source/02_AXIOM_Framework_v0.3.md) |
| 03 | The AXIOM Principles | [PDF](publications/03_AXIOM_Principles_v0.3.pdf) | [Source](source/03_AXIOM_Principles_v0.3.md) |
| 04 | The AXIOM Specification | [PDF](publications/04_AXIOM_Specification_v0.3.pdf) | [Source](source/04_AXIOM_Specification_v0.3.md) |
| 05 | The AXIOM Conformance Standard | [PDF](publications/05_AXIOM_Conformance_Standard_v0.3.pdf) | [Source](source/05_AXIOM_Conformance_Standard_v0.3.md) |
| 06 | AXIOM for Agentic Product Development | [PDF](publications/06_AXIOM_Agentic_Product_Development_v0.3.pdf) | [Source](source/06_AXIOM_Agentic_Product_Development_v0.3.md) |
| 07 | Built with AXIOM | [PDF](publications/07_AXIOM_Built_with_AXIOM_v0.3.pdf) | [Source](source/07_AXIOM_Built_with_AXIOM_v0.3.md) |
| 08 | AXIOM-CMM (Context and Memory Management) | [PDF](publications/08_AXIOM-CMM_v0.3.pdf) | [Source](source/08_AXIOM-CMM_v0.3.md) |

The combined PDF is a bookmarked compilation of the eight original publications. The ZIP preserves the original manuscripts, PDFs, companion documents, project guidance, license files and checksum manifest.

## Assessment and evidence

The draft contains 24 principles, 83 standard artifact types, 16 canonical relationship names and requirements AX-001 through AX-045. Projects and implementations must declare whether Context and Memory Management applies and identify the decisions and stores in scope.

The four profiles remain Core, Governed, Lifecycle and Agentic. Where applicable, assess CMM-01 through CMM-08 alongside the selected profile using cases T01 through T13. The cases describe expected observations. The package includes no executable conformance suite or certification. Adoption alone does not establish conformance.

## Reference and project guidance

- [Terminology reference and bibliography](companions/AXIOM_v0.3_Terminology_Reference_and_Bibliography.md) and [terminology audit](companions/AXIOM_v0.3_Terminology_Audit.md)
- [Project vision](AXIOM_VISION.md) and [operating rules](AXIOM_RULES.md), both proposed for owner review
- [Change log and migration](AXIOM_v0.3_Migration.md) and [document verification](AXIOM_v0.3_Verification.md)
- Previous editions in Git history, [v0.2](https://github.com/vibd01/axiomframework/tree/a053be287824b6f48ae45fce60eb0ebff5fead7b) and [v0.1](https://github.com/vibd01/axiomframework/tree/1771fea1172730830aaccc726df1d82d79ff2bd8)

## Verify the downloads

From the repository root, run `sha256sum -c SHA256SUMS` to verify the v0.3 repository files, including the compiled PDF and original ZIP. To verify the 25 files inside the ZIP, extract it into a separate directory and run the same command there. The [original package manifest](AXIOM_v0.3_Package_SHA256SUMS) uses the package's own paths and capitalization.

## Feedback and licensing

When reporting an issue, include the edition, publication, section or clause, the observed problem and its impact. Suggestions with examples and supporting evidence are welcome.

The [AXIOM Dual License 1.0.0](LICENSE) governs use. See the [Commercial Authorization Template](COMMERCIAL_AUTHORIZATION_TEMPLATE.md) for commercial use.

**Author and architect** · [Tarun Gaur](https://www.linkedin.com/in/appliedagi) · [AXIOM Framework](https://axiomframework.org)
