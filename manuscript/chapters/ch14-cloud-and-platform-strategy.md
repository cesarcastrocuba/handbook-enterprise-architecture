← [13. Technology Architecture and Standards](ch13-technology-architecture-and-standards.md) · [Contents](../../README.md) · [15. Enterprise Security Architecture and Risk](ch15-enterprise-security-architecture-and-risk.md) →

<a id="sec-cloud-platform-strategy"></a>

# 14. Cloud and Platform Strategy

Cloud computing changes not only where workloads run but how technology is bought, built, operated and paid for. At enterprise level, the decisions are strategic: why the enterprise uses cloud, which workloads go where, how many providers it depends on, how it governs cloud use, which internal platforms it builds on top, and how it keeps cloud spending tied to business value. This chapter explains the enterprise cloud strategy, adoption frameworks and landing zones, multi-cloud, sovereignty and exit, the portfolio of internal platforms, and cloud financial management at enterprise scale. It builds on the hosting portfolio of <a href="ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards">Chapter 13</a>; the design of cloud solutions and of an individual platform is covered in the companion books.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The enterprise is moving workloads to cloud without a stated purpose or end state.
> - Cloud accounts and subscriptions have multiplied with inconsistent security and networking.
> - The board or a regulator asks about concentration risk, data sovereignty or exit from a provider.
> - Several teams are building their own internal platforms.
> - Cloud costs grow faster than the business, and nobody can say which products or services cause them.

> [!TIP]
>
> ### Key Takeaway
>
> State why the enterprise uses cloud in business terms, give every team a governed landing zone and a small set of internal platforms treated as products, choose the degree of multi-cloud deliberately with exit plans for critical services, and manage cloud cost as unit economics owned by the teams that spend it.

<a id="sec-enterprise-cloud-strategy"></a>

## 14.1 Enterprise Cloud Strategy

A cloud strategy states why and how the enterprise will use cloud services to achieve its goals. Without one, cloud adoption is a series of project decisions that add up to an estate nobody designed. <a href="#fig-14-1">Figure 14.1</a> shows the elements of an enterprise cloud strategy.



<a id="fig-14-1"></a>

![Elements of an enterprise cloud strategy](../../assets/diagrams/rendered/ch14-cloud-strategy.png)

*Figure 14.1: Elements of an enterprise cloud strategy*



<a id="sec_14_1_1"></a>

### 14.1.1 Why the Enterprise Uses Cloud

**Definition.** The purpose of cloud adoption is the set of business outcomes the enterprise expects from it — such as faster delivery, elastic capacity for peaks, improved resilience, access to managed services and data capabilities, or reduced fixed costs — stated in terms that can be measured.

**Purpose.** A clear purpose guides every subsequent decision, from which workloads to move to which services to use, and lets the enterprise judge whether cloud adoption is working.

**What it includes.** Two to four primary outcomes, linked to the strategic goals of <a href="ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">Chapter 7</a>. Measures for each, such as lead time for new environments, cost per transaction or recovery time for important services. Explicit statements of what cloud is not expected to do; for example, cloud is rarely cheaper for stable workloads moved without change. Barry Briggs and Eduardo Kassner’s *Enterprise Cloud Strategy* describes how to frame these business motivations.

**Why it is needed.** Cloud programmes justified only by cost often disappoint, because migrating workloads without changing them rarely reduces cost. Programmes justified by speed, resilience or new capabilities can show value even when infrastructure costs do not fall.

<a id="sec_14_1_2"></a>

### 14.1.2 Workload Placement and Migration Approaches

**Definition.** Workload placement decides, for each application, its target environment — SaaS, public cloud, private infrastructure or edge — and the migration approach, often described as rehost, replatform, refactor, repurchase, retain or retire.

**Purpose.** Placement and approach determine the cost, risk and benefit of each move, and together they form the migration plan.

**What it includes.** Placement principles from the hosting portfolio (<a href="ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards">Chapter 13</a>). Assessment of each application’s suitability: architecture, dependencies, data gravity, licensing, latency and regulatory constraints. The migration approach aligned with the application’s disposition (<a href="ch11-application-portfolio-management.md#sec-application-portfolio-management">Chapter 11</a>): applications to be eliminated are not migrated, applications to invest in may be refactored, tolerated applications are often rehosted. Waves grouped by dependency and business calendar.

**Why it is needed.** Treating all applications the same — moving everything as it is, or rebuilding everything — wastes money on the wrong ones. Matching approach to disposition directs effort where it pays.

<a id="sec_14_1_3"></a>

### 14.1.3 Cloud Operating Model

**Definition.** The cloud operating model defines how the enterprise organizes people, processes and responsibilities to use cloud: who provides landing zones and platforms, who builds and runs workloads, and how governance, security and cost management work.

**Purpose.** Cloud technology adopted with an operating model designed for data centres reproduces data centre lead times and limits on the new platform.

**What it includes.** A cloud platform team that provides landing zones and shared services as products. Product teams that own their workloads, including operation. A cloud centre of excellence or enablement function during adoption. Shared responsibility with providers. Updated processes for change, incident and access management. Skills plans and training.

**Why it is needed.** The benefits of cloud depend on teams being able to provision and change their own environments within guardrails. That requires organizational change, not only migration.

<a id="sec_14_1_4"></a>

### 14.1.4 Cloud Strategy as a Living Document

**Definition.** A living cloud strategy is reviewed regularly against its measures and updated as the enterprise’s needs, the provider market and regulation change.

**Purpose.** Cloud services and pricing change quickly, and a strategy written once becomes outdated within a few years.

**What it includes.** A yearly review with measures of progress and value. Triggers for interim review, such as a major acquisition, a new regulation or a significant provider change. Links to the technology radar (<a href="ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards">Chapter 13</a>) for new services. A short, current strategy document rather than a long, static one.

**Why it is needed.** Enterprises that treat cloud strategy as a one-off decision find themselves executing a plan whose assumptions no longer hold.

<a id="sec_14_1_5"></a>

### 14.1.5 Modernizing for Cloud

**Definition.** Modernizing for cloud changes applications so that they benefit from cloud properties — elastic scaling, managed services, automated recovery and frequent change — rather than only running on rented infrastructure.

**Purpose.** It is where most of the business value of cloud lies: elasticity for peaks, resilience by design and faster delivery come from how applications are built, not from where they are hosted.

**What it includes.** Cloud-native patterns such as stateless services, externalized configuration, managed data services, event-driven integration and automated deployment, described by Cornelia Davis in *Cloud Native Patterns*. Prioritization of modernization for invest applications and differentiating capabilities. Incremental modernization after an initial rehost, where a deadline requires a fast move. Measures that show the effect, such as recovery time, scaling behaviour and deployment frequency.

**Why it is needed.** Rehosting alone moves the data centre’s limits into the cloud. Modernization of the applications that matter most is what turns cloud adoption into business capability.

**Example.** The reference retailer’s cloud strategy named three outcomes: elastic capacity for seasonal peaks in online sales, recovery of important business services within their impact tolerances, and faster environments for product teams. About 35% of workloads ran in cloud at the start; the target was 75% within three years, with the owned data centre exit of <a href="ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards">Chapter 13</a>. Of the 150 applications, 28 marked for elimination were not to be migrated.

> [!WARNING]
>
> ### Common Pitfall
>
> A cloud strategy justified only by infrastructure savings. Workloads are moved unchanged, costs rise because they are sized for peak and run continuously, and the programme loses support. State the business outcomes, and change the workloads where the outcomes require it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the overall cloud posture.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Cloud-first for new and changing workloads | Most enterprises | Gradual shift with value; hybrid estate for years |
> | Cloud-only with data centre exit | Facility or contract deadlines; strong skills | Simpler end state; large migration programme |
> | Selective cloud for specific capabilities | Strong reasons to stay on-premises | Limited change; misses broader benefits |

<a id="sec-landing-zones"></a>

## 14.2 Adoption Frameworks and Landing Zones

Cloud providers publish adoption frameworks that describe the organizational and technical steps of adopting cloud; landing zones are the governed foundations into which workloads are deployed. Together they turn cloud from a set of accounts into an enterprise platform. <a href="#fig-14-2">Figure 14.2</a> shows the landing zone as the foundation for platforms and workloads.



<a id="fig-14-2"></a>

![Landing zone as the foundation for platforms and workloads](../../assets/diagrams/rendered/ch14-landing-zone.png)

*Figure 14.2: Landing zone as the foundation for platforms and workloads*



<a id="sec_14_2_1"></a>

### 14.2.1 Cloud Adoption Frameworks

**Definition.** A cloud adoption framework is structured guidance for adopting cloud across strategy, planning, readiness, migration, innovation, governance, security and operations. The major providers publish their own, for example the <span data-source="aws-cloud-adoption-framework">AWS Cloud Adoption Framework</span>, the <span data-source="microsoft-cloud-adoption-framework">Microsoft Cloud Adoption Framework</span> for Azure and the <span data-source="google-cloud-adoption-framework">Google Cloud Adoption Framework</span>.

**Purpose.** These frameworks give enterprises a checklist of the areas to address and patterns that have worked for others.

**What it includes.** Perspectives or methodologies covering business, people, governance, platform, security and operations. Readiness assessments. Reference landing zone designs. Migration and modernization guidance. Governance and management practices.

<a id="tbl-14-1"></a>



Table 14.1: Market examples of provider cloud adoption frameworks (December 2026)

| Provider | Framework | How it is organized |
|:---|:---|:---|
| Amazon Web Services | <span data-source="aws-cloud-adoption-framework">AWS Cloud Adoption Framework</span> | Six perspectives: business, people, governance, platform, security, operations |
| Google Cloud | <span data-source="google-cloud-adoption-framework">Google Cloud Adoption Framework</span> | Four themes (learn, lead, scale, secure) across three phases of maturity (tactical, strategic, transformational) |
| Microsoft | <span data-source="microsoft-cloud-adoption-framework">Microsoft Cloud Adoption Framework</span> for Azure | Methodologies along a journey: strategy, plan, ready, adopt, govern, secure, manage |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

The three frameworks cover the same ground and cut it differently. The AWS framework sorts the work by stakeholder perspective, which helps to assign owners. The Google framework describes maturity, which helps to say where the enterprise stands and what the next step is. The Microsoft framework follows the sequence of an adoption, which helps to plan it. An enterprise that uses more than one provider gains from mapping its own cloud strategy (<a href="#sec-enterprise-cloud-strategy">Section 14.1</a>) once to the areas all three share, such as governance, security, landing zones and operations. Each provider’s framework then serves as a checklist for work inside that provider, and none of them becomes the enterprise’s own method. Each framework is complemented by the provider’s well-architected framework, which reviews individual workloads; the *Solutions Architecture Handbook* compares those in [Section 12.7](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md#sec_12_7).

**Why it is needed.** Cloud adoption touches almost every part of the technology function. A framework helps ensure nothing important is forgotten. Provider frameworks are naturally oriented to their own services; enterprises should use them as checklists and adapt the guidance to a vendor-neutral strategy.

<a id="sec_14_2_2"></a>

### 14.2.2 Landing Zone Design

**Definition.** A landing zone is a pre-configured, governed cloud environment — with account or subscription structure, identity, networking, security controls, logging and guardrails — into which teams deploy workloads.

**Purpose.** It ensures that every workload starts on a secure, compliant and consistent foundation, without each team designing its own.

**What it includes.** An account or subscription hierarchy that reflects environments, domains and isolation needs. Centralized identity and access management integrated with the enterprise directory. Network topology, including connectivity to data centres, stores and partners. Security services such as logging, threat detection and key management. Preventive and detective guardrails implementing the standards of <a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>. Automated provisioning of new accounts through infrastructure as code.

**Why it is needed.** Cloud estates built without a landing zone accumulate accounts with inconsistent security and networking that are expensive to fix later. A landing zone built early costs less than remediation.

<a id="sec_14_2_3"></a>

### 14.2.3 Guardrails and Compliance by Default

**Definition.** Cloud guardrails are automated policies applied across the landing zone that prevent or detect configurations violating security, compliance or cost standards.

**Purpose.** They let teams move fast within safe limits, and they produce continuous evidence of compliance.

**What it includes.** Policies for encryption, network exposure, region use, logging, identity and tagging, written as policy as code (<a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>). Staged rollout from detective to preventive. Exception routes. Dashboards and evidence for audit (<a href="ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">Chapter 15</a>). Regular review of guardrails as services and threats change.

**Why it is needed.** In cloud, a misconfiguration can expose data to the internet in minutes. Guardrails are the only control that operates at the speed of cloud provisioning.

<a id="sec_14_2_4"></a>

### 14.2.4 Landing Zone as a Product

**Definition.** Treating the landing zone as a product means that a platform team owns it, publishes its features and roadmap, measures its use and improves it with feedback from teams.

**Purpose.** It keeps the landing zone useful as needs change, rather than a one-off project that teams work around.

**What it includes.** A product owner and team. A catalogue of account types and services. Self-service requests with short lead times. Versioned modules and upgrade paths. Measures such as time to a new account, guardrail violations and team satisfaction.

**Why it is needed.** Landing zones built as projects freeze in their first design; teams then create their own environments to get what they need, and the governance is lost.

<a id="sec_14_2_5"></a>

### 14.2.5 Shared Responsibility and Operations

**Definition.** The shared responsibility model divides security and operational duties between the cloud provider and the enterprise, with the boundary depending on the service type: infrastructure, platform or software as a service.

**Purpose.** Clarity about the boundary prevents gaps — duties each side assumes the other performs — and duplicated effort.

**What it includes.** A responsibility matrix per service type used by the enterprise. Enterprise duties that remain in every case: identity and access, data classification and protection, configuration, monitoring of its own workloads and incident response. Operational processes adapted to cloud, such as automated patching, infrastructure as code for changes and provider status integration into incident management. Evidence of provider controls through certifications and audit reports.

**Why it is needed.** Many cloud incidents arise not from provider failures but from customer-side misconfiguration of duties the customer did not know were theirs. An explicit matrix closes those gaps.

**Example.** The reference retailer’s landing zone organized 42 existing cloud accounts into a hierarchy by environment and domain, connected to stores and the data centres through a hub network, and applied the 14 automated guardrails of <a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>. New accounts were provisioned in under a day through a self-service request, against two to three weeks before.

> [!WARNING]
>
> ### Common Pitfall
>
> Migrating first and building the landing zone later. Early migrations go into ad hoc accounts to show progress, and the enterprise then spends a year re-platforming them into the governed structure. Build a minimal landing zone before the first production workload.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to build the landing zone.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Provider reference design, adapted | Most enterprises | Fast, proven; adapt to enterprise standards |
> | Partner-built with handover | Limited skills; urgent timeline | Speed; risk of weak ownership after handover |
> | Fully custom design | Unusual regulatory or network needs | Full fit; slower and harder to maintain |

The cloud foundations of a single solution — placement, networking and recovery — are covered in the [*Solutions Architecture Handbook*, Chapter 12](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md).

<a id="sec-multicloud-sovereignty-exit"></a>

## 14.3 Multi-Cloud, Sovereignty and Exit

Dependence on a cloud provider is a strategic risk that boards and regulators increasingly ask about. The enterprise must decide how many providers to use, how to meet data sovereignty requirements and how it would leave a provider if it had to. <a href="#fig-14-3">Figure 14.3</a> shows the spectrum of multi-cloud postures.



<a id="fig-14-3"></a>

![The spectrum of multi-cloud postures](../../assets/diagrams/rendered/ch14-multicloud.png)

*Figure 14.3: The spectrum of multi-cloud postures*



<a id="sec_14_3_1"></a>

### 14.3.1 Multi-Cloud Postures

**Definition.** Multi-cloud postures range from using a single provider deeply, through a primary provider with portability for selected workloads, to selecting services from several providers, to running workloads actively across providers.

**Purpose.** Each posture balances the benefits of managed services against dependence on one provider; choosing explicitly avoids accidental multi-cloud with the costs of all and the benefits of none.

**What it includes.** Single provider: maximum use of managed services, simplest skills and operations, highest dependence. Primary provider with portability: containerized workloads and open interfaces for critical services, with exit plans. Best of breed: different providers for different capabilities, such as data analytics or AI services, with integration costs. Active-active across providers: highest resilience to provider failure, highest cost and complexity, justified for very few services. SaaS providers add to the effective number of providers in every posture.

**Why it is needed.** Many enterprises are multi-cloud by accident, through acquisitions and team choices, and pay for duplicate skills and integration without gaining resilience. A deliberate posture concentrates investment.

<a id="sec_14_3_2"></a>

### 14.3.2 Concentration Risk and Regulatory Expectations

**Definition.** Concentration risk is the exposure created when many important services depend on one provider, region or service. Regulators in several sectors, for example through the European Union’s <span data-source="eu-regulation-2022-2554">Digital Operational Resilience Act</span> (DORA) for financial entities, expect firms to manage this risk and to have exit strategies for critical providers.

**Purpose.** Understanding concentration lets the enterprise judge whether a provider outage or failure would exceed its tolerances, and prepare responses.

**What it includes.** A map of important business services to providers, regions and critical services (<a href="ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">Chapter 15</a>). Assessment of the impact of provider, region and service outages. Mitigations: multi-region designs, alternative providers for specific services, offline modes. Contractual terms for incident notification, audit and exit. Reporting to the board or risk committee.

**Why it is needed.** The convenience of one provider becomes a single point of failure at enterprise level. Boards need to know the extent and to accept it explicitly.

<a id="sec_14_3_3"></a>

### 14.3.3 Data Sovereignty and Location

**Definition.** Data sovereignty concerns the legal jurisdiction that applies to data and to the providers that hold it; data location concerns where data is physically stored and processed.

**Purpose.** Meeting sovereignty and location requirements is a precondition for using cloud for regulated or sensitive data.

**What it includes.** Requirements by data classification and jurisdiction, from data protection law, sector regulation and contracts. Region selection and restrictions enforced by guardrails. Encryption with enterprise-controlled keys where required. Sovereign or regional cloud offerings where they exist. Assessment of provider access by foreign authorities. The European Union Data Act, whose cloud-switching provisions apply from September 2025, as an example of regulation that strengthens customers’ ability to change providers.

Sovereign offerings answer different parts of the question. The table groups them by what they change: who operates the service, which law the operator is under, and where data and keys stay.

<a id="tbl-14-2"></a>



Table 14.2: Market examples of sovereign cloud offers (December 2026)

| Kind | Examples | What changes |
|:---|:---|:---|
| Separate sovereign partition of a global provider | <span data-product="aws-european-sovereign-cloud">AWS European Sovereign Cloud</span> (in operation since January 2026); <span data-product="microsoft-sovereign-cloud">Microsoft Sovereign Cloud</span> offerings; Google Cloud sovereign and air-gapped offerings | Operation and support by staff resident in the region; separate control planes to different degrees |
| Global technology operated by a local partner | <span data-product="delos-cloud">Delos Cloud</span> (Germany), <span data-product="s3ns">S3NS</span> (France) | A European company operates and holds the contract |
| European providers | <span data-product="ionos-cloud">IONOS</span>, <span data-product="ovhcloud">OVHcloud</span>, <span data-product="scaleway">Scaleway</span>, <span data-product="stackit">STACKIT</span> | Provider under European law; smaller service catalogue |
| Assessment schemes | <span data-source="european-commission-cloud-sovereignty-framework">EU Cloud Sovereignty Framework</span> for public procurement; <span data-source="anssi-secnumcloud">SecNumCloud</span> (France) | Criteria to compare offers, not offers themselves |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

The first two kinds keep most of a global provider’s services and reduce the exposure to foreign law by changing operation and contracts; how far the separation goes differs between offers and must be read in each provider’s terms. European providers remove the foreign parent company, and the enterprise accepts fewer managed services and more own engineering. Assessment schemes are useful whichever option is chosen, because they turn “sovereign” from a label into criteria. The choice follows the data classification: most retail data needs none of these, while payment, health or public-sector data may need one of them. The Data Act strengthens every option, because from 12 January 2027 providers may no longer charge for switching; until then they may charge only their direct costs.

**Why it is needed.** Sovereignty requirements can rule out services or regions late in a project. Mapping them early lets the architecture choose compliant options from the start.

<a id="sec_14_3_4"></a>

### 14.3.4 Exit Planning

**Definition.** Exit planning prepares, for each critical provider and service, how the enterprise would move its workloads and data to an alternative within an acceptable time and cost.

**Purpose.** It makes the dependence on a provider a managed risk and strengthens the enterprise’s negotiating position.

**What it includes.** Exit scenarios: provider failure, unacceptable price change, regulatory requirement or strategic change. For each critical service: the alternative, the data export method, the effort and time to move and the skills needed. Architectural choices that reduce exit cost, such as containers, open data formats and abstraction over provider-specific services where the cost is justified. Periodic tests of data export and, for the most critical services, of redeployment.

Each exit scenario has a different trigger and calls for different preparation, as the table summarizes.

<a id="tbl-14-3"></a>



Table 14.3: Cloud exit scenarios and their preparation

| Scenario | Trigger | Preparation that reduces exit cost |
|:---|:---|:---|
| Provider failure | Prolonged outage or insolvency | Tested data export and restore in an alternative environment |
| Unacceptable price change | Contract renewal or pricing change | Containers and open data formats for critical services |
| Regulatory requirement | A regulator or law demands a change of provider or location | Data location mapped by classification and jurisdiction |
| Strategic change | A new sourcing or partnership strategy | Abstraction over provider-specific services where justified |



**Why it is needed.** Exit plans written only to satisfy auditors are rarely executable. Plans tested in part, such as by restoring data in an alternative environment, give real assurance.

<a id="sec_14_3_5"></a>

### 14.3.5 Region and Service Selection

**Definition.** Region and service selection decides in which provider regions workloads run and which provider services the enterprise allows, based on latency, resilience, sovereignty, cost, service availability and environmental impact.

**Purpose.** It ensures that the enterprise’s footprint is designed rather than accumulated, and that new provider services enter through the same evaluation as other technologies.

**What it includes.** A list of approved regions with their purposes, such as primary, secondary and data-residency regions. Criteria for adding a region. A catalogue of approved provider services by category, linked to the technology radar (<a href="ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards">Chapter 13</a>). Rules for services that increase lock-in, such as proprietary databases, which may require a recorded decision. Consideration of the carbon intensity of regions, developed in <a href="ch23-sustainable-and-responsible-enterprise-architecture.md#sec-sustainable-responsible-ea">Chapter 23</a>.

**Why it is needed.** Without selection rules, teams use whatever region or service is convenient, and the enterprise discovers later that data sits in the wrong jurisdiction or that a critical service depends on a provider feature with no alternative.

<a id="sec_14_3_6"></a>

### 14.3.6 Hybrid Operation with Data Centres and the Edge

**Definition.** Hybrid operation is the coordinated running of workloads across cloud, remaining data centres and edge sites, with consistent identity, networking, security, deployment and observability.

**Purpose.** Most enterprises will run hybrid estates for years, and many will keep edge workloads permanently. Consistency across them reduces operational effort and risk.

**What it includes.** One identity and access model across environments. Network connectivity designed for the latency and bandwidth of each link. Common deployment tooling, often based on containers, so that the same pipeline targets cloud, data centre and edge. Central observability. Management of edge devices from cloud control planes, with local operation when connections fail.

**Why it is needed.** Separate tools and teams for each environment double the operational effort and create seams where incidents hide. Consistency lets a small team operate a large, distributed estate.

**Example.** The reference retailer chose a primary provider posture: one public cloud provider for most workloads, with the order, stock and payment-related services containerized and their data exported daily in open formats. Its concentration analysis showed that 19 of the 23 important-service applications would depend on the primary provider after the data centre exit; exit plans were written for those services, and a data restore in an alternative environment was tested once a year.

> [!WARNING]
>
> ### Common Pitfall
>
> Portability everywhere. Every workload is built to run on any provider, avoiding managed services, and the enterprise pays the costs of cloud without its benefits. Apply portability to the few services whose exit risk justifies it, and use managed services elsewhere.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the multi-cloud posture.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Single provider, deep use | Low regulatory pressure; small technology team | Simplest and fastest; highest dependence |
> | Primary provider with portability for critical services | Most enterprises | Balanced; exit plans and some extra engineering |
> | Best of breed across providers | Distinct strengths needed from several providers | Best capabilities; integration, skills and cost overhead |

<a id="sec-platform-portfolio"></a>

## 14.4 Platform Portfolio

On top of cloud and infrastructure, enterprises build internal platforms: developer platforms, data platforms, integration platforms and edge platforms. Managed as a portfolio, they reduce duplication and cognitive load for product teams; unmanaged, they proliferate like applications did. <a href="#fig-14-4">Figure 14.4</a> shows the reference retailer’s platform portfolio.



<a id="fig-14-4"></a>

![The reference retailer’s platform portfolio](../../assets/diagrams/rendered/ch14-platforms.png)

*Figure 14.4: The reference retailer’s platform portfolio*



<a id="sec_14_4_1"></a>

### 14.4.1 What an Internal Platform Is

**Definition.** An internal platform is a set of self-service capabilities — such as environments, pipelines, runtimes, data services or integration services — provided by a platform team as a product to other teams in the enterprise.

**Purpose.** Platforms reduce the effort and expertise product teams need to deliver and run software, and they embed standards and guardrails so that compliance comes by default. Matthew Skelton and Manuel Pais describe this platform team type in *Team Topologies*.

**What it includes.** Self-service interfaces such as portals, APIs and templates. Documentation and support. Service level objectives. A product owner, roadmap and feedback loop. The paved roads of <a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>. Mauricio Salatino’s *Platform Engineering on Kubernetes* shows how such platforms are assembled from open-source components.

**Why it is needed.** Without platforms, every product team must master infrastructure, security, observability and deployment, which slows them and leads to inconsistency.

<a id="sec_14_4_2"></a>

### 14.4.2 The Platform Portfolio View

**Definition.** The platform portfolio is the set of internal platforms the enterprise offers, with their scope, consumers, owners and relationships.

**Purpose.** A portfolio view prevents overlapping platforms and gaps, and shows how platforms depend on one another.

**What it includes.** An inventory of platforms with their capabilities, consumers and owners. Boundaries between platforms, for example where the developer platform ends and the data platform begins. Dependencies on the landing zone and on each other. Lifecycle states, as for any technology (<a href="ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards">Chapter 13</a>). Gregor Hohpe’s *Platform Strategy* discusses how to harmonize platforms so that they enable innovation rather than constrain it.

**Why it is needed.** Platforms built independently by different groups duplicate capabilities, such as two deployment pipelines or two secrets services, and confuse product teams about which to use.

<a id="sec_14_4_3"></a>

### 14.4.3 Funding and Measuring Platforms

**Definition.** Platform funding and measurement decide how platforms are paid for and how their value is demonstrated.

**Purpose.** Platforms are long-lived investments whose benefits appear in other teams’ work; without explicit funding and measures, they are cut when budgets tighten.

**What it includes.** Central funding for the platform baseline, sometimes with usage-based allocation. Measures of adoption, such as the share of teams and workloads on the platform. Measures of value, such as lead time for new services, deployment frequency, incident rates and developer satisfaction. A roadmap prioritized with consumer teams.

**Why it is needed.** A platform that cannot show its value is treated as overhead. Adoption and outcome measures make the case for continued investment.

<a id="sec_14_4_4"></a>

### 14.4.4 Avoiding Platform Anti-Patterns

**Definition.** Platform anti-patterns are recurring failures of internal platforms, such as building ahead of demand, mandating use of an inadequate platform, or turning the platform team into a ticket queue.

**Purpose.** Recognizing them helps the enterprise invest in platforms that teams actually want to use.

**What it includes.** Building the platform for imagined needs rather than starting from the most common paths. Mandating the platform before it meets teams’ needs, which drives workarounds. Platform teams that fulfil requests manually instead of providing self-service. Too many platforms with overlapping scope. Platforms that never retire old capabilities.

**Why it is needed.** Platforms are expensive, and failed ones leave teams with worse tools and less trust. Avoiding the common failures is cheaper than recovering from them.

<a id="sec_14_4_5"></a>

### 14.4.5 Developer Experience and Adoption

**Definition.** Developer experience is the ease and satisfaction with which product teams use the platforms to build, test, deploy and operate their software; adoption is the extent to which teams choose to use them.

**Purpose.** Platforms deliver value only when teams use them, and teams use them when they make work easier.

**What it includes.** A developer portal as the single entry point to platform capabilities, documentation and service catalogues. Golden-path templates that create a working, compliant service in minutes. Regular surveys and interviews with developers. Measures such as time to first deployment for a new service and the share of services on golden paths. Platform roadmaps driven by the main friction points teams report.

**Why it is needed.** Mandating platforms produces compliance but not productivity. Platforms that teams prefer because they are easier produce both, and their adoption spreads without enforcement.

**Example.** The reference retailer’s platform portfolio had four platforms: the internal developer platform, with the three paved roads of <a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>; the data platform of <a href="ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">Chapter 10</a>; the integration platforms of <a href="ch12-enterprise-integration-and-api-strategy.md#sec-enterprise-integration-api">Chapter 12</a>; and a store edge platform that managed the servers in its stores from the cloud. It covered 180 stores, then 220 after the acquired stores joined in 2026. A platform council of the four platform owners and the chief architect agreed boundaries and a shared roadmap.

> [!WARNING]
>
> ### Common Pitfall
>
> Every department builds its own platform. The online division, the data team and the store technology team each build a deployment pipeline, a secrets service and an observability stack. Manage platforms as one portfolio with clear boundaries, and fund shared capabilities once.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to source an internal platform capability.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Compose managed cloud services with a thin internal layer | Most capabilities; one primary provider | Fast and low effort; provider dependence |
> | Build on open-source components | Portability matters; strong platform team | Control and portability; higher build and run effort |
> | Buy a commercial platform product | Limited skills; standard needs | Fast start; licence cost and product constraints |

The design, interfaces, tenancy and economics of one internal platform are developed in the [*Solutions Architecture Handbook*, Chapter 17](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch17-platform-architecture.md).

<a id="sec-cloud-financial-management"></a>

## 14.5 Cloud Financial Management at Enterprise Scale

In cloud, every team can spend money with a configuration change, and costs vary with use. Cloud financial management, often called FinOps, brings financial accountability to this variable spending model. At enterprise scale, it connects cloud costs to products, capabilities and business volumes. <a href="#fig-14-5">Figure 14.5</a> shows the FinOps cycle.



<a id="fig-14-5"></a>

![The FinOps cycle](../../assets/diagrams/rendered/ch14-finops.png)

*Figure 14.5: The FinOps cycle*



<a id="sec_14_5_1"></a>

### 14.5.1 FinOps Principles and Phases

**Definition.** FinOps is a cloud financial management discipline and cultural practice that enables organizations to get maximum business value by helping engineering, finance and business teams collaborate on data-driven spending decisions. The FinOps Foundation framework describes three iterative phases: inform, optimize and operate.

**Purpose.** It makes the people who create cloud costs aware of and accountable for them, and gives finance the visibility it needs to plan.

**What it includes.** Inform: cost allocation, tagging, showback or chargeback, and forecasting. Optimize: rightsizing, scheduling, storage tiering, commitment discounts and architectural changes. Operate: budgets, policies, governance and continuous improvement. J. R. Storment and Mike Fuller’s *Cloud FinOps* describes the practice in detail.

**Why it is needed.** Cloud costs that are visible only to finance, as one large invoice, cannot be managed by the teams that cause them.

<a id="sec_14_5_2"></a>

### 14.5.2 Cost Allocation and Tagging

**Definition.** Cost allocation assigns every cloud cost to an owner, product, application or capability, usually through account structure and resource tags.

**Purpose.** Allocation is the foundation of FinOps: without it, no team can see or manage its costs.

**What it includes.** A tagging standard linked to the application identifier of the repository (<a href="ch05-modelling-and-architecture-repository.md#sec-modelling-repository">Chapter 5</a>) and to cost centres. Enforcement of tags by guardrails. Rules for shared costs, such as platforms and networking. Allocation reports by application, domain and capability. Integration with the application cost allocation of <a href="ch11-application-portfolio-management.md#sec-application-portfolio-management">Chapter 11</a>, so that cloud costs appear in the full cost of each application.

**Why it is needed.** Untagged spending cannot be traced to its cause. Linking tags to the application identifier connects cloud cost to the portfolio and to business decisions.

<a id="sec_14_5_3"></a>

### 14.5.3 Optimization and Commitments

**Definition.** Cloud cost optimization reduces waste and cost per unit of work through operational measures, purchasing commitments and architectural change.

**Purpose.** It ensures that the enterprise pays only for the capacity it needs, at the best available price.

**What it includes.** Rightsizing and shutting down idle resources. Scheduling non-production environments. Storage lifecycle policies. Commitment-based discounts managed centrally against forecast use. Architecture changes with larger effects, such as moving to managed or serverless services, autoscaling for seasonal peaks and data transfer reduction. A backlog of optimization opportunities with owners.

**Why it is needed.** Most cloud waste comes from resources provisioned for peak or forgotten after projects. Continuous optimization recovers it; architectural optimization prevents it.

<a id="sec_14_5_4"></a>

### 14.5.4 Unit Economics and Business Value

**Definition.** Unit economics relates cloud cost to a business measure — cost per order, per customer, per store or per transaction — so that cost can be judged against value.

**Purpose.** Total cloud cost rising is not a problem if business volume rises faster; unit costs show the difference.

**What it includes.** Selected unit measures for key products and capabilities, using business volumes from operational systems. Targets and trends. Reporting to product owners and executives. Use of unit costs in architecture decisions and business cases (<a href="ch17-investment-portfolio-and-value-management.md#sec-investment-value">Chapter 17</a>). Contribution to enterprise measures such as IT cost per order.

**Why it is needed.** Executives who see only total cloud cost growing may cut spending that supports growth. Unit costs show whether spending is efficient.

<a id="sec_14_5_5"></a>

### 14.5.5 Forecasting and Budgeting Variable Spend

**Definition.** Forecasting and budgeting for cloud adapt annual financial planning to costs that vary with use, migration progress and architectural change.

**Purpose.** They give finance predictable numbers without forcing engineering into fixed allocations that do not fit variable consumption.

**What it includes.** Forecasts built from business volume drivers and unit costs rather than from last year’s spend. Separate forecasts for migration, which raises cloud cost while data centre costs remain until exit, and for steady-state operation. Budgets by domain or product with alerts on variance. Regular reforecasting, usually monthly. Shared understanding with finance of the double-running period during migrations.

**Why it is needed.** Cloud programmes are often judged as failures in their second year, when cloud bills rise before data centre costs fall. Forecasts that show the double-running period in advance keep executive support.

<a id="sec_14_5_6"></a>

### 14.5.6 Cost as an Architecture Quality

**Definition.** Treating cost as an architecture quality means considering the cost behaviour of a design — how its cost scales with volume, peaks and data — alongside performance, availability and security when architecture decisions are taken.

**Purpose.** In cloud, architecture decisions determine most of the cost; optimizing after the fact recovers only part of it.

**What it includes.** Cost estimates and unit cost projections in architecture briefs and decision records. Review questions on cost behaviour, such as data transfer between regions, always-on capacity and storage growth. Reference architectures with known cost profiles. Feedback from FinOps data to architects on the actual cost of past decisions.

**Why it is needed.** A design that meets every functional and quality requirement can still be unaffordable at scale. Considering cost early is far cheaper than redesigning a live system.

**Example.** The reference retailer’s cloud spending had grown 60% in a year, while only 58% of resources carried the application tag. The FinOps practice enforced tagging through guardrails, reaching 96% coverage within six months, introduced showback by domain and set a unit measure of cloud cost per order. Autoscaling for seasonal peaks and scheduling of non-production environments reduced cloud cost per order by 18% in the first year, while total spending still rose with the migration.

> [!WARNING]
>
> ### Common Pitfall
>
> FinOps as cost cutting. A central team hunts for savings and asks engineers to shut things down, and engineers see FinOps as an obstacle. Give teams visibility of their own costs and unit measures, and make cost an architecture quality they own.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how cloud costs reach teams.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Showback with unit measures | Most enterprises starting FinOps | Awareness without budget disputes; limited enforcement |
> | Chargeback to product budgets | Mature allocation; product funding model | Strong accountability; disputes over shared costs |
> | Central budget only | Early cloud adoption | Simple; teams have no incentive to optimize |

FinOps and unit economics for a single solution are covered in the [*Solutions Architecture Handbook*, Section 18.2](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch18-architecture-evolution-and-economics.md#sec_18_2).

<a id="sec-cloud-worked-example"></a>

## 14.6 Worked Example — The First Migration Wave of the Data Centre Exit

*In practice:* The reference retailer’s data centre strategy (<a href="ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards">Chapter 13</a>) set an exit from its owned primary data centre within three years. Seven of the 23 important-service applications ran only in that data centre. <span data-source="eu-directive-2022-2555">NIS2</span> continuity duties (Article 21) required the retailer to show that each important business service could recover within the impact tolerance its board had set. The chief architect and the head of cloud platform were asked to plan and deliver the first migration wave.

**Context and constraints.** The landing zone and guardrails existed (<a href="#sec-landing-zones">Section 14.2</a>). The seven applications included the order management system, the stock ledger interfaces of the ERP, the store replenishment service and the payment reconciliation service. The rest of the replenishment group, the hardest in dependencies, was left for a later wave. The ERP itself would stay until its replacement. Peak season, when no major change was allowed, was seven months away.

**Step 1 — Dispositions and approaches.** Each application’s disposition (<a href="ch11-application-portfolio-management.md#sec-application-portfolio-management">Chapter 11</a>) set the approach: two were replatformed onto the managed database and container services, three were rehosted with minor changes, one was replaced by a SaaS service and one, a duplicate store reporting tool, was retired instead of migrated.

**Step 2 — Resilience design.** The services were placed in the multi-zone resilience tier (<a href="ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards">Chapter 13</a>), with the order management system in the multi-region tier. Failover was tested before go-live.

**Step 3 — Dependencies and sequencing.** Dependency views from the repository (<a href="ch11-application-portfolio-management.md#sec-application-portfolio-management">Chapter 11</a>) showed the interfaces to the ERP and the stores. ERP interfaces used the encapsulation APIs of <a href="ch12-enterprise-integration-and-api-strategy.md#sec-enterprise-integration-api">Chapter 12</a>, so that latency to the remaining data centre was acceptable.

**Step 4 — Cost model.** Each application received a cost forecast in the cloud with unit measures, and commitments were purchased only after three months of stable use.

**Step 5 — Exit plans.** For the order management system and the stock services, exit plans and daily data exports were set up, following the primary provider posture.

**Step 6 — Operations and handover.** Each migrated application was onboarded to the central observability platform and the cloud incident process before cut-over, and its team took on operational ownership with support from the platform team for the first month. Runbooks for failover were tested in the presence of the risk function, which used the results as evidence for the regulator.

**Alternatives considered.** Moving the whole data centre as it was in one wave was proposed to finish faster. It would have moved the duplicate reporting tool and missed the resilience redesign the regulator expected. Keeping the important-service applications in the data centre until last was also considered, but they carried the largest resilience risk.

**Failure scenario.** During the cut-over of the store replenishment service, latency to an ERP interface that had not been encapsulated caused nightly replenishment calculations to overrun by three hours. The team moved the calculation’s data extract to the stock events of <a href="ch12-enterprise-integration-and-api-strategy.md#sec-enterprise-integration-api">Chapter 12</a> and added an encapsulation of the remaining interface to the plan.

**Outcome.** Six applications were migrated and one retired before the peak-season freeze. The first resilience test of the online ordering service recovered within its impact tolerance, and the share of workloads in cloud rose from 35% to 48%.

<a id="tbl-14-4"></a>



Table 14.4: Reference retailer cloud and platform facts

| Fact | Value |
|:---|:---|
| Cloud strategy outcomes | Elastic peak capacity; recovery within impact tolerances; faster environments |
| Workloads in cloud | 35% at start; 48% after wave 1; target 75% in three years |
| Cloud posture | Primary provider; portability and exit plans for critical services |
| Important-service applications depending on primary provider after exit | 19 of 23 |
| Cloud accounts in landing zone | 42 organized by environment and domain |
| New account lead time | 2–3 weeks to under one day |
| Platforms | Developer, data, integration, store edge |
| Tagging coverage | 58% to 96% in six months |
| Cloud cost per order | −18% in the first year |
| Wave 1 | 7 applications: 2 replatformed, 3 rehosted, 1 replaced by SaaS, 1 retired |



> [!NOTE]
>
> ### Review Checklist — Cloud and Platform Strategy
>
> - The cloud strategy states business outcomes with measures, not only cost savings.
> - Placement and migration approaches follow application dispositions.
> - The cloud operating model gives product teams self-service within guardrails.
> - The cloud strategy is reviewed yearly and on significant triggers.
> - A landing zone with identity, networking, logging and guardrails exists before production workloads.
> - Guardrails are written as policy as code and provide audit evidence.
> - The landing zone is owned and improved as a product.
> - The multi-cloud posture is chosen deliberately.
> - Concentration risk for important business services is mapped and reported.
> - Data sovereignty requirements are enforced through region and key management controls.
> - Exit plans exist for critical providers and are partly tested.
> - Internal platforms are managed as one portfolio with boundaries, owners and measures.
> - Cloud costs are allocated to applications through tags linked to the repository identifier.
> - Unit cost measures connect cloud spending to business volume.

<a id="sec_14_7"></a>

## 14.7 Chapter Review

<a id="sec_14_7_1"></a>

### 14.7.1 Key Takeaways

- An enterprise cloud strategy states a posture (cloud-first, cloud-only or selective) and the reasons behind it.
- Landing zones built from a provider’s reference design give every workload the same identity, network, policy and logging foundation.
- Multi-cloud, sovereignty and exit are risk decisions: keep portability for critical services where an exit must be credible.
- The platform portfolio composes managed services with a thin internal layer before building or buying a full platform.
- Cloud financial management makes costs visible to teams through showback or chargeback with unit measures.

<a id="sec_14_7_2"></a>

### 14.7.2 Review Questions

1.  What are the trade-offs between a cloud-first, a cloud-only and a selective cloud posture (<a href="#sec-enterprise-cloud-strategy">Section 14.1</a>)?
2.  How should a landing zone be built, and why adapt a provider’s reference design (<a href="#sec-landing-zones">Section 14.2</a>)?
3.  When does portability for critical services justify its cost compared with deep use of one provider (<a href="#sec-multicloud-sovereignty-exit">Section 14.3</a>)?
4.  How should cloud costs reach the teams that cause them (<a href="#sec-cloud-financial-management">Section 14.5</a>)?
5.  In the first migration wave, why was moving the whole data centre in one wave rejected, and what caused the replenishment overrun at cut-over (<a href="#sec-cloud-worked-example">Section 14.6</a>)?

<a id="sec_14_8"></a>

## 14.8 Further Reading

<!-- library:further-reading ch14 -->

- Briggs, B. and Kassner, E. *Enterprise Cloud Strategy*, 2nd edition. Microsoft Press, 2017. Business framing of cloud adoption.
- Storment, J.R. and Fuller, M. *Cloud FinOps*. O’Reilly Media, 2nd edition, 2023. Cloud financial management practice.
- FinOps Foundation. *FinOps Framework*. Consulted December 2026. Principles, phases and capabilities.
- Davis, C. *Cloud Native Patterns*. Manning, 2019. Designing applications that benefit from cloud.
- Hohpe, G. *Platform Strategy: Innovation Through Harmonization*. Leanpub, 2024. Internal platforms and harmonization.
- Salatino, M. *Platform Engineering on Kubernetes*. Manning, 2024. Building internal platforms from open-source components.
- Skelton, M. and Pais, M. *Team Topologies: Organizing Business and Technology Teams for Fast Flow*, 2nd ed. IT Revolution, 2025. Platform teams and interaction modes.
- Wardley, S. *Wardley Maps*. Published online under a Creative Commons licence. Evolution of components and when to consume utilities.
- Amazon Web Services. *AWS Cloud Adoption Framework (AWS CAF)*. Consulted December 2026. A labelled example of a provider adoption framework.
- Microsoft. *Cloud Adoption Framework for Azure*. Microsoft Learn, consulted December 2026. A labelled example of a provider adoption framework.
- Google Cloud. *Google Cloud Adoption Framework*. Consulted December 2026. A labelled example of a provider adoption framework.
- Fournier, C. and Nowland, I. *Platform Engineering: A Guide for Technical, Product, and People Leaders*. O’Reilly Media, 2024. Building and running internal platforms as products.

<!-- /library -->

- *Solutions Architecture Handbook*, [Chapter 12](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md) and [Chapter 17](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch17-platform-architecture.md): cloud foundations and platform architecture for a solution.
- Section 14.2 in the security trilogy: *Security Architecture Handbook*, [Chapter 12, Cloud Security Architecture](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch12-cloud-security-architecture.md#sec-cloud-security-architecture).
- Section 14.3 in the data trilogy: *Data Governance Handbook*, [Section 13.1, Residency and Sovereignty](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch13-sovereignty-transfers-and-sharing.md#sec-residency-and-sovereignty).

---

← [13. Technology Architecture and Standards](ch13-technology-architecture-and-standards.md) · [Contents](../../README.md) · [15. Enterprise Security Architecture and Risk](ch15-enterprise-security-architecture-and-risk.md) →
