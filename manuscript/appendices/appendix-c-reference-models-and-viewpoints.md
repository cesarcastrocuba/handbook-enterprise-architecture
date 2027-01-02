← [Appendix B — Reusable EA Artifact Schemas](appendix-b-artifact-schemas.md) · [Contents](../../README.md) · [Appendix D — EA Governance and Assurance Checklist](appendix-d-governance-and-assurance-checklist.md) →

<a id="sec_app_c"></a>

# Appendix C — Reference Models and Viewpoints

This appendix collects the reference models and viewpoints that the chapters use, in a form that a practice can adapt as a starting point. C.1 gives a minimal enterprise metamodel; C.2 the reference retailer’s level 1 capability map; C.3 a technology reference model; C.4 the core viewpoints and a wider viewpoint catalogue; C.5 the industry reference models discussed in the book; and C.6 a crosswalk between EA frameworks and adjacent frameworks. Every model here is an example to be tailored: an enterprise should keep only what its decisions need.

<a id="sec_c_1"></a>

## C.1 A Minimal Enterprise Metamodel

A metamodel defines the element types and relationships the repository holds (<a href="../chapters/ch05-modelling-and-architecture-repository.md#sec-metamodels">Section 5.1</a>). The minimal metamodel in <a href="#tbl-c-1">Table C.1</a> is enough for the decisions described in this book; it maps to <span data-source="archimate-3-2">ArchiMate</span> concepts so that the repository can be drawn in a standard notation.

<a id="tbl-c-1"></a>



Table C.1: A minimal enterprise metamodel

| Element type | Meaning | Main relationships | ArchiMate concept |
|:---|:---|:---|:---|
| Driver | An internal or external condition that motivates change | Influences goals | Driver |
| Goal and outcome | An intended end state and its measurable result | Realized by capabilities and work packages | Goal, Outcome |
| Principle | A durable rule that guides decisions | Realizes goals; constrains standards | Principle |
| Capability | What the enterprise does, independent of how | Serves value stream stages; realized by applications and processes | Capability |
| Value stream | An end-to-end flow of value for a stakeholder | Composed of stages served by capabilities | Value Stream |
| Business process | How work is performed | Realizes capabilities; uses applications | Business Process |
| Organization unit | A part of the organization | Performs processes; owns capabilities | Business Actor |
| Information concept | A business object the enterprise manages | Accessed by processes and applications | Business Object, Data Object |
| Data product | A governed dataset offered for reuse | Owned by a data domain; realizes information concepts | Data Object, Application Service |
| Application | A deployed software system | Realizes capabilities; serves processes; has interfaces | Application Component |
| Interface | A connection between applications or partners | Connects applications; carries information | Application Interface, Flow |
| Technology product | A product or service in the technology portfolio | Hosts applications; classified in the TRM | Node, System Software, Technology Service |
| Location | A site, data centre, region or store | Hosts technology; houses organization units | Location |
| Important business service | A service whose disruption would cause intolerable harm | Supported by capabilities, applications and suppliers | Business Service |
| Supplier | An external provider of products or services | Provides applications or technology | Business Actor |
| Work package | A unit of change that closes gaps | Realizes plateaus; changes elements | Work Package |
| Plateau and gap | A stable state of the architecture and the difference between states | Associates baseline, transition and target | Plateau, Gap |
| Decision and exception | A recorded architecture decision or deviation | Constrains or exempts elements | Assessment, Constraint |



**Mandatory attributes.** Every element has an identifier, a name, a definition, an owner, a status and a review date. Applications have the twelve mandatory attributes of <a href="../chapters/ch05-modelling-and-architecture-repository.md#sec-repository-inventories">Section 5.4</a>, including the shared application identifier that links the repository to the CMDB and to cost data.

<a id="sec_c_2"></a>

## C.2 Reference Capability Map: Omnichannel Retail

The reference retailer’s map has twelve level 1 and 64 level 2 capabilities, grouped in three bands (<a href="../chapters/ch08-business-capability-modelling.md#sec-capability-modelling-worked-example">Section 8.6</a>). <a href="#tbl-c-2">Table C.2</a> lists the level 1 capabilities with examples of level 2 capabilities. Retailers can use it as a draft to adapt; other industries should start from their own reference models (<a href="#sec_c_5">C.5</a>).

<a id="tbl-c-2"></a>



Table C.2: Level 1 capabilities of the reference retailer

| Band | Level 1 capability | Examples of level 2 capabilities |
|:---|:---|:---|
| Strategic | Strategy, Risk and Compliance | Strategic Planning, Performance Management, Portfolio Management, Risk Management, Compliance Management, Resilience Management |
| Strategic | Brand and Marketing | Brand Management, Campaign Management, Loyalty Management |
| Customer-facing and core | Customer Management | Customer Profile Management, Customer Insight, Consent and Preference Management |
| Customer-facing and core | Product and Assortment | Assortment Planning, Product Information Management, Range Management |
| Customer-facing and core | Pricing and Promotion | Price Management, Promotion Management, Markdown Management |
| Customer-facing and core | Order Management | Order Capture, Order Orchestration, Returns Management, Order Payment Handling, Customer Order Service |
| Customer-facing and core | Inventory Management | Stock Visibility, Replenishment, Stock Control |
| Customer-facing and core | Fulfilment and Logistics | Warehouse Operations, Store Fulfilment, Last-Mile Fulfilment, Carrier Management |
| Supporting | Finance and Accounting | Financial Accounting, Management Accounting, Payments and Treasury |
| Supporting | Workforce Management | Workforce Planning, Scheduling, Learning and Development |
| Supporting | Supplier and Partner Management | Supplier Onboarding, Supplier Collaboration, Partner Management |
| Supporting | Information and Technology Management | Architecture Management, Service Management, Information Security Management |



**Differentiating capabilities.** Assortment Planning, Pricing and Promotion, Order Orchestration, Customer Insight and Last-Mile Fulfilment are classified as differentiating; the rest are parity or commodity (<a href="../chapters/ch08-business-capability-modelling.md#sec-capability-assessment">Section 8.3</a>).

<a id="sec_c_3"></a>

## C.3 Technology Reference Model

A technology reference model classifies the technology portfolio so that standards, lifecycle and debt can be managed category by category (<a href="../chapters/ch13-technology-architecture-and-standards.md#sec-technology-reference-model">Section 13.1</a>). The reference retailer used eight top-level categories and 46 subcategories; <a href="#tbl-c-3">Table C.3</a> shows the categories with example subcategories.

<a id="tbl-c-3"></a>



Table C.3: Top-level categories of a technology reference model

| Category | Example subcategories |
|:---|:---|
| Infrastructure | Compute, storage, networking, hosting locations, backup |
| End-user, store and edge devices | Laptops, store terminals, handhelds, self-checkout, store servers and edge |
| Application platforms | Runtimes, container orchestration, serverless, web and mobile frameworks |
| Integration | API management, event streaming, integration platform as a service, file transfer |
| Data and analytics | Relational and non-relational databases, lakehouse, business intelligence, master data |
| Security and identity | Identity and access, privileged access, key management, endpoint and network protection |
| Engineering toolchain | Source control, build, test, artifact repositories, delivery pipelines |
| Operations and observability | Monitoring, logging, tracing, incident management, automation |



Each subcategory holds a small set of preferred technologies, each with an owner, a lifecycle state and a radar ring, and each instance in the estate is linked to its subcategory (Sections <a href="../chapters/ch13-technology-architecture-and-standards.md#sec-standards-catalogue-radar">13.2</a> and <a href="../chapters/ch13-technology-architecture-and-standards.md#sec-technology-lifecycle">13.3</a>).

<a id="sec_c_4"></a>

## C.4 Viewpoints

A viewpoint specifies the conventions for a kind of view: its stakeholders, concerns, elements and presentation (<a href="../chapters/ch05-modelling-and-architecture-repository.md#sec-viewpoints-communication">Section 5.3</a>). <a href="#tbl-c-4">Table C.4</a> lists the four core viewpoints that the practice maintains, and <a href="#tbl-c-5">Table C.5</a> a wider catalogue for occasional use.

<a id="tbl-c-4"></a>



Table C.4: Core enterprise viewpoints

| Viewpoint | Stakeholders | Concerns | Elements | Typical use |
|:---|:---|:---|:---|:---|
| Capability heat map | Executives, portfolio board, business owners | Where to invest; maturity and performance gaps | Capabilities with maturity, classification and investment | Strategy review, portfolio cycle (Chapters <a href="../chapters/ch08-business-capability-modelling.md#sec-business-capability-modelling">8</a> and <a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-investment-value">17</a>) |
| Application landscape by capability | Portfolio managers, domain architects | Redundancy, fitness, cost and disposition | Capabilities, applications, TIME dispositions, cost | Portfolio rationalization (<a href="../chapters/ch11-application-portfolio-management.md#sec-application-portfolio-management">Chapter 11</a>) |
| Layered resilience view | Risk committee, resilience owners | Dependencies and single points of failure of important services | Important services, capabilities, applications, technology, locations, suppliers | Resilience self-assessment (<a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">Chapter 15</a>) |
| Initiative impact view | Programme and portfolio managers, architects | What a change affects and depends on | Work packages, gaps, affected elements, dependencies | Briefs, roadmaps, reviews (Chapters <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">16</a> and <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-ea-governance">18</a>) |



<a id="tbl-c-5"></a>



Table C.5: Viewpoint catalogue

| Viewpoint | Main question | Chapter |
|:---|:---|:---|
| Motivation | Which drivers, goals and outcomes justify the change? | <a href="../chapters/ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">7</a> |
| Business model canvas | How does the enterprise create, deliver and capture value? | <a href="../chapters/ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">7</a> |
| Wardley map | Which components to build, buy or consume as utilities? | <a href="../chapters/ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">7</a> |
| Value stream map | Where does work wait in the flow of value? | <a href="../chapters/ch09-value-streams-processes-and-organization.md#sec-value-streams-processes-organization">9</a> |
| Organization map | Which units perform which capabilities? | <a href="../chapters/ch09-value-streams-processes-and-organization.md#sec-value-streams-processes-organization">9</a> |
| Information model and data domains | Who owns which information, and where is its system of record? | <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">10</a> |
| Integration landscape | How do applications and partners connect, and by which styles? | <a href="../chapters/ch12-enterprise-integration-and-api-strategy.md#sec-enterprise-integration-api">12</a> |
| Technology lifecycle | Which technologies are approaching end of support? | <a href="../chapters/ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards">13</a> |
| Hosting portfolio | Where do workloads run, and how will that change? | <a href="../chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy">14</a> |
| Security services | Which shared security services protect which applications? | <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">15</a> |
| Plateau and migration | Which transition architectures lead to the target? | <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">16</a> |
| Cost by capability | Where does technology money go in business terms? | <a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-investment-value">17</a> |
| Team and ownership | Which team owns which product, application and platform? | <a href="../chapters/ch20-operating-model-and-organization-design.md#sec-operating-model-organization">20</a> |
| AI inventory and risk | Which AI systems exist, and in which risk tier? | <a href="../chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-enterprise-ai">22</a> |



<a id="sec_c_5"></a>

## C.5 Industry Reference Models

Industry reference models provide starting points for capabilities, processes, information and interfaces (<a href="../chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-industry-reference-models">Section 4.7</a>). <a href="#tbl-c-6">Table C.6</a> summarizes those discussed in the book.

<a id="tbl-c-6"></a>



Table C.6: Industry reference models

| Reference model | Maintained by | What it provides | Typical use |
|:---|:---|:---|:---|
| <span data-source="apqc-process-classification-framework">Process Classification Framework</span> (PCF) | APQC | Cross-industry and industry-specific process hierarchies | Seeding the process architecture; benchmarking |
| <span data-source="omg-arts-retail-standards">ARTS</span> retail standards | Object Management Group | Retail data model and interface standards | Retail information models and integration |
| BIAN Service Landscape | Banking Industry Architecture Network | Service domains and APIs for banking | Banking capability and service models |
| Open Digital Architecture and Open APIs | TM Forum | Reference architecture and APIs for telecommunications | Telecom capability, process and API models |
| Federal Enterprise Architecture reference models | US Office of Management and Budget | Business, data, application, infrastructure, security and performance reference models | Government portfolios and reporting |
| Business Architecture Guild reference models | Business Architecture Guild | Industry capability and value stream reference models | Seeding capability maps and value streams |



Reference models accelerate the first version of a model and support comparison with peers. They should be adapted to the enterprise’s own language and strategy rather than adopted whole; the reference retailer seeded its process map from the APQC retail PCF and its information model from ARTS, then tailored both (<a href="../chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-adjacent-frameworks-worked-example">Section 4.9</a>).

<a id="sec_c_6"></a>

## C.6 Framework Crosswalk

The enterprise architecture practice interacts with several frameworks. <a href="#tbl-c-7">Table C.7</a> and <a href="#tbl-c-8">Table C.8</a> show, for the main EA activities, where each framework contributes; the first covers the architecture, governance and IT management frameworks, the second the agile, programme and architecture standards. It is a summary of Chapters <a href="../chapters/ch03-enterprise-architecture-frameworks.md#sec-enterprise-architecture-frameworks">3</a> and <a href="../chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-adjacent-frameworks">4</a>, intended for practices that must explain to auditors or partners how their methods relate.

<a id="tbl-c-7"></a>



Table C.7: Crosswalk between EA activities and architecture, governance and IT management frameworks

| EA activity | <span data-source="togaf-10-fundamental-content">TOGAF</span> ADM | COBIT 2019 | ITIL | <span data-source="it4it-3-0-1">IT4IT</span> |
|:---|:---|:---|:---|:---|
| Practice and governance | Preliminary phase; architecture governance | APO03; EDM01 | — | Strategy to portfolio |
| Strategy and vision | Phase A | APO02 | — | Strategy to portfolio |
| Business, data, application and technology architecture | Phases B–D | APO03, BAI02 | Service design inputs | — |
| Opportunities and roadmaps | Phases E–F | APO05 | — | Strategy to portfolio |
| Implementation governance | Phase G | BAI01, BAI06 | Change enablement | Requirement to deploy |
| Architecture change | Phase H | APO03 | Continual improvement | Detect to correct |
| Requirements management | Central to the ADM | BAI02 | — | Requirement to deploy |



<a id="tbl-c-8"></a>



Table C.8: Crosswalk between EA activities and agile, programme and architecture standards

| EA activity | SAFe | MSP / <span data-source="pmi-2025-pmbok-guide-8">PMBOK</span> | <span data-source="iso-iec-ieee-42010">ISO/IEC/IEEE 42010</span>, 42020, 42030 |
|:---|:---|:---|:---|
| Practice and governance | Enterprise architect role | — | 42020 governance and management |
| Strategy and vision | Strategic themes | Programme vision | 42010 concerns |
| Business, data, application and technology architecture | Architectural runway | — | 42010 views |
| Opportunities and roadmaps | Portfolio kanban | Tranches; schedule | 42020 |
| Implementation governance | Enablers, definition of done | Stage gates | 42030 evaluation |
| Architecture change | Inspect and adapt | Lessons learned | 42020 |
| Requirements management | Backlogs | Requirements | — |

---

← [Appendix B — Reusable EA Artifact Schemas](appendix-b-artifact-schemas.md) · [Contents](../../README.md) · [Appendix D — EA Governance and Assurance Checklist](appendix-d-governance-and-assurance-checklist.md) →
