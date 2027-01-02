← [12. Enterprise Integration and API Strategy](ch12-enterprise-integration-and-api-strategy.md) · [Contents](../../README.md) · [14. Cloud and Platform Strategy](ch14-cloud-and-platform-strategy.md) →

<a id="sec-technology-architecture-standards"></a>

# 13. Technology Architecture and Standards

Technology architecture at enterprise level is the management of the technology estate as a portfolio: which platforms, products and infrastructure the enterprise uses, which it prefers, which it is phasing out and how it decides about new ones. Left unmanaged, the estate fragments into many products and versions, each with its own skills, licences and support dates, and obsolescence arrives as a series of crises. This chapter explains the technology reference model that structures the estate, the standards catalogue and technology radar that guide choices, lifecycle and obsolescence management, how to manage innovation and emerging technology, the hosting and infrastructure portfolio, and technical debt at portfolio level. Cloud strategy and platforms, which build on these foundations, follow in <a href="ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy">Chapter 14</a>.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The enterprise runs many products and versions for the same purpose.
> - End-of-support dates for databases, operating systems or runtimes repeatedly surprise the enterprise.
> - Teams adopt new technologies without a route for evaluation, or are blocked from trying any.
> - A data centre strategy, hosting consolidation or edge investment is being planned.
> - Technical debt is discussed in every team but invisible in investment decisions.

> [!TIP]
>
> ### Key Takeaway
>
> Keep a small set of preferred technologies per category, each with an owner, a lifecycle state and support dates; give teams a clear, fast route to try something new; and manage obsolescence and technical debt as funded portfolio work rather than as emergencies.

<a id="sec-technology-reference-model"></a>

## 13.1 Technology Reference Model

A technology reference model (TRM) is a classification of the technology categories the enterprise uses. It gives the standards catalogue, the inventory and the radar a common structure, so that the estate can be analysed category by category. <a href="#fig-13-1">Figure 13.1</a> shows the top-level categories of a technology reference model.



<a id="fig-13-1"></a>

![Top-level categories of a technology reference model](../../assets/diagrams/rendered/ch13-trm.png)

*Figure 13.1: Top-level categories of a technology reference model*



<a id="sec_13_1_1"></a>

### 13.1.1 Purpose and Structure of a TRM

**Definition.** A technology reference model is a taxonomy of technology services and categories, from infrastructure through platforms to engineering and operations tools, against which the enterprise’s technologies and standards are classified. Earlier versions of the <span data-source="togaf-10-fundamental-content">TOGAF Standard</span> published a generic TRM; enterprises now usually define their own, drawing on such references.

**Purpose.** The TRM makes the estate comparable and complete: every technology has a place, overlaps in a category become visible and gaps can be identified.

**What it includes.** Top-level categories such as infrastructure, application platforms, data platforms, integration, security, engineering toolchain, operations and end-user computing. Two or three levels of subcategories, such as relational databases or container orchestration. Definitions for each category. A link to the capability map, through the technology services that support applications.

**Why it is needed.** Without a common classification, catalogues and inventories are lists that cannot be compared. With one, the enterprise can ask how many products it uses for each purpose and whether that number is justified.

<a id="sec_13_1_2"></a>

### 13.1.2 Technology Services and Building Blocks

**Definition.** Technology services are the capabilities technology provides to applications — compute, storage, messaging, identity, observability — and technology building blocks are the products and configurations that implement them.

**Purpose.** Describing technology as services lets applications depend on capabilities rather than on specific products, which makes changing products easier.

**What it includes.** A catalogue of technology services with their consumers, service levels and the building blocks that implement each. Standard configurations, such as an approved database configuration with backup and encryption. Links from applications to the technology services they use. The <span data-source="archimate-3-2">ArchiMate</span> technology layer concepts as a modelling basis (<a href="ch05-modelling-and-architecture-repository.md#sec-modelling-repository">Chapter 5</a>).

**Why it is needed.** When applications depend directly on products and versions, every product change touches every application. Service-based descriptions reveal which changes are local to a platform team and which ripple into applications.

<a id="sec_13_1_3"></a>

### 13.1.3 Technology Inventory

**Definition.** The technology inventory records the technology products and versions in use, where they run and which applications depend on them.

**Purpose.** It is the factual basis for obsolescence management, licence management, security response and standardization.

**What it includes.** Products and versions harvested from the configuration database, software asset management and cloud inventories. Instances by environment and location. Dependencies from applications to technologies. Support dates from vendors and communities. Licence entitlements and usage.

**Why it is needed.** When a critical vulnerability is announced in a widely used library or product, the first question is where it is used. An enterprise without a technology inventory cannot answer quickly.

<a id="sec_13_1_4"></a>

### 13.1.4 Software Supply Chain and Components

**Definition.** The software supply chain comprises the third-party and open-source components, libraries and images that the enterprise’s applications include, and the processes that bring them in.

**Purpose.** Most of the code the enterprise runs was written by others; managing that dependency is part of technology architecture.

**What it includes.** Software bills of materials (SBOMs) for applications. Approved sources and registries for components and images. Policies for component age, licences and known vulnerabilities, checked in pipelines (<a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>). Ownership of shared base images and libraries by platform teams. Monitoring of upstream projects’ health for critical components.

**Why it is needed.** Supply chain attacks and abandoned open-source dependencies are now common sources of security incidents and unplanned work. Enterprise-level visibility and policy reduce both.

<a id="sec_13_1_5"></a>

### 13.1.5 Licence and Software Asset Management

**Definition.** Software asset management tracks the licences, subscriptions and entitlements the enterprise holds against actual use, across on-premises, cloud and SaaS technologies.

**Purpose.** It avoids both overspending on unused licences and the financial exposure of under-licensing, and it informs technology decisions with real cost data.

**What it includes.** Entitlements from contracts linked to catalogue entries. Usage measured from the technology inventory and cloud billing. Licence models and their architectural implications, for example per-core licensing that penalizes certain deployment patterns. Renewal calendars shared with the technology authority. Reports of unused and under-licensed products.

**Why it is needed.** Licence models influence architecture more than is often recognized: a choice of virtualization, container platform or cloud region can change licence costs substantially. Architects who see licence data make better technology decisions, and the enterprise avoids audit surprises.

**Example.** The reference retailer’s TRM had eight top-level categories and 46 subcategories. The technology inventory, harvested from the configuration database and cloud accounts, held about 1,900 product-version instances. The first classification showed nine database products in 23 versions, and four observability tools with overlapping functions.

> [!WARNING]
>
> ### Common Pitfall
>
> A reference model that nobody uses. An elaborate TRM is published as a diagram and never connected to the inventory or the catalogue. Use the TRM as the classification key of both, so that every product and standard sits in a category.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the source of the TRM.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Own TRM based on published references | Most enterprises | Fits the estate; requires initial design effort |
> | Tool vendor’s default taxonomy | Repository tool provides one | Fast; may not match the enterprise’s categories |
> | Cloud provider’s service categories | Mostly cloud-native estate | Familiar to engineers; weak for on-premises and edge |

<a id="sec-standards-catalogue-radar"></a>

## 13.2 Standards Catalogue and Technology Radar

The standards catalogue states which technologies the enterprise prefers, permits or forbids in each category; the technology radar communicates where technologies stand and where they are moving. <a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a> described the lifecycle of standards in general; this section applies it to technology. <a href="#fig-13-2">Figure 13.2</a> shows the technology radar rings and the reference retailer’s database category.



<a id="fig-13-2"></a>

![Technology radar rings and the reference retailer’s database category](../../assets/diagrams/rendered/ch13-radar.png)

*Figure 13.2: Technology radar rings and the reference retailer’s database category*



<a id="sec_13_2_1"></a>

### 13.2.1 The Technology Standards Catalogue

**Definition.** The technology standards catalogue lists, for each category of the TRM, the products and versions the enterprise has approved, with lifecycle states, owners, conditions of use and support dates.

**Purpose.** It tells teams what to use, reduces variety and concentrates skills and support.

**What it includes.** Entries per category, typically one or two preferred choices. For each: lifecycle state (<a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>), approved versions, owner, conditions such as “for analytical workloads only”, support dates and the paved road that provides it, if any. Machine-readable form so that pipelines can check compliance.

**Why it is needed.** Every additional product in a category multiplies operational effort, security patching and skill needs. A catalogue with a small number of preferred choices keeps the estate manageable.

<a id="sec_13_2_2"></a>

### 13.2.2 The Technology Radar

**Definition.** A technology radar is a periodic publication that places technologies, techniques and platforms in rings — commonly adopt, trial, assess and hold — to show the enterprise’s current position and direction.

**Purpose.** The radar communicates technology direction in a form engineers read, and invites them into the discussion.

**What it includes.** Rings aligned with catalogue lifecycle states: adopt for active preferred choices, trial for technologies in named pilots, assess for technologies worth exploring, hold for contained technologies with no new use. Quadrants such as techniques, tools, platforms and languages and frameworks. Short explanations for each placement and for movements since the last edition. Proposals from engineering communities.

Each radar ring corresponds to a lifecycle state of the standards catalogue (<a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>), so the radar and the catalogue never disagree.

<a id="tbl-13-1"></a>



Table 13.1: Technology radar rings and catalogue lifecycle states

| Ring | Catalogue lifecycle state | Meaning for teams |
|:---|:---|:---|
| Adopt | Active | Preferred choice; use by default |
| Trial | Trial | Allowed for named pilots with learning goals |
| Assess | Proposed | Worth exploring; not for production |
| Hold | Contained | Existing use tolerated; no new use |



**Why it is needed.** Catalogues tell teams what is allowed; radars tell them what is changing and why. A radar built with engineers is also one of the most effective ways for architects to stay connected with the people who use technology every day.

<a id="sec_13_2_3"></a>

### 13.2.3 Standardization and Variety

**Definition.** Standardization is the deliberate reduction of variety in a category, balanced against the benefits of variety for specific needs.

**Purpose.** It obtains economies of scale in skills, support and licences without forcing unsuitable technologies on teams.

**What it includes.** A target number of choices per category, justified by needs. Criteria for allowing an additional choice, such as a workload type the preferred choice cannot serve. Consideration of the cost of variety: operations, security, skills and licences. Periodic review of categories with too many products.

**Why it is needed.** Total standardization stifles teams and leads to workarounds; no standardization leads to an unmanageable estate. Making the balance explicit per category allows variety where it pays.

<a id="sec_13_2_4"></a>

### 13.2.4 Evaluating and Selecting Technologies

**Definition.** Technology evaluation is the structured assessment of candidate products or platforms against criteria before they are added to the catalogue.

**Purpose.** It ensures that new standards are chosen for fit and total cost, not for popularity or a single team’s preference.

**What it includes.** Requirements derived from the category and its consumers. Criteria: functional fit, non-functional properties, operability, security, cost model, vendor or community viability, skills available, exit cost and fit with principles. Hands-on proofs of concept with real workloads. A recorded decision. <a href="ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">Chapter 7</a>’s Wardley mapping to judge whether the category is a commodity best consumed as a service.

**Why it is needed.** Technology choices outlast the people who make them. A recorded evaluation lets successors understand the choice and revisit it when circumstances change.

<a id="sec_13_2_5"></a>

### 13.2.5 Technology Owners and Communities

**Definition.** Technology owners are the people accountable for each catalogue category or product — its lifecycle, configuration standards, support and roadmap — and technology communities are the groups of practitioners who use and improve it.

**Purpose.** Ownership keeps standards current; communities keep them practical and spread knowledge.

**What it includes.** An owner for every catalogue entry, usually in a platform or engineering team. Responsibilities: monitoring support dates and vendor direction, maintaining the paved road, answering questions and proposing lifecycle changes. Communities of practice by category, such as data, front end or observability, that contribute to the radar and review standards. Recognition of contributions.

**Why it is needed.** Catalogue entries without owners decay, and standards written without practitioners are ignored. Owners and communities make technology standards a living part of engineering rather than a document maintained by architects alone.

**Example.** The reference retailer published its first technology radar with 68 entries, built in two workshops with the engineering community. In the database category, two relational and one document database were placed in adopt, a time-series database in trial for store sensor data, and five database products in hold. The radar was republished every six months.

> [!WARNING]
>
> ### Common Pitfall
>
> A radar disconnected from the catalogue. The radar celebrates new technologies while the catalogue, which pipelines enforce, still lists old ones, and teams receive contradictory signals. Keep the radar’s rings and the catalogue’s lifecycle states in one source.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how many preferred choices to allow per category.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One preferred choice | Commodity categories; scale matters | Lowest cost and effort; poor fit for unusual needs |
> | Two or three choices by workload type | Categories with distinct workload types | Good fit; manageable variety |
> | Open choice within guardrails | Fast-moving categories; strong teams | Innovation; risk of fragmentation |

The technology and infrastructure choices for one solution are discussed in the [*Solutions Architecture Handbook*, Chapter 12](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md).

<a id="sec-technology-lifecycle"></a>

## 13.3 Technology Lifecycle and Obsolescence

Every technology version has a support end date. Managing obsolescence means knowing those dates for the whole estate, seeing which applications they affect and planning upgrades or replacements in time. <a href="ch11-application-portfolio-management.md#sec-application-portfolio-management">Chapter 11</a> described the application view; this section covers the technology view. <a href="#fig-13-3">Figure 13.3</a> traces the path from catalogue and instances to a funded obsolescence plan.



<a id="fig-13-3"></a>

![From catalogue and instances to a funded obsolescence plan](../../assets/diagrams/rendered/ch13-obsolescence.png)

*Figure 13.3: From catalogue and instances to a funded obsolescence plan*



<a id="sec_13_3_1"></a>

### 13.3.1 Support Dates and Version Policies

**Definition.** Version policies define which versions of each technology are allowed, based on vendor or community support dates, and how quickly new versions must be adopted.

**Purpose.** They keep the estate on supported versions and spread upgrade work over time.

**What it includes.** Support dates for each catalogue entry, from vendor lifecycle publications. Policies such as “no more than two major versions in production” or “upgrade within twelve months of a new long-term support release”. Exceptions with expiry (<a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>).

**Why it is needed.** Without policies, upgrades are postponed until support ends, and many applications must be upgraded at once under pressure.

<a id="sec_13_3_2"></a>

### 13.3.2 The Forward View of Obsolescence

**Definition.** The forward view combines support dates with the technology inventory and application dependencies to show what will become unsupported, where and when, over a two- to three-year horizon.

**Purpose.** It turns end-of-support dates into a plan with lead time.

**What it includes.** A timeline of expiring versions, with the number of instances and applications affected. Criticality of the affected applications. Planned remediation for each. Reports to the portfolio forum and inclusion in the roadmap (<a href="ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">Chapter 16</a>).

**Why it is needed.** Upgrading dozens of applications takes years. A forward view makes the scale visible early enough to plan and fund it.

<a id="sec_13_3_3"></a>

### 13.3.3 Platform-Led Upgrades

**Definition.** Platform-led upgrades are upgrades carried out by platform teams for shared technology — managed databases, container platforms, base images — so that application teams receive new versions with little effort.

**Purpose.** They concentrate upgrade work where it is most efficient and reduce the burden on application teams.

**What it includes.** Managed services and shared platforms that handle minor and patch upgrades automatically. Major upgrades planned by the platform team with compatibility testing. Automated dependency updates in application repositories. Measures of version currency across the estate.

**Why it is needed.** Upgrades done separately by every application team repeat the same work and are always lower priority than features. Platforms that absorb the work make currency the default. Titus Winters, Tom Manshreck and Hyrum Wright’s *Software Engineering at Google* describes how central teams make large-scale upgrades across a codebase economical.

<a id="sec_13_3_4"></a>

### 13.3.4 Hardware and Device Lifecycle

**Definition.** Hardware and device lifecycle management plans the refresh of physical assets — servers, network equipment, store devices, handheld scanners, point-of-sale terminals and employee devices — in line with vendor support and business needs.

**Purpose.** Physical assets have long procurement and rollout times, and their obsolescence can block software changes or create security exposure.

**What it includes.** An inventory of physical assets by type, location and age. Support and security patch dates for firmware and embedded operating systems. Refresh cycles aligned with budgets. Dependencies between devices and applications, such as a point-of-sale application that requires a newer terminal. Sustainability considerations for refresh and disposal, developed in <a href="ch23-sustainable-and-responsible-enterprise-architecture.md#sec-sustainable-responsible-ea">Chapter 23</a>.

**Why it is needed.** A store application upgrade that requires new terminals in 220 stores is a hardware programme as much as a software change. Planning both together avoids rollouts that stall for lack of devices.

<a id="sec_13_3_5"></a>

### 13.3.5 Strategic Technology Suppliers

**Definition.** Strategic technology suppliers are the vendors and providers on which a large share of the estate depends — a cloud provider, a database vendor, an ERP vendor — and whose roadmaps, commercial terms and health shape the enterprise’s technology options.

**Purpose.** Managing these relationships at enterprise level aligns the enterprise’s roadmap with the suppliers’ and keeps dependence within acceptable limits.

**What it includes.** A short list of strategic suppliers with the share of the estate and spend each represents. Regular roadmap briefings and influence through user groups. Contract strategies that preserve flexibility, such as avoiding long commitments on technologies in hold. Concentration and exit assessments, linked to the third-party risk requirements of <a href="ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">Chapter 15</a>.

**Why it is needed.** A vendor’s decision to end a product line, change its licensing or be acquired can force years of unplanned work. Watching strategic suppliers closely gives the enterprise time to respond.

**Example.** The reference retailer’s forward view showed that 41 database instances, supporting 12 applications, ran on two versions that would lose support within 18 months. Thirty were moved to the managed database service, where the platform team handled future upgrades, and the remaining 11 were upgraded in place by their teams; none was unsupported on the end-of-support date.

> [!WARNING]
>
> ### Common Pitfall
>
> Tracking end-of-support only for major products. Databases and operating systems are tracked, but runtimes, frameworks and libraries are not, and an unsupported framework version is discovered during a security incident. Include all layers that receive security fixes in the forward view.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who performs upgrades of shared technology.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Platform teams through managed services | Shared platforms exist | Efficient and current; less control for application teams |
> | Application teams with central tracking | Diverse technologies | Teams control timing; slower and uneven |
> | Vendor-managed (SaaS, managed services) | Commodity categories | No upgrade effort; dependence on vendor schedules |

<a id="sec-innovation-management"></a>

## 13.4 Innovation and Emerging Technology Management

Standards reduce variety; innovation needs some. An enterprise that only standardizes falls behind, and one that adopts everything fragments. This section describes how to give new technologies a structured route from idea to adoption. <a href="#fig-13-4">Figure 13.4</a> shows the route from idea to catalogue in the reference retailer’s first year.



<a id="fig-13-4"></a>

![The route from idea to catalogue in the reference retailer’s first year](../../assets/diagrams/rendered/ch13-innovation.png)

*Figure 13.4: The route from idea to catalogue in the reference retailer’s first year*



<a id="sec_13_4_1"></a>

### 13.4.1 Scanning and Selecting

**Definition.** Technology scanning is the continuous observation of emerging technologies relevant to the enterprise; selection decides which to explore.

**Purpose.** It ensures that the enterprise sees relevant developments early and spends exploration effort on those with strategic potential.

**What it includes.** Sources: engineering communities, vendors, analysts, research and peers. Selection criteria: link to strategic goals and differentiating capabilities (Chapters <a href="ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">7</a> and <a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">8</a>), maturity, and potential to replace a costly current practice. A backlog of candidates on the radar’s assess ring.

**Why it is needed.** Without scanning, the enterprise adopts new technologies only when a vendor or a team pushes them. Without selection, it explores everything and finishes nothing.

<a id="sec_13_4_2"></a>

### 13.4.2 Experiments and Pilots

**Definition.** Experiments are time-boxed, low-cost tests of a technology against a hypothesis; pilots use it in a limited production setting to validate it at scale.

**Purpose.** They generate evidence for adoption decisions while limiting risk and cost.

**What it includes.** A hypothesis with measurable success criteria. A time box and budget. A sponsor from the business where possible. Guardrails for data and security, often a sandbox environment. A decision at the end: adopt, extend or stop. Publication of the results, including failures.

**Why it is needed.** Experiments without hypotheses become hobby projects; pilots without exit criteria become unplanned production systems. Structure protects both the enterprise and the innovators.

<a id="sec_13_4_3"></a>

### 13.4.3 From Experiment to Standard

**Definition.** The route from experiment to standard is the path by which a successful technology moves from the trial ring into the catalogue, with an owner, support model and paved road.

**Purpose.** It ensures that adopted innovations become supportable standards rather than isolated islands.

**What it includes.** A decision by the technology authority based on experiment results. An owner and a support model. Integration into platforms and paved roads. Training. Placement in the adopt ring and the catalogue. Retirement plans for technologies it replaces.

**Why it is needed.** Many enterprises are good at pilots and poor at scaling them. A defined route turns successful experiments into enterprise capability.

<a id="sec_13_4_4"></a>

### 13.4.4 Innovation Governance and Funding

**Definition.** Innovation governance defines who can start experiments, how they are funded and how results are reviewed.

**Purpose.** It makes innovation a managed portfolio rather than a set of individual initiatives.

**What it includes.** A small, ring-fenced budget for experiments. A light approval route, often by a technology council with business representation. A portfolio view of experiments and their outcomes. Measures such as the number of experiments, the share leading to adoption and the time from idea to decision.

**Why it is needed.** Innovation funded from project budgets disappears when projects are under pressure. A small, protected budget with light governance keeps it going.

<a id="sec_13_4_5"></a>

### 13.4.5 Managing the Risks of Emerging Technology

**Definition.** Emerging technology risk management identifies and controls the risks that new technologies bring before they are widely adopted: immature products, unclear licensing, security weaknesses, regulatory uncertainty and dependence on small vendors.

**Purpose.** It lets the enterprise explore early without exposing customers, data or operations to risks that mature technologies have already resolved.

**What it includes.** A short risk checklist for experiments, covering data used, security controls, licensing and vendor viability. Sandbox environments with synthetic or masked data. Contract terms for pilots that protect data and allow exit. Review by security and legal functions for experiments that touch customer data or regulated processes. Re-assessment of risks before moving from trial to adopt.

**Why it is needed.** The value of exploring early is lost if a pilot leaks data or locks the enterprise into an immature vendor. Proportionate controls let innovation proceed safely.

**Example.** The reference retailer ran a technology council every quarter with the chief architect, the head of engineering and two business representatives. In its first year, 18 ideas were considered, six experiments run and two technologies adopted: computer vision for shelf availability checks in stores, and a time-series database for store sensor data. Experiments with generative AI were governed through the process of <a href="ch22-enterprise-ai-strategy-and-governance.md#sec-enterprise-ai">Chapter 22</a>.

> [!WARNING]
>
> ### Common Pitfall
>
> Pilots that never end. A pilot succeeds, users depend on it and it keeps running in the sandbox without support or security controls. Every pilot needs an end date and a decision; a pilot that users depend on must either become a supported standard or stop.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to organize innovation.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Distributed experiments with central council | Most enterprises | Broad participation; needs light coordination |
> | Dedicated innovation lab | Strategic need for rapid exploration | Focus and skills; risk of disconnect from operations |
> | Vendor-led innovation | Small technology function | Low cost; limited to vendors’ agendas |

<a id="sec-hosting-infrastructure"></a>

## 13.5 Hosting and Infrastructure Portfolio

The hosting and infrastructure portfolio covers where the enterprise’s workloads run — owned data centres, colocation, public cloud, SaaS and the edge — and the networks and end-user infrastructure that connect them. Its shape determines cost, resilience and flexibility. <a href="#fig-13-5">Figure 13.5</a> shows the reference retailer’s hosting portfolio.



<a id="fig-13-5"></a>

![The reference retailer’s hosting portfolio](../../assets/diagrams/rendered/ch13-hosting.png)

*Figure 13.5: The reference retailer’s hosting portfolio*



<a id="sec_13_5_1"></a>

### 13.5.1 Hosting Options and Placement Principles

**Definition.** Hosting options are the environments in which workloads can run; placement principles state which workloads belong where.

**Purpose.** Principles make placement decisions consistent and aligned with strategy, instead of being decided project by project.

**What it includes.** Options: owned data centres, colocation, private cloud, public cloud, SaaS and edge locations. Principles such as “SaaS where the capability is a commodity”, “public cloud by default for new workloads”, “edge only for workloads that must run when a site is disconnected”, and constraints for data residency and latency. Links to the cloud strategy of <a href="ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy">Chapter 14</a>.

**Why it is needed.** Placement decisions made without principles produce an estate spread across every option, with the costs of all of them.

<a id="sec_13_5_2"></a>

### 13.5.2 Data Centre Strategy

**Definition.** Data centre strategy decides the future of the enterprise’s own data centres: keep, consolidate, move to colocation or exit.

**Purpose.** Data centres carry large fixed costs and long contracts; decisions about them shape the infrastructure portfolio for a decade.

**What it includes.** The current footprint, costs, contracts and condition. Workloads in each, with their target placement. Dependencies that make some workloads hard to move, such as legacy hardware or latency to stores. A sequenced exit or consolidation plan aligned with application dispositions (<a href="ch11-application-portfolio-management.md#sec-application-portfolio-management">Chapter 11</a>) and with the resilience needs of important business services (<a href="ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">Chapter 15</a>).

**Why it is needed.** Data centre exits succeed only when the application portfolio is planned with them; otherwise the last workloads keep the building open for years.

<a id="sec_13_5_3"></a>

### 13.5.3 Edge and Site Infrastructure

**Definition.** Edge infrastructure is the computing, storage and network at the enterprise’s operational sites — stores, warehouses, factories, branches — that runs workloads needing local processing or continued operation when disconnected.

**Purpose.** For enterprises with physical operations, the edge is where most users and many critical processes are, and where resilience is often weakest.

**What it includes.** Standard site profiles by type, such as large store, small store and distribution centre. Local workloads such as point of sale, store stock and devices. Central management of edge systems from the cloud or data centre. Connectivity and offline operation requirements. Lifecycle and refresh plans for site hardware.

**Why it is needed.** Edge estates are large and distributed, and failures affect customers directly. A standard profile and central management turn hundreds of sites into one manageable platform.

<a id="sec_13_5_4"></a>

### 13.5.4 Network and End-User Infrastructure

**Definition.** Network and end-user infrastructure covers the wide area and site networks, internet and cloud connectivity, and the devices employees use.

**Purpose.** These are the foundations on which every application depends; their capacity, resilience and security set limits on what the architecture can do.

**What it includes.** Network topology and connectivity to cloud and partners. Capacity and resilience by site type. Device standards for offices, stores and warehouses. Secure access consistent with the zero trust strategy of <a href="ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">Chapter 15</a>. Lifecycle and refresh plans.

**Why it is needed.** Architectural plans that assume connectivity or devices that sites do not have fail at rollout. Including them in the portfolio keeps plans realistic.

<a id="sec_13_5_5"></a>

### 13.5.5 Infrastructure Resilience by Design

**Definition.** Infrastructure resilience by design is the arrangement of hosting, network and edge infrastructure so that important business services can tolerate the loss of a site, a provider or a connection within their impact tolerances.

**Purpose.** It translates the enterprise’s resilience obligations and principles into infrastructure patterns that every service can use.

**What it includes.** Resilience tiers with standard infrastructure patterns, such as multi-zone deployment within one region, multi-region active-passive and offline-capable edge operation. A mapping of important business services to tiers. Testing of failover at the infrastructure level. Concentration risk analysis, for example many services depending on one data centre or one network provider. The operational resilience framework of <a href="ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">Chapter 15</a> sets the requirements.

**Why it is needed.** Resilience designed service by service is inconsistent and expensive. Standard tiers let each service choose a level of resilience and inherit a tested design.

**Example.** The reference retailer ran an owned primary data centre and a colocation secondary site, public cloud landing zones, SaaS and edge servers in its stores. The 180 own stores became 220 when the acquired stores joined in 2026. Seven of the 23 important-service applications ran only in the primary data centre (<a href="ch01-enterprise-architecture-foundations.md#sec-enterprise-architecture-foundations">Chapter 1</a>). The data centre strategy set an exit from the owned site within three years, sequenced with the ERP replacement and the migration of the seven important-service applications, which were moved first.

> [!WARNING]
>
> ### Common Pitfall
>
> Announcing a data centre exit date before the application plan exists. The date is set, migrations start with the easiest workloads and the difficult ones — legacy systems, hardware dependencies — remain when the date arrives. Plan the exit from the hardest workloads backward.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the future of an owned data centre.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Exit to cloud and colocation | Facility ageing; cloud strategy in place | Lower fixed costs; migration programme and new skills |
> | Consolidate and keep | Significant workloads must stay on-premises | Control; continued capital and facility costs |
> | Move to colocation | Facility risk is the main driver | Facility risk removed; same operating model |

<a id="sec-portfolio-technical-debt"></a>

## 13.6 Technical Debt at Portfolio Level

Technical debt — the future cost created by expedient technical choices — exists in every application. At portfolio level, the question is how much the enterprise carries, where it hurts most and how much capacity to spend paying it down. <a href="#fig-13-6">Figure 13.6</a> shows how technical debt is managed at portfolio level.



<a id="fig-13-6"></a>

![Managing technical debt at portfolio level](../../assets/diagrams/rendered/ch13-debt.png)

*Figure 13.6: Managing technical debt at portfolio level*



<a id="sec_13_6_1"></a>

### 13.6.1 Making Debt Visible

**Definition.** Portfolio-level debt visibility is the aggregation of technical debt items from teams, reviews, scans and incidents into a register that shows its extent and impact across the estate.

**Purpose.** It lets executives see debt alongside other investment needs, rather than hearing about it only through team complaints.

**What it includes.** A register of significant debt items with the applications and capabilities affected, the impact on change speed, risk or cost, an estimate of remediation effort and an owner. Sources: team backlogs, architecture reviews, static analysis and vulnerability scans, exceptions (<a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>) and incident analyses. Classification by type, such as architecture, code, infrastructure, data and integration debt (<a href="ch12-enterprise-integration-and-api-strategy.md#sec-enterprise-integration-api">Chapter 12</a>).

**Why it is needed.** Debt that is only visible inside teams cannot compete for funding with new features. A register gives it a voice in the portfolio.

<a id="sec_13_6_2"></a>

### 13.6.2 Prioritizing Debt by Business Impact

**Definition.** Prioritizing debt by business impact ranks debt items by their effect on capabilities, value streams and risk, not by technical severity alone.

**Purpose.** It focuses remediation on debt that slows strategic change or creates material risk.

**What it includes.** Mapping of debt items to capabilities and their strategic importance (<a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">Chapter 8</a>). Measures of effect, such as lead time for changes in affected applications, incident frequency and security exposure. Grouping of debt items that can be remediated together, often as part of planned capability increments.

**Why it is needed.** Not all debt needs to be paid. Debt in a tolerated application that rarely changes can be carried; debt in a differentiating capability that changes weekly cannot.

<a id="sec_13_6_3"></a>

### 13.6.3 Capacity Allocation and Funding

**Definition.** Capacity allocation reserves a share of delivery capacity or budget for debt remediation, set at portfolio level and adjusted by domain.

**Purpose.** It ensures that debt is paid down continuously, without relying on each team winning an argument for every item.

**What it includes.** A default share of team capacity, often between 10% and 20%, for maintenance and debt. Larger, funded remediation items on the roadmap for structural debt. Measures that show whether debt is growing or shrinking. Review of the allocation at each planning cycle.

**Why it is needed.** Without reserved capacity, debt remediation loses every prioritization contest until it causes an outage or blocks a strategic initiative, when it becomes far more expensive.

<a id="sec_13_6_4"></a>

### 13.6.4 Large-Scale Remediation

**Definition.** Large-scale remediation addresses debt that spans many applications or teams, such as a deprecated framework used everywhere or an obsolete integration pattern.

**Purpose.** It applies techniques that make cross-cutting changes efficient and safe.

**What it includes.** Central tooling and automation for repetitive changes. Migration guides and paved roads to the new target. Tracking of progress across repositories. Sequencing with other changes. Maude Lemaire’s *Refactoring at Scale* describes how to plan and execute such efforts.

**Why it is needed.** Cross-cutting debt cannot be fixed by individual teams acting alone; it needs an owner and a plan at portfolio level.

<a id="sec_13_6_5"></a>

### 13.6.5 Measuring Debt Trends

**Definition.** Debt trend measures show whether the enterprise’s technical debt is growing or shrinking over time, and where.

**Purpose.** They tell executives whether the capacity reserved for debt is enough and whether new debt is being created faster than old debt is removed.

**What it includes.** Debt items added and closed per quarter. Estimated remediation effort outstanding, by domain. Indicators that correlate with debt, such as lead time for changes, change failure rate and incident counts for affected applications. Share of the estate on supported technology versions.

**Why it is needed.** A register shows the stock of debt; trends show the flow. Without trends, the enterprise cannot tell whether its policies are working until the next crisis.

**Example.** The reference retailer’s debt register held about 140 significant items after the first collection. The 20 items with the largest business impact were concentrated in the order capture and orchestration applications and the ERP interfaces, and most were bundled into the Order Orchestration increment and the ERP encapsulation of <a href="ch12-enterprise-integration-and-api-strategy.md#sec-enterprise-integration-api">Chapter 12</a>. Each domain reserved 15% of team capacity for debt and maintenance.

> [!WARNING]
>
> ### Common Pitfall
>
> A debt register that only grows. Teams record debt diligently, the register reaches hundreds of items and nothing is funded, so teams stop recording. Pair the register with reserved capacity and report what was paid down as well as what was added.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to fund technical debt remediation.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Reserved capacity share per team | Continuous, distributed debt | Steady paydown; may not address structural debt |
> | Funded remediation initiatives | Large, cross-cutting debt | Addresses structural issues; competes with features |
> | Bundled with capability increments | Debt in areas being changed anyway | Efficient; debt elsewhere waits |

Technical debt from the solution perspective, and its identification and refactoring inside a system, are covered in the [*Solutions Architecture Handbook*, Section 18.2](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch18-architecture-evolution-and-economics.md#sec_18_2) and the [*Software Architecture Handbook*, Section 23.2](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch23-evolving-architecture.md#sec-technical-debt).

<a id="sec-technology-worked-example"></a>

## 13.7 Worked Example — Consolidating the Database Estate

*In practice:* The reference retailer’s first technology inventory showed nine database products in 23 versions, two of them approaching end of support. Database incidents were frequent, the operations team needed specialists for each product and licence costs were rising. The chief architect and the head of infrastructure were asked to propose a database strategy for the next three years.

**Context and constraints.** About 312 database instances supported the 150 applications. The ERP used its vendor’s certified database and could not change before its replacement. Several applications were SaaS and out of scope. The platform team offered a managed relational database service in the cloud.

**Step 1 — Inventory and classification.** Every instance was linked to its application, environment, version, support date and workload type: transactional, analytical, document, cache or time series.

**Step 2 — Target catalogue.** Using the evaluation criteria of <a href="#sec_13_2_4">Section 13.2.4</a>, the team chose two relational databases (one open source, one commercial for the ERP until its replacement), one document database and one cache, all available as managed services where possible. A time-series database remained in trial.

**Step 3 — Dispositions.** Products not in the target were placed in hold, with retirement dates aligned with the dispositions of the applications using them (<a href="ch11-application-portfolio-management.md#sec-application-portfolio-management">Chapter 11</a>).

**Step 4 — Forward view and migrations.** The 41 instances on versions nearing end of support were migrated or upgraded first. Further migrations were bundled with planned application changes.

**Step 5 — Platform-led operations.** New databases were provisioned through the paved road, with backup, encryption and monitoring configured by default (<a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>).

**Step 6 — Governance of the target.** The database category owner, in the platform team, became responsible for the catalogue entries, version policies and the paved road, and reported the estate’s version currency and product count to the technology council every quarter.

**Alternatives considered.** A single relational database for everything was proposed for simplicity, but document and cache workloads would have been forced into an unsuitable product. Keeping all products and outsourcing their operation was evaluated; it reduced the staffing problem but not licence costs or fragmentation.

**Failure scenario.** One migration to the managed relational service changed the default collation, and product searches in the store application began returning items in a different order. Store staff reported the problem the next morning. The migration checklist was extended with collation and character set checks, and a comparison of query results before and after was added to the migration tests.

**Outcome.** After 18 months, the estate used six database products in 11 versions, no instance was on an unsupported version and database incidents had fallen by about 40%.

<a id="tbl-13-2"></a>



Table 13.2: Reference retailer technology facts

| Fact | Value |
|:---|:---|
| TRM | 8 top-level categories, 46 subcategories |
| Technology instances in inventory | about 1,900 product-version instances |
| Database estate before / after 18 months | 9 products, 23 versions / 6 products, 11 versions |
| Database instances | about 312 |
| Instances on versions nearing end of support | 41 (30 to managed service, 11 upgraded in place) |
| Technology radar | 68 entries, republished every six months |
| Innovation in first year | 18 ideas, 6 experiments, 2 adoptions |
| Hosting | Owned primary data centre (exit in three years), colocation secondary, cloud, SaaS, edge in 180 stores (220 from 2026) |
| Technical debt register | about 140 significant items; 15% capacity reserved |



> [!NOTE]
>
> ### Review Checklist — Technology Architecture and Standards
>
> - A technology reference model classifies the inventory and the catalogue.
> - Technology services are described with their consumers and building blocks.
> - The technology inventory links products and versions to applications and locations.
> - Software components are tracked with bills of materials and pipeline policies.
> - Each catalogue category has a small number of preferred choices with owners and support dates.
> - The technology radar and the catalogue share one source for lifecycle states.
> - New technologies are evaluated against recorded criteria, including exit cost.
> - Version policies and a forward view of end-of-support dates are in place.
> - Shared technology is upgraded by platform teams where possible.
> - Experiments have hypotheses, time boxes and decisions, and successful ones become supported standards.
> - Workload placement follows written principles.
> - Data centre plans are sequenced with the application portfolio.
> - Edge sites have standard profiles and central management.
> - Technical debt is registered, prioritized by business impact and funded by reserved capacity.

<a id="sec_13_8"></a>

## 13.8 Chapter Review

<a id="sec_13_8_1"></a>

### 13.8.1 Key Takeaways

- A technology reference model gives one vocabulary for the technology estate; base it on published references rather than a vendor’s taxonomy.
- A standards catalogue and a technology radar limit the preferred choices per category, so that skills, support and security scale.
- Every technology has a lifecycle; decide who upgrades shared technology before its end-of-support date arrives.
- Innovation is managed through bounded experiments with a route to adoption or retirement.
- The hosting portfolio and portfolio-level technical debt are investment decisions, with remediation funded explicitly.

<a id="sec_13_8_2"></a>

### 13.8.2 Review Questions

1.  Where should a technology reference model come from, and why not adopt a tool vendor’s or a cloud provider’s categories (<a href="#sec-technology-reference-model">Section 13.1</a>)?
2.  How many preferred choices should a standards category allow, and what does each option cost (<a href="#sec-standards-catalogue-radar">Section 13.2</a>)?
3.  Who should perform upgrades of shared technology: platform teams, application teams or the vendor (<a href="#sec-technology-lifecycle">Section 13.3</a>)?
4.  How should technical debt be funded at portfolio level (<a href="#sec-portfolio-technical-debt">Section 13.6</a>)?
5.  In the database consolidation example, why was a single relational database for everything rejected, and what did the collation change teach the team (<a href="#sec-technology-worked-example">Section 13.7</a>)?

<a id="sec_13_9"></a>

## 13.9 Further Reading

<!-- library:further-reading ch13 -->

- The Open Group. *The TOGAF Standard, 10th Edition: Fundamental Content*. The Open Group, 2025. Technology architecture and building blocks.
- Winters, T., Manshreck, T. and Wright, H. *Software Engineering at Google*. O’Reilly Media, 2020. Large-scale change, dependency management and upgrades.
- Lemaire, M. *Refactoring at Scale*. O’Reilly, 2021. Planning and executing cross-cutting remediation.
- Fernando, C. *Solution Architecture Patterns for Enterprise*. Apress, 2023. Enterprise technology patterns.

<!-- /library -->

- *Solutions Architecture Handbook*, [Chapter 12](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md) and [Chapter 18](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch18-architecture-evolution-and-economics.md): infrastructure choices and technical debt from the solution perspective.
- *Software Architecture Handbook*, [Chapter 23](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch23-evolving-architecture.md): technical debt and large-scale change inside a system.
- Section 13.1 in the security trilogy: *Detection and Incident Response Handbook*, [Section 5.4, SIEM, Data Lake and Federated Search](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch05-security-telemetry-architecture.md#sec-telemetry-platforms) and [Section 11.2, Data and Tools for Hunting](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch11-threat-hunting-deception.md#sec-hunting-data-tools).
- Section 13.7 in the data trilogy: *Data Governance Handbook*, [Section 18.6, Consolidation and Exit](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch18-storage-strategy-and-cost-governance.md#sec-consolidation-and-exit); *Data Architecture Handbook*, [Section 23.1, Database Migration](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch23-evolving-data-architectures.md#sec-database-migration).

---

← [12. Enterprise Integration and API Strategy](ch12-enterprise-integration-and-api-strategy.md) · [Contents](../../README.md) · [14. Cloud and Platform Strategy](ch14-cloud-and-platform-strategy.md) →
