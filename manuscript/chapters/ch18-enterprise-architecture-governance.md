← [17. Investment, Portfolio and Value Management](ch17-investment-portfolio-and-value-management.md) · [Contents](../../README.md) · [19. Enterprise Transformation and Modernization](ch19-enterprise-transformation-and-modernization.md) →

<a id="sec-ea-governance"></a>

# 18. Enterprise Architecture Governance

Principles, targets and roadmaps change nothing unless decisions across the enterprise follow them. Enterprise architecture governance is the set of structures, processes and agreements through which the enterprise makes architecture decisions, checks that change conforms to them and handles the cases where it does not. Done badly, it becomes a bureaucratic gate that teams work around. Done well, it is a light, mostly automated system that gives teams fast answers and gives executives confidence that the estate is moving towards the target. This chapter explains governance structures, compliance reviews, architecture contracts, governance in federated and agile settings, integration with IT governance, service management and portfolio processes, and how to measure whether governance is working. It closes Part IV. Governance of a single solution is covered in the companion books.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Architecture decisions are made in many forums, and nobody knows which one is authoritative.
> - Reviews are seen as a gate that delays delivery without improving outcomes.
> - Suppliers and internal teams deliver solutions that diverge from the agreed architecture.
> - The enterprise is moving to product teams and must govern without central approval of every design.
> - Auditors or the board ask how architecture is governed and how compliance is shown.

> [!TIP]
>
> ### Key Takeaway
>
> Give each decision a clear owner and forum, review in proportion to risk, record commitments in architecture contracts, automate guardrails as policy as code so that most compliance is checked without a meeting, connect EA governance to IT governance, portfolio and change processes, and measure governance by the speed and quality of the decisions it produces.

<a id="sec-governance-structures"></a>

## 18.1 Governance Structures: Board, Design Authority and Domain Councils

Governance structures decide who takes which architecture decisions, in which forum and with which escalation path. The aim is not to create committees, but to make decision rights explicit so that most decisions are taken close to the work and only a few reach enterprise forums. <a href="#fig-18-1">Figure 18.1</a> shows the layers of enterprise architecture governance.



<a id="fig-18-1"></a>

![Layers of enterprise architecture governance](../../assets/diagrams/rendered/ch18-structures.png)

*Figure 18.1: Layers of enterprise architecture governance*



<a id="sec_18_1_1"></a>

### 18.1.1 Architecture Governance Defined

**Definition.** Architecture governance is the practice by which enterprise architectures and other architectures are managed and controlled at enterprise level, as described in the <span data-source="togaf-10-fundamental-content">TOGAF Standard</span>. It operates within corporate and IT governance and covers the decision rights, processes and controls that ensure architecture is followed and kept current.

**Purpose.** It ensures that architecture decisions are taken by the right people, recorded and applied, and that deviations are handled consciously.

**What it includes.** Decision rights for principles, standards, targets, exceptions and solution designs. Forums and their mandates. Compliance processes. Architecture contracts. Escalation paths. Records in the repository: decisions, conformance statements, exceptions and dispensations.

**Why it is needed.** Without governance, architecture is advisory and is followed only when convenient. With heavy governance, it is followed but resented and slow. The design of governance determines which of the two failure modes an enterprise falls into.

<a id="sec_18_1_2"></a>

### 18.1.2 The Enterprise Architecture Board

**Definition.** The enterprise architecture board, called the Architecture Board in <span data-source="togaf-10-fundamental-content">TOGAF</span>, is the senior forum that owns architecture direction: principles, the strategic target, standards with enterprise impact and significant exceptions.

**Purpose.** It gives architecture decisions executive authority and links them to strategy and investment.

**What it includes.** Membership from business and technology leadership, chaired by the chief information or technology officer or the chief architect. A mandate approved by the executive committee. A quarterly or monthly cadence. Decisions on principles, targets, standards with enterprise impact and exceptions above a risk threshold. Escalations from lower forums.

**Why it is needed.** Some decisions, such as adopting a new hosting strategy or accepting a long-term exception for an important service, have enterprise consequences and need senior authority. A board that handles only these decisions, and not every design, stays relevant to executives.

<a id="sec_18_1_3"></a>

### 18.1.3 Design Authority

**Definition.** A design authority is the operational forum that takes cross-domain architecture decisions and reviews high-risk designs, between the strategic board and the domain or team level.

**Purpose.** It provides fast, expert decisions on issues that cross domains, such as shared APIs, data ownership and platform choices.

**What it includes.** Lead architects from each domain and from platforms, security and data. A weekly or fortnightly cadence with a published agenda. Tier 1 reviews of high-risk initiatives. Cross-domain decisions recorded as architecture decision records. Escalation to the board when a decision changes principles or exceeds a risk threshold.

**Why it is needed.** Boards meet too rarely and at too high a level to resolve design questions, and domain forums cannot decide issues that cross their boundaries. A design authority fills the gap and keeps lead times short.

<a id="sec_18_1_4"></a>

### 18.1.4 Domain Councils

**Definition.** Domain councils are forums in which the architects, product owners and technical leads of a business domain take the architecture decisions that stay within that domain.

**Purpose.** They push decisions as close as possible to the people who know the domain and live with the consequences.

**What it includes.** The domain architect as facilitator. Decisions on domain targets, application dispositions within the domain, domain data products and tier 2 reviews. Use of the enterprise principles, standards and conventions. Escalation to the design authority for cross-domain impacts.

The three layers of forums differ in membership, cadence and the decisions they take, as the table compares.

<a id="tbl-18-1"></a>



Table 18.1: The three layers of architecture forums

| Forum | Members | Cadence | Decides | Escalates to |
|:---|:---|:---|:---|:---|
| Enterprise architecture board | Business and technology leadership | Quarterly or monthly | Principles, targets, enterprise standards, high-risk exceptions | Executive committee, which approves its mandate |
| Design authority | Lead architects from domains, platforms, security and data | Weekly or fortnightly | Tier 1 reviews and cross-domain decisions | Enterprise architecture board |
| Domain council | Domain architect as facilitator, with domain participants | Set by the domain | Domain targets, application dispositions, tier 2 reviews | Design authority |



**Why it is needed.** In a federated practice (<a href="ch02-enterprise-architecture-practice.md#sec-enterprise-architecture-practice">Chapter 2</a>), most decisions belong to domains. Domain councils make that delegation explicit and give domain architects a forum with authority, rather than leaving decisions to informal conversations.

<a id="sec_18_1_5"></a>

### 18.1.5 Decision Rights Matrices

**Definition.** A decision rights matrix lists the main types of architecture decision and, for each, states who decides, who must be consulted, who is informed and where the decision is recorded.

**Purpose.** It removes ambiguity about where a decision belongs and prevents both duplication and gaps.

**What it includes.** Decision types such as principle change, new standard, technology adoption, application disposition, cross-domain interface, exception and solution design approval. A RACI or similar assignment per type. Thresholds that move a decision up, such as cost, risk to an important business service or effect on more than one domain. Publication in the architecture portal.

**Why it is needed.** Most governance friction comes from uncertainty about who decides. A short, published matrix lets teams route decisions correctly the first time and lets forums refuse decisions that are not theirs.

**Example.** The reference retailer replaced a single monthly review board with three layers: an enterprise architecture board chaired by the chief information officer that met quarterly, a design authority that met weekly, and domain councils for commerce, merchandising, supply chain and finance. A decision rights matrix with 14 decision types was published in the architecture portal.

> [!WARNING]
>
> ### Common Pitfall
>
> One board for everything. A single architecture review board reviews every design, from a new principle to a minor interface change. Its agenda is full, decisions wait weeks, and teams learn to present designs after they are built. Separate strategic, cross-domain and domain decisions into forums with clear mandates.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose a governance structure.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Single central review board | Small enterprise; few, large initiatives | Simple; becomes a bottleneck as demand grows |
> | Board, design authority and domain councils | Federated practice; several domains | Decisions close to the work; needs clear decision rights |
> | Guardrails and decision records without standing forums | Highly autonomous product organization | Fast; relies on automation and strong culture |

The *Solutions Architecture Handbook* describes the governance operating model and decision rights for solutions in [Section 4.1](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch04-architecture-governance.md#sec_4_1).

<a id="sec-compliance-reviews"></a>

## 18.2 Architecture Compliance Reviews

Compliance reviews check that solutions and changes conform to the enterprise architecture. The challenge is proportionality: reviewing everything in depth is slow and expensive, and reviewing nothing lets the estate drift. <a href="#fig-18-2">Figure 18.2</a> shows the tiered architecture compliance reviews.



<a id="fig-18-2"></a>

![Tiered architecture compliance reviews](../../assets/diagrams/rendered/ch18-reviews.png)

*Figure 18.2: Tiered architecture compliance reviews*



<a id="sec_18_2_1"></a>

### 18.2.1 Purpose and Timing of Reviews

**Definition.** An architecture compliance review is an assessment of a solution or change against the enterprise architecture’s principles, standards, target and contracts, performed at defined points in the initiative’s life.

**Purpose.** It catches divergence early, when it is cheap to correct, and provides evidence that the estate is governed.

**What it includes.** Reviews at the points where decisions are made: during the architecture brief, before significant investment, before build of high-risk components and before go-live. A check of conformance to principles and standards, alignment with the target and roadmap, risks, exceptions and reuse. A recorded outcome.

**Why it is needed.** Reviews only at go-live find problems that are too expensive to fix, so they are waived. Reviews too early lack the information to be useful. Placing reviews where decisions are taken makes them a help rather than a hurdle.

<a id="sec_18_2_2"></a>

### 18.2.2 Risk-Based Tiering

**Definition.** Risk-based tiering assigns each initiative a review level according to its risk and scope: a full review for high-risk work, a lighter review for medium risk, and self-assessment with automated checks for routine change.

**Purpose.** It concentrates scarce architect time on the decisions that matter most.

**What it includes.** Triage criteria such as cost, effect on important business services, new technology, data sensitivity, number of domains affected and use of paved roads. Tier 1 reviews by the design authority, tier 2 reviews by domain councils, tier 3 self-assessments supported by automated checks. A target distribution, for example 10, 30 and 60 percent.

**Why it is needed.** Uniform review processes either overload architects or are so light that they miss real risks. Tiering gives speed to routine change and depth to risky change, and it rewards teams that use paved roads with lighter reviews.

<a id="sec_18_2_3"></a>

### 18.2.3 Conformance Levels and Outcomes

**Definition.** Conformance levels describe the degree to which a solution matches the architecture specification. <span data-source="togaf-10-fundamental-content">TOGAF</span> defines levels such as irrelevant, consistent, compliant, conformant, fully conformant and non-conformant.

**Purpose.** They give reviews a precise and consistent vocabulary for their outcomes.

**What it includes.** A recorded conformance level per review. Outcomes such as approved, approved with conditions, exception required or rejected. Conditions with owners and dates. Links in the repository from the review record to the solution, the standards assessed and any exceptions raised (<a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>).

**Why it is needed.** “Approved” with unrecorded caveats leads to arguments later. A defined vocabulary and recorded conditions make review outcomes enforceable and auditable.

<a id="sec_18_2_4"></a>

### 18.2.4 Review Checklists and Self-Assessment

**Definition.** Review checklists are standard sets of questions used in reviews and self-assessments, one per architecture domain or concern, such as data, integration, security, resilience and cost.

**Purpose.** They make reviews consistent and let teams prepare for or perform them without an architect.

**What it includes.** Short checklists derived from principles and standards, with links to the relevant guidance. Self-assessment forms for tier 3 change. Evidence expected for each answer, preferably from automated checks. Regular pruning of checklist items that never find problems.

**Why it is needed.** Long, generic checklists produce box-ticking. Short, specific checklists that change as standards change help teams design well from the start, which is the real purpose of a review.

<a id="sec_18_2_5"></a>

### 18.2.5 Automated Compliance Checks

**Definition.** Automated compliance checks verify conformance to architecture standards through tools rather than meetings: scans of infrastructure definitions, pipeline checks, repository rules and runtime monitoring.

**Purpose.** They provide continuous, low-cost assurance for the standards that can be expressed as rules.

**What it includes.** Checks in delivery pipelines, such as approved technologies, dependency versions and required metadata. Landing zone policies, such as permitted regions, encryption and tagging (<a href="ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy">Chapter 14</a>). Repository rules, such as mandatory application attributes (<a href="ch05-modelling-and-architecture-repository.md#sec-modelling-repository">Chapter 5</a>). Fitness functions that test architectural characteristics. Dashboards that feed compliance status into reviews.

**Why it is needed.** Every standard checked automatically is one fewer question in a review. Automation moves governance from periodic inspection to continuous assurance and frees architects for judgement-based decisions.

**Example.** The reference retailer triaged about 120 initiatives in a year: 11 percent went to tier 1, 31 percent to tier 2 and 58 percent to tier 3 self-assessment. Initiatives on paved roads went to tier 3 unless they touched an important business service. Average review lead time fell from four weeks to six working days.

> [!WARNING]
>
> ### Common Pitfall
>
> Review theatre. Every initiative passes through the same long review, most findings are cosmetic, and real risks pass because reviewers have no time to look at them. Tier reviews by risk, automate the checkable standards and spend reviewer time on the few initiatives that can hurt the enterprise.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose a review model.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Uniform gate review for all initiatives | Low volume; immature teams | Consistent; slow and costly at scale |
> | Risk-tiered reviews | Mixed portfolio of routine and high-risk change | Proportionate; needs clear triage criteria |
> | Continuous automated assurance with exception review | Mature platforms and paved roads | Fast and scalable; judgement-based risks need another route |

The *Solutions Architecture Handbook* describes architecture review and assurance for a solution in [Section 4.4](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch04-architecture-governance.md#sec_4_4).

<a id="sec-architecture-contracts"></a>

## 18.3 Architecture Contracts

An architecture contract records the commitments between the architecture function, the teams or suppliers who implement a change and the business sponsor. It turns architecture guidance into agreed obligations that can be checked. <a href="#fig-18-3">Figure 18.3</a> shows the parties to an architecture contract.



<a id="fig-18-3"></a>

![Parties to an architecture contract](../../assets/diagrams/rendered/ch18-contracts.png)

*Figure 18.3: Parties to an architecture contract*



<a id="sec_18_3_1"></a>

### 18.3.1 What an Architecture Contract Is

**Definition.** An architecture contract is a joint agreement between development partners and sponsors on the deliverables, quality and fitness for purpose of an architecture, as described in the <span data-source="togaf-10-fundamental-content">TOGAF Standard</span>. It is used both between the architecture function and implementers and between the architecture function and the business.

**Purpose.** It makes the architecture’s requirements explicit and binding, so that conformance can be assessed against an agreed baseline.

**What it includes.** The scope of the change and the architecture it must conform to. Principles, standards and target building blocks that apply. Agreed exceptions and their remediation dates. Quality targets such as availability, recovery and security. Review points and acceptance criteria. Signatories and change procedures.

**Why it is needed.** Guidance that is not agreed is easily ignored under delivery pressure. A contract records what was agreed, which protects both the implementing team, which knows what is expected, and the architecture function, which can hold the team to it.

<a id="sec_18_3_2"></a>

### 18.3.2 Contracts with Internal Teams

**Definition.** Internal architecture contracts are lightweight agreements between the architecture function and internal project or product teams, often taking the form of an architecture brief accepted by the team.

**Purpose.** They provide clarity without legal formality.

**What it includes.** The architecture brief (<a href="ch03-enterprise-architecture-frameworks.md#sec-enterprise-architecture-frameworks">Chapter 3</a>) with its constraints and decisions. The team’s acceptance, recorded in the repository. Agreed review points and conformance checks. For product teams, standing agreements on the guardrails and paved roads they will use, rather than per-initiative contracts.

**Why it is needed.** Heavy contracts with internal teams create bureaucracy without legal value. A short, accepted brief gives the same clarity and is easier to keep current.

<a id="sec_18_3_3"></a>

### 18.3.3 Contracts with Suppliers and Partners

**Definition.** Supplier architecture clauses are the architecture requirements included in contracts with system integrators, software vendors and service providers.

**Purpose.** They ensure that external parties deliver solutions that fit the enterprise architecture and can be governed after delivery.

**What it includes.** Conformance to named standards and integration patterns. Data ownership, access and portability. Documentation and repository updates as deliverables. Rights to architecture review and audit. Exit provisions, including data return and transition assistance. Resilience and security obligations aligned with important business services (<a href="ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">Chapter 15</a>).

**Why it is needed.** Once a contract is signed, the enterprise’s leverage over a supplier’s architecture falls sharply. Architecture requirements that are not in the contract are, in practice, optional. Involving architects in procurement is one of the highest-leverage governance activities.

<a id="sec_18_3_4"></a>

### 18.3.4 Monitoring and Closing Contracts

**Definition.** Contract monitoring is the tracking of conformance against an architecture contract during and after delivery, and contract closure is the confirmation that obligations have been met.

**Purpose.** It ensures that commitments are honoured, not merely signed.

**What it includes.** Conformance checks at agreed review points. Tracking of conditions and exception remediation dates. Escalation when obligations are missed. Closure that confirms repository updates, decommissioning of replaced components and transfer to operations. Lessons learned for future contracts.

**Why it is needed.** Contracts that are signed and forgotten become paperwork. Monitoring them through the same repository and dashboards as other governance records makes them part of normal management.

<a id="sec_18_3_5"></a>

### 18.3.5 Dispensations and Contract Changes

**Definition.** A dispensation is a formally granted permission for a solution to deviate from an architecture contract or standard for a defined period, and a contract change is an agreed amendment to the contract’s scope or obligations.

**Purpose.** It lets contracts adapt to new information without losing their authority.

**What it includes.** A request stating the deviation, its reason, its risk and the remediation plan. A decision by the forum that owns the affected standard, following the decision rights matrix. An expiry date and a link to the exception register (<a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>). Contract changes recorded with a new version, the reason and the signatories. Periodic review of open dispensations, with escalation when remediation dates pass.

**Why it is needed.** Every contract meets circumstances that its authors did not foresee. Without a formal route for change, teams either break the contract silently or stop work while waiting for an answer. Dispensations keep deviations visible, time-bound and owned, which is what governance needs.

**Example.** The reference retailer used formal architecture contracts for twelve strategic initiatives, including the data centre exit and the ERP replacement, and added standard architecture clauses to its procurement templates: data portability, API conformance, repository updates as deliverables and exit assistance. Product teams worked under standing agreements on paved roads instead of per-initiative contracts.

> [!WARNING]
>
> ### Common Pitfall
>
> Architects arrive after signature. The supplier contract is negotiated by procurement and the business, and architects see it only when integration problems appear. By then, data ownership, exit terms and standards cannot be changed without cost. Make architecture clauses part of procurement templates and involve architects before signature.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the form of architecture contract.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Formal contract per initiative | Large, strategic or supplier-delivered change | Clear obligations; overhead for small change |
> | Accepted architecture brief | Internal projects of moderate risk | Light and clear; limited enforceability |
> | Standing guardrail agreement | Persistent product teams on paved roads | Minimal overhead; relies on automation and trust |

<a id="sec-federated-governance"></a>

## 18.4 Governance in Federated and Agile Settings

Product teams, continuous delivery and federated architecture practices change what governance can be. Central approval of every design is incompatible with teams that deploy many times a day. Governance must move from gates to guardrails, from documents to code and from approval to transparency. <a href="#fig-18-4">Figure 18.4</a> shows federated governance with automated guardrails.



<a id="fig-18-4"></a>

![Federated governance with automated guardrails](../../assets/diagrams/rendered/ch18-federated.png)

*Figure 18.4: Federated governance with automated guardrails*



<a id="sec_18_4_1"></a>

### 18.4.1 From Gates to Guardrails

**Definition.** Guardrail-based governance replaces approval gates with boundaries, defined centrally and enforced mostly by automation, within which teams decide freely.

**Purpose.** It preserves enterprise coherence while allowing teams to move at their own pace.

**What it includes.** A small set of non-negotiable guardrails derived from principles and standards (<a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>). Paved roads that make the conformant path the easiest one. Freedom for teams within the guardrails. Exceptions handled by a fast, visible process. Feedback from teams to revise guardrails.

**Why it is needed.** Gates scale badly: the more teams there are, the longer the queue. Guardrails scale with automation, and they shift the architect’s role from approver to designer of the system within which teams decide.

<a id="sec_18_4_2"></a>

### 18.4.2 Policy as Code

**Definition.** Policy as code expresses governance rules in machine-readable form, stored in version control, tested and evaluated automatically by policy engines in pipelines, platforms and runtime environments, as described by Jimmy Ray in *Policy as Code*.

**Purpose.** It makes guardrails precise, testable, versioned and enforceable at scale.

**What it includes.** Policies for infrastructure definitions, container and workload configuration, cloud accounts and access. Policy repositories owned by platform and security teams, with architects contributing rules derived from standards. Modes such as advise, warn and enforce, used progressively. Exception mechanisms with expiry dates. Reporting of policy results to governance dashboards.

**Why it is needed.** Standards written only in documents are interpreted differently by every team and checked only in reviews. Policies as code apply the same rule everywhere, every time, and they make the cost of a standard visible to the people who must comply with it.

<a id="sec_18_4_3"></a>

### 18.4.3 Decision Records and Transparency

**Definition.** Transparent governance relies on architecture decision records published by teams and domains, visible across the enterprise, rather than on central approval.

**Purpose.** It allows decisions to be decentralized while keeping them visible, reviewable and learnable.

**What it includes.** A standard decision record format. Publication in the repository or harvested from team repositories (<a href="ch05-modelling-and-architecture-repository.md#sec-modelling-repository">Chapter 5</a>). A rule that decisions with cross-domain impact are recorded before they are implemented. Periodic review of decision records by domain architects to spot patterns and conflicts. The “advice process”, in which anyone may decide after seeking advice from those affected and from experts.

**Why it is needed.** Decentralized decisions without visibility create silent divergence. Visibility lets architects intervene where it matters and lets teams learn from each other, while keeping authority close to the work.

<a id="sec_18_4_4"></a>

### 18.4.4 Governance in Agile Frameworks

**Definition.** Agile frameworks such as SAFe define their own architecture roles and events, which EA governance must integrate with rather than duplicate.

**Purpose.** It embeds architecture governance into the planning and delivery events that teams already attend.

**What it includes.** Enterprise and solution architects participating in portfolio sync and planning events. Enabler epics and the architectural runway reviewed in the portfolio kanban (<a href="ch17-investment-portfolio-and-value-management.md#sec-investment-value">Chapter 17</a>). Architecture criteria in the definition of ready and done. Lean governance of epics through lean business cases. Guardrails stated as portfolio guardrails.

**Why it is needed.** A separate architecture governance calendar competes with agile events and loses. Integrating architecture into those events gives it influence at the moments decisions are actually made.

**Example.** The reference retailer converted 18 of its standards into policies evaluated in the landing zone and delivery pipelines, initially in warn mode and then in enforce mode after three months. Product teams in the commerce release trains recorded decisions in their repositories, which the repository harvested weekly; domain architects reviewed them fortnightly.

> [!WARNING]
>
> ### Common Pitfall
>
> Enforce mode on day one. A new policy engine blocks deployments across the enterprise on its first day, including urgent fixes, and the policies are switched off under pressure. Introduce policies in advise or warn mode, measure their effect, publish the exception process and enforce only when teams can comply.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to enforce a standard.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Review-based enforcement | Judgement needed; rule cannot be expressed precisely | Flexible; slow and inconsistent |
> | Policy as code in warn mode | New or contested standard | Visible without blocking; may be ignored |
> | Policy as code in enforce mode | Clear, stable, high-impact rule | Consistent and scalable; needs a fast exception path |

The *Software Architecture Handbook* describes architecture fitness functions inside a single system in [Section 23.1](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch23-evolving-architecture.md#sec-evolutionary-architecture).

<a id="sec-governance-integration"></a>

## 18.5 Integrating EA with IT Governance, Service Management and Portfolio Processes

EA governance does not stand alone. It sits within corporate and IT governance and interacts with portfolio management, service management, risk and security. Integration avoids duplicate controls and makes architecture part of how the enterprise already decides. <a href="#fig-18-5">Figure 18.5</a> shows EA governance and the adjacent governance processes.



<a id="fig-18-5"></a>

![EA governance and adjacent governance processes](../../assets/diagrams/rendered/ch18-integration.png)

*Figure 18.5: EA governance and adjacent governance processes*



<a id="sec_18_5_1"></a>

### 18.5.1 EA Governance Within IT Governance

**Definition.** IT governance is the system by which the current and future use of information technology is directed and controlled, as defined in <span data-source="iso-iec-38500">ISO/IEC 38500</span>. COBIT 2019 provides governance and management objectives, including APO03 (Managed Enterprise Architecture).

**Purpose.** Positioning EA governance within IT governance gives it a mandate from the governing body and a place in the enterprise’s control framework.

**What it includes.** The governing body’s direction on strategy, investment and risk, translated into architecture principles. EA governance processes mapped to COBIT objectives such as APO03, APO05 (Managed Portfolio) and BAI02 (Managed Requirements Definition). Reporting from EA governance to the technology committee and the board. Evaluation of EA governance in internal audit.

**Why it is needed.** EA governance that is not anchored in IT governance depends on individual sponsors and disappears when they leave. Anchoring it in a recognized framework gives it durability and makes it auditable.

<a id="sec_18_5_2"></a>

### 18.5.2 Integration with Portfolio and Investment Processes

**Definition.** Portfolio integration is the connection of EA governance to the processes that select, fund and monitor initiatives.

**Purpose.** It ensures that architecture influences investment before money is committed.

**What it includes.** The architecture section in business cases (<a href="ch17-investment-portfolio-and-value-management.md#sec-investment-value">Chapter 17</a>). Architecture criteria in portfolio scoring. Architecture input to stage gates and to the portfolio kanban. Shared initiative identifiers from brief to epic (<a href="ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-adjacent-frameworks">Chapter 4</a>). Reporting of architecture conformance and exceptions to the portfolio forum.

**Why it is needed.** Governance that intervenes after funding can only negotiate; governance that informs funding shapes the portfolio. The investment process is where architecture has most leverage.

<a id="sec_18_5_3"></a>

### 18.5.3 Integration with Service Management

**Definition.** Service management integration is the connection of EA governance to practices such as change enablement, release management, service configuration management and service level management, as described in ITIL.

**Purpose.** It ensures that architecture decisions carry through into operations and that operational information feeds back into architecture.

**What it includes.** Change enablement that checks for architecture conformance or exceptions on significant changes. The CMDB and the architecture repository reconciled through a shared application identifier (<a href="ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-adjacent-frameworks">Chapter 4</a>). Service design inputs for new services, including resilience and support models. Incident and problem data used in architecture reviews and portfolio decisions.

**Why it is needed.** Without integration, change advisory boards approve changes that violate architecture, and architects design solutions that operations cannot run. Sharing identifiers and checkpoints connects the two worlds at minimal cost.

<a id="sec_18_5_4"></a>

### 18.5.4 Integration with Risk, Security and Compliance

**Definition.** Risk integration is the alignment of architecture governance with enterprise risk management, security governance and compliance functions.

**Purpose.** It avoids parallel review processes and gives one coherent view of risk to the board.

**What it includes.** Joint reviews or shared checklists for architecture and security. Architecture exceptions logged as risks in the enterprise risk register when they exceed tolerance. The common control framework (<a href="ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">Chapter 15</a>) referenced in architecture standards. Resilience requirements for important business services included in review criteria.

AI governance is a further review that must join this integration rather than add a separate gate. The AI governance board owns AI policy, risk tiers and the AI management system (<a href="ch22-enterprise-ai-strategy-and-governance.md#sec-ai-governance">Section 22.3</a>); architecture reviews of solutions that use AI apply its tier controls as review criteria, and the AI inventory, the risk register and the architecture repository share identifiers. At the reference retailer, the AI governance board is chaired by the chief risk officer, and the enterprise architecture board refers AI questions to it.

**Why it is needed.** Teams that pass through separate architecture, security, risk and data reviews for the same change experience governance as four obstacles. Joint processes reduce burden and improve the quality of each review.

<a id="sec_18_5_5"></a>

### 18.5.5 Process Standards for Architecture Governance

**Definition.** <span data-source="iso-iec-ieee-42020">ISO/IEC/IEEE 42020</span> defines architecture processes, including architecture governance and architecture management, and <span data-source="iso-iec-ieee-42030">ISO/IEC/IEEE 42030</span> defines architecture evaluation.

**Purpose.** They provide a reference against which an enterprise can check the completeness of its governance processes.

**What it includes.** Governance processes that establish and maintain architecture objectives, policies and roles. Management processes that plan and monitor architecture work. Evaluation processes that assess architectures against stakeholder concerns. A mapping of the enterprise’s own processes to the standards, noting deliberate omissions.

**Why it is needed.** Standards help a practice check that nothing important is missing, especially the feedback loops that are easy to omit. They also give auditors and regulators a recognized reference.

**Example.** The reference retailer mapped its EA governance to COBIT APO03 and reported architecture measures to the technology committee each quarter. Change enablement checked the repository for an architecture conformance record or a valid exception on every major change, and architecture and security reviews used one combined checklist for tier 1 and tier 2 initiatives.

> [!WARNING]
>
> ### Common Pitfall
>
> Parallel governance. Architecture, security, data, risk and change each run their own review with their own forms and timelines. Teams spend weeks passing through all of them, and no forum sees the whole picture. Integrate the reviews, share identifiers and checklists, and give the team one route through governance.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to integrate architecture and security reviews.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Separate reviews | Distinct regulatory obligations require independence | Clear accountability; duplicated effort for teams |
> | Joint review with shared checklist | Most initiatives with moderate risk | One route for teams; requires joint ownership |
> | Embedded security architects in design authority | Mature, closely aligned functions | Fast integrated decisions; depends on people |

The *Solutions Architecture Handbook* describes exceptions and risk acceptance for solutions in [Section 4.5](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch04-architecture-governance.md#sec_4_5).

<a id="sec-governance-effectiveness"></a>

## 18.6 Governance Effectiveness

Governance is itself a system that must be designed, measured and improved. Its success is not the number of reviews held but the quality and speed of the decisions it produces and the direction in which it moves the estate. <a href="#fig-18-6">Figure 18.6</a> shows how governance is measured and improved.



<a id="fig-18-6"></a>

![Measuring and improving governance](../../assets/diagrams/rendered/ch18-effectiveness.png)

*Figure 18.6: Measuring and improving governance*



<a id="sec_18_6_1"></a>

### 18.6.1 Measuring Governance

**Definition.** Governance measures are indicators of how well governance processes work: their speed, coverage, outcomes and the satisfaction of the people who use them.

**Purpose.** They show whether governance adds value or merely adds delay.

**What it includes.** Lead time from request to decision per tier. Share of initiatives triaged and reviewed. Distribution of review outcomes. Number, age and resolution of exceptions. Share of standards checked automatically. Conformance trends in the estate, such as use of paved roads. Satisfaction of teams with governance. <a href="ch21-measuring-enterprise-architecture.md#sec-measuring-ea">Chapter 21</a> places these within the wider measurement of EA.

**Why it is needed.** Governance that is not measured tends to grow: each incident adds a check, and none is removed. Measures give the practice the evidence to remove what does not work.

<a id="sec_18_6_2"></a>

### 18.6.2 Signs of Healthy and Unhealthy Governance

**Definition.** Governance health indicators are qualitative signs that show whether governance is respected and useful or bypassed and resented.

**Purpose.** They complement measures with an understanding of behaviour.

**What it includes.** Healthy signs: teams ask for architecture advice early, exceptions are raised openly, decisions are recorded and reused, forums finish their agendas. Unhealthy signs: designs presented after build, rising unrecorded exceptions, forums that never reject anything, decisions re-opened repeatedly, shadow approvals by executives.

**Why it is needed.** Measures can be gamed; behaviour is harder to fake. Architects who watch for these signs can correct governance before it loses legitimacy.

<a id="sec_18_6_3"></a>

### 18.6.3 Reviewing and Adapting Governance

**Definition.** Governance review is a periodic assessment of governance structures, processes and automation, leading to changes in forums, tiers, checklists and policies.

**Purpose.** It keeps governance proportionate as the enterprise, its risks and its delivery model change.

**What it includes.** A yearly review using measures, health signs and feedback from teams, executives, audit and regulators. Retirement of checks that find nothing. Movement of stable standards from review to automation. Changes to tier criteria. Publication of the results and of the changes made.

**Why it is needed.** A governance model designed for project funding and a central team will not fit a federated, product-based enterprise. Regular adaptation prevents governance from fossilizing into the bureaucracy that teams learn to avoid.

<a id="sec_18_6_4"></a>

### 18.6.4 Governance Culture

**Definition.** Governance culture is the shared attitude of teams, architects and leaders towards architecture decisions: whether governance is seen as a service that helps or as control that hinders.

**Purpose.** It determines whether formal governance is followed in spirit or only in letter.

**What it includes.** Architects who explain the reasons behind standards and accept challenge. Leaders who respect governance outcomes and do not grant informal exceptions. Recognition for teams that improve shared capabilities. Openness about exceptions and mistakes. Fast, courteous service from governance forums.

**Why it is needed.** No governance model works against the culture. When teams believe that governance helps them, they bring problems early and comply willingly. When they believe it obstructs them, they find ways around any process. Culture is built by how governance behaves, not by what it says.

**Example.** The reference retailer’s yearly governance review removed nine checklist items that had not found a problem in a year, moved six standards from review to policy as code and tightened triage for initiatives touching important business services. Team satisfaction with governance rose from 2.9 to 4.0 out of 5 in two years, while open exceptions older than their remediation date fell by half.

> [!WARNING]
>
> ### Common Pitfall
>
> Measuring activity. The practice reports the number of reviews held and documents approved, which rise every year, while teams find governance slower and the estate grows more complex. Measure lead time, outcomes, conformance trends and satisfaction, and remove what does not improve them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to improve governance.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Yearly formal governance review | Stable organization; audit expectations | Thorough; slow to react |
> | Continuous improvement from measures | Mature measurement and dashboards | Responsive; needs reliable data |
> | Redesign after a trigger event | Merger, operating model change, regulatory finding | Addresses big shifts; disruptive |

The *Solutions Architecture Handbook* describes the governance lifecycle and its effectiveness for solutions in [Section 4.8](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch04-architecture-governance.md#sec_4_8).

<a id="sec-governance-worked-example"></a>

## 18.7 Worked Example — Redesigning Governance from Gate to Guardrails

*In practice:* Two years into the strategy, the reference retailer’s delivery teams complained that architecture governance was the slowest step between approval and start. At the same time, the acquisition and <span data-source="eu-directive-2022-2555">NIS2</span> continuity duties required stronger assurance for important business services. The chief architect was asked to redesign governance so that it was faster for routine change and stronger where risk was high.

**Context and constraints.** A single architecture review board met monthly and reviewed every initiative above a small cost threshold. Its average lead time was four weeks. The commerce division had moved to lean portfolio management with two release trains. The landing zone already supported policies, and the repository harvested decision records from team repositories. Internal audit had noted that review outcomes and conditions were not tracked.

**Step 1 — Decision rights.** Architects and leaders listed the decisions governance actually took and assigned each to a forum in a decision rights matrix with 14 decision types.

**Step 2 — Structures.** The monthly board became a quarterly enterprise architecture board for direction and significant exceptions, a weekly design authority for cross-domain decisions and tier 1 reviews, and four domain councils for domain decisions and tier 2 reviews.

**Step 3 — Tiering.** Triage criteria were defined around important business services, data sensitivity, new technology, domains affected and use of paved roads. Self-assessment checklists were written for tier 3.

**Step 4 — Automation.** Eighteen standards were converted to policies in the landing zone and pipelines, first in warn mode and then in enforce mode, with an exception path that answered within two working days.

**Step 5 — Integration.** Architecture and security adopted one combined checklist; change enablement checked for a conformance record or a valid exception on major changes; review outcomes and conditions were recorded in the repository with owners and dates.

**Alternatives considered.** Abolishing reviews entirely in favour of decision records was rejected because NIS2 continuity duties and the board’s impact tolerances required evidence of assurance for important services. Adding more reviewers to the existing board was rejected because it would have increased capacity without addressing the one-size-fits-all process.

**Failure scenario.** In the first month of enforce mode, a policy requiring approved regions blocked an urgent fix for the store edge platform, whose disaster recovery site was in a region added after the policy was written. The fix was delayed by three hours. The team added the region through the exception path, the policy was corrected, and the governance review introduced a rule that every enforced policy must have a named owner on call for exceptions during trading hours.

**Outcome.** After a year, average review lead time had fallen from four weeks to six working days, 58 percent of initiatives were handled by self-assessment and automated checks, and approval-to-start lead time fell from nine to six weeks. All tier 1 reviews of important-service initiatives had recorded conformance and conditions, which closed the audit finding.

<a id="tbl-18-2"></a>



Table 18.2: Reference retailer governance facts

| Fact | Value |
|:---|:---|
| Forums | EA board (quarterly), design authority (weekly), 4 domain councils |
| Decision rights matrix | 14 decision types |
| Initiatives triaged per year | ~120 |
| Review tiers | Tier 1 11%, tier 2 31%, tier 3 58% |
| Review lead time | 4 weeks → 6 working days |
| Approval-to-start lead time | 9 → 6 weeks |
| Standards as policy as code | 18 (warn, then enforce); 6 more moved after the first review |
| Exception path response | ≤ 2 working days |
| Formal architecture contracts | 12 strategic initiatives |
| Team satisfaction with governance | 2.9 → 4.0 out of 5 in two years |



> [!NOTE]
>
> ### Review Checklist — Enterprise Architecture Governance
>
> - A decision rights matrix states who decides each type of architecture decision.
> - Strategic, cross-domain and domain decisions have separate forums with clear mandates.
> - Forums record decisions in the repository and publish their agendas and outcomes.
> - Initiatives are triaged into review tiers by risk and scope.
> - Reviews take place where decisions are made, not only before go-live.
> - Review outcomes use a defined vocabulary, and conditions have owners and dates.
> - Checklists are short, specific and pruned when they stop finding problems.
> - Checkable standards are automated in pipelines, platforms and the repository.
> - Strategic and supplier-delivered initiatives have architecture contracts.
> - Procurement templates include architecture clauses, including exit and data portability.
> - Guardrails and paved roads replace gates for routine change by product teams.
> - Policies as code are introduced progressively and have a fast exception path.
> - Team decision records are visible and reviewed by domain architects.
> - EA governance is anchored in IT governance and mapped to COBIT and <span data-source="iso-iec-38500">ISO/IEC 38500</span>.
> - Architecture, security, risk and change processes share identifiers and checkpoints.
> - Governance is measured by lead time, outcomes, conformance and satisfaction, and is reviewed yearly.

<a id="sec_18_8"></a>

## 18.8 Chapter Review

<a id="sec_18_8_1"></a>

### 18.8.1 Key Takeaways

- Governance structures range from a single review board to a board, design authority and domain councils, or guardrails and decision records without standing forums.
- Compliance reviews are tiered by risk, with automated assurance and exception review for routine change.
- An architecture contract records what an initiative agreed to deliver, from a formal contract to an accepted architecture brief.
- In federated and agile settings, policy as code enforces standards, starting in warn mode before enforce mode.
- Architecture governance integrates with IT governance, service management, security and portfolio processes, and its effectiveness is measured and improved.

<a id="sec_18_8_2"></a>

### 18.8.2 Review Questions

1.  What are the trade-offs between a single review board and a structure of board, design authority and domain councils (<a href="#sec-governance-structures">Section 18.1</a>)?
2.  Why tier compliance reviews by risk, and what can continuous automated assurance replace (<a href="#sec-compliance-reviews">Section 18.2</a>)?
3.  When is an accepted architecture brief enough as an architecture contract (<a href="#sec-architecture-contracts">Section 18.3</a>)?
4.  Why does policy as code usually start in warn mode before enforce mode (<a href="#sec-federated-governance">Section 18.4</a>)?
5.  In the governance redesign, why was abolishing reviews entirely rejected, and what did the blocked store edge fix teach the team (<a href="#sec-governance-worked-example">Section 18.7</a>)?

<a id="sec_18_9"></a>

## 18.9 Further Reading

<!-- library:further-reading ch18 -->

- The Open Group. *The TOGAF Standard, 10th Edition: Fundamental Content*. The Open Group, 2025. Architecture governance, the architecture board, compliance and contracts.
- ISACA. *COBIT 2019 Framework: Governance and Management Objectives*. 2018. APO03 (Managed Enterprise Architecture) and the governance system.
- ISO/IEC 38500:2024. *Information Technology — Governance of IT for the Organization*.
- AXELOS. *ITIL 4: Foundation*, ITIL 4 edition. TSO, 2019. Change enablement and service configuration management.
- PeopleCert. *ITIL (Version 5)*. PeopleCert, 2026. The current edition of the service management guidance.
- The Open Group. *The IT4IT Standard*, version 3.0.1. The value streams connecting strategy, delivery and operations.
- ISO/IEC/IEEE 42020:2019, *Software, systems and enterprise — Architecture processes*. Architecture processes.
- ISO/IEC/IEEE 42030:2019, *Software, systems and enterprise — Architecture evaluation framework*. Architecture evaluation.
- Ray, J. *Policy as Code: Improving Cloud Native Security*. O’Reilly, 2024. Writing, testing and enforcing policies as code.
- Kotusev, S. *The Practice of Enterprise Architecture: A Modern Approach to Business and IT Alignment*. SK Publishing, 2nd edition, 2021. How architecture decisions are governed in practice.

<!-- /library -->

- *Solutions Architecture Handbook*, [Chapter 4](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch04-architecture-governance.md): governance, review and exceptions for solutions.
- This chapter in the security trilogy: *Security Architecture Handbook*, [Chapter 22, Security Governance, Compliance and Regulation](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation).
- Section 18.1 in the security trilogy: *Security Architecture Handbook*, [Section 2.4, Security Design Authority and Reviews](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch02-security-architecture-practice.md#sec-security-design-authority).
- Section 18.4 in the security trilogy: *Secure Software Delivery Handbook*, [Chapter 16, Infrastructure as Code Security](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch16-infrastructure-as-code-security.md#sec-iac-security) and [Chapter 17, Policy as Code and Guardrails](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch17-policy-as-code-and-guardrails.md#sec-policy-as-code).

---

← [17. Investment, Portfolio and Value Management](ch17-investment-portfolio-and-value-management.md) · [Contents](../../README.md) · [19. Enterprise Transformation and Modernization](ch19-enterprise-transformation-and-modernization.md) →
