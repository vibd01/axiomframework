AXIOM Framework
Atomic eXpression of Intent and Outcome Management

Every outcome traces back to intent.

Website | [Complete Publication Series](publications/AXIOM_Complete_Publication_Series_v0.1.pdf) | [Specification](publications/04_AXIOM_Specification_v0.1.pdf) | [Conformance Standard](publications/05_AXIOM_Conformance_Standard_v0.1.pdf)

Version: v0.1 Working Draft
Author and Architect: Tarun Gaur
About AXIOM
AXIOM is an independent, platform-agnostic framework for human and agentic collaboration across the complete Product Lifecycle (PLC).

It provides a structured approach to expressing intent, organizing product knowledge, governing decisions, coordinating work, verifying realization and measuring outcomes. Its objective is to preserve traceability from research and discovery through product delivery, commercialization, operations, customer support and continuous improvement.

AXIOM is designed to remain independent of individual products, AI providers, models, programming languages, IDEs, repository platforms and execution environments. Organizations and technology providers can adopt the framework without becoming dependent on a specific implementation.

AXIOM is a non-commercial public knowledge initiative. Its publications are intended to be freely accessible to individuals, researchers, practitioners and organizations.
Why AXIOM?
Product knowledge is often distributed across documents, conversations, requirements, design artifacts, repositories, work management systems and operational records. As humans and AI agents collaborate across these environments, preserving the meaning, provenance, authority and history of that knowledge becomes increasingly important.

AXIOM provides a common conceptual and governance model intended to address these challenges. It treats documents and conversations as useful representations and context rather than substitutes for independently governed product knowledge.

The framework is designed to support:
- Explicit, traceable relationships between intent, realization, evidence and outcomes.
- Durable product knowledge with stable identities, revision history and provenance.
- Collaboration between human contributors, AI agents and automated systems.
- Clear responsibilities, authorization boundaries and accountable decisions.
- Evidence-based verification, acceptance and release management.
- Portable knowledge and interoperability across tools and execution environments.
- Iterative development, governed change and continuous improvement.
The three foundational abstractions

Abstraction	Description
Atom	One coherent semantic unit that can be independently governed, such as a requirement, research finding, business rule or decision.
Molecule	A reusable grouping of related Atoms that serves a coherent purpose.
Composition	A structured representation assembled from Atoms, Molecules and, where applicable, other Compositions, such as a product requirements document or release specification.


Atomicity is semantic rather than a function of file size, sentence count or storage format. Artifacts retain their identities when referenced in different contexts. Typed relationships preserve connections between independently governed artifacts.

These three abstractions form the distinctive conceptual vocabulary of AXIOM. Other terminology preferentially follows established industry practices.
Scope: The complete Product Lifecycle
AXIOM extends beyond software development. Its scope encompasses:
Lifecycle activity	Focus
Research and discovery	Sources, observations, findings and hypotheses
Product strategy	Opportunities, objectives and measures of success
Product management	Needs, use cases, requirements and business rules
Product design	Journeys, scenarios, interactions and interfaces
Architecture	Components, contracts, decisions, risks and controls
Engineering and realization	Work, execution and implementation
Verification and assurance	Evaluation criteria, verification records and evidence
Release and deployment	Accepted baselines, delivery and recovery
Commercialization	Pricing, packaging, entitlements and supported claims
Product operations	Monitoring, reliability and operational evidence
Customer support	Customer issues, feedback and knowledge
Continuous improvement	Outcome measurement, change and corrective action


These activities are iterative and may overlap. AXIOM does not prescribe a mandatory sequential or waterfall process.

Publications
The foundational v0.1 publication series comprises seven documents, also available as a single combined edition. All seven publications are dated December 6, 2026.
No.	Publication	Purpose	Authority
01	[The AXIOM Manifesto](publications/01_AXIOM_Manifesto_v0.1.pdf)	Motivation, mission, values and commitments.	Informative
02	[The AXIOM Framework](publications/02_AXIOM_Framework_v0.1.pdf)	Conceptual model and complete Product Lifecycle methodology.	Informative
03	[The AXIOM Principles](publications/03_AXIOM_Principles_v0.1.pdf)	Sixteen foundational design principles.	Informative
04	[The AXIOM Specification](publications/04_AXIOM_Specification_v0.1.pdf)	Forty-two normative requirements, AX-001 through AX-042.	Normative within the draft
05	[The AXIOM Conformance Standard](publications/05_AXIOM_Conformance_Standard_v0.1.pdf)	Conformance profiles, assessment criteria and evidence requirements.	Normative within the draft
06	[AXIOM for Agentic Product Development](publications/06_AXIOM_Agentic_Product_Development_v0.1.pdf)	Practical guidance for collaboration between humans and AI agents.	Informative
07	[Built with AXIOM](publications/07_AXIOM_Built_with_AXIOM_v0.1.pdf)	Adoption guidance and responsible public claims.	Informative


[Read the complete AXIOM publication series (PDF)](publications/AXIOM_Complete_Publication_Series_v0.1.pdf)

The combined edition is a convenience copy of the seven publications, not an additional normative document. The Specification and Conformance Standard establish the normative requirements within the working draft. The remaining publications provide context, explanations and adoption guidance.
How to navigate the framework

New to AXIOM?
Begin with the [Manifesto](publications/01_AXIOM_Manifesto_v0.1.pdf), then read the [Framework](publications/02_AXIOM_Framework_v0.1.pdf) and [Principles](publications/03_AXIOM_Principles_v0.1.pdf). Together, these explain the motivation, abstractions, lifecycle model and design principles.
Product leaders, architects and practitioners
Read the [Framework](publications/02_AXIOM_Framework_v0.1.pdf), [Principles](publications/03_AXIOM_Principles_v0.1.pdf) and [Built with AXIOM](publications/07_AXIOM_Built_with_AXIOM_v0.1.pdf) to understand how the methodology can be adopted. Consult the normative publications when defining implementation or conformance requirements.

Engineering teams and tool developers
Start with the [Specification](publications/04_AXIOM_Specification_v0.1.pdf) and [Conformance Standard](publications/05_AXIOM_Conformance_Standard_v0.1.pdf). These describe the draft requirements for artifact representation, relationships, revisions, governance, verification, security and interoperability.

Human and agentic development teams
Read [AXIOM for Agentic Product Development](publications/06_AXIOM_Agentic_Product_Development_v0.1.pdf) alongside the Specification. The guide describes role-based collaboration, bounded assignments, replaceable contributors and evidence-based acceptance.

Researchers, reviewers and standards practitioners
Review all seven publications, paying particular attention to the normative clauses, conformance profiles, terminology, external standards references and unresolved specification questions.

Conformance
The v0.1 Conformance Standard defines four profiles:

Profile	Scope
Core	Artifact semantics, identity, representation, relationships, integrity and portable exchange.
Governed	Extends Core with lifecycle state, authority, change management, work, verification, security and policy.
Lifecycle	Extends Governed with release, deployment, outcome measurement and commercial claims.
Agentic	Extends Governed with additional assessment criteria for agentic collaboration and execution.

Lifecycle and Agentic are distinct extensions of Governed and may be combined. Consult the Conformance Standard for exact applicability and assessment requirements.

AXIOM distinguishes implementation conformance from project conformance, and self-assessment from independent assessment. Declaring adoption does not establish conformance. No certification or accreditation program has been established.
Project status and roadmap

AXIOM v0.1 is a working draft, not a ratified or independently implementation-validated standard.

The current baseline consists of seven foundational publications, sixteen principles, forty-two normative requirements and four conformance profiles. The human-readable conformance assessment matrix is not yet an executable test suite.

Proposed next stages include:

Stage	Objective
R0.1	Baseline intake and gap analysis
R0.2	Independent specification review and alignment with relevant industry standards
R0.3	Machine-readable artifact schemas, relationship semantics and portable exchange contracts
R0.4	Reference validation and executable conformance tests
R0.5	Neutral worked examples, independent implementation and interoperability evaluation
R0.6	Governance, licensing and publication readiness

Future v1.0	Ratification following approved review and implementation-evidence requirements

This roadmap is a proposal, not a committed implementation schedule. Changes to normative requirements will be subject to explicit review and approval, with historical versions preserved.

Repository navigation
The foundational publications are organized as follows:
axiom-framework/
├── README.md
└── publications/
    ├── 01_AXIOM_Manifesto_v0.1.pdf
    ├── 02_AXIOM_Framework_v0.1.pdf
    ├── 03_AXIOM_Principles_v0.1.pdf
    ├── 04_AXIOM_Specification_v0.1.pdf
    ├── 05_AXIOM_Conformance_Standard_v0.1.pdf
    ├── 06_AXIOM_Agentic_Product_Development_v0.1.pdf
    ├── 07_AXIOM_Built_with_AXIOM_v0.1.pdf
    └── AXIOM_Complete_Publication_Series_v0.1.pdf

Machine-readable contracts, reference tooling, test fixtures and additional worked examples are intended to follow as the specification develops. They are not represented as completed deliverables in this release.

Feedback and contributions
AXIOM welcomes constructive criticism, independent evaluation and community participation. Areas of particular interest include specification ambiguities, terminology, alignment with established standards, relationship semantics, interoperability, security, governance and practical adoption experiences.

When proposing a change, please identify the relevant publication, version and clause or section, describe the issue and its impact, and provide supporting rationale or references where possible.

Feedback can be shared with the author using the contact details below or through repository issue discussions if enabled. Formal contribution, review and governance policies are under development.

Licensing and use
The publications are intended to be freely accessible. Formal licensing for documentation, schemas and future reference software remains under review. Public accessibility alone does not grant an open-source or open-content license. Read AXIOM DUAL LICENSE for more details. 

Author and architect

Tarun Gaur
Author and Architect, AXIOM Framework
- LinkedIn: linkedin.com/in/appliedagi
- Project website: axiomframework.org

AXIOM Framework
Every outcome traces back to intent.
