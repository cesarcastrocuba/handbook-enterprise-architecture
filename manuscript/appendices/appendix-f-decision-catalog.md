← [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) · [Contents](../../README.md) · [Appendix G — Standards, Frameworks and Good Practices](appendix-g-standards-frameworks-and-good-practices.md) →

<a id="sec_app_f"></a>

# Appendix F — Decision Catalog

This catalogue lists the recurring enterprise architecture decisions from the Decision & Trade-off callouts of each chapter, with the options the chapter compares. It is meant as a starting point for a decision record: find the decision, read the options and the conditions in the section listed, and record the choice with its context and consequences. The section each entry points to gives the conditions for choosing each option and its consequences.

**Using the catalogue.** Most enterprise architecture decisions recur: how to organize the practice, how to fund platforms, how much to standardize, when to replace rather than wrap a system. Treating them as recurring decisions with known options shortens debates and makes the choice explicit. Where the enterprise has already decided, record the decision once, with its scope and review date, and cite it in briefs instead of reopening it (<a href="../chapters/ch18-enterprise-architecture-governance.md#sec-federated-governance">Section 18.4</a>). Solution-level decisions are catalogued in the *Solutions Architecture Handbook*, [Appendix J](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/appendices/appendix-j-decision-catalog.md).

<a id="sec_f_1"></a>

## F.1 Chapter 1: Enterprise Architecture Foundations

<a id="tbl-f-1"></a>



Table F.1: Decisions from Chapter 1

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the primary focus of the enterprise architecture function. | Decision support for portfolio and strategy; Standards and technology governance; Transformation design for a major programme | <a href="../chapters/ch01-enterprise-architecture-foundations.md#sec-what-ea-is">1.1</a> |
| Choose where to start modelling the domains. | Business first; Applications first; Driven by one decision across all domains | <a href="../chapters/ch01-enterprise-architecture-foundations.md#sec-enterprise-as-system">1.2</a> |
| Choose how to demonstrate enterprise architecture value. | Decision log with follow-up; Outcome indicators; Case studies of selected initiatives | <a href="../chapters/ch01-enterprise-architecture-foundations.md#sec-value-of-ea">1.3</a> |
| Choose how enterprise architects engage with solutions. | Brief at start plus light review; Embedded domain architect in major programmes; Formal gate reviews only | <a href="../chapters/ch01-enterprise-architecture-foundations.md#sec-ea-sa-swa">1.4</a> |
| Choose the balance between planning and decision support. | Plan-driven with comprehensive target state; Decision-driven with core models; Hybrid with periodic target-state refresh | <a href="../chapters/ch01-enterprise-architecture-foundations.md#sec-ea-schools">1.5</a> |



<a id="sec_f_2"></a>

## F.2 Chapter 2: The Enterprise Architecture Practice

<a id="tbl-f-2"></a>



Table F.2: Decisions from Chapter 2

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the strength of the enterprise architecture mandate. | Advisory only; Decision rights on standards and core models, advisory elsewhere; Approval authority on investments and designs | <a href="../chapters/ch02-enterprise-architecture-practice.md#sec-mandate-and-charter">2.1</a> |
| Choose the operating model of the enterprise architecture function. | Centralized; Federated; Embedded with enabling core | <a href="../chapters/ch02-enterprise-architecture-practice.md#sec-ea-operating-models">2.2</a> |
| Choose how to staff the practice. | Grow from internal solutions architects and analysts; Hire experienced enterprise architects; Mixed, with external support for a defined period | <a href="../chapters/ch02-enterprise-architecture-practice.md#sec-ea-roles-competencies">2.3</a> |
| Choose the default engagement point for initiatives. | Early brief for significant initiatives; Embedded architect for the duration; Review gate only | <a href="../chapters/ch02-enterprise-architecture-practice.md#sec-engagement-model">2.4</a> |
| Choose how cross-team architecture decisions are made. | Advice process with recorded decisions; Architecture council with domain architects; Central design authority | <a href="../chapters/ch02-enterprise-architecture-practice.md#sec-ea-agile-product">2.5</a> |



<a id="sec_f_3"></a>

## F.3 Chapter 3: Enterprise Architecture Frameworks

<a id="tbl-f-3"></a>



Table F.3: Decisions from Chapter 3

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how closely to follow the ADM. | Full ADM with standard deliverables; ADM phases as a checklist with tailored outputs; ADM vocabulary only, lightweight own process | <a href="../chapters/ch03-enterprise-architecture-frameworks.md#sec-togaf-adm">3.1</a> |
| Choose the iteration approach for architecture development. | Baseline first; Target first; Decision-scoped iteration | <a href="../chapters/ch03-enterprise-architecture-frameworks.md#sec-tailoring-adm">3.2</a> |
| Choose the role of the Zachman Framework in the practice. | Completeness checklist; Repository classification scheme; Primary framework | <a href="../chapters/ch03-enterprise-architecture-frameworks.md#sec-zachman">3.3</a> |
| Choose how to use government and defence frameworks. | Mandated use; Borrow specific ideas; Not used | <a href="../chapters/ch03-enterprise-architecture-frameworks.md#sec-government-defense-frameworks">3.4</a> |
| Choose how to use the ISO/IEC/IEEE architecture standards. | Reference for designing the practice; Formal conformance; Background knowledge only | <a href="../chapters/ch03-enterprise-architecture-frameworks.md#sec-iso-architecture-standards">3.5</a> |
| Choose the style of the enterprise architecture approach. | Classic framework, tailored; Lightweight artifact-based practice; Agile architecture approach | <a href="../chapters/ch03-enterprise-architecture-frameworks.md#sec-lightweight-agile-ea">3.6</a> |
| Choose how many frameworks to combine. | One primary framework, lightly tailored; Purpose-based combination with a mapping; Multiple frameworks per business unit | <a href="../chapters/ch03-enterprise-architecture-frameworks.md#sec-selecting-frameworks">3.7</a> |



<a id="sec_f_4"></a>

## F.4 Chapter 4: Adjacent Frameworks and Bodies of Knowledge

<a id="tbl-f-4"></a>



Table F.4: Decisions from Chapter 4

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how to relate the architecture practice to the governance framework. | Map the practice to APO03 and related objectives; Adopt COBIT as the governance system, with architecture inside it; Reference <span data-source="iso-iec-38500">ISO/IEC 38500</span> only, at board level | <a href="../chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-it-governance-frameworks">4.1</a> |
| Choose how architecture connects to change enablement. | Architecture review before normal changes above a risk threshold; Architecture representative on the change authority; No link; conformance checked only in projects | <a href="../chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-service-management-frameworks">4.2</a> |
| Choose how to use <span data-source="it4it-3-0-1">IT4IT</span>. | Reference for targeted integrations; Target architecture for a toolchain rationalization; Not used | <a href="../chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-it4it">4.3</a> |
| Choose how architecture enters the agile portfolio. | Guardrails and enabler epics inside LPM; Communities of practice and backlog items; Separate architecture approval of epics | <a href="../chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-scaled-agile-lpm">4.4</a> |
| Choose where architecture assurance sits in projects. | Inside project assurance and stage boundaries; Architecture contract with design-authority review; Self-assessment against guardrails | <a href="../chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-programme-project-management">4.5</a> |
| Choose where business architecture sits. | Inside the enterprise architecture practice; In the strategy or transformation office, linked to EA; Distributed among business analysts | <a href="../chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-bodies-of-knowledge">4.6</a> |
| Choose how to use an industry reference model. | Seed and checklist, adapted and mapped; Adopt as enterprise standard; Build own models only | <a href="../chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-industry-reference-models">4.7</a> |
| Choose how to manage the relationships between frameworks. | Interface map owned by the architecture practice; Integrated management system owned by a governance office; Informal coordination | <a href="../chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-mapping-frameworks">4.8</a> |



<a id="sec_f_5"></a>

## F.5 Chapter 5: Modelling and the Architecture Repository

<a id="tbl-f-5"></a>



Table F.5: Decisions from Chapter 5

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the starting point for the metamodel. | <span data-source="archimate-3-2">ArchiMate</span> core, tailored; <span data-source="togaf-10-fundamental-content">TOGAF</span> content metamodel, tailored; Own minimal metamodel | <a href="../chapters/ch05-modelling-and-architecture-repository.md#sec-metamodels">5.1</a> |
| Choose how formally to model. | ArchiMate in a repository tool, with conventions; ArchiMate notation in drawing tools; Informal diagrams with a legend | <a href="../chapters/ch05-modelling-and-architecture-repository.md#sec-archimate">5.2</a> |
| Choose how views are produced. | Generated from the repository, published on a portal; Hand-drawn from the model for each audience; Exported diagrams from the modelling tool | <a href="../chapters/ch05-modelling-and-architecture-repository.md#sec-viewpoints-communication">5.3</a> |
| Choose how to populate the repository. | Integrated with authoritative sources; Manual entry with periodic attestation; Federated queries, no copy | <a href="../chapters/ch05-modelling-and-architecture-repository.md#sec-repository-inventories">5.4</a> |
| Choose who maintains repository data. | Element owners, with architects as stewards; Architects only; Central data team | <a href="../chapters/ch05-modelling-and-architecture-repository.md#sec-repository-data-quality">5.5</a> |
| Choose where enterprise content is maintained. | Hybrid: tool for analysis, code for engineer-maintained content; Repository tool only; Models as code only | <a href="../chapters/ch05-modelling-and-architecture-repository.md#sec-models-as-code">5.6</a> |



<a id="sec_f_6"></a>

## F.6 Chapter 6: Enterprise Principles, Policies and Standards

<a id="tbl-f-6"></a>



Table F.6: Decisions from Chapter 6

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how to structure normative content. | Full hierarchy: principles, policies, standards, guidelines; Principles and standards only; Guardrails and paved roads with minimal documents | <a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-principles-hierarchy">6.1</a> |
| Choose who owns the enterprise principles. | Executive committee, drafted by architecture; Architecture board; Chief architect alone | <a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-writing-principles">6.2</a> |
| Choose how standards are approved. | Tiered: design authority for most, board for enterprise-wide; Architecture board for all; Communities of practice propose, authority ratifies | <a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-standard-lifecycle">6.3</a> |
| Choose how strongly to enforce a standard. | Preventive guardrail; Paved road with detective guardrail; Review only | <a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-guardrails-paved-roads">6.4</a> |
| Choose how exceptions are decided. | Risk-based tiers with service levels; Single board for all exceptions; Self-declared with detective review | <a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-exceptions-dispensations">6.5</a> |



<a id="sec_f_7"></a>

## F.7 Chapter 7: Strategy and Business Motivation

<a id="tbl-f-7"></a>



Table F.7: Decisions from Chapter 7

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how involved architecture is in strategy formation. | Architecture contributes to strategy formation; Architecture translates an approved strategy; Architecture informs only through portfolio reviews | <a href="../chapters/ch07-strategy-and-business-motivation.md#sec-strategy-to-architecture">7.1</a> |
| Choose how formally to model motivation. | Motivation elements in the repository, linked to capabilities and initiatives; Goal and outcome table in the strategy document; OKRs managed by the strategy office, referenced by architecture | <a href="../chapters/ch07-strategy-and-business-motivation.md#sec-motivation-modelling">7.2</a> |
| Choose the operating model the architecture supports. | Unification; Coordination; Replication or diversification | <a href="../chapters/ch07-strategy-and-business-motivation.md#sec-business-model-ecosystem">7.3</a> |
| Choose how to decide sourcing for a component. | Build; Buy and configure; Consume as a service | <a href="../chapters/ch07-strategy-and-business-motivation.md#sec-strategic-analysis">7.4</a> |
| Choose the depth of the architecture vision. | Short vision (a few pages) with sponsor approval; Detailed vision with business case; Vision embedded in the architecture brief | <a href="../chapters/ch07-strategy-and-business-motivation.md#sec-architecture-vision">7.5</a> |



<a id="sec_f_8"></a>

## F.8 Chapter 8: Business Capability Modelling

<a id="tbl-f-8"></a>



Table F.8: Decisions from Chapter 8

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how much to classify capabilities. | Type only (strategic, core, supporting); Type plus differentiation; Full assessment per capability | <a href="../chapters/ch08-business-capability-modelling.md#sec-capabilities-processes-functions">8.1</a> |
| Choose how to start the capability map. | Tailor an industry reference model; Tailor a generic cross-industry model; Build from the enterprise’s own sources | <a href="../chapters/ch08-business-capability-modelling.md#sec-building-a-capability-map">8.2</a> |
| Choose the depth of capability assessment. | Workshop rating by owners; Rating with evidence and calibration; Measured capability indicators | <a href="../chapters/ch08-business-capability-modelling.md#sec-capability-assessment">8.3</a> |
| Choose how strongly to tie the portfolio to capabilities. | Capabilities as a reporting view; Capability increments required in business cases; Funding allocated per capability or value stream | <a href="../chapters/ch08-business-capability-modelling.md#sec-capability-based-planning">8.4</a> |
| Choose how to relate capabilities to software boundaries. | Capabilities as planning view only; Recorded many-to-many mapping; One service per capability | <a href="../chapters/ch08-business-capability-modelling.md#sec-capabilities-domains">8.5</a> |



<a id="sec_f_9"></a>

## F.9 Chapter 9: Value Streams, Processes and Organization

<a id="tbl-f-9"></a>



Table F.9: Decisions from Chapter 9

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how to use value streams. | Business architecture value streams cross-mapped to capabilities; Lean value stream maps for selected flows only; Both, with lean maps attached to stream stages | <a href="../chapters/ch09-value-streams-processes-and-organization.md#sec-value-streams">9.1</a> |
| Choose which value streams to map in detail. | Streams on the critical path of a strategic goal; Streams with known customer pain; All top-level streams in a cycle | <a href="../chapters/ch09-value-streams-processes-and-organization.md#sec-value-stream-mapping">9.2</a> |
| Choose how process architecture is maintained. | Upper levels by architecture, detail by process owners; Central process office for all levels; Detail only where automated or mined | <a href="../chapters/ch09-value-streams-processes-and-organization.md#sec-process-architecture">9.3</a> |
| Choose the ownership of cross-unit capabilities. | Single cross-unit owner; Owner per unit with a coordinating council; No owner; projects decide | <a href="../chapters/ch09-value-streams-processes-and-organization.md#sec-organization-mapping">9.4</a> |
| Choose how to achieve cross-channel consistency. | Shared services for core information, channel-specific front ends; Single platform for all channels; Synchronization between channel systems | <a href="../chapters/ch09-value-streams-processes-and-organization.md#sec-customer-journeys">9.5</a> |



<a id="sec_f_10"></a>

## F.10 Chapter 10: Enterprise Information and Data Architecture

<a id="tbl-f-10"></a>



Table F.10: Decisions from Chapter 10

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the scope of the enterprise information model. | Conceptual model of shared concepts, plus logical models for shared data; Full canonical logical model for all integration; Glossary only | <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-model">10.1</a> |
| Choose how to draw data domains. | Aligned with business domains and capabilities; Aligned with major systems; Single central domain | <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-data-domains-ownership">10.2</a> |
| Choose the data organization model. | Central data team and platform; Hybrid: data products in mature domains, central team for others; Full data mesh | <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-data-strategy-products">10.3</a> |
| Choose the MDM style for a master data domain. | Registry; Consolidation; Coexistence or centralized | <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-master-reference-data">10.4</a> |
| Choose the governance model. | Federated with computational global rules; Central data office decides; Governance embedded in projects only | <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-data-governance">10.5</a> |
| Choose where privacy controls are implemented. | Shared platform services and standards; Per-solution controls with central review; Outsourced to SaaS providers’ controls | <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-privacy-data-ethics">10.6</a> |
| Choose the data platform direction. | Single enterprise platform with domain workspaces; Federated platforms with shared catalogue and standards; SaaS analytics per business application | <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-data-platform-portfolio">10.7</a> |



<a id="sec_f_11"></a>

## F.11 Chapter 11: Application Portfolio Management

<a id="tbl-f-11"></a>



Table F.11: Decisions from Chapter 11

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the granularity of the application inventory. | Products and suites as units, services grouped under them; Every deployable service as an application; Business-facing systems only | <a href="../chapters/ch11-application-portfolio-management.md#sec-application-inventory">11.1</a> |
| Choose how dispositions are set. | Scored assessment calibrated by architects, approved by portfolio forum; Owner self-assessment; Architecture judgement only | <a href="../chapters/ch11-application-portfolio-management.md#sec-business-technical-fit">11.2</a> |
| Choose how to fund retirement. | Dedicated rationalization budget; Retirement included in replacement projects; Savings-funded (run savings reinvested) | <a href="../chapters/ch11-application-portfolio-management.md#sec-portfolio-rationalization">11.3</a> |
| Choose how to respond to an end-of-support date. | Upgrade in place; Migrate or replace; Extended support, time-bound | <a href="../chapters/ch11-application-portfolio-management.md#sec-lifecycle-obsolescence">11.4</a> |
| Choose how to govern business-led technology. | Fast approval route with guardrails and discovery; Central approval for all purchases; Delegated to business units with periodic audit | <a href="../chapters/ch11-application-portfolio-management.md#sec-saas-shadow-it">11.5</a> |
| Choose the primary structure of landscape views. | Capability-based; Organization-based; Domain or technology-based | <a href="../chapters/ch11-application-portfolio-management.md#sec-application-landscape-views">11.6</a> |



<a id="sec_f_12"></a>

## F.12 Chapter 12: Enterprise Integration and API Strategy

<a id="tbl-f-12"></a>



Table F.12: Decisions from Chapter 12

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how to maintain the interface inventory. | Automated harvesting from platforms, reconciled with the repository; Registration as part of delivery and change processes; Periodic manual survey | <a href="../chapters/ch12-enterprise-integration-and-api-strategy.md#sec-integration-landscape">12.1</a> |
| Choose the integration topology. | Decentralized: smart endpoints, shared transport platforms; Federated: domain integration with central platforms and guidance; Central hub with integration team | <a href="../chapters/ch12-enterprise-integration-and-api-strategy.md#sec-integration-styles">12.2</a> |
| Choose the API audience strategy. | Internal APIs first, partners later; Partner APIs as a priority; Public APIs with a business model | <a href="../chapters/ch12-enterprise-integration-and-api-strategy.md#sec-api-strategy">12.3</a> |
| Choose how events are provided. | Enterprise event streaming backbone; Per-domain brokers with bridges; Cloud provider event services per application | <a href="../chapters/ch12-enterprise-integration-and-api-strategy.md#sec-event-backbone">12.4</a> |
| Choose the integration operating model. | Enablement team with domain ownership; Central integration competency centre; Fully autonomous domain teams | <a href="../chapters/ch12-enterprise-integration-and-api-strategy.md#sec-integration-governance">12.5</a> |
| Choose how partners connect. | Standard partner APIs and events, with gateway translation for others; Industry standard formats only; Bespoke integration per partner | <a href="../chapters/ch12-enterprise-integration-and-api-strategy.md#sec-partner-integration">12.6</a> |



<a id="sec_f_13"></a>

## F.13 Chapter 13: Technology Architecture and Standards

<a id="tbl-f-13"></a>



Table F.13: Decisions from Chapter 13

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the source of the TRM. | Own TRM based on published references; Tool vendor’s default taxonomy; Cloud provider’s service categories | <a href="../chapters/ch13-technology-architecture-and-standards.md#sec-technology-reference-model">13.1</a> |
| Choose how many preferred choices to allow per category. | One preferred choice; Two or three choices by workload type; Open choice within guardrails | <a href="../chapters/ch13-technology-architecture-and-standards.md#sec-standards-catalogue-radar">13.2</a> |
| Choose who performs upgrades of shared technology. | Platform teams through managed services; Application teams with central tracking; Vendor-managed (SaaS, managed services) | <a href="../chapters/ch13-technology-architecture-and-standards.md#sec-technology-lifecycle">13.3</a> |
| Choose how to organize innovation. | Distributed experiments with central council; Dedicated innovation lab; Vendor-led innovation | <a href="../chapters/ch13-technology-architecture-and-standards.md#sec-innovation-management">13.4</a> |
| Choose the future of an owned data centre. | Exit to cloud and colocation; Consolidate and keep; Move to colocation | <a href="../chapters/ch13-technology-architecture-and-standards.md#sec-hosting-infrastructure">13.5</a> |
| Choose how to fund technical debt remediation. | Reserved capacity share per team; Funded remediation initiatives; Bundled with capability increments | <a href="../chapters/ch13-technology-architecture-and-standards.md#sec-portfolio-technical-debt">13.6</a> |



<a id="sec_f_14"></a>

## F.14 Chapter 14: Cloud and Platform Strategy

<a id="tbl-f-14"></a>



Table F.14: Decisions from Chapter 14

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the overall cloud posture. | Cloud-first for new and changing workloads; Cloud-only with data centre exit; Selective cloud for specific capabilities | <a href="../chapters/ch14-cloud-and-platform-strategy.md#sec-enterprise-cloud-strategy">14.1</a> |
| Choose how to build the landing zone. | Provider reference design, adapted; Partner-built with handover; Fully custom design | <a href="../chapters/ch14-cloud-and-platform-strategy.md#sec-landing-zones">14.2</a> |
| Choose the multi-cloud posture. | Single provider, deep use; Primary provider with portability for critical services; Best of breed across providers | <a href="../chapters/ch14-cloud-and-platform-strategy.md#sec-multicloud-sovereignty-exit">14.3</a> |
| Choose how to source an internal platform capability. | Compose managed cloud services with a thin internal layer; Build on open-source components; Buy a commercial platform product | <a href="../chapters/ch14-cloud-and-platform-strategy.md#sec-platform-portfolio">14.4</a> |
| Choose how cloud costs reach teams. | Showback with unit measures; Chargeback to product budgets; Central budget only | <a href="../chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-financial-management">14.5</a> |



<a id="sec_f_15"></a>

## F.15 Chapter 15: Enterprise Security Architecture and Risk

<a id="tbl-f-15"></a>



Table F.15: Decisions from Chapter 15

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how to structure security architecture. | SABSA integrated with the EA repository; Control-framework-driven (for example NIST CSF); Threat-driven, solution by solution | <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-sabsa">15.1</a> |
| Choose how to treat a significant technology risk. | Architectural change; Additional controls; Formal acceptance within appetite | <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-risk-management">15.2</a> |
| Choose where to start the zero trust journey. | Identity and remote access first; Segmentation of critical systems first; Data-centric protection first | <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-zero-trust">15.3</a> |
| Choose how to organize identity services. | One identity platform with separate tenants per population; Separate platforms per population, common governance; Application-managed identities | <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-identity-capability">15.4</a> |
| Choose the anchor for the common control framework. | <span data-source="iso-iec-27001">ISO/IEC 27001</span> Annex A; <span data-source="nist-csf-2">NIST CSF 2.0</span>; Sector framework (for example PCI DSS) | <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-control-frameworks">15.5</a> |
| Choose how to meet an impact tolerance. | Technical redundancy (multi-zone, multi-region); Manual or degraded operation; Alternative supplier or channel | <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-operational-resilience">15.6</a> |



<a id="sec_f_16"></a>

## F.16 Chapter 16: Gap Analysis, Roadmaps and Transition Architectures

<a id="tbl-f-16"></a>



Table F.16: Decisions from Chapter 16

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how much target architecture to design. | Detailed target at application and interface level; Strategic target with segment detail on demand; Outcome-led direction with guardrails | <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-baseline-target">16.1</a> |
| Choose how to run gap analysis. | Formal gap matrices per layer; Capability-based gap analysis; Continuous gaps in the repository | <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-gap-analysis">16.2</a> |
| Choose how to group gaps into work packages. | By capability or value stream; By application or platform; By delivery team | <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-work-packages">16.3</a> |
| Choose how many transition architectures to plan. | Single cutover from baseline to target; Few planned plateaus (three to four); Continuous evolution with guardrails | <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-transition-architectures">16.4</a> |
| Choose the roadmap format for the main audience. | Date-based Gantt view; Now, next, later with confidence; Plateau and outcome view | <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmap-formats">16.5</a> |
| Choose a migration strategy. | Big bang; Phased by population; Incremental replacement behind an interface | <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-migration-planning">16.6</a> |



<a id="sec_f_17"></a>

## F.17 Chapter 17: Investment, Portfolio and Value Management

<a id="tbl-f-17"></a>



Table F.17: Decisions from Chapter 17

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the depth of business case for an investment. | Full business case with options and life-cycle costs; Lean business case with hypotheses and measures; Staged platform business case | <a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-business-cases">17.1</a> |
| Choose a prioritization method. | Weighted scoring; Cost of delay and WSJF; Strategic themes with capacity allocation | <a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-prioritization">17.2</a> |
| Choose how to track benefits. | Formal benefits profiles and reviews; Outcome measures in product teams; Sample-based post-investment reviews | <a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-value-realization">17.3</a> |
| Choose how to allocate shared technology costs. | No allocation (central budget); Showback by usage; Chargeback with unit costs | <a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-total-cost-ownership">17.4</a> |
| Choose a funding model for a kind of investment. | Project funding; Product funding; Lean portfolio management | <a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-funding-models">17.5</a> |



<a id="sec_f_18"></a>

## F.18 Chapter 18: Enterprise Architecture Governance

<a id="tbl-f-18"></a>



Table F.18: Decisions from Chapter 18

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose a governance structure. | Single central review board; Board, design authority and domain councils; Guardrails and decision records without standing forums | <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-governance-structures">18.1</a> |
| Choose a review model. | Uniform gate review for all initiatives; Risk-tiered reviews; Continuous automated assurance with exception review | <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-compliance-reviews">18.2</a> |
| Choose the form of architecture contract. | Formal contract per initiative; Accepted architecture brief; Standing guardrail agreement | <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-architecture-contracts">18.3</a> |
| Choose how to enforce a standard. | Review-based enforcement; Policy as code in warn mode; Policy as code in enforce mode | <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-federated-governance">18.4</a> |
| Choose how to integrate architecture and security reviews. | Separate reviews; Joint review with shared checklist; Embedded security architects in design authority | <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-governance-integration">18.5</a> |
| Choose how to improve governance. | Yearly formal governance review; Continuous improvement from measures; Redesign after a trigger event | <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-governance-effectiveness">18.6</a> |



<a id="sec_f_19"></a>

## F.19 Chapter 19: Enterprise Transformation and Modernization

<a id="tbl-f-19"></a>



Table F.19: Decisions from Chapter 19

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how to organize transformation workstreams. | By capability or value stream; By system or platform; By organizational unit | <a href="../chapters/ch19-enterprise-transformation-and-modernization.md#sec-transformation-programmes">19.1</a> |
| Choose how to modernize a core platform. | Single replacement programme; Decomposition behind stable interfaces; Retain and wrap | <a href="../chapters/ch19-enterprise-transformation-and-modernization.md#sec-portfolio-modernization">19.2</a> |
| Choose an integration strategy. | Preserve; Absorb; Best-of-breed per capability | <a href="../chapters/ch19-enterprise-transformation-and-modernization.md#sec-mergers-acquisitions">19.3</a> |
| Choose a roll-out approach for a change affecting many sites. | Pilot then phased roll-out; Big-bang roll-out with heavy support; Opt-in adoption with incentives | <a href="../chapters/ch19-enterprise-transformation-and-modernization.md#sec-change-adoption">19.4</a> |
| Choose how to respond when a transformation is off track. | Re-plan within the same scope; Reduce scope to the most valuable outcomes; Stop or redirect | <a href="../chapters/ch19-enterprise-transformation-and-modernization.md#sec-transformation-failure">19.5</a> |



<a id="sec_f_20"></a>

## F.20 Chapter 20: Operating Model and Organization Design

<a id="tbl-f-20"></a>



Table F.20: Decisions from Chapter 20

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose an operating model for a business area. | Coordination; Replication; Unification | <a href="../chapters/ch20-operating-model-and-organization-design.md#sec-operating-models">20.1</a> |
| Choose how to define product boundaries. | By customer journey or channel; By business capability; By existing application | <a href="../chapters/ch20-operating-model-and-organization-design.md#sec-product-orientation">20.2</a> |
| Choose a scaling structure for a domain. | Lightweight domain groups; Scaled framework with release trains; Platform-centred structure | <a href="../chapters/ch20-operating-model-and-organization-design.md#sec-team-structures">20.3</a> |
| Choose how to source a capability. | Insource; Buy product or managed service; Partner in an ecosystem | <a href="../chapters/ch20-operating-model-and-organization-design.md#sec-sourcing-ecosystems">20.4</a> |
| Choose how architects engage with teams. | Architects decide and teams implement; Architects advise, teams decide; Architects coach and build communities | <a href="../chapters/ch20-operating-model-and-organization-design.md#sec-architecture-culture">20.5</a> |



<a id="sec_f_21"></a>

## F.21 Chapter 21: Measuring Enterprise Architecture

<a id="tbl-f-21"></a>



Table F.21: Decisions from Chapter 21

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose a maturity assessment approach. | Public model (ACMM or COBIT); Tailored model; No maturity model; outcomes only | <a href="../chapters/ch21-measuring-enterprise-architecture.md#sec-ea-maturity">21.1</a> |
| Choose the focus of EA indicators. | Service measures; Use and influence measures; Outcome measures | <a href="../chapters/ch21-measuring-enterprise-architecture.md#sec-ea-indicators">21.2</a> |
| Choose the level at which to report delivery measures. | Team level, for teams only; Domain or value stream level; Enterprise level summary | <a href="../chapters/ch21-measuring-enterprise-architecture.md#sec-delivery-flow-measures">21.3</a> |
| Choose the main portfolio health measure for executives. | Application and interface counts; Unit technology cost; Composite health index per capability | <a href="../chapters/ch21-measuring-enterprise-architecture.md#sec-portfolio-health">21.4</a> |
| Choose how measures are used. | Measures for learning only; Measures as targets with paired controls; Measures linked to rewards | <a href="../chapters/ch21-measuring-enterprise-architecture.md#sec-measures-without-gaming">21.5</a> |



<a id="sec_f_22"></a>

## F.22 Chapter 22: Enterprise AI Strategy and Governance

<a id="tbl-f-22"></a>



Table F.22: Decisions from Chapter 22

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose an AI sourcing posture for a capability. | AI embedded in purchased products; Foundation models through a shared platform; Custom or fine-tuned models | <a href="../chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-ai-strategy">22.1</a> |
| Choose how to manage AI use-case intake. | Central intake and review; Federated intake with central risk tiering; Self-service within guardrails for low-risk uses | <a href="../chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-ai-portfolio">22.2</a> |
| Choose where AI governance sits. | Within existing risk and architecture governance; Dedicated AI governance board; Certified AI management system | <a href="../chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-ai-governance">22.3</a> |
| Choose how teams access models. | Direct access per team; Shared model gateway; Single provider standard | <a href="../chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-ai-platforms">22.4</a> |
| Choose how architects use AI. | No AI in the practice; AI drafts with human review; Grounded architecture assistant for teams | <a href="../chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-ai-in-ea-practice">22.5</a> |



<a id="sec_f_23"></a>

## F.23 Chapter 23: Sustainable and Responsible Enterprise Architecture

<a id="tbl-f-23"></a>



Table F.23: Decisions from Chapter 23

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how to build sustainability reporting. | Spreadsheet-based collection; Specialized sustainability reporting product; Sustainability data product on the enterprise data platform | <a href="../chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-sustainability-reporting">23.1</a> |
| Choose where to focus technology emissions reduction first. | Devices and hardware lifecycle; Hosting and location; Software efficiency and carbon awareness | <a href="../chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-green-it">23.2</a> |
| Choose how to embed responsible technology. | Principles with guidance only; Triggered ethics reviews; Standards built into platforms and design system | <a href="../chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-responsible-technology">23.3</a> |
| Choose how to achieve accessibility across products. | Product-by-product remediation; Accessible design system and paved roads; Accessibility requirements in procurement | <a href="../chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-accessibility-inclusion">23.4</a> |

---

← [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) · [Contents](../../README.md) · [Appendix G — Standards, Frameworks and Good Practices](appendix-g-standards-frameworks-and-good-practices.md) →
