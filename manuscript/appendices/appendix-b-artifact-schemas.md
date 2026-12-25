← [Appendix A — Worked Enterprise Cases on the Reference Scenario](appendix-a-worked-cases.md) · [Contents](../../README.md) · [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) →

<a id="sec_app_b"></a>

# Appendix B — Reusable EA Artifact Schemas

The schemas in this appendix describe what each enterprise architecture artifact should contain and what to write in every section. They are checklists of sections, not a mandate to fill all of them: match the depth to the decision the artifact supports, mark a section not applicable with the reason, and delete sections that no reader will use. Each schema states the section, the content expected and the quality check a reviewer applies. The chapters define the artifacts and explain when to use them; this appendix is the working outline.

**Using a schema.** Copy the section names into your template or repository metamodel, keep identifiers stable so that other artifacts can link to them, and record the artifact’s owner, status and review date in its header. A section that is empty and not marked not applicable is a defect, because a reader cannot tell whether the omission was deliberate. Where the repository holds the same information as structured data, such as application attributes, the artifact should link to it rather than copy it.

**Scope of this appendix.** The schemas cover the artifacts most often reused across the practice: the architecture vision, architecture brief, principle, standard, dispensation, application fact sheet, capability map, roadmap, business case architecture section, architecture contract and compliance review record. Solution-level artifacts, such as high-level designs, interface control documents and decision records for one solution, are defined in the *Solutions Architecture Handbook*, [Appendix B](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/appendices/appendix-b-reusable-artifact-schemas.md).

<a id="sec_b_1"></a>

## B.1 Architecture Vision

An architecture vision summarizes the target, the outcomes it serves and the case for change, in a form executives can approve (<a href="../chapters/ch07-strategy-and-business-motivation.md#sec-architecture-vision">Section 7.5</a>).

<a id="tbl-b-1"></a>



Table B.1: Schema for an architecture vision

| Section | What to write | Quality check |
|:---|:---|:---|
| Scope and horizon | The enterprise or segment covered and the planning horizon | Scope is bounded; horizon matches the decisions to be taken |
| Drivers and problem | The internal and external drivers and the problems they create | Each driver is evidenced and linked to the motivation model |
| Goals and outcomes | Goals with measurable outcomes, baselines and targets | Outcomes are measurable, baselined and owned |
| Guiding choices and principles | The strategic choices and the principles that apply | Choices say what the enterprise will not do as well as what it will |
| Target summary | Capabilities to improve, main platforms and information changes, one view | Expressed in capabilities and platforms, not in projects |
| Stakeholders and concerns | Main stakeholders, their concerns and how the vision addresses them | Every major concern is addressed or explicitly deferred |
| Business scenarios | Two to four scenarios that show the target in use | Scenarios are concrete and testable against the target |
| Risks, assumptions and dependencies | Main risks and assumptions with owners | Each risk has an owner and a treatment |
| Approval and next steps | Approver, date and the first decisions or initiatives that follow | Approval recorded; next steps funded or scheduled |



<a id="sec_b_2"></a>

## B.2 Architecture Brief

The architecture brief replaces a full Statement of Architecture Work for most initiatives: it gives a team the enterprise context, constraints and decisions before design starts (Sections <a href="../chapters/ch02-enterprise-architecture-practice.md#sec-engagement-model">2.4</a> and <a href="../chapters/ch03-enterprise-architecture-frameworks.md#sec-tailoring-adm">3.2</a>).

<a id="tbl-b-2"></a>



Table B.2: Schema for an architecture brief

| Section | What to write | Quality check |
|:---|:---|:---|
| Identifier and initiative | The brief identifier and the shared initiative identifier | Identifier matches the portfolio and backlog records |
| Purpose and outcomes | Why the initiative exists and the outcomes it serves | Linked to goals and outcomes in the repository |
| Scope | Capabilities, value streams, applications and data affected | Elements are linked to repository entries |
| Context and constraints | Principles, standards, paved roads and target decisions that apply | Every constraint links to its source; none invented ad hoc |
| Decisions already taken | Enterprise decisions the team must not reopen | Each decision has a record and an owner |
| Open questions | Decisions the team must take and when to escalate | Escalation thresholds stated |
| Dependencies | Other initiatives, platforms and roadmap items | Dependencies appear on the dependency map |
| Review tier and checkpoints | Review tier and the points at which conformance is checked | Tier follows the triage criteria |
| Acceptance | Team acceptance, date and owner | Acceptance recorded in the repository |



<a id="sec_b_3"></a>

## B.3 Principle

A principle is a durable rule that guides decisions across the enterprise (<a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-writing-principles">Section 6.2</a>).

<a id="tbl-b-3"></a>



Table B.3: Schema for a principle

| Section | What to write | Quality check |
|:---|:---|:---|
| Identifier and name | A stable identifier and a short, memorable name | Name is a statement, not a topic |
| Statement | The rule in one or two sentences | Clear, testable in a decision, not a platitude |
| Rationale | Why the rule exists, linked to drivers and goals | Rationale traces to the motivation model |
| Implications | What changes for teams, investments and designs | At least one implication that constrains a real choice |
| Conflicts and precedence | Principles it may conflict with and how to resolve them | Conflicts acknowledged; precedence stated |
| Derived policies and standards | Policies, standards and guardrails that implement it | Each link resolves |
| Owner and review date | Accountable owner and next review | Owner named; review within the cycle |



<a id="sec_b_4"></a>

## B.4 Standard

A standard prescribes a technology, pattern or practice to be used in defined circumstances (Sections <a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-standard-lifecycle">6.3</a> and <a href="../chapters/ch13-technology-architecture-and-standards.md#sec-standards-catalogue-radar">13.2</a>).

<a id="tbl-b-4"></a>



Table B.4: Schema for a standard

| Section | What to write | Quality check |
|:---|:---|:---|
| Identifier, name and category | Identifier, name and technology reference model category | Category exists in the reference model |
| Statement and applicability | What must or should be used, and where it applies | Normative language (must, should, may) used precisely |
| Rationale and principles served | Why the standard exists and which principles it implements | Linked to principles and to decision records |
| Lifecycle status | Radar ring or lifecycle state and dates | Dates for review and retirement are set |
| Implementation | Paved road, platform service or reference implementation | Teams can adopt it without bespoke work |
| Verification | How conformance is checked, preferably automatically | Policy or check identified where the rule is checkable |
| Exceptions | How to request a dispensation | Exception path stated with response time |
| Owner and review date | Owner and next review | Owner named; review scheduled |



<a id="sec_b_5"></a>

## B.5 Dispensation

A dispensation is a time-bound, owned permission to deviate from a principle, standard or architecture contract (Sections <a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-exceptions-dispensations">6.5</a> and <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-architecture-contracts">18.3</a>).

<a id="tbl-b-5"></a>



Table B.5: Schema for a dispensation

| Section | What to write | Quality check |
|:---|:---|:---|
| Identifier and requester | Identifier, requesting team and initiative | Linked to the initiative identifier |
| Rule deviated from | The principle, standard or contract clause | Link resolves to the current version |
| Reason | Why the rule cannot be met now | Reason is specific; cost or timing evidence given |
| Risk and impact | Risk created, affected capabilities and important services | Risk assessed against appetite; important services flagged |
| Compensating controls | Measures that reduce the risk during the deviation | Controls are concrete and owned |
| Remediation plan and expiry | How and when the deviation ends | Expiry date set; remediation linked to the roadmap |
| Decision | Forum, decision, conditions and date | Forum matches the decision rights matrix |



<a id="sec_b_6"></a>

## B.6 Application Fact Sheet

An application fact sheet is the standard description of one application in the portfolio (Sections <a href="../chapters/ch05-modelling-and-architecture-repository.md#sec-repository-inventories">5.4</a> and <a href="../chapters/ch11-application-portfolio-management.md#sec-application-inventory">11.1</a>).

<a id="tbl-b-6"></a>



Table B.6: Schema for an application fact sheet

| Section | What to write | Quality check |
|:---|:---|:---|
| Identifier and name | Shared application identifier and name | Identifier matches the CMDB and cost data |
| Owners | Business owner and technical owner | Both named and current |
| Capabilities supported | Capabilities and level of support | Links to the capability map |
| Users and channels | User groups, volumes and channels | Volumes have a source and date |
| Information | Information concepts created, read or mastered | System-of-record roles stated |
| Interfaces | Inbound and outbound interfaces and their styles | Harvested or verified against the integration inventory |
| Technology and hosting | Main technologies, versions and hosting location | Versions checked against lifecycle data |
| Fitness and disposition | Business fit, technical fit and TIME disposition | Assessed within the last review cycle |
| Cost | Run and change cost, direct and allocated | Cost source and allocation method stated |
| Risk and resilience | Important services supported, recovery objectives, open exceptions | Consistent with the resilience map |
| Lifecycle | Planned changes, end-of-support dates and retirement date | Dates linked to the roadmap |



<a id="sec_b_7"></a>

## B.7 Capability Map

A capability map describes what the enterprise does, independent of how and by whom (<a href="../chapters/ch08-business-capability-modelling.md#sec-building-a-capability-map">Section 8.2</a>).

<a id="tbl-b-7"></a>



Table B.7: Schema for a capability map

| Section | What to write | Quality check |
|:---|:---|:---|
| Scope and purpose | The enterprise or segment and the decisions the map supports | Purpose drives the depth of decomposition |
| Level 1 capabilities | Ten to twenty top-level capabilities | Mutually exclusive, collectively exhaustive for the scope |
| Lower levels | Decomposition to the level the decisions need | Each child belongs to one parent; naming is consistent |
| Definitions | One-sentence definition per capability, noun-based | Definitions describe what, not how or who |
| Classification | Strategic, differentiating, parity or commodity | Classification agreed with business owners |
| Heat map attributes | Maturity, performance, investment and application support | Each attribute has a scale, source and date |
| Ownership | Business owner per level 1 or level 2 capability | Owners named and accepted |
| Cross-references | Links to value streams, applications, information and domains | Links held in the repository, not in drawings |
| Version and review | Version, change log and review date | Changes are recorded and explained |



<a id="sec_b_8"></a>

## B.8 Roadmap

A roadmap shows planned changes over time, derived from gaps, work packages and transition architectures (Sections <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-transition-architectures">16.4</a> and <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmap-formats">16.5</a>).

<a id="tbl-b-8"></a>



Table B.8: Schema for a roadmap

| Section | What to write | Quality check |
|:---|:---|:---|
| Scope, horizon and type | Segment, horizon and roadmap type (capability, application, technology, transformation) | Type matches the audience |
| Target and plateaus | The target and the transition architectures with their outcomes | Each plateau is stable and delivers value |
| Work packages | Packages with owners, gaps closed and outcomes | Each package traces to gaps |
| Dependencies and critical path | Dependencies between packages and external events | Critical path identified |
| Timing and confidence | Now, next and later horizons; confidence level per item | Only items with external deadlines carry fixed dates |
| Eliminations | Applications, platforms and bridges to be retired | Every elimination has a date and owner |
| Risks and assumptions | Main risks and assumptions | Each has an owner |
| Views | Executive, portfolio and delivery views | Views derive from the same data |
| Version and revision log | Version, date and reasons for revision | Revisions recorded with decisions |



<a id="sec_b_9"></a>

## B.9 Business Case: Architecture Content

The architecture section of a business case states the architectural consequences of an investment (Sections <a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-business-cases">17.1</a> and <a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-total-cost-ownership">17.4</a>).

<a id="tbl-b-9"></a>



Table B.9: Schema for the architecture section of a business case

| Section | What to write | Quality check |
|:---|:---|:---|
| Capabilities and outcomes | Capabilities affected and outcomes served | Linked to the capability map and motivation model |
| Options considered | Three to five options, including do minimum | Options are genuine; each states what it leaves unsolved |
| Architecture fit | Principles applied, standards used, exceptions needed | Every exception has a dispensation path |
| Total cost of ownership | Five-year cost by component, including business-side and exit costs | Assumptions stated; ranges given |
| Dependencies | Roadmap items and initiatives it depends on or enables | Dependencies appear on the dependency map |
| Structural benefits | Retirements, simplification, reuse and risk reduction | Benefits expressed as cost, speed, risk or revenue effects |
| Risks | Architecture and delivery risks | Each risk has an owner and a treatment |
| Recommendation | Recommended option and conditions | Reasoning traceable to the criteria |



<a id="sec_b_10"></a>

## B.10 Architecture Contract

An architecture contract records the commitments between the architecture function, implementers and sponsors (<a href="../chapters/ch18-enterprise-architecture-governance.md#sec-architecture-contracts">Section 18.3</a>).

<a id="tbl-b-10"></a>



Table B.10: Schema for an architecture contract

| Section | What to write | Quality check |
|:---|:---|:---|
| Parties and scope | Architecture function, implementing team or supplier, sponsor, scope | All parties named; scope linked to the initiative |
| Architecture to conform to | Target building blocks, principles and standards | Links to current versions |
| Agreed exceptions | Dispensations with expiry and remediation | Each links to the exception register |
| Quality targets | Availability, recovery, security, performance and cost targets | Targets measurable and consistent with important-service tolerances |
| Deliverables | Designs, repository updates, documentation and decommissioning | Repository updates are deliverables |
| Review points and acceptance | When conformance is checked and how acceptance is decided | Review points match the review tier |
| Change and dispensation procedure | How the contract is changed | Procedure follows the decision rights matrix |
| Signatures and dates | Signatories and dates | Signed before significant investment |



<a id="sec_b_11"></a>

## B.11 Compliance Review Record

A compliance review record documents the outcome of an architecture review (<a href="../chapters/ch18-enterprise-architecture-governance.md#sec-compliance-reviews">Section 18.2</a>).

<a id="tbl-b-11"></a>



Table B.11: Schema for a compliance review record

| Section | What to write | Quality check |
|:---|:---|:---|
| Identifier and initiative | Review identifier, initiative identifier and review tier | Tier matches triage |
| Scope reviewed | Artifacts and design elements reviewed | Version of each artifact recorded |
| Criteria applied | Principles, standards, checklists and contract clauses | Checklist version stated |
| Automated evidence | Results of policy and fitness checks | Evidence linked, not pasted |
| Findings | Findings classified by severity, with rationale | Each finding cites the criterion it relates to |
| Conformance level | Conformant, compliant, consistent, non-conformant or not applicable | Vocabulary used consistently |
| Outcome and conditions | Approved, approved with conditions, exception required or rejected | Conditions have owners and dates |
| Reviewers and date | Reviewers, forum and date | Reviewers independent of the authors |

---

← [Appendix A — Worked Enterprise Cases on the Reference Scenario](appendix-a-worked-cases.md) · [Contents](../../README.md) · [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) →
