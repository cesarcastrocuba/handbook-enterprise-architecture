← [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) · [Contents](../../README.md) · [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) →

<a id="sec_app_d"></a>

# Appendix D — EA Governance and Assurance Checklist

This appendix turns the governance guidance of the book into checklists that a design authority, a domain council or an assurance reviewer can apply. It has two kinds of checklist. The initiative checklists (<a href="#sec_d_2">D.2</a> to <a href="#sec_d_8">D.8</a>) are applied to a proposal, a brief or a design before and during delivery. The practice checklists (<a href="#sec_d_9">D.9</a> and <a href="#sec_d_10">D.10</a>) are applied to the enterprise architecture function itself, once a year or when the governance model changes. Each item names the evidence a reviewer should see and the section where the topic is explained.

**How to use the checklists.** Select the items by review tier, not by habit. A tier 3 initiative, which stays on the paved roads and inside existing standards, is checked automatically or by self-assessment against the items marked as guardrails; a tier 2 initiative is reviewed by the domain council against the items that apply to its scope; a tier 1 initiative is reviewed by the design authority against every applicable section (<a href="../chapters/ch18-enterprise-architecture-governance.md#sec-compliance-reviews">Section 18.2</a>). Record the result of each item as met, not met with a remediation, accepted as an exception with a dispensation reference, or not applicable with the reason. An item answered “met” without evidence is not met.

**Combined reviews.** The reference retailer combined its architecture and security checklists into one review so that a team answers each question once (<a href="../chapters/ch18-enterprise-architecture-governance.md#sec-governance-worked-example">Section 18.7</a>). The checklists below are written to support that: items owned by security, privacy, resilience or finance are marked with the function that signs them off, and a review that has already been carried out by that function is cited rather than repeated.

<a id="sec_d_1"></a>

## D.1 Review Tiers and Triage

Triage decides how much governance an initiative receives. It should take minutes, use published criteria and be repeatable by any architect (Sections <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-governance-structures">18.1</a> and <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-federated-governance">18.4</a>).

<a id="tbl-d-1"></a>



Table D.1: Triage criteria for architecture review tiers

| Triage question | Tier 1 if | Tier 2 if | Tier 3 if |
|:---|:---|:---|:---|
| Does it change an important business service or its tolerance? | Yes | Indirectly, through a dependency | No |
| Does it introduce a technology, platform or supplier not on the standards catalogue? | Yes, strategic or hard to reverse | Yes, contained in one domain | No |
| Does it cross domain boundaries or change a shared data product, API product or event stream? | Across three or more domains | Across two domains | Within one domain |
| Does it process personal, payment or regulated data in a new way? | New category or new regulated processing | New use of an existing category | No change |
| Does it require an exception to a principle or a mandatory standard? | Principle or more than one standard | One standard | None |
| What is the investment or contract value? | Above the board threshold | Above the domain threshold | Below both |
| Does it use or deploy an AI system above minimal risk? | High-risk or elevated with customer impact | Elevated, internal | Minimal or none |



The highest tier triggered by any question applies. The thresholds are set by the enterprise architecture board and published with the decision rights matrix; at the reference retailer about 11% of initiatives were tier 1, 31% tier 2 and 58% tier 3 (<a href="../chapters/ch18-enterprise-architecture-governance.md#sec-governance-worked-example">Section 18.7</a>).

<a id="sec_d_2"></a>

## D.2 Strategy and Motivation

These items check that an initiative is anchored in the strategy and that its outcomes can be measured (Chapters <a href="../chapters/ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">7</a> and <a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-investment-value">17</a>).

<a id="tbl-d-2"></a>



Table D.2: Strategy and motivation checklist

| Check | Evidence | See |
|:---|:---|:---|
| The initiative traces to at least one goal and outcome in the motivation model | Repository links from the brief to goals and outcomes | <a href="../chapters/ch07-strategy-and-business-motivation.md#sec-motivation-modelling">Section 7.2</a> |
| Measurable outcomes have a baseline, a target and an owner | Benefits profile or outcome register entry | <a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-value-realization">Section 17.3</a> |
| The initiative is consistent with the guiding choices, including what the enterprise decided not to do | Statement in the brief; design authority confirmation | <a href="../chapters/ch07-strategy-and-business-motivation.md#sec-strategy-to-architecture">Section 7.1</a> |
| Stakeholders and their concerns are identified, and conflicting concerns are resolved or escalated | Stakeholder map; record of resolution | <a href="../chapters/ch07-strategy-and-business-motivation.md#sec-architecture-vision">Section 7.5</a> |
| The business case includes the architecture section: options, target fit, dependencies, TCO and exit | Business case architecture content | Sections <a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-business-cases">17.1</a> and <a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-total-cost-ownership">17.4</a> |
| Alternatives were considered, including doing nothing and reusing an existing capability | Options appraisal | <a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-business-cases">Section 17.1</a> |



<a id="sec_d_3"></a>

## D.3 Business Architecture

These items check that the change is expressed in the language of capabilities and value, so that it can be compared with other investments (Chapters <a href="../chapters/ch08-business-capability-modelling.md#sec-business-capability-modelling">8</a> and <a href="../chapters/ch09-value-streams-processes-and-organization.md#sec-value-streams-processes-organization">9</a>).

<a id="tbl-d-3"></a>



Table D.3: Business architecture checklist

| Check | Evidence | See |
|:---|:---|:---|
| The capabilities affected are identified on the enterprise capability map at level 2 or below | Capability references in the brief | <a href="../chapters/ch08-business-capability-modelling.md#sec-building-a-capability-map">Section 8.2</a> |
| The target maturity of each affected capability is stated and consistent with the capability plan | Heat map or capability assessment extract | Sections <a href="../chapters/ch08-business-capability-modelling.md#sec-capability-assessment">8.3</a> and <a href="../chapters/ch08-business-capability-modelling.md#sec-capability-based-planning">8.4</a> |
| Differentiating capabilities are built or tailored; commodity capabilities use standard products | Sourcing rationale | Sections <a href="../chapters/ch08-business-capability-modelling.md#sec-capability-based-planning">8.4</a> and <a href="../chapters/ch20-operating-model-and-organization-design.md#sec-sourcing-ecosystems">20.4</a> |
| The value streams and stages affected are identified, with expected flow improvements | Value stream map; flow measures | Sections <a href="../chapters/ch09-value-streams-processes-and-organization.md#sec-value-streams">9.1</a> and <a href="../chapters/ch09-value-streams-processes-and-organization.md#sec-value-stream-mapping">9.2</a> |
| Organizational impact is mapped: units, roles and process owners affected | Organization map; change impact assessment | Sections <a href="../chapters/ch09-value-streams-processes-and-organization.md#sec-organization-mapping">9.4</a> and <a href="../chapters/ch19-enterprise-transformation-and-modernization.md#sec-change-adoption">19.4</a> |
| Customer journey and channel impact is assessed for omnichannel consistency | Journey map | <a href="../chapters/ch09-value-streams-processes-and-organization.md#sec-customer-journeys">Section 9.5</a> |
| Capability boundaries align with the domain and bounded-context boundaries used by delivery teams | Domain map; context map from the solution design | <a href="../chapters/ch08-business-capability-modelling.md#sec-capabilities-domains">Section 8.5</a> |



<a id="sec_d_4"></a>

## D.4 Information and Data

These items check ownership, quality and lawful use of data before integration and analytics are designed (<a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">Chapter 10</a>).

<a id="tbl-d-4"></a>



Table D.4: Information and data checklist

| Check | Evidence | See |
|:---|:---|:---|
| Every business concept used is defined in the enterprise information model, or a new definition is proposed | Information model references | <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-model">Section 10.1</a> |
| Each data set has an owning data domain and a named data owner | Domain assignment in the repository | <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-data-domains-ownership">Section 10.2</a> |
| Shared data is published as a data product with an owner, a contract and service levels for freshness and completeness | Data product descriptor | <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-data-strategy-products">Section 10.3</a> |
| Master and reference data are consumed from the authoritative source; no new copies are mastered | Master data source declaration | <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-master-reference-data">Section 10.4</a> |
| Critical data elements affected have quality rules and monitoring | Data quality rules; dashboard | <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-data-governance">Section 10.5</a> |
| Personal data processing has a lawful basis, a privacy impact assessment where required and retention rules. *Privacy sign-off.* | Privacy assessment reference | <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-privacy-data-ethics">Section 10.6</a> |
| Data ethics questions, such as profiling or differential treatment, were reviewed | Ethics panel record or statement that none apply | Sections <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-privacy-data-ethics">10.6</a> and <a href="../chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-responsible-technology">23.3</a> |
| Analytics and reporting use the approved data platform rather than a new store | Platform selection | <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-data-platform-portfolio">Section 10.7</a> |



<a id="sec_d_5"></a>

## D.5 Applications and Integration

These items prevent the portfolio from growing by accident and keep integration on governed paths (Chapters <a href="../chapters/ch11-application-portfolio-management.md#sec-application-portfolio-management">11</a> and <a href="../chapters/ch12-enterprise-integration-and-api-strategy.md#sec-enterprise-integration-api">12</a>).

<a id="tbl-d-5"></a>



Table D.5: Applications and integration checklist

| Check | Evidence | See |
|:---|:---|:---|
| New applications are registered in the inventory with the mandatory attributes and a shared application identifier | Repository entry | Sections <a href="../chapters/ch05-modelling-and-architecture-repository.md#sec-repository-inventories">5.4</a> and <a href="../chapters/ch11-application-portfolio-management.md#sec-application-inventory">11.1</a> |
| The initiative reuses an existing application where one already supports the capability, or explains why not | Overlap analysis | Sections <a href="../chapters/ch11-application-portfolio-management.md#sec-business-technical-fit">11.2</a> and <a href="../chapters/ch11-application-portfolio-management.md#sec-portfolio-rationalization">11.3</a> |
| Applications replaced or reduced are named, with a decommissioning date and budget | Decommissioning plan | Sections <a href="../chapters/ch11-application-portfolio-management.md#sec-portfolio-rationalization">11.3</a> and <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-migration-planning">16.6</a> |
| SaaS products pass the SaaS onboarding checks: identity, data location, exit, contract | SaaS assessment | <a href="../chapters/ch11-application-portfolio-management.md#sec-saas-shadow-it">Section 11.5</a> |
| Integration uses the approved styles and platforms; no new point-to-point interfaces to systems of record | Interface list with style and platform | <a href="../chapters/ch12-enterprise-integration-and-api-strategy.md#sec-integration-styles">Section 12.2</a> |
| New APIs are designed as API products with owners, versioning and consumers registered | API product record | <a href="../chapters/ch12-enterprise-integration-and-api-strategy.md#sec-api-strategy">Section 12.3</a> |
| Events published to the backbone follow the event naming, schema and retention standards | Event stream registration | <a href="../chapters/ch12-enterprise-integration-and-api-strategy.md#sec-event-backbone">Section 12.4</a> |
| Partner and ecosystem integrations use the partner onboarding pattern and security controls | Partner integration design | <a href="../chapters/ch12-enterprise-integration-and-api-strategy.md#sec-partner-integration">Section 12.6</a> |



<a id="sec_d_6"></a>

## D.6 Technology, Cloud and Platforms

These items keep technology choices within the reference model and the lifecycle policy (Chapters <a href="../chapters/ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards">13</a> and <a href="../chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy">14</a>).

<a id="tbl-d-6"></a>



Table D.6: Technology, cloud and platforms checklist

| Check | Evidence | See |
|:---|:---|:---|
| Every technology used is on the standards catalogue at an adopt or trial status, or an exception is requested | Bill of technologies | Sections <a href="../chapters/ch13-technology-architecture-and-standards.md#sec-technology-reference-model">13.1</a> and <a href="../chapters/ch13-technology-architecture-and-standards.md#sec-standards-catalogue-radar">13.2</a> |
| No technology is used beyond its lifecycle end date within the initiative’s horizon | Lifecycle check | <a href="../chapters/ch13-technology-architecture-and-standards.md#sec-technology-lifecycle">Section 13.3</a> |
| Hosting follows the hosting strategy and placement criteria | Placement decision | Sections <a href="../chapters/ch13-technology-architecture-and-standards.md#sec-hosting-infrastructure">13.5</a> and <a href="../chapters/ch14-cloud-and-platform-strategy.md#sec-enterprise-cloud-strategy">14.1</a> |
| Cloud workloads are deployed into an approved landing zone with mandatory tags | Account and tagging evidence | Sections <a href="../chapters/ch14-cloud-and-platform-strategy.md#sec-landing-zones">14.2</a> and <a href="../chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-financial-management">14.5</a> |
| Exit and portability are assessed for strategic cloud services; an exit plan exists for important services | Exit assessment | <a href="../chapters/ch14-cloud-and-platform-strategy.md#sec-multicloud-sovereignty-exit">Section 14.3</a> |
| Platform capabilities are consumed from the platform portfolio rather than rebuilt | Platform usage statement | <a href="../chapters/ch14-cloud-and-platform-strategy.md#sec-platform-portfolio">Section 14.4</a> |
| Technical debt created or retired is recorded at portfolio level | Debt register entries | <a href="../chapters/ch13-technology-architecture-and-standards.md#sec-portfolio-technical-debt">Section 13.6</a> |
| Cost per unit of business volume is estimated and a cost owner is named | Cost model; FinOps owner | Sections <a href="../chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-financial-management">14.5</a> and <a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-total-cost-ownership">17.4</a> |



<a id="sec_d_7"></a>

## D.7 Security, Risk and Resilience

These items are owned jointly with security, risk and resilience functions. The architecture review checks that they were addressed; the owning function signs them off (<a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">Chapter 15</a>).

<a id="tbl-d-7"></a>



Table D.7: Security, risk and resilience checklist

| Check | Evidence | See |
|:---|:---|:---|
| Security requirements are derived from business attributes and risk, not only from a control list. *Security sign-off.* | Security requirements and traceability | <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-sabsa">Section 15.1</a> |
| Technology risks are recorded in the enterprise risk repository with owners and treatments | Risk entries | <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-risk-management">Section 15.2</a> |
| Access follows zero-trust principles: strong identity, least privilege, segmented access | Access design | <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-zero-trust">Section 15.3</a> |
| Workforce and customer identities use the enterprise identity services; no new directories | Identity integration | <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-identity-capability">Section 15.4</a> |
| Applicable controls are mapped and evidence is automated where possible | Control mapping; evidence sources | <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-control-frameworks">Section 15.5</a> |
| Impact on important business services is assessed, including tolerances and severe-but-plausible scenarios. *Resilience sign-off.* | Service mapping; scenario test plan | <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-operational-resilience">Section 15.6</a> |
| Third-party and supplier dependencies are mapped for important services | Supplier map | Sections <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-operational-resilience">15.6</a> and <a href="../chapters/ch20-operating-model-and-organization-design.md#sec-sourcing-ecosystems">20.4</a> |
| Payment scope impact is assessed and minimized | Scope statement | <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-control-frameworks">Section 15.5</a> |



<a id="sec_d_8"></a>

## D.8 Roadmap, Transition and Investment

These items check that the change fits the roadmap and can be delivered and absorbed (Chapters <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">16</a>, <a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-investment-value">17</a> and <a href="../chapters/ch19-enterprise-transformation-and-modernization.md#sec-transformation-modernization">19</a>).

<a id="tbl-d-8"></a>



Table D.8: Roadmap, transition and investment checklist

| Check | Evidence | See |
|:---|:---|:---|
| The initiative maps to work packages on the enterprise roadmap and to the transition architecture it contributes to | Roadmap reference | Sections <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-work-packages">16.3</a> and <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-transition-architectures">16.4</a> |
| Dependencies on other initiatives and platforms are on the dependency map, with critical-path items flagged | Dependency map | <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-work-packages">Section 16.3</a> |
| Temporary bridges and coexistence arrangements have an owner and a removal date | Bridge register | <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-migration-planning">Section 16.6</a> |
| Migration approach, cutover, rollback and freeze periods are planned | Migration plan | <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-migration-planning">Section 16.6</a> |
| Funding model fits the work: product funding for persistent capability, project funding for bounded change | Funding decision | <a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-funding-models">Section 17.5</a> |
| Benefits tracking is set up and the first review date is scheduled | Benefits tracking plan | <a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-value-realization">Section 17.3</a> |
| Change load on affected roles is assessed against other changes landing in the same period | Change calendar | <a href="../chapters/ch19-enterprise-transformation-and-modernization.md#sec-change-adoption">Section 19.4</a> |
| Team ownership after delivery is clear and within the team’s cognitive load | Ownership record | Sections <a href="../chapters/ch20-operating-model-and-organization-design.md#sec-product-orientation">20.2</a> and <a href="../chapters/ch20-operating-model-and-organization-design.md#sec-team-structures">20.3</a> |



<a id="sec_d_9"></a>

## D.9 AI, Sustainability and Accessibility

These items apply to initiatives that use AI, change the technology footprint or deliver customer or workforce interfaces (Chapters <a href="../chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-enterprise-ai">22</a> and <a href="../chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-sustainable-responsible-ea">23</a>).

<a id="tbl-d-9"></a>



Table D.9: AI, sustainability and accessibility checklist

| Check | Evidence | See |
|:---|:---|:---|
| AI systems are registered in the AI inventory and classified by risk tier. *AI governance sign-off above minimal risk.* | AI inventory entry | <a href="../chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-ai-governance">Section 22.3</a> |
| Prohibited practices are excluded; high-risk obligations as provider or deployer are identified | Classification rationale | <a href="../chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-ai-governance">Section 22.3</a> |
| AI use cases are on the AI portfolio with value, feasibility and risk assessed | Use-case record | <a href="../chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-ai-portfolio">Section 22.2</a> |
| Models are accessed through the shared AI platform, with evaluation and monitoring | Platform usage; evaluation results | <a href="../chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-ai-platforms">Section 22.4</a> |
| Human oversight, transparency to users and fallback paths are designed | Oversight design | Sections <a href="../chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-ai-governance">22.3</a> and <a href="../chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-ai-worked-example">22.6</a> |
| Sustainability impact is estimated: energy, hardware lifecycle and a carbon intensity measure where material | Footprint estimate | Sections <a href="../chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-sustainability-reporting">23.1</a> and <a href="../chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-green-it">23.2</a> |
| Data needed for sustainability reporting is produced through the sustainability data product | Data lineage | <a href="../chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-sustainability-reporting">Section 23.1</a> |
| Interfaces meet the accessibility standard, and accessibility testing is in the plan | Accessibility test plan | <a href="../chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-accessibility-inclusion">Section 23.4</a> |
| Ethical risks of automated decisions affecting customers or staff were reviewed | Ethics panel record | <a href="../chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-responsible-technology">Section 23.3</a> |



<a id="sec_d_10"></a>

## D.10 Architecture Contract and Compliance Follow-Up

A review that ends at approval leaves no assurance that the design was built. These items check the follow-up (Sections <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-compliance-reviews">18.2</a> and <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-architecture-contracts">18.3</a>).

<a id="tbl-d-10"></a>



Table D.10: Architecture contract and compliance follow-up checklist

| Check | Evidence | See |
|:---|:---|:---|
| Conditions of approval are recorded with owners and due dates | Review record | <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-compliance-reviews">Section 18.2</a> |
| A formal architecture contract exists for tier 1 initiatives and strategic suppliers | Signed contract | <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-architecture-contracts">Section 18.3</a> |
| Conformance checkpoints are scheduled at design, before go-live and after go-live | Checkpoint plan | <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-compliance-reviews">Section 18.2</a> |
| Guardrails enforced as policy as code are active in the delivery pipeline | Pipeline evidence | Sections <a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-guardrails-paved-roads">6.4</a> and <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-federated-governance">18.4</a> |
| Exceptions granted have an expiry date, a remediation plan and a review date | Dispensation record | <a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-exceptions-dispensations">Section 6.5</a> |
| Repository entries are updated after go-live to reflect the as-built state | Repository change log | <a href="../chapters/ch05-modelling-and-architecture-repository.md#sec-repository-data-quality">Section 5.5</a> |
| Lessons from the review are fed back into standards, patterns or paved roads | Change request to the standard or pattern | <a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-standard-lifecycle">Section 6.3</a> |



<a id="sec_d_11"></a>

## D.11 Practice Health Review

The checks below assess the enterprise architecture practice rather than an initiative. They are used in the yearly practice review and when the governance model is redesigned (Chapters <a href="../chapters/ch02-enterprise-architecture-practice.md#sec-enterprise-architecture-practice">2</a>, <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-ea-governance">18</a> and <a href="../chapters/ch21-measuring-enterprise-architecture.md#sec-measuring-ea">21</a>).

<a id="tbl-d-11"></a>



Table D.11: Practice health review checklist

| Check | Evidence | See |
|:---|:---|:---|
| The mandate and charter are approved, current and known to stakeholders | Charter; stakeholder survey | <a href="../chapters/ch02-enterprise-architecture-practice.md#sec-mandate-and-charter">Section 2.1</a> |
| The operating model of the function matches the enterprise’s operating model and degree of federation | Operating model description | Sections <a href="../chapters/ch02-enterprise-architecture-practice.md#sec-ea-operating-models">2.2</a> and <a href="../chapters/ch20-operating-model-and-organization-design.md#sec-operating-models">20.1</a> |
| Architecture services are published with lead times, and lead times are measured | Service catalogue; lead-time data | <a href="../chapters/ch02-enterprise-architecture-practice.md#sec-engagement-model">Section 2.4</a> |
| Decision rights are documented in a matrix and used in practice | Decision rights matrix; decision log | <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-governance-structures">Section 18.1</a> |
| Review effort is proportionate: tier distribution and review lead times are tracked | Triage statistics | Sections <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-federated-governance">18.4</a> and <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-governance-effectiveness">18.6</a> |
| Principles, standards and paved roads are reviewed on schedule and retired when obsolete | Standard lifecycle records | <a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-standard-lifecycle">Section 6.3</a> |
| Exceptions are analysed for patterns that indicate a standard is wrong | Exception analysis | <a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-exceptions-dispensations">Section 6.5</a> |
| The repository meets its completeness and accuracy targets for mandatory attributes | Data quality measures | <a href="../chapters/ch05-modelling-and-architecture-repository.md#sec-repository-data-quality">Section 5.5</a> |
| Architecture measures are reported on a scorecard and include outcome measures, not only activity counts | Scorecard | Sections <a href="../chapters/ch21-measuring-enterprise-architecture.md#sec-ea-indicators">21.2</a> and <a href="../chapters/ch21-measuring-enterprise-architecture.md#sec-measuring-worked-example">21.6</a> |
| Measures are paired so that gaming one shows in another | Measure definitions | <a href="../chapters/ch21-measuring-enterprise-architecture.md#sec-measures-without-gaming">Section 21.5</a> |
| A maturity assessment has been carried out and its improvement actions are tracked | Maturity assessment | <a href="../chapters/ch21-measuring-enterprise-architecture.md#sec-ea-maturity">Section 21.1</a> |
| Governance satisfaction is surveyed and acted on | Survey results | <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-governance-effectiveness">Section 18.6</a> |



<a id="sec_d_12"></a>

## D.12 Assurance Evidence and Records

Assurance depends on records that survive the people who made the decisions. The following minimum set should be retained in the repository or linked from it, with retention periods set by the records policy.

<a id="tbl-d-12"></a>



Table D.12: Minimum assurance records

| Record | Content | Retained until |
|:---|:---|:---|
| Triage record | Initiative identifier, triage answers, tier and triaging architect | End of the initiative plus one year |
| Review record | Checklist results, conditions, decisions and reviewers | End of the initiative plus the audit retention period |
| Decision record | Context, options, decision, consequences and approver | While the decision is in force, then archived |
| Dispensation record | Rule, reason, risk, compensating controls, expiry and owner | Closure plus the audit retention period |
| Architecture contract | Parties, scope, conformance requirements and checkpoints | Contract end plus the audit retention period |
| Compliance checkpoint record | Checkpoint, findings and remediation status | End of the initiative plus one year |
| Sign-off references | Security, privacy, resilience and AI governance approvals | As set by the owning function |



Solution-level review checklists, which go deeper into one system’s quality attributes, are in the *Solutions Architecture Handbook*, [Appendix D](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/appendices/appendix-d-architecture-assurance-checklist.md).

---

← [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) · [Contents](../../README.md) · [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) →
