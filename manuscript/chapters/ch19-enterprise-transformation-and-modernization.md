← [18. Enterprise Architecture Governance](ch18-enterprise-architecture-governance.md) · [Contents](../../README.md) · [20. Operating Model and Organization Design](ch20-operating-model-and-organization-design.md) →

<a id="sec-transformation-modernization"></a>

# 19. Enterprise Transformation and Modernization

Most enterprises are always changing, but some changes are large enough to alter how the whole enterprise works: a new operating model, the replacement of a core system that dozens of processes depend on, an acquisition or a divestiture. These transformations are where enterprise architecture is tested most severely. They need a clear target, a feasible path, a way to modernize a legacy estate without stopping the business and, above all, people who adopt new ways of working. This chapter explains how to structure transformation programmes, how to modernize at portfolio level rather than system by system, how to handle mergers, acquisitions and divestitures, how to manage change and adoption, and why transformations fail. It opens Part V. The modernization of a single solution or codebase is covered in the companion books.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The enterprise has launched, or is about to launch, a multi-year transformation.
> - A core legacy platform must be replaced while the business keeps running.
> - An acquisition, merger or divestiture is planned or under way.
> - New systems are delivered, but the business keeps working the old way.
> - A previous transformation failed, and the enterprise wants to understand why.

> [!TIP]
>
> ### Key Takeaway
>
> Anchor transformation in a small number of measurable outcomes, modernize the estate in slices behind stable interfaces rather than in one replacement, prepare an integration or separation architecture before the deal closes, invest as much in adoption as in technology and plan the switch-off of the old as carefully as the launch of the new.

<a id="sec-transformation-programmes"></a>

## 19.1 Transformation Programmes

A transformation programme coordinates many projects and products towards a fundamental change in how the enterprise operates. Enterprise architecture provides the target and the structural logic of the programme; programme management provides the governance and delivery discipline. <a href="#fig-19-1">Figure 19.1</a> traces the path from strategy to transformation benefits.



<a id="fig-19-1"></a>

![From strategy to transformation benefits](../../assets/diagrams/rendered/ch19-programme.png)

*Figure 19.1: From strategy to transformation benefits*



<a id="sec_19_1_1"></a>

### 19.1.1 What Makes a Transformation

**Definition.** An enterprise transformation is a planned, fundamental change in an enterprise’s business model, operating model, organization or core technology, affecting several capabilities and value streams at once.

**Purpose.** It moves the enterprise to a state that incremental improvement alone would not reach, such as a new channel model, a new core platform or a merged organization.

**What it includes.** A case for change grounded in strategy. A target expressed in capabilities, value streams, organization and technology. A programme that coordinates many initiatives. Significant changes to roles, processes and culture. Measures that show progress towards the outcomes.

**Why it is needed.** Distinguishing transformation from ordinary change matters because the risks and management approach differ. Transformations need executive sponsorship, programme structures and explicit change management; treating them as large projects is one of the most common reasons they fail.

<a id="sec_19_1_2"></a>

### 19.1.2 The Case for Change and the Transformation Vision

**Definition.** The case for change explains why the enterprise must transform, and the transformation vision describes what will be different when it has, in terms that employees, customers and investors can understand.

**Purpose.** It creates shared understanding and commitment before detailed planning begins.

**What it includes.** The drivers and their urgency (<a href="ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">Chapter 7</a>). The outcomes and how they will be measured. A short narrative of the future: how customers, employees and partners will experience the enterprise. The architecture vision, summarizing the target capabilities and platforms. The main risks of not changing.

**Why it is needed.** Transformations that start from a technology choice rather than from a case for change struggle to justify their disruption. A clear vision is also the reference against which the hundreds of later decisions in the programme are tested.

<a id="sec_19_1_3"></a>

### 19.1.3 Business Architecture as the Backbone

**Definition.** Business-architecture-led transformation uses capabilities, value streams and information concepts as the stable frame for planning and coordinating change, as described by William Ulrich and Neal McWhorter in *Business Architecture: The Art and Practice of Business Transformation*.

**Purpose.** It gives all workstreams a common language and prevents the programme from being organized around systems or departments that will themselves change.

**What it includes.** Capability-based scoping of workstreams (<a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">Chapter 8</a>). Value stream analysis to identify where change creates value (<a href="ch09-value-streams-processes-and-organization.md#sec-value-streams-processes-organization">Chapter 9</a>). Capability heat maps showing the transformation’s focus. Mapping of initiatives to capabilities to reveal overlaps and gaps. Business owners for each capability affected.

**Why it is needed.** Organizational structures and applications are what transformations change, so they make poor planning frames. Capabilities and value streams remain stable across the change and allow progress to be described in business terms.

<a id="sec_19_1_4"></a>

### 19.1.4 Programme Structure and Governance

**Definition.** The transformation programme structure defines the sponsor, programme board, design authority, workstreams, tranches and the relationship between the programme and the enterprise’s normal governance.

**Purpose.** It provides clear accountability and decision rights for a change that cuts across the organization.

**What it includes.** A senior responsible owner from the business. A programme board including business, technology, finance and people leaders. A programme design authority linked to the enterprise design authority (<a href="ch18-enterprise-architecture-governance.md#sec-ea-governance">Chapter 18</a>). Workstreams organized by capability or value stream. Tranches aligned with transition architectures (<a href="ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">Chapter 16</a>). Benefits management (<a href="ch17-investment-portfolio-and-value-management.md#sec-investment-value">Chapter 17</a>).

**Why it is needed.** Transformations that run outside normal governance build their own estate and leave it for others to integrate. Those that run entirely inside it are slowed by forums designed for ordinary change. The right structure gives the programme authority while keeping it connected to enterprise architecture.

<a id="sec_19_1_5"></a>

### 19.1.5 The Enterprise Architect in a Transformation

**Definition.** The enterprise architect’s role in a transformation is to own the target and the transition logic, to assure coherence across workstreams and to keep the transformation connected to the rest of the estate.

**Purpose.** It ensures that the programme delivers a coherent enterprise, not a collection of separately successful projects.

**What it includes.** Maintaining the target, transitions and dependency map. Chairing or advising the programme design authority. Tracing workstream decisions to principles and the target. Identifying conflicts with other initiatives in the portfolio. Preparing the architecture for the next tranche while the current one delivers.

**Why it is needed.** Workstreams optimize for their own scope and deadlines. Without an architect who sees the whole, integration problems are discovered at cutover, and the enterprise ends the transformation with new silos.

<a id="sec_19_1_6"></a>

### 19.1.6 Pacing and Momentum

**Definition.** Transformation pacing is the deliberate choice of the rhythm at which change is delivered: how often visible results appear, how long each tranche lasts and when the organization is given time to stabilize.

**Purpose.** It sustains support for a multi-year effort by showing progress regularly without exhausting the organization.

**What it includes.** Visible results in every quarter, even small ones, such as a retired application or a measurable improvement in one value stream. Tranche lengths of six to twelve months. Stabilization periods after major cutovers. Communication of progress against outcomes rather than activities. Explicit pauses around peak business periods.

**Why it is needed.** Long transformations lose sponsorship when nothing changes for a year, and lose people when change never stops. A rhythm of regular results and planned pauses keeps both executives and staff engaged.

**Example.** The reference retailer’s three-year strategy was run as a transformation with three outcome-based goals. The chief operating officer was the senior responsible owner, the chief architect chaired the programme design authority and workstreams were defined by value streams: fulfil order, acquire and engage customer, and replenish stock.

> [!WARNING]
>
> ### Common Pitfall
>
> The technology transformation. The enterprise announces a transformation that is, in practice, a platform replacement led by IT. Processes, roles and incentives stay the same, and the new platform is configured to reproduce the old way of working. Lead transformation from business outcomes, with a business owner, and treat technology as one of several workstreams.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to organize transformation workstreams.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | By capability or value stream | Business-led transformation | Business ownership; cross-functional coordination |
> | By system or platform | Core technology replacement | Clear technical scope; business change can be neglected |
> | By organizational unit | Restructuring or divisional change | Clear management lines; cross-unit value streams suffer |

<a id="sec-portfolio-modernization"></a>

## 19.2 Portfolio-Level Modernization

Modernization at enterprise level is not the rewrite of one system but the renewal of a portfolio: dozens of applications reaching end of support, a core platform tangled with everything around it and debt accumulated over decades. Enterprise architects decide what to modernize, in which order and with which approach. <a href="#fig-19-2">Figure 19.2</a> shows a legacy estate modernized in slices.



<a id="fig-19-2"></a>

![Modernizing a legacy estate in slices](../../assets/diagrams/rendered/ch19-modernization.png)

*Figure 19.2: Modernizing a legacy estate in slices*



<a id="sec_19_2_1"></a>

### 19.2.1 Modernization Drivers and Assessment

**Definition.** Modernization assessment evaluates each part of the legacy estate on business value, technical health, risk and cost, to decide where modernization is needed and why.

**Purpose.** It focuses modernization effort on the parts of the estate where the business case is strongest.

**What it includes.** Drivers such as end of support, inability to change at the required speed, skills scarcity, security and resilience risk, and cost. Assessment using the TIME model and application health measures (<a href="ch11-application-portfolio-management.md#sec-application-portfolio-management">Chapter 11</a>). Links to capabilities and their strategic importance. Total cost of ownership, including business-side costs (<a href="ch17-investment-portfolio-and-value-management.md#sec-investment-value">Chapter 17</a>).

**Why it is needed.** “Legacy” is not a reason to modernize. Some old systems are stable, cheap and fit for their use. Assessment separates systems that block the strategy from those that merely look old.

<a id="sec_19_2_2"></a>

### 19.2.2 Modernization Approaches

**Definition.** Modernization approaches are the options for renewing a legacy component, commonly summarized as retain, retire, rehost, replatform, refactor, rearchitect, rebuild and replace with a product.

**Purpose.** They provide a common vocabulary for choosing the right treatment for each part of the estate.

**What it includes.** Criteria for each approach: business differentiation, technical condition, cost and risk of change, and available products. The principle “buy for parity, build for differentiation” (<a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>). The fact that one large system may need different approaches for different slices. Links to cloud migration dispositions (<a href="ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy">Chapter 14</a>).

**Why it is needed.** Treating a whole legacy platform with one approach, usually a complete replacement, concentrates risk and cost. Choosing the approach slice by slice lets the enterprise buy commodity functions, build differentiating ones and retire what is no longer needed.

<a id="sec_19_2_3"></a>

### 19.2.3 Decomposing a Core Platform

**Definition.** Core platform decomposition is the division of a large legacy system, such as an ERP or a mainframe, into slices along capability boundaries that can be modernized separately.

**Purpose.** It turns an all-or-nothing replacement into a sequence of smaller, reversible steps.

**What it includes.** Mapping the platform’s functions to capabilities and information concepts (Chapters <a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">8</a> and 10). Identifying the platform’s consumers and interfaces (<a href="ch12-enterprise-integration-and-api-strategy.md#sec-enterprise-integration-api">Chapter 12</a>). Introducing stable APIs and events in front of the platform so that consumers no longer depend on it directly. Moving slices one at a time to their target, using coexistence and data synchronization (<a href="ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">Chapter 16</a>).

**Why it is needed.** Large core replacements are among the riskiest projects an enterprise undertakes. Decomposition behind stable interfaces, the enterprise-scale equivalent of the strangler fig pattern described by Sam Newman in *Monolith to Microservices*, allows the legacy platform to shrink gradually until it can be switched off.

<a id="sec_19_2_4"></a>

### 19.2.4 Sequencing Modernization

**Definition.** Modernization sequencing is the ordering of modernization work across the portfolio, balancing risk, value, dependencies and end-of-support deadlines.

**Purpose.** It produces a modernization roadmap that the enterprise can fund and deliver.

**What it includes.** Mandatory items driven by end of support or regulation. Enablers first: integration layers, data products and platforms that make later moves cheaper. Quick wins that build confidence and free budget, such as retiring redundant applications. Large replacements timed to avoid peak business periods and to align with contract renewals.

**Why it is needed.** Modernization programmes that start with the largest, hardest system risk spending their budget and credibility before delivering anything. Sequencing that starts with decoupling and quick wins creates momentum and reduces the risk of the large moves that follow.

<a id="sec_19_2_5"></a>

### 19.2.5 Modernizing Code at Scale

**Definition.** Large-scale code modernization is the coordinated change of many codebases, such as upgrading a framework, replacing a library or removing a deprecated pattern, across the enterprise.

**Purpose.** It keeps the internal quality of the estate from degrading as technologies age.

**What it includes.** Inventories of technologies and versions per application (<a href="ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards">Chapter 13</a>). Campaigns with clear scope, tools and deadlines, as described by Maude Lemaire in *Refactoring at Scale*. Automated refactoring where possible. Capacity reserved in team budgets. Tracking of progress across the portfolio.

AI coding assistants and agents change the economics of these campaigns. They can carry out repetitive migrations across many repositories, explain unfamiliar legacy code and draft characterization tests, but they reproduce the patterns they find and need the same guardrails as any other contributor: approved tools, architecture context, fitness functions in the pipelines and review by accountable people (Section 22.5.4).

**Why it is needed.** Individual teams rarely prioritize shared technical upgrades. Without coordination, the estate ends up with many versions of the same technology and a growing security and support risk. Enterprise-level campaigns, funded from the debt capacity reserve, make these upgrades routine.

**Example.** The reference retailer decomposed its legacy ERP into three slices. Order and stock functions, classified as differentiating, moved to custom-built order orchestration and the stock data product. Finance and procurement, classified as parity, moved to a SaaS ERP. Merchandise planning moved to a SaaS planning product. Consumers were moved behind the Orders, Stock Availability and finance APIs before any slice was migrated.

> [!WARNING]
>
> ### Common Pitfall
>
> The like-for-like replacement. A legacy system is replaced by a new one configured to reproduce every existing function and report, including those no one uses and those that exist only to work around old limitations. Assess each function’s value, simplify processes first and modernize only what the business still needs.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to modernize a core platform.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Single replacement programme | Platform is self-contained; strong product fit | Clear end state; concentrated risk and long benefit delay |
> | Decomposition behind stable interfaces | Platform has many consumers and mixed functions | Lower risk per step; long coexistence period |
> | Retain and wrap | Platform is stable and supported, with low change demand | Low cost now; dependency remains |

The *Solutions Architecture Handbook* describes modernization and migration for a single solution in [Section 18.1](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch18-architecture-evolution-and-economics.md#sec_18_1).

<a id="sec-mergers-acquisitions"></a>

## 19.3 Mergers, Acquisitions and Divestitures

Mergers, acquisitions and divestitures change the enterprise’s boundaries overnight. Their value depends on integration or separation that is fast, safe and well planned. Enterprise architects contribute from due diligence to the end state. <a href="#fig-19-3">Figure 19.3</a> shows the architecture across the life of a deal.



<a id="fig-19-3"></a>

![Architecture across the life of a deal](../../assets/diagrams/rendered/ch19-ma.png)

*Figure 19.3: Architecture across the life of a deal*



<a id="sec_19_3_1"></a>

### 19.3.1 Architecture in Due Diligence

**Definition.** Architecture due diligence is the assessment of a target company’s technology and architecture before a deal, to identify risks, costs and opportunities that affect its value.

**Purpose.** It informs the price, the deal terms and the integration plan.

**What it includes.** Inventories of applications, data, infrastructure, contracts and licences. Assessment of technical debt, security posture, resilience and compliance. Dependencies on the seller’s shared services. Key-person risks. Estimates of integration or separation costs and the timeline for synergies.

**Why it is needed.** Technology risks discovered after signature become costs that the buyer absorbs. Licences that cannot be transferred, unsupported platforms and weak security can change a deal’s value significantly. Architects who are involved early help negotiators price these risks.

<a id="sec_19_3_2"></a>

### 19.3.2 Day 1 Readiness

**Definition.** Day 1 readiness is the set of arrangements that must be in place when the deal closes so that both businesses can operate safely and legally.

**Purpose.** It protects business continuity, security and compliance at the moment of greatest uncertainty.

**What it includes.** Network connectivity and access between the businesses, with security controls. Identity and email arrangements. Financial reporting and consolidation. Communication tools for employees. Important business services and resilience obligations of both businesses mapped. A list of what will not change on Day 1.

**Why it is needed.** The pressure to show early synergies tempts enterprises to change too much on Day 1. Minimum, well-tested Day 1 changes reduce risk; integration can then proceed at a planned pace.

<a id="sec_19_3_3"></a>

### 19.3.3 Integration Strategies

**Definition.** An integration strategy defines how far and how quickly the acquired business will be combined with the acquirer, ranging from preservation as a separate unit to full absorption.

**Purpose.** It aligns the depth of integration with the deal’s rationale and the operating model.

**What it includes.** Options such as preserve (keep separate, share only reporting), symbiosis (combine selected capabilities), absorb (move fully to the acquirer’s platforms) and best-of-breed (choose the better platform for each capability). Capability-level decisions on which platform survives. Alignment with the operating model, for example coordination or unification (<a href="ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">Chapter 7</a>).

**Why it is needed.** Integration depth should follow the deal’s purpose. A deal justified by shared supply chain synergies needs deep integration of supply chain capabilities; a deal justified by brand and market access may need very little. Deciding explicitly avoids integrating what should stay separate and keeping separate what must be combined.

<a id="sec_19_3_4"></a>

### 19.3.4 Divestitures and Carve-Outs

**Definition.** A divestiture is the sale or spin-off of part of the enterprise, and a carve-out is the separation of its applications, data, infrastructure and contracts from the rest.

**Purpose.** It allows the divested business to operate independently while protecting the remaining enterprise.

**What it includes.** Identification of the applications, data and services used by the divested unit. Decisions to clone, transfer, rebuild or provide as a service. Data separation, including personal data and legal holds. Transition service agreements (TSAs) under which the seller continues to provide services for a defined period. Exit plans for each TSA.

Each separation option for an application or service trades speed against cost and dependence on the seller, as the table shows.

<a id="tbl-19-1"></a>



Table 19.1: Separation options for an application or service

| Option | What happens | Choose when | Main concern |
|:---|:---|:---|:---|
| Clone | A copy of the system and its relevant data goes to the divested unit | The unit needs the same system and licences allow copying | Separating data, including personal data |
| Transfer | The system, its contracts and often its team move with the unit | The system serves mainly the divested unit | Contracts and staff that move with it |
| Rebuild | The buyer or the unit implements a new system | Neither copy nor transfer is possible or desirable | Time and cost before separation |
| Provide as a service | The seller runs the service under a transition service agreement | Separation cannot be ready on Day 1 | An exit plan before the agreement ends |



**Why it is needed.** Carve-outs are often harder than integrations, because shared systems must be split and data entangled for years must be separated. Poorly planned TSAs extend for years and tie the remaining enterprise to the divested one.

<a id="sec_19_3_5"></a>

### 19.3.5 Synergies and the End State

**Definition.** The integration end state is the architecture of the combined enterprise after integration, and synergies are the cost savings and revenue gains that the deal expected from it.

**Purpose.** It connects integration work to the value case of the deal.

**What it includes.** A target architecture for the combined enterprise (<a href="ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">Chapter 16</a>). Synergy targets broken down by capability and initiative. Decommissioning plans for duplicate applications and infrastructure. Tracking of realized synergies through benefits management (<a href="ch17-investment-portfolio-and-value-management.md#sec-investment-value">Chapter 17</a>). Exceptions tied to tranches.

**Why it is needed.** Integration programmes that track tasks rather than synergies declare success when systems are connected but duplicates are still running. Linking every work package to the synergy it delivers keeps the focus on value.

<a id="sec_19_3_6"></a>

### 19.3.6 Cultural and Organizational Integration

**Definition.** Cultural integration is the alignment of ways of working, decision making, roles and values between the combined businesses, alongside the integration of systems and processes.

**Purpose.** It keeps the people who carry the acquired business’s knowledge and makes the combined operating model work in practice.

**What it includes.** Early identification of key people and of practices worth keeping. Joint teams for integration work rather than teams from the acquirer only. Clear, early decisions on roles and reporting lines. Translation of the acquired business’s architecture knowledge into the shared repository and conventions. Attention to differences in decision speed and risk appetite.

**Why it is needed.** Acquired businesses often lose their best people in the first year, taking with them knowledge that the integration plan depends on. Systems can be migrated on a schedule; trust and knowledge cannot. Architects who involve the acquired business’s architects in decisions gain both.

<a id="sec_19_3_7"></a>

### 19.3.7 The Integration Management Office

**Definition.** An integration management office is the temporary team that plans, coordinates and tracks the integration of an acquired business, from signing to the agreed end state.

**Purpose.** It gives one place where integration decisions, dependencies, synergy targets and risks are managed across functions, so that finance, people, operations and technology integration move together.

**What it includes.** An integration lead reporting to the deal sponsor. Functional workstreams for finance, people, commercial, operations and technology, each with leads from both organizations. An integration architecture lead who keeps the target state, the transition states and the exceptions consistent across workstreams. A synergy tracker that links each synergy to the work packages and switch-offs that deliver it. A decision log and a weekly cross-workstream dependency review. A closure plan that hands remaining work to normal governance when the end state is reached.

**Why it is needed.** Integrations fail at the seams between functions: a finance consolidation that assumes a single chart of accounts before the ERP is merged, or a commercial plan that moves customers before identity is unified. An office that sees all workstreams can sequence them against the architecture’s critical path. The enterprise architect’s contribution is the integrated target and transition views, the dependency analysis of <a href="ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">Chapter 16</a> and a view of which synergies depend on which technology changes, so that synergy forecasts are realistic.

**Example.** The reference retailer integrated the acquired competitor using a best-of-breed strategy: it absorbed commerce, finance and stores into its own platforms, but kept the acquired supplier collaboration portal. A year later, it sold the acquired business’s small wholesale unit, which it carved out under a transition service agreement of nine months covering order processing and finance, with a monthly review of the exit plan.

> [!WARNING]
>
> ### Common Pitfall
>
> The endless transition service agreement. A divestiture is signed with TSAs of six months, but the separated business has not built its own systems when they expire. The TSAs are extended repeatedly, and the seller’s architecture remains entangled with a business it no longer owns. Plan TSA exits in detail before signature and track them as work packages with owners.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose an integration strategy.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Preserve | Deal value is in brand or market access | Low integration cost; few synergies |
> | Absorb | Deal value is in scale and shared operations | Highest synergies; disruption to the acquired business |
> | Best-of-breed per capability | Both businesses have strengths | Retains the best; more complex decisions and migrations |

<a id="sec-change-adoption"></a>

## 19.4 Change Management and Adoption

Systems deliver no value until people use them as intended. Change management is the discipline that helps individuals and organizations move from the old way of working to the new one. Enterprise architects are not change managers, but their models and plans shape how much change people must absorb. <a href="#fig-19-4">Figure 19.4</a> shows the stages of individual change adoption and the store managers’ change load.



<a id="fig-19-4"></a>

![Stages of individual change adoption and the store managers’ change load](../../assets/diagrams/rendered/ch19-adoption.png)

*Figure 19.4: Stages of individual change adoption and the store managers’ change load*



<a id="sec_19_4_1"></a>

### 19.4.1 Organizational Change Management

**Definition.** Organizational change management is the structured approach to preparing, supporting and helping individuals, teams and organizations to make a change, using models such as John Kotter’s eight-step process for leading change and Prosci’s ADKAR model.

**Purpose.** It increases the likelihood that changes are adopted and that benefits are realized.

**What it includes.** Stakeholder and impact analysis. Sponsorship and leadership engagement. Communication plans. Training and support. Measurement of adoption. Reinforcement through incentives, performance measures and leadership behaviour. ADKAR’s stages: awareness, desire, knowledge, ability and reinforcement.

**Why it is needed.** Many transformations fail not because the technology does not work, but because people do not change how they work. Change management treats adoption as a planned outcome rather than as a consequence of go-live.

<a id="sec_19_4_2"></a>

### 19.4.2 Change Impact Analysis

**Definition.** Change impact analysis identifies which groups of people are affected by a change, how their work changes and how large the change is for each group.

**Purpose.** It sizes the change management effort and identifies where resistance or overload is likely.

**What it includes.** Role-by-role analysis of changes in processes, systems, information, skills and organization. Use of the repository’s links between capabilities, processes, organization units and applications (<a href="ch09-value-streams-processes-and-organization.md#sec-value-streams-processes-organization">Chapter 9</a>) to find affected groups. Heat maps of change load per group over time. Readiness assessments before each major cutover.

**Why it is needed.** Several initiatives may each make a reasonable change to the same group, and together overwhelm it. Store staff, for example, may receive a new point-of-sale, a new stock routine and a new workforce tool in the same quarter. The repository allows architects to see this cumulative load and adjust the roadmap.

<a id="sec_19_4_3"></a>

### 19.4.3 Designing for Adoption

**Definition.** Designing for adoption means shaping the architecture and the delivery plan so that the new way of working is easier to adopt, for example by simplifying processes, reducing the number of tools and delivering changes in increments that people can absorb.

**Purpose.** It reduces the change burden at its source instead of only managing its consequences.

**What it includes.** Process simplification before automation. Consistent user experience across applications. Elimination of duplicate data entry. Phased roll-outs with early adopters and champions. Feedback loops from users to product teams. Measures of usability and adoption built into products.

**Why it is needed.** Change management cannot compensate for an architecture that makes work harder. Architects who consider the user’s experience across the whole estate, not only within one application, remove friction that would otherwise need training and persuasion.

<a id="sec_19_4_4"></a>

### 19.4.4 Measuring Adoption

**Definition.** Adoption measurement tracks whether people are using new capabilities as intended, through behavioural and outcome indicators.

**Purpose.** It shows whether the change has taken hold and where support is needed.

**What it includes.** Usage indicators such as active users, transactions processed through the new channel and use of workarounds. Proficiency indicators such as error rates and time to complete tasks. Outcome indicators tied to benefits. Comparison across locations or teams to find those needing support.

**Why it is needed.** Go-live dates measure delivery, not adoption. Usage data often reveals that a new system is used for its minimum required functions while real work continues in spreadsheets. Measuring adoption exposes this and directs support where it is needed.

<a id="sec_19_4_5"></a>

### 19.4.5 Leadership and Sponsorship

**Definition.** Sponsorship is the active, visible support of senior leaders for a change, including decisions, resources and behaviour that show the change matters.

**Purpose.** It gives the change legitimacy and removes obstacles that teams cannot remove themselves.

**What it includes.** A sponsor who owns the outcomes, communicates the case for change and makes difficult decisions on trade-offs. A coalition of leaders across affected units. Leaders who use the new systems and processes themselves. Consistent incentives and measures.

**Why it is needed.** Research on change management consistently finds that active sponsorship is one of the strongest predictors of success. When sponsors delegate change to the programme team, the organization reads the change as optional.

<a id="sec_19_4_6"></a>

### 19.4.6 Communicating the Transformation

**Definition.** Transformation communication is the planned flow of information about why the enterprise is changing, what will change for each group and how progress is going, delivered through channels and voices each group trusts.

**Purpose.** It keeps the case for change alive over several years and lets people prepare for changes that affect them before they arrive.

**What it includes.** A small number of stable messages derived from the case for change and the vision. Audience-specific views of the roadmap that show what changes for stores, warehouses, finance or customer service, and when. Architecture views simplified for non-specialists, such as a before-and-after capability or journey view. Regular progress stories tied to outcomes, including setbacks. Feedback channels, such as champion networks and short surveys, whose results reach the programme board.

**Why it is needed.** People fill gaps in information with assumptions, usually pessimistic ones. Architects hold the clearest picture of what will change and in which order; turning that picture into views that each audience can understand is one of the most useful contributions the architecture function makes to adoption.

**Example.** The reference retailer’s change impact analysis showed that store managers would face five significant changes in the same half year: a new point-of-sale profile, ship-from-store picking, cycle counting, a workforce scheduling tool and new returns handling. The roadmap was adjusted to spread them over three quarters, and each change had store champions and adoption measures by region.

> [!WARNING]
>
> ### Common Pitfall
>
> Training as change management. The programme schedules a training session a week before go-live and calls it change management. People learn which buttons to press but not why their work is changing, and they return to old habits. Start with the case for change, involve affected groups early and reinforce new behaviour after go-live.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose a roll-out approach for a change affecting many sites.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Pilot then phased roll-out | Many similar sites; adoption risk is high | Learning before scale; longer total duration |
> | Big-bang roll-out with heavy support | Change is tightly coupled across sites | Short coexistence; large support peak |
> | Opt-in adoption with incentives | Change is beneficial but not mandatory | Willing adopters first; slow full adoption |

<a id="sec-transformation-failure"></a>

## 19.5 Why Transformations Fail

Studies and practitioner experience consistently report that a large share of transformations fall short of their goals. The reasons are rarely technical alone. Knowing the common patterns of failure helps architects design transformations that avoid them. <a href="#fig-19-5">Figure 19.5</a> shows the common causes of transformation failure.



<a id="fig-19-5"></a>

![Common causes of transformation failure](../../assets/diagrams/rendered/ch19-failure.png)

*Figure 19.5: Common causes of transformation failure*



<a id="sec_19_5_1"></a>

### 19.5.1 Unclear Outcomes and Drifting Scope

**Definition.** Outcome failure occurs when a transformation lacks measurable outcomes, so that scope grows, priorities shift and success cannot be judged.

**Purpose.** Recognizing it helps architects insist on outcomes before plans.

**What it includes.** Signs such as goals stated as activities (“implement the new platform”), workstreams that cannot explain how they contribute to outcomes and scope added without removing anything. Remedies: outcomes and measures from the motivation model (<a href="ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">Chapter 7</a>), traceability from work packages to outcomes, and portfolio rules that require scope changes to be traded off.

**Why it is needed.** Without outcomes, a transformation becomes a list of projects. It may deliver all of them and still leave the enterprise no better off.

<a id="sec_19_5_2"></a>

### 19.5.2 Too Much at Once

**Definition.** Overload failure occurs when a transformation attempts more change than the organization can absorb or deliver, in parallel, with the people available.

**Purpose.** Recognizing it helps architects shape roadmaps around capacity.

**What it includes.** Signs such as many workstreams starting together, shared experts allocated to several projects and change load concentrated on a few groups. Frederick Brooks’s observation in *The Mythical Man-Month*, that adding people to a late software project makes it later, applies equally to programmes: communication and coordination costs grow with size. Remedies: WIP limits (<a href="ch17-investment-portfolio-and-value-management.md#sec-investment-value">Chapter 17</a>), sequencing by dependencies (<a href="ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">Chapter 16</a>) and change load analysis.

**Why it is needed.** Starting everything at once creates the impression of momentum and the reality of delay. Programmes that limit parallel change usually finish earlier.

<a id="sec_19_5_3"></a>

### 19.5.3 Underestimated Data, Integration and Dependencies

**Definition.** Complexity failure occurs when the effort of data migration, integration and dependency management is underestimated, so that schedules and budgets break during delivery.

**Purpose.** Recognizing it helps architects bring the baseline’s hidden complexity into plans early.

**What it includes.** Signs such as business cases that cost the new platform but not the migration, no inventory of interfaces and consumers, and data quality assumed rather than measured. Remedies: a current baseline from the repository (<a href="ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">Chapter 16</a>), interface inventories (<a href="ch12-enterprise-integration-and-api-strategy.md#sec-enterprise-integration-api">Chapter 12</a>), data profiling before estimates and explicit migration work packages.

**Why it is needed.** The legacy estate holds knowledge that is rarely documented. Transformations that plan from the target alone discover it during cutover, at the highest cost.

<a id="sec_19_5_4"></a>

### 19.5.4 Neglected People and Culture

**Definition.** People failure occurs when a transformation changes systems and structures but not the skills, incentives and behaviours needed to use them.

**Purpose.** Recognizing it helps architects place adoption on the critical path.

**What it includes.** Signs such as low usage after go-live, persistent workarounds, resistance from middle management and loss of key people. Remedies: change management from the start (<a href="#sec-change-adoption">Section 19.4</a>), involvement of affected groups in design, incentives aligned with new ways of working and a skills plan for the new technologies.

**Why it is needed.** Technology can be delivered on time and still fail to create value if the organization does not change with it. This is the most common reason for benefits shortfalls.

<a id="sec_19_5_5"></a>

### 19.5.5 No Switch-Off

**Definition.** Switch-off failure occurs when the new arrangement is delivered but the old one is never fully retired, so that the enterprise pays for both and complexity increases.

**Purpose.** Recognizing it helps architects treat decommissioning as part of the transformation’s success.

**What it includes.** Signs such as old systems kept for a few users or reports, temporary bridges that become permanent and duplicated data maintained in both worlds. Remedies: decommissioning as work packages (<a href="ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">Chapter 16</a>), success measures that include switch-off, budgets that end the old system’s funding and governance that tracks overdue retirements.

**Why it is needed.** Transformations justified by simplification and cost reduction deliver neither if the old estate survives. Switch-off is where many of the promised benefits are realized.

<a id="sec_19_5_6"></a>

### 19.5.6 Learning from Failure

**Definition.** Transformation learning is the systematic review of completed, stopped or failed transformations to identify causes and to change how future transformations are designed and governed.

**Purpose.** It prevents the enterprise from repeating the same mistakes with each new programme.

**What it includes.** Independent post-implementation reviews, held without blame, that compare outcomes with the case for change. Analysis against known failure patterns, such as those in this section. Findings turned into changes in principles, business case templates, governance tiers and roadmap rules. A short record in the repository linked to the capabilities and applications involved. Sharing of findings with the leaders who will sponsor the next transformation.

**Why it is needed.** Enterprises often forget past failures when people move on, and new programmes start with the same optimism and the same blind spots. A recorded, accessible history of what went wrong, and of what was changed as a result, is one of the most valuable assets an architecture practice can maintain.

<a id="sec_19_5_7"></a>

### 19.5.7 Early Warning Indicators and Recovery

**Definition.** Early warning indicators are measures and signals that show a transformation drifting towards failure while there is still time to act; recovery is the structured response when they do.

**Purpose.** It turns the failure patterns described in this section into something a programme board can monitor every month, rather than discover in a post-implementation review.

**What it includes.** Leading indicators for each failure pattern: outcome measures that have not moved after two tranches; work in progress rising while completions fall; data migration rehearsals with rising rather than falling reconciliation breaks; bridges added faster than they are removed; adoption below plan after go-live; sponsor attendance falling at steering meetings. Thresholds agreed in advance, so that a breach triggers a review rather than a debate. A recovery playbook: an independent review within weeks, a deliberate reduction of scope to the outcomes that still matter, a reset of the plan around the critical path and, where needed, a change of leadership or delivery partner.

**Why it is needed.** Troubled programmes rarely lack data; they lack agreement that the data means trouble. Indicators with pre-agreed thresholds remove the argument about whether the programme is in difficulty and move the discussion to what to do. Architects are well placed to own several of the indicators, such as bridge counts, interface counts and switch-off progress, because they come from the architecture repository rather than from status reports.

**Example.** The reference retailer’s post-implementation review of an earlier, failed loyalty programme replacement found four of these patterns: the goal was “replace the loyalty platform” rather than an outcome, the migration of points balances was not estimated, store staff were trained a week before launch and the old platform ran for two years after go-live. The review’s findings shaped the design of the current transformation.

> [!WARNING]
>
> ### Common Pitfall
>
> Watermelon reporting. Programme status reports stay green on the outside while delivery teams know the plan is unachievable. By the time the status turns red, options are limited. Report against outcomes and leading indicators, reward early disclosure of problems and let architects report independently on architectural risk.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to respond when a transformation is off track.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Re-plan within the same scope | Delay caused by estimates, not by direction | Keeps the vision; credibility depends on the new plan |
> | Reduce scope to the most valuable outcomes | Capacity or funding is the constraint | Delivers value sooner; some goals deferred |
> | Stop or redirect | Case for change has changed or is invalid | Saves further cost; acknowledges sunk cost |

The *Software Architecture Handbook* describes large-scale change and deprecation inside a codebase in [Section 23.5](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch23-evolving-architecture.md#sec-large-scale-change).

<a id="sec-transformation-worked-example"></a>

## 19.6 Worked Example — Retiring the Legacy ERP

*In practice:* The reference retailer’s legacy ERP was due to reach end of support within four years. It had 96 interfaces, kept the primary data centre open and about 35 percent of its total cost sat outside the IT budget. The board approved its retirement as part of the transformation, with the chief architect responsible for the modernization architecture and the chief financial officer as sponsor.

**Context and constraints.** The ERP supported order, stock, finance, procurement and merchandise planning functions. Order orchestration, with the stock view it depends on, was a differentiating capability; finance and procurement were parity. The data centre exit (<a href="ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy">Chapter 14</a>) depended on the ERP’s retirement. No cutover could take place in peak trading or at financial year-end. The finance team had been through a failed ERP upgrade six years earlier.

**Step 1 — Assessment and decomposition.** Architects mapped the ERP’s functions to capabilities and found three natural slices: order and stock, finance and procurement, and merchandise planning. Each slice was assessed separately.

**Step 2 — Dispositions.** Order and stock moved to custom-built order orchestration and the stock data product (build); finance and procurement moved to a SaaS ERP (buy); merchandise planning moved to a SaaS planning product (buy). About 40 percent of the old ERP’s custom reports were retired after usage analysis.

**Step 3 — Decoupling.** The Orders, Stock Availability and finance APIs were placed in front of the ERP, and consumers were moved to them. Direct interfaces to the ERP fell from 96 to 11 before any slice was migrated.

**Step 4 — Sequencing.** Order and stock went first, because their APIs and data products already existed. Merchandise planning followed. Finance and procurement went last, planned to cut over at the start of a financial quarter after two parallel month-end closes.

**Step 5 — Adoption.** Finance users helped design the new close process; champions in each finance team supported colleagues; adoption was measured by the share of journals posted without manual adjustment.

**Step 6 — Switch-off.** The ERP was switched off after the last slice, its data archived to a read-only store for legal retention, its licences ended and its servers removed in the data centre exit’s final wave.

**Data migration and reconciliation.** Each slice migrated only the data the new system needed to operate: open orders and current stock positions for the first slice, open balances, open purchase orders and two years of supplier history for finance and procurement, and the current and next season’s plans for merchandise planning. Older history went to the read-only archive. Every migration was rehearsed at least three times against production-sized copies, and each rehearsal produced a reconciliation report of record counts, control totals and sampled records signed by the business data owner. The finance slice was not allowed to cut over until two consecutive rehearsals had no unexplained breaks.

**Decision trace.** The programme design authority recorded 23 architecture decisions for the ERP retirement. Three needed escalation to the enterprise architecture board: building order and stock rather than buying them, accepting a temporary nightly batch between the new finance system and the remaining ERP slice for six months, and retiring custom reports without replacement when usage analysis showed that fewer than five people had opened them in a year. Each decision linked to the principles it applied and to the work packages it affected, so that when the tax location issue appeared the team could see which decisions and interfaces were involved.

**Costs and benefits.** The business case counted the ERP’s full cost, including the share outside the IT budget, such as finance staff time spent on manual reconciliations and the cost of custom report maintenance in business units. Benefits were tracked by the finance sponsor against the benefits map: licence and support savings started when each slice was switched off, data centre savings when the final wave completed, and the close-time reduction after the second quarter on the new finance system. The architecture team reported progress on the bridge register and the interface count every month, because those were the leading indicators that the switch-off, and the benefits that depended on it, would happen.

**Alternatives considered.** A single replacement with a new, full-scope ERP was rejected because it would have placed differentiating order and stock functions in a product configured for parity, and because it concentrated all risk in one cutover. Retaining the ERP on extended support was rejected because it kept the data centre open and extended support costs rose each year.

**Failure scenario.** The first parallel month-end close found that tax postings for click-and-collect orders differed between the old and new systems, because the old ERP derived the tax location from the store, while the new mapping used the customer’s address. The cutover moved by one month, to the second month of the quarter, the mapping was corrected with the tax team, and a second parallel close matched before go-live.

**Outcome.** The ERP was switched off 34 months after the start, within its end-of-support date. The primary data centre exit could complete on schedule, and finance month-end close time fell from eight to five working days.

<a id="tbl-19-2"></a>



Table 19.2: Reference retailer transformation and modernization facts

| Fact | Value |
|:---|:---|
| ERP slices | 3: order and stock (build), finance and procurement (SaaS ERP), merchandise planning (SaaS) |
| Direct ERP interfaces | 96 → 11 before migration → 0 at switch-off |
| Custom reports retired | ~40% after usage analysis |
| Sequence | Order and stock → merchandise planning → finance and procurement |
| Parallel month-end closes | 2 (first failed on click-and-collect tax location) |
| ERP switch-off | Month 34, within end of support |
| Month-end close | 8 → 5 working days |
| Divested wholesale unit TSA | 9 months (order processing and finance) |
| Store manager changes in one half year | 5, spread over 3 quarters |
| Migration rehearsals | ≥3 per slice; finance needed 2 consecutive clean rehearsals |
| Architecture decisions for ERP retirement | 23, of which 3 escalated to the EA board |



> [!NOTE]
>
> ### Review Checklist — Enterprise Transformation and Modernization
>
> - The transformation has a case for change, a vision and measurable outcomes.
> - Workstreams are organized around capabilities or value streams with business owners.
> - The programme design authority is connected to enterprise architecture governance.
> - Modernization targets are chosen by business value, technical health, risk and cost.
> - Core platforms are decomposed into slices, each with its own disposition.
> - Consumers are moved behind stable interfaces before legacy slices are migrated.
> - Modernization starts with enablers and quick wins, not with the largest system.
> - Code-level upgrades across the estate are run as funded campaigns.
> - Architecture due diligence informs deal price, terms and integration plans.
> - Day 1 changes are minimal, tested and protect important business services.
> - Integration depth follows the deal’s rationale, capability by capability.
> - Divestitures have detailed TSA exit plans before signature.
> - Change impact analysis shows cumulative change load per group.
> - Adoption is designed into the architecture and measured after go-live.
> - Sponsors are active and visible throughout the transformation.
> - Switch-off of the old arrangement is part of the definition of success.
> - Data migrations are rehearsed and reconciled, with sign-off by the business data owner.
> - Early warning indicators with agreed thresholds are reviewed by the programme board.
> - Integrations have an office that links synergies to the technology changes that deliver them.

*Developed as a case:* [Retiring the ERP and leaving the data centre](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/erp-datacentre-exit/index.html).

<a id="sec_19_7"></a>

## 19.7 Chapter Review

<a id="sec_19_7_1"></a>

### 19.7.1 Key Takeaways

- A transformation programme is organized by capability or value stream so that each workstream delivers an outcome, not a system.
- A core platform is modernized by decomposition behind stable interfaces or by retaining and wrapping it; a single replacement programme concentrates all the risk.
- Mergers, acquisitions and divestitures need an integration strategy per capability: preserve, absorb or best of breed.
- Change management decides adoption: a pilot followed by a phased roll-out lets the organization learn before scaling.
- Transformations fail in recognizable ways; when one is off track, re-plan, reduce scope to the most valuable outcomes, or stop.

<a id="sec_19_7_2"></a>

### 19.7.2 Review Questions

1.  How should transformation workstreams be organized, and why by capability or value stream (<a href="#sec-transformation-programmes">Section 19.1</a>)?
2.  What are the options for modernizing a core platform, and why is a single replacement programme the riskiest (<a href="#sec-portfolio-modernization">Section 19.2</a>)?
3.  How do the preserve, absorb and best-of-breed strategies differ for an acquisition (<a href="#sec-mergers-acquisitions">Section 19.3</a>)?
4.  What are the options when a transformation is off track, and how do you choose between them (<a href="#sec-transformation-failure">Section 19.5</a>)?
5.  In the ERP retirement example, why was a full-scope ERP replacement rejected, and what did the first parallel month-end close find (<a href="#sec-transformation-worked-example">Section 19.6</a>)?

<a id="sec_19_8"></a>

## 19.8 Further Reading

<!-- library:further-reading ch19 -->

- Ulrich, W. and McWhorter, N. *Business Architecture: The Art and Practice of Business Transformation*. Meghan-Kiffer Press, 2010. Capability-based transformation planning.
- Newman, S. *Monolith to Microservices*. O’Reilly Media, 2019. Incremental decomposition patterns.
- Lemaire, M. *Refactoring at Scale*. O’Reilly, 2021. Planning and running large code changes.
- Brooks, F. P., Jr. *The Mythical Man-Month: Essays on Software Engineering*. Addison-Wesley, 1975. Coordination costs and the limits of adding people.
- Briggs, B. and Kassner, E. *Enterprise Cloud Strategy*, 2nd edition. Microsoft Press, 2017. Modernization as part of a cloud strategy.
- Kotter, J. P. *Leading Change*. Harvard Business School Press, 1996. The eight-step process for leading organizational change.
- Hiatt, J. *ADKAR: A Model for Change in Business, Government and Our Community*. Prosci, 2006. Awareness, desire, knowledge, ability and reinforcement in individual change.
- AXELOS. *Managing Successful Programmes*, 5th ed. TSO, 2020. Transformation programmes and tranches.
- Tune, N. and Perrin, J.-G. *Architecture Modernization: Socio-Technical Alignment of Software, Strategy, and Structure*. Manning, 2024. Aligning modernization with strategy, domains and teams.

<!-- /library -->

- *Solutions Architecture Handbook*, [Chapter 18](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch18-architecture-evolution-and-economics.md): modernizing a legacy ERP order capability as a solution.
- *Software Architecture Handbook*, [Chapter 23](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch23-evolving-architecture.md): evolving and refactoring a single system.

---

← [18. Enterprise Architecture Governance](ch18-enterprise-architecture-governance.md) · [Contents](../../README.md) · [20. Operating Model and Organization Design](ch20-operating-model-and-organization-design.md) →
