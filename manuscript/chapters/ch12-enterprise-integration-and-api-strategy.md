← [11. Application Portfolio Management](ch11-application-portfolio-management.md) · [Contents](../../README.md) · [13. Technology Architecture and Standards](ch13-technology-architecture-and-standards.md) →

<a id="sec-enterprise-integration-api"></a>

# 12. Enterprise Integration and API Strategy

An enterprise’s applications are only as useful as the connections between them. Orders must reach fulfilment, stock must reach every channel, payments must reach finance and partners must exchange data with the enterprise reliably. Over the years, these connections accumulate as hundreds of point-to-point interfaces, file transfers and integration platform flows, each built for one project. At enterprise level, the architecture question is how to assess that landscape, which integration styles to standardize on, how to treat application programming interfaces (APIs) and events as products, how to build a shared event backbone, how to govern and enable integration without becoming a bottleneck, and how to integrate with partners and the wider ecosystem. This chapter answers those questions; the design of individual integrations and APIs is covered in the companion books.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Nobody knows how many interfaces exist or which ones a change will break.
> - Several integration platforms overlap, and teams choose among them by habit.
> - The same data is exposed through many inconsistent interfaces.
> - Real-time needs, such as stock visibility, are served by nightly batches.
> - Each new partner, marketplace or SaaS application requires a custom integration project.
> - An integration team has become a queue that every project waits in.

> [!TIP]
>
> ### Key Takeaway
>
> Treat integration as an enterprise capability: know the landscape, standardize on a few styles and platforms, publish APIs and events as owned products with contracts, and enable domain teams to build integrations themselves on paved roads. Central control of every interface does not scale; shared products and standards do.

<a id="sec-integration-landscape"></a>

## 12.1 Integration Landscape Assessment

Before setting an integration strategy, the enterprise needs to know what it has. This section explains how to discover and classify the integration landscape and how to analyse it for problems and opportunities.



<a id="fig-12-1"></a>

![The reference retailer’s 469 interfaces by style and platform, from the integration landscape assessment; the ERP alone had 96, most of them nightly batches](../../assets/diagrams/rendered/ch12-landscape.png)

*Figure 12.1: The reference retailer’s 469 interfaces by style and platform, from the integration landscape assessment; the ERP alone had 96, most of them nightly batches*



<a id="sec_12_1_1"></a>

### 12.1.1 Discovering Interfaces

**Definition.** Interface discovery is the identification of all the connections through which applications exchange data: APIs, messages, events, file transfers, database links, extracts and integration platform flows.

**Purpose.** A complete interface inventory is the basis for impact analysis, rationalization, migration planning and resilience assessment.

**What it includes.** Harvesting from API gateways and management platforms, integration platforms, message brokers and event streaming platforms, file transfer servers, scheduler definitions and, where possible, code and configuration repositories. Interviews and documentation for the remainder. Linking each interface to the source and target applications in the repository (<a href="ch05-modelling-and-architecture-repository.md#sec-modelling-repository">Chapter 5</a>).

**Why it is needed.** Interfaces are the most frequently missed element of any inventory, and missing ones cause most of the surprises in retirements and migrations, as <a href="ch11-application-portfolio-management.md#sec-application-portfolio-management">Chapter 11</a> showed. Harvesting from platforms is faster and more complete than interviews.

<a id="sec_12_1_2"></a>

### 12.1.2 Classifying Interfaces

**Definition.** Classification records for each interface its style, platform, data exchanged, direction, frequency, owner, criticality and technical health.

**Purpose.** Classification turns a list into an analysable landscape, so that patterns, risks and priorities become visible.

**What it includes.** Style: synchronous API, asynchronous message, event, batch file, database link or extract. Platform: gateway, integration platform, broker, file server or none. Data: the information concepts exchanged, linked to the information model (<a href="ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">Chapter 10</a>). Criticality: link to important business services. Health: incidents, technology support status, documentation and security posture. Owner: the team accountable for the interface.

**Why it is needed.** Decisions about integration platforms and styles depend on knowing the mix. An enterprise whose integrations are mostly batch files needs a different strategy from one built on APIs.

<a id="sec_12_1_3"></a>

### 12.1.3 Analysing the Landscape

**Definition.** Landscape analysis looks across the classified interfaces for hotspots, duplication, risk and cost.

**Purpose.** It identifies where integration is constraining the business and where standardization will pay back most.

**What it includes.** Hotspots: applications with many interfaces, whose change or failure has wide effects. Duplication: the same data exchanged through several interfaces in different formats. Risk: critical interfaces on unsupported platforms or without owners. Latency mismatches: real-time business needs served by batch interfaces. Cost: integration platform licences and run costs per interface. Point-to-point density: the number of direct connections between applications.

**Why it is needed.** Integration problems are usually felt as symptoms elsewhere — slow projects, inconsistent data, fragile operations. Analysis connects the symptoms to their causes.

<a id="sec_12_1_4"></a>

### 12.1.4 Integration Debt

**Definition.** Integration debt is the accumulated cost of interfaces built expediently: undocumented point-to-point connections, duplicated transformations, shared databases and file transfers that no one owns.

**Purpose.** Naming and quantifying integration debt makes it part of the investment discussion, like other technical debt.

**What it includes.** An estimate of the effort and risk carried by poor interfaces, such as the cost of changes that must touch many of them and the incidents they cause. A register of the worst cases, linked to the applications and capabilities affected. Remediation work packages placed on the roadmap (<a href="ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">Chapter 16</a>), usually bundled with application changes that touch the same interfaces.

**Why it is needed.** Integration debt is invisible in application portfolios, yet it often determines how fast the enterprise can change. Quantifying it gives architects an argument for investment that executives can weigh.

**Example.** The reference retailer’s landscape assessment started from the 412 interfaces harvested for the repository (<a href="ch05-modelling-and-architecture-repository.md#sec-modelling-repository">Chapter 5</a>) and added 57 file transfers found on the file servers after the marketplace price incident of <a href="ch11-application-portfolio-management.md#sec-application-portfolio-management">Chapter 11</a>, for a total of 469. Counted by style and platform together, about 38% were batch files, 27% direct point-to-point APIs, 21% flows on the integration platform and 14% events (<a href="#fig-12-1">Figure 12.1</a>). The ERP was the largest hotspot, with 96 interfaces, most of them nightly batches.

> [!WARNING]
>
> ### Common Pitfall
>
> Assessing integration by interviewing teams. Teams remember their main interfaces and forget the file transfer set up years ago, which is the one that breaks. Harvest from platforms and servers first, and use interviews to fill the gaps.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to maintain the interface inventory.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Automated harvesting from platforms, reconciled with the repository | Most integrations run on platforms | Current and low-effort; misses unmanaged connections |
> | Registration as part of delivery and change processes | Many unmanaged connections | Captures new interfaces; depends on discipline |
> | Periodic manual survey | Small landscape | Simple; quickly out of date |

<a id="sec-integration-styles"></a>

## 12.2 Integration Styles at Enterprise Scale

Integration styles differ in coupling, latency, reliability and cost. At enterprise level, the question is not which style is best in general but which few styles the enterprise will standardize on, for which needs, and on which platforms. <a href="#fig-12-2">Figure 12.2</a> turns the style guidance of this section into a decision tree.



<a id="fig-12-2"></a>

![Choosing an integration style by need](../../assets/diagrams/rendered/ch12-styles.png)

*Figure 12.2: Choosing an integration style by need*



<a id="sec_12_2_1"></a>

### 12.2.1 The Main Styles

**Definition.** The main integration styles are synchronous APIs, asynchronous messaging, event-driven integration, batch and file transfer, and shared databases, described in Gregor Hohpe and Bobby Woolf’s *Enterprise Integration Patterns* and its successors.

**Purpose.** Each style suits different needs; knowing their properties lets the enterprise match styles to needs instead of using whichever is familiar.

**What it includes.** Synchronous APIs for queries and commands that need an immediate answer, with temporal coupling between caller and provider. Asynchronous messaging for reliable commands without waiting. Events for sharing state changes with many consumers that the producer does not need to know. Batch and files for bulk, periodic exchanges and for legacy or partner systems without other options. Shared databases, which couple applications at the deepest level and are generally avoided between domains.

The styles differ in coupling, latency and typical use, which is why enterprise guidance assigns each to specific needs.

<a id="tbl-12-1"></a>



Table 12.1: Integration styles compared

| Style | Coupling | Latency | Typical use |
|:---|:---|:---|:---|
| Synchronous API | Temporal: caller waits for the provider | Immediate | Queries and commands that need an answer now |
| Asynchronous messaging | Low temporal coupling; sender knows the receiver | Seconds | Reliable commands without waiting |
| Events | Lowest temporal coupling; schema and meaning remain shared | Seconds | Sharing state changes with many consumers |
| Batch and files | Schedule and format | Hours or a day | Bulk exchanges, legacy and partner systems |
| Shared database | Deepest: shared schema | Immediate | Generally avoided between domains |



**Why it is needed.** The style chosen for an interface determines how the connected applications can evolve and fail. Choosing deliberately, interface by interface, is the job of solution architects; setting the enterprise’s preferred styles and their rules is the job of enterprise architecture.

<a id="sec_12_2_2"></a>

### 12.2.2 Enterprise Style Guidance

**Definition.** Enterprise style guidance is a short set of rules that tells teams which style to prefer for each kind of need, expressed as integration principles and standards (<a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>).

**Purpose.** It makes integration choices consistent across teams while leaving the detailed design to them.

**What it includes.** Rules such as: share state changes between domains as events; use APIs for queries and for commands that need an immediate answer; use files only for bulk exchanges and partners that cannot use APIs; never integrate through another domain’s database. Exceptions for legacy systems during migration. Links to the reference architectures and paved roads that implement each style.

**Why it is needed.** Without guidance, each team chooses by habit, and the enterprise ends up with every style on every platform. Guidance does not remove choice; it makes the default clear.

<a id="sec_12_2_3"></a>

### 12.2.3 Integration Platforms and Topologies

**Definition.** Integration platforms are the products and services that carry integrations: API gateways and management platforms, message brokers, event streaming platforms, integration platform as a service (iPaaS), enterprise service buses and managed file transfer. Topology is the way they are arranged: centralized hub, federated or decentralized.

**Purpose.** Platform and topology choices determine cost, operability and how much integration logic sits in central platforms rather than in applications.

**What it includes.** A target set of platforms, ideally one per style, recorded as technology standards (<a href="ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards">Chapter 13</a>). A topology decision: a central hub where integration logic lives in the platform, or “smart endpoints and dumb pipes”, where platforms transport and applications own the logic. A consolidation plan for overlapping platforms. Selection and exit criteria.

**Why it is needed.** Enterprises commonly run several overlapping platforms — an old service bus, a newer iPaaS, a gateway and a broker — each with its own skills and licences. Rationalizing them is often one of the largest integration savings.

<a id="sec_12_2_4"></a>

### 12.2.4 Encapsulating Legacy Systems

**Definition.** Legacy encapsulation places stable APIs and event publication in front of a legacy system, so that consumers depend on the interface rather than on the system’s internals.

**Purpose.** It reduces the number of direct connections to the legacy system and insulates consumers from its later replacement.

**What it includes.** APIs that expose the legacy system’s functions in the enterprise’s information model, not in its internal structures. Change data capture or adapters that publish events from the legacy system. Gradual redirection of existing interfaces to the new ones. Rules that no new direct interfaces to the legacy system may be built.

**Why it is needed.** A core system with a hundred direct interfaces cannot be replaced without a hundred changes. Encapsulation turns the replacement into a change behind a stable interface, which is the enterprise form of the strangler pattern described in <a href="ch11-application-portfolio-management.md#sec-application-portfolio-management">Chapter 11</a>.

<a id="sec_12_2_5"></a>

### 12.2.5 Integrating SaaS Applications

**Definition.** SaaS integration connects subscribed applications — customer relationship management, human resources, finance or marketing suites — to the rest of the landscape through the provider’s APIs, webhooks, events and bulk export facilities.

**Purpose.** SaaS applications hold an increasing share of enterprise data and processes; integrating them consistently keeps data flowing and avoids a new generation of point-to-point connections.

**What it includes.** An integration platform, often an iPaaS, with connectors for the main SaaS providers. Rules that SaaS data shared with other domains is published through the enterprise’s API and event products rather than consumed directly from each provider. Management of provider API limits, versions and deprecations. Identity integration through enterprise single sign-on. Exit provisions for data (<a href="ch11-application-portfolio-management.md#sec-application-portfolio-management">Chapter 11</a>), including switching rights under the EU Data Act (<a href="ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy">Chapter 14</a>).

**Why it is needed.** Each SaaS provider offers its own integration model and changes it on its own schedule. Without a consistent approach, every consumer integrates with every provider directly, and a provider’s API change breaks many applications at once.

**Example.** The reference retailer’s style guidance made events the default for sharing state changes between domains and APIs for queries and immediate commands, and restricted files to partners and bulk finance exchanges. Its four integration platforms — an older service bus, an iPaaS used for SaaS applications, an API gateway and a message broker — were to be reduced to three: the API management platform, an event streaming platform replacing the broker, and the iPaaS for SaaS. The service bus was placed in the contained state (<a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>). The ERP was encapsulated behind order, stock and finance APIs, and its stock movements were published as events by change data capture (<a href="ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">Chapter 10</a>).

> [!WARNING]
>
> ### Common Pitfall
>
> Putting business logic in the integration platform. Transformations, routing rules and business decisions accumulate in a central service bus, which becomes an unowned application that every change must pass through. Keep business logic in the domains, and use platforms to transport and expose.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the integration topology.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Decentralized: smart endpoints, shared transport platforms | Domain teams able to own integration | Scales with teams; requires strong standards and catalogues |
> | Federated: domain integration with central platforms and guidance | Most enterprises | Balance of autonomy and consistency |
> | Central hub with integration team | Few, stable applications; low team maturity | Consistency; bottleneck and logic in the hub |

The selection of integration styles and platforms for one solution is covered in the [*Solutions Architecture Handbook*, Section 10.1](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch10-integration-architecture.md#sec_10_1) and [Section 10.6](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch10-integration-architecture.md#sec_10_6).

<a id="sec-api-strategy"></a>

## 12.3 API Strategy and API Products

An API strategy decides which capabilities the enterprise exposes through APIs, to whom, how they are managed and how their value is measured. Treating APIs as products, with owners and consumers, is the central idea. <a href="#fig-12-3">Figure 12.3</a> shows an API product and its management.



<a id="fig-12-3"></a>

![An API product and its management](../../assets/diagrams/rendered/ch12-api-products.png)

*Figure 12.3: An API product and its management*



<a id="sec_12_3_1"></a>

### 12.3.1 Why an API Strategy

**Definition.** An API strategy is the enterprise’s plan for using APIs to achieve business goals: which capabilities to expose, for which audiences — internal teams, partners or the public — with which business model and governance.

**Purpose.** It turns APIs from a technical byproduct of projects into business assets that speed up change, enable partners and, in some cases, create revenue. Daniel Jacobson, Greg Brail and Dan Woods describe this business view in *APIs: A Strategy Guide*.

**What it includes.** Business goals for APIs, linked to the motivation model of <a href="ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">Chapter 7</a>. Target audiences and the capabilities exposed to each. Business models: internal reuse, partner enablement or direct monetization. Operating model: who builds and owns APIs. Platform and governance. Measures of success, such as reuse, partner onboarding time and API-enabled revenue.

**Why it is needed.** Without a strategy, APIs are built per project and per consumer, and the enterprise ends up with several inconsistent APIs for the same data. A strategy aims the investment at capabilities that many consumers need.

<a id="sec_12_3_2"></a>

### 12.3.2 API Products

**Definition.** An API product is an API, or a group of related APIs, managed as a product: with a named owner, defined consumers, a contract, documentation, service level objectives, a lifecycle and measures of use.

**Purpose.** The product approach makes APIs reliable and easy to consume, so that teams and partners choose to reuse them rather than build their own.

**What it includes.** An owning domain team. A published contract and specification. Documentation and examples in a developer portal. Service level objectives for availability and latency. Versioning and deprecation rules. Access policies and rate limits. Usage analytics. A roadmap informed by consumer feedback.

**Why it is needed.** APIs built for one consumer are hard for the next one to use, and they change without warning. Product ownership gives consumers the confidence to depend on them.

<a id="sec_12_3_3"></a>

### 12.3.3 API Portfolio and Domain Alignment

**Definition.** The API portfolio is the set of API products the enterprise offers, organized by business domain and capability.

**Purpose.** Organizing APIs by domain makes them discoverable, avoids duplication and aligns their ownership with the data domains of <a href="ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">Chapter 10</a>.

**What it includes.** A target API map: for each domain, the API products it should offer, based on the capabilities it owns and the needs of consumers. Naming and consistency standards across APIs. A catalogue, linked to the repository, in which every API is registered with its owner, consumers and lifecycle. Reviews for overlapping APIs.

**Why it is needed.** Without a portfolio view, the same capability — such as stock availability — is exposed by several teams in several forms. A domain-aligned map establishes one owner per capability and directs consumers to the right API.

<a id="sec_12_3_4"></a>

### 12.3.4 API Management and Developer Experience

**Definition.** API management is the set of platform capabilities for publishing, securing, monitoring and governing APIs; developer experience is the ease with which consumers can find, understand and use them.

**Purpose.** Good management and developer experience reduce the cost of consuming APIs, which is what makes reuse happen.

**What it includes.** A gateway for security, routing, rate limiting and analytics. A developer portal with a catalogue, documentation, test environments and self-service access. Consistent authentication and authorization (<a href="ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">Chapter 15</a>). Style guides and automated linting of API specifications. Measures such as time to first successful call for new consumers.

AI agents are a new kind of API consumer. An agent that calls APIs as tools, directly or through a tool protocol such as the Model Context Protocol (a labelled example), needs its own registered identity, scopes and quotas at the gateway, and acts on behalf of a user or a business role whose authority it must not exceed. API products intended for agents publish precise descriptions of what each operation does and refuses, because the description becomes part of the model’s instructions, while authorization stays in the owning service (Sections <a href="ch22-enterprise-ai-strategy-and-governance.md#sec_22_2_1">22.2.1</a>, <a href="ch22-enterprise-ai-strategy-and-governance.md#sec_22_3_4">22.3.4</a> and <a href="ch15-enterprise-security-architecture-and-risk.md#sec_15_4_5">15.4.5</a>).

**Why it is needed.** Consumers who need days to obtain access and understand an API build their own integration instead. Developer experience is a decisive factor in whether an API strategy succeeds.

**Example.** The reference retailer defined a target API map with 12 API products in its first year, among them Orders, Stock Availability, Products, Prices, Customers, Stores and Shipments. Each had an owning team in the corresponding domain and was published in the developer portal. The Stock Availability API exposed the data product of <a href="ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">Chapter 10</a> to the storefront, the app and partners.

> [!WARNING]
>
> ### Common Pitfall
>
> Exposing system APIs as enterprise APIs. Each application’s internal API is published as it is, and consumers must learn the internal model of every system they use. Design API products in the language of the information model and the domain, and keep system internals behind them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the API audience strategy.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Internal APIs first, partners later | Integration debt is the main problem | Faster internal change; partner value delayed |
> | Partner APIs as a priority | Ecosystem growth is strategic | Partner onboarding speeds up; internal reuse follows |
> | Public APIs with a business model | APIs are part of the product offering | New revenue or reach; highest demands on quality and support |

The design of individual APIs — styles, resources, errors, evolution and security — is developed in the [*Software Architecture Handbook*, Chapter 12](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch12-api-design.md).

<a id="sec-event-backbone"></a>

## 12.4 Event and Streaming Backbone

An event backbone is a shared platform through which domains publish state changes as events and other domains consume them. It lets the enterprise share information in near real time without each producer knowing its consumers. <a href="#fig-12-4">Figure 12.4</a> shows the reference retailer’s event backbone.



<a id="fig-12-4"></a>

![The reference retailer’s event backbone](../../assets/diagrams/rendered/ch12-event-backbone.png)

*Figure 12.4: The reference retailer’s event backbone*



<a id="sec_12_4_1"></a>

### 12.4.1 The Role of an Event Backbone

**Definition.** An event backbone is an enterprise platform for publishing, storing, distributing and replaying business events, usually based on an event streaming technology, together with the standards and governance for its use.

**Purpose.** It decouples producers from consumers, provides near-real-time information to many uses and creates a durable record of business events that new consumers can use. Adam Bellemare’s *Building Event-Driven Microservices* describes how event streams can serve as the enterprise’s shared data communication layer.

**What it includes.** Topics or streams for business events owned by domains. Retention policies that let consumers replay history. Schema management for event contracts. Access control by topic. Monitoring of producer and consumer health. Connectors for legacy systems, including change data capture.

**Why it is needed.** Point-to-point integration requires the producer to know and serve every consumer. A backbone lets new consumers — a data product, a notification service, an analytics model — use existing events without changing the producer.

<a id="sec_12_4_2"></a>

### 12.4.2 Business Events as Products

**Definition.** Business events as products are event streams managed with the same discipline as API and data products: owners, contracts, documentation and lifecycle.

**Purpose.** It makes events dependable for consumers across the enterprise.

**What it includes.** An event catalogue listing each stream with its owner, schema, semantics, guarantees and consumers. Naming standards that reflect the information model, such as “order placed” and “stock adjusted”. Rules for event content, such as whether events carry full state or only a notification. Compatibility rules for schema changes. Deprecation processes.

**Why it is needed.** Events published without contracts are as fragile as undocumented files: consumers guess at meanings, and producers break them unknowingly.

<a id="sec_12_4_3"></a>

### 12.4.3 Operational and Analytical Use of Events

**Definition.** Events serve both operational processes, such as triggering fulfilment, and analytical uses, such as feeding data products and models; the backbone must be designed for both.

**Purpose.** Using one stream of events for both reduces copies and latency and keeps operational and analytical views consistent.

**What it includes.** Clear service level objectives for streams used operationally. Retention and replay policies that support analytical backfills. Data products built from event streams (<a href="ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">Chapter 10</a>). Separation of concerns so that heavy analytical consumers do not affect operational ones.

**Why it is needed.** Enterprises that build separate pipelines for operations and analytics end up with two versions of the truth and twice the integration cost.

<a id="sec_12_4_4"></a>

### 12.4.4 Adopting an Event Backbone Incrementally

**Definition.** Incremental adoption introduces the event backbone through a few high-value event streams, builds the platform and standards with them and extends use over time.

**Purpose.** It proves value early and avoids a large platform programme without consumers.

**What it includes.** Selection of first streams by business value and number of consumers, often orders and stock. A platform team and a small set of standards. Change data capture for legacy sources. Migration of batch interfaces to events where latency matters. Measures such as the number of consumers per stream and the number of batch interfaces retired.

**Why it is needed.** Event backbones built ahead of demand become expensive platforms with few streams. Built from real needs, they become the natural way to share data.

<a id="sec_12_4_5"></a>

### 12.4.5 Orchestration and Choreography Across Domains

**Definition.** Cross-domain processes can be coordinated by orchestration, in which one component directs the steps, or by choreography, in which each domain reacts to events from others without a central coordinator.

**Purpose.** The choice determines where process logic lives, how visible the end-to-end process is and how tightly domains are coupled.

**What it includes.** Choreography for loosely coupled reactions, such as notifying customers when an order ships. Orchestration for processes with business rules, deadlines and compensation that a business owner must see and change, such as order sourcing and fulfilment. Ownership of each orchestrator by the domain accountable for the process. Monitoring of end-to-end process state across events, so that a choreographed process is still observable.

**Why it is needed.** Pure choreography makes end-to-end processes invisible, and nobody can tell where an order is stuck. Pure orchestration concentrates logic and coupling. An enterprise rule — orchestrate within a domain’s process, choreograph between domains — keeps both under control.

**Example.** The reference retailer started its backbone with two streams: order events from the order services and stock movement events from store systems and, through change data capture, from the ERP. Within a year, the backbone carried 23 event streams with an average of four consumers each, and 31 batch interfaces had been retired, among them the nightly sourcing batch of <a href="ch09-value-streams-processes-and-organization.md#sec-value-streams-processes-organization">Chapter 9</a>.

> [!WARNING]
>
> ### Common Pitfall
>
> Using the event backbone as a message bus for commands. Teams publish requests that expect a specific consumer to act and reply, and the backbone becomes a hidden point-to-point network. Publish facts about what happened as events, and use APIs or messaging for commands.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how events are provided.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Enterprise event streaming backbone | Many consumers, real-time needs, replay valuable | Decoupling and reuse; platform and governance investment |
> | Per-domain brokers with bridges | Strong domain autonomy; few cross-domain events | Local control; harder discovery and governance |
> | Cloud provider event services per application | Small estate on one cloud | Low effort; limited enterprise-wide reuse |

Event design inside a system — event forms, schemas, delivery semantics and idempotent consumers — is covered in the [*Software Architecture Handbook*, Chapter 14](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch14-messaging-events.md).

<a id="sec-integration-governance"></a>

## 12.5 Integration Governance and Enablement

Integration governance ensures that integrations follow standards, are owned and are visible; enablement makes it easy for teams to build them well. The balance between the two determines whether integration speeds the enterprise up or slows it down. <a href="#fig-12-5">Figure 12.5</a> shows how integration enablement and governance fit together.



<a id="fig-12-5"></a>

![Integration enablement and governance](../../assets/diagrams/rendered/ch12-governance.png)

*Figure 12.5: Integration enablement and governance*



<a id="sec_12_5_1"></a>

### 12.5.1 From Integration Team to Enablement Team

**Definition.** An integration enablement team provides platforms, templates, standards and coaching so that domain teams build and own their integrations, instead of building all integrations itself.

**Purpose.** It removes the bottleneck of a central integration team while keeping consistency.

**What it includes.** Ownership of integration platforms as products. Paved roads for each integration style (<a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>): templates, libraries, pipelines and documentation. Coaching and reviews for complex cases. Measurement of integration lead time and quality. A shift of integration skills into domain teams.

**Why it is needed.** Central integration teams were a sensible response when integration required rare specialist skills. Today, most integration work can be done by domain teams with the right platforms, and a central team that does it all becomes the slowest part of every project.

<a id="sec_12_5_2"></a>

### 12.5.2 Integration Standards and Contracts

**Definition.** Integration standards define the rules every integration must follow; contracts define the agreement between producer and consumer for each interface.

**Purpose.** Standards make integrations consistent and safe; contracts make them reliable and changeable.

**What it includes.** Standards for styles, platforms, security, naming, error handling, observability and documentation. Contract requirements: specification, semantics, service levels, versioning and deprecation. Contracts written in open specifications, such as <span data-source="openapi-initiative-openapi-specification">OpenAPI</span> for synchronous APIs, <span data-source="asyncapi-spec">AsyncAPI</span> for event and message channels and <span data-source="cloudevents-cloudevents-specification">CloudEvents</span> for event envelopes. Automated checks in pipelines, such as specification linting and contract tests. Registration of every interface in the catalogue.

**Why it is needed.** Integrations without contracts break silently when either side changes, which is one of the most common causes of production incidents in integrated landscapes.

<a id="sec_12_5_3"></a>

### 12.5.3 Catalogues and Discoverability

**Definition.** The integration catalogue is the searchable registry of API products, event streams, data products and other interfaces, with their owners, contracts and consumers.

**Purpose.** It lets teams find and reuse what exists, and lets architects see the landscape.

**What it includes.** One catalogue or a federated search across the API portal, event catalogue and data catalogue. Consumer registration, so that producers know who depends on them. Links to the repository, so that interfaces appear in application and capability views. Usage data.

**Why it is needed.** Reuse depends on discovery. Teams that cannot find an existing API build a new one, and duplication grows.

<a id="sec_12_5_4"></a>

### 12.5.4 Measuring Integration Health

**Definition.** Integration health measures show the state of the integration landscape and the effectiveness of the enablement model.

**Purpose.** They guide investment and show whether the strategy is working.

**What it includes.** Share of interfaces by style and platform, against the target mix. Share of interfaces with owners and contracts. Number of consumers per API and event product. Lead time for a new integration. Integration-related incidents. Retirement of contained platforms and batch interfaces.

**Why it is needed.** Integration strategies take years to execute. Measures keep them on course and make progress visible to sponsors.

<a id="sec_12_5_5"></a>

### 12.5.5 Integration Cost and Funding

**Definition.** Integration cost and funding covers how platform costs, enablement work and the cost of individual integrations are measured and paid for.

**Purpose.** Funding models shape behaviour: if publishing a reusable API costs a team more than building a private interface, teams will build private interfaces.

**What it includes.** Platform costs funded centrally or allocated by usage. Funding for domain teams to build and maintain API and event products as part of their product budgets, not as project extras. Measures of reuse that show the savings from shared products. Cost per interface on contained platforms, to support their retirement.

**Why it is needed.** Integration strategies often fail not on technology but on funding: the first consumer pays for a reusable product, and the next consumers get it free. Explicit funding rules make reuse worthwhile for the team that provides it.

**Example.** The reference retailer turned its central integration team of nine into an enablement team of four, while five integration specialists moved into the Commerce, Merchandising and Supply Chain domain teams. Paved roads were offered for APIs, events and SaaS integration. The median lead time for a new integration fell from six weeks to two.

> [!WARNING]
>
> ### Common Pitfall
>
> Decentralizing integration before the platforms are ready. Domain teams are told to build their own integrations without templates, standards or support, and each builds differently. Provide paved roads first, then move ownership.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the integration operating model.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Enablement team with domain ownership | Domain teams exist with engineering capacity | Scales; needs paved roads and coaching |
> | Central integration competency centre | Few teams; specialist platforms | Consistent; bottleneck as demand grows |
> | Fully autonomous domain teams | Mature teams; strong standards automation | Fastest; risk of inconsistency without automation |

<a id="sec-partner-integration"></a>

## 12.6 Partner and Ecosystem Integration

Integration with partners — suppliers, carriers, marketplaces, payment providers and others — extends the enterprise’s architecture beyond its own boundary. It has its own constraints: partners use different technologies, change on their own schedule and must be onboarded at scale. <a href="#fig-12-6">Figure 12.6</a> shows the partner integration edge.



<a id="fig-12-6"></a>

![The partner integration edge](../../assets/diagrams/rendered/ch12-partners.png)

*Figure 12.6: The partner integration edge*



<a id="sec_12_6_1"></a>

### 12.6.1 The Partner Integration Edge

**Definition.** The partner integration edge is the set of platforms and interfaces through which the enterprise exchanges data with external parties: partner APIs, webhooks and events, electronic data interchange (EDI), managed file transfer and portals.

**Purpose.** A defined edge separates external variety from the internal architecture, so that partners can connect in the ways they support while internal systems see consistent interfaces.

**What it includes.** Partner-facing API products, built on internal ones. EDI and file gateways that translate partner formats into internal events and API calls. Security controls for external access, such as partner identity, mutual authentication and threat protection. Monitoring per partner.

**Why it is needed.** Without an edge, each partner integration reaches directly into internal systems in its own format, and internal changes ripple out to partners.

<a id="sec_12_6_2"></a>

### 12.6.2 Partner Onboarding at Scale

**Definition.** Partner onboarding is the process by which a new partner is connected: agreement, credentials, testing, certification and go-live.

**Purpose.** In ecosystem strategies, the speed and cost of onboarding determine how many partners the enterprise can work with.

**What it includes.** Standard integration options per partner type, documented in a partner portal. Self-service credentials and sandbox environments. Automated certification tests. A small number of supported formats and protocols. Support and monitoring during the first weeks.

**Why it is needed.** Bespoke integration for each partner limits the enterprise to a few partners and creates a maintenance burden. Standard options make onboarding a routine.

<a id="sec_12_6_3"></a>

### 12.6.3 Industry Standards and Interoperability

**Definition.** Industry standards for integration are the message formats, APIs and identifiers shared across a sector, such as EDI standards for supply chain documents, global product identifiers, and sector API standards such as TM Forum Open APIs in telecommunications or open banking APIs in finance.

**Purpose.** Using them reduces the mapping effort for each partner and makes the enterprise easier to work with.

**What it includes.** An inventory of the standards relevant to the enterprise’s partners. Decisions on which to support at the edge. Mapping from standards to the internal information model (<a href="ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">Chapter 10</a>). Participation in standards bodies where the enterprise’s interests are significant. The industry reference models of <a href="ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-adjacent-frameworks">Chapter 4</a> as a source.

**Why it is needed.** Partners expect to use the standards of their industry. An enterprise that requires its own formats pushes cost onto partners and slows its ecosystem.

<a id="sec_12_6_4"></a>

### 12.6.4 Ecosystem Risk and Dependency

**Definition.** Ecosystem risk is the exposure created by dependence on partners’ systems and interfaces: outages, changes, security weaknesses and commercial failures.

**Purpose.** Understanding it allows the enterprise to design for partner failure and to meet regulatory expectations on third-party risk.

**What it includes.** A dependency map of partner integrations linked to important business services (<a href="ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">Chapter 15</a>). Fallback options, such as alternative carriers or payment providers. Monitoring and alerting on partner interfaces. Contractual terms for availability, change notice and security. Exit plans for critical partners.

**Why it is needed.** Customers do not distinguish between a failure of the enterprise and a failure of its partner. Partner integrations must be designed with the same resilience thinking as internal ones.

**Example.** The reference retailer’s three last-mile carriers received orders through three channels — an EDI feed, a nightly file and a carrier API. The edge was redesigned around a Shipments API product and shipment events, with the EDI and file formats translated at the gateway for carriers that could not use the API. Marketplaces connected through the Orders and Stock Availability APIs.

<a id="sec_12_6_5"></a>

### 12.6.5 Data Spaces

**Definition.** A data space is an arrangement in which independent organizations share data under common rules, identities and contracts, while each keeps control over its own data.

**Purpose.** It allows data exchange with many partners without building one central platform or one bilateral interface per partner.

**What it includes.** Common rules for joining, identity and trust of participants. Usage policies attached to the data, such as purpose or retention, that the receiving connector enforces. Catalogues of what each participant offers. A protocol for negotiating contracts and transferring data: the <span data-source="eclipse-dataspace-protocol-1-0">Eclipse Dataspace Protocol</span>, released as version 1.0 in 2025, is the common one, with open-source connectors that implement it. The European Union funds common data spaces for sectors such as mobility, energy and manufacturing, and the Data Spaces Support Centre publishes a blueprint. Gaia-X and the International Data Spaces Association provide trust frameworks and reference architectures.

**Why it is needed.** Retail supply chains need to share sustainability, product passport and logistics data with hundreds of suppliers and carriers. A central platform run by one party gives that party power over the others, and bilateral interfaces multiply. Data spaces offer a third way, at the cost of an ecosystem that is still young.

**Example.** The reference retailer was asked by a logistics data space to share delivery forecasts with carriers. The architects assessed it with the ecosystem risk criteria of <a href="#sec_12_6_4">Section 12.6.4</a> and decided to join with one use case, forecasts to the three largest carriers, using an open-source connector. Product passport data for suppliers was kept for a later decision, once the Ecodesign Regulation’s delegated acts for its product groups were known (<a href="ch10-enterprise-information-and-data-architecture.md#sec_10_4_5">Section 10.4.5</a>).

> [!WARNING]
>
> ### Common Pitfall
>
> Giving partners direct access to internal systems. A partner is connected straight to the ERP or an internal database because it is quick, and the enterprise can no longer change that system without coordinating with the partner. Route all partner access through the edge.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how partners connect.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Standard partner APIs and events, with gateway translation for others | Many partners of varying maturity | Scalable onboarding; gateway translation to maintain |
> | Industry standard formats only | Mature sector standards | Low mapping effort; limited flexibility |
> | Bespoke integration per partner | Few strategic partners | Fits each partner; does not scale |

<a id="sec-integration-worked-example"></a>

## 12.7 Worked Example — Opening the Fulfilment Ecosystem to Carriers and Marketplaces

*In practice:* The reference retailer’s strategy depended on delivering online and marketplace orders reliably from stores and distribution centres (<a href="ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">Chapter 7</a>). Each carrier and each marketplace was connected differently, and onboarding a new carrier took about ten weeks. The supply-chain director wanted to add two regional carriers before the peak season, five months away.

**Context and constraints.** Three carriers used EDI, a nightly file and an API respectively. Two marketplaces were connected through the marketplace connector, which was to be retired (<a href="ch11-application-portfolio-management.md#sec-application-portfolio-management">Chapter 11</a>). Orders and stock events were already on the event backbone, and the Orders and Stock Availability APIs existed. The integration enablement team had four people.

**Step 1 — Assessment.** The 23 interfaces involved in fulfilment with partners were classified. Fourteen were batch files, and five had no owner.

**Step 2 — Target edge.** The team designed a Shipments API product owned by the Supply Chain domain, with shipment events for status updates. Carriers able to use APIs would call it directly; others would use EDI or files translated at the gateway into the same API and events.

**Step 3 — Marketplace integration.** Marketplace orders were captured through the Orders API and fed to the orchestration service, and marketplaces read stock from the Stock Availability API, which allowed the marketplace connector to be retired.

**Step 4 — Onboarding kit.** A partner portal with documentation, sandbox, automated certification tests and self-service credentials was built for carriers.

**Step 5 — Migration.** The existing carriers were moved one at a time, starting with the one already on an API, before the new regional carriers were onboarded.

**Alternatives considered.** A multi-carrier shipping platform offered as a service was evaluated. It would have handled carrier connections but required the retailer’s orchestration to adopt its data model and duplicated the shipment status the retailer wanted to own. It was kept as an option for small carriers. Extending the marketplace connector was rejected because it was classified as eliminate.

**Failure scenario.** During peak season, one carrier’s API returned errors for two hours. Shipments were labelled but status events stopped, and customers saw no tracking. The gateway’s retry policy had not been configured for this carrier. The team added per-partner retry and circuit-breaker settings to the onboarding kit and a status message to customers when carrier tracking was delayed.

**Outcome.** The two regional carriers were onboarded in three weeks each. The marketplace connector was retired, nine batch interfaces were replaced by API calls and events, and every fulfilment interface had an owner.

<a id="tbl-12-2"></a>



Table 12.2: Reference retailer integration facts

| Fact | Value |
|:---|:---|
| Interfaces in the landscape | 469 (412 harvested plus 57 file transfers) |
| Mix before the strategy | 38% batch files; 27% point-to-point APIs; 21% integration platform; 14% events |
| ERP interfaces | 96, encapsulated behind order, stock and finance APIs |
| Integration platforms | 4 to 3 (API management, event streaming, iPaaS for SaaS); service bus contained |
| API products in year 1 | 12 |
| Event streams after one year | 23, average 4 consumers each |
| Batch interfaces retired in year 1 | 31 |
| Integration team | 9 central to 4 enablement plus 5 in domains |
| Lead time for a new integration | 6 weeks to 2 weeks |
| Carrier onboarding | about 10 weeks to 3 weeks |



> [!NOTE]
>
> ### Review Checklist — Enterprise Integration and API Strategy
>
> - Interfaces are harvested from platforms and servers and linked to applications in the repository.
> - Each interface has a style, platform, owner, criticality and health rating.
> - Hotspots, duplication, latency mismatches and integration debt are analysed and on the roadmap.
> - Enterprise style guidance states which style to use for which need.
> - The enterprise has a target set of integration platforms and a plan for overlapping ones.
> - Business logic stays in domains, not in integration platforms.
> - Core legacy systems are encapsulated behind stable APIs and events.
> - An API strategy links API investment to business goals and audiences.
> - APIs are managed as products with owners, contracts, service levels and lifecycles.
> - The API portfolio is organized by domain, with one owner per capability exposed.
> - Business events are published on a shared backbone as owned products with schemas.
> - Domain teams build integrations on paved roads, supported by an enablement team.
> - APIs, events and data products are discoverable in a catalogue with registered consumers.
> - Partners connect through a defined edge with standard onboarding.
> - Partner dependencies are mapped to important business services, with fallbacks and exit plans.

<a id="sec_12_8"></a>

## 12.8 Chapter Review

<a id="sec_12_8_1"></a>

### 12.8.1 Key Takeaways

- An integration strategy starts from an inventory of interfaces, harvested automatically from the platforms and reconciled with the repository.
- The integration topology (decentralized, federated or central hub) decides who builds integrations and who owns the platforms.
- APIs are products with an audience, an owner and a lifecycle; start with the audience that serves the strategy.
- An event and streaming backbone lets domains publish facts once for many consumers.
- Integration governance enables domain teams with platforms, standards and guidance rather than doing all integration centrally.
- Partners connect through standard APIs and events, with gateway translation for those that cannot use them.

<a id="sec_12_8_2"></a>

### 12.8.2 Review Questions

1.  How should the interface inventory be maintained, and why is a periodic manual survey not enough (<a href="#sec-integration-landscape">Section 12.1</a>)?
2.  What are the trade-offs of a decentralized, a federated and a central-hub integration topology (<a href="#sec-integration-styles">Section 12.2</a>)?
3.  How should events be provided across the enterprise: one backbone, per-domain brokers or provider services per application (<a href="#sec-event-backbone">Section 12.4</a>)?
4.  How should partners connect when some can use APIs and others only files or EDI (<a href="#sec-partner-integration">Section 12.6</a>)?
5.  In the carrier and marketplace example, why was a multi-carrier shipping platform not chosen for the main carriers, and what happened when one carrier’s API failed during peak season (<a href="#sec-integration-worked-example">Section 12.7</a>)?

<a id="sec_12_9"></a>

## 12.9 Further Reading

<!-- library:further-reading ch12 -->

- Hohpe, G. and Woolf, B. *Enterprise Integration Patterns*. Addison-Wesley, 2003. The pattern language of messaging and integration.
- Jacobson, D., Brail, G. and Woods, D. *APIs: A Strategy Guide*. O’Reilly, 2012. APIs as business assets.
- Bellemare, A. *Building Event-Driven Microservices*. O’Reilly, 2020. Event streams as the enterprise’s data communication layer.
- Strengholt, P. *Data Management at Scale*, 2nd ed. O’Reilly Media, 2023. Integration and data distribution patterns in large enterprises.
- Fernando, C. *Solution Architecture Patterns for Enterprise*. Apress, 2023. Enterprise integration and API patterns.

<!-- /library -->

- *Solutions Architecture Handbook*, [Chapter 10](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch10-integration-architecture.md): integration architecture for a solution.
- *Software Architecture Handbook*, [Chapter 12](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch12-api-design.md) and [Chapter 14](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch14-messaging-events.md): API design and messaging inside a system.
- Section 12.4 in the data trilogy: *Data Architecture Handbook*, [Section 14.3, Event Streaming Platforms](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch14-data-integration-streaming.md#sec-event-streaming-platforms).

---

← [11. Application Portfolio Management](ch11-application-portfolio-management.md) · [Contents](../../README.md) · [13. Technology Architecture and Standards](ch13-technology-architecture-and-standards.md) →
