← [20. Operating Model and Organization Design](ch20-operating-model-and-organization-design.md) · [Contents](../../README.md) · [22. Enterprise AI Strategy and Governance](ch22-enterprise-ai-strategy-and-governance.md) →

<a id="sec-measuring-ea"></a>

# 21. Measuring Enterprise Architecture

Enterprise architecture is often asked to prove its value, and it often struggles to do so. Its effects are indirect: better decisions, fewer redundant systems, faster change. They take years to appear and are shaped by many other factors. Yet an architecture practice that cannot show its effect will eventually lose its funding and its influence. This chapter explains how to measure enterprise architecture: maturity models for the practice, performance indicators for its services, delivery and flow measures at enterprise level, portfolio health measures for the estate, and how to use all of these without creating the gaming and distortion that measures invite. The measurement of a single platform or system is covered in the companion books.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Executives ask what the architecture practice delivers for its cost.
> - The practice reports activity, such as reviews held and models produced, rather than results.
> - The enterprise wants to know whether its estate is becoming simpler, cheaper and safer.
> - Delivery teams are measured, but nobody connects their measures to architecture.
> - Measures have been introduced and people have started to optimize the numbers rather than the work.

> [!TIP]
>
> ### Key Takeaway
>
> Use a maturity model to plan the practice’s development, not to grade it; measure the use and influence of architecture, not its activity; connect architecture to enterprise delivery and flow measures; track the health of the portfolio as the main long-term evidence of architecture’s value; and pair measures, discuss them openly and change them when they start to be gamed.

<a id="sec-ea-maturity"></a>

## 21.1 EA Maturity Models

Maturity models describe the stages through which an architecture practice develops. Used well, they give a shared picture of where the practice is and what to improve next. Used badly, they become a scoring exercise detached from results. <a href="#fig-21-1">Figure 21.1</a> shows the levels of an architecture capability maturity model.



<a id="fig-21-1"></a>

![Levels of an architecture capability maturity model](../../assets/diagrams/rendered/ch21-maturity.png)

*Figure 21.1: Levels of an architecture capability maturity model*



<a id="sec_21_1_1"></a>

### 21.1.1 What a Maturity Model Is

**Definition.** An EA maturity model describes levels of capability of an architecture practice, from ad hoc to optimized, against a set of characteristics such as process, governance, business linkage, stakeholder involvement and communication.

**Purpose.** It helps the practice assess its current state, set a realistic target and plan improvements in a sensible order.

**What it includes.** Levels with descriptions. Characteristics or dimensions assessed at each level. Assessment questions or evidence criteria. A method for scoring, usually through interviews, document review and surveys. Guidance on improvement actions for each level.

**Why it is needed.** Practices often try to do everything at once: a full repository, comprehensive governance and detailed targets. Maturity models show that some capabilities depend on others, for example that governance cannot work before principles and a basic repository exist.

<a id="sec_21_1_2"></a>

### 21.1.2 The Architecture Capability Maturity Model

**Definition.** The Architecture Capability Maturity Model (ACMM), originally developed by the United States Department of Commerce and referenced in the <span data-source="togaf-10-series-guides">TOGAF Series Guides</span>, defines six levels, from 0 (none) to 5 (measured), across nine characteristics of an architecture practice.

**Purpose.** It provides a widely known, publicly available reference for assessing an architecture practice.

**What it includes.** Characteristics such as the architecture process, architecture development, business linkage, senior management involvement, operating unit participation, architecture communication, IT security, architecture governance and IT investment and acquisition strategy. Level descriptions for each characteristic. A scoring approach that reports the profile, not only an average.

**Why it is needed.** A public reference model allows comparison over time and across organizations and avoids inventing a model from scratch. Its characteristics also remind the practice that maturity includes business linkage and investment, not only architecture artefacts.

<a id="sec_21_1_3"></a>

### 21.1.3 Capability Levels in COBIT

**Definition.** COBIT 2019 assesses the capability of each governance and management objective’s processes on a scale from 0 to 5, including APO03 (Managed Enterprise Architecture).

**Purpose.** It places architecture maturity within the enterprise’s broader IT governance assessment.

**What it includes.** Capability levels from incomplete to optimizing. Process activities for APO03 and their expected capability levels. Target levels set according to the enterprise’s design factors. Use of the same scale for related objectives, such as portfolio management (APO05) and risk (APO12).

The two public models used most often in architecture practice differ in what they assess and in how they are used, as the table compares.

<a id="tbl-21-1"></a>



Table 21.1: Architecture maturity models compared

| Model | What it assesses | Scale | Best used for |
|:---|:---|:---|:---|
| Architecture Capability Maturity Model (ACMM) | The architecture practice, through characteristics such as business linkage and governance | Levels for each characteristic, reported as a profile | Improving the practice characteristic by characteristic |
| COBIT capability levels | The capability of processes such as APO03, APO05 and APO12 | From incomplete to optimizing | Aligning architecture with the enterprise’s IT governance |



**Why it is needed.** Internal audit and boards often already use COBIT. Expressing architecture maturity in COBIT terms makes it visible in the governance reporting they read and connects architecture improvement to other governance improvements.

<a id="sec_21_1_4"></a>

### 21.1.4 Using Maturity Models Well

**Definition.** Effective use of maturity models treats them as tools for conversation and planning rather than as performance grades.

**Purpose.** It keeps maturity assessments focused on improvement instead of on the score.

**What it includes.** Assessments involving stakeholders outside the architecture team. Profiles that show strengths and weaknesses by characteristic. Targets set per characteristic, according to need, rather than level 5 everywhere. Improvement plans linked to the practice’s roadmap. Reassessment every one or two years.

**Why it is needed.** Not every enterprise needs the highest level of maturity in every characteristic. A mid-size enterprise may be well served by level 3. Treating the highest level as the goal leads to process for its own sake.

<a id="sec_21_1_5"></a>

### 21.1.5 Limits of Maturity Models

**Definition.** The limits of maturity models are the ways in which they can mislead: by measuring the presence of processes rather than their effect, by assuming a single path of development and by rewarding documentation.

**Purpose.** It helps architects use maturity models critically.

**What it includes.** Criticisms from research on enterprise architecture practice, such as Svyatoslav Kotusev’s observation that successful practices differ widely in their artefacts and processes. The risk that a high maturity score coexists with low influence on decisions. The need to combine maturity assessments with measures of outcomes and use.

**Why it is needed.** A practice can reach a high maturity level and still be ignored by decision makers. Maturity models describe capability; they must be complemented by measures of whether that capability makes a difference.

<a id="sec_21_1_6"></a>

### 21.1.6 Self-Assessment and External Assessment

**Definition.** Self-assessment is an evaluation of the practice by its own members, and external assessment is an evaluation by people outside the practice, such as internal audit, peers from other organizations or consultants.

**Purpose.** It balances the knowledge of insiders with the objectivity of outsiders.

**What it includes.** Yearly self-assessments with stakeholder input. Periodic external assessments, for example every two or three years or before major changes. Calibration of scores against evidence. Sharing of results with sponsors and with the teams the practice serves.

**Why it is needed.** Self-assessments tend to be optimistic, and external assessments can miss context. Combining them gives a credible picture and builds confidence among executives that the practice is assessed honestly.

<a id="sec_21_1_7"></a>

### 21.1.7 Linking Maturity to the Practice Roadmap

**Definition.** A practice roadmap is the plan by which the architecture function develops its own capabilities, services, tools and people over time.

**Purpose.** It turns maturity findings into funded, sequenced improvements.

**What it includes.** Improvements grouped by characteristic, such as business linkage or governance, with owners and dates. Dependencies between improvements, for example repository completeness before portfolio measures. Resources needed, such as tools or additional architects. Expected effects on use and outcome measures. Review of the roadmap at each maturity reassessment.

**Why it is needed.** Assessments that end with a score and no plan change nothing. A practice roadmap treats the architecture function like any other capability: it has a baseline, a target and a path between them, which the practice can explain to its sponsors.

**Example.** The reference retailer assessed its practice with the ACMM at the start of the strategy and found an average around level 2, with business linkage and IT investment at level 1. It set targets of level 3 for most characteristics within two years, with no target of level 5, and linked the COBIT APO03 capability target of 3 (<a href="ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-adjacent-frameworks">Chapter 4</a>) to the same plan.

> [!WARNING]
>
> ### Common Pitfall
>
> Chasing level 5. The practice sets itself the goal of reaching the highest maturity level in every characteristic and builds processes to satisfy the model. Effort goes into documentation and governance that the enterprise does not need. Set targets by need, and judge the practice by its influence and outcomes.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose a maturity assessment approach.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Public model (ACMM or COBIT) | Comparability and audit recognition are needed | Recognized and repeatable; generic characteristics |
> | Tailored model | Specific practice goals not covered by public models | Relevant; harder to compare and to defend |
> | No maturity model; outcomes only | Small practice with clear results | Light; less guidance on how to develop the practice |

<a id="sec-ea-indicators"></a>

## 21.2 EA Performance Indicators

Performance indicators measure how well the architecture practice delivers its services and how much it influences decisions. The most useful indicators are those that show the use of architecture, not its production. <a href="#fig-21-2">Figure 21.2</a> shows where to measure, from inputs to outcomes.



<a id="fig-21-2"></a>

![From inputs to outcomes: where to measure](../../assets/diagrams/rendered/ch21-kpis.png)

*Figure 21.2: From inputs to outcomes: where to measure*



<a id="sec_21_2_1"></a>

### 21.2.1 A Logic Model for EA Measures

**Definition.** A logic model for EA describes the chain from inputs (people, funding) through activities (briefs, reviews, models) and outputs (decisions, roadmaps) to use (decisions followed, models consulted) and outcomes (enterprise results).

**Purpose.** It helps the practice choose measures at each stage and avoid measuring only the easy ones.

**What it includes.** Input measures such as architects per hundred technology staff. Activity measures such as reviews completed. Output measures such as decisions recorded. Use measures such as the share of initiatives with an architecture brief. Outcome measures such as reduction in redundant applications.

**Why it is needed.** Activity and output measures are easy to collect and easy to inflate. Use and outcome measures are harder but more meaningful. The logic model makes the choice visible and shows the gaps in a measurement set.

<a id="sec_21_2_2"></a>

### 21.2.2 Service Measures

**Definition.** Service measures assess the quality of the architecture practice’s services, such as architecture briefs, reviews, advice and repository access, from the perspective of their consumers.

**Purpose.** They show whether the practice is useful and responsive to the teams it serves.

**What it includes.** Lead time for each service, such as days from request to architecture brief. Coverage, such as the share of initiatives that received a brief. Satisfaction ratings from requesters. Service levels published in the practice’s service catalogue (<a href="ch02-enterprise-architecture-practice.md#sec-enterprise-architecture-practice">Chapter 2</a>).

**Why it is needed.** Teams judge architecture by their experience of it. A practice that is slow or unhelpful loses influence regardless of the quality of its models. Service measures make that experience visible and improvable.

<a id="sec_21_2_3"></a>

### 21.2.3 Influence and Use Measures

**Definition.** Influence measures show how much architecture shapes decisions: whether its advice is followed, its models consulted and its standards adopted.

**Purpose.** They are the closest practical indicators of architecture’s value.

**What it includes.** Share of significant investment decisions with architecture input before approval. Share of new solutions on paved roads. Number of repository users per month. Share of exceptions resolved by their due date. Number of decisions recorded by teams rather than by architects.

**Why it is needed.** An architecture that is produced but not used has no value. Use measures reveal whether architecture is part of how the enterprise decides, which is the first condition for any outcome.

<a id="sec_21_2_4"></a>

### 21.2.4 Outcome Measures Attributable to Architecture

**Definition.** Architecture outcome measures track enterprise results that architecture decisions directly influence, such as simplification, reuse, cost avoidance and risk reduction.

**Purpose.** They link the practice to results that executives value.

**What it includes.** Applications retired and run cost reduced (<a href="ch11-application-portfolio-management.md#sec-application-portfolio-management">Chapter 11</a>). Interfaces replaced by API products and events (<a href="ch12-enterprise-integration-and-api-strategy.md#sec-enterprise-integration-api">Chapter 12</a>). Technologies and versions consolidated (<a href="ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards">Chapter 13</a>). Reuse of shared capabilities and data products. Vulnerabilities in important business services remediated (<a href="ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">Chapter 15</a>). Each outcome traced to the architecture decisions that enabled it.

**Why it is needed.** Executives fund results. Outcome measures, even when shared with other functions, show the practice’s contribution to them. Honest attribution, describing architecture as one contributor among several, is more credible than claiming sole credit.

<a id="sec_21_2_5"></a>

### 21.2.5 Repository and Model Quality

**Definition.** Repository quality measures assess the completeness, currency and accuracy of the architecture repository on which other measures and decisions depend.

**Purpose.** They ensure that decisions based on the repository are based on trustworthy data.

**What it includes.** Completeness of mandatory attributes (<a href="ch05-modelling-and-architecture-repository.md#sec-modelling-repository">Chapter 5</a>). Share of elements reviewed within their review cycle. Reconciliation rates with the CMDB and cost data. Number of active readers. Errors found by users and their correction time.

**Why it is needed.** Every portfolio and roadmap measure depends on the repository. If its data is stale, the measures mislead. Repository quality is therefore a precondition for all other architecture measurement.

<a id="sec_21_2_6"></a>

### 21.2.6 Building an EA Scorecard

**Definition.** An EA scorecard is a small, balanced set of measures across service, use, outcome and practice health, reported regularly to sponsors.

**Purpose.** It gives executives a concise, consistent view of what the practice delivers.

**What it includes.** Twelve to twenty measures grouped in perspectives, such as enterprise outcomes, portfolio health, delivery and practice. Targets and trends rather than single values. A short commentary explaining changes and actions. Quarterly reporting to the technology committee or board.

**Why it is needed.** Long lists of measures are not read. A balanced scorecard tells a story: what the practice did, how it was used and what changed in the enterprise as a result. Kaplan and Norton’s balanced scorecard concept provides a familiar format for executives.

<a id="sec_21_2_7"></a>

### 21.2.7 Benchmarking

**Definition.** Benchmarking compares the enterprise’s architecture measures with those of peer organizations or industry surveys.

**Purpose.** It gives context to internal measures and helps set ambitious but realistic targets.

**What it includes.** Peer comparisons through industry groups or user communities. Published surveys, such as the <span data-source="dora-research-program">DORA</span> reports for delivery performance. Cost benchmarks for technology spending by industry and size. Careful normalization for differences in scope, size and definitions. Use of benchmarks as prompts for inquiry, not as verdicts.

**Why it is needed.** Internal trends show whether the enterprise is improving, but not whether it is improving enough. Benchmarks provide that external reference. Because definitions differ between organizations, benchmarks are most useful for spotting large gaps that deserve investigation.

**Example.** The reference retailer’s practice measured brief lead time (ten working days, later eight), the share of initiatives with a brief (92 percent), satisfaction with architecture services (4.2 out of 5), repository completeness (93 percent) and readers (about 140 per month). It reported them alongside outcome measures such as applications retired and cost per order.

> [!WARNING]
>
> ### Common Pitfall
>
> Measuring production. The practice reports the number of models, documents and reviews produced. The numbers grow every quarter, while executives see no change in the estate. Measure the use of architecture and the outcomes it influences, and keep activity counts for internal management only.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the focus of EA indicators.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Service measures | New practice building credibility with teams | Improves responsiveness; does not show enterprise value |
> | Use and influence measures | Practice is established and must show relevance | Shows role in decisions; requires data from portfolio processes |
> | Outcome measures | Mature practice reporting to executives | Shows value; attribution is shared with others |

<a id="sec-delivery-flow-measures"></a>

## 21.3 Delivery and Flow Measures at Enterprise Level

Architecture affects how fast and how safely the enterprise can change. Delivery and flow measures, collected across teams and value streams, show whether the architecture enables or constrains that change. <a href="#fig-21-3">Figure 21.3</a> shows the flow from approval to realized value.



<a id="fig-21-3"></a>

![Flow from approval to realized value](../../assets/diagrams/rendered/ch21-flow.png)

*Figure 21.3: Flow from approval to realized value*



<a id="sec_21_3_1"></a>

### 21.3.1 Software Delivery Performance

**Definition.** Software delivery performance is measured by the four key metrics identified by the <span data-source="dora-research-program">DORA</span> research programme and reported by Nicole Forsgren, Jez Humble and Gene Kim in *Accelerate*: deployment frequency, lead time for changes, change failure rate and time to restore service.

**Purpose.** These measures show how quickly and safely teams deliver change, and they are correlated with organizational performance.

**What it includes.** The four metrics collected automatically from delivery pipelines and incident management. Aggregation by domain and value stream. Later DORA reports, which refine and extend these measures. Comparison over time rather than ranking of teams.

**Why it is needed.** Architecture is one of the main determinants of delivery performance. Tightly coupled architectures force coordinated releases and slow everyone down; loosely coupled ones allow teams to deploy independently. The *Accelerate* research found loosely coupled architecture to be among the strongest predictors of continuous delivery.

<a id="sec_21_3_2"></a>

### 21.3.2 Flow Metrics

**Definition.** Flow metrics, defined by Mik Kersten in *Project to Product*, measure the flow of business value through technology value streams: flow velocity, flow time, flow load, flow efficiency and flow distribution.

**Purpose.** They connect delivery to business value and show where work waits.

**What it includes.** Flow items of four types: features, defects, risks and debt. Flow distribution showing the balance among them. Flow time from start to delivery. Flow efficiency as the share of time spent in active work. Flow load as work in progress.

**Why it is needed.** Delivery metrics show speed within teams; flow metrics show speed across the value stream, including waiting for other teams, approvals and environments. Architecture dependencies show up as waiting time, which flow metrics make visible.

<a id="sec_21_3_3"></a>

### 21.3.3 Enterprise-Level Lead Times

**Definition.** Enterprise lead times measure the time from an approved business need to its realization, crossing portfolio, architecture, delivery and adoption.

**Purpose.** They show the whole journey of change, beyond what any single team controls.

**What it includes.** Approval-to-start lead time, which reflects portfolio and governance processes. Start-to-deploy lead time, which reflects delivery and architecture. Deploy-to-adoption time, which reflects change management. Lead time for changes that cross several products, which reflects coupling.

**Why it is needed.** Teams can deploy daily while business changes still take months, because the delays are in funding, governance or coordination. Enterprise lead times reveal where the real bottlenecks are, and architecture governance is sometimes one of them.

<a id="sec_21_3_4"></a>

### 21.3.4 Dependency and Coordination Measures

**Definition.** Dependency measures quantify how much teams depend on each other to deliver change.

**Purpose.** They provide direct evidence of architectural coupling at organizational level.

**What it includes.** Share of changes that require coordinated releases across teams. Number of cross-team dependencies per planning cycle. Number of teams involved in typical business changes. Waiting time attributable to other teams. Trends after architectural changes such as the introduction of APIs.

**Why it is needed.** Coupling that does not appear in architecture diagrams appears in planning meetings. Measuring dependencies shows whether decoupling efforts are working and where they are needed next.

<a id="sec_21_3_5"></a>

### 21.3.5 Reliability Measures

**Definition.** Reliability measures track the availability and recoverability of services, especially important business services, against their objectives and impact tolerances.

**Purpose.** They show whether speed is being achieved without sacrificing stability.

**What it includes.** Service level objectives and error budgets for key services. Incidents by severity and their causes. Recovery times compared with impact tolerances (<a href="ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">Chapter 15</a>). Results of scenario tests. Incidents caused by changes, which link to the change failure rate.

**Why it is needed.** Measures of speed without measures of stability encourage risky change. Reporting both together shows whether the architecture supports fast and safe change, which is the combination that research links to high performance.

<a id="sec_21_3_6"></a>

### 21.3.6 Using Delivery Measures in Architecture Decisions

**Definition.** Delivery-informed architecture uses delivery, flow and reliability data to identify architectural constraints and to evaluate the effect of architecture changes.

**Purpose.** It turns delivery data into an input for the architecture roadmap.

**What it includes.** Analysis of slow value streams to find architectural causes, such as shared databases or legacy interfaces. Before-and-after comparisons when architecture changes are made. Targets for delivery improvements included in the business cases of architecture investments (<a href="ch17-investment-portfolio-and-value-management.md#sec-investment-value">Chapter 17</a>).

**Why it is needed.** Architects often argue for decoupling on principle. Delivery data makes the case concrete: this change took ten weeks because five teams had to coordinate. Showing the improvement after decoupling builds credibility for the next investment.

**Example.** The reference retailer collected the four key delivery metrics from all pipelines and reported them by domain. Approval-to-start lead time fell from nine to six weeks after the governance redesign (<a href="ch18-enterprise-architecture-governance.md#sec-ea-governance">Chapter 18</a>), and lead time for changes crossing storefront and orders fell from about ten weeks to two after the Orders API and the reorganization (<a href="ch20-operating-model-and-organization-design.md#sec-operating-model-organization">Chapter 20</a>).

> [!WARNING]
>
> ### Common Pitfall
>
> Ranking teams by delivery metrics. The enterprise publishes a league table of teams by deployment frequency. Teams split deployments to rise in the table, and teams working on legacy systems are blamed for constraints they did not create. Use delivery metrics to find systemic constraints and to track improvement over time, not to compare teams.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the level at which to report delivery measures.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Team level, for teams only | Teams are learning to improve their own delivery | Safe and useful to teams; no enterprise view |
> | Domain or value stream level | Architecture and portfolio decisions need evidence | Reveals systemic constraints; needs aggregation rules |
> | Enterprise level summary | Board and executive reporting | Simple trend; hides variation and causes |

The *Software Architecture Handbook* relates delivery performance to the architecture of a single system in [Section 24.4](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch24-socio-technical-architecture.md#sec-delivery-performance).

<a id="sec-portfolio-health"></a>

## 21.4 Portfolio Health Measures

The state of the estate is the most direct long-term evidence of enterprise architecture’s effect. Portfolio health measures track whether the estate is becoming simpler, more current, cheaper to run and less risky. <a href="#fig-21-4">Figure 21.4</a> shows the dimensions of portfolio health.



<a id="fig-21-4"></a>

![Dimensions of portfolio health](../../assets/diagrams/rendered/ch21-portfolio.png)

*Figure 21.4: Dimensions of portfolio health*



<a id="sec_21_4_1"></a>

### 21.4.1 Simplicity Measures

**Definition.** Simplicity measures assess the structural complexity of the estate: how many applications, interfaces, platforms and technologies it contains relative to the capabilities it supports.

**Purpose.** They track progress towards a simpler estate that is cheaper and faster to change.

**What it includes.** Total applications and applications per capability (<a href="ch11-application-portfolio-management.md#sec-application-portfolio-management">Chapter 11</a>). Capabilities with three or more applications. Interfaces per application and the share of point-to-point interfaces (<a href="ch12-enterprise-integration-and-api-strategy.md#sec-enterprise-integration-api">Chapter 12</a>). Integration platforms. Technology products and versions per category (<a href="ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards">Chapter 13</a>).

**Why it is needed.** Complexity accumulates silently and raises the cost of every change. Simplicity measures make it visible and allow the enterprise to set and track reduction targets.

<a id="sec_21_4_2"></a>

### 21.4.2 Currency and Debt Measures

**Definition.** Currency measures assess how up to date the estate is, and debt measures assess the accumulated technical debt that will require future effort.

**Purpose.** They show the enterprise’s exposure to end-of-support and obsolescence risks.

**What it includes.** Share of technology instances beyond or near end of support. Applications reaching end of support within three years. Size and age of the technical debt register. Share of capacity spent on debt. Trends over time and progress against remediation plans.

**Why it is needed.** End of support is a predictable risk that is often ignored until it becomes urgent. Currency measures give the portfolio early warning and justify remediation before it becomes an emergency.

<a id="sec_21_4_3"></a>

### 21.4.3 Cost Measures

**Definition.** Cost measures express the cost of the estate in relation to the business, through unit costs, run-versus-change ratios and costs by capability.

**Purpose.** They show whether the estate is becoming more efficient as the business grows.

**What it includes.** Technology cost per unit of business output, such as cost per order. Run cost as a share of the total technology budget. Cost per capability compared with strategic importance (<a href="ch17-investment-portfolio-and-value-management.md#sec-investment-value">Chapter 17</a>). Cloud unit costs (<a href="ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy">Chapter 14</a>). Savings from retirements and consolidations.

**Why it is needed.** Absolute technology spending can rise for good reasons, such as growth or new capabilities. Unit costs and ratios show whether the architecture is becoming more efficient, which is the question executives actually care about.

<a id="sec_21_4_4"></a>

### 21.4.4 Risk and Resilience Measures

**Definition.** Portfolio risk measures track the architectural risks in the estate, such as single points of failure, open exceptions and dependencies on concentrated suppliers.

**Purpose.** They show whether the estate’s risk is within the enterprise’s appetite.

**What it includes.** Important business services within their impact tolerances in tests (<a href="ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">Chapter 15</a>). Open vulnerabilities in important services. Open architecture exceptions and their age (<a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>). Concentration of important services on single providers or locations. Share of controls with automated evidence.

Coverage of the AI inventory: the share of AI systems with an owner, a risk tier and the controls their tier requires, reported with the number of unapproved tools found since the last review (<a href="ch22-enterprise-ai-strategy-and-governance.md#sec_22_2_1">Section 22.2.1</a>).

**Why it is needed.** Risk measures give the board a view of technology risk in architecture terms and show how architecture decisions reduce or increase it.

<a id="sec_21_4_5"></a>

### 21.4.5 Strategic Alignment Measures

**Definition.** Alignment measures assess how well investment and the estate support the strategy, for example the share of investment directed to differentiating capabilities.

**Purpose.** They show whether the estate is moving in the direction the strategy requires.

**What it includes.** Investment by capability classification. Maturity improvements in capabilities targeted by the strategy (<a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">Chapter 8</a>). Progress of outcomes in the motivation model (<a href="ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">Chapter 7</a>). Share of the roadmap delivered as planned. Investment mix across run, grow and transform (<a href="ch17-investment-portfolio-and-value-management.md#sec-investment-value">Chapter 17</a>).

**Why it is needed.** An estate can become simpler and cheaper while still failing to support the strategy. Alignment measures add the “right direction” test to the “better state” test of other health measures.

<a id="sec_21_4_6"></a>

### 21.4.6 Visualizing Portfolio Health

**Definition.** Portfolio health visualization presents health measures in forms that executives and domain leaders can read quickly, such as capability heat maps, trend charts and domain dashboards.

**Purpose.** It makes the state of the estate visible to the people who can change it.

**What it includes.** Capability maps coloured by health dimensions. Trend charts of key measures against targets. Domain dashboards with the same structure for comparison. Drill-down from the enterprise view to applications and owners. Publication in the architecture portal.

**Why it is needed.** Portfolio data that sits in the repository changes nothing. Clear visual presentations, connected to owners, turn data into conversations and decisions.

<a id="sec_21_4_7"></a>

### 21.4.7 Data Sources and Automation

**Definition.** Measurement data sources are the systems from which portfolio health measures are collected, such as the architecture repository, the CMDB, cost management tools, delivery pipelines, vulnerability scanners and incident management.

**Purpose.** They allow measures to be collected automatically, consistently and often.

**What it includes.** A shared application identifier across all sources (<a href="ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-adjacent-frameworks">Chapter 4</a>). Automated extraction into the repository or a reporting data product. Data quality checks before publication. A documented definition, source and owner for each measure. Refresh cycles matched to the reporting cadence.

**Why it is needed.** Measures collected manually for each report are expensive, inconsistent and easy to manipulate. Automated collection from operational sources makes them cheap, comparable over time and harder to game, and it frees architects to analyse rather than compile.

**Example.** The reference retailer tracked applications (150 at the start, target about 118 in three years), capabilities with three or more applications (11 at the start), integration platforms (four to three), database products and versions (nine and 23 to six and 11), technology cost per order and important services within tolerance. Domain dashboards showed the same measures for each domain.

> [!WARNING]
>
> ### Common Pitfall
>
> Counting applications as the goal. The practice sets a target number of applications and celebrates every retirement, while costs, interfaces and risks barely change because the retired applications were small. Combine counts with cost, interface and risk measures, so that simplification is measured by its effect.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the main portfolio health measure for executives.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Application and interface counts | Rationalization is the main strategic goal | Simple; can be gamed or misread |
> | Unit technology cost | Efficiency is the main concern | Business-relevant; affected by volume changes |
> | Composite health index per capability | Several dimensions matter equally | Balanced; harder to explain |

The *Solutions Architecture Handbook* describes how to measure an internal platform in [Section 17.9](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch17-platform-architecture.md#sec_17_9).

<a id="sec-measures-without-gaming"></a>

## 21.5 Using Measures Without Gaming Them

Every measure changes behaviour. Measures that become targets invite optimization of the number rather than of the work. Architects who design measurement systems must anticipate these effects and design against them. <a href="#fig-21-5">Figure 21.5</a> shows the paired measures that keep architecture measures from being gamed.



<a id="fig-21-5"></a>

![Paired measures that keep architecture measures from being gamed](../../assets/diagrams/rendered/ch21-gaming.png)

*Figure 21.5: Paired measures that keep architecture measures from being gamed*



<a id="sec_21_5_1"></a>

### 21.5.1 Goodhart’s and Campbell’s Laws

**Definition.** Goodhart’s law, often paraphrased as “when a measure becomes a target, it ceases to be a good measure”, and Campbell’s law, which states that quantitative indicators used for social decision making become subject to corruption pressures, describe the tendency of measures to be distorted.

**Purpose.** They help architects understand why well-intended measures produce unintended behaviour.

**What it includes.** Examples such as teams splitting deployments to raise deployment frequency, applications merged in the repository to reduce the count, or exceptions closed by extending their dates. The recognition that distortion is a predictable response to incentives, not a moral failure.

**Why it is needed.** Measurement systems designed without considering these effects reward the wrong behaviour. Anticipating them leads to better design.

<a id="sec_21_5_2"></a>

### 21.5.2 Paired and Balanced Measures

**Definition.** Paired measures combine indicators that would be gamed in opposite directions, so that improving one at the expense of the other becomes visible.

**Purpose.** They make gaming harder and give a truer picture of performance.

**What it includes.** Speed paired with stability, such as deployment frequency with change failure rate. Count paired with cost, such as applications retired with run cost reduced. Coverage paired with quality, such as reviews completed with satisfaction. Exceptions closed paired with exceptions extended.

**Why it is needed.** Single measures can almost always be improved in ways that do not reflect real improvement. Pairs reveal trade-offs and encourage genuine progress.

<a id="sec_21_5_3"></a>

### 21.5.3 Measures for Learning, Not Judgement

**Definition.** Learning-oriented measurement uses measures to understand the system and decide what to improve, rather than to reward or punish individuals and teams.

**Purpose.** It reduces the incentive to game measures and keeps them honest.

**What it includes.** Measures reviewed by the teams that produce them. Discussions of causes rather than rankings. Separation of improvement measures from individual performance evaluation. Transparency about how measures are used.

**Why it is needed.** When measures affect pay, promotion or funding directly, people optimize them. When they are used to learn, people want them to be accurate. The *Accelerate* research and the <span data-source="dora-research-program">DORA</span> programme recommend this approach for delivery metrics.

<a id="sec_21_5_4"></a>

### 21.5.4 Qualitative Evidence

**Definition.** Qualitative evidence consists of stories, interviews, case studies and observations that complement quantitative measures.

**Purpose.** It explains why measures change and captures effects that numbers miss.

**What it includes.** Short case stories of decisions influenced by architecture. Interviews with stakeholders about the practice’s value. Post-implementation reviews. Examples of avoided costs or risks. Quotations from executives and teams in reports.

**Why it is needed.** Many of architecture’s most important effects, such as a bad investment avoided or a better option discovered, do not appear in measures. Well-documented stories make them visible and are often more persuasive to executives than numbers.

<a id="sec_21_5_5"></a>

### 21.5.5 Reviewing and Retiring Measures

**Definition.** Measure lifecycle management is the periodic review of the measurement set to add, change or retire measures as goals and behaviour change.

**Purpose.** It keeps the measurement system relevant and limits gaming over time.

**What it includes.** A yearly review of each measure: is it still useful, is it being gamed, is it cheap to collect? Retirement of measures that have achieved their purpose. Replacement of gamed measures with better ones. Documentation of each measure’s definition, source and owner.

**Why it is needed.** Measurement systems tend to grow and fossilize. Regular review keeps them small, relevant and trusted.

<a id="sec_21_5_6"></a>

### 21.5.6 Communicating Architecture Value

**Definition.** Value communication is the regular presentation of architecture’s contribution to sponsors and stakeholders, combining measures, stories and plans.

**Purpose.** It sustains support and funding for the practice.

**What it includes.** A quarterly scorecard with commentary. A yearly report on the practice’s achievements, linked to strategic outcomes. Stories of specific decisions and their effects. Honest reporting of what did not work. Plans for the coming year.

**Why it is needed.** Architecture’s value is easily forgotten when its effects are indirect. Regular, honest communication keeps it visible and builds the trust that allows the practice to influence decisions.

**Example.** The reference retailer paired applications retired with run cost reduced and interfaces retired, paired review lead time with satisfaction and paired exceptions closed with exceptions extended. Each quarterly scorecard included one short case story of a decision that architecture had changed.

> [!WARNING]
>
> ### Common Pitfall
>
> The target that rewrites reality. A bonus is tied to reducing the number of open exceptions, and the number falls because exceptions are closed with new ones raised under different names. Use paired measures, keep improvement measures separate from individual rewards and audit a sample of the underlying records.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how measures are used.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Measures for learning only | Building a culture of improvement | Honest data; weaker accountability |
> | Measures as targets with paired controls | Specific outcomes must be achieved | Clear focus; some gaming remains |
> | Measures linked to rewards | Rarely, for outcome measures that are hard to game | Strong incentives; high risk of distortion |

<a id="sec-measuring-worked-example"></a>

## 21.6 Worked Example — An Architecture Scorecard for the Board

*In practice:* At the end of the first year of the strategy, the reference retailer’s technology committee asked the chief architect to show what the architecture practice had delivered and how the board could track the estate’s health. The previous report had listed reviews completed and models published, and the committee had found it unhelpful.

**Context and constraints.** The repository was at 93 percent completeness. Delivery metrics were collected from pipelines. Cost data was allocated to applications. The board met quarterly and wanted no more than one page on architecture. The practice had eight architects.

**Step 1 — Logic model.** The practice mapped its inputs, activities, outputs, use and outcomes, and chose to report only use and outcomes to the board, keeping service measures for the practice’s own management.

**Step 2 — Perspectives.** Four perspectives were chosen: strategic outcomes, portfolio health, delivery and resilience, and practice health. Each had three to five measures, for sixteen in total.

**Step 3 — Pairing.** Each measure likely to be gamed was paired: applications retired with run cost and interfaces retired, deployment frequency with change failure rate, exceptions closed with exceptions extended.

**Step 4 — Targets and trends.** Targets came from the strategy and the roadmap. The scorecard showed trends over the last four quarters and a short commentary for each perspective.

**Step 5 — Stories.** Each scorecard included one case story, such as the option analysis that moved the ERP replacement forward after the TCO review (<a href="ch17-investment-portfolio-and-value-management.md#sec-investment-value">Chapter 17</a>).

**Step 6 — Automation.** All measures except the case story were extracted automatically from the repository, cost management, pipelines and incident management into a reporting data product, so that the scorecard could be produced in a day.

**Alternatives considered.** A single composite architecture index was rejected because the committee would not be able to see what drove it. A report by domain was kept for domain leaders but not used for the board.

**Failure scenario.** In the second quarter, the application count fell faster than expected. A sample audit found that two domains had merged related applications into single repository entries to reduce the count. The entries were restored, the scorecard replaced “applications retired” with “applications switched off with infrastructure removed”, and repository merges were added to the conventions’ review rules.

**Outcome.** The committee adopted the scorecard as its standing technology health report. After two years, the estate had 131 applications on its way to about 118, ACMM characteristics had risen to level 3 for most dimensions, and the practice’s budget was renewed with one additional architect for data.

<a id="tbl-21-2"></a>



Table 21.2: Reference retailer architecture measurement facts

| Fact | Value |
|:---|:---|
| Scorecard | 4 perspectives, 16 measures, quarterly, one page |
| ACMM | ~level 2 at start (business linkage and IT investment at 1) → level 3 for most characteristics in 2 years |
| Architecture service measures | Brief lead time 10 → 8 days; 92% of initiatives with a brief; satisfaction 4.2/5 |
| Repository | 93% complete; ~140 readers per month |
| Applications | 150 → 131 after 2 years (target ~118 in 3 years) |
| Capabilities with 3+ applications | 11 at start |
| Paired measures | Retired apps with run cost and interfaces; deployment frequency with change failure rate; exceptions closed with extended |
| Gaming found | Repository merges in 2 domains; measure redefined as switched off with infrastructure removed |
| Practice | 8 architects; +1 data architect after renewal |



> [!NOTE]
>
> ### Review Checklist — Measuring Enterprise Architecture
>
> - The practice has assessed its maturity with a recognized model and set targets by need.
> - Maturity results are discussed with stakeholders and linked to an improvement plan.
> - Measures cover service, use and outcomes, not only activity and outputs.
> - Service measures include lead time, coverage and satisfaction.
> - Use measures show how much architecture shapes investment and design decisions.
> - Outcome measures are traced to the architecture decisions that enabled them.
> - Repository quality is measured, because other measures depend on it.
> - Delivery and flow measures are collected automatically and aggregated by domain.
> - Enterprise lead times cover approval, delivery and adoption.
> - Dependency measures show the coordination cost of the architecture.
> - Speed measures are paired with reliability measures.
> - Portfolio health covers simplicity, currency, cost, risk and alignment.
> - Health measures are visualized by capability and domain with named owners.
> - Measures likely to be gamed are paired and their records sampled.
> - Improvement measures are kept separate from individual rewards.
> - The scorecard combines measures with case stories and is reviewed yearly.

<a id="sec_21_7"></a>

## 21.7 Chapter Review

<a id="sec_21_7_1"></a>

### 21.7.1 Key Takeaways

- Maturity models such as ACMM or COBIT give a structured assessment, but outcomes matter more than levels.
- Enterprise architecture indicators measure services, use and influence, and outcomes; only the last show value.
- Delivery and flow measures are reported at domain or value stream level, where they can drive decisions.
- Portfolio health is shown to executives through measures such as unit technology cost and health per capability.
- Measures used as targets get gamed; pair each target with a control measure and audit samples of the data.

<a id="sec_21_7_2"></a>

### 21.7.2 Review Questions

1.  When is a public maturity model useful, and when should a practice measure outcomes only (<a href="#sec-ea-maturity">Section 21.1</a>)?
2.  How do service, use and influence, and outcome measures differ, and which show the value of enterprise architecture (<a href="#sec-ea-indicators">Section 21.2</a>)?
3.  At what level should delivery measures be reported, and why not enterprise-wide only (<a href="#sec-delivery-flow-measures">Section 21.3</a>)?
4.  How can measures be used without gaming them (<a href="#sec-measures-without-gaming">Section 21.5</a>)?
5.  In the board scorecard example, why was a single composite index rejected, and how did the team discover that two domains had gamed the application count (<a href="#sec-measuring-worked-example">Section 21.6</a>)?

<a id="sec_21_8"></a>

## 21.8 Further Reading

<!-- library:further-reading ch21 -->

- Forsgren, N., Humble, J. and Kim, G. *Accelerate: The Science of Lean Software and DevOps*. IT Revolution, 2018. Delivery performance measures and their relationship to architecture and culture.
- Kersten, M. *Project to Product*. IT Revolution, 2018. Flow metrics and the flow framework.
- The Open Group. *The TOGAF Standard, 10th Edition: Series Guides*. The Open Group, 2025. Architecture maturity models, including the Architecture Capability Maturity Model.
- ISACA. *COBIT 2019 Framework: Governance and Management Objectives*. 2018. Capability levels and APO03 (Managed Enterprise Architecture).
- Kotusev, S. *The Practice of Enterprise Architecture: A Modern Approach to Business and IT Alignment*. SK Publishing, 2nd edition, 2021. What successful practices have in common and the limits of maturity models.
- Kaplan, R. S. and Norton, D. P. *The Balanced Scorecard: Translating Strategy into Action*. Harvard Business School Press, 1996. Balanced performance measurement.
- Ciceri, C., Farley, D., Ford, N., Harmel-Law, A., Keeling, M., Lilienthal, C., Rosa, J., von Zitzewitz, A., Weiss, R. and Woods, E. *Software Architecture Metrics*. O’Reilly, 2022. Measures and fitness functions for architecture.
- DORA. *State of AI-assisted Software Development*. Google Cloud, 2025. Delivery performance and the effect of AI assistance on it.

<!-- /library -->

- *Solutions Architecture Handbook*, [Chapter 17](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch17-platform-architecture.md): platform architecture and its measures.
- *Software Architecture Handbook*, [Chapter 24](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch24-socio-technical-architecture.md): delivery performance and socio-technical design of a single system.
- This chapter in the security trilogy: *Security Architecture Handbook*, [Chapter 23, Measuring and Evolving Security Architecture](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch23-measuring-and-evolving-security-architecture.md#sec-measuring-evolving).

---

← [20. Operating Model and Organization Design](ch20-operating-model-and-organization-design.md) · [Contents](../../README.md) · [22. Enterprise AI Strategy and Governance](ch22-enterprise-ai-strategy-and-governance.md) →
