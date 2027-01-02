← [9. Value Streams, Processes and Organization](ch09-value-streams-processes-and-organization.md) · [Contents](../../README.md) · [11. Application Portfolio Management](ch11-application-portfolio-management.md) →

<a id="sec-enterprise-information-data"></a>

# 10. Enterprise Information and Data Architecture

Every capability, value stream and journey described in the previous chapters depends on information: about customers, products, orders, stock, suppliers and money. At enterprise level, the architecture question is not how one system stores its data, but how the enterprise defines, owns, shares, governs and uses information across hundreds of systems and many organizational units. This chapter explains the enterprise information model, the division of data into domains with owners, data strategy and data products, master and reference data, the data governance organization, privacy and data ethics, and the portfolio of analytics and data platforms. It closes Part II, on strategy and business architecture.

The data trilogy develops the subject of this chapter in three books. The *Data Governance Handbook* covers policy, privacy and the data lifecycle from [Section 1.1](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch01-data-governance-foundations.md#sec-what-data-governance-is-for). The *Data Architecture Handbook* covers stores, platforms and resilience from [Section 1.1](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch01-data-architecture-foundations.md#sec-what-data-architecture-decides). The *Data Engineering Handbook* covers pipelines, data products and their operation from [Section 1.1](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch01-data-engineering-foundations.md#sec-de-lifecycle).

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Different systems and reports give different answers to the same business question.
> - Nobody can say who owns key data, such as customer, product or stock.
> - A data strategy, a data mesh or a new data platform is being considered.
> - Master data is duplicated and inconsistent across business units or after a merger.
> - Data protection obligations or ethical concerns about data use require enterprise-wide controls.
> - The enterprise runs several overlapping analytics and reporting platforms.

> [!TIP]
>
> ### Key Takeaway
>
> Define the enterprise’s information concepts once, assign every data domain an accountable business owner, publish shared data as products with contracts, and govern data through federated ownership with a small set of enterprise-wide rules. Data architecture at enterprise level is mostly about ownership and agreements; technology follows.

<a id="sec-enterprise-information-model"></a>

## 10.1 Enterprise Information Model

The enterprise information model defines the business concepts the enterprise needs information about and the relationships between them, independently of any system. It is the shared vocabulary that makes integration, reporting and governance possible. <a href="#fig-10-1">Figure 10.1</a> shows the core concepts of the reference retailer’s information model.



<a id="fig-10-1"></a>

![Core concepts of the reference retailer’s information model](../../assets/diagrams/rendered/ch10-info-model.png)

*Figure 10.1: Core concepts of the reference retailer’s information model*



<a id="sec_10_1_1"></a>

### 10.1.1 Conceptual Information Model

**Definition.** A conceptual information model describes the main business concepts — such as customer, product, order, inventory, location and supplier — with definitions and relationships, at a level that business stakeholders understand and that does not depend on any system’s design.

**Purpose.** It gives the enterprise one meaning for each important term, so that systems, reports and people can exchange information without silent misunderstandings.

**What it includes.** Subject areas grouping related concepts, such as Party, Product, Order, Inventory, Location and Finance. For each concept: a business definition, key attributes, identifiers, relationships and the business owner. Typically a few dozen concepts at enterprise level. Links to the capabilities that create and use each concept (<a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">Chapter 8</a>).

**Why it is needed.** In most enterprises, “customer” means different things to marketing, sales, finance and service, and “available stock” is calculated differently by each channel. A conceptual model does not remove the differences, but it names them, and named differences can be managed.

<a id="sec_10_1_2"></a>

### 10.1.2 From Conceptual to Logical and Physical Models

**Definition.** The levels of data modelling run from conceptual, through logical models that define entities, attributes and keys without technology commitments, to physical models that implement them in a particular store.

**Purpose.** Each level serves a different audience and decision, and the levels must remain traceable to one another.

**What it includes.** Conceptual models maintained by enterprise and data architects. Logical models for shared data — integration contracts, master data, data products — maintained by data architects with domain teams. Physical models owned by the teams that build each system, as described in the [*Software Architecture Handbook*, Section 10.1](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch10-data-design.md#sec-data-models). Traceability from conceptual concepts to the logical entities and to the systems of record.

**Why it is needed.** Enterprise architects who model physical schemas centrally become a bottleneck; those who stop at the conceptual level leave shared data without agreed structures. The enterprise role is the conceptual model and the logical models of shared data.

<a id="sec_10_1_3"></a>

### 10.1.3 Semantics, Glossary and Identifiers

**Definition.** Enterprise semantics are the agreed meanings of business terms, held in a business glossary, together with the identifier schemes that let the same real-world thing be recognized across systems.

**Purpose.** A glossary and shared identifiers turn the information model into everyday practice: in reports, contracts, data products and conversations.

**What it includes.** A business glossary with terms, definitions, owners, synonyms and related concepts, linked to the information model and to the data catalogue. Enterprise identifier schemes for key concepts, such as customer, product, location and order, with rules for issuing and mapping them. Industry identifiers where they exist, such as global trade item numbers for products. The <span data-source="omg-arts-retail-standards">ARTS</span> data model as a reference for retail concepts (<a href="ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-adjacent-frameworks">Chapter 4</a>).

**Why it is needed.** Many integration and reporting problems are identifier problems: the same product under different codes in the store and online systems, or the same customer as three records. Shared identifiers are one of the highest-value, lowest-glamour assets an enterprise architecture can establish.

**Example.** The reference retailer’s information model had 42 concepts in eight subject areas: Party, Product, Order, Inventory, Location, Supplier, Finance and Workforce. Three definitions of “available stock” were found in use; the model kept one definition — stock on hand minus reserved and in-transit outbound units, by location — and named the channel-specific views derived from it.

> [!WARNING]
>
> ### Common Pitfall
>
> Building an enterprise data model of everything. A central team spends years modelling every entity and attribute, and the model is never complete or used. Model the shared concepts at enterprise level, and leave detail to the domains that own it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the scope of the enterprise information model.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Conceptual model of shared concepts, plus logical models for shared data | Most enterprises | Shared meaning where it matters; domains keep autonomy |
> | Full canonical logical model for all integration | Highly integrated, stable domains | Strong consistency; slow to change, central bottleneck |
> | Glossary only | Early practice | Fast; no structural basis for integration |

<a id="sec-data-domains-ownership"></a>

## 10.2 Data Domains and Ownership

Data at enterprise scale cannot be managed by one team. It must be divided into domains, each with an accountable business owner and a team that maintains it. This section explains how to define data domains, assign ownership and handle the boundaries between them. <a href="#fig-10-2">Figure 10.2</a> shows data domains aligned with business domains and a shared platform.



<a id="fig-10-2"></a>

![Data domains aligned with business domains and a shared platform](../../assets/diagrams/rendered/ch10-domains.png)

*Figure 10.2: Data domains aligned with business domains and a shared platform*



<a id="sec_10_2_1"></a>

### 10.2.1 Defining Data Domains

**Definition.** A data domain is a coherent set of data concepts that is created and managed by one part of the business, aligned where possible with business domains and capabilities.

**Purpose.** Domains divide data management into units small enough to be owned and large enough to be coherent, and they align data accountability with business accountability.

**What it includes.** Domains derived from the capability map and the business domains of <a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">Chapter 8</a>, such as Commerce, Merchandising, Supply Chain and Finance. For each domain: the concepts it owns, the capabilities that create them, the systems of record and the owner. Rules for concepts used by many domains, which are owned by the domain that creates them and consumed by others.

**Why it is needed.** When data is divided by system rather than by business domain, ownership follows technology changes instead of business accountability, and every system replacement reopens the question of who owns what.

<a id="sec_10_2_2"></a>

### 10.2.2 Data Ownership and Systems of Record

**Definition.** A data owner is the business leader accountable for the definition, quality, protection and use of the data in a domain; a system of record is the system designated as the authoritative source for a given concept or attribute.

**Purpose.** Ownership gives each piece of shared data someone who can decide about it; systems of record tell every consumer where the truth is.

**What it includes.** An owner per domain, usually the executive who owns the corresponding capabilities. Data stewards who act for the owner on definitions, quality and issues. A system of record for each concept and, where needed, for each attribute group. A rule that copies are read-only, derived and labelled as such. The retailer’s principle “one system of record per business object” (<a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>).

**Why it is needed.** Data without an owner degrades, because nobody has the authority to fix its definition or fund its quality. Data with several systems of record is never consistent, because each system’s updates compete.

<a id="sec_10_2_3"></a>

### 10.2.3 Domain Boundaries and Shared Concepts

**Definition.** Domain boundaries define where one domain’s data ends and another’s begins, especially for concepts such as customer or product that every domain uses with different attributes.

**Purpose.** Clear boundaries let each domain own the attributes it creates while sharing a common identity, which avoids both monolithic shared records and uncontrolled duplication.

**What it includes.** Identity owned by one domain — for example, product identity and descriptive attributes by Merchandising — with other domains owning their own attributes linked by identifier, such as stock by Supply Chain and price by Pricing. Context maps of domain relationships, as in domain-driven design, at enterprise level. Published interfaces or data products for shared concepts.

**Why it is needed.** The alternative to explicit boundaries is a single “golden” record of everything, owned by nobody in particular and changed by everyone. Boundaries make sharing safe.

**Example.** The reference retailer defined four data domains matching its business domains. Commerce owned customer, order and payment; Merchandising owned product, price and promotion; Supply Chain owned inventory, location and shipment; Finance owned invoice, ledger and cost. Customer identity was mastered in the SaaS customer relationship management system, product in the product information system, and inventory, still, in the ERP, pending the stock visibility work described in <a href="#sec-information-worked-example">Section 10.8</a>.

> [!WARNING]
>
> ### Common Pitfall
>
> Appointing IT staff as data owners. Ownership is assigned to application managers because they know the systems, and business decisions about definitions and quality are never taken. Assign ownership to the business leaders accountable for the capabilities, and support them with stewards.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to draw data domains.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Aligned with business domains and capabilities | Most enterprises | Accountability matches the business; boundaries need care for shared concepts |
> | Aligned with major systems | Transitional; systems map cleanly to domains | Simple to start; ownership follows technology |
> | Single central domain | Small enterprises | Easy coordination; does not scale |

The solution-level practice of data ownership, contracts and trusted data is covered in the [*Solutions Architecture Handbook*, Section 9.3](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch09-data-architecture.md#sec_9_3).

<a id="sec-data-strategy-products"></a>

## 10.3 Data Strategy and Data Products

A data strategy states how the enterprise will use data to achieve its business strategy and what it must build, change and govern to do so. Data products are one of the main ways to implement it: shared data treated as a product, with owners, consumers and quality commitments. <a href="#fig-10-3">Figure 10.3</a> shows a data product between its sources and its consumers, using the stock availability product of <a href="#sec-information-worked-example">Section 10.8</a>.



<a id="fig-10-3"></a>

![A data product between its sources and its consumers](../../assets/diagrams/rendered/ch10-data-products.png)

*Figure 10.3: A data product between its sources and its consumers*



<a id="sec_10_3_1"></a>

### 10.3.1 Data Strategy

**Definition.** A data strategy is a plan that links the enterprise’s business goals to the data capabilities, assets, platforms, organization and governance needed to achieve them.

**Purpose.** It ensures that data investments serve business outcomes rather than technology ambitions, and that the necessary organizational changes are planned with the technical ones.

**What it includes.** The business goals that depend on data, from the motivation model of <a href="ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">Chapter 7</a>. The data capabilities needed, such as stock visibility, customer insight and forecasting. The data assets and products to create or improve. Platform direction. Organization and governance changes, such as domain ownership. Skills and culture. A roadmap aligned with the enterprise roadmap (<a href="ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">Chapter 16</a>) and measures of success.

**Why it is needed.** Data initiatives without a strategy tend to be platform projects: a new data lake or warehouse is built, and the business value is expected to follow. It rarely does without the ownership, products and use cases that a strategy defines.

<a id="sec_10_3_2"></a>

### 10.3.2 Data Mesh Principles

**Definition.** Data mesh, described by Zhamak Dehghani, is a socio-technical approach to analytical data based on four principles: domain ownership, data as a product, a self-serve data platform and federated computational governance.

**Purpose.** It addresses the bottleneck of central data teams by placing responsibility for analytical data with the domains that understand it, supported by a platform and governed by shared rules.

**What it includes.** Domain teams that publish their data as products. A platform team that provides the infrastructure for building, publishing and finding data products. A federated governance group that sets global rules — identifiers, interoperability, security, privacy — and automates them in the platform. Adam Bellemare’s *Building an Event-Driven Data Mesh* extends the approach to event streams as the primary means of sharing data between domains.

**Why it is needed.** Central data teams in large enterprises become queues, and their models drift from the business. Mesh principles offer a way to scale, but they require domain teams able and funded to own data, which not every enterprise has.

<a id="sec_10_3_3"></a>

### 10.3.3 Data Products and Contracts

**Definition.** A data product is a unit of shared data — a dataset, a stream or a query interface — with a named owner, documented semantics, a data contract, quality objectives, access policies and a place in the data catalogue.

**Purpose.** Data products make shared data reliable and discoverable, so that consumers can depend on it without negotiating each use.

**What it includes.** An owner and a team. A description of meaning and intended use. A data contract with schema, semantics, freshness, completeness and availability commitments, and rules for versioning and change. Quality measures published with the data. Access rules derived from classification and policy. Usage metrics. A lifecycle from creation to retirement. Piethein Strengholt’s *Data Management at Scale* describes how to organize data distribution around such products at enterprise scale.

**Why it is needed.** Most data sharing in enterprises happens through point-to-point extracts that nobody owns and that break silently when the source changes. Data products with contracts replace that hidden web with visible commitments.

<a id="sec_10_3_4"></a>

### 10.3.4 Choosing the Right Degree of Decentralization

**Definition.** The degree of decentralization is the balance between central and domain responsibility for data, chosen per domain according to its maturity, importance and the skills available.

**Purpose.** It lets the enterprise apply mesh principles where they work and central management where domains cannot yet own their data.

**What it includes.** An assessment of each domain’s readiness: skills, funding, data volume and importance. A hybrid model in which mature domains publish data products and a central team serves the others. A plan to move domains towards ownership as they mature. Global rules that apply whatever the degree of decentralization.

**Why it is needed.** Data mesh adopted uniformly fails in domains that cannot own data; central teams retained uniformly fail in domains that could. A deliberate, domain-by-domain choice avoids both.

**Example.** The reference retailer’s data strategy linked data work to the nine outcomes of <a href="ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">Chapter 7</a>, with “80% of online orders promised from a single view of stock” as the first priority. It adopted a hybrid model: the Supply Chain and Commerce domains published data products, starting with stock availability and order events, while a central data team served Merchandising and Finance. Fourteen data products were in the catalogue after the first year.

> [!WARNING]
>
> ### Common Pitfall
>
> Renaming datasets as data products. Existing tables are labelled data products without owners, contracts or quality commitments, and consumers find nothing has changed. A data product is defined by its commitments, not by its label.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the data organization model.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Central data team and platform | Small enterprise; few domains with data skills | Consistent and efficient; bottleneck as demand grows |
> | Hybrid: data products in mature domains, central team for others | Most enterprises | Scales where ready; two operating models to manage |
> | Full data mesh | Many mature domains with funded data teams | Scalable ownership; high demands on domains and platform |

<a id="sec-master-reference-data"></a>

## 10.4 Master and Reference Data Strategy

Master data describes the core entities the enterprise does business with and about — customers, products, suppliers, locations, employees — and reference data provides the code sets that classify other data. Both are shared by many processes and systems, and errors in them spread everywhere. <a href="#fig-10-4">Figure 10.4</a> shows the master data management implementation styles.



<a id="fig-10-4"></a>

![Master data management implementation styles](../../assets/diagrams/rendered/ch10-mdm.png)

*Figure 10.4: Master data management implementation styles*



<a id="sec_10_4_1"></a>

### 10.4.1 Master Data and Its Problems

**Definition.** Master data is the consistent, shared data about the enterprise’s core business entities, used across processes and systems. Master data management (MDM) is the set of processes, governance and technology that keeps it accurate and consistent.

**Purpose.** Consistent master data allows processes to work across systems and units — an order to be fulfilled from any location, a customer to be recognized in any channel — and allows reliable reporting.

**What it includes.** The master data domains of the enterprise, typically party (customer, supplier, employee), product, location and asset. For each: the system of record, the attributes shared, the consumers, the quality problems and their business effects. Common problems: duplicates, inconsistent attributes across systems, missing identifiers and divergent hierarchies.

The master data domains differ in their usual system of record and in the problems that hurt most, as the table shows for a retailer.

<a id="tbl-10-1"></a>



Table 10.1: Master data domains in a retailer

| Domain | Usual system of record | Main consumers | Common problem |
|:---|:---|:---|:---|
| Customer | Customer relationship management or a registry hub | E-commerce, loyalty, service | Duplicate identities across channels |
| Product | Product information system | ERP, e-commerce, store systems | The same item under different codes |
| Supplier | ERP or supplier portal | Procurement, finance, merchandising | Missing or inconsistent identifiers |
| Location | ERP or store master | Fulfilment, finance, reporting | Divergent store and region hierarchies |
| Employee | Human resources system | Workforce management, identity | Delayed updates for joiners and leavers |



**Why it is needed.** Master data problems are often the hidden cause of business problems that appear elsewhere: orders that cannot be fulfilled because product attributes differ between systems, customers who receive duplicate communications, or reports that cannot be reconciled.

<a id="sec_10_4_2"></a>

### 10.4.2 MDM Implementation Styles

**Definition.** MDM implementation styles describe how a master data hub relates to the systems that create and use master data: registry, consolidation, coexistence and centralized.

**Purpose.** The style determines how much control the enterprise gains and how much change the source systems must undergo; choosing it deliberately avoids over- or under-engineering.

**What it includes.** Registry: the hub holds identifiers and links to source records, without copying attributes. Consolidation: the hub builds a golden record for analytics and reporting, without changing sources. Coexistence: the hub builds a golden record and synchronizes it back to sources. Centralized: master data is authored in the hub and distributed to all systems. The choice can differ per master data domain.

**Why it is needed.** Enterprises often start with the most ambitious style and fail on the scale of the change it implies for source systems and processes. Starting with registry or consolidation and moving further where value justifies it is usually more successful.

<a id="sec_10_4_3"></a>

### 10.4.3 Reference Data and Hierarchies

**Definition.** Reference data consists of code sets and classifications used to categorize other data — such as country, currency, unit of measure, tax category, store type and product category — and hierarchies that group entities for reporting and management.

**Purpose.** Shared reference data and hierarchies make data from different systems comparable and reports consistent.

**What it includes.** A reference data catalogue with owners and sources, including external standards such as country and currency codes. Distribution of reference data to consuming systems. Managed hierarchies — product categories, organizational structure, store regions — with versions and effective dates. Mappings where systems use local codes.

**Why it is needed.** Reference data seems trivial until two systems disagree on product categories, and sales by category cannot be reported. It is one of the cheapest places to create consistency.

<a id="sec_10_4_4"></a>

### 10.4.4 Master Data in Mergers and Migrations

**Definition.** Master data in mergers and migrations is the work of matching, merging and mapping master data from different sources into the enterprise’s master data structures.

**Purpose.** It is usually on the critical path of any merger integration or system replacement, and its quality determines whether processes work after the change.

**What it includes.** Profiling of the incoming data. Matching rules and match review for duplicates. A cross-reference of old and new identifiers maintained for as long as any system or report uses the old ones. Decisions on which attributes come from which source. Data quality targets for cut-over.

**Why it is needed.** Integrations and migrations that underestimate master data work are delayed or go live with errors that take years to clean up. Planning it as an architecture workstream, with owners and targets, avoids both.

**Example.** The reference retailer used a coexistence style for product data, with the product information system as hub and synchronization to the ERP, the e-commerce platform and store systems. For customer data it used a registry: identities were matched across the customer relationship management system, the e-commerce platform and the loyalty system, without moving attributes. After the acquisition, about 38,000 product items from the acquired company were matched against the retailer’s catalogue, of which about 11,000 were the same items under different codes.

<a id="sec_10_4_5"></a>

### 10.4.5 Product Passports and Regulatory Product Data

**Definition.** A digital product passport is a set of data about a product, required by law, reachable through a data carrier on the product and kept available for the product’s life.

**Purpose.** It makes product data that used to serve sales into data that serves regulators, customers, repairers and recyclers.

**What it includes.** The <span data-source="eu-regulation-2024-1781">Ecodesign for Sustainable Products Regulation</span>, (EU) 2024/1781, creates the passport, and delegated acts define the data for each product group. The European registry became operational on 20 July 2026. It stores unique identifiers and registration data; the full passport stays with the economic operator or a passport service provider. A data carrier, such as a QR code, links the physical product to it. Batteries come first, under their own regulation: their passport is mandatory from 18 February 2027 for electric vehicle, light transport and industrial batteries. The Commission’s plan foresees delegated acts for iron and steel in 2026, construction products in 2027, textiles, aluminium and tyres in 2027, furniture in 2028 and mattresses in 2029. Typical contents are origin, materials, substances of concern, repairability and recycling information.

For the architecture, this is master data with new owners and new consumers. The product information system or the product master (<a href="#sec_10_4_2">Section 10.4.2</a>) becomes the source. Suppliers deliver much of the data, so supplier onboarding (<a href="ch12-enterprise-integration-and-api-strategy.md#sec-enterprise-integration-api">Chapter 12</a>) needs contracts and formats for it. Global identifiers, such as GS1 identifiers, reduce mapping. Data must stay available for years after the product leaves the range, which changes retention and archiving.

**Why it is needed.** A retailer that sells its own brands is the economic operator and owns the passport. One that only resells must still check that the passport exists and is reachable. Treating each delegated act as a separate project creates one system per product group. One information model and one supply path for regulatory product data serve them all.

**Example.** The reference retailer sells own-brand textiles and electric bicycles with batteries. Its first passport is therefore for batteries in February 2027, and textiles follow when their delegated act applies. The architects added a regulatory data domain to the product master, with a data owner in product compliance, and asked the 40 largest own-brand suppliers to deliver material and origin data in one agreed format. The same data domain will serve the textile passport.

> [!WARNING]
>
> ### Common Pitfall
>
> Building the passport as a website. A team publishes a page per product and calls it done. The passport must be reachable for the product’s life, linked to a registered identifier and fed from the master data. Design it as a data product with an owner, not as content.

> [!WARNING]
>
> ### Common Pitfall
>
> Treating MDM as a technology purchase. An MDM platform is installed, but data owners, stewards, matching rules and quality processes are not established, and the hub becomes one more system with inconsistent data. Establish ownership and processes first, and choose the technology to support them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the MDM style for a master data domain.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Registry | Identities must be linked; sources must not change | Low disruption; attributes remain inconsistent |
> | Consolidation | Reporting and analytics need a single view | Better analytics; operational systems unchanged |
> | Coexistence or centralized | Operational consistency is essential | Strong consistency; significant change to sources and processes |

<a id="sec-data-governance"></a>

## 10.5 Data Governance Organization

Data governance is the exercise of authority and control over the management of data assets: who decides about definitions, quality, access and use, and how those decisions are enforced. This section explains the governance organization, its relationship with enterprise architecture and how to make governance effective without bureaucracy. <a href="#fig-10-5">Figure 10.5</a> shows the data governance roles and the link to enterprise architecture.



<a id="fig-10-5"></a>

![Data governance roles and the link to enterprise architecture](../../assets/diagrams/rendered/ch10-governance.png)

*Figure 10.5: Data governance roles and the link to enterprise architecture*



<a id="sec_10_5_1"></a>

### 10.5.1 Governance Roles and Bodies

**Definition.** The data governance organization consists of the roles and bodies that set data policy, own data domains, steward data and resolve data issues.

**Purpose.** It provides clear authority for data decisions that cross domains and systems.

**What it includes.** An executive sponsor and a data council of domain owners. A data office, often led by a chief data officer, that sets policies and standards and runs the governance processes. Data owners per domain and data stewards for definitions, quality and issues. Data custodians in technology teams who operate the systems. DAMA-DMBOK places data governance at the centre of its knowledge areas (<a href="ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-adjacent-frameworks">Chapter 4</a>).

**Why it is needed.** Without a governance organization, data decisions default to whoever builds the system, and cross-domain disputes are never resolved.

<a id="sec_10_5_2"></a>

### 10.5.2 Policies, Standards and Data Quality Management

**Definition.** Data policies and standards set the rules for data classification, quality, retention, access and sharing; data quality management measures and improves data against them.

**Purpose.** They make expectations explicit and measurable, and they connect data governance to the normative hierarchy of <a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>.

**What it includes.** Policies for classification, quality, retention and sharing. Standards for identifiers, metadata, data contracts and quality measures. Quality dimensions — completeness, accuracy, consistency, timeliness, validity, uniqueness — with targets per critical data element. Issue management with root-cause analysis and owners. Automated quality checks in pipelines and data products.

**Why it is needed.** Data quality improves only when it is measured against agreed targets and someone is accountable for the gap. Policies without measures produce compliance documents, not better data.

<a id="sec_10_5_3"></a>

### 10.5.3 The Relationship Between Data Governance and Enterprise Architecture

**Definition.** The relationship between data governance and enterprise architecture is the division of responsibilities between the two functions for information models, data domains, platforms and standards.

**Purpose.** A clear division avoids two competing data architectures and makes each function’s work reinforce the other’s.

**What it includes.** Enterprise architecture typically owns the conceptual information model, the alignment of data domains with capabilities and business domains, and the data platform direction in the technology portfolio. Data governance owns policies, quality management, stewardship and the business glossary. Shared roles, such as the data architect who belongs to both. Joint decisions on domain boundaries and systems of record. <a href="ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-adjacent-frameworks">Chapter 4</a> describes how the reference retailer assigned ownership of shared models between the bodies of knowledge.

**Why it is needed.** When the two functions work separately, the information model and the glossary diverge, and data domains are drawn differently from business domains. One shared set of models, with clear ownership, avoids that.

<a id="sec_10_5_4"></a>

### 10.5.4 Federated and Computational Governance

**Definition.** Federated governance distributes data decisions to domain owners within a small set of global rules; computational governance implements those rules automatically in the data platform.

**Purpose.** It lets governance scale with the number of domains and data products, without a central review of every decision.

**What it includes.** Global rules for identifiers, classification, privacy, security, interoperability and quality reporting. Platform features that enforce them: classification tags that drive access control, schema checks for contracts, automated quality monitoring and lineage capture. Domain freedom in everything the global rules do not cover. These are the guardrails of <a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a> applied to data.

**Why it is needed.** Central data governance boards cannot review hundreds of data products. Automated global rules can.

**Example.** The reference retailer created a data council chaired by the chief financial officer, with the four domain owners and the head of data, who led a small data office. The data architect was a member of both the architecture practice and the data office. Twenty-six critical data elements, including product identifier, available stock, order status and customer identity, had quality targets and stewards, and their quality measures were published on the data catalogue next to the data products.

> [!WARNING]
>
> ### Common Pitfall
>
> Governance as a committee that meets and documents. A data governance council approves policies and glossaries while data quality does not change. Measure governance by the quality of critical data elements and the time to resolve data issues, and automate what can be automated.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the governance model.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Federated with computational global rules | Many domains; capable data platform | Scales with autonomy; requires platform investment |
> | Central data office decides | Small enterprise or early stage | Consistent; slow and distant from domains |
> | Governance embedded in projects only | Not recommended beyond early stages | Low overhead; inconsistent and unsustainable |

<a id="sec-privacy-data-ethics"></a>

## 10.6 Privacy and Data Ethics Governance

Personal data is subject to data protection laws in most jurisdictions, and its use raises ethical questions beyond what the law requires. Enterprise architecture contributes the inventory, the design controls and the traceability that make privacy and ethics manageable at enterprise scale. <a href="#fig-10-6">Figure 10.6</a> shows the enterprise privacy and data ethics process.



<a id="fig-10-6"></a>

![Enterprise privacy and data ethics process](../../assets/diagrams/rendered/ch10-privacy.png)

*Figure 10.6: Enterprise privacy and data ethics process*



<a id="sec_10_6_1"></a>

### 10.6.1 Personal Data Inventory and Purposes

**Definition.** A personal data inventory records where personal data is held, which categories it contains, for which purposes it is processed, on which legal basis, by whom and with which recipients.

**Purpose.** Data protection laws, such as the European Union’s General Data Protection Regulation and comparable laws elsewhere, require organizations to know and record their processing activities. The inventory is also the basis for every privacy decision the enterprise takes.

**What it includes.** Processing activities linked to applications, data stores and data products in the repository. Categories of personal data and data subjects. Purposes and legal bases. Retention periods. Transfers to third parties and other jurisdictions. Links to the systems that must act on data subject requests, such as access and erasure.

**Why it is needed.** Privacy teams typically keep their records of processing separately from the architecture repository, and the two diverge. Linking them makes the privacy record as current as the application inventory, and makes erasure requests executable across systems.

<a id="sec_10_6_2"></a>

### 10.6.2 Privacy by Design at Enterprise Level

**Definition.** Privacy by design at enterprise level means building privacy protections into the enterprise’s standards, platforms and processes, so that individual solutions inherit them.

**Purpose.** It makes privacy the default rather than an afterthought in each project.

**What it includes.** Data minimization and purpose limitation in data product and integration standards. Consent and preference management as a shared service. Retention and deletion capabilities in platforms. Pseudonymization and access controls driven by classification. Data protection impact assessments triggered by the architecture brief for initiatives that process personal data at scale or in new ways. ISO/IEC 27701 as a reference for privacy information management.

**Why it is needed.** Privacy implemented project by project is inconsistent and expensive, and gaps appear between systems. Enterprise-level controls close those gaps.

<a id="sec_10_6_3"></a>

### 10.6.3 Data Ethics

**Definition.** Data ethics is the evaluation of whether a use of data is right — fair, transparent, respectful of individuals and society — beyond whether it is legal.

**Purpose.** It protects customers, employees and the enterprise’s reputation from uses of data that are lawful but harmful or unexpected.

**What it includes.** Ethical principles for data use, aligned with the enterprise’s values. A review for sensitive uses, such as profiling, pricing personalization, employee monitoring or automated decisions about individuals. Criteria for escalation to an ethics forum. Transparency to customers about how their data is used. The governance of artificial intelligence, which extends these questions to models and is developed in <a href="ch22-enterprise-ai-strategy-and-governance.md#sec-enterprise-ai">Chapter 22</a>.

**Why it is needed.** Customers judge an enterprise by what it does with their data, not by whether it complied with the law. An ethics review catches uses that would damage trust before they are launched.

**Example.** The reference retailer linked its record of processing activities to the repository, so that each of the 38 processing activities pointed to the applications and data products involved. When marketing proposed personalized prices in the app based on browsing behaviour, the ethics review concluded that the use would be lawful under the retailer’s consent terms but inconsistent with its principle of consistent journeys across channels; personalized promotions were allowed, personalized prices were not.

> [!WARNING]
>
> ### Common Pitfall
>
> Privacy records disconnected from the architecture. The privacy team maintains a register of processing activities in a spreadsheet that names systems which have since been replaced. Link processing records to repository elements, so that architecture changes trigger privacy updates.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where privacy controls are implemented.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Shared platform services and standards | Most enterprises with significant personal data | Consistent and auditable; platform dependency |
> | Per-solution controls with central review | Few systems process personal data | Flexible; inconsistent and costly at scale |
> | Outsourced to SaaS providers’ controls | Most personal data in a few SaaS systems | Low effort; dependent on provider capabilities and contracts |

<a id="sec-data-platform-portfolio"></a>

## 10.7 Analytics and Data Platform Portfolio

Enterprises accumulate analytics and data platforms: warehouses, lakes, reporting tools, data science environments and streaming platforms, often several of each. The enterprise architect manages this as a portfolio, deciding what to keep, consolidate, extend or retire. <a href="#fig-10-7">Figure 10.7</a> shows the reference retailer’s analytics and data platforms and the chosen direction.



<a id="fig-10-7"></a>

![The reference retailer’s analytics and data platforms and the chosen direction](../../assets/diagrams/rendered/ch10-platform-portfolio.png)

*Figure 10.7: The reference retailer’s analytics and data platforms and the chosen direction*



<a id="sec_10_7_1"></a>

### 10.7.1 The Data Platform Landscape

**Definition.** The data platform landscape comprises the systems used to ingest, store, process, govern, analyse and serve data for analytics, reporting and machine learning.

**Purpose.** Seeing it as a whole shows overlaps, gaps and dependencies, and is the starting point for platform decisions.

**What it includes.** Ingestion and streaming platforms. Storage and processing: data warehouses, data lakes and lakehouse architectures that combine them. Catalogue, lineage and access management. Reporting and self-service business intelligence tools. Data science and machine learning environments. For each: users, data volumes, cost, lifecycle state and the capabilities it supports. Joe Reis and Matt Housley’s *Fundamentals of Data Engineering* gives a neutral framework for the data engineering lifecycle behind these components.

**Why it is needed.** Data platforms are often bought by different departments for different needs, and the enterprise ends up paying for several, with data copied between them and inconsistent results.

<a id="sec_10_7_2"></a>

### 10.7.2 Platform Direction and Consolidation

**Definition.** Platform direction is the enterprise’s target for its data platform portfolio — the patterns and the small number of platforms it will standardize on — and consolidation is the plan to reach it.

**Purpose.** A clear direction reduces cost, copies and inconsistency, and lets teams invest in skills and data products on a stable foundation.

**What it includes.** A target architecture pattern, such as a lakehouse with a semantic layer, and the platforms chosen to implement it, recorded as technology standards (<a href="ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards">Chapter 13</a>). Criteria such as fit with the data product model, governance features, cost model and skills. A consolidation roadmap with migration of data, reports and models. Treatment of SaaS analytics embedded in business applications. Marco Tranquillin, Valliappa Lakshmanan and Firat Tekiner’s *Architecting Data and Machine Learning Platforms* discusses the trade-offs between platform patterns.

**Why it is needed.** Without a direction, each new analytics need adds a tool. With one, needs are met on the standard platform unless a recorded exception applies.

<a id="sec_10_7_3"></a>

### 10.7.3 Serving Operational and Analytical Needs

**Definition.** Serving operational and analytical needs means deciding which data flows serve operational processes in real time and which serve analysis, and how the platforms and data products for each relate.

**Purpose.** The distinction prevents operational processes from depending on analytical platforms that are not built for their availability needs, and prevents analytics from loading operational systems.

**What it includes.** Operational data products and event streams for real-time needs, such as stock availability for order promising. Analytical data products for reporting, forecasting and machine learning. Rules for when an analytical platform may serve an operational process, with the availability and support commitments that implies. Reverse flows, in which analytical results such as forecasts are fed back into operational systems.

**Why it is needed.** The boundary between operational and analytical data is blurring, and many enterprises discover only during an outage that a critical process depends on a reporting platform. An explicit decision avoids the surprise.

**Example.** The reference retailer ran an on-premises data warehouse, a cloud data lake started by the online division and three reporting tools. The platform direction chose a single cloud lakehouse with one reporting tool, with the warehouse and two reporting tools to be retired over two years. The stock availability data product was classified as operational, with an availability objective matching the order orchestration service it supported, and was served from the event streaming platform rather than from the lakehouse.

> [!WARNING]
>
> ### Common Pitfall
>
> Building the platform before the products. A large data platform programme builds ingestion for every source and a lake of raw data, and business users wait for usable data that never arrives. Start from the data products that serve priority outcomes, and grow the platform with them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the data platform direction.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Single enterprise platform with domain workspaces | Most enterprises consolidating | Lower cost and consistent governance; migration effort |
> | Federated platforms with shared catalogue and standards | Large, diverse divisions | Local fit; integration and cost overhead |
> | SaaS analytics per business application | Small enterprises; analytics within few applications | Fast; cross-domain analysis difficult |

<a id="sec-information-worked-example"></a>

## 10.8 Worked Example — A Single View of Stock

*In practice:* The unified commerce vision (<a href="ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">Chapter 7</a>) depended on promising online customers stock held anywhere in the retailer’s network. Stock was mastered in the ERP and updated from stores once a day, three channels calculated available stock in three ways, and the sourcing stage of the “Fulfil order” value stream received correct stock data only 72% of the time (<a href="ch09-value-streams-processes-and-organization.md#sec-value-streams-processes-organization">Chapter 9</a>). The data architect was asked to design a single view of stock as the first enterprise data product.

**Context and constraints.** Sources: the ERP for distribution centre stock and the stock ledger, the store point-of-sale and store stock systems for store movements, the warehouse management system and the marketplace connector for reservations. Consumers: the new orchestration service, the storefront and app, the marketplace connector and the forecasting team. The ERP was to be replaced within four years, so the design could not depend on ERP-specific structures.

**Step 1 — Definition and ownership.** The definition of available stock from the information model (<a href="#sec-enterprise-information-model">Section 10.1</a>) was confirmed by the Supply Chain owner, who became the owner of the data product. Channel views — for example, stock available for click and collect — were defined as derived rules, not separate calculations.

**Step 2 — Contract.** The data contract specified the schema by product, location and stock type, a freshness objective of 60 seconds from a store sale, completeness of at least 99.5% of active product-location pairs, availability matching the orchestration service and versioning rules.

**Step 3 — Event-driven sourcing.** Store sales and movements were published as events from the store systems; distribution centre movements were captured from the ERP through change data capture, so that the data product did not depend on the ERP’s internal design and could survive its replacement.

**Step 4 — Governance.** Available stock became a critical data element with a steward and a published quality measure. The global rules required the product and location identifiers of the information model.

**Step 5 — Adoption.** Consumers moved to the data product one by one, starting with the orchestration service. The storefront and app followed, and the old channel-specific calculations were retired.

**Alternatives considered.** The ERP team proposed increasing the frequency of store updates to the ERP and keeping the ERP as the single source. This would have tied stock visibility to a system due for replacement and would not have met the 60-second objective. A vendor inventory visibility product was also evaluated; it met most needs but required its own identifiers, and the decision was deferred to the ERP replacement.

**Failure scenario.** On the first busy weekend, a store system’s event publisher stalled for 40 minutes after a network fault, and the data product showed stock that had already been sold. Online orders were promised from that store and had to be re-sourced. A freshness monitor per location was added, and the orchestration service was changed to exclude locations whose data was older than five minutes.

**Outcome.** Six months after the full rollout, the share of online orders promised from the single view of stock reached 84%, above the 80% outcome target. Sourcing %C&A; reached 94% (<a href="ch09-value-streams-processes-and-organization.md#sec-value-streams-processes-organization">Chapter 9</a>), and the three channel calculations were retired.

<a id="tbl-10-2"></a>



Table 10.2: Reference retailer information and data facts

| Fact | Value |
|:---|:---|
| Information model | 42 concepts in 8 subject areas |
| Data domains | 4 (Commerce, Merchandising, Supply Chain, Finance) |
| Data products in catalogue after first year | 14 |
| Stock availability contract | 60-second freshness; ≥99.5% completeness of active product-location pairs |
| Online orders promised from the single view of stock | 84% six months after full rollout (target 80%) |
| Critical data elements with quality targets | 26 |
| Processing activities linked to the repository | 38 |
| MDM styles | Product: coexistence (product information hub); customer: registry |
| Acquired product items matched / duplicates found | about 38,000 / about 11,000 |
| Platform direction | One cloud lakehouse, one reporting tool; warehouse and two tools retired over two years |



> [!NOTE]
>
> ### Review Checklist — Enterprise Information and Data Architecture
>
> - A conceptual information model defines the shared concepts, with definitions, identifiers and owners.
> - Logical models exist for shared data, and physical models are owned by system teams.
> - A business glossary and enterprise identifier schemes are in use.
> - Data domains align with business domains, each with an accountable business owner and stewards.
> - Every shared concept has one system of record, and copies are labelled as derived.
> - A data strategy links business outcomes to data capabilities, products, platforms and governance.
> - The degree of decentralization is chosen per domain.
> - Shared data is published as data products with owners, contracts and quality measures.
> - Each master data domain has a chosen MDM style, owners and matching rules.
> - Reference data and hierarchies are catalogued, owned and distributed.
> - The data governance organization has clear roles and a defined relationship with enterprise architecture.
> - Global data rules are automated in the platform where possible.
> - Personal data processing records are linked to repository elements.
> - Privacy controls are provided as shared services, and sensitive uses pass an ethics review.
> - The data platform portfolio has a direction, and operational and analytical needs are served deliberately.

<a id="sec_10_9"></a>

## 10.9 Chapter Review

<a id="sec_10_9_1"></a>

### 10.9.1 Key Takeaways

- An enterprise information model defines shared concepts so that different systems mean the same thing by the same word.
- Data domains aligned with business domains give every data set an accountable owner.
- Data strategy chooses between a central data team, a hybrid with data products in mature domains, and a full data mesh.
- Master and reference data are managed in a style (registry, consolidation, coexistence or centralized) chosen per domain.
- Data governance works best as a federation with computational global rules, and privacy controls are delivered as shared platform services.

<a id="sec_10_9_2"></a>

### 10.9.2 Review Questions

1.  How broad should the enterprise information model be, and what does a full canonical model cost (<a href="#sec-enterprise-information-model">Section 10.1</a>)?
2.  Why should data domains follow business domains rather than major systems (<a href="#sec-data-domains-ownership">Section 10.2</a>)?
3.  When does a hybrid data organization fit better than a central team or a full data mesh (<a href="#sec-data-strategy-products">Section 10.3</a>)?
4.  How do the registry, consolidation, coexistence and centralized styles of master data management differ (<a href="#sec-master-reference-data">Section 10.4</a>)?
5.  In the single view of stock example, why was keeping the ERP as the single source rejected, and what failed on the first busy weekend (<a href="#sec-information-worked-example">Section 10.8</a>)?

<a id="sec_10_10"></a>

## 10.10 Further Reading

<!-- library:further-reading ch10 -->

- DAMA International. *DAMA-DMBOK: Data Management Body of Knowledge*. Technics Publications, 2nd edition, 2017. Data governance, architecture, master data and quality.
- Strengholt, P. *Data Management at Scale*, 2nd ed. O’Reilly Media, 2023. Data distribution, domains and products in large enterprises.
- Dehghani, Z. *Data Mesh: Delivering Data-Driven Value at Scale*. O’Reilly Media, 2022. The four principles of data mesh.
- Bellemare, A. *Building an Event-Driven Data Mesh*. O’Reilly, 2023. Event streams as data products.
- Reis, J. and Housley, M. *Fundamentals of Data Engineering*. O’Reilly Media, 2022. The data engineering lifecycle.
- Tranquillin, M., Lakshmanan, V. and Tekiner, F. *Architecting Data and Machine Learning Platforms*. O’Reilly Media, 2023. Platform patterns and trade-offs.
- ISO/IEC 27701:2025. *Privacy Information Management Systems — Requirements and Guidance*. Requirements and guidance for managing personal data.
- Kleppmann, M. and Riccomini, C. *Designing Data-Intensive Applications*, 2nd ed. O’Reilly Media,
  2026. Replication, partitioning and consistency in data systems.

<!-- /library -->

- *Solutions Architecture Handbook*, [Chapter 9](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch09-data-architecture.md): data architecture for a solution, including ownership, contracts and distributed data.
- *Software Architecture Handbook*, [Chapter 10](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch10-data-design.md): data design inside a system.
- Section 10.3 in the security trilogy: *Security Architecture Handbook*, [Section 14.5, Securing Analytics and Data Products](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch14-data-security-architecture.md#sec-securing-analytics).
- Section 10.6 in the security trilogy: *Security Architecture Handbook*, [Chapter 14, Data Security Architecture](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch14-data-security-architecture.md#sec-data-security-architecture) and [Chapter 16, Privacy Engineering Architecture](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture).
- Section 10.1 in the data trilogy: *Data Architecture Handbook*, [Section 2.1, Conceptual, Logical and Physical Models](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch02-data-modeling.md#sec-conceptual-logical-physical); *Data Governance Handbook*, [Section 8.5, Identifiers Across the Enterprise](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch08-master-and-reference-data.md#sec-identifiers).
- Section 10.2 in the data trilogy: *Data Governance Handbook*, [Section 3.2, Owners, Stewards and Custodians](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch03-operating-model-roles-and-stewardship.md#sec-owners-stewards-custodians); *Data Architecture Handbook*, [Section 15.1, Data Mesh Architecture](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch15-data-mesh-fabric-data-products.md#sec-data-mesh-architecture).
- Section 10.3 in the data trilogy: *Data Governance Handbook*, [Section 2.1, From Business Strategy to Data Strategy](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch02-data-strategy-and-value.md#sec-business-to-data-strategy) and [Section 2.4, The Data Investment Portfolio](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch02-data-strategy-and-value.md#sec-investment-portfolio); *Data Architecture Handbook*, [Section 15.3, Data Product Architecture](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch15-data-mesh-fabric-data-products.md#sec-data-product-architecture).
- Section 10.4 in the data trilogy: *Data Governance Handbook*, [Section 8.1, Master Data Domains](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch08-master-and-reference-data.md#sec-master-data-domains) and [Section 8.3, Implementation Styles and Their Governance](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch08-master-and-reference-data.md#sec-mdm-styles).
- Section 10.5 in the data trilogy: *Data Governance Handbook*, [Section 3.1, Governance Bodies and Forums](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch03-operating-model-roles-and-stewardship.md#sec-governance-bodies) and [Section 3.3, Central, Federated and Computational Models](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch03-operating-model-roles-and-stewardship.md#sec-operating-models).
- Section 10.6 in the data trilogy: *Data Governance Handbook*, [Section 10.1, Privacy Principles and Lawful Basis](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch10-privacy-governance.md#sec-privacy-principles) and [Section 14.1, Data Ethics Principles](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch14-data-ethics-and-responsible-use.md#sec-data-ethics-principles).
- Section 10.7 in the data trilogy: *Data Architecture Handbook*, [Section 13.5, Lakehouse or Warehouse](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch13-lakehouse-open-table-formats.md#sec-lakehouse-or-warehouse); *Data Governance Handbook*, [Section 18.1, The Storage Portfolio](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch18-storage-strategy-and-cost-governance.md#sec-storage-portfolio).

---

← [9. Value Streams, Processes and Organization](ch09-value-streams-processes-and-organization.md) · [Contents](../../README.md) · [11. Application Portfolio Management](ch11-application-portfolio-management.md) →
