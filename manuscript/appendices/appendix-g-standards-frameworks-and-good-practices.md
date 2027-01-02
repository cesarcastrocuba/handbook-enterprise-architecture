← [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) · [Contents](../../README.md) · [Appendix H — Glossary of Terms and Acronyms](appendix-h-glossary.md) →

<a id="sec_app_g"></a>

# Appendix G — Standards, Frameworks and Good Practices

This appendix brings together, in one place, the frameworks, standards, bodies of knowledge, regulations and good practices used in the book. Each entry gives the issuer and the edition the book relies on, what the reference is for in enterprise architecture work, and the sections where it is discussed. The chapters explain how to apply each reference; this appendix is the index to them. Full bibliographic details are in the References.

**How to read the catalogue.** The entries are grouped by type, not by importance. *Frameworks* give a method or a structure for organizing work; *standards* are formal documents from a standards body, usually with requirements an organization can conform to; *bodies of knowledge* describe a discipline without prescribing a method; *reference models* are reusable content to adapt; *regulations* are binding law in the jurisdictions they cover; *good practices* are widely used techniques without a formal owner. Products and vendor frameworks appear only as labelled examples.

**Editions.** Editions are those current when this edition of the handbook was written. Frameworks and standards are revised regularly, and regulations are amended; check the current edition before relying on a specific clause, and record the edition used in the architecture repository, as the Document Control review cycle requires.

<a id="sec_g_1"></a>

## G.1 Enterprise Architecture Frameworks and Architecture Standards

<a id="tbl-g-1"></a>



Table G.1: Enterprise architecture frameworks and architecture standards

| Reference | Issuer and edition | Use in enterprise architecture | See |
|:---|:---|:---|:---|
| <span data-source="togaf-10-fundamental-content">TOGAF Standard</span> | The Open Group, 10th Edition (Fundamental Content and Series Guides) | Method (ADM), content framework and guidance for building and running an EA capability | Sections <a href="../chapters/ch03-enterprise-architecture-frameworks.md#sec-togaf-adm">3.1</a> and <a href="../chapters/ch03-enterprise-architecture-frameworks.md#sec-tailoring-adm">3.2</a> |
| <span data-source="zachman-zachman-framework-enterprise">Zachman Framework</span> | John A. Zachman, ontology published since 1987 | Classification of enterprise descriptions by perspective and interrogative; completeness check for the repository | <a href="../chapters/ch03-enterprise-architecture-frameworks.md#sec-zachman">Section 3.3</a> |
| <span data-source="omb-2013-feaf-2">FEAF</span> | US Office of Management and Budget, version 2 | Government EA framework with consolidated reference models | <a href="../chapters/ch03-enterprise-architecture-frameworks.md#sec-government-defense-frameworks">Section 3.4</a> |
| <span data-source="dodaf-2-02">DoDAF</span> and <span data-source="nato-architecture-framework-4">NAF</span> | US Department of Defense, DoDAF 2.02; NATO, NAF version 4 | Viewpoint-based frameworks for defence and complex capability programmes | <a href="../chapters/ch03-enterprise-architecture-frameworks.md#sec-government-defense-frameworks">Section 3.4</a> |
| UAF | Object Management Group, <span data-source="omg-uaf">Unified Architecture Framework</span> | Model-based framework that unifies defence and industry viewpoints | <a href="../chapters/ch03-enterprise-architecture-frameworks.md#sec-government-defense-frameworks">Section 3.4</a> |
| <span data-source="iso-iec-ieee-42010">ISO/IEC/IEEE 42010</span> | ISO/IEC/IEEE, 2022 | Architecture description: stakeholders, concerns, viewpoints, views and correspondences | Sections <a href="../chapters/ch03-enterprise-architecture-frameworks.md#sec-iso-architecture-standards">3.5</a> and <a href="../chapters/ch05-modelling-and-architecture-repository.md#sec-viewpoints-communication">5.3</a> |
| <span data-source="iso-iec-ieee-42020">ISO/IEC/IEEE 42020</span> | ISO/IEC/IEEE, 2019 | Architecture processes: governance, management, conceptualization, evaluation and elaboration | <a href="../chapters/ch03-enterprise-architecture-frameworks.md#sec-iso-architecture-standards">Section 3.5</a> |
| <span data-source="iso-iec-ieee-42030">ISO/IEC/IEEE 42030</span> | ISO/IEC/IEEE, 2019 | Architecture evaluation framework | <a href="../chapters/ch03-enterprise-architecture-frameworks.md#sec-iso-architecture-standards">Section 3.5</a> |
| <span data-source="archimate-3-2">ArchiMate</span> | The Open Group, 3.2 and 4 | Modelling language for enterprise architecture across business, application and technology layers | <a href="../chapters/ch05-modelling-and-architecture-repository.md#sec-archimate">Section 5.2</a> |
| ACMM | US Department of Commerce, Architecture Capability Maturity Model | Maturity assessment of the EA practice | <a href="../chapters/ch21-measuring-enterprise-architecture.md#sec-ea-maturity">Section 21.1</a> |



<a id="sec_g_2"></a>

## G.2 IT Governance, Service Management and IT Management

<a id="tbl-g-2"></a>



Table G.2: IT governance, service management and IT management references

| Reference | Issuer and edition | Use in enterprise architecture | See |
|:---|:---|:---|:---|
| <span data-source="iso-iec-38500">ISO/IEC 38500</span> | ISO/IEC, 2024 | Principles for the governance of IT by the governing body; frames the board’s role in architecture decisions | <a href="../chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-it-governance-frameworks">Section 4.1</a> |
| <span data-source="isaca-2018-cobit-2019-framework">COBIT</span> | ISACA, COBIT 2019 | Governance and management objectives; APO03 *Managed Enterprise Architecture* and capability levels | Sections <a href="../chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-it-governance-frameworks">4.1</a> and <a href="../chapters/ch21-measuring-enterprise-architecture.md#sec-ea-maturity">21.1</a> |
| ITIL | AXELOS/PeopleCert, <span data-source="axelos-itil-4">ITIL 4</span> and <span data-source="peoplecert-2026-itil-5">ITIL (Version 5)</span> | Service value system and practices; architecture management practice; link to change and configuration | Sections <a href="../chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-service-management-frameworks">4.2</a> and <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-governance-integration">18.5</a> |
| <span data-source="iso-iec-20000-1">ISO/IEC 20000-1</span> | ISO/IEC, 2018 | Certifiable service management system requirements | <a href="../chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-service-management-frameworks">Section 4.2</a> |
| <span data-source="it4it-3-0-1">IT4IT</span> | The Open Group, version 3.0.1 | Reference architecture for the IT value chain and its tools | <a href="../chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-it4it">Section 4.3</a> |
| ISO 9001 | ISO, quality management systems | Quality management system that architecture processes may need to fit into | <a href="../chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-service-management-frameworks">Section 4.2</a> |



<a id="sec_g_3"></a>

## G.3 Portfolio, Programme and Agile Frameworks

<a id="tbl-g-3"></a>



Table G.3: Portfolio, programme and agile frameworks

| Reference | Issuer and edition | Use in enterprise architecture | See |
|:---|:---|:---|:---|
| SAFe | Scaled Agile, Inc., <span data-source="safe-ai-native">AI-Native SAFe</span> (2026) | Scaled agile delivery; enterprise architect role, architectural runway and lean portfolio management | Sections <a href="../chapters/ch02-enterprise-architecture-practice.md#sec-ea-agile-product">2.5</a>, <a href="../chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-scaled-agile-lpm">4.4</a> and <a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-funding-models">17.5</a> |
| <span data-source="pmi-2025-pmbok-guide-8">PMBOK Guide</span> | Project Management Institute, 7th and 8th editions | Project management principles and performance domains | <a href="../chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-programme-project-management">Section 4.5</a> |
| <span data-source="peoplecert-2023-prince2-7">PRINCE2</span> | PeopleCert, 7th edition | Project management method with stages and tolerances | <a href="../chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-programme-project-management">Section 4.5</a> |
| <span data-source="axelos-2020-msp-5">MSP</span> | AXELOS, *Managing Successful Programmes*, 5th edition | Programme management by tranches and benefits; aligns transition architectures with tranches | Sections <a href="../chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-programme-project-management">4.5</a> and <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-transition-architectures">16.4</a> |
| Lean portfolio management | Good practice, described in SAFe and elsewhere | Funding value streams, limiting work in progress and lean business cases | Sections <a href="../chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-scaled-agile-lpm">4.4</a> and <a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-funding-models">17.5</a> |



<a id="sec_g_4"></a>

## G.4 Bodies of Knowledge and Modelling Notations

<a id="tbl-g-4"></a>



Table G.4: Bodies of knowledge and modelling notations

| Reference | Issuer and edition | Use in enterprise architecture | See |
|:---|:---|:---|:---|
| <span data-source="business-architecture-guild-business-architecture-body">BIZBOK Guide</span> | Business Architecture Guild | Business architecture practice: capabilities, value streams, information and organization mapping | Sections <a href="../chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-bodies-of-knowledge">4.6</a> and <a href="../chapters/ch09-value-streams-processes-and-organization.md#sec-value-streams">9.1</a> |
| <span data-source="iiba-2015-business-analysis-body">BABOK Guide</span> | IIBA, version 3 | Business analysis practice and techniques | <a href="../chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-bodies-of-knowledge">Section 4.6</a> |
| <span data-source="dama-international-2017-dama-dmbok-data">DAMA-DMBOK</span> | DAMA International, 2nd edition | Data management knowledge areas and data governance | Sections <a href="../chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-bodies-of-knowledge">4.6</a> and <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-data-governance">10.5</a> |
| <span data-source="object-management-group-business-process-model">BPMN</span> and <span data-source="object-management-group-decision-model-notation">DMN</span> | Object Management Group | Notations for business processes and decisions | Sections <a href="../chapters/ch05-modelling-and-architecture-repository.md#sec-archimate">5.2</a> and <a href="../chapters/ch09-value-streams-processes-and-organization.md#sec-process-architecture">9.3</a> |
| <span data-source="object-management-group-business-motivation-model">BMM</span> | Object Management Group, Business Motivation Model | Concepts for ends, means and influencers behind the motivation model | <a href="../chapters/ch07-strategy-and-business-motivation.md#sec-motivation-modelling">Section 7.2</a> |
| <span data-source="brown-c4-model-visualising">C4 model</span> | Simon Brown, good practice | Lightweight diagrams for systems and containers, used to connect enterprise and team descriptions | <a href="../chapters/ch05-modelling-and-architecture-repository.md#sec-models-as-code">Section 5.6</a> |



<a id="sec_g_5"></a>

## G.5 Industry Reference Models

<a id="tbl-g-5"></a>



Table G.5: Industry reference models

| Reference | Issuer and edition | Use in enterprise architecture | See |
|:---|:---|:---|:---|
| <span data-source="apqc-process-classification-framework">APQC Process Classification Framework</span> | APQC, cross-industry and retail versions | Process taxonomy for process architecture and benchmarking | Sections <a href="../chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-industry-reference-models">4.7</a> and <a href="../chapters/ch09-value-streams-processes-and-organization.md#sec-process-architecture">9.3</a> |
| <span data-source="omg-arts-retail-standards">ARTS</span> | Object Management Group, Association for Retail Technology Standards | Retail data and process models used as a starting point for the information model | <a href="../chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-industry-reference-models">Section 4.7</a> |
| <span data-source="bian-banking-industry-architecture">BIAN</span> | Banking Industry Architecture Network, Service Landscape | Reference service domains for banking | <a href="../chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-industry-reference-models">Section 4.7</a> |
| <span data-source="tm-forum-open-digital-architecture">TM Forum Open Digital Architecture</span> | TM Forum | Reference architecture and APIs for telecommunications | <a href="../chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-industry-reference-models">Section 4.7</a> |



<a id="sec_g_6"></a>

## G.6 Security, Risk and Resilience

<a id="tbl-g-6"></a>



Table G.6: Security, risk and resilience references

| Reference | Issuer and edition | Use in enterprise architecture | See |
|:---|:---|:---|:---|
| <span data-source="sherwood-2005-enterprise-security-architecture">SABSA</span> | The SABSA Institute | Business-driven security architecture and business attribute profiling | <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-sabsa">Section 15.1</a> |
| <span data-source="iso-31000">ISO 31000</span> | ISO, 2018 | Risk management principles and process; link between architecture and enterprise risk | <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-risk-management">Section 15.2</a> |
| <span data-source="iso-iec-27001">ISO/IEC 27001</span> | ISO/IEC, 2022 | Information security management system; host for the common control framework | Sections <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-control-frameworks">15.5</a> and <a href="../chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-ai-governance">22.3</a> |
| <span data-source="nist-csf-2">NIST Cybersecurity Framework</span> | NIST, CSF 2.0, 2024 | Outcome-based cybersecurity framework used to structure capabilities and controls | <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-control-frameworks">Section 15.5</a> |
| <span data-source="nist-sp-800-207">NIST SP 800-207</span> | NIST, 2020 | Zero trust architecture | <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-zero-trust">Section 15.3</a> |
| CISA <span data-source="cisa-zero-trust-maturity-model-2">Zero Trust Maturity Model</span> | CISA, version 2.0, 2023 | Pillars and maturity stages for planning zero trust | <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-zero-trust">Section 15.3</a> |
| <span data-source="pci-dss-4-0-1">PCI DSS</span> | PCI Security Standards Council | Payment card security requirements; drives scoping and segmentation decisions | <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-control-frameworks">Section 15.5</a> |
| <span data-source="iso-22301">ISO 22301</span> | ISO, 2019 | Business continuity management system | <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-operational-resilience">Section 15.6</a> |



<a id="sec_g_7"></a>

## G.7 Data, Privacy and Artificial Intelligence

<a id="tbl-g-7"></a>



Table G.7: Data, privacy and AI references

| Reference | Issuer and edition | Use in enterprise architecture | See |
|:---|:---|:---|:---|
| <span data-source="iso-iec-27701">ISO/IEC 27701</span> | ISO/IEC | Privacy information management extending the security management system | <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-privacy-data-ethics">Section 10.6</a> |
| <span data-source="iso-iec-42001">ISO/IEC 42001</span> | ISO/IEC, 2023 | AI management system; the reference retailer aligned its AI management system to it | <a href="../chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-ai-governance">Section 22.3</a> |
| <span data-source="iso-iec-23894">ISO/IEC 23894</span> | ISO/IEC, 2023 | Guidance on AI risk management | <a href="../chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-ai-governance">Section 22.3</a> |
| <span data-source="iso-iec-42005">ISO/IEC 42005</span> | ISO/IEC, 2025 | AI system impact assessment | <a href="../chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-ai-governance">Section 22.3</a> |
| <span data-source="nist-2023-artificial-intelligence-risk">NIST AI RMF</span> | NIST, AI 100-1, 2023, with the <span data-source="nist-2024-artificial-intelligence-risk">Generative AI Profile</span>, AI 600-1, 2024 | Functions and practices for managing AI risk | <a href="../chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-ai-governance">Section 22.3</a> |
| <span data-source="dehghani-2022-data-mesh-delivering">Data mesh principles</span> | Good practice | Domain ownership, data as a product, self-serve platform and federated governance | <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-data-strategy-products">Section 10.3</a> |



<a id="sec_g_8"></a>

## G.8 Cloud, Cost, Sustainability and Accessibility

<a id="tbl-g-8"></a>



Table G.8: Cloud, cost, sustainability and accessibility references

| Reference | Issuer and edition | Use in enterprise architecture | See |
|:---|:---|:---|:---|
| Cloud adoption frameworks | Cloud providers, labelled examples: the <span data-source="aws-cloud-adoption-framework">AWS Cloud Adoption Framework</span>, the <span data-source="google-cloud-adoption-framework">Google Cloud Adoption Framework</span> and the <span data-source="microsoft-cloud-adoption-framework">Microsoft Cloud Adoption Framework</span> | Structure for cloud strategy, landing zones and operating model | <a href="../chapters/ch14-cloud-and-platform-strategy.md#sec-landing-zones">Section 14.2</a> |
| <span data-source="finops-framework">FinOps Framework</span> | FinOps Foundation | Principles, phases and capabilities of cloud financial management | <a href="../chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-financial-management">Section 14.5</a> |
| <span data-source="ghg-protocol-corporate-standard">GHG Protocol</span> | World Resources Institute and WBCSD | Corporate greenhouse gas accounting, scopes 1 to 3 | <a href="../chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-sustainability-reporting">Section 23.1</a> |
| <span data-source="iso-iec-21031">ISO/IEC 21031</span> (SCI) | ISO/IEC, 2024; Green Software Foundation | Software carbon intensity per functional unit | <a href="../chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-green-it">Section 23.2</a> |
| ESRS | European Commission, European Sustainability Reporting Standards | Content of sustainability statements under the <span data-source="eu-directive-2022-2464">CSRD</span> | <a href="../chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-sustainability-reporting">Section 23.1</a> |
| <span data-source="w3c-2023-web-content-accessibility">WCAG</span> | W3C, version 2.2, 2023 | Accessibility success criteria; the reference retailer adopted level AA as an enterprise standard | <a href="../chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-accessibility-inclusion">Section 23.4</a> |
| <span data-source="etsi-2026-en-301-549">EN 301 549</span> | ETSI/CEN/CENELEC | Harmonized European accessibility requirements for ICT products and services | <a href="../chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-accessibility-inclusion">Section 23.4</a> |



<a id="sec_g_9"></a>

## G.9 Regulations

Regulations are binding only where they apply. The book uses European Union law as its main example because the reference retailer operates in the EU; enterprises elsewhere should map the same architecture concerns to their own jurisdictions.

<a id="tbl-g-9"></a>



Table G.9: Regulations used as examples

| Reference | Issuer and edition | Use in enterprise architecture | See |
|:---|:---|:---|:---|
| <span data-source="eu-regulation-2016-679">GDPR</span> | Regulation (EU) 2016/679 | Lawful processing, data protection by design, personal data inventory | Sections <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-privacy-data-ethics">10.6</a> and <a href="../chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-responsible-technology">23.3</a> |
| AI Act | <span data-source="eu-regulation-2024-1689">Regulation (EU) 2024/1689</span>, as amended by Regulation (EU) 2026/1744 | Risk-based obligations for AI providers and deployers; drives the AI inventory and risk tiers | <a href="../chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-ai-governance">Section 22.3</a> |
| DORA | <span data-source="eu-regulation-2022-2554">Regulation (EU) 2022/2554</span> | Digital operational resilience for financial entities; reference for resilience practices and third-party risk | Sections <a href="../chapters/ch14-cloud-and-platform-strategy.md#sec-multicloud-sovereignty-exit">14.3</a> and <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec_15_8">15.8</a> |
| <span data-source="eu-regulation-2023-2854">Data Act</span> | Regulation (EU) 2023/2854 | Data access and cloud switching obligations; no switching charges from 12 January 2027; informs exit planning | <a href="../chapters/ch14-cloud-and-platform-strategy.md#sec-multicloud-sovereignty-exit">Section 14.3</a> |
| <span data-source="eu-regulation-2024-1781">Ecodesign for Sustainable Products Regulation</span> | Regulation (EU) 2024/1781; registry operational since 20 July 2026 | Digital product passports by product group, through delegated acts | <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec_10_4_5">Section 10.4.5</a> |
| Batteries Regulation | <span data-source="eu-regulation-2023-1542">Regulation (EU) 2023/1542</span>; battery passport from 18 February 2027 | First mandatory product passport | <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec_10_4_5">Section 10.4.5</a> |
| CSRD | <span data-source="eu-directive-2022-2464">Directive (EU) 2022/2464</span>, as amended by Directive (EU) 2026/470 | Sustainability reporting scope and timing; drives the sustainability data product | <a href="../chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-sustainability-reporting">Section 23.1</a> |
| <span data-source="eu-directive-2019-882">European Accessibility Act</span> | Directive (EU) 2019/882 | Accessibility requirements for products and services, applicable since 28 June 2025 | <a href="../chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-accessibility-inclusion">Section 23.4</a> |



<a id="sec_g_10"></a>

## G.10 Good Practices and Techniques

These are widely used techniques without a single formal owner. They are listed because the book relies on them and readers often look for a canonical source.

<a id="tbl-g-10"></a>



Table G.10: Good practices and techniques

| Practice | Source | Use in enterprise architecture | See |
|:---|:---|:---|:---|
| <span data-source="osterwalder-2010-business-model-generation">Business Model Canvas</span> | Osterwalder and Pigneur | One-page view of how the business creates and captures value | <a href="../chapters/ch07-strategy-and-business-motivation.md#sec-business-model-ecosystem">Section 7.3</a> |
| <span data-source="wardley-wardley-maps">Wardley mapping</span> | Simon Wardley | Positioning components by evolution to inform build, buy and outsource choices | <a href="../chapters/ch07-strategy-and-business-motivation.md#sec-strategic-analysis">Section 7.4</a> |
| Capability-based planning | Good practice, described in the <span data-source="togaf-10-series-guides">TOGAF Series Guides</span> and BIZBOK | Planning investment by capability gaps | <a href="../chapters/ch08-business-capability-modelling.md#sec-capability-based-planning">Section 8.4</a> |
| Value stream mapping | Lean practice | Finding delay and waste in end-to-end flow | <a href="../chapters/ch09-value-streams-processes-and-organization.md#sec-value-stream-mapping">Section 9.2</a> |
| TIME portfolio classification | Good practice | Tolerate, invest, migrate and eliminate dispositions for applications | <a href="../chapters/ch11-application-portfolio-management.md#sec-business-technical-fit">Section 11.2</a> |
| <span data-source="thoughtworks-2026-technology-radar">Technology radar</span> | Good practice | Adopt, trial, assess and hold rings for technology choices | <a href="../chapters/ch13-technology-architecture-and-standards.md#sec-standards-catalogue-radar">Section 13.2</a> |
| <span data-source="nygard-2011-documenting-architecture-decisions">Architecture decision records</span> | Good practice | Recording significant decisions with context and consequences | <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-federated-governance">Section 18.4</a> |
| Policy as code | Good practice | Expressing standards as automated checks | <a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-guardrails-paved-roads">Section 6.4</a> |
| <span data-source="skelton-2025-team-topologies-organizing">Team Topologies</span> | Skelton and Pais | Team types and interaction modes for aligning teams with architecture | <a href="../chapters/ch20-operating-model-and-organization-design.md#sec-team-structures">Section 20.3</a> |
| <span data-source="dora-research-program">DORA</span> software delivery measures | DORA research programme; *Accelerate* | Throughput and stability measures of delivery performance | <a href="../chapters/ch21-measuring-enterprise-architecture.md#sec-delivery-flow-measures">Section 21.3</a> |
| <span data-source="kersten-2018-project-product">Flow metrics</span> | Good practice, described in *Project to Product* | Flow time, load, efficiency and distribution of work | <a href="../chapters/ch21-measuring-enterprise-architecture.md#sec-delivery-flow-measures">Section 21.3</a> |
| <span data-source="hiatt-2006-adkar-model-change">ADKAR</span> | Prosci | Individual change model used in adoption planning | <a href="../chapters/ch19-enterprise-transformation-and-modernization.md#sec-change-adoption">Section 19.4</a> |



<a id="sec_g_11"></a>

## G.11 Keeping the Catalogue Current

An enterprise should maintain its own version of this catalogue in the architecture repository, with one entry per reference that the practice relies on. Record for each entry the edition adopted, the owner who watches for new editions, the principles, policies and standards that depend on it, and the date of the last review. When a new edition or an amendment is published, the owner assesses the impact and raises a change to the dependent standards through the standard lifecycle (<a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-standard-lifecycle">Section 6.3</a>); regulatory changes follow the route for responding to regulatory change (<a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-standard-lifecycle">Section 6.3</a>). Retire an entry when no standard or practice depends on it any longer.

Solution-level standards, such as interface specifications and security requirement baselines for one solution, are listed in the *Solutions Architecture Handbook*, [Appendix F](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/appendices/appendix-f-security-requirements-baseline.md) and [Appendix G](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/appendices/appendix-g-security-reference.md). Software-level standards and guidelines are in the *Software Architecture Handbook*, [Appendix G](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/appendices/appendix-g-standards-guidelines.md).

---

← [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) · [Contents](../../README.md) · [Appendix H — Glossary of Terms and Acronyms](appendix-h-glossary.md) →
