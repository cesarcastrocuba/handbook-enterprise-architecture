← [Conclusions](../back-matter/conclusions.md) · [Contents](../../README.md) · [Appendix B — Reusable EA Artifact Schemas](appendix-b-artifact-schemas.md) →

<a id="sec_app_a"></a>

# Appendix A — Worked Enterprise Cases on the Reference Scenario

The chapters develop the reference retailer one concern at a time, in the examples of each section and the worked example at the end of each chapter. This appendix assembles those steps into cases that cross chapters. A.1 describes the reference enterprise as it stands at the end of the book; A.2 follows one decision from strategy to code across the three handbooks; A.3 to <a href="#sec_a_6">A.6</a> show the practice at work in a yearly planning cycle, an acquisition, a resilience finding and an investment review; and A.7 collects the canonical facts that the chapters share, with an index of the cases. Figures, measures and dates are illustrative: they come from the narrative of the chapters and are not benchmarks.

<a id="sec_a_1"></a>

## A.1 The Reference Enterprise

**Context.** The reference retailer is a fictitious, mid-size omnichannel retailer. It sells through about 180 own stores, which became about 220 with the acquired stores, and a web shop, a mobile app, a call centre and a marketplace channel. At the start of its three-year strategy it ran about 150 applications, a legacy ERP reaching end of support, an owned primary data centre with a colocated secondary site and a growing cloud estate. The companion books’ checkout belongs to a separate online retailer of their case sites, not to this one. <a href="#fig-a-1">Figure A.1</a> shows its main domains and shared platforms at the end of the book.



<a id="fig-a-1"></a>

![Domains and shared platforms of the reference retailer](../../assets/diagrams/rendered/appa-retailer.png)

*Figure A.1: Domains and shared platforms of the reference retailer*



**Strategy.** The retailer chose to compete on delivery reliability and stock availability and to build only where it differentiates (<a href="../chapters/ch07-strategy-and-business-motivation.md#sec-strategy-worked-example">Section 7.6</a>). Its three goals were to double online sales, to promise 80 percent of online orders from a single view of stock and to reduce technology cost per order by 20 percent. Its operating model is coordination: shared customer, product, order and stock data across channels, with channel-specific processes (<a href="../chapters/ch20-operating-model-and-organization-design.md#sec-operating-models">Section 20.1</a>).

**Practice.** The architecture practice is federated: a core team of three and domain architects for commerce, merchandising and supply chain, with finance covered by the chief architect (<a href="../chapters/ch02-enterprise-architecture-practice.md#sec-practice-worked-example">Section 2.6</a>). It grew to eight architects in eighteen months and nine after the scorecard review (<a href="../chapters/ch21-measuring-enterprise-architecture.md#sec-measuring-worked-example">Section 21.6</a>). It uses a tailored <span data-source="togaf-10-fundamental-content">TOGAF</span> ADM at three levels, <span data-source="archimate-3-2">ArchiMate</span> in a shared repository, ten principles (eleven after the acquisition) and a design authority with domain councils (Chapters <a href="../chapters/ch03-enterprise-architecture-frameworks.md#sec-enterprise-architecture-frameworks">3</a>, <a href="../chapters/ch05-modelling-and-architecture-repository.md#sec-modelling-repository">5</a>, <a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">6</a> and <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-ea-governance">18</a>).

**Landscape.** Twelve level-1 and 64 level-2 capabilities describe the business; five are differentiating: Assortment Planning, Pricing and Promotion, Order Orchestration, Customer Insight and Last-Mile Fulfilment (<a href="../chapters/ch08-business-capability-modelling.md#sec-capability-modelling-worked-example">Section 8.6</a>). Information is organized in four data domains, and the stock data product, owned by supply chain, provides stock with 60-second freshness (<a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-information-worked-example">Section 10.8</a>). Integration runs through API management, event streaming and an iPaaS for SaaS (<a href="../chapters/ch12-enterprise-integration-and-api-strategy.md#sec-integration-worked-example">Section 12.7</a>). Five shared platforms — developer, data, integration, store edge and AI — reduce the load on 26 stream-aligned teams in four technology domains (Sections <a href="../chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-worked-example">14.6</a>, <a href="../chapters/ch20-operating-model-and-organization-design.md#sec-organization-worked-example">20.6</a> and <a href="../chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-ai-platforms">22.4</a>).

**Events of the strategy.** During the three years, the retailer acquired a regional competitor and integrated it in three tranches (Sections <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-worked-example">16.7</a> and <a href="../chapters/ch19-enterprise-transformation-and-modernization.md#sec-mergers-acquisitions">19.3</a>), became subject to <span data-source="eu-directive-2022-2555">NIS2</span> continuity duties for six important business services (<a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-security-worked-example">Section 15.7</a>), retired its legacy ERP in three slices (<a href="../chapters/ch19-enterprise-transformation-and-modernization.md#sec-transformation-worked-example">Section 19.6</a>), exited its primary data centre (<a href="../chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-worked-example">Section 14.6</a>) and introduced generative AI in customer service (<a href="../chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-ai-worked-example">Section 22.6</a>).

<a id="sec_a_2"></a>

## A.2 Following One Decision from Strategy to Code

This case follows one decision — exposing orders and stock as API products — from the enterprise’s strategy to the retailer’s order teams. It shows what each level decides and what it hands to the next. The last two rows point to the companion books, whose checkout shows the same hand-over at the solution and system levels. <a href="#fig-a-2">Figure A.2</a> shows the trace.



<a id="fig-a-2"></a>

![Trace of one decision from goal to code](../../assets/diagrams/rendered/appa-decision-trace.png)

*Figure A.2: Trace of one decision from goal to code*



<a id="tbl-a-1"></a>



Table A.1: One decision traced across levels

| Level | What is decided | Artifact | Where described |
|:---|:---|:---|:---|
| Strategy | Compete on delivery reliability and stock availability; promise 80% of online orders from one stock view | Motivation model, architecture vision | <a href="../chapters/ch07-strategy-and-business-motivation.md#sec-strategy-worked-example">Section 7.6</a> |
| Capability | Order Orchestration, which the stock view serves, is differentiating; maturity from 1 to 3 | Capability map and heat map | <a href="../chapters/ch08-business-capability-modelling.md#sec-capability-modelling-worked-example">Section 8.6</a> |
| Principle | One system of record per business object; build for differentiation | Principles catalogue | <a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-principles-worked-example">Section 6.6</a> |
| Information | Order owned by Commerce, inventory by Supply Chain; stock data product with 60-second freshness | Information model, data domains | <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-information-worked-example">Section 10.8</a> |
| Integration | Orders and Stock Availability exposed as API products in front of the ERP | API portfolio, integration target | <a href="../chapters/ch12-enterprise-integration-and-api-strategy.md#sec-api-strategy">Section 12.3</a> |
| Roadmap | APIs on the critical path of the order management segment, funded first | Work packages, dependency map | <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-work-packages">Section 16.3</a> |
| Investment | Stock visibility funded as an epic with an MVP region before full rollout | Lean business case, benefits map | <a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-investment-worked-example">Section 17.6</a> |
| Governance | Tier 1 review; architecture brief accepted by the order capture teams | Brief, conformance record | <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-compliance-reviews">Section 18.2</a> |
| Solution | Checkout calls Inventory and Payments; Order service owns orders | High-level design | *Solutions Architecture Handbook*, [Appendix A.1](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/appendices/appendix-a-worked-architecture-cases.md) |
| System | Order aggregate, ports and adapters, outbox, idempotent API | Component design, decision records | *Software Architecture Handbook*, [Appendix A](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/appendices/appendix-a-worked-cases.md) |



**What flows down.** Each level gives the next a context that narrows its choices: the strategy makes stock visibility worth investing in; the capability classification makes it a build decision; the principle fixes ownership; the API portfolio fixes the interface; the roadmap fixes the order; and the solution and system designs implement it within those constraints.

**What flows up.** Evidence returns the other way. The Order service’s load tests and incident data show the cost of meeting the 60-second freshness target; the solution design reveals that store systems need offline replenishment; and the stock data product’s measures show 84 percent of online orders promised from one view six months after full rollout. That evidence updated the roadmap, the business case’s realized benefits and the resilience map.

**Lesson.** No level can make the decision alone. The enterprise level cannot design the Order service, and the Order service team cannot decide that order orchestration is a differentiating capability. The trace works because each level records its decision where the next level can find it.

*Developed as a case:* [One view of stock, from strategy to code](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/stock-visibility/index.html).

<a id="sec_a_3"></a>

## A.3 A Year in the Architecture Cycle

This case shows how the practice’s activities fit into the retailer’s yearly management cycle, using the second year of the strategy.

<a id="tbl-a-2"></a>



Table A.2: Architecture contributions across one year

| Quarter | Enterprise event | Architecture contribution | Chapters |
|:---|:---|:---|:---|
| Q1 | Strategy review and budget preparation | Capability heat map refresh; outcome progress; strategic target revision | <a href="../chapters/ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">7</a>, <a href="../chapters/ch08-business-capability-modelling.md#sec-business-capability-modelling">8</a>, <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">16</a> |
| Q1 | Portfolio cycle | Architecture criteria scored for 64 proposals; dependency map; architecture sections of business cases | <a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-investment-value">17</a> |
| Q2 | Funded initiatives start | Architecture briefs; tier triage; architecture contracts for strategic initiatives | <a href="../chapters/ch02-enterprise-architecture-practice.md#sec-enterprise-architecture-practice">2</a>, <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-ea-governance">18</a> |
| Q2 | Resilience self-assessment | Dependency maps for six important services; scenario tests | <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">15</a> |
| Q3 | Mid-year roadmap update | Plateau progress; revised dependencies; confidence levels | <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">16</a> |
| Q3 | Technology radar and lifecycle review | Radar update; end-of-support list; debt register review | <a href="../chapters/ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards">13</a> |
| Q4 | Peak trading freeze | No cutovers; portfolio review of applications and TIME dispositions | <a href="../chapters/ch11-application-portfolio-management.md#sec-application-portfolio-management">11</a> |
| Q4 | Practice review | Scorecard to the board; governance review; maturity reassessment | <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-ea-governance">18</a>, <a href="../chapters/ch21-measuring-enterprise-architecture.md#sec-measuring-ea">21</a> |



**Observation.** Most of the practice’s influence came through events it did not own: the strategy review, the portfolio cycle and the resilience self-assessment. The practice planned its own work, such as repository reviews and radar updates, around those events, so that current information was ready when decisions were made.

**Effect.** In the second year, every funded initiative above the tier 3 threshold had an architecture brief before it started, the roadmap was updated twice with recorded revisions, and the board received four scorecards. Approval-to-start lead time fell from nine to six weeks.

<a id="sec_a_4"></a>

## A.4 Integrating an Acquisition End to End

This case assembles the acquisition from due diligence to the end state, drawing on several chapters.

**Due diligence (<a href="../chapters/ch19-enterprise-transformation-and-modernization.md#sec-mergers-acquisitions">Section 19.3</a>).** Architects assessed the target’s applications, licences, security posture and dependence on the seller’s services. They found an unsupported ERP, a webshop on an end-of-life platform and a supplier collaboration portal that was better than the retailer’s own. These findings informed the integration budget agreed with the deal.

**Day 1 (Sections <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-security-worked-example">15.7</a> and <a href="../chapters/ch19-enterprise-transformation-and-modernization.md#sec-mergers-acquisitions">19.3</a>).** Network connectivity with security controls, identity federation, consolidated financial reporting and mapping of the acquired business’s important services were in place on Day 1. Nothing else changed.

**Integration strategy and target (Sections <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-worked-example">16.7</a> and <a href="../chapters/ch19-enterprise-transformation-and-modernization.md#sec-mergers-acquisitions">19.3</a>).** A best-of-breed strategy was chosen: absorb commerce, finance and stores; keep the supplier portal. The operating model of the acquired business moved from diversification to coordination (<a href="../chapters/ch20-operating-model-and-organization-design.md#sec-operating-models">Section 20.1</a>).

**Plan (<a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-worked-example">Section 16.7</a>).** Gap analysis produced 74 gaps grouped into 19 work packages and three transition architectures mapped to MSP tranches over 24 months. Identity and finance consolidation were on the critical path.

**Documentation and exceptions (Sections <a href="../chapters/ch03-enterprise-architecture-frameworks.md#sec-frameworks-worked-example">3.8</a> and <a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-principles-worked-example">6.6</a>).** The acquired business’s 412 legacy documents were triaged into 96 converted, 140 referenced and 176 archived within ten weeks; 41 architecture exceptions were tied to tranches.

**Data (<a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-information-worked-example">Section 10.8</a>).** About 38,000 acquired product items, with roughly 11,000 duplicates, were consolidated into the PIM before the commerce migration. Customer accounts that shared an email address with an existing account required a matching and consent process.

**People (Sections <a href="../chapters/ch19-enterprise-transformation-and-modernization.md#sec-mergers-acquisitions">19.3</a> and <a href="../chapters/ch20-operating-model-and-organization-design.md#sec-organization-worked-example">20.6</a>).** The acquired business’s technology staff joined their target domains in the second wave of the reorganization; its architects joined the domain councils.

**Outcome.** All tranches completed in 24 months, the acquired webshop and ERP were decommissioned, 37 of 41 exceptions were closed and temporary bridges fell from nine to one. A year later, the acquired wholesale unit was divested under a nine-month transition service agreement.

*Developed as a case:* [Integrating an acquired retailer](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/acquisition-integration/index.html).

<a id="sec_a_5"></a>

## A.5 Responding to a Resilience Finding

This case shows how one finding from a scenario test moved through risk, architecture, investment and governance.

**Finding.** The ransomware tabletop exercise found that backup administration used the same directory as store systems, so that an attacker who compromised the directory could delete backups (<a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-security-worked-example">Section 15.7</a>).

**Risk.** The finding was recorded as a vulnerability of three important business services and linked in the repository to the directory, the backup service and the store systems. It exceeded the cyber risk tolerance approved by the board.

**Architecture.** The design authority decided to move backup administration to a separate identity domain with immutable storage, and recorded the decision. The change became a standard for all important services: “recovery administration is isolated from production identity”.

**Investment.** Because it was a remediation of a regulatory vulnerability, the work was a mandatory item outside the portfolio ranking (<a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-prioritization">Section 17.2</a>) and was funded from the resilience budget.

**Governance.** The new standard was added to the combined architecture and security checklist and, where possible, to policies in the landing zone (<a href="../chapters/ch18-enterprise-architecture-governance.md#sec-federated-governance">Section 18.4</a>).

**Outcome.** The change was in place before the technical restore test, which then succeeded within tolerance. The resilience self-assessment recorded the vulnerability as remediated with evidence.

*Developed as a case:* [Keeping important business services within tolerance](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/operational-resilience/index.html).

<a id="sec_a_6"></a>

## A.6 Reviewing an Investment Proposal: Marketplace Expansion

This case applies the handbook’s checklists to a new proposal: opening the retailer’s web shop to third-party sellers.

**Proposal.** The commerce division proposed a marketplace that would let selected third-party sellers list products on the retailer’s web shop, with the retailer handling checkout and customer service.

**Strategy fit (<a href="../chapters/ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">Chapter 7</a>).** The proposal supported the goal of doubling online sales and the guiding choice of stock availability, by widening the assortment without holding stock. It also created new risks for delivery reliability, because sellers would fulfil their own orders.

**Capabilities (<a href="../chapters/ch08-business-capability-modelling.md#sec-business-capability-modelling">Chapter 8</a>).** It required a new capability, Seller Management, and changes to Order Orchestration (orders split between retailer and sellers), Customer Order Service and Returns Management.

**Information (<a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">Chapter 10</a>).** Sellers would become a new party type; product data from sellers would need quality rules in the PIM; order and payment data would need clear ownership between retailer and seller.

**Applications and integration (Chapters <a href="../chapters/ch11-application-portfolio-management.md#sec-application-portfolio-management">11</a> and <a href="../chapters/ch12-enterprise-integration-and-api-strategy.md#sec-enterprise-integration-api">12</a>).** Options were a marketplace SaaS product integrated through the Orders and Products APIs, or building seller functions into the existing order orchestration. The principle “buy for parity, build for differentiation” pointed to buying seller onboarding and payouts, while keeping order orchestration in-house.

**Security and compliance (<a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">Chapter 15</a>).** Seller payouts required changes to payment flows and PCI DSS scope; seller access required partner identity.

**Investment (<a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-investment-value">Chapter 17</a>).** A lean business case was prepared with an MVP of twenty sellers in one category, cost including the SaaS subscription per transaction, and benefit measures for assortment, conversion and delivery reliability.

**Governance (<a href="../chapters/ch18-enterprise-architecture-governance.md#sec-ea-governance">Chapter 18</a>).** The proposal was triaged as tier 1, because it touched an important business service (online ordering) and added a new party type.

**Decision.** The portfolio board approved the MVP, with the condition that seller orders would be promised only when the seller provided stock data meeting the stock data product’s freshness standard. The decision and its condition were recorded in the repository.

<a id="sec_a_7"></a>

## A.7 Canonical Facts and Case Index

The chapters share the facts in <a href="#tbl-a-3">Table A.3</a>. New examples that use the reference retailer should remain consistent with them.

<a id="tbl-a-3"></a>



Table A.3: Canonical facts of the reference retailer

| Area | Fact | Value | Section |
|:---|:---|:---|:---|
| Enterprise | Stores | ~180 own stores; 220 with the 40 acquired stores from 2026 | <a href="../chapters/ch09-value-streams-processes-and-organization.md#sec-value-stream-worked-example">9.6</a> |
| Enterprise | Applications | 150 at start; 131 after 2 years; target ~118 in 3 years | <a href="../chapters/ch11-application-portfolio-management.md#sec-apm-worked-example">11.7</a>, <a href="../chapters/ch21-measuring-enterprise-architecture.md#sec-measuring-worked-example">21.6</a> |
| Enterprise | Technology staff | ~380 internal | <a href="../chapters/ch20-operating-model-and-organization-design.md#sec-organization-worked-example">20.6</a> |
| Strategy | Goals | Online sales 2× baseline; 80% of online orders from one stock view; technology cost per order −20% | <a href="../chapters/ch07-strategy-and-business-motivation.md#sec-strategy-worked-example">7.6</a> |
| Strategy | Operating model | Coordination; acquired business from diversification to coordination | <a href="../chapters/ch20-operating-model-and-organization-design.md#sec-operating-models">20.1</a> |
| Practice | Architects | Core 3 + domain architects; 8 after 18 months; 9 after year 2 | <a href="../chapters/ch02-enterprise-architecture-practice.md#sec-practice-worked-example">2.6</a>, <a href="../chapters/ch21-measuring-enterprise-architecture.md#sec-measuring-worked-example">21.6</a> |
| Practice | Principles | 10; 11 after the acquisition | <a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-principles-worked-example">6.6</a> |
| Practice | Architecture brief | Lead time 10 → 8 days; 92% of initiatives; satisfaction 4.2/5 | <a href="../chapters/ch02-enterprise-architecture-practice.md#sec-practice-worked-example">2.6</a> |
| Practice | Repository | Completeness 61 → 93%; ~140 readers per month | <a href="../chapters/ch05-modelling-and-architecture-repository.md#sec-repository-worked-example">5.7</a> |
| Capabilities | Map | 12 level-1, 64 level-2; 5 differentiating | <a href="../chapters/ch08-business-capability-modelling.md#sec-capability-modelling-worked-example">8.6</a> |
| Value streams | Ship from store | Lead time ~52 h → 24 h; stock cancellations 6.5% → 2.1% | <a href="../chapters/ch09-value-streams-processes-and-organization.md#sec-value-stream-worked-example">9.6</a> |
| Data | Stock data product | 60-second freshness; ≥99.5% completeness; 84% of online orders from one view | <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-information-worked-example">10.8</a> |
| Applications | TIME dispositions | 31 invest, 64 tolerate, 27 migrate, 28 eliminate | <a href="../chapters/ch11-application-portfolio-management.md#sec-apm-worked-example">11.7</a> |
| Applications | Order capture | 4 → 2 applications | <a href="../chapters/ch11-application-portfolio-management.md#sec-apm-worked-example">11.7</a> |
| Integration | Interfaces | 469 (412 + 57 file transfers); ERP 96 interfaces | <a href="../chapters/ch12-enterprise-integration-and-api-strategy.md#sec-integration-worked-example">12.7</a> |
| Integration | API products and streams | 12 API products in year 1; 23 event streams | <a href="../chapters/ch12-enterprise-integration-and-api-strategy.md#sec-integration-worked-example">12.7</a> |
| Technology | Databases | 9 products / 23 versions → 6 / 11 | <a href="../chapters/ch13-technology-architecture-and-standards.md#sec-technology-worked-example">13.7</a> |
| Cloud | Workloads in cloud | 35% → 48% after wave 1 → 75% target | <a href="../chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-worked-example">14.6</a> |
| Security | Important business services | 6; tolerances online ordering 4 h, store sales 2 h | <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-security-worked-example">15.7</a> |
| Security | Controls | 142 controls; 61% automated evidence | <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-control-frameworks">15.5</a> |
| Roadmap | Acquisition | 24 months, 3 tranches, 74 gaps, 19 work packages | <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-worked-example">16.7</a> |
| Investment | Portfolio | 64 proposals, 28 funded; mix 62/25/13 → 55/28/17 | <a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-prioritization">17.2</a> |
| Governance | Review tiers | 11% / 31% / 58%; lead time 4 weeks → 6 days | <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-governance-worked-example">18.7</a> |
| Transformation | ERP retirement | 3 slices; interfaces 96 → 11 → 0; switch-off month 34 | <a href="../chapters/ch19-enterprise-transformation-and-modernization.md#sec-transformation-worked-example">19.6</a> |
| Organization | Teams | 26 stream-aligned, 4 platform, 3 enabling, 2 complicated-subsystem | <a href="../chapters/ch20-operating-model-and-organization-design.md#sec-organization-worked-example">20.6</a> |
| Measurement | Scorecard | 4 perspectives, 16 paired measures | <a href="../chapters/ch21-measuring-enterprise-architecture.md#sec-measuring-worked-example">21.6</a> |
| AI | Inventory | 47 AI systems; 2 high-risk as deployer | <a href="../chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-ai-worked-example">22.6</a> |
| Sustainability | Technology emissions per order | ~−30% after data centre exit | <a href="../chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-sustainability-worked-example">23.5</a> |



<a id="tbl-a-4"></a>



Table A.4: Case index

| Case | Main question | Chapters | Worked case |
|:---|:---|:---|:---|
| A.1 The reference enterprise | What does the retailer look like at the end of the book? | <a href="../chapters/ch02-enterprise-architecture-practice.md#sec-enterprise-architecture-practice">2</a>, <a href="../chapters/ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">7</a>, <a href="../chapters/ch08-business-capability-modelling.md#sec-business-capability-modelling">8</a>, <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">10</a>, <a href="../chapters/ch12-enterprise-integration-and-api-strategy.md#sec-enterprise-integration-api">12</a>, <a href="../chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy">14</a>, <a href="../chapters/ch20-operating-model-and-organization-design.md#sec-operating-model-organization">20</a> | — |
| A.2 One decision from strategy to code | How do the three levels of architecture hand decisions to each other? | <a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">6</a>–<a href="../chapters/ch08-business-capability-modelling.md#sec-business-capability-modelling">8</a>, <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">10</a>, <a href="../chapters/ch12-enterprise-integration-and-api-strategy.md#sec-enterprise-integration-api">12</a>, <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">16</a>–<a href="../chapters/ch18-enterprise-architecture-governance.md#sec-ea-governance">18</a>; companion books | [One view of stock, from strategy to code](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/stock-visibility/index.html) |
| A.3 A year in the architecture cycle | Where does architecture influence the enterprise’s management cycle? | <a href="../chapters/ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">7</a>, <a href="../chapters/ch11-application-portfolio-management.md#sec-application-portfolio-management">11</a>, <a href="../chapters/ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards">13</a>, <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">15</a>–<a href="../chapters/ch18-enterprise-architecture-governance.md#sec-ea-governance">18</a>, <a href="../chapters/ch21-measuring-enterprise-architecture.md#sec-measuring-ea">21</a> | — |
| A.4 Integrating an acquisition | How do the chapters combine in a merger? | <a href="../chapters/ch03-enterprise-architecture-frameworks.md#sec-enterprise-architecture-frameworks">3</a>, <a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">6</a>, <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">10</a>, <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">15</a>, <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">16</a>, <a href="../chapters/ch19-enterprise-transformation-and-modernization.md#sec-transformation-modernization">19</a>, <a href="../chapters/ch20-operating-model-and-organization-design.md#sec-operating-model-organization">20</a> | [Integrating an acquired retailer](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/acquisition-integration/index.html) |
| A.5 Responding to a resilience finding | How does one risk finding move through architecture, investment and governance? | <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">15</a>, <a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-investment-value">17</a>, <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-ea-governance">18</a> | [Keeping important business services within tolerance](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/operational-resilience/index.html) |
| A.6 Reviewing an investment proposal | How are the handbook’s checklists applied to a new proposal? | <a href="../chapters/ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">7</a>, <a href="../chapters/ch08-business-capability-modelling.md#sec-business-capability-modelling">8</a>, <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">10</a>–<a href="../chapters/ch12-enterprise-integration-and-api-strategy.md#sec-enterprise-integration-api">12</a>, <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">15</a>, <a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-investment-value">17</a>, <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-ea-governance">18</a> | — |

---

← [Conclusions](../back-matter/conclusions.md) · [Contents](../../README.md) · [Appendix B — Reusable EA Artifact Schemas](appendix-b-artifact-schemas.md) →
