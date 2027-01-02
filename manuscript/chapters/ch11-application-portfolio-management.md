← [10. Enterprise Information and Data Architecture](ch10-enterprise-information-and-data-architecture.md) · [Contents](../../README.md) · [12. Enterprise Integration and API Strategy](ch12-enterprise-integration-and-api-strategy.md) →

<a id="sec-application-portfolio-management"></a>

# 11. Application Portfolio Management

Most enterprises run more applications than they need. Applications are added for each new need, each acquisition and each department’s preference, and they are rarely removed. The result is duplicated functionality, rising run costs, unsupported technology, integration complexity and risk. Application portfolio management (APM) is the discipline of knowing which applications the enterprise has, how well each serves the business and how sound each is technically, and of deciding systematically which to invest in, tolerate, replace or retire. This chapter opens Part III, on the application and technology portfolio. It explains the inventory, fit assessment, rationalization, lifecycle management, the special challenges of SaaS, shadow IT and end-user computing, and the landscape views that make the portfolio visible.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Nobody can say with confidence how many applications the enterprise runs or what they cost.
> - Several applications do the same job in different units or channels.
> - Run costs grow faster than the business, leaving little budget for change.
> - Applications run on technology that is out of support or near the end of it.
> - An acquisition, a cost programme or a major platform replacement requires a portfolio decision.
> - Business units buy SaaS applications without involving technology or architecture.

> [!TIP]
>
> ### Key Takeaway
>
> Manage applications as a portfolio of investments: assess each on business fit, technical fit, cost and risk against the capabilities it supports, decide its disposition explicitly, and treat retirement as real work with funding and an owner. A portfolio that only grows is not being managed.

<a id="sec-application-inventory"></a>

## 11.1 Application Inventory

Portfolio management starts with an inventory: a complete, current list of the enterprise’s applications with the attributes needed to manage them. <a href="ch05-modelling-and-architecture-repository.md#sec-modelling-repository">Chapter 5</a> described the repository and its data quality; this section focuses on what the application inventory must contain and how to define its unit. <a href="#fig-11-1">Figure 11.1</a> shows the application record and its links.



<a id="fig-11-1"></a>

![The application record and its links](../../assets/diagrams/rendered/ch11-inventory.png)

*Figure 11.1: The application record and its links*



<a id="sec_11_1_1"></a>

### 11.1.1 What Counts as an Application

**Definition.** An application, for portfolio purposes, is a deployable software product or service that supports one or more business capabilities, has an identifiable owner and is managed as a unit for funding, change and support.

**Purpose.** A clear definition makes the inventory consistent: everyone counts the same things, and portfolio measures — numbers, cost per application, duplication — mean something.

**What it includes.** Inclusion rules for custom-built applications, packaged products, SaaS subscriptions, platforms that host business logic and significant end-user tools. Rules for granularity: a suite of modules licensed and run together is usually one application, while independently deployed services that support one product may be grouped under it. Exclusions, such as infrastructure software, development tools and libraries, which belong to the technology portfolio (<a href="ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards">Chapter 13</a>).

**Why it is needed.** Inventories that mix modules, suites, services and infrastructure cannot be compared over time or across units. The definition is the first decision in APM and the one most often skipped.

<a id="sec_11_1_2"></a>

### 11.1.2 Inventory Attributes

**Definition.** Inventory attributes are the data recorded for each application to support portfolio decisions.

**Purpose.** The attributes allow the portfolio to be analysed by capability, cost, risk, technology and ownership.

**What it includes.** Identity: identifier, name, description and aliases. Ownership: business owner and technical owner. Business context: capabilities supported, users and business criticality. Lifecycle state and planned dates. Technology: hosting, main technologies and their support status. Cost: annual run cost, licences and contracts. Risk: security classification, resilience tier, compliance relevance and known issues. Relationships: interfaces and data. Assessment scores for business and technical fit. The mandatory set should be small; <a href="ch05-modelling-and-architecture-repository.md#sec-modelling-repository">Chapter 5</a> described how the reference retailer kept it to twelve attributes.

**Why it is needed.** Every attribute must earn its place by supporting a decision. Inventories with too many attributes are never complete; those with too few cannot answer the questions executives ask.

<a id="sec_11_1_3"></a>

### 11.1.3 Building and Maintaining the Inventory

**Definition.** Building the inventory is the initial discovery and recording of applications; maintaining it is the set of processes that keep it complete and current.

**Purpose.** An inventory that is complete at one moment and then decays gives false confidence. The processes that maintain it are as important as the initial effort.

**What it includes.** Discovery from multiple sources: the configuration database, finance and contract records, single sign-on logs, network data and interviews with business units. Reconciliation with the configuration database through a shared identifier (<a href="ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-adjacent-frameworks">Chapter 4</a>). Lifecycle hooks: new applications registered at the architecture brief or purchase stage, retirements recorded at decommissioning. Attestation by owners (<a href="ch05-modelling-and-architecture-repository.md#sec-modelling-repository">Chapter 5</a>). Completeness checks, such as comparing contracts and cost centres with inventory records.

**Why it is needed.** Applications enter enterprises through many doors — projects, purchases, SaaS sign-ups, acquisitions — and most of them bypass the architecture team. Only multiple discovery sources and hooks in purchasing and delivery processes keep the inventory complete.

<a id="sec_11_1_4"></a>

### 11.1.4 Application Cost Allocation

**Definition.** Application cost allocation assigns the full cost of running each application — licences, subscriptions, hosting, support staff, maintenance contracts and a share of shared infrastructure — to the application record.

**Purpose.** Full cost is needed to compare applications, to identify savings from rationalization and to calculate measures such as IT cost per order or per capability.

**What it includes.** Direct costs from contracts and invoices. Allocated costs for shared infrastructure and platforms, using simple drivers such as compute consumption or users. Staff costs for support and maintenance teams. A yearly refresh aligned with the budget cycle. Agreement with finance on the method, so that the numbers are trusted. Technology business management practices offer a common taxonomy for this allocation.

**Why it is needed.** Decisions based on licence cost alone systematically underestimate the cost of custom and legacy applications, whose main costs are staff and infrastructure. Full cost changes many rationalization decisions.

**Example.** The reference retailer’s inventory held 150 applications under a definition that counted SaaS subscriptions and significant end-user tools but excluded infrastructure. Full annual run cost was allocated with finance’s agreement, using compute consumption for shared hosting and time records for support teams. The allocation showed that the ERP and the four order capture applications together accounted for about a third of application run cost.

> [!WARNING]
>
> ### Common Pitfall
>
> Counting applications from the configuration database alone. The count includes infrastructure components and misses SaaS subscriptions bought on expense accounts, so the inventory is both too large and incomplete. Define the unit first, and reconcile several discovery sources against it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the granularity of the application inventory.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Products and suites as units, services grouped under them | Most enterprises | Comparable portfolio; services detail kept in team catalogues |
> | Every deployable service as an application | Small portfolio of custom services | Precise; portfolio views become unreadable |
> | Business-facing systems only | Early inventory effort | Fast; misses platforms and end-user tools that carry risk |

<a id="sec-business-technical-fit"></a>

## 11.2 Business and Technical Fit

Assessment gives each application a position in the portfolio: how well it serves the business and how sound it is technically. Combined with cost and risk, the assessment points to a disposition for each application. <a href="#fig-11-2">Figure 11.2</a> shows the TIME dispositions of the reference retailer’s 150 applications by business and technical fit.



<a id="fig-11-2"></a>

![Dispositions from business and technical fit (TIME model) for the reference retailer’s 150 applications](../../assets/diagrams/rendered/ch11-time.png)

*Figure 11.2: Dispositions from business and technical fit (TIME model) for the reference retailer’s 150 applications*



<a id="sec_11_2_1"></a>

### 11.2.1 Business Fit

**Definition.** Business fit measures how well an application supports the capabilities and processes it serves, from the perspective of its business owner and users.

**Purpose.** It identifies applications that constrain the business — through missing functions, poor usability or inability to change — and those that serve it well.

**What it includes.** Criteria such as functional coverage of the capabilities supported, usability, ability to support planned changes, data quality and the importance of the capabilities supported, in particular whether they are differentiating (<a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">Chapter 8</a>). A scoring scale, typically from one to five, with definitions for each level. Assessment by business owners, challenged by architects with evidence such as incident data, change backlogs and user surveys.

**Why it is needed.** Technical teams tend to assess applications on technology alone. An application that is technically modern but does not support the business is as much a problem as one that is technically weak.

<a id="sec_11_2_2"></a>

### 11.2.2 Technical Fit

**Definition.** Technical fit measures how sound an application is in terms of technology, architecture, operability, security and supportability.

**Purpose.** It identifies applications that create technical risk or cost, whatever their business value.

**What it includes.** Criteria such as the support status of the technologies used (<a href="ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards">Chapter 13</a>), alignment with standards, architectural quality and modifiability, operational stability measured by incidents, security posture, vendor viability and the availability of skills. Scores with definitions, assessed by technical owners and architects, with evidence from monitoring, vulnerability scans and the technology catalogue.

**Why it is needed.** Technical weaknesses accumulate silently until an incident, an audit or an end of support forces an expensive response. Regular technical assessment makes them visible while there is still time to plan.

<a id="sec_11_2_3"></a>

### 11.2.3 Combining Fit, Cost and Risk into Dispositions

**Definition.** A disposition is the portfolio decision for an application, derived from its business and technical fit together with its cost, risk and strategic role. A widely used scheme is TIME: tolerate, invest, migrate and eliminate.

**Purpose.** Dispositions turn assessment into direction that portfolio and delivery teams can act on.

**What it includes.** Invest: high business and technical fit; extend and build on the application. Migrate: high business fit but low technical fit; move its function to a better platform. Tolerate: low business fit but technically sound; keep running with minimal investment. Eliminate: low business and technical fit; retire. Adjustments for cost, risk, contract dates and strategic importance. Alternative schemes, such as the “6 R” migration options — retain, retire, rehost, replatform, refactor and repurchase — for cloud migration planning (<a href="ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy">Chapter 14</a>).

**Why it is needed.** Without dispositions, every application is in an implicit “invest” state: change requests are funded wherever they arise. Explicit dispositions direct investment to the applications that deserve it and stop investment in those to be retired.

<a id="sec_11_2_4"></a>

### 11.2.4 Assessment Cadence and Calibration

**Definition.** Assessment cadence is how often applications are reassessed, and calibration is the process that makes scores consistent across assessors and units.

**Purpose.** Scores that are stale or inconsistent lead to wrong dispositions and lose the trust of decision makers.

**What it includes.** A full assessment every one or two years, aligned with budget planning. Event-driven reassessment on major incidents, end-of-support announcements, contract renewals or capability changes. Calibration sessions in which architects review a sample of scores across domains and correct outliers. Evidence links for each score.

**Why it is needed.** Owners tend to rate their own applications generously. Calibration with evidence keeps the portfolio view honest.

<a id="sec_11_2_5"></a>

### 11.2.5 Portfolio Health Measures

**Definition.** Portfolio health measures are aggregate indicators that show the state and direction of the application portfolio as a whole, rather than of individual applications.

**Purpose.** They let executives see whether the portfolio is improving and give the architecture practice a way to report the results of APM.

**What it includes.** Number of applications, in total and per capability. Share of run cost spent on applications with dispositions other than invest. Share of applications on technology out of support or within two years of it. Number of capabilities supported by three or more applications. Share of applications with complete, attested data. Run cost per unit of business volume, such as cost per order. Trends over time, reported at each portfolio review.

**Why it is needed.** Individual dispositions do not show whether the portfolio as a whole is getting better. A few aggregate measures, tracked over years, tell executives whether APM is working and where to apply pressure.

**Example.** The reference retailer assessed all 150 applications with business and technical owners and calibrated scores across its four domains. The resulting dispositions were 31 invest, 64 tolerate, 27 migrate and 28 eliminate. Among the four order capture applications, the checkout was classified as invest, the store point-of-sale as tolerate, and the marketplace connector and the call-centre tool as eliminate, their functions to be absorbed by the checkout and the orchestration service.

> [!WARNING]
>
> ### Common Pitfall
>
> Assessments that never lead to decisions. The portfolio is scored, a quadrant chart is presented and nothing changes. Tie dispositions to funding rules: no new features for “eliminate” applications, and a retirement plan for each one.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how dispositions are set.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Scored assessment calibrated by architects, approved by portfolio forum | Most enterprises | Consistent and accepted; needs effort each cycle |
> | Owner self-assessment | Large portfolio; low architecture capacity | Scalable; optimistic bias |
> | Architecture judgement only | Small portfolio; urgent decision | Fast; weak acceptance by owners |

<a id="sec-portfolio-rationalization"></a>

## 11.3 Portfolio Rationalization

Rationalization reduces the portfolio to the applications the enterprise needs: removing duplicates, retiring obsolete systems and consolidating functions on fewer platforms. It is where APM delivers its largest savings, and where it meets the most resistance. <a href="#fig-11-3">Figure 11.3</a> shows the rationalization cycle.



<a id="fig-11-3"></a>

![The rationalization cycle](../../assets/diagrams/rendered/ch11-rationalization.png)

*Figure 11.3: The rationalization cycle*



Each rationalization decision, whether to tolerate, invest, migrate or eliminate an application, becomes a modernization or migration project for a solution team. The *Solutions Architecture Handbook* covers modernization and migration for one solution in [Section 18.1](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch18-architecture-evolution-and-economics.md#sec_18_1).

<a id="sec_11_3_1"></a>

### 11.3.1 Finding Rationalization Opportunities

**Definition.** Rationalization opportunities are applications or groups of applications whose function, cost or risk could be reduced by consolidation, replacement or retirement.

**Purpose.** Identifying them systematically focuses effort on the changes with the largest benefit.

**What it includes.** Redundancy analysis: capabilities supported by more than one application, from the capability-to-application mapping (<a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">Chapter 8</a>). Low-use analysis: applications with few users or transactions. Cost analysis: applications with high cost relative to their business fit. Risk analysis: applications on unsupported technology or with poor security posture. Contract analysis: renewal dates that open a window for change.

Each analysis uses a different source and points to a different kind of change, as the table summarizes.

<a id="tbl-11-1"></a>



Table 11.1: Portfolio analyses, their sources and actions

| Analysis | Source | Signal | Typical action |
|:---|:---|:---|:---|
| Redundancy | Capability-to-application mapping | Several applications support one capability | Consolidate on one platform |
| Low use | Usage and transaction data | Few users or transactions | Retire or merge into another application |
| Cost | Cost and business fit assessment | High cost relative to business fit | Replace, renegotiate or simplify |
| Risk | Technology lifecycle and security posture | Unsupported technology or weak security | Upgrade, migrate or retire |
| Contract | Supplier and licence inventory | A renewal date approaching | Decide before the renewal window closes |



**Why it is needed.** Rationalization driven by anecdotes targets the applications that are most complained about, which are not always those with the largest benefit. Systematic analysis finds the opportunities that matter.

<a id="sec_11_3_2"></a>

### 11.3.2 Building the Case for Each Change

**Definition.** A rationalization case sets out the benefits, costs, risks and dependencies of consolidating, replacing or retiring an application or group of applications.

**Purpose.** It allows each change to be prioritized and funded on its merits, and gives owners a clear basis for accepting it.

**What it includes.** Benefits: run cost saved, risk reduced, complexity removed and business improvements. Costs: migration of data, users and interfaces, process change, training and parallel running. Dependencies: interfaces, reports and processes that rely on the application. Risks of the change and of not making it. Timing relative to contracts and other roadmap items.

**Why it is needed.** Retirements without cases are not funded, because their benefits appear in the run budget while their costs fall on the change budget. A case brings both into one decision.

<a id="sec_11_3_3"></a>

### 11.3.3 Executing Retirement and Decommissioning

**Definition.** Decommissioning is the complete removal of an application: migration of its users, functions and data, archiving of records, shutdown of infrastructure, termination of contracts and update of all records.

**Purpose.** Only a completed decommissioning delivers the savings and risk reduction that justified the change.

**What it includes.** A decommissioning checklist: users migrated, interfaces redirected or removed, data migrated or archived according to retention rules, access revoked, infrastructure shut down, licences and contracts terminated, records updated in the repository and the configuration database. A decommissioning owner. A confirmation that run costs have actually stopped.

**Why it is needed.** Many “retired” applications keep running for read-only access, a forgotten report or a single interface, and continue to cost money and carry risk. Treating decommissioning as a deliverable with a checklist prevents the zombie application.

<a id="sec_11_3_4"></a>

### 11.3.4 Consolidation and the Politics of Rationalization

**Definition.** Consolidation merges the functions of several applications onto one, often across organizational units, and the politics of rationalization are the organizational interests that resist or support it.

**Purpose.** Recognizing the interests involved allows architects to design changes that are accepted, not only correct.

**What it includes.** Identification of the owners and users who lose a system they control. Business cases that show benefits to them, not only to the enterprise. Sponsorship at a level above the units concerned. Governance through the cross-unit capability owners of <a href="ch09-value-streams-processes-and-organization.md#sec-value-streams-processes-organization">Chapter 9</a>. Phasing that delivers early, visible improvements.

**Why it is needed.** Every application has someone who values it. Rationalization that ignores this loses at the first escalation; rationalization that addresses it can succeed.

<a id="sec_11_3_5"></a>

### 11.3.5 Rationalization After Mergers and Acquisitions

**Definition.** Post-merger rationalization is the selection, for each capability, of the application that the combined enterprise will use, and the retirement of the others, after two portfolios have been brought together.

**Purpose.** It realizes the cost synergies that justified the acquisition, and it is usually the largest single source of application change in an enterprise’s history.

**What it includes.** Both portfolios mapped to one capability map. A selection principle for each capability, such as “best of breed”, “acquirer’s system unless clearly inferior” or “new platform for both”. Criteria and a decision process agreed by both organizations’ leaders. Data migration and cross-reference of identifiers (<a href="ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">Chapter 10</a>). Phasing aligned with the integration tranches. <a href="ch19-enterprise-transformation-and-modernization.md#sec-transformation-modernization">Chapter 19</a> develops the wider integration architecture.

**Why it is needed.** Without an explicit selection principle, each decision is argued on its own, and the integration stalls on loyalties to familiar systems. A principle agreed early makes most decisions quick and leaves energy for the few that are hard.

**Example.** The reference retailer’s rationalization plan targeted a reduction from 150 to about 118 applications in three years. In the first year, 14 applications were decommissioned, including two reporting tools and three duplicate store applications, and application run cost fell by 9%. The call-centre order tool was retired when call-centre agents moved to an assisted mode of the checkout, which the head of customer operations sponsored as the cross-channel owner of Order Management.

> [!WARNING]
>
> ### Common Pitfall
>
> Declaring victory at go-live of the replacement. The new application goes live, the project closes, and the old one keeps running for an interface nobody migrated. Keep the project open until the decommissioning checklist is complete and run costs have stopped.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to fund retirement.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Dedicated rationalization budget | Large legacy burden; cost reduction is strategic | Retirements happen; requires visible savings tracking |
> | Retirement included in replacement projects | Most replacements | Ties retirement to cause; risk of being cut when budgets tighten |
> | Savings-funded (run savings reinvested) | Finance supports reinvestment | Self-funding; needs trusted cost allocation |

The modernization of an individual system, including migration strategies and their economics, is covered in the [*Solutions Architecture Handbook*, Section 18.1](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch18-architecture-evolution-and-economics.md#sec_18_1).

<a id="sec-lifecycle-obsolescence"></a>

## 11.4 Lifecycle and Obsolescence

Every application and every technology it depends on has a lifecycle. Managing the portfolio means knowing where each is in that lifecycle and planning transitions before they are forced by end of support, vendor decisions or incidents. <a href="#fig-11-4">Figure 11.4</a> shows the application lifecycle states and the forward view of obsolescence.



<a id="fig-11-4"></a>

![Application lifecycle states and the forward view of obsolescence](../../assets/diagrams/rendered/ch11-lifecycle.png)

*Figure 11.4: Application lifecycle states and the forward view of obsolescence*



<a id="sec_11_4_1"></a>

### 11.4.1 Application Lifecycle States

**Definition.** Application lifecycle states describe where each application is in its life: planned, in development, in production, sunset and retired, with dates for planned transitions.

**Purpose.** Lifecycle states make the portfolio’s future visible and connect it to the roadmap.

**What it includes.** States with clear definitions and entry criteria. Planned dates for each transition. Rules for each state, for example no new interfaces to sunset applications. Alignment with the dispositions of <a href="#sec-business-technical-fit">Section 11.2</a> and the transition architectures of <a href="ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">Chapter 16</a>. Views of the portfolio over time, showing how the landscape changes in each period.

**Why it is needed.** A portfolio described only in its current state cannot show executives how it will change, or alert delivery teams that an application they are about to integrate with is being retired.

<a id="sec_11_4_2"></a>

### 11.4.2 Technology Obsolescence

**Definition.** Technology obsolescence is the loss of vendor or community support, security patches or skills for a technology on which applications depend.

**Purpose.** Tracking it prevents applications from becoming unsupported without a plan, which creates security, compliance and operational risk.

**What it includes.** The technologies each application depends on — operating systems, databases, runtimes, frameworks and packaged products — linked to the technology catalogue with support dates (<a href="ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards">Chapter 13</a>). A forward view of applications affected by end-of-support dates in the next two to three years. Remediation options: upgrade, migrate, replace or extended support at a cost. Funding of remediation in the roadmap.

**Why it is needed.** End-of-support dates are known years in advance, yet many enterprises are surprised by them. A forward view turns a crisis into a planned piece of work.

<a id="sec_11_4_3"></a>

### 11.4.3 Vendor and Contract Lifecycle

**Definition.** Vendor and contract lifecycle management tracks the contracts, renewal dates, notice periods and vendor health associated with each application.

**Purpose.** Contract dates create windows for change and deadlines for decisions; vendor health creates risks that must be managed.

**What it includes.** Contract records linked to applications, with renewal and notice dates. A forward calendar of decisions needed before renewals. Vendor viability and strategic direction, including product roadmaps and acquisitions. Exit plans for critical vendors, as required by operational-resilience regulations for important business services.

**Why it is needed.** Missing a notice period can commit the enterprise to years of an application it wanted to retire. Linking contracts to the portfolio puts these dates in front of the people who decide.

<a id="sec_11_4_4"></a>

### 11.4.4 Modernization at Portfolio Level

**Definition.** Portfolio-level modernization is the planning of modernization across many applications together — grouping them by pattern, sequencing them by dependency and funding them as a programme — rather than one application at a time.

**Purpose.** Many modernization problems are shared: dozens of applications on the same obsolete runtime, or a core system whose replacement affects every application that integrates with it. Treating them together reduces cost and risk.

**What it includes.** Groups of applications with the same modernization pattern, such as rehosting, runtime upgrade or replacement by a shared service. Dependency analysis that sequences changes so that integrations are not rebuilt twice. Encapsulation of core legacy systems behind stable interfaces, so that consuming applications are insulated from their later replacement. Gradual replacement of large systems by extracting capabilities one at a time, the enterprise form of the strangler pattern.

**Why it is needed.** Modernizing applications one by one, each with its own project, repeats the same analysis and integration work many times. Planning at portfolio level finds the shared moves that make the individual ones cheaper.

**Example.** The reference retailer’s forward view showed 19 applications on technologies reaching end of support within three years, besides the ERP, whose version would lose support in four years. Six of the 19 were already classified as eliminate and were scheduled for retirement before the date; the remaining 13 were given upgrade or migration work packages on the roadmap, and the ERP replacement became the largest item of the second and third transition architectures.

> [!WARNING]
>
> ### Common Pitfall
>
> Paying for extended support year after year. The enterprise buys extended support as a temporary measure and renews it repeatedly, paying a premium to postpone a decision. Treat extended support as an exception with an expiry date and a funded exit plan.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to respond to an end-of-support date.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Upgrade in place | Application is to be kept and the upgrade path is clear | Lowest disruption; may require testing and code changes |
> | Migrate or replace | Application is weak or the technology has no future | Long-term fix; higher cost and risk |
> | Extended support, time-bound | Replacement already planned shortly after the date | Buys time; premium cost and residual risk |

<a id="sec-saas-shadow-it"></a>

## 11.5 SaaS, Shadow IT and End-User Computing

Much of the modern portfolio is not built or hosted by the enterprise: it is subscribed to as SaaS, sometimes without the knowledge of the technology function, or built by business users in spreadsheets and low-code tools. These applications carry the same business and risk significance as any other and must be managed as part of the portfolio. <a href="#fig-11-5">Figure 11.5</a> shows how SaaS and shadow IT are discovered and governed.



<a id="fig-11-5"></a>

![Discovering and governing SaaS and shadow IT](../../assets/diagrams/rendered/ch11-saas.png)

*Figure 11.5: Discovering and governing SaaS and shadow IT*



<a id="sec_11_5_1"></a>

### 11.5.1 Managing the SaaS Portfolio

**Definition.** SaaS portfolio management applies APM to applications delivered as services: their subscriptions, configurations, integrations, data and contracts.

**Purpose.** SaaS shifts operational work to providers but not accountability for data, integration, cost and resilience, which remain with the enterprise.

**What it includes.** SaaS subscriptions in the inventory with owners and capabilities. Subscription cost and usage, including unused licences. Configuration and extension management, so that heavy customization does not recreate legacy problems. Integration through approved patterns (<a href="ch12-enterprise-integration-and-api-strategy.md#sec-enterprise-integration-api">Chapter 12</a>). Data location, export and exit provisions. Release management for provider-driven changes. Security posture management for SaaS configurations.

**Why it is needed.** SaaS portfolios grow quickly and fragment: several tools for the same purpose, paid licences without users and customer data spread across providers. They need the same discipline as the rest of the portfolio, adapted to the service model.

<a id="sec_11_5_2"></a>

### 11.5.2 Shadow IT

**Definition.** Shadow IT is technology acquired or used by business units without the involvement of the technology function or outside its governance, most often SaaS subscriptions paid by card or expense.

**Purpose.** Discovering and addressing shadow IT reduces data protection, security and cost risks while learning from the needs it reveals.

**What it includes.** Discovery through single sign-on logs, expense and purchasing data, network and endpoint data and SaaS management tools. Classification by data sensitivity and business importance. A response for each: register and govern, replace with an approved alternative or retire. A simple, fast route for business units to request and adopt SaaS, so that bypassing governance is not the easiest option.

**Why it is needed.** Shadow IT is usually a symptom of unmet needs or slow processes. Treating it only as a compliance problem drives it further underground; treating it as information improves both governance and service.

<a id="sec_11_5_3"></a>

### 11.5.3 End-User Computing and Low-Code Applications

**Definition.** End-user computing comprises applications built by business users — spreadsheets, databases, low-code and no-code applications, automated workflows — that support business processes.

**Purpose.** These tools give the business speed and autonomy; some become critical without anyone noticing, and must then be managed.

**What it includes.** Criteria for when an end-user tool becomes a managed application: business criticality, financial or regulatory reporting use, number of users and complexity. A register of critical end-user tools with owners. Controls proportionate to risk, such as version control, access control, testing and backup. A low-code platform with guardrails as the preferred home for business-built applications. A path to migrate tools that outgrow end-user computing.

**Why it is needed.** Critical calculations in uncontrolled spreadsheets are a well-known source of financial and operational errors. A register and proportionate controls reduce the risk without removing the benefit.

<a id="sec_11_5_4"></a>

### 11.5.4 SaaS Integration, Data and Exit

**Definition.** SaaS integration, data and exit management ensures that each SaaS application exchanges data through approved patterns, that the enterprise keeps control of its data and that it can leave the provider if needed.

**Purpose.** SaaS applications become deeply embedded in processes and data flows; without deliberate management, the enterprise cannot integrate them consistently or leave them when they no longer fit.

**What it includes.** Integration through the enterprise integration platform or published application programming interfaces, not through ad hoc exports. Identity integration with enterprise single sign-on. Regular data exports or replication of business-critical data to the enterprise’s data platform. Exit plans that cover data extraction formats, transition periods and contract terms. Assessment of the provider’s own resilience and subcontractors for applications that support important business services.

**Why it is needed.** Leaving a SaaS provider is often harder than leaving an on-premises application, because the enterprise has no access to the underlying data store and contracts limit the exit period. Planning for exit at onboarding keeps the option open.

**Example.** The reference retailer’s discovery from single sign-on and expense data found 63 SaaS subscriptions not in the inventory. Twenty-two were registered and governed, 29 were replaced by approved tools and 12 were cancelled. Seventeen critical spreadsheets were identified, including the promotion planning workbook that fed prices to all channels; it was moved to the pricing application’s planning module within a year.

> [!WARNING]
>
> ### Common Pitfall
>
> Banning SaaS purchases outside the technology function. The ban is announced, business units continue to subscribe under other names, and the technology function loses even the partial visibility it had. Provide a fast, approved route and discover what still bypasses it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to govern business-led technology.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Fast approval route with guardrails and discovery | Most enterprises | Visibility and speed; needs a responsive process |
> | Central approval for all purchases | High-risk, regulated environment | Strong control; drives shadow IT |
> | Delegated to business units with periodic audit | Highly autonomous units | Speed; fragmented portfolio and data |

<a id="sec-application-landscape-views"></a>

## 11.6 Application Landscape Views

Landscape views make the portfolio visible to executives, portfolio managers and architects. They are generated from the repository (<a href="ch05-modelling-and-architecture-repository.md#sec-modelling-repository">Chapter 5</a>) and show applications in the context of capabilities, domains, lifecycles and dependencies. <a href="#fig-11-6">Figure 11.6</a> shows part of the reference retailer’s capability-based application landscape.



<a id="fig-11-6"></a>

![Part of the reference retailer’s capability-based application landscape](../../assets/diagrams/rendered/ch11-landscape.png)

*Figure 11.6: Part of the reference retailer’s capability-based application landscape*



<a id="sec_11_6_1"></a>

### 11.6.1 Capability-Based Landscape Maps

**Definition.** A capability-based landscape map places applications on the capability map, showing which applications support each capability.

**Purpose.** It is the most effective single view of the application portfolio for business stakeholders: it shows duplication, gaps and the applications behind each capability in a structure they recognize.

**What it includes.** The capability map as the background, at level 1 or 2. Applications placed in the capabilities they support, with colour or symbols for disposition, lifecycle state or technical fit. Filters for domain, business unit or channel. A legend and a data currency timestamp.

**Why it is needed.** Lists and spreadsheets of applications do not show relationships. The landscape map makes rationalization opportunities visible at a glance and is the view executives return to most often.

<a id="sec_11_6_2"></a>

### 11.6.2 Dependency and Integration Views

**Definition.** Dependency views show the interfaces and data flows between applications, and the technology and infrastructure each depends on.

**Purpose.** They support impact analysis, migration planning and resilience assessment.

**What it includes.** Application interaction diagrams generated from the interface inventory, filtered by domain or value stream. Views of the dependencies of a single application, for impact analysis before a change or retirement. Layered views from business service to application to technology and location, as used for operational resilience (<a href="ch05-modelling-and-architecture-repository.md#sec-modelling-repository">Chapter 5</a>).

**Why it is needed.** Most retirement and migration surprises come from dependencies nobody knew about. Generated dependency views reduce the surprises.

<a id="sec_11_6_3"></a>

### 11.6.3 Roadmap and Time-Based Views

**Definition.** Time-based landscape views show how the portfolio changes across plateaus or periods — current state, transition states and target state — with applications entering and leaving.

**Purpose.** They communicate the roadmap in portfolio terms: which applications will exist when, and what replaces what.

**What it includes.** Landscape maps for each plateau. Swimlane timelines of application lifecycle states. Highlighting of applications added, changed and removed between plateaus. Links to the work packages that cause each change (<a href="ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">Chapter 16</a>).

**Why it is needed.** Executives approve roadmaps in terms of programmes and budgets; users and operations care about which systems they will use. Time-based views connect the two.

<a id="sec_11_6_4"></a>

### 11.6.4 Executive Portfolio Reporting

**Definition.** Executive portfolio reporting is the regular, concise presentation of the application portfolio’s state, health measures and key decisions to the executive and portfolio forums.

**Purpose.** It keeps the portfolio on the executive agenda between budget cycles and turns APM findings into decisions.

**What it includes.** A one-page summary of portfolio health measures and their trends. The landscape view of the domains with the largest changes or risks. A short list of decisions requested, such as approval of a retirement wave or acceptance of a risk on unsupported technology. Progress of rationalization against plan, with confirmed savings. A consistent format every quarter, so that changes stand out.

**Why it is needed.** Portfolio data that is only available on request is rarely requested. A regular, predictable report creates the habit of looking at the portfolio and asking for action.

**Example.** The reference retailer’s portal offered a capability-based landscape for each domain, with colours for disposition. The Order Management view showed four capture applications under Order Capture in the current state, and two — the checkout and the store point-of-sale — in the target state, with the orchestration service and the stock data product added in the first transition architecture.

> [!WARNING]
>
> ### Common Pitfall
>
> Drawing the landscape by hand for each presentation. Each version differs slightly, none matches the repository and the effort is repeated every quarter. Generate landscape views from the repository and improve the data rather than the drawing.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the primary structure of landscape views.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Capability-based | Capability map exists and is accepted | Business-recognizable; shows duplication clearly |
> | Organization-based | Decisions are made by business units | Familiar to managers; hides cross-unit duplication |
> | Domain or technology-based | Audience is technical | Useful for engineering; weak for business decisions |

<a id="sec-apm-worked-example"></a>

## 11.7 Worked Example — Rationalizing the Reference Retailer’s Portfolio

*In practice:* The third strategic goal of the reference retailer was to reduce IT cost per order by 20% in three years (<a href="ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">Chapter 7</a>). Application run cost was the largest part of IT cost, and the chief information officer asked the architecture practice for a rationalization plan that the executive team could approve with the next budget.

**Context and constraints.** The inventory of 150 applications was reconciled and attested (Chapters <a href="ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-adjacent-frameworks">4</a> and 5). Capability-to-application mapping existed (<a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">Chapter 8</a>). The acquisition would add the acquired company’s applications later; the first plan covered the retailer’s own portfolio. The ERP replacement was already planned within four years and was treated as a separate programme.

**Step 1 — Assessment.** Business and technical fit were assessed for all 150 applications, with calibration across domains and full cost allocation.

**Step 2 — Dispositions.** The TIME model produced 31 invest, 64 tolerate, 27 migrate and 28 eliminate, adjusted for contract dates and strategic importance.

**Step 3 — Opportunities.** Redundancy analysis found 11 capabilities supported by three or more applications. Low-use analysis found 9 applications with fewer than 20 active users. The forward view of technology support found 19 applications at risk.

**Step 4 — Cases and waves.** The opportunities were grouped into three waves aligned with the transition architectures. Each change had a case with benefits, costs and dependencies, and a decommissioning owner.

**Step 5 — Funding rules.** The executive team approved the rules that eliminate applications receive no new features and that each wave’s run savings are confirmed by finance.

**Step 6 — Reporting.** Portfolio health measures — number of applications, share of run cost on eliminate and migrate applications, applications on unsupported technology and capabilities with three or more applications — were added to the quarterly executive report, with confirmed savings per wave.

**Alternatives considered.** Finance proposed a uniform cut of 10% in every application’s budget. The architects showed that this would degrade invest applications as much as eliminate ones and would not remove any application, so costs would return. A single replacement programme for all order applications was also considered and rejected as too risky alongside the ERP replacement.

**Failure scenario.** When the old promotions tool was switched off, a weekly price file to the marketplace connector stopped, and marketplace prices were not updated for a week. The interface had not been registered in the inventory because it was a file transfer set up years earlier. The file was restored from the pricing application, and file transfers were added to the interface harvesting of <a href="ch05-modelling-and-architecture-repository.md#sec-modelling-repository">Chapter 5</a>.

**Outcome.** Fourteen applications were decommissioned in the first year and application run cost fell by 9%. The plan projected a portfolio of about 118 applications after three years, contributing about half of the 20% reduction in IT cost per order. The portfolio forum also changed its behaviour: change requests for eliminate applications fell from about one in five of all requests to almost none, because owners knew that only safety and compliance fixes would be funded, and the effort they freed was redirected to the invest applications that supported the differentiating capabilities.

<a id="tbl-11-2"></a>



Table 11.2: Reference retailer application portfolio facts

| Fact | Value |
|:---|:---|
| Applications assessed | 150 |
| Dispositions | Invest 31; tolerate 64; migrate 27; eliminate 28 |
| Order capture applications | 4 now; 2 in target (checkout, store POS) |
| Capabilities supported by three or more applications | 11 |
| Applications with technology reaching end of support in three years | 19 (plus the ERP in four years) |
| Applications decommissioned in year 1 | 14 |
| Application run cost reduction in year 1 | 9% |
| Target portfolio after three years | about 118 applications |
| SaaS subscriptions discovered outside the inventory | 63 (22 registered, 29 replaced, 12 cancelled) |
| Critical end-user spreadsheets | 17 |



> [!NOTE]
>
> ### Review Checklist — Application Portfolio Management
>
> - A written definition states what counts as an application and at what granularity.
> - Every application has a business owner, a technical owner, capabilities, lifecycle state and full run cost.
> - Several discovery sources and lifecycle hooks keep the inventory complete.
> - Business and technical fit are assessed with evidence and calibrated across domains.
> - Every application has an explicit disposition, tied to funding rules.
> - Redundancy, low-use, cost and risk analyses identify rationalization opportunities.
> - Each rationalization change has a case with benefits, costs, dependencies and an owner.
> - Decommissioning is complete only when run costs have stopped and records are updated.
> - Lifecycle states and planned dates connect the portfolio to the roadmap.
> - A forward view shows applications affected by end-of-support dates.
> - Contract renewal and notice dates are linked to applications.
> - SaaS subscriptions, including those discovered outside procurement, are in the inventory.
> - Critical end-user tools are registered and controlled in proportion to risk.
> - Landscape views are generated from the repository and organized by capability.

*Developed as a case:* [Rationalizing the application and technology estate](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/portfolio-rationalization/index.html).

<a id="sec_11_8"></a>

## 11.8 Chapter Review

<a id="sec_11_8_1"></a>

### 11.8.1 Key Takeaways

- The application inventory is the base of portfolio management; choose its granularity so that each entry has an owner and a cost.
- Business fit and technical fit, scored and calibrated, set each application’s disposition, such as invest, tolerate, migrate or eliminate.
- Rationalization removes applications only when retirement is funded and every interface is known.
- An end-of-support date forces a choice between upgrading in place, migrating or replacing, and time-bound extended support.
- Business-led technology is governed through a fast approval route with guardrails and discovery, not by central approval of every purchase.

<a id="sec_11_8_2"></a>

### 11.8.2 Review Questions

1.  How granular should an application inventory be, and why are products and suites usually the unit (<a href="#sec-application-inventory">Section 11.1</a>)?
2.  How are dispositions set from business and technical fit, and who should approve them (<a href="#sec-business-technical-fit">Section 11.2</a>)?
3.  How should the retirement of applications be funded (<a href="#sec-portfolio-rationalization">Section 11.3</a>)?
4.  How should SaaS purchases and shadow IT be governed without blocking the business (<a href="#sec-saas-shadow-it">Section 11.5</a>)?
5.  In the rationalization example, why was a uniform 10% budget cut rejected, and what did the stopped price file show about the inventory (<a href="#sec-apm-worked-example">Section 11.7</a>)?

<a id="sec_11_9"></a>

## 11.9 Further Reading

<!-- library:further-reading ch11 -->

- Kotusev, S. *The Practice of Enterprise Architecture: A Modern Approach to Business and IT Alignment*. SK Publishing, 2nd edition, 2021. Landscapes, inventories and their use in enterprise architecture practice.
- The Open Group. *The TOGAF Standard, 10th Edition: Fundamental Content*. The Open Group, 2025. Application architecture, application portfolio catalogues and migration planning.
- Fernando, C. *Solution Architecture Patterns for Enterprise*. Apress, 2023. Patterns for enterprise application landscapes.

<!-- /library -->

- *Solutions Architecture Handbook*, [Chapter 11](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch11-application-architecture.md) and [Chapter 18](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch18-architecture-evolution-and-economics.md): the architecture of an individual application and its modernization.

---

← [10. Enterprise Information and Data Architecture](ch10-enterprise-information-and-data-architecture.md) · [Contents](../../README.md) · [12. Enterprise Integration and API Strategy](ch12-enterprise-integration-and-api-strategy.md) →
