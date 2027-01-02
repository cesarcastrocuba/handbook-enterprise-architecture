← [22. Enterprise AI Strategy and Governance](ch22-enterprise-ai-strategy-and-governance.md) · [Contents](../../README.md) · [Conclusions](../back-matter/conclusions.md) →

<a id="sec-sustainable-responsible-ea"></a>

# 23. Sustainable and Responsible Enterprise Architecture

Enterprises are increasingly judged not only on what they deliver but on how: their environmental impact, the fairness of their decisions about people and their inclusion of everyone who wants to use their services. Technology is part of each of these. Data centres and devices consume energy and materials; algorithms decide which customers see which offers; digital channels can include or exclude people with disabilities. Enterprise architecture is where these concerns become enterprise standards, measures and roadmaps rather than isolated initiatives. This chapter explains sustainability goals and reporting, green IT and software carbon, responsible technology and ethics, and accessibility and inclusion as enterprise standards. It closes Part V and the main body of the book. Efficiency within a single solution is covered in the companion books.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The enterprise has sustainability commitments but no view of technology’s share of its emissions.
> - Sustainability reporting requires data from many systems that do not share definitions.
> - Teams want to reduce the carbon footprint of their software but lack measures and guidance.
> - Decisions about customers or employees are increasingly made or shaped by algorithms.
> - Accessibility regulation applies to digital channels, and compliance is uneven across products.

> [!TIP]
>
> ### Key Takeaway
>
> Treat sustainability, ethics and accessibility as enterprise qualities with owners, standards and measures: build the data architecture that sustainability reporting needs, measure and reduce the carbon intensity of technology, review consequential technology decisions against explicit values, and make accessibility part of the design system, paved roads and procurement so that every product inherits it.

<a id="sec-sustainability-reporting"></a>

## 23.1 Sustainability Goals and Reporting

Sustainability goals, such as reducing greenhouse gas emissions, have become board-level commitments, often subject to regulation and assurance. Enterprise architecture contributes in two ways: by reducing the footprint of technology itself and by providing the data architecture that reporting depends on. <a href="#fig-23-1">Figure 23.1</a> traces the path from sustainability goals to assured reporting.



<a id="fig-23-1"></a>

![From sustainability goals to assured reporting](../../assets/diagrams/rendered/ch23-sustainability.png)

*Figure 23.1: From sustainability goals to assured reporting*



<a id="sec_23_1_1"></a>

### 23.1.1 Sustainability as a Business Driver

**Definition.** Sustainability, in an enterprise context, is the management of the environmental, social and governance effects of the enterprise’s activities, expressed in goals such as emissions reduction, waste reduction and responsible sourcing.

**Purpose.** It recognizes sustainability as a driver of strategy, alongside cost, growth and risk, in the motivation model (<a href="ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">Chapter 7</a>).

**What it includes.** Commitments such as science-based emissions targets. Regulatory obligations for reporting. Customer and investor expectations. Supply chain requirements from large customers or partners. Links from these drivers to goals, outcomes and capabilities.

**Why it is needed.** When sustainability is treated as a communications topic, technology decisions ignore it. When it is a driver in the motivation model, it can shape principles, investment criteria and architecture decisions like any other driver.

<a id="sec_23_1_2"></a>

### 23.1.2 Greenhouse Gas Accounting

**Definition.** The Greenhouse Gas (GHG) Protocol defines standards for measuring and reporting emissions in three scopes: scope 1 (direct emissions), scope 2 (purchased energy) and scope 3 (other indirect emissions across the value chain).

**Purpose.** It provides a common basis for measuring and reporting the enterprise’s emissions, including those of technology.

**What it includes.** Scope 1 for on-site generators and owned vehicles. Scope 2 for electricity in owned data centres, offices and stores, with location-based and market-based methods. Scope 3 for purchased goods and services, including cloud services, hardware manufacture and the use of sold products. Emission factors and data sources for each category.

For a retailer, each scope draws on different data sources, which the sustainability data architecture must connect.

<a id="tbl-23-1"></a>



Table 23.1: Greenhouse gas emission scopes and retail data sources

| Scope | What it covers | Retail examples | Typical data sources |
|:---|:---|:---|:---|
| Scope 1 | Direct emissions | On-site generators, owned delivery vehicles | Fuel records, fleet systems |
| Scope 2 | Purchased electricity and heat | Stores, offices, owned data centres | Energy meters, utility invoices |
| Scope 3 | Value chain emissions | Purchased goods, cloud services, hardware, carriers, use of sold products | Procurement data, supplier and carrier data, cloud provider emissions reports |



**Why it is needed.** Technology emissions fall across all three scopes, and the largest share is often in scope 3: hardware manufacture and purchased cloud services. Without the <span data-source="ghg-protocol-corporate-standard">GHG Protocol</span>’s structure, the enterprise counts some technology emissions twice and others not at all.

<a id="sec_23_1_3"></a>

### 23.1.3 Sustainability Reporting Regulation

**Definition.** Sustainability reporting regulation requires certain enterprises to disclose sustainability information according to defined standards. In the European Union, the Corporate Sustainability Reporting Directive (<span data-source="eu-directive-2022-2464">CSRD</span>) and the European Sustainability Reporting Standards (ESRS) set these requirements.

**Purpose.** It makes sustainability information comparable, reliable and subject to assurance.

**What it includes.** Double materiality assessment: the enterprise’s effects on people and environment, and sustainability risks to the enterprise. Disclosures such as climate change under ESRS E1. Limited assurance by auditors. Digital tagging of reports. The Omnibus I Directive, Directive (EU) 2026/470, narrowed the CSRD’s scope to EU undertakings with more than 1,000 employees and more than 450 million euros of net turnover, with first reports for in-scope companies in 2028 covering financial year 2027. Comparable regimes exist in other jurisdictions.

**Why it is needed.** Regulated sustainability reports carry the same expectations of accuracy and audit trail as financial reports. That turns sustainability data from a spreadsheet exercise into an architecture concern. Because requirements continue to change, the enterprise should track them through its legal and finance functions.

<a id="sec_23_1_4"></a>

### 23.1.4 Sustainability Data Architecture

**Definition.** Sustainability data architecture is the design of the data, sources, calculations and controls that produce sustainability measures and reports.

**Purpose.** It makes sustainability reporting accurate, repeatable and auditable.

**What it includes.** Information concepts for energy, emissions, waste, suppliers and products in the enterprise information model (<a href="ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">Chapter 10</a>). Sources such as energy meters, utility invoices, fleet systems, procurement data and cloud provider emissions reports. Calculation logic with versioned emission factors. Lineage from source to report. A sustainability data product with an owner, quality measures and controls, in the same way as financial data.

**Why it is needed.** Sustainability data is scattered across facilities, procurement, logistics and technology, often in spreadsheets. Assurance requires lineage and controls. An architecture that treats sustainability data as a governed data product reduces the cost and risk of reporting.

<a id="sec_23_1_5"></a>

### 23.1.5 Sustainability in Architecture Principles and Decisions

**Definition.** Sustainability-aware architecture includes environmental effects among the criteria used in principles, standards, options analysis and investment decisions.

**Purpose.** It ensures that sustainability is considered in everyday architecture decisions, not only in annual reports.

**What it includes.** A sustainability principle in the principles catalogue (<a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>). Sustainability criteria in options analysis and business cases (<a href="ch17-investment-portfolio-and-value-management.md#sec-investment-value">Chapter 17</a>). Supplier sustainability requirements in procurement. Sustainability as a quality attribute in architecture reviews for significant initiatives. Decisions recorded with their expected environmental effect.

**Why it is needed.** Most environmental effects of technology are locked in by early decisions, such as hosting location, hardware refresh cycles and data retention. Including sustainability in those decisions is far cheaper than trying to reduce emissions afterwards.

<a id="sec_23_1_6"></a>

### 23.1.6 Sustainability and the Value Chain

**Definition.** Value chain sustainability concerns the environmental and social effects of suppliers, logistics, products and customers, which for many enterprises exceed their own direct effects.

**Purpose.** It extends sustainability architecture beyond the enterprise’s own operations.

**What it includes.** Supplier data on emissions and practices. Product information such as origin, materials and repairability in the product information model. Logistics emissions per shipment. Customer- facing information on product sustainability. Data sharing with partners through APIs (<a href="ch12-enterprise-integration-and-api-strategy.md#sec-enterprise-integration-api">Chapter 12</a>).

**Why it is needed.** For a retailer, the emissions of products sold and of logistics are far larger than those of its data centres. Architecture that can collect and share value chain data supports both reporting and customer-facing sustainability features.

<a id="sec_23_1_7"></a>

### 23.1.7 Roles and Governance for Sustainability Architecture

**Definition.** Sustainability architecture governance defines who owns sustainability data, measures and decisions, and how they connect to architecture governance.

**Purpose.** It gives sustainability work clear accountability.

**What it includes.** A sustainability lead in the executive team. Data owners for each sustainability data domain. Architects responsible for technology footprint and for the sustainability data architecture. Sustainability criteria in the design authority’s reviews (<a href="ch18-enterprise-architecture-governance.md#sec-ea-governance">Chapter 18</a>). Reporting to the board alongside financial and risk reporting.

**Why it is needed.** Sustainability often sits with a small team without authority over the systems that produce its data. Clear ownership, linked to architecture and data governance, gives that team the leverage it needs.

<a id="sec_23_1_8"></a>

### 23.1.8 Climate Risk and Technology Resilience

**Definition.** Climate risk for technology is the exposure of sites, infrastructure and suppliers to physical effects of climate change, such as heat, flooding and storms, and to transition effects such as energy prices and regulation.

**Purpose.** It connects sustainability with the operational resilience of important business services.

**What it includes.** Assessment of data centres, distribution centres, stores and network routes for physical climate hazards. Cooling and power resilience in hot periods. Supplier and cloud region exposure. Energy price scenarios in technology cost forecasts. Links to the resilience scenarios used for important business services (<a href="ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">Chapter 15</a>).

**Why it is needed.** Climate effects are already causing outages through heat and flooding. Including them in resilience planning, and in sustainability disclosures about climate risk, uses the same architecture models for two purposes.

<a id="sec_23_1_9"></a>

### 23.1.9 Assurance of Sustainability Information

**Definition.** Assurance of sustainability information is the independent examination of reported sustainability data and of the processes and controls that produce it, at a limited or reasonable level of assurance.

**Purpose.** It gives investors, regulators and other readers confidence that sustainability statements are as reliable as financial statements, and it sets requirements for the data architecture behind them.

**What it includes.** Documented reporting boundaries and calculation methods. Lineage from each reported figure back to its source systems. Controls over data collection, transformation and estimation, with evidence that they operate. Versioned emission factors and methods, so that a figure can be reproduced. Management review and sign-off before publication. Readiness reviews with the assurance provider before the first assured report.

**Why it is needed.** Under the <span data-source="eu-directive-2022-2464">CSRD</span>, sustainability statements are subject to limited assurance, and auditors test data in the same way they test financial data: by tracing figures to sources and checking controls. Data assembled in spreadsheets each year cannot be traced or reproduced. Designing the sustainability data product with lineage and controls from the start, as the finance function already does for financial reporting, avoids an expensive retrofit and makes the assurance cheaper each year.

**Example.** The reference retailer fell within the amended CSRD thresholds and prepared for its first report covering financial year 2027. Its materiality assessment identified climate change, packaging waste and working conditions in the supply chain as material. Architects designed a sustainability data product owned by finance, drawing on energy data from 220 stores, fleet and carrier data, procurement and cloud provider emissions reports.

> [!WARNING]
>
> ### Common Pitfall
>
> Reporting from spreadsheets. Sustainability figures are compiled every year in spreadsheets from emailed data, with no lineage or controls. When assurance begins, auditors cannot trace the numbers, and the team cannot reproduce them. Treat sustainability data as a governed data product with sources, calculations and controls, as for financial data.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to build sustainability reporting.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Spreadsheet-based collection | Not yet in scope; voluntary reporting only | Cheap to start; not auditable |
> | Specialized sustainability reporting product | In scope; standard calculations suffice | Faster compliance; integration with many sources needed |
> | Sustainability data product on the enterprise data platform | Data reused for decisions beyond reporting | Integrated and reusable; more architecture effort |

<a id="sec-green-it"></a>

## 23.2 Green IT and Software Carbon

Technology consumes energy and materials throughout its life: manufacture of devices and servers, electricity for data centres and networks, and disposal. Green IT reduces these effects through decisions about hosting, hardware, software and data. <a href="#fig-23-2">Figure 23.2</a> shows the reference retailer’s technology footprint and the levers it used.



<a id="fig-23-2"></a>

![The reference retailer’s technology footprint and the levers it used](../../assets/diagrams/rendered/ch23-green.png)

*Figure 23.2: The reference retailer’s technology footprint and the levers it used*



<a id="sec_23_2_1"></a>

### 23.2.1 The Footprint of Technology

**Definition.** The technology footprint is the total environmental effect of the enterprise’s technology, including embodied emissions from manufacturing hardware and operational emissions from electricity.

**Purpose.** It establishes the baseline and the main sources of technology emissions.

**What it includes.** End-user devices, such as laptops, store terminals and handhelds, whose embodied emissions are often the largest share. Owned and colocated data centres. Cloud services, reported by providers. Networks. Store and edge equipment. Electronic waste and its disposal.

**Why it is needed.** Efforts focused only on data centre energy can miss the larger share in devices and purchased services. A full footprint directs effort to where reduction is greatest.

<a id="sec_23_2_2"></a>

### 23.2.2 Software Carbon Intensity

**Definition.** The Software Carbon Intensity (SCI) specification, published by the Green Software Foundation and standardized as <span data-source="iso-iec-21031">ISO/IEC 21031:2024</span>, defines a rate of carbon emissions per functional unit of software, combining energy consumed, the carbon intensity of that energy and embodied emissions of hardware.

**Purpose.** It gives teams a measure they can reduce through design and operation.

**What it includes.** A functional unit chosen per system, such as per order, per user or per API call. Energy estimates from cloud provider data, utilization or measurement. Location-based carbon intensity of the electricity grid. Embodied emissions allocated to the share of hardware used. Comparison over time rather than across unrelated systems.

**Why it is needed.** A rate per functional unit rewards efficiency rather than penalizing growth. It also links software carbon to business volumes, as unit costs do for FinOps (<a href="ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy">Chapter 14</a>).

<a id="sec_23_2_3"></a>

### 23.2.3 Green Software Principles

**Definition.** Green software principles are design and operation practices that reduce software’s environmental effects, as described by Anne Currie, Sarah Hsu and Sara Bergman in *Building Green Software*.

**Purpose.** They give teams practical ways to reduce software carbon.

**What it includes.** Energy efficiency: using less energy for the same work. Hardware efficiency: using fewer, longer-lived devices and servers at higher utilization. Carbon awareness: running flexible workloads when and where electricity is cleaner. Practices such as right-sizing, autoscaling to zero, efficient data transfer, data retention limits and avoiding unnecessary computation.

**Why it is needed.** Many green software practices also reduce cost and improve performance. Embedding them in paved roads and platform defaults spreads them across teams without asking each team to become an expert.

<a id="sec_23_2_4"></a>

### 23.2.4 Hosting, Location and Cloud Choices

**Definition.** Hosting sustainability concerns the environmental effects of where and how workloads run: owned data centres, colocation, cloud regions and edge locations.

**Purpose.** It includes environmental effects among the criteria for hosting decisions.

**What it includes.** Power usage effectiveness of facilities. Carbon intensity of the electricity grid in each region. Provider commitments and reporting on renewable energy. Utilization levels, which are usually higher in large shared facilities. Water usage. The emissions data that providers make available to customers.

**Why it is needed.** Hosting decisions, such as a data centre exit (<a href="ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy">Chapter 14</a>), have large environmental effects that are rarely counted in business cases. Including them, with honest data, can strengthen the case for consolidation and inform region choices.

<a id="sec_23_2_5"></a>

### 23.2.5 Device and Hardware Lifecycle

**Definition.** Hardware lifecycle management covers the procurement, use, refresh and disposal of devices and servers with attention to embodied emissions and waste.

**Purpose.** It reduces the largest share of many enterprises’ technology footprint.

**What it includes.** Longer refresh cycles where performance allows. Repair and refurbishment. Device standards that consider repairability and energy use. Reuse or responsible recycling at end of life. Software that does not force unnecessary hardware upgrades, for example in store terminals.

**Why it is needed.** Each new device carries emissions from its manufacture. Extending device life by a year can reduce technology emissions more than many software optimizations. Architects influence this through standards and through software that runs well on existing hardware.

<a id="sec_23_2_6"></a>

### 23.2.6 Data and AI Footprint

**Definition.** The data and AI footprint is the energy and hardware used to store, process and analyse data and to train and run AI models.

**Purpose.** It addresses fast-growing sources of technology emissions.

**What it includes.** Data retention policies that delete what is no longer needed. Avoidance of duplicate data copies through data products (<a href="ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">Chapter 10</a>). Model choice by task, using smaller models where quality permits (<a href="ch22-enterprise-ai-strategy-and-governance.md#sec-enterprise-ai">Chapter 22</a>). Caching of AI responses. Measurement of AI usage per functional unit.

**Why it is needed.** Data volumes and AI usage grow quickly and often without limit. Retention policies and model routing reduce both cost and emissions, and they are architecture decisions that teams cannot make alone.

<a id="sec_23_2_7"></a>

### 23.2.7 Measuring and Reporting Technology Emissions

**Definition.** Technology emissions measurement collects and reports the emissions of technology in a form that supports both corporate reporting and team decisions.

**Purpose.** It connects the enterprise’s sustainability reports with the decisions of technology teams.

**What it includes.** Technology emissions by scope and category for corporate reporting. SCI or similar rates per product for teams. Cloud provider emissions data allocated using tags (<a href="ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy">Chapter 14</a>). Device emissions from procurement data. Dashboards alongside cost and performance. Targets for reduction.

**Why it is needed.** Teams cannot reduce what they cannot see. Reporting technology emissions next to cost and performance makes them part of normal trade-offs.

<a id="sec_23_2_8"></a>

### 23.2.8 Sustainability Requirements for Suppliers

**Definition.** Supplier sustainability requirements are the environmental criteria included in the procurement of hardware, software and cloud services.

**Purpose.** They extend green IT to the large share of technology emissions that sit with suppliers.

**What it includes.** Requirements for emissions reporting at customer level by cloud and SaaS providers. Energy efficiency, repairability and take-back for devices. Commitments on renewable energy and targets. Weighting of sustainability criteria in supplier evaluation. Contract clauses for data sharing that support the enterprise’s own reporting.

**Why it is needed.** Most technology emissions are scope 3 and controlled by suppliers. The enterprise’s main lever over them is what it asks for when it buys. Architecture clauses in procurement templates (<a href="ch18-enterprise-architecture-governance.md#sec-ea-governance">Chapter 18</a>) are the natural place to add these requirements.

<a id="sec_23_2_9"></a>

### 23.2.9 Carbon-Aware Workload Design

**Definition.** Carbon-aware design shifts flexible computing work in time or location so that it runs when and where electricity has a lower carbon intensity, and shapes demand so that less work is done at high-intensity times.

**Purpose.** It reduces the emissions of workloads that cannot be made smaller, without reducing the service users receive.

**What it includes.** Identification of flexible workloads, such as batch analytics, model training, backups and report generation, with their deadlines. Carbon-intensity data for the regions in use, from the grid operator or a data provider. Schedulers and platform features that defer or move work within its deadline. Data residency and latency constraints that limit where work may move. Measurement of the effect using the same method as other technology emissions.

**Why it is needed.** Grid carbon intensity varies widely by hour and by region. A workload that can wait a few hours or run in another permitted region can cut its emissions with no change to the code that does the work. The architecture decision is mostly about the platform: if the shared scheduler and data platform support deadline-based scheduling, every team can benefit; if they do not, each team must build its own. Carbon awareness complements, and does not replace, reducing the work itself.

**Example.** The reference retailer’s first technology footprint showed that store and office devices accounted for about half of technology emissions, data centres for about a third and cloud services for the rest. It extended device refresh cycles for store handhelds from four to five years, added carbon to the data centre exit business case and introduced an SCI measure per online order for the checkout and order services.

> [!WARNING]
>
> ### Common Pitfall
>
> Optimizing the wrong thing. A team spends months making a service a few percent more efficient while the enterprise refreshes thousands of devices a year earlier than needed. Measure the full footprint first, and direct effort to the largest sources, which are often devices and hosting decisions rather than code.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where to focus technology emissions reduction first.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Devices and hardware lifecycle | Large estate of end-user and store devices | Often the largest gain; needs procurement and support changes |
> | Hosting and location | Data centre consolidation or cloud migration under way | Large structural gains; depends on provider data |
> | Software efficiency and carbon awareness | High-volume digital services | Gains scale with volume; requires measurement per product |

The *Solutions Architecture Handbook* describes efficiency and sustainability in the design of a solution in [Section 18.3](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch18-architecture-evolution-and-economics.md#sec_18_3).

<a id="sec-responsible-technology"></a>

## 23.3 Responsible Technology and Ethics

Technology decisions increasingly affect people’s opportunities, privacy and treatment. Responsible technology is the practice of considering these effects deliberately and consistently, beyond what regulation requires. <a href="#fig-23-3">Figure 23.3</a> traces the path from values to accountable technology decisions.



<a id="fig-23-3"></a>

![From values to accountable technology decisions](../../assets/diagrams/rendered/ch23-ethics.png)

*Figure 23.3: From values to accountable technology decisions*



<a id="sec_23_3_1"></a>

### 23.3.1 Responsible Technology Principles

**Definition.** Responsible technology principles are the enterprise’s commitments on how its technology will treat people, covering fairness, privacy, transparency, safety, accountability and respect for autonomy.

**Purpose.** They guide decisions where law is silent or ambiguous and express the enterprise’s values.

**What it includes.** A short set of principles approved by the executive and published. Links to the AI principles (<a href="ch22-enterprise-ai-strategy-and-governance.md#sec-enterprise-ai">Chapter 22</a>) and data ethics (<a href="ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">Chapter 10</a>). Examples of how each principle applies in the enterprise’s context. A process for raising concerns.

**Why it is needed.** Teams face ethical questions in ordinary work: how much customer data to collect, whether to personalize prices, how to design consent. Without principles, each team answers differently, and the enterprise’s reputation depends on the least careful decision.

<a id="sec_23_3_2"></a>

### 23.3.2 Ethics Reviews and Impact Assessments

**Definition.** An ethics review assesses a proposed technology use for its effects on people, and an impact assessment documents those effects and the safeguards adopted.

**Purpose.** It brings ethical consideration into decisions before they are implemented.

**What it includes.** Triggers for review, such as new uses of personal data, automated decisions about people, monitoring of employees or children’s data. Assessments combining privacy impact assessment, AI impact assessment and fairness analysis. A review panel with diverse perspectives. Decisions recorded with reasons and conditions.

**Why it is needed.** Ethical problems are cheapest to address in design. Reviews triggered by clear criteria, integrated with architecture and privacy processes, avoid both neglect and bureaucracy.

<a id="sec_23_3_3"></a>

### 23.3.3 Privacy by Design at Enterprise Level

**Definition.** Enterprise privacy by design embeds data protection into the enterprise’s information model, platforms and standards, so that every solution inherits it.

**Purpose.** It makes privacy the default rather than an afterthought in each project.

**What it includes.** Classification of personal data in the information model. Data minimization and retention standards. Consent and preference management as a shared capability. Records of processing activities linked to applications (<a href="ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">Chapter 10</a>). Privacy-enhancing technologies on platforms, such as pseudonymization and tokenization.

**Why it is needed.** Privacy regulation, such as the GDPR, requires data protection by design and by default. Achieving it solution by solution is expensive and inconsistent; shared capabilities and standards make it routine.

<a id="sec_23_3_4"></a>

### 23.3.4 Fairness and Non-Discrimination

**Definition.** Fairness in technology means that systems do not produce unjustified differences in treatment or outcomes for people based on protected characteristics or their proxies.

**Purpose.** It protects people from discriminatory effects and the enterprise from legal and reputational harm.

**What it includes.** Identification of decisions that affect people, such as pricing, credit, hiring, scheduling and fraud detection. Analysis of data and models for bias. Measures of outcome differences across groups. Human review of consequential decisions. Channels for people to challenge decisions.

**Why it is needed.** Algorithms trained on historical data reproduce historical patterns, including unfair ones. Detecting and correcting them requires deliberate analysis that ordinary testing does not include.

<a id="sec_23_3_5"></a>

### 23.3.5 Employee Monitoring and Workplace Technology

**Definition.** Workplace technology ethics concerns the use of technology to monitor, schedule, evaluate and manage employees.

**Purpose.** It balances operational needs with employees’ dignity, privacy and rights.

**What it includes.** Clear purposes and limits for monitoring. Consultation with employees and their representatives where required. Transparency about algorithmic scheduling and evaluation. Human review of decisions that affect pay, hours or employment. Compliance with employment and data protection law and, where relevant, the high-risk obligations of AI regulation (<a href="ch22-enterprise-ai-strategy-and-governance.md#sec-enterprise-ai">Chapter 22</a>).

**Why it is needed.** Retail and logistics use extensive workforce technology. Poorly designed monitoring and scheduling harm employees and trust, and they increasingly fall under regulation. Architects can design these systems with limits and transparency from the start.

<a id="sec_23_3_6"></a>

### 23.3.6 Dark Patterns and Customer Trust

**Definition.** Dark patterns are user interface designs that manipulate users into decisions they would not otherwise make, such as hidden costs, forced continuity or confusing consent choices.

**Purpose.** Avoiding them protects customers and the enterprise’s long-term trust.

**What it includes.** Design standards that prohibit manipulative patterns. Review of consent, cancellation and checkout flows. Alignment with consumer protection rules. Measures of customer trust and complaints. Design system components that implement honest patterns by default.

**Why it is needed.** Short-term conversion gains from manipulative design damage trust and increasingly attract regulatory action. An enterprise standard, implemented in the design system, removes the temptation from individual teams.

<a id="sec_23_3_7"></a>

### 23.3.7 Accountability for Technology Decisions

**Definition.** Technology accountability means that every consequential technology decision has an owner who can explain it and who answers for its effects.

**Purpose.** It ensures that responsibility does not disappear into systems and vendors.

**What it includes.** Named owners for systems that make or support decisions about people. Decision records for significant design choices with ethical implications. Logs and explanations sufficient to review individual decisions. Escalation paths and remedies for affected people. Reporting on responsible technology to the board.

**Why it is needed.** “The algorithm decided” is not an acceptable explanation to customers, employees or regulators. Clear ownership and traceability make the enterprise able to explain and correct its decisions.

<a id="sec_23_3_8"></a>

### 23.3.8 Responsible Technology in the Supply Chain

**Definition.** Responsible technology sourcing considers the social and environmental conditions under which technology products and services are produced and delivered, such as labour conditions in hardware manufacture and in outsourced services.

**Purpose.** It aligns technology procurement with the enterprise’s human rights and supply chain commitments.

**What it includes.** Supplier codes of conduct applied to technology vendors. Due diligence for hardware supply chains, including conflict minerals. Conditions for outsourced staff, such as content moderation or data labelling for AI. Responsible disposal of electronic waste. Reporting through the enterprise’s supply chain due diligence processes.

**Why it is needed.** Technology supply chains carry the same risks as other supply chains, but they are often managed by different teams with different rules. Aligning them avoids gaps that can damage the enterprise’s reputation and its sustainability reporting.

**Example.** The reference retailer’s responsible technology principles included its earlier decision not to personalize prices (<a href="ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">Chapter 10</a>). Its ethics review panel, which met monthly, reviewed the workforce scheduling feature before deployment and required that employees could see why shifts were allocated and request human review, and that performance data would not be used for dismissal decisions without a manager’s assessment.

> [!WARNING]
>
> ### Common Pitfall
>
> Ethics as a slide. The enterprise publishes responsible technology principles, but no process connects them to decisions, and teams never hear of them. Link principles to review triggers, design standards and decision records, and report on how they were applied.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to embed responsible technology.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Principles with guidance only | Low-risk technology use; strong culture | Light; inconsistent application |
> | Triggered ethics reviews | Systems affecting customers or employees | Focused effort; needs clear triggers and a capable panel |
> | Standards built into platforms and design system | Many teams; recurring patterns | Consistent by default; covers only common cases |

<a id="sec-accessibility-inclusion"></a>

## 23.4 Accessibility and Inclusion as Enterprise Standards

Digital channels can open services to everyone or exclude people with disabilities, older users and those with limited connectivity or skills. Accessibility is increasingly a legal requirement as well as a matter of inclusion and market reach. At enterprise level, it must be built into standards and shared components. <a href="#fig-23-4">Figure 23.4</a> shows accessibility built into standards, platforms and procurement.



<a id="fig-23-4"></a>

![Accessibility built into standards, platforms and procurement](../../assets/diagrams/rendered/ch23-accessibility.png)

*Figure 23.4: Accessibility built into standards, platforms and procurement*



An accessibility standard set by the enterprise is met in each client application, through its components, design system and tests. The *Software Architecture Handbook* covers front-end performance and accessibility in [Section 13.7](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch13-front-end-architecture.md#sec-front-end-performance).

<a id="sec_23_4_1"></a>

### 23.4.1 Accessibility Standards

**Definition.** Accessibility standards define how digital content and services must be designed so that people with disabilities can use them. The W3C <span data-source="w3c-2023-web-content-accessibility">Web Content Accessibility Guidelines</span> (WCAG) 2.2, organized under the principles perceivable, operable, understandable and robust, are the most widely referenced, and the European standard <span data-source="etsi-2026-en-301-549">EN 301 549</span> incorporates them for public procurement and regulation.

**Purpose.** They give teams a testable definition of accessibility.

**What it includes.** Success criteria at levels A, AA and AAA, with level AA the usual target. Criteria such as text alternatives, keyboard operation, sufficient contrast, visible focus and accessible authentication. Guidance for documents, mobile apps and kiosks. Techniques and test procedures.

**Why it is needed.** Without a common standard, accessibility is a matter of opinion and is easily traded away. Adopting WCAG 2.2 AA as an enterprise standard (<a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>) gives every team the same target.

<a id="sec_23_4_2"></a>

### 23.4.2 Accessibility Regulation

**Definition.** Accessibility regulation requires certain products and services to be accessible. In the European Union, the <span data-source="eu-directive-2019-882">European Accessibility Act</span>, Directive (EU) 2019/882, applies since 28 June 2025 to services such as e-commerce, banking and transport ticketing, and to products such as self-service terminals.

**Purpose.** It makes accessibility a legal obligation for many private sector digital services.

**What it includes.** Requirements for e-commerce websites and apps, customer service channels and self-service terminals, including payment terminals. Information on accessibility in service descriptions. Exemptions for microenterprises and disproportionate burden, which must be justified. National enforcement.

**Why it is needed.** For a retailer, the online shop, the mobile app and self-checkout terminals all fall within scope. Accessibility becomes a compliance requirement with enforcement, not only a good practice.

<a id="sec_23_4_3"></a>

### 23.4.3 Accessibility in the Design System

**Definition.** An accessible design system provides shared user interface components, patterns and guidance that meet the accessibility standard by default.

**Purpose.** It makes accessibility the easiest path for every product team.

**What it includes.** Components tested against <span data-source="w3c-2023-web-content-accessibility">WCAG 2.2</span> AA, with keyboard support, focus management and screen reader behaviour. Colour palettes that meet contrast requirements. Patterns for forms, errors and authentication. Documentation of accessibility responsibilities that remain with teams, such as content and flows. Ownership by a platform or design team.

**Why it is needed.** Accessibility fixed screen by screen is expensive and fragile. Components that are accessible by default spread compliance across all products, in the same way that paved roads spread other standards (<a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>).

<a id="sec_23_4_4"></a>

### 23.4.4 Testing and Assurance

**Definition.** Accessibility assurance combines automated testing, manual testing and testing with people with disabilities to verify conformance.

**Purpose.** It provides evidence that products meet the standard and finds problems before users do.

**What it includes.** Automated checks in delivery pipelines, which find a portion of issues. Manual expert testing with keyboard and screen readers. Usability testing with disabled users. Accessibility statements per product. Tracking of open issues as defects with severity. Periodic audits of key journeys.

**Why it is needed.** Automated tools detect only some accessibility problems. Relying on them alone gives false confidence. A combination of methods, focused on key journeys such as checkout, gives real assurance.

<a id="sec_23_4_5"></a>

### 23.4.5 Accessibility in Procurement

**Definition.** Accessible procurement requires purchased software, services and devices to meet the enterprise’s accessibility standard.

**Purpose.** It prevents the enterprise from buying inaccessible systems that it must then work around.

**What it includes.** Accessibility requirements in procurement templates, referencing <span data-source="w3c-2023-web-content-accessibility">WCAG 2.2</span> AA or EN 301 549. Vendor conformance reports and verification. Contract clauses for remediation. Particular attention to customer-facing SaaS, payment terminals and workforce tools used by employees with disabilities.

**Why it is needed.** Many accessibility failures come from purchased products. Once a product is deployed, the enterprise has little leverage. Requirements at procurement, as with other architecture clauses (<a href="ch18-enterprise-architecture-governance.md#sec-ea-governance">Chapter 18</a>), are the cheapest point of control.

<a id="sec_23_4_6"></a>

### 23.4.6 Inclusion Beyond Disability

**Definition.** Digital inclusion is the design of services that work for people with different abilities, ages, languages, devices, connectivity and digital skills.

**Purpose.** It widens the enterprise’s reach and supports customers who are often underserved.

**What it includes.** Plain language. Support for several languages where customers need them. Performance on low-end devices and slow networks. Alternatives to digital channels for those who need them, such as stores and call centres. Inclusive research with diverse users.

**Why it is needed.** Inclusion is also a business opportunity: customers excluded by one retailer will shop elsewhere. An omnichannel enterprise can offer consistent service through several channels, which is itself an inclusion strategy.

<a id="sec_23_4_7"></a>

### 23.4.7 Measuring Accessibility and Inclusion

**Definition.** Accessibility measures track the conformance and usability of products for people with disabilities and the progress of the enterprise towards its standard.

**Purpose.** They make accessibility visible in governance and portfolio reporting.

**What it includes.** Share of products with a current accessibility statement. Conformance of key journeys. Open accessibility defects by severity and age. Share of design system components verified. Complaints and feedback from disabled customers and employees. Inclusion in the architecture scorecard (<a href="ch21-measuring-enterprise-architecture.md#sec-measuring-ea">Chapter 21</a>).

**Why it is needed.** Accessibility that is not measured slips with every release. Measures reported with other quality and risk indicators keep it on the agenda of the people who allocate effort.

<a id="sec_23_4_8"></a>

### 23.4.8 Accessibility for Employees and Operational Systems

**Definition.** Workplace accessibility ensures that internal systems, such as store applications, warehouse tools, workforce systems and office software, can be used by employees with disabilities.

**Purpose.** It extends accessibility from customers to the workforce.

**What it includes.** The enterprise accessibility standard applied to internal applications. Accessible store and warehouse devices and interfaces. Assistive technology support on standard devices. Adjustments processes for individual needs. Accessibility in the design of new operational workflows, such as ship-from-store picking.

**Why it is needed.** Internal systems are often exempt from external regulation, yet inaccessible tools exclude employees and limit hiring. Applying the same standard and design system internally costs little once it exists for customers, and it supports inclusion commitments.

<a id="sec_23_4_9"></a>

### 23.4.9 Accessibility Information and User Feedback

**Definition.** Accessibility information is what an organization publishes about how accessible its products and services are, and user feedback is the channel through which people report barriers and receive a response.

**Purpose.** It lets users with disabilities know what to expect and how to get help, and it gives the enterprise a steady source of evidence about barriers that testing missed.

**What it includes.** Accessibility information for each customer-facing service, describing conformance, known limitations and alternatives, as accessibility regulation such as the <span data-source="eu-directive-2019-882">European Accessibility Act</span> requires for services in its scope. A feedback route reachable from every service, with a response time target. Triage of reports into the defect process of the owning product team, with accessibility defects classified by severity like any other defect. Periodic review of reports to find patterns that point to the design system, a paved road or a supplier rather than to one product.

**Why it is needed.** Automated and expert testing find many barriers, but users find the ones that matter most to them. When feedback reaches the owning team and patterns reach the design system owner, one report can fix a component used across dozens of journeys. Publishing accurate information about limitations is also an obligation in its own right, and it builds trust that a claim of full conformance does not.

**Example.** The reference retailer adopted <span data-source="w3c-2023-web-content-accessibility">WCAG 2.2</span> AA as an enterprise standard ahead of the European Accessibility Act deadline, rebuilt its design system components to meet it and audited the checkout, account and returns journeys on web and mobile. Self-checkout terminals in stores were added to the audit after an initial scope review had missed them.

> [!WARNING]
>
> ### Common Pitfall
>
> Accessibility as a late audit. Products are built without accessibility, then audited before launch, and hundreds of issues are found when there is no time to fix them. Build accessibility into the design system, pipelines and definition of done, and audit to confirm rather than to discover.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to achieve accessibility across products.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Product-by-product remediation | Few products; urgent compliance gaps | Quick fixes; inconsistent and repeated effort |
> | Accessible design system and paved roads | Many products sharing components | Consistent by default; upfront investment |
> | Accessibility requirements in procurement | Large share of purchased software and devices | Prevents new gaps; depends on vendor capability |

<a id="sec-sustainability-worked-example"></a>

## 23.5 Worked Example — Making the Data Centre Exit Count for Sustainability

*In practice:* The reference retailer’s sustainability team asked the chief architect how technology would contribute to the enterprise’s emissions targets and to its first <span data-source="eu-directive-2022-2464">CSRD</span> report. At the same time, the data centre exit and the store device refresh were being planned. The chief architect proposed using them as the first technology contribution to the sustainability strategy.

**Context and constraints.** Technology emissions had never been measured. The owned primary data centre was old and inefficient. Store handhelds and terminals were refreshed every four years. Cloud provider emissions data was available monthly. The finance team owned the sustainability report and expected assurance.

**Step 1 — Footprint.** Architects and the sustainability team built a first technology footprint using procurement data for devices, metered energy for the data centres and provider reports for cloud services. Devices were about half of the total.

**Step 2 — Decisions.** Carbon was added to the data centre exit business case, using the provider’s region data and the old data centre’s measured energy. Store handheld refresh moved from four to five years, with battery replacement and repair contracts. Self-checkout terminals procured in the period had to meet accessibility and energy requirements.

**Step 3 — Measures.** An SCI rate per online order was introduced for the checkout and order services, using cloud provider data allocated by tags. Technology emissions were reported by scope in the sustainability data product.

**Step 4 — Governance.** The design authority added sustainability as a review criterion for tier 1 initiatives, and the architecture scorecard included technology emissions per order.

**Step 5 — Responsible procurement.** The self-checkout terminal tender combined three sets of requirements that had previously been handled by different teams: accessibility conformance to <span data-source="etsi-2026-en-301-549">EN 301 549</span>, energy use and repairability, and supplier labour and take-back commitments. Bids were scored on all three alongside cost, and the winning supplier agreed to provide emissions data for the terminals’ manufacture and use.

**Step 6 — Communication.** The results were reported to the board in the architecture scorecard and summarized for employees, together with guidance for teams on the green software practices built into the paved roads, so that product teams could see how their own decisions contributed.

**Data, method and assurance.** The technology emissions calculation was documented as part of the sustainability data product: boundaries (owned and leased sites, devices, cloud services, and purchased goods for technology), emission factors with their versions, allocation rules for shared cloud costs by tag, and estimation rules for suppliers that provided no data. Lineage ran from each reported figure to procurement records, meter readings and provider reports. Finance added two controls, a monthly reconciliation of cloud emissions with cloud invoices and a quarterly review of estimated values, and the same evidence was used in the auditors’ readiness review.

**Carbon-aware batch processing.** After the order services moved to the cloud, the data platform team added deadline-based scheduling to the shared orchestration platform. Overnight stock reconciliation, the weekly demand-forecast retraining and report generation were given deadlines rather than fixed start times and ran in the lowest-intensity window before their deadline, within the European regions permitted by the data residency standard. The change took one platform release and was available to every team on the paved road; within six months, about a third of scheduled batch runs used it.

**Decision trace.** The design authority recorded the sustainability criterion as an addition to the existing review checklist rather than a separate review, so that teams answered it once with the other architecture questions. The decisions to extend the handheld refresh cycle and to add carbon to the data centre exit case were recorded with their assumptions, including expected battery replacement rates and provider region data, and given review dates so that they could be revisited if the assumptions changed.

**Alternatives considered.** Buying certificates to cover data centre electricity without changing the estate was rejected as a substitute for reduction, because it would not change the emissions profile of the technology itself. Measuring SCI for every product immediately was rejected; the team started with the highest-volume services.

**Failure scenario.** The first SCI figures fell sharply after the cloud migration of the order services, but a review found that the provider’s market-based figures had been compared with the old data centre’s location-based figures. The calculation was corrected to use consistent methods, which showed a smaller but real reduction, and the method was documented for assurance.

**Outcome.** After the data centre exit, technology emissions per online order were about 30 percent lower than the baseline on a consistent basis, the handheld refresh change avoided the purchase of roughly a quarter of the devices planned over five years, and technology emissions data passed the auditors’ readiness review.

<a id="tbl-23-2"></a>



Table 23.2: Reference retailer sustainability and responsibility facts

| Fact | Value |
|:---|:---|
| Sustainability reporting | In scope of amended CSRD; first report for FY 2027 |
| Material topics | Climate change, packaging waste, supply chain working conditions |
| Technology footprint shares | Devices ~1/2, data centres ~1/3, cloud remainder |
| Store handheld refresh | 4 → 5 years, with repair and battery contracts |
| SCI measure | Per online order, checkout and order services |
| Technology emissions per online order | ~−30% after data centre exit (consistent method) |
| Accessibility standard | <span data-source="w3c-2023-web-content-accessibility">WCAG 2.2</span> AA; checkout, account and returns journeys audited; self-checkout added |
| Ethics review panel | Monthly; reviewed workforce scheduling feature |
| Sustainability data product owner | Finance |
| Carbon-aware batch scheduling | On the shared orchestration platform; ~1/3 of scheduled batch runs after 6 months |



> [!NOTE]
>
> ### Review Checklist — Sustainable and Responsible Enterprise Architecture
>
> - Sustainability is a driver in the motivation model and a principle in the catalogue.
> - Technology emissions are accounted for by <span data-source="ghg-protocol-corporate-standard">GHG Protocol</span> scope and category.
> - Applicable sustainability reporting rules and their current scope are tracked with legal and finance.
> - Sustainability data is a governed data product with lineage and controls.
> - Sustainability criteria are part of options analysis, business cases and tier 1 reviews.
> - The full technology footprint, including devices and purchased services, is measured.
> - Products with high volumes track a carbon intensity rate per functional unit.
> - Green software practices are built into paved roads and platform defaults.
> - Hardware lifecycle and data retention decisions consider embodied emissions.
> - Responsible technology principles are linked to review triggers and decision records.
> - Systems affecting customers or employees receive ethics and impact reviews.
> - Privacy by design is provided through shared capabilities and standards.
> - Manipulative design patterns are prohibited in the design system.
> - WCAG 2.2 AA is an enterprise standard implemented in the design system.
> - Sustainability data has documented methods, lineage and controls ready for assurance.
> - Flexible workloads can be scheduled by carbon intensity on the shared platform.
> - Accessibility information is published and user feedback reaches the owning team.
> - Accessibility is tested automatically, manually and with disabled users, and required in procurement.
> - Sustainability, ethics and accessibility measures appear in the architecture scorecard.

<a id="sec_23_6"></a>

## 23.6 Chapter Review

<a id="sec_23_6_1"></a>

### 23.6.1 Key Takeaways

- Sustainability goals need reporting built on reliable data, best as a data product on the enterprise data platform.
- Technology emissions come from devices, hosting and software; focus first where the estate’s footprint is largest.
- Responsible technology is embedded in platforms, standards and design systems rather than left to principles alone.
- Accessibility and inclusion are enterprise standards, delivered through an accessible design system and procurement requirements.
- Compare emissions only on a consistent basis; mixing market-based and location-based figures produces false progress.

<a id="sec_23_6_2"></a>

### 23.6.2 Review Questions

1.  How should sustainability reporting be built, and why as a data product (<a href="#sec-sustainability-reporting">Section 23.1</a>)?
2.  Where should a technology emissions reduction effort start (<a href="#sec-green-it">Section 23.2</a>)?
3.  How can responsible technology be embedded so that it changes design decisions (<a href="#sec-responsible-technology">Section 23.3</a>)?
4.  How can accessibility be achieved across many products (<a href="#sec-accessibility-inclusion">Section 23.4</a>)?
5.  In the data centre exit example, why were certificates rejected as a substitute for reduction, and what was wrong with the first SCI comparison (<a href="#sec-sustainability-worked-example">Section 23.5</a>)?

<a id="sec_23_7"></a>

## 23.7 Further Reading

<!-- library:further-reading ch23 -->

- Currie, A., Hsu, S. and Bergman, S. *Building Green Software*. O’Reilly, 2024. Principles and practices of green software.
- ISO/IEC 21031:2024. *Information Technology — Software Carbon Intensity (SCI) Specification*.
- Green Software Foundation. Guidance and patterns on software carbon intensity.
- World Resources Institute and World Business Council for Sustainable Development. *The Greenhouse Gas Protocol: A Corporate Accounting and Reporting Standard*, revised edition. 2004. Corporate greenhouse gas accounting, with the Scope 2 and Scope 3 standards.
- Directive (EU) 2022/2464 of the European Parliament and of the Council of 14 December 2022 as regards corporate sustainability reporting (CSRD). Corporate sustainability reporting, as amended by Omnibus I, with the European Sustainability Reporting Standards.
- W3C. *Web Content Accessibility Guidelines (WCAG) 2.2*. 2023.
- Directive (EU) 2019/882 on the accessibility requirements for products and services (European Accessibility Act). The European Accessibility Act.
- ETSI, CEN and CENELEC. *EN 301 549 V4.1.1: Accessibility Requirements for ICT Products and Services*. 2026. Accessibility requirements for ICT products and services.
- Barrett, D. J. *Responsible Software Engineering*. O’Reilly Media, 2025. Responsible engineering in practice.

<!-- /library -->

- *Solutions Architecture Handbook*, [Chapter 18](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch18-architecture-evolution-and-economics.md): efficiency and sustainability in solution evolution.

---

← [22. Enterprise AI Strategy and Governance](ch22-enterprise-ai-strategy-and-governance.md) · [Contents](../../README.md) · [Conclusions](../back-matter/conclusions.md) →
