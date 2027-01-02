← [16. Gap Analysis, Roadmaps and Transition Architectures](ch16-gap-analysis-roadmaps-and-transition-architectures.md) · [Contents](../../README.md) · [18. Enterprise Architecture Governance](ch18-enterprise-architecture-governance.md) →

<a id="sec-investment-value"></a>

# 17. Investment, Portfolio and Value Management

Architecture changes the enterprise only when money and people are spent on it. Roadmaps and transition architectures become real through investment decisions: which initiatives are funded, in what order, with what expected value, and whether that value is actually realized. Enterprise architects are not the owners of these decisions, but they hold information that makes them better: how initiatives relate to capabilities and outcomes, what they will really cost over their life, which options are architecturally sound and which create debt. This chapter explains business cases for architecture, prioritization and portfolio balancing, value realization and benefits tracking, total cost of ownership at enterprise scale, and the move from project funding to product and lean portfolio funding. The economics of a single solution are covered in the companion books.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Architecture recommendations are ignored because they are not expressed in financial terms.
> - The portfolio funds more initiatives than the enterprise can deliver.
> - Nobody can say whether last year’s investments delivered their promised benefits.
> - Cost comparisons between options ignore operating, change and exit costs.
> - The enterprise is moving from projects to products and needs a new funding model.

> [!TIP]
>
> ### Key Takeaway
>
> Express architecture options as business cases with costs, benefits and risks over the full life, prioritize the portfolio against strategy and capacity rather than by advocacy, track benefits with named owners after delivery, compare options by total cost of ownership including business-side and exit costs, and choose a funding model that matches how the enterprise delivers change.

<a id="sec-business-cases"></a>

## 17.1 Business Cases for Architecture

A business case is how an investment is argued and decided. Architecture contributes to business cases in two ways: it shapes the options that the business case compares, and it argues for investments whose value is structural, such as integration platforms, data products or debt reduction, which are hard to justify one project at a time. <a href="#fig-17-1">Figure 17.1</a> traces the path from outcome gap to investment decision.



<a id="fig-17-1"></a>

![From outcome gap to investment decision](../../assets/diagrams/rendered/ch17-business-case.png)

*Figure 17.1: From outcome gap to investment decision*



<a id="sec_17_1_1"></a>

### 17.1.1 Anatomy of a Business Case

**Definition.** A business case is a structured argument for an investment, stating the problem or opportunity, the options considered, the expected costs, benefits and risks of each option, and a recommendation.

**Purpose.** It allows decision makers to compare investments on a common basis and to hold the initiative accountable for what it promised.

**What it includes.** The strategic context and the outcome gap addressed (<a href="ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">Chapter 7</a>). Options, always including “do nothing” or “do minimum”. Costs over the investment’s life, benefits with their measures and owners, risks and their treatments. Architecture fit, including principles applied and exceptions needed. A recommendation and a plan for benefits tracking.

**Why it is needed.** Investment decisions without a business case are decided by advocacy. A business case does not guarantee a good decision, but it makes the assumptions visible and testable after the fact. For architects, it is the format in which most investment conversations take place.

<a id="sec_17_1_2"></a>

### 17.1.2 Options Analysis

**Definition.** Options analysis is the identification and comparison of alternative ways to close a gap, such as build, buy, reuse, extend, outsource or defer, each assessed against the same criteria.

**Purpose.** It prevents the business case from becoming a justification of a solution chosen in advance.

**What it includes.** Three to five genuine options. Criteria agreed before evaluation: cost, benefit, risk, time to value, architecture fit and reversibility. Use of enterprise principles, such as “buy for parity, build for differentiation” (<a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>), to shape the option set. Explicit statement of what each option leaves unsolved.

**Why it is needed.** Many business cases present one real option and two straw men. Architects add value by bringing realistic alternatives, including reuse of existing capabilities, which the sponsoring team often does not see.

<a id="sec_17_1_3"></a>

### 17.1.3 Quantifying Architectural Value

**Definition.** Quantifying architectural value is the translation of structural benefits, such as reduced coupling, fewer platforms or better data quality, into measurable business effects such as cost, speed, risk or revenue.

**Purpose.** It lets structural investments compete with feature investments on comparable terms.

**What it includes.** Cost avoided, such as licences and support for retired applications. Cost of delay reduced, such as faster delivery of future changes through reusable APIs. Risk reduced, expressed as expected loss or as compliance with impact tolerances. Revenue enabled, such as new channels made possible. The Cost Benefit Analysis Method (CBAM) of the Software Engineering Institute, which Nord and colleagues integrated with ATAM, offers a structured way to weigh architectural strategies by utility and cost.

**Why it is needed.** “Better architecture” is not a benefit that a finance committee can fund. Expressing benefits in the committee’s terms, with honest ranges, is the difference between a principle that is admired and an investment that is made.

<a id="sec_17_1_4"></a>

### 17.1.4 Business Cases for Platforms and Shared Capabilities

**Definition.** A platform business case argues for an investment whose value comes from many future consumers, such as an integration platform, a data platform or a landing zone.

**Purpose.** It overcomes the problem that no single initiative can justify the cost of a shared capability.

**What it includes.** A demand forecast based on the roadmap: which work packages will consume the platform and when. The cost of each consumer building its own alternative. Adoption assumptions and the measures that will test them. A staged investment, with the first stage justified by committed consumers and later stages released as adoption grows.

**Why it is needed.** Shared capabilities are underfunded when each project pays only for itself, and overbuilt when they are funded without committed consumers. A staged business case tied to the roadmap balances the two risks.

<a id="sec_17_1_5"></a>

### 17.1.5 The Architect’s Role in Business Cases

**Definition.** The architect’s role in business cases is to provide the structural, cost and risk information that the sponsor and finance cannot produce alone, and to give an independent view of architecture fit.

**Purpose.** It makes architecture part of the decision rather than a review after the decision is taken.

**What it includes.** Contributing options and their architectural consequences. Estimating total cost of ownership (<a href="#sec-total-cost-ownership">Section 17.4</a>). Identifying dependencies with other initiatives and with the roadmap. Stating the architecture fit in a short, standard section of the business case template. Advising the investment committee, without owning the decision.

**Why it is needed.** If architects only review business cases after approval, their findings arrive when the money is already committed. Embedding a standard architecture section in the template brings their view to the moment it matters at almost no cost.

**Example.** The reference retailer added a one-page architecture section to its business case template: capabilities affected, options considered, principles applied or excepted, total cost of ownership over five years and dependencies on the roadmap. The integration platform’s business case was staged: the first stage was justified by the twelve API products committed in year 1, and the second stage was released when event streams reached an average of four consumers each.

> [!WARNING]
>
> ### Common Pitfall
>
> The business case written to be approved. The preferred solution is chosen first, the benefits are inflated to clear the hurdle rate and no one is named to deliver them. Require genuine options, named benefit owners and a commitment to measure benefits after delivery.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the depth of business case for an investment.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Full business case with options and life-cycle costs | Large, hard-to-reverse investment | Well-founded; slow and costly to prepare |
> | Lean business case with hypotheses and measures | Product investments that can be stopped early | Fast; relies on disciplined measurement |
> | Staged platform business case | Shared capability with uncertain adoption | Limits risk; requires reviews at each stage |

The *Solutions Architecture Handbook* compares solution options by cost and benefit in [Section 18.2](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch18-architecture-evolution-and-economics.md#sec_18_2).

<a id="sec-prioritization"></a>

## 17.2 Prioritization and Portfolio Balancing

Demand for change always exceeds the capacity to deliver it. Portfolio management decides which initiatives proceed, and architecture contributes the structural view: which investments advance the target, which depend on each other and whether the portfolio as a whole is balanced. <a href="#fig-17-2">Figure 17.2</a> shows how the portfolio is prioritized and balanced.



<a id="fig-17-2"></a>

![Prioritizing and balancing the portfolio](../../assets/diagrams/rendered/ch17-prioritization.png)

*Figure 17.2: Prioritizing and balancing the portfolio*



<a id="sec_17_2_1"></a>

### 17.2.1 Portfolio Management Basics

**Definition.** Investment portfolio management is the continuous process of selecting, prioritizing, balancing and monitoring the set of change initiatives in which the enterprise invests, as described in standards such as the PMI’s portfolio management standard and in COBIT’s management objective APO05 (Managed Portfolio).

**Purpose.** It ensures that the enterprise spends its change budget on the initiatives that best serve its strategy within its capacity.

**What it includes.** An inventory of proposed and active initiatives. Selection criteria and a scoring method. Periodic reviews that start, continue, change or stop initiatives. Links to the budget cycle and to the enterprise roadmap. Reporting of portfolio health to the executive.

**Why it is needed.** Without portfolio management, initiatives are approved one by one, and the total exceeds what the enterprise can absorb. Work in progress grows, everything slows and the most strategic initiatives compete with pet projects for the same people.

<a id="sec_17_2_2"></a>

### 17.2.2 Scoring and Prioritization Methods

**Definition.** Prioritization methods are the techniques used to rank initiatives, such as weighted scoring, cost of delay, weighted shortest job first (WSJF) and value-versus-effort matrices.

**Purpose.** They make the basis of ranking explicit and repeatable.

**What it includes.** Weighted scoring against strategic outcomes, risk reduction, compliance and architecture fit. Cost of delay, which estimates the value lost per period of delay. WSJF, used in SAFe, which divides cost of delay by job size. Mandatory items, such as regulatory deadlines and end of support, handled outside the ranking. Sensitivity checks to show whether small changes in scores change the order.

**Why it is needed.** Every method has weaknesses, but an explicit method can be challenged and improved, while an implicit one cannot. Cost of delay in particular shifts the conversation from “is this valuable?” to “what does waiting cost?”, which favours early delivery of smaller increments.

<a id="sec_17_2_3"></a>

### 17.2.3 Architecture Criteria in Prioritization

**Definition.** Architecture criteria are the scoring factors that reflect structural value and risk: contribution to the target architecture, reduction of complexity or debt, reuse of shared capabilities and dependency position on the roadmap.

**Purpose.** They ensure that the portfolio considers the long-term shape of the estate, not only the short-term value of each initiative.

**What it includes.** A small number of criteria with clear scoring guidance, such as “retires at least one application” or “uses a paved road”. A dependency bonus for initiatives on the critical path of the roadmap. A penalty for initiatives that need architecture exceptions without a remediation date. Architects scoring these criteria, and business owners scoring business value.

**Why it is needed.** Portfolios scored only on business value systematically underinvest in enabling work, then find that their high-value initiatives are blocked by missing foundations. Including architecture criteria with a modest weight corrects the bias without letting architecture dominate the ranking.

<a id="sec_17_2_4"></a>

### 17.2.4 Portfolio Balancing

**Definition.** Portfolio balancing is the deliberate distribution of investment across categories, such as run, grow and transform, across domains and across risk levels.

**Purpose.** It ensures that the portfolio as a whole reflects strategy, even when each initiative is ranked individually.

**What it includes.** Target ratios agreed with the executive, for example the share of change spend on transformation. Views of investment by capability, highlighting differentiating capabilities that receive too little and commodity capabilities that receive too much. A balance of short- and long-payback initiatives. Capacity checks for scarce teams and platforms.

**Why it is needed.** Ranking produces a list; balancing produces a portfolio. Without explicit ratios, the portfolio drifts towards maintenance and small enhancements, because they are always easier to justify than transformation.

<a id="sec_17_2_5"></a>

### 17.2.5 Limiting Work in Progress

**Definition.** Limiting work in progress (WIP) at portfolio level means starting new initiatives only when capacity is freed by completed or stopped ones.

**Purpose.** It reduces lead time and increases the rate at which value is delivered.

**What it includes.** An explicit limit on the number of active initiatives per value stream or domain. A visible portfolio kanban from idea to done. Stop decisions as normal outcomes of portfolio reviews. Measures of flow, such as Mik Kersten’s flow time and flow load from *Project to Product*.

**Why it is needed.** Starting everything at once spreads people thin and makes every initiative late. Flow research and lean practice show that fewer active initiatives finish sooner. Architects support WIP limits by identifying which initiatives depend on each other and should therefore not start together.

<a id="sec_17_2_6"></a>

### 17.2.6 Rebalancing During the Year

**Definition.** Portfolio rebalancing is the adjustment of funding and priorities between planning cycles in response to new information: changes in strategy, delivery progress, realized benefits or external events.

**Purpose.** It keeps the portfolio aligned with reality rather than with the assumptions of the last budget round.

**What it includes.** Quarterly portfolio reviews that compare progress and leading indicators with plan. Rules for moving funds between initiatives or value streams without a full budget cycle. A small strategic reserve for unplanned demands, such as an acquisition or a new regulation. Impact analysis from the repository and the dependency map before any initiative is stopped or accelerated.

**Why it is needed.** Annual budgets fix decisions for twelve months in an environment that changes faster. Enterprises that cannot rebalance either keep funding initiatives that no longer make sense or bypass the portfolio altogether when something urgent arrives. Architects make rebalancing safer by showing what else depends on an initiative before it is cut.

**Example.** The reference retailer’s yearly portfolio cycle received 64 proposals and funded 28, plus mandatory items for end of support and <span data-source="eu-directive-2022-2555">NIS2</span> continuity duties. Architecture criteria carried 20 percent of the score. The investment mix moved from 62 percent run, 25 percent grow and 13 percent transform to a target of 55, 28 and 17 percent over three years, and each value stream was limited to a fixed number of active initiatives.

> [!WARNING]
>
> ### Common Pitfall
>
> Everything is priority one. The portfolio approves every initiative that scores above a threshold, starts them all and finds that none finishes on time. Fund within capacity, limit work in progress and treat stop decisions as a sign of a healthy portfolio.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose a prioritization method.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Weighted scoring | Annual cycle; many heterogeneous proposals | Transparent; scores can be gamed |
> | Cost of delay and WSJF | Flow-based delivery with frequent decisions | Favours small, early increments; estimates are rough |
> | Strategic themes with capacity allocation | Product operating model with value streams | Simple and aligned; less comparison across themes |

<a id="sec-value-realization"></a>

## 17.3 Value Realization and Benefits Tracking

Investment decisions promise benefits; value realization checks whether they arrive. In many enterprises this step is the weakest in the investment cycle, because projects close at go-live and no one is accountable for the outcomes afterwards. <a href="#fig-17-3">Figure 17.3</a> traces the path from outputs to benefits and outcomes.



<a id="fig-17-3"></a>

![From outputs to benefits and outcomes](../../assets/diagrams/rendered/ch17-benefits.png)

*Figure 17.3: From outputs to benefits and outcomes*



<a id="sec_17_3_1"></a>

### 17.3.1 Benefits Management Basics

**Definition.** Benefits management is the identification, planning, tracking and realization of the measurable improvements that an investment is expected to deliver, as described in programme management methods such as MSP.

**Purpose.** It keeps attention on outcomes rather than on outputs, and it provides evidence for future investment decisions.

**What it includes.** A benefits profile for each benefit: description, measure, baseline, target, timing, owner and dependencies. A benefits realization plan. Tracking after delivery, often for one to three years. Reviews that compare realized with expected benefits and record the reasons for differences.

**Why it is needed.** Without benefits management, the enterprise cannot tell which investments worked. It repeats inflated business cases because no one checks them, and it cannot learn which kinds of investment create value.

<a id="sec_17_3_2"></a>

### 17.3.2 Benefits Maps

**Definition.** A benefits map, or benefits dependency network, traces the chain from the outputs of an investment, through the business changes needed to use them, to the benefits and the strategic outcomes they serve.

**Purpose.** It shows that technology alone rarely creates benefits: business change is the step in the middle.

**What it includes.** Outputs such as applications, data products and APIs. Enabling changes, such as new processes, roles and training. Business changes, such as adoption of a new way of working. Benefits with measures. Strategic outcomes from the motivation model (<a href="ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">Chapter 7</a>). Links to the capabilities affected.

**Why it is needed.** Many investments deliver working systems and no benefit, because the business change was never planned or funded. Benefits maps make that dependency visible during the business case and give architects a model that fits naturally in the repository.

<a id="sec_17_3_3"></a>

### 17.3.3 Benefit Owners and Accountability

**Definition.** A benefit owner is the business manager accountable for realizing a benefit, usually the person whose area will change and whose measures will show the result.

**Purpose.** It places accountability where the benefit is created, not with the delivery team that built the output.

**What it includes.** Named owners in the business case. Owners’ agreement to targets before approval. Benefit measures included in the owner’s own performance reporting. Regular benefit reviews chaired by the investment committee or portfolio board.

**Why it is needed.** Delivery teams can build a system, but they cannot make a store network use it. Benefits without a business owner are rarely realized, and benefits owned by IT are rarely believed.

<a id="sec_17_3_4"></a>

### 17.3.4 Measuring and Attributing Benefits

**Definition.** Benefit measurement is the collection of data that shows whether a benefit has occurred, and attribution is the reasoning about how much of the change the investment caused.

**Purpose.** It produces credible evidence of value, which supports learning and future funding.

**What it includes.** Baselines measured before change. Leading indicators that show adoption early and lagging indicators that show financial results. Comparison groups where possible, such as stores migrated versus stores not yet migrated. Explicit treatment of other factors, such as seasonality and market changes. Measures drawn from the same data products used for operations (<a href="ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">Chapter 10</a>).

AI use cases need the same discipline, because their benefits are easy to claim and hard to attribute. Baselines are measured before launch, the experiment states its success threshold in advance, and the decision to scale or stop is taken on the measured result; at the reference retailer, 31 AI use cases were proposed, 12 funded and 6 stopped after their experiments (Sections <a href="ch22-enterprise-ai-strategy-and-governance.md#sec_22_2_3">22.2.3</a> and <a href="ch22-enterprise-ai-strategy-and-governance.md#sec_22_2_6">22.2.6</a>).

**Why it is needed.** Benefits claimed without baselines or comparisons convince no one. Phased migrations offer natural comparison groups, and architects who plan migrations can design them to produce evidence as well as change.

<a id="sec_17_3_5"></a>

### 17.3.5 Learning from Realized Value

**Definition.** Value learning is the use of realized benefit data to improve estimates, prioritization criteria and the architecture itself.

**Purpose.** It turns benefits tracking from an audit into a feedback loop that improves future decisions.

**What it includes.** A record of expected and realized benefits per type of investment. Reference-class data for business cases. Review of prioritization weights when certain kinds of investment consistently over- or underdeliver. Lessons fed into principles and standards. Decisions to stop or redirect initiatives whose leading indicators are poor.

**Why it is needed.** The enterprise that learns which investments create value gets better at choosing them. Without that loop, each business case starts from optimism rather than evidence.

**Example.** The reference retailer built a benefits map for its stock visibility investment: the stock data product and the Stock Availability API (outputs) enabled promising online orders from one stock view and ship-from-store sourcing (business changes), which produced fewer cancellations and faster delivery (benefits) and served the goal of competing on delivery reliability and stock availability. The head of customer operations owned the cancellation benefit; stores migrated early served as the comparison group.

> [!WARNING]
>
> ### Common Pitfall
>
> Benefits that end at go-live. The project closes, the team moves on and the business case’s benefits are never measured. Make benefit tracking part of the investment approval, name a business owner and review realized benefits in the portfolio forum for at least a year after delivery.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to track benefits.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Formal benefits profiles and reviews | Large programmes; regulated or public bodies | Rigorous; administrative effort |
> | Outcome measures in product teams | Product operating model with persistent teams | Continuous and close to work; harder to aggregate |
> | Sample-based post-investment reviews | Many small investments | Proportionate; does not cover every investment |

<a id="sec-total-cost-ownership"></a>

## 17.4 Total Cost of Ownership at Enterprise Scale

Purchase or build cost is usually the smallest part of what a technology choice costs over its life. Total cost of ownership (TCO) brings the full life cycle into view and makes options comparable, but at enterprise scale it must also cover shared platforms, business-side costs and the cost of leaving. <a href="#fig-17-4">Figure 17.4</a> shows the components of total cost of ownership.



<a id="fig-17-4"></a>

![Components of total cost of ownership](../../assets/diagrams/rendered/ch17-tco.png)

*Figure 17.4: Components of total cost of ownership*



<a id="sec_17_4_1"></a>

### 17.4.1 TCO Components

**Definition.** Total cost of ownership is the sum of all costs incurred to acquire, operate, change and eventually retire a technology asset over its expected life.

**Purpose.** It allows fair comparison between options with different cost profiles, such as a low-cost purchase with high operating costs and a higher upfront investment with lower running costs.

**What it includes.** Acquisition and build: licences, subscriptions, development and implementation. Run: infrastructure, hosting, support, operations and security. Change: upgrades, enhancements and integration maintenance. Business-side costs: user time, training, manual workarounds and data corrections. Exit: data migration, contract termination and decommissioning.

The components of total cost of ownership differ in where they are recorded and how often they are missed, as the table summarizes.

<a id="tbl-17-1"></a>



Table 17.1: Components of total cost of ownership

| Component | Examples | Usually recorded in | Often missed |
|:---|:---|:---|:---|
| Acquisition and build | Licences, subscriptions, development, implementation | Project budgets | Rarely |
| Run | Infrastructure, hosting, support, operations, security | IT operating budget | Shared costs not allocated |
| Change | Upgrades, enhancements, integration maintenance | Product or maintenance budgets | Upgrades forced by end of support |
| Business-side | User time, training, manual workarounds, data corrections | Not recorded | Almost always |
| Exit | Data migration, contract termination, decommissioning | Not recorded until needed | Almost always |



**Why it is needed.** Decisions based on acquisition cost favour options that are cheap to buy and expensive to keep. A TCO view over five or more years often reverses the ranking of options.

<a id="sec_17_4_2"></a>

### 17.4.2 Allocating Shared Costs

**Definition.** Shared cost allocation is the assignment of the costs of platforms, shared services and infrastructure to the applications, products or business units that consume them.

**Purpose.** It reveals the true cost of each application and capability, and it creates incentives for efficient use.

**What it includes.** Allocation keys such as usage, transactions, users or a fixed share. Frameworks such as Technology Business Management (TBM), which define a taxonomy for mapping costs to towers, applications and business capabilities. Showback or chargeback models. Unit costs, such as cost per order, that connect technology costs to business volumes (<a href="ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy">Chapter 14</a>).

**Why it is needed.** When platform costs are not allocated, applications look cheap and platforms look expensive, and the portfolio makes the wrong retirement decisions. Allocation is imperfect, but transparent allocation is far better than none.

<a id="sec_17_4_3"></a>

### 17.4.3 Application and Capability Cost Views

**Definition.** Cost views present TCO aggregated by application, by capability and by value stream, using the repository’s relationships between them.

**Purpose.** They let decision makers see where technology money goes in business terms.

**What it includes.** Cost per application, combining direct and allocated costs. Cost per capability, showing which capabilities are expensive relative to their strategic importance (<a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">Chapter 8</a>). Cost per value stream or per unit of output. Trends over time and comparisons before and after rationalization.

**Why it is needed.** A capability that consumes a large share of spend while being a commodity is a clear candidate for simplification. Without the link between cost and capability, such patterns stay hidden in budget lines organized by department or cost centre.

<a id="sec_17_4_4"></a>

### 17.4.4 Hidden and Business-Side Costs

**Definition.** Hidden costs are the costs of a technology asset that do not appear in the IT budget, such as manual work, spreadsheets, reconciliation effort, shadow IT and the cost of incidents borne by the business.

**Purpose.** It completes the TCO picture and often provides the strongest argument for change.

**What it includes.** Time spent on manual workarounds and data correction, measured by sampling or process mining. Business-funded tools and subscriptions (<a href="ch11-application-portfolio-management.md#sec-application-portfolio-management">Chapter 11</a>). Lost revenue and customer compensation from incidents. Audit and compliance effort caused by weak controls.

**Why it is needed.** Legacy systems often look cheap because their costs have moved to the business. A TCO that includes the business side frequently shows that the cheapest option on the IT budget is the most expensive one for the enterprise.

<a id="sec_17_4_5"></a>

### 17.4.5 TCO for Decisions, Not Accounting

**Definition.** Decision-oriented TCO is a cost model built to compare options and inform a decision, with explicit assumptions and ranges, rather than an accounting record of past spending.

**Purpose.** It keeps TCO work proportionate and focused on the differences between options.

**What it includes.** Only the cost components that differ between options. Ranges and sensitivity analysis for uncertain assumptions, such as growth in volume or price changes. Time horizons matching the asset’s expected life. A consistent discount rate agreed with finance. Assumptions recorded in the decision log so that they can be checked later.

**Why it is needed.** Perfect cost models take too long and arrive after the decision. A model that is explicit about its assumptions and focused on what differs between options gives better decisions sooner, and it can be refined as data improves.

<a id="sec_17_4_6"></a>

### 17.4.6 The Cost of Complexity and Debt

**Definition.** The cost of complexity is the additional effort and risk that every change and every day of operation incurs because of redundant applications, excess interfaces, divergent technologies and accumulated technical debt.

**Purpose.** It makes visible a cost that rarely appears as a budget line but affects every initiative.

**What it includes.** Indicators such as the number of applications per capability, interfaces per application, technology versions per product and the age of the debt register’s items. Estimates of the extra effort that complexity adds to typical changes, gathered from delivery teams. The cost of maintaining skills for obsolete technologies. The incident and security risk associated with unsupported components.

**Why it is needed.** Simplification initiatives are hard to fund because their benefit is spread across many future changes. Quantifying the cost of complexity, even roughly, lets the portfolio treat it as a recurring tax that simplification reduces, and it gives the debt capacity reserve a financial justification.

**Example.** The reference retailer’s TCO of the legacy ERP found that about 35 percent of its total cost sat outside the IT budget: manual reconciliation in finance, workarounds in stores and spreadsheets for stock corrections. Including those costs, together with the allocated cost of the data centre that the ERP kept open, changed the comparison of wrapping the ERP versus replacing it and brought the replacement forward in the roadmap.

> [!WARNING]
>
> ### Common Pitfall
>
> Comparing licence prices. Two options are compared by subscription or licence cost alone, ignoring integration, migration, operation, business effort and exit. Compare options by TCO over the asset’s life, with the business-side and exit costs included.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to allocate shared technology costs.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | No allocation (central budget) | Small estate; low cost transparency needs | Simple; hides the true cost of applications |
> | Showback by usage | Building cost awareness without changing budgets | Transparent; limited incentive to change |
> | Chargeback with unit costs | Mature cost model and product ownership | Strong incentives; disputes over allocation keys |

The *Solutions Architecture Handbook* applies FinOps and unit economics to a single solution in [Section 18.2](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch18-architecture-evolution-and-economics.md#sec_18_2).

<a id="sec-funding-models"></a>

## 17.5 Funding Models: Project, Product and Lean Portfolio

How change is funded shapes how it is delivered and how architecture is governed. Project funding, product funding and lean portfolio funding each create different incentives, and the enterprise architect must adapt architecture practice to the model in use. <a href="#fig-17-5">Figure 17.5</a> traces the path from project to product and lean portfolio funding.



<a id="fig-17-5"></a>

![From project to product and lean portfolio funding](../../assets/diagrams/rendered/ch17-funding.png)

*Figure 17.5: From project to product and lean portfolio funding*



<a id="sec_17_5_1"></a>

### 17.5.1 Project Funding

**Definition.** Project funding allocates budget to temporary initiatives with defined scope, cost and schedule, approved through a business case and closed when the scope is delivered.

**Purpose.** It gives strong control over large, well-defined investments.

**What it includes.** Business case approval, stage gates, change control on scope and budget, and project closure. Temporary teams that disband after delivery. Capital and operating expenditure rules that often favour building over maintaining.

**Why it is needed.** Project funding suits investments with a clear end, such as a data centre exit or a regulatory change. Its weaknesses appear in continuous change: teams disband just when they have learned the system, maintenance is starved and each new feature needs a new business case.

<a id="sec_17_5_2"></a>

### 17.5.2 Product Funding

**Definition.** Product funding allocates budget to persistent teams that own a product, platform or value stream, with the scope of work decided continuously by the product owners within the funded capacity.

**Purpose.** It supports continuous delivery of value and keeps knowledge in stable teams.

**What it includes.** Funding per product or value stream for a period, usually a year, reviewed periodically against outcome measures. Product owners who prioritize the backlog. Persistent teams aligned to products (<a href="ch20-operating-model-and-organization-design.md#sec-operating-model-organization">Chapter 20</a>). Outcome-based reviews in place of scope-based change control. Mik Kersten’s *Project to Product* describes the shift and the flow metrics that support it.

**Why it is needed.** In a digital business, many products never reach a “done” state. Funding them as a sequence of projects creates churn and loses knowledge. Product funding aligns money with how software is actually built and run.

<a id="sec_17_5_3"></a>

### 17.5.3 Lean Portfolio Management

**Definition.** Lean portfolio management (LPM), as defined in SAFe, governs investment through value-stream budgets, lean business cases for large initiatives (epics) and participatory budgeting, with guardrails rather than project-by-project approval.

**Purpose.** It combines the agility of product funding with portfolio-level strategy and control.

**What it includes.** Strategic themes and value-stream budgets. A portfolio kanban for epics, with lean business cases and minimum viable product hypotheses. Guardrails on spending and on the balance between business and enabler work. Participatory budgeting events where stakeholders allocate funds across value streams. Enterprise architects who contribute enabler epics and the architectural runway.

**Why it is needed.** Large enterprises cannot move all investment into product teams without losing the ability to fund cross-cutting change. LPM keeps a portfolio view and a mechanism for large initiatives while removing most of the overhead of project funding.

<a id="sec_17_5_4"></a>

### 17.5.4 Funding Enablers and Shared Platforms

**Definition.** Enabler funding is the mechanism by which the enterprise finances architectural work that does not deliver features directly: platforms, debt reduction, integration and data foundations.

**Purpose.** It protects the investments that keep the estate healthy from being crowded out by visible features.

**What it includes.** A capacity allocation for enablers in each value-stream budget, for example 15 to 25 percent. Platforms funded as products with their own budgets and consumer measures. A reserve for technical debt, as introduced in <a href="ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards">Chapter 13</a>. Enabler epics in the portfolio kanban with their own lean business cases.

**Why it is needed.** Under any funding model, enablers lose to features if they compete on short-term value alone. An explicit allocation, agreed at portfolio level, settles the question once a year instead of in every planning meeting.

<a id="sec_17_5_5"></a>

### 17.5.5 Architecture Practice Under Each Model

**Definition.** Funding-aligned architecture practice is the adaptation of architecture services, reviews and artefacts to the funding model in use.

**Purpose.** It ensures that architecture influences investment at the points where decisions are made in each model.

**What it includes.** Under project funding: architecture input to business cases and stage gates. Under product funding: architecture guardrails, product roadmaps reviewed against the target and architects embedded in product groups. Under LPM: enabler epics, architectural runway, participation in portfolio sync and participatory budgeting. In hybrid enterprises, a mapping of which model applies to which kind of investment.

**Why it is needed.** An architecture practice designed for stage gates is bypassed once funding moves to products. Practices that follow the money remain relevant; those that keep reviewing projects that no longer exist do not.

**Example.** The reference retailer kept project funding for the data centre exit and the ERP replacement, moved the commerce division to lean portfolio management with two release trains (<a href="ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-adjacent-frameworks">Chapter 4</a>) and funded the developer, data, integration and store edge platforms as products. Each value-stream budget reserved 15 percent of capacity for enablers and debt.

> [!WARNING]
>
> ### Common Pitfall
>
> Product teams on project budgets. The enterprise renames projects as products, but funding still requires a business case per feature and teams are still disbanded when the budget ends. Change the funding mechanism, not only the vocabulary, and review products by outcomes rather than by scope delivered.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose a funding model for a kind of investment.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Project funding | Bounded change with a clear end, such as an exit or a regulatory deadline | Strong control; knowledge loss and starved maintenance |
> | Product funding | Continuously evolving products and platforms | Stable teams and flow; needs outcome measures |
> | Lean portfolio management | Several value streams needing portfolio coordination | Agile with strategic control; requires LPM maturity |

<a id="sec-investment-worked-example"></a>

## 17.6 Worked Example — Funding and Tracking the Single Stock View

*In practice:* The reference retailer’s strategy set the goal of competing on delivery reliability and stock availability, with the outcome of promising 80 percent of online orders from a single stock view. The investment committee asked the chief architect and the head of customer operations for a business case to fund the stock data product, the Stock Availability API and the order orchestration changes needed to use them.

**Context and constraints.** Stock data was split between the ERP, store systems and the warehouse system. Stock cancellations of online orders were 6.5 percent. Order orchestration was at maturity level 1. The commerce division had just moved to lean portfolio management, but the investment crossed the commerce and supply chain value streams.

**Step 1 — Options.** Four options were compared: do minimum (nightly stock files with buffers), extend the ERP’s stock module, buy a SaaS order management system with its own stock service, and build a stock data product with events and change data capture from the ERP. The principle “build for differentiation” pointed to building, because the stock view serves order orchestration, one of the five differentiating capabilities (<a href="ch08-business-capability-modelling.md#sec-capability-modelling-worked-example">Section 8.6</a>).

**Step 2 — TCO.** Five-year TCO included the data product team, the event streaming platform’s allocated cost, ERP change data capture licences, store edge changes and the business-side cost of manual stock corrections. The SaaS option had the lowest acquisition cost but the highest five-year cost once integration and per-order fees were included.

**Step 3 — Benefits map.** The benefits map traced outputs (stock data product, API, orchestration rules) through business changes (promise from one stock view, ship from store) to benefits (fewer cancellations, faster delivery, lower safety stock) and to the strategic goal. Each benefit had an owner and a baseline.

**Step 4 — Funding.** The investment was funded as an epic in the portfolio kanban with a lean business case, split into a minimum viable product (one region, 30 stores) and a full rollout released on evidence. The stock data product then became a persistent product of the supply chain domain.

**Step 5 — Tracking.** Leading indicators (share of orders promised from the single view, data freshness) were reviewed monthly; lagging indicators (cancellations, delivery lead time) quarterly. Stores in the first region were compared with stores not yet migrated.

**Alternatives considered.** Extending the ERP was rejected because it was reaching end of support within four years and would deepen dependence on it. The SaaS order management system was kept as an option for order capture capabilities that are not differentiating, but not for the stock view on which orchestration depends.

**Failure scenario.** In the minimum viable product, the share of orders promised from the single view reached 70 percent, but cancellations fell less than expected because store staff did not trust the stock figures and kept manual buffers. The benefits map had underestimated the business change. A cycle-counting routine and store dashboards were added, funded from the epic’s contingency, before the full rollout was released.

**Outcome.** Six months after full rollout, 84 percent of online orders were promised from the single stock view, stock cancellations fell from 6.5 to 2.1 percent and ship-from-store lead time fell from about 52 to 24 hours. The realized benefits were recorded as reference data for future stock and fulfilment business cases.

<a id="tbl-17-2"></a>



Table 17.2: Reference retailer investment and value facts

| Fact | Value |
|:---|:---|
| Options compared | 4 (do minimum, extend ERP, SaaS order management, build stock data product) |
| Funding vehicle | Epic with lean business case; MVP in one region (30 stores), then full rollout |
| Architecture criteria weight in portfolio scoring | 20% |
| Yearly portfolio | 64 proposals, 28 funded plus mandatory items |
| Investment mix | Run/grow/transform 62/25/13% → target 55/28/17% in 3 years |
| ERP cost outside the IT budget | ~35% of total cost |
| Single stock view | 70% in MVP; 84% after rollout (target 80%) |
| Stock cancellations | 6.5% → 2.1% |
| Ship-from-store lead time | ~52 h → 24 h |
| Enabler and debt capacity | 15% of each value-stream budget |



> [!NOTE]
>
> ### Review Checklist — Investment, Portfolio and Value Management
>
> - Business cases compare genuine options, including do minimum.
> - Every business case has a standard architecture section prepared with architects.
> - Structural benefits are expressed as cost, speed, risk or revenue effects with ranges.
> - Platform investments are staged and tied to committed consumers on the roadmap.
> - The portfolio is prioritized with an explicit method that includes architecture criteria.
> - Mandatory items such as end of support and regulation are handled outside the ranking.
> - Investment is balanced across run, grow and transform with agreed target ratios.
> - Work in progress is limited, and stop decisions are a normal outcome.
> - Benefits have profiles, baselines, measures and named business owners.
> - Benefits maps include the business changes needed to realize benefits.
> - Realized benefits are tracked after delivery and fed back into future estimates.
> - Options are compared by total cost of ownership over the asset’s life.
> - TCO includes allocated shared costs, business-side costs and exit costs.
> - Costs are visible by application, capability and unit of business output.
> - The funding model matches the kind of investment, and enablers have reserved capacity.
> - Architecture practice is adapted to where investment decisions are taken.

<a id="sec_17_7"></a>

## 17.7 Chapter Review

<a id="sec_17_7_1"></a>

### 17.7.1 Key Takeaways

- The depth of a business case follows the investment: a full case with options and life-cycle costs, a lean case with hypotheses and measures, or a staged platform case.
- Prioritization balances the portfolio with weighted scoring, cost of delay and WSJF, or strategic themes with capacity allocation.
- Value is realized only when benefits are tracked after delivery, by benefits reviews or outcome measures in product teams.
- Total cost of ownership at enterprise scale includes shared technology costs, allocated by showback or chargeback.
- Project, product and lean portfolio funding fit different kinds of investment.

<a id="sec_17_7_2"></a>

### 17.7.2 Review Questions

1.  How deep should a business case be for a given investment (<a href="#sec-business-cases">Section 17.1</a>)?
2.  When does cost of delay and WSJF fit better than weighted scoring (<a href="#sec-prioritization">Section 17.2</a>)?
3.  How should benefits be tracked after an investment is delivered (<a href="#sec-value-realization">Section 17.3</a>)?
4.  Which funding model fits which kind of investment: project, product or lean portfolio (<a href="#sec-funding-models">Section 17.5</a>)?
5.  In the single stock view example, why did cancellations fall less than expected in the minimum viable product, and what did full rollout achieve (<a href="#sec-investment-worked-example">Section 17.6</a>)?

<a id="sec_17_8"></a>

## 17.8 Further Reading

<!-- library:further-reading ch17 -->

- Kersten, M. *Project to Product*. IT Revolution, 2018. Flow metrics and the move from project to product funding.
- Storment, J.R. and Fuller, M. *Cloud FinOps*. O’Reilly Media, 2nd edition, 2023. Cloud financial management and unit economics.
- Nord, R. L., Barbacci, M. R., Clements, P., Kazman, R., Klein, M., O’Brien, L. and Tomayko, J. E. *Integrating the Architecture Tradeoff Analysis Method (ATAM) with the Cost Benefit Analysis Method (CBAM)*. Technical Note CMU/SEI-2003-TN-038. Software Engineering Institute, Carnegie Mellon University, 2003.
- Scaled Agile, Inc. *AI-Native SAFe*. Scaled Agile, 2026. Lean portfolio management, lean business cases and participatory budgeting.
- AXELOS. *Managing Successful Programmes*, 5th ed. TSO, 2020. Benefits management and tranches.
- ISACA. *COBIT 2019 Framework: Governance and Management Objectives*. 2018. Management objectives APO05 (Managed Portfolio) and APO06 (Managed Budget and Costs).
- Kotusev, S. *The Practice of Enterprise Architecture: A Modern Approach to Business and IT Alignment*. SK Publishing, 2nd edition, 2021. Enterprise architecture in investment and initiative processes.

<!-- /library -->

- *Solutions Architecture Handbook*, [Chapter 18](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch18-architecture-evolution-and-economics.md): economics, sourcing and cost comparison for a solution.

---

← [16. Gap Analysis, Roadmaps and Transition Architectures](ch16-gap-analysis-roadmaps-and-transition-architectures.md) · [Contents](../../README.md) · [18. Enterprise Architecture Governance](ch18-enterprise-architecture-governance.md) →
