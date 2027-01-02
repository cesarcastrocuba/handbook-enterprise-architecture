← [15. Enterprise Security Architecture and Risk](ch15-enterprise-security-architecture-and-risk.md) · [Contents](../../README.md) · [17. Investment, Portfolio and Value Management](ch17-investment-portfolio-and-value-management.md) →

<a id="sec-roadmaps-transitions"></a>

# 16. Gap Analysis, Roadmaps and Transition Architectures

A target architecture is only useful if the enterprise can get there. Between the current estate and the desired one lie hundreds of changes, each competing for money, people and attention, and each depending on others. This chapter explains how enterprise architects turn a target into an executable path: describing baseline and target architectures at the right level, analysing the gaps between them, grouping changes into work packages with explicit dependencies, defining transition architectures that deliver value on the way, communicating roadmaps to different audiences and planning migrations that can be cut over and rolled back safely. It opens Part IV, which moves from describing the enterprise to changing it. The roadmap of a single solution is covered in the companion books.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A target architecture has been approved, but nobody can say what will change in the next six months.
> - Roadmaps are lists of projects with no link to the capabilities or applications they change.
> - Programmes stall because of dependencies that were never made visible.
> - Executives, portfolio managers and delivery teams each ask for a different kind of roadmap.
> - A migration or an acquisition must keep the business running throughout the change.

> [!TIP]
>
> ### Key Takeaway
>
> Describe the baseline and the target only as deeply as decisions need, derive change from explicit gaps, group gaps into work packages whose dependencies are visible, plan a few stable transition architectures that each deliver value, publish one roadmap with several views, and plan every migration as coexistence, cutover, rollback and decommissioning, not just as a go-live date.

<a id="sec-baseline-target"></a>

## 16.1 Baseline and Target Architectures

Every plan for change starts from two descriptions: where the enterprise is and where it intends to be. The quality of the roadmap depends on how well these descriptions are scoped, how current they are and how clearly the target follows from strategy. <a href="#fig-16-1">Figure 16.1</a> shows the baseline, target and long-range vision.



<a id="fig-16-1"></a>

![Baseline, target and long-range vision](../../assets/diagrams/rendered/ch16-baseline-target.png)

*Figure 16.1: Baseline, target and long-range vision*



<a id="sec_16_1_1"></a>

### 16.1.1 Baseline Architecture

**Definition.** The baseline architecture is the description of the current state of the enterprise, or of the segment in scope, in terms of the building blocks that the change will affect: capabilities, value streams, information, applications, interfaces and technology.

**Purpose.** It establishes the starting point against which gaps, costs and risks are measured, and it reveals constraints, such as ageing platforms or tangled interfaces, that shape what is feasible.

**What it includes.** Views drawn from the architecture repository rather than produced afresh: the capability map with heat maps, the application portfolio with dispositions, the interface landscape, the hosting portfolio and known technical debt. A statement of the date and sources of each view, and of known gaps in the data.

**Why it is needed.** Plans built without a baseline underestimate the work, because they ignore the interfaces, data and users that the current systems carry. Teams that start from a blank target usually discover the baseline later, during delivery, when it is most expensive. A repository that is kept current (<a href="ch05-modelling-and-architecture-repository.md#sec-modelling-repository">Chapter 5</a>) turns the baseline from a project in itself into a query.

<a id="sec_16_1_2"></a>

### 16.1.2 Target Architecture

**Definition.** The target architecture describes the desired future state of the enterprise or segment at a defined horizon, typically two to five years, in enough detail to guide investment and design decisions.

**Purpose.** It translates strategy, goals and principles into concrete architectural choices: which capabilities will be improved, which applications will be kept or replaced, how information will flow and which platforms will be used.

**What it includes.** The same views as the baseline, so that the two can be compared. The outcomes and measures that the target is expected to achieve (<a href="ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">Chapter 7</a>). The principles and standards that the target applies (<a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>). The main decisions taken and the options rejected, recorded in the decision log.

**Why it is needed.** Without a target, each initiative optimizes locally and the estate drifts. A target expressed in the same notation as the baseline makes the change measurable: the enterprise can see how many applications, interfaces or platforms will disappear, and what each change contributes to the outcomes.

<a id="sec_16_1_3"></a>

### 16.1.3 Horizons and Levels of Detail

**Definition.** Horizons are the planning periods for which architectures are described, and levels of detail are the depths at which each horizon is modelled: strategic, segment and capability, as introduced with the tailored ADM in <a href="ch03-enterprise-architecture-frameworks.md#sec-enterprise-architecture-frameworks">Chapter 3</a>.

**Purpose.** They keep architectural effort proportional to the certainty of the future: detailed where decisions are imminent, coarse where the future is still open.

**What it includes.** A long-range vision, usually five years or more, described at capability level only. A target at the strategic horizon, usually three years, with applications and platforms named. Segment targets for the next twelve to eighteen months with interfaces and data. Capability-level designs for initiatives about to start, handed over to solution architects.

**Why it is needed.** A fully detailed five-year target is out of date before it is approved. A target with no detail cannot guide investment. Matching detail to horizon lets the practice maintain its models with a small team and revise the far horizon without throwing away work.

<a id="sec_16_1_4"></a>

### 16.1.4 Keeping Baseline and Target Current

**Definition.** Currency is the degree to which the baseline reflects the estate as it is today and the target reflects the strategy as it is today.

**Purpose.** It ensures that gap analysis and roadmaps are based on facts rather than on the state of the enterprise when the last architecture project ended.

**What it includes.** Automated harvesting of the baseline from configuration, deployment and cost data. Ownership of each element by a named business or technical owner who reviews it on a fixed cycle. Review of the target at each strategy cycle and after major events such as acquisitions. A version history so that roadmaps can be traced to the target they were derived from.

**Why it is needed.** Stale models are the main reason why roadmaps lose credibility. When a portfolio manager finds that a “target” application was decommissioned last year, every other statement in the roadmap is doubted. Currency is not a documentation task; it is the condition for being trusted in investment decisions.

<a id="sec_16_1_5"></a>

### 16.1.5 Target-Free and Outcome-Led Planning

**Definition.** Outcome-led planning is an approach in which the enterprise defines measurable outcomes and a small number of architectural direction statements, and lets the detailed target emerge through iterative change, rather than designing a complete target first.

**Purpose.** It suits domains where the future is uncertain, where product teams own their architecture and where a detailed target would constrain learning.

**What it includes.** Outcomes and measures, guardrails and paved roads, a short list of non-negotiable target decisions, such as one system of record per business object, and regular reviews of the emerging architecture against them. Kotusev’s research on enterprise architecture practice describes this pattern as the use of “outlines” and “landscapes” rather than detailed target models.

**Why it is needed.** Not every domain needs a target diagram. Differentiating domains that change quickly often gain more from guardrails and measured outcomes than from a picture of the future. The enterprise architect decides, domain by domain, how much target design is worth producing.

**Example.** The reference retailer kept a three-year strategic target at application level, reviewed yearly, and segment targets for commerce, merchandising and supply chain reviewed twice a year. For customer insight, a differentiating capability with fast-changing analytics needs, it chose outcome-led planning: three direction statements and the data product guardrails replaced a detailed application target.

> [!WARNING]
>
> ### Common Pitfall
>
> The perfect target. The architecture team spends a year modelling a detailed five-year target while the business changes underneath it. By the time it is approved, the strategy has moved and delivery teams have already made the decisions it was meant to guide. Model the target only to the depth that the next investment decisions require.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how much target architecture to design.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Detailed target at application and interface level | Large, costly, hard-to-reverse change such as an ERP replacement | Precise planning; expensive to maintain |
> | Strategic target with segment detail on demand | Most domains in a mid-size enterprise | Proportionate effort; requires repository discipline |
> | Outcome-led direction with guardrails | Differentiating, fast-changing domains | Supports learning; weaker visibility of end state |

The *Solutions Architecture Handbook* describes the as-is and to-be views of a single solution in [Section 18.3](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch18-architecture-evolution-and-economics.md#sec_18_3).

<a id="sec-gap-analysis"></a>

## 16.2 Gap Analysis

Gap analysis compares the baseline with the target and lists what must be added, changed or removed. It is the bridge between architecture description and planning, and it is the step most often skipped when roadmaps are drawn directly from a list of projects. <a href="#fig-16-2">Figure 16.2</a> traces the path from baseline and target to a consolidated gap list.



<a id="fig-16-2"></a>

![From baseline and target to a consolidated gap list](../../assets/diagrams/rendered/ch16-gap.png)

*Figure 16.2: From baseline and target to a consolidated gap list*



<a id="sec_16_2_1"></a>

### 16.2.1 The Gap Matrix

**Definition.** A gap matrix is a table with the building blocks of the baseline in rows and those of the target in columns, in which each cell records whether a building block is kept, changed, replaced, added or removed. It is the technique described in Phases B to D of the <span data-source="togaf-10-fundamental-content">TOGAF</span> ADM.

**Purpose.** It makes every difference between baseline and target explicit, including the ones that are easy to forget, such as building blocks that are intentionally removed or new ones with no predecessor.

**What it includes.** One matrix per layer or domain. Rows for baseline building blocks plus a row for “new”; columns for target building blocks plus a column for “eliminated”. Each gap annotated with its type, the capability affected, the owner and a first estimate of size.

**Why it is needed.** Without a systematic comparison, gaps are found by intuition and some are missed. Eliminated building blocks are the classic omission: the target shows the new system, but nobody plans the retirement of the old one, so the enterprise pays for both.

<a id="sec_16_2_2"></a>

### 16.2.2 Gaps Across Layers

**Definition.** Cross-layer gap analysis traces how a gap in one layer creates gaps in others: a new capability needs processes, information, applications and technology, and the retirement of an application removes interfaces and data stores.

**Purpose.** It ensures that the full extent of each change is visible before it is planned and funded.

**What it includes.** Business gaps, such as new capabilities, changed processes or new roles. Data gaps, such as new information concepts, migrations or changes of system of record. Application gaps, such as new, replaced or retired applications and interfaces. Technology gaps, such as new platforms, upgrades and hosting moves. Organizational gaps, such as skills, team changes and new governance forums.

**Why it is needed.** Business cases often count the cost of a new application and ignore the processes, training, data migration and interface work that it brings. Tracing gaps across layers produces honest estimates and exposes the organizational change that technology alone cannot deliver.

<a id="sec_16_2_3"></a>

### 16.2.3 Capability-Based Gap Analysis

**Definition.** Capability-based gap analysis uses the capability map as the common frame for gaps: each capability’s current and target maturity, application support and cost are compared, and gaps are grouped by capability.

**Purpose.** It expresses gaps in business language and links them to the strategic priorities attached to each capability.

**What it includes.** Heat maps of maturity gaps (<a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">Chapter 8</a>), application redundancy and disposition per capability (<a href="ch11-application-portfolio-management.md#sec-application-portfolio-management">Chapter 11</a>), and the outcomes that depend on each capability (<a href="ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">Chapter 7</a>). A short narrative per capability explaining what must change and why.

**Why it is needed.** Executives and business owners can rarely engage with a list of interface changes, but they can decide whether “order orchestration from maturity 1 to 3” is worth the investment. Grouping gaps by capability also reveals where several initiatives are trying to change the same capability without coordination.

<a id="sec_16_2_4"></a>

### 16.2.4 Consolidating and Prioritizing Gaps

**Definition.** Gap consolidation merges the gaps found in different matrices, removes duplicates and assigns each consolidated gap a priority based on value, risk and dependency.

**Purpose.** It turns a long list of differences into a manageable set of candidate changes.

**What it includes.** A consolidated gap list with identifiers, descriptions, type, affected capabilities, owners, priorities and dependencies. A rationale for priority, such as contribution to an outcome, regulatory deadline, end of support or risk reduction. Gaps explicitly marked as deferred or accepted.

**Why it is needed.** Not every gap is worth closing. Some are accepted because the cost exceeds the value; others wait for a later horizon. Making these choices explicit avoids the common situation in which every gap is implicitly a commitment and the roadmap becomes unaffordable.

<a id="sec_16_2_5"></a>

### 16.2.5 Gap Analysis in Agile and Federated Settings

**Definition.** Lightweight gap analysis is the practice of identifying gaps continuously, close to the teams that will close them, using the repository and shared conventions rather than a central analysis phase.

**Purpose.** It keeps gap analysis useful when change is delivered by many product teams and when the target evolves every few months.

**What it includes.** Gaps recorded as items in the repository linked to capabilities and applications, and visible to portfolio and product owners. A small set of mandatory attributes per gap. Domain architects who maintain gaps for their domains and review them at each planning cycle. Gaps flowing into the portfolio backlog as candidate epics with the shared initiative identifier (<a href="ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-adjacent-frameworks">Chapter 4</a>).

**Why it is needed.** A large, periodic gap analysis is out of date by the time teams use it. Continuous gap management keeps the link between architecture and backlog alive and lets portfolio processes see the architectural consequences of what they fund.

**Example.** The reference retailer’s gap analysis for the order management segment compared the baseline of four order capture applications with a target of two. The matrix showed not only the two applications to eliminate, but also 18 interfaces to retire, a change of system of record for returns and training for the call centre, which would use the checkout’s assisted mode. The consolidated gap list for the segment held 22 gaps, of which 4 were deferred to the next horizon.

> [!WARNING]
>
> ### Common Pitfall
>
> Gaps without eliminations. The gap analysis lists everything to build and nothing to remove. The roadmap delivers the new platforms, but the old ones remain because no one planned their retirement or funded the migration of their last users. Make every elimination a gap with an owner and a date.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to run gap analysis.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Formal gap matrices per layer | Large transformation or acquisition | Complete and auditable; time-consuming |
> | Capability-based gap analysis | Executive prioritization is the goal | Business-friendly; can hide technical detail |
> | Continuous gaps in the repository | Federated practice with product teams | Always current; needs repository discipline |

<a id="sec-work-packages"></a>

## 16.3 Work Packages and Dependencies

Gaps describe what is different. Work packages describe how the difference will be closed: coherent units of change that can be funded, staffed and delivered. Their dependencies determine the order in which they can run. <a href="#fig-16-3">Figure 16.3</a> traces the path from gaps to sequenced work packages.



<a id="fig-16-3"></a>

![From gaps to sequenced work packages](../../assets/diagrams/rendered/ch16-workpackages.png)

*Figure 16.3: From gaps to sequenced work packages*



<a id="sec_16_3_1"></a>

### 16.3.1 Defining Work Packages

**Definition.** A work package is a set of related changes that closes one or more gaps and delivers an identifiable result, such as a new capability level, a retired application or a migrated platform.

**Purpose.** It creates units of change that the portfolio can fund and that delivery organizations can plan, while preserving the link to the architecture.

**What it includes.** A name and identifier, the gaps it closes, the capabilities and applications it changes, the outcomes it contributes to, an estimate of cost and duration, an owner, and the conditions for completion, including decommissioning and the transfer of benefits to the business.

**Why it is needed.** Gaps are too fine-grained to fund one by one, and projects defined without reference to gaps often close some gaps twice and others not at all. Work packages give portfolio management a structure that architecture can trace.

<a id="sec_16_3_2"></a>

### 16.3.2 Grouping Principles

**Definition.** Grouping principles are the rules for combining gaps into work packages: by capability, by value stream, by application, by platform, or by the team that will deliver the change.

**Purpose.** They produce work packages that deliver value on their own and minimize coordination between teams.

**What it includes.** Grouping by capability for business-facing change; by platform for technology change; by team topology so that each package has one main owner (<a href="ch20-operating-model-and-organization-design.md#sec-operating-model-organization">Chapter 20</a>). Rules of thumb, such as keeping a data migration and the application that consumes it in the same package, or keeping a retirement with the replacement that makes it possible.

**Why it is needed.** Packages that cut across many teams create coordination overhead and blur accountability. Packages that are too narrow deliver nothing usable. Explicit grouping principles make the trade-off visible and consistent across the portfolio.

<a id="sec_16_3_3"></a>

### 16.3.3 Dependency Analysis

**Definition.** Dependency analysis identifies the relationships between work packages and with external events: one package needs another’s output, two packages compete for the same scarce resource, or a package must finish before a deadline such as end of support or a regulatory date.

**Purpose.** It reveals the order in which change can happen and the critical path of the transformation.

**What it includes.** Technical dependencies, such as an API that must exist before a consumer can migrate. Data dependencies, such as a master data cleansing that must precede a migration. Organizational dependencies, such as skills or decisions. Resource dependencies, such as a shared integration team or a change freeze in peak season. External dependencies, such as vendor releases, contracts and regulations.

**Why it is needed.** Most transformation delays come from dependencies that were known to someone but not visible to all. A dependency map, maintained by the architects and reviewed at portfolio level, lets the enterprise plan around them or remove them by design, for example by introducing an API that decouples two packages.

<a id="sec_16_3_4"></a>

### 16.3.4 Sequencing and Critical Path

**Definition.** Sequencing is the ordering of work packages over time, taking into account dependencies, value, risk, capacity and business calendars. The critical path is the chain of dependent packages that determines the earliest completion date.

**Purpose.** It produces a feasible plan and shows where acceleration or slippage would change the whole programme.

**What it includes.** Techniques from project and programme management, such as the critical path method described in the <span data-source="pmi-2025-pmbok-guide-8">PMBOK Guide</span>. Consideration of business calendars, such as peak trading periods. Capacity limits of shared teams and platforms. Early packages chosen to reduce risk or to unlock later packages, such as an integration layer that decouples applications before they are replaced.

**Why it is needed.** Sequencing by political priority or by funding availability alone produces plans that break on their first dependency. Architects contribute the structural knowledge that makes a sequence feasible; programme managers contribute the scheduling discipline.

<a id="sec_16_3_5"></a>

### 16.3.5 Estimating and Resourcing at Enterprise Level

**Definition.** Enterprise-level estimation produces cost, effort and duration ranges for work packages early enough to support investment decisions, before solution designs exist.

**Purpose.** It gives the portfolio a realistic picture of the transformation’s size and of the capacity it will need.

**What it includes.** Reference-class estimates from past packages of similar type, such as an application retirement or a SaaS adoption. Ranges rather than single numbers, with the main uncertainties stated. Capacity plans for scarce roles, such as data migration specialists or integration engineers. Explicit allowance for decommissioning, data migration and organizational change, which are the items most often underestimated.

**Why it is needed.** Early estimates are inevitably uncertain, but their absence is worse: investment decisions are taken on optimism and corrected later. Reference-class estimates grounded in the enterprise’s own history are the most reliable early figures available.

**Example.** The reference retailer grouped the 22 order management gaps into five work packages: the Orders and Stock Availability APIs over the ERP, the checkout’s assisted mode for the call centre, the retirement of the marketplace connector, the returns system of record change and the order orchestration improvements. Dependency analysis showed that the APIs were on the critical path for all others, so they were funded first, and that no cutover could take place in the eight weeks of peak trading at the end of the year.

> [!WARNING]
>
> ### Common Pitfall
>
> Invisible dependencies. Each programme publishes its own plan, and the dependencies between them are discovered in steering committees when a milestone slips. Maintain one dependency map across the portfolio, owned by the architects, and review it whenever a plan changes.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to group gaps into work packages.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | By capability or value stream | Business-led change with clear owners | Value is visible; may span several teams |
> | By application or platform | Technology replacement or migration | Clear technical scope; business value less visible |
> | By delivery team | Product operating model with stable teams | Clear accountability; cross-team changes need coordination |

<a id="sec-transition-architectures"></a>

## 16.4 Transition Architectures

Large changes cannot happen in one step. Transition architectures describe the stable intermediate states through which the enterprise moves from baseline to target, each one operable, supportable and valuable in its own right. <a href="#fig-16-4">Figure 16.4</a> shows the transition architectures between baseline and target.



<a id="fig-16-4"></a>

![Transition architectures between baseline and target](../../assets/diagrams/rendered/ch16-transitions.png)

*Figure 16.4: Transition architectures between baseline and target*



<a id="sec_16_4_1"></a>

### 16.4.1 What a Transition Architecture Is

**Definition.** A transition architecture is a formally described intermediate state of the enterprise architecture that the enterprise will reach and operate for a period on the way to the target. <span data-source="togaf-10-fundamental-content">TOGAF</span> describes transition architectures in Phases E and F of the ADM.

**Purpose.** It breaks a long transformation into steps that can each be planned, funded, delivered and operated, and it gives the business points at which value is realized and plans can be revised.

**What it includes.** The building blocks in place at that state, including temporary ones such as bridges, adapters and coexistence arrangements. The capabilities and outcomes available. The work packages that produce it. The criteria for declaring it reached. The expected duration of the state.

**Why it is needed.** Transformations planned only as baseline and target leave the enterprise in an undefined state for years. Intermediate states that are not designed tend to be unstable: half-migrated data, duplicate processes and temporary interfaces that become permanent. Designing them explicitly makes them safe to operate.

<a id="sec_16_4_2"></a>

### 16.4.2 Choosing Plateaus

**Definition.** A plateau is a stable state of the architecture during a period of time; <span data-source="archimate-3-2">ArchiMate</span> models plateaus as elements of its implementation and migration layer, connected by gaps and realized by work packages.

**Purpose.** It helps architects decide how many intermediate states to plan and where to place them.

**What it includes.** Criteria for a good plateau: it delivers a business outcome, it can be operated and supported by the organization, it does not depend on unfinished work, and it is a sensible stopping point if funding ends. Alignment of plateaus with programme tranches (<a href="ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-adjacent-frameworks">Chapter 4</a>), budget cycles and business calendars.

**Why it is needed.** Too many plateaus create overhead and confusion; too few leave long unstable periods. Three to four plateaus over a three-year horizon is a common pattern. The key test is whether the enterprise would be content to stay at a plateau if the programme were stopped there.

<a id="sec_16_4_3"></a>

### 16.4.3 Temporary Architecture and Bridges

**Definition.** Temporary architecture consists of the building blocks introduced only to make a transition possible, such as data synchronization between old and new systems, adapters, dual-running processes and manual workarounds.

**Purpose.** It allows parts of the estate to move independently while the rest still depends on the old arrangement.

**What it includes.** Each temporary building block recorded in the repository with a planned removal date and an owner. Its cost included in the business case. Patterns such as the strangler fig, anti-corruption layers and change data capture, used to decouple old and new. Monitoring of temporary components that outlive their planned date.

**Why it is needed.** Temporary architecture is necessary, but it is the most common source of permanent complexity. Bridges that are not removed become new legacy. Recording them with removal dates makes them visible to governance and to portfolio reviews.

<a id="sec_16_4_4"></a>

### 16.4.4 Transition Architectures and Programme Tranches

**Definition.** A programme tranche, in the Managing Successful Programmes (MSP) method, is a group of projects that delivers a step change in capability, after which the programme reviews benefits and direction. Each tranche normally ends at a transition architecture.

**Purpose.** It aligns the architecture view of change with the programme management view, so that both use the same milestones.

**What it includes.** A one-to-one mapping between tranches and transition architectures where possible. Tranche-end reviews that check architectural conformance, benefits realized and the validity of the next transition. Architecture exceptions tied to the tranche in which they will be resolved (<a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>).

**Why it is needed.** When programme managers plan tranches and architects plan transitions separately, the two diverge, and the programme declares success at states that are architecturally unstable. One shared set of milestones avoids that and gives the board a single picture of progress.

<a id="sec_16_4_5"></a>

### 16.4.5 Revising Transitions as Plans Change

**Definition.** Transition revision is the controlled update of planned transition architectures when strategy, funding, technology or delivery progress changes.

**Purpose.** It keeps the path to the target realistic and makes the consequences of changes visible before they are accepted.

**What it includes.** Triggers for revision, such as a funding cut, a delayed vendor release or a new regulation. Impact analysis in the repository, showing which plateaus, gaps and outcomes change. Updated dependency maps and roadmaps. A decision record for each significant revision.

**Why it is needed.** Every transformation plan changes. The question is whether the change is understood. Revisions handled informally leave the architecture, the roadmap and the funding out of step. A disciplined revision process lets the enterprise change course quickly without losing coherence.

**Example.** The reference retailer ran the integration of the acquired competitor as an MSP programme with three tranches. Each tranche ended at a transition architecture: a stable Day 1 state, a shared commerce state and a consolidated operations state. The 41 architecture exceptions raised for the acquisition were each tied to the tranche in which they would be closed.

> [!WARNING]
>
> ### Common Pitfall
>
> Permanent temporary architecture. A synchronization job built to bridge two systems “for six months” is still running five years later, now with its own consumers. Record every bridge with an owner and a removal date, cost it in the business case and review overdue bridges at each tranche end.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how many transition architectures to plan.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Single cutover from baseline to target | Small scope; low dependency; short horizon | Simple; high risk at go-live |
> | Few planned plateaus (three to four) | Multi-year transformation with tranches | Value along the way; requires temporary architecture |
> | Continuous evolution with guardrails | Product teams and evolutionary architecture | Flexible; end state and milestones less visible |

The *Software Architecture Handbook* describes how a single system evolves through incremental change and fitness functions in [Section 23.1](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch23-evolving-architecture.md#sec-evolutionary-architecture).

<a id="sec-roadmap-formats"></a>

## 16.5 Roadmap Formats and Communication

A roadmap is the most visible product of enterprise architecture and the one most often misunderstood. The same plan must speak to the board, to the portfolio office and to delivery teams, each of which needs a different level of detail and a different horizon. <a href="#fig-16-5">Figure 16.5</a> shows one enterprise roadmap presented in several views.



<a id="fig-16-5"></a>

![One enterprise roadmap, several views](../../assets/diagrams/rendered/ch16-roadmap.png)

*Figure 16.5: One enterprise roadmap, several views*



<a id="sec_16_5_1"></a>

### 16.5.1 Types of Roadmaps

**Definition.** An architecture roadmap is a time-based view of planned changes to the enterprise architecture. Common types are capability roadmaps, application roadmaps, technology roadmaps and transformation roadmaps.

**Purpose.** Each type answers a different question: when will a capability improve, when will an application be replaced, when will a platform reach end of support, and how does the whole transformation progress.

**What it includes.** Capability roadmaps showing maturity steps over time. Application roadmaps showing lifecycle states such as introduce, invest, tolerate, migrate and retire. Technology roadmaps derived from lifecycle and radar data (<a href="ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards">Chapter 13</a>). Transformation roadmaps showing work packages, plateaus and milestones.

The roadmap types draw on different parts of the repository and serve different audiences, as the table shows.

<a id="tbl-16-1"></a>



Table 16.1: Roadmap types, sources and audiences

| Roadmap type | What it shows | Main source | Main audience |
|:---|:---|:---|:---|
| Capability roadmap | Maturity steps of capabilities over time | Capability assessments | Executives and business owners |
| Application roadmap | Lifecycle states: introduce, invest, tolerate, migrate, retire | Application portfolio | Portfolio office and domain owners |
| Technology roadmap | Versions and technologies entering and leaving use | Lifecycle and radar data | Platform and engineering teams |
| Transformation roadmap | Work packages, plateaus and milestones | Transition architectures and portfolio | Portfolio office and programmes |



**Why it is needed.** A single “roadmap” slide that mixes all of these confuses audiences. Choosing the type deliberately, and deriving all types from the same repository data, keeps them consistent with each other.

<a id="sec_16_5_2"></a>

### 16.5.2 Views for Different Audiences

**Definition.** Roadmap views are presentations of the same underlying plan tailored to an audience: executive, portfolio and delivery.

**Purpose.** They let each audience make its own decisions from a consistent plan.

**What it includes.** An executive view showing outcomes and plateaus by quarter or half year, with the main risks. A portfolio view showing initiatives, funding, dependencies and capacity. A delivery view showing releases, interface changes and cutover windows for teams. A shared identifier for each work package so that all views can be traced.

**Why it is needed.** Executives who see delivery detail lose the story; teams who see only outcomes lack the dependencies they must manage. Views derived from one model avoid the drift that occurs when each audience maintains its own slides.

<a id="sec_16_5_3"></a>

### 16.5.3 Now, Next, Later and Confidence

**Definition.** A now-next-later roadmap groups changes by planning horizon rather than by date, and a confidence indicator shows how certain each item is.

**Purpose.** It communicates commitment honestly: near-term items are planned, later items are intentions.

**What it includes.** “Now” for funded, staffed work in the current period. “Next” for items with an agreed scope awaiting funding or capacity. “Later” for direction that may change. Confidence levels, such as committed, planned and exploratory, shown with each item. Dates only where external deadlines require them.

**Why it is needed.** Date-based roadmaps for three years ahead create false precision and are read as promises. Horizon-based roadmaps reduce the number of revisions that look like failures and keep attention on near-term commitments.

<a id="sec_16_5_4"></a>

### 16.5.4 Roadmap Governance and Cadence

**Definition.** Roadmap governance defines who owns the roadmap, how often it is updated, how changes are approved and how it connects to the portfolio and budget cycles.

**Purpose.** It keeps the roadmap current and authoritative rather than a document produced once a year.

**What it includes.** An owner, usually the chief architect with the portfolio office. A quarterly update aligned with portfolio planning. Rules for which changes need approval, such as moving a plateau or dropping an elimination. Publication in the repository and portal with a version history. Measures of roadmap reliability, such as the share of “now” items delivered as planned.

**Why it is needed.** A roadmap that is not maintained becomes a historical document, and teams stop using it. Linking updates to the portfolio cadence makes the roadmap part of how the enterprise decides, not a report about decisions already taken.

<a id="sec_16_5_5"></a>

### 16.5.5 Storytelling and Visual Design

**Definition.** Roadmap storytelling is the practice of presenting a roadmap as a narrative of why change happens in a given order, with visual design that highlights the few things the audience must remember.

**Purpose.** It makes the roadmap understandable and memorable for people who are not architects.

**What it includes.** A one-page summary with the target, the plateaus and the outcomes per plateau. Swim lanes by capability or domain rather than by project. Consistent symbols for lifecycle states and milestones. Explicit display of what will stop, not only what will start. A short narrative explaining the sequence and the main dependencies.

**Why it is needed.** Dense roadmaps with hundreds of bars communicate effort, not direction. Executives approve and fund what they understand. A clear story about the order of change is often more persuasive than the detail behind it.

**Example.** The reference retailer published one roadmap from the repository with three views. The executive view showed the three integration plateaus and the outcomes each delivered; the portfolio view showed 19 work packages with funding status; the delivery view showed release windows and the peak trading freeze. Items beyond twelve months were marked “planned” or “exploratory” rather than dated.

> [!WARNING]
>
> ### Common Pitfall
>
> The roadmap as a promise. A three-year date-based roadmap is presented to the board, and every later adjustment is treated as a failure. Use horizons and confidence levels, date only what must be dated, and explain from the start that the roadmap will be revised every quarter.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the roadmap format for the main audience.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Date-based Gantt view | Regulatory deadlines; contract-driven programmes | Precise; brittle and read as commitments |
> | Now, next, later with confidence | Product-led change; uncertain later horizons | Honest about uncertainty; less precise for budgeting |
> | Plateau and outcome view | Board and executive communication | Clear story; needs a detailed view underneath |

The *Solutions Architecture Handbook* describes roadmaps for a single solution in [Section 18.3](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch18-architecture-evolution-and-economics.md#sec_18_3).

<a id="sec-migration-planning"></a>

## 16.6 Migration Planning

Every transition architecture is reached through migrations: of users, data, interfaces, processes and workloads. Migration planning determines how each move is made, how old and new coexist, how cutover is controlled and how the old is finally switched off. <a href="#fig-16-6">Figure 16.6</a> shows a migration factory for the acquired stores.



<a id="fig-16-6"></a>

![A migration factory for the acquired stores](../../assets/diagrams/rendered/ch16-migration.png)

*Figure 16.6: A migration factory for the acquired stores*



<a id="sec_16_6_1"></a>

### 16.6.1 Migration Strategies

**Definition.** A migration strategy is the overall pattern by which users and workloads move from the old arrangement to the new one: big bang, phased by function, phased by population (such as region, store or customer group), parallel running, or incremental replacement behind a stable interface.

**Purpose.** It sets the balance between speed, risk and cost of coexistence for each migration.

**What it includes.** Criteria for choosing the strategy: the reversibility of the change, the coupling between functions, the ability to split users or data, regulatory constraints and the cost of running two systems. Patterns such as the strangler fig, described by Sam Newman in *Monolith to Microservices* for single systems and applicable at enterprise scale to application replacement.

**Why it is needed.** The choice of migration strategy determines most of the risk of a transformation. Big-bang cutovers fail visibly; incremental migrations fail slowly through endless coexistence. Choosing deliberately, migration by migration, keeps both risks under control.

<a id="sec_16_6_2"></a>

### 16.6.2 Coexistence and Data Migration

**Definition.** Coexistence is the period during which old and new systems operate together, and data migration is the movement and transformation of data from old to new, including its reconciliation.

**Purpose.** It keeps the business running correctly while parts of it have moved and others have not.

**What it includes.** Rules for which system is the system of record for each business object during coexistence. Synchronization mechanisms, such as events or change data capture. Data cleansing before migration, especially for master data. Reconciliation of counts and balances after each migration step. Data retention and archiving for data that will not be migrated.

**Why it is needed.** Data migration is consistently the most underestimated part of enterprise change. Unclear ownership during coexistence leads to conflicting updates and lost trust in the data. Explicit system-of-record rules and reconciliation make coexistence safe.

<a id="sec_16_6_3"></a>

### 16.6.3 Cutover and Rollback

**Definition.** Cutover is the controlled switch of users, transactions or interfaces from the old arrangement to the new one; rollback is the planned return to the old arrangement if the cutover fails.

**Purpose.** It limits the business impact of migration failures.

**What it includes.** A cutover plan with steps, owners, timings and checkpoints. Go and no-go criteria agreed in advance. A rollback plan, tested before cutover, with a point of no return identified. Business calendars and freeze periods. Communication to users, customers and partners. Hypercare support after cutover.

**Why it is needed.** Many migrations have no rehearsed rollback because the team assumes it will not be needed. When cutover fails without a rollback, the business absorbs the consequences. Rehearsal and explicit go and no-go criteria are cheap compared with an unplanned outage in peak trading.

<a id="sec_16_6_4"></a>

### 16.6.4 Decommissioning

**Definition.** Decommissioning is the complete retirement of an application, platform or interface after its users and data have moved: switching it off, removing its infrastructure, ending its contracts and archiving its data.

**Purpose.** It realizes the savings and simplification that justified the migration.

**What it includes.** A decommissioning checklist covering users, interfaces, data, archives, licences, contracts, infrastructure, monitoring and documentation. Confirmation that no hidden consumers remain, using interface and network data. Update of the repository and the configuration management database. Tracking of the savings achieved.

**Why it is needed.** Migrations declared complete at go-live often leave the old system running “just in case”, with its costs, risks and licences. Decommissioning is a work package in its own right and the point at which benefits are actually realized.

<a id="sec_16_6_5"></a>

### 16.6.5 Migration Factories

**Definition.** A migration factory is a repeatable process, team and toolset for executing many similar migrations, such as hundreds of workloads to the cloud or many stores to a new point-of-sale standard.

**Purpose.** It reduces the cost and risk of each migration by standardizing assessment, planning, execution and validation.

**What it includes.** Standard assessment templates and disposition rules. Waves of migrations with fixed cadence. Automation for data transfer, testing and cutover. Metrics for throughput and defects. Lessons learned fed back into the next wave. The cloud migration waves of <a href="ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy">Chapter 14</a> are a typical case.

**Why it is needed.** Treating each migration as a unique project wastes effort and repeats mistakes. Where migrations are numerous and similar, a factory turns them into a predictable flow and frees architects to focus on the exceptions.

**Example.** For the acquired stores, the reference retailer used a migration factory: stores moved to the standard point-of-sale and store edge profile in waves of eight, with a rehearsed rollback for each wave and no store migrations in the peak trading freeze. Each wave’s checklist included decommissioning of the acquired chain’s store servers and the end of their support contracts.

> [!WARNING]
>
> ### Common Pitfall
>
> Go-live is not the finish line. The programme celebrates the new system’s launch and disbands the team, leaving the old system running for a few remaining users and reports. Plan and fund decommissioning as part of the same work package, and measure the migration as complete only when the old is switched off.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose a migration strategy.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Big bang | Tightly coupled functions; small user base; good rehearsal | Short coexistence; high cutover risk |
> | Phased by population | Users or sites can be split, such as stores or regions | Controlled risk; coexistence must be managed |
> | Incremental replacement behind an interface | Large legacy with a stable boundary | Low risk per step; long tail of coexistence |

The *Solutions Architecture Handbook* describes modernization and migration patterns for a solution in [Section 18.1](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch18-architecture-evolution-and-economics.md#sec_18_1).

<a id="sec-roadmaps-worked-example"></a>

## 16.7 Worked Example — Roadmap for Integrating the Acquired Retailer

*In practice:* After the acquisition of a regional competitor, the board asked for an integration plan that would combine the two businesses within two years while keeping both trading through two peak seasons. The chief architect led the architecture work with the programme director of the integration programme.

**Context and constraints.** The acquired business ran its own webshop, ERP, point-of-sale and product data. Its documentation had been triaged into the repository (<a href="ch03-enterprise-architecture-frameworks.md#sec-enterprise-architecture-frameworks">Chapter 3</a>). The target architecture was the reference retailer’s own three-year target, extended to cover the acquired business. <span data-source="eu-directive-2022-2555">NIS2</span> continuity duties and the board’s impact tolerances applied to both businesses from the date of the acquisition. Integration had a fixed budget, approved at the time of the deal, and synergy targets agreed with the board.

**Step 1 — Baseline.** The architects harvested the acquired applications, interfaces and hosting into the repository, reusing the twelve mandatory application attributes and linking each application to the capability map. Business owners were named for each application within six weeks.

**Step 2 — Target.** For each capability, the target stated whether the acquirer’s solution would be adopted, the acquired solution kept, or a new solution introduced. Most capabilities adopted the acquirer’s solution; the acquired business’s supplier collaboration portal was kept because it was better.

**Step 3 — Gaps.** Gap matrices per layer produced 74 consolidated gaps, including the migration of customer accounts, the consolidation of about 38,000 acquired product items with roughly 11,000 duplicates, the move of store systems to the standard profile and the retirement of the acquired ERP.

**Step 4 — Work packages and dependencies.** The gaps were grouped into 19 work packages. Dependency analysis put identity and finance consolidation on the critical path, because almost every other package needed a single directory and a common chart of accounts. Product data consolidation preceded the commerce migration, which preceded the retirement of the acquired webshop.

**Step 5 — Transitions.** Three transition architectures were defined and mapped one-to-one to programme tranches. Tranche 1 (months 0 to 6) reached a stable Day 1 state: shared identity, network connectivity, consolidated financial reporting and the acquired business on the resilience map. Tranche 2 (months 6 to 15) reached shared commerce: one product catalogue, customers migrated to the checkout and the acquired webshop retired. Tranche 3 (months 15 to 24) reached consolidated operations: stores on the standard profile and the acquired ERP retired.

**Step 6 — Roadmap.** One roadmap with three views was published from the repository and reviewed at every tranche end and quarterly portfolio meeting.

**Alternatives considered.** Keeping the acquired business on its own stack under a holding structure was rejected because the synergies depended on shared commerce and supply chain. A single big-bang migration of the acquired business in one weekend was rejected because it would have coincided with a peak season and offered no rollback for the product data. Building a new combined target from scratch was rejected because it would have delayed integration by a year.

**Failure scenario.** In tranche 2, the first rehearsal of the customer account migration found that 11 percent of acquired customer accounts shared an email address with an existing account. Merging them automatically would have exposed one customer’s order history to another. The cutover was postponed by four weeks, a matching and consent process was added, and the rollback plan was re-tested before the second rehearsal succeeded.

**Outcome.** All three tranches were completed within 24 months, with tranche 2 four weeks late. The acquired webshop and ERP were decommissioned, 37 of the 41 acquisition exceptions were closed and the remaining four were re-dated with owners. Temporary architecture peaked at nine bridges and fell to one at the end of tranche 3.

<a id="tbl-16-2"></a>



Table 16.2: Reference retailer integration roadmap facts

| Fact | Value |
|:---|:---|
| Integration horizon | 24 months, 3 tranches (0–6, 6–15, 15–24 months) |
| Transition architectures | 3: stable Day 1, shared commerce, consolidated operations |
| Consolidated gaps | 74 |
| Work packages | 19 |
| Critical path | Identity and finance consolidation, then product data, then commerce |
| Product items consolidated | ~38,000 acquired items, ~11,000 duplicates |
| Store migration waves | Waves of 8 stores, none in peak freeze |
| Temporary bridges | Peak 9, 1 remaining at the end |
| Acquisition exceptions | 41 raised; 37 closed, 4 re-dated |
| Order management segment | 22 gaps (4 deferred), 5 work packages |



> [!NOTE]
>
> ### Review Checklist — Gap Analysis, Roadmaps and Transition Architectures
>
> - Baseline views are drawn from a current repository and state their date and sources.
> - The target follows from strategy and principles and uses the same views as the baseline.
> - Detail is proportional to the horizon: strategic, segment and capability levels.
> - The choice between a detailed target and outcome-led direction is made per domain.
> - Gap matrices include eliminations, not only additions.
> - Gaps are traced across business, data, application, technology and organization.
> - Consolidated gaps have owners, priorities and explicit deferrals.
> - Work packages close identified gaps and include decommissioning and data migration.
> - One dependency map covers the portfolio and is reviewed when plans change.
> - Sequencing respects critical paths, capacity and business calendars.
> - Transition architectures are stable, operable and valuable on their own.
> - Temporary architecture is recorded with owners and removal dates.
> - Programme tranches and transition architectures share milestones.
> - One roadmap is published with views for executives, portfolio and delivery.
> - Roadmaps show confidence levels and what will stop, not only what will start.
> - Every migration has a strategy, system-of-record rules, rehearsed rollback and a decommissioning plan.

<a id="sec_16_8"></a>

## 16.8 Chapter Review

<a id="sec_16_8_1"></a>

### 16.8.1 Key Takeaways

- Baseline and target architectures are drawn to the depth that decisions need; an outcome-led direction with guardrails is often enough.
- Gap analysis compares baseline and target, best done on capabilities and kept continuous in the repository.
- Gaps are grouped into work packages by capability or value stream, with their dependencies made explicit.
- Transition architectures are a few planned plateaus, each a stable and valuable state the enterprise can stop at.
- Roadmaps are shaped for their audience; a plateau and outcome view or a now, next, later view shows confidence honestly.
- Migration is phased or incremental behind an interface; a big bang concentrates the risk in one cut-over.

<a id="sec_16_8_2"></a>

### 16.8.2 Review Questions

1.  How much target architecture should be designed, and when is an outcome-led direction with guardrails enough (<a href="#sec-baseline-target">Section 16.1</a>)?
2.  How should gaps be grouped into work packages, and why by capability or value stream (<a href="#sec-work-packages">Section 16.3</a>)?
3.  Why plan a few transition architectures rather than a single cut-over or continuous evolution only (<a href="#sec-transition-architectures">Section 16.4</a>)?
4.  Which roadmap format suits which audience, and how should confidence be shown (<a href="#sec-roadmap-formats">Section 16.5</a>)?
5.  In the acquisition roadmap, why were the holding structure and the big-bang migration rejected, and what did the customer account rehearsal find (<a href="#sec-roadmaps-worked-example">Section 16.7</a>)?

<a id="sec_16_9"></a>

## 16.9 Further Reading

<!-- library:further-reading ch16 -->

- The Open Group. *The TOGAF Standard, 10th Edition: Fundamental Content*. The Open Group, 2025. Phases E and F, gap analysis and transition architectures.
- The Open Group. *The TOGAF Standard, 10th Edition: Series Guides*. The Open Group, 2025. Guidance on architecture roadmaps and planning.
- Kotusev, S. *The Practice of Enterprise Architecture: A Modern Approach to Business and IT Alignment*. SK Publishing, 2nd edition, 2021. Outlines, landscapes and roadmaps as used in practice.
- AXELOS. *Managing Successful Programmes*, 5th ed. TSO, 2020. Tranches, blueprints and benefits.
- Project Management Institute. *The Standard for Project Management and A Guide to the Project Management Body of Knowledge (PMBOK Guide)*, 7th ed. PMI, 2021. The principle-based edition.
- Project Management Institute. *A Guide to the Project Management Body of Knowledge (PMBOK Guide)*, 8th ed. PMI, 2025. The current edition.
- The Open Group. *ArchiMate 3.2 Specification*. 2022. The implementation and migration layer (work packages, plateaus, gaps, deliverables).
- Newman, S. *Monolith to Microservices*. O’Reilly Media, 2019. Incremental migration patterns such as the strangler fig.

<!-- /library -->

- *Solutions Architecture Handbook*, [Chapter 18](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch18-architecture-evolution-and-economics.md): modernization, economics and roadmaps for a solution.
- *Software Architecture Handbook*, [Chapter 23](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch23-evolving-architecture.md): evolving a single system through incremental change.
- This chapter in the security trilogy: *Security Architecture Handbook*, [Chapter 19, Third-Party and Ecosystem Security](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch19-third-party-and-ecosystem-security.md#sec-third-party-ecosystem).

---

← [15. Enterprise Security Architecture and Risk](ch15-enterprise-security-architecture-and-risk.md) · [Contents](../../README.md) · [17. Investment, Portfolio and Value Management](ch17-investment-portfolio-and-value-management.md) →
