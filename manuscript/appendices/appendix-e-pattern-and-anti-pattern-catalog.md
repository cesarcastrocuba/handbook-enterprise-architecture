← [Appendix D — EA Governance and Assurance Checklist](appendix-d-governance-and-assurance-checklist.md) · [Contents](../../README.md) · [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) →

<a id="sec_app_e"></a>

# Appendix E — Pattern and Anti-Pattern Catalog

This appendix collects the recurring enterprise-level solutions described in the book as patterns, and the recurring failures as anti-patterns. A pattern here is a proven way to resolve a problem that recurs across enterprises, stated with the context in which it works and the price it carries. An anti-pattern is a response that looks reasonable, is common, and reliably produces worse results than the alternatives. Both are written at enterprise scale: they concern the practice, the portfolio, the operating model and the shared platforms, not the internal design of one system.

**How to read an entry.** Each pattern names the problem it addresses, the solution in one or two sentences, the main trade-off and the section where it is explained with an example from the reference retailer. Each anti-pattern names the symptoms that reveal it, the usual cause and the remedy. Use the catalogue as a vocabulary in reviews: naming a pattern shortens a discussion, and naming an anti-pattern makes a concern easier to raise without blaming a person.

**Relation to solution patterns.** Patterns for the structure of a single solution, such as integration, resilience and data patterns at system level, are catalogued in the *Solutions Architecture Handbook*, [Appendix H](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/appendices/appendix-h-pattern-catalog.md), and its anti-patterns in [Appendix I](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/appendices/appendix-i-anti-pattern-catalog.md). Patterns for the inside of one system are in the *Software Architecture Handbook*. The enterprise patterns below often decide which of those solution patterns are offered as paved roads.

<a id="sec_e_1"></a>

## E.1 Practice and Governance Patterns

These patterns shape how the architecture function works with the rest of the enterprise (Chapters <a href="../chapters/ch02-enterprise-architecture-practice.md#sec-enterprise-architecture-practice">2</a>, <a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">6</a> and <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-ea-governance">18</a>).

<a id="tbl-e-1"></a>



Table E.1: Practice and governance patterns

| Pattern | Problem | Solution | Trade-off | See |
|:---|:---|:---|:---|:---|
| Federated practice | A central team cannot know every domain, and fully embedded architects drift apart | A small core team owns the metamodel, principles and cross-domain decisions; domain architects sit in the domains and form a community | Requires strong shared standards and regular calibration between architects | Sections <a href="../chapters/ch02-enterprise-architecture-practice.md#sec-ea-operating-models">2.2</a> and <a href="../chapters/ch02-enterprise-architecture-practice.md#sec-practice-worked-example">2.6</a> |
| Architecture brief | Teams start design without enterprise context and rediscover constraints late | A short brief issued before design gives scope, constraints, decisions already taken and escalation thresholds | The brief must be fast to produce or it becomes another gate | Sections <a href="../chapters/ch02-enterprise-architecture-practice.md#sec-engagement-model">2.4</a> and <a href="../chapters/ch03-enterprise-architecture-frameworks.md#sec-frameworks-worked-example">3.8</a> |
| Tiered review | Uniform reviews waste effort on low-risk work and give too little to high-risk work | Triage initiatives into tiers with published criteria and scale the review to the tier | Criteria need tuning; misclassification must be cheap to correct | Sections <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-compliance-reviews">18.2</a> and <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-governance-worked-example">18.7</a> |
| Guardrails over gates | Approval gates slow delivery and are bypassed | Express mandatory standards as automated checks in the delivery pipeline and reserve human review for decisions | Only rules that can be checked automatically benefit; the rest still need review | Sections <a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-guardrails-paved-roads">6.4</a> and <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-federated-governance">18.4</a> |
| Paved road | Standards that say “no” without offering a path are ignored | Provide supported, pre-approved ways to build common things, with the standards built in | Platform teams must fund and maintain the road; teams leaving it need a clear exception path | <a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-guardrails-paved-roads">Section 6.4</a> |
| Time-boxed dispensation | Exceptions become permanent and invisible | Grant exceptions with an owner, a reason, compensating controls and an expiry date, and analyse them for patterns | Needs a register and follow-up; repeated exceptions to one rule mean the rule should change | <a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-exceptions-dispensations">Section 6.5</a> |
| Decision rights matrix | Nobody knows who decides, so decisions are escalated or never taken | Publish which body decides each type of architecture decision and who is consulted | Must be kept current as the organization changes | <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-governance-structures">Section 18.1</a> |
| Design authority with domain councils | One board becomes a bottleneck for every decision | A weekly design authority decides cross-domain questions; domain councils decide within domains; a quarterly board sets direction | More forums to coordinate; requires clear escalation | Sections <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-governance-structures">18.1</a> and <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-governance-worked-example">18.7</a> |



<a id="sec_e_2"></a>

## E.2 Modelling and Repository Patterns

These patterns keep architecture knowledge accurate and useful (Chapters <a href="../chapters/ch03-enterprise-architecture-frameworks.md#sec-enterprise-architecture-frameworks">3</a> and <a href="../chapters/ch05-modelling-and-architecture-repository.md#sec-modelling-repository">5</a>).

<a id="tbl-e-2"></a>



Table E.2: Modelling and repository patterns

| Pattern | Problem | Solution | Trade-off | See |
|:---|:---|:---|:---|:---|
| Minimal metamodel | Rich metamodels are never populated | Start with the few element and relationship types needed for current decisions and extend only on demand | Some questions cannot be answered until the metamodel grows | <a href="../chapters/ch05-modelling-and-architecture-repository.md#sec-metamodels">Section 5.1</a> |
| Shared identifier | The repository, the CMDB and the portfolio tool describe the same application differently | Assign one application identifier used by every system of record and reconcile on it | Requires agreement between tool owners and a migration of existing records | Sections <a href="../chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-adjacent-frameworks-worked-example">4.9</a> and <a href="../chapters/ch05-modelling-and-architecture-repository.md#sec-repository-inventories">5.4</a> |
| Harvest before model | Manual modelling is slow and goes stale | Import inventories, interfaces and infrastructure data from operational sources and model only what cannot be harvested | Harvested data is only as good as its source; reconciliation is needed | Sections <a href="../chapters/ch05-modelling-and-architecture-repository.md#sec-repository-inventories">5.4</a> and <a href="../chapters/ch05-modelling-and-architecture-repository.md#sec-repository-worked-example">5.7</a> |
| Viewpoint per concern | One diagram tries to satisfy every stakeholder | Define a small set of viewpoints, each tied to a stakeholder concern, and generate views from the repository | Viewpoints must be governed; ad hoc views still appear | <a href="../chapters/ch05-modelling-and-architecture-repository.md#sec-viewpoints-communication">Section 5.3</a> |
| Models as code | Models in a tool are disconnected from delivery | Keep architecture descriptions as text in version control with review, validation and generation of views | Less accessible to business readers without a rendering layer | <a href="../chapters/ch05-modelling-and-architecture-repository.md#sec-models-as-code">Section 5.6</a> |
| Attribute ownership | Repository data decays because nobody is responsible for it | Assign every mandatory attribute to a role that maintains it as part of an existing process | Adds small duties to many roles | <a href="../chapters/ch05-modelling-and-architecture-repository.md#sec-repository-data-quality">Section 5.5</a> |



<a id="sec_e_3"></a>

## E.3 Business and Information Patterns

These patterns connect strategy, capabilities, value and data (Chapters <a href="../chapters/ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">7</a> to 10).

<a id="tbl-e-3"></a>



Table E.3: Business and information patterns

| Pattern | Problem | Solution | Trade-off | See |
|:---|:---|:---|:---|:---|
| Capability-based planning | Investments are planned by project or by department and overlap | Assess capabilities, mark differentiating ones and plan investment by capability gap | Capability maps need stability; frequent reorganization of the map undermines plans | Sections <a href="../chapters/ch08-business-capability-modelling.md#sec-capability-assessment">8.3</a> and <a href="../chapters/ch08-business-capability-modelling.md#sec-capability-based-planning">8.4</a> |
| Differentiate or standardize | Custom builds spread into commodity areas and drain budget | Build or tailor only where the capability differentiates; adopt standard products elsewhere | Requires discipline to accept standard processes in commodity areas | Sections <a href="../chapters/ch07-strategy-and-business-motivation.md#sec-strategy-to-architecture">7.1</a> and <a href="../chapters/ch08-business-capability-modelling.md#sec-capability-based-planning">8.4</a> |
| Value stream as planning unit | Improvement work optimizes departments rather than end-to-end flow | Map value streams, measure flow and fund improvements by value stream | Cuts across reporting lines; needs sponsorship at executive level | Sections <a href="../chapters/ch09-value-streams-processes-and-organization.md#sec-value-streams">9.1</a> and <a href="../chapters/ch09-value-streams-processes-and-organization.md#sec-value-stream-mapping">9.2</a> |
| Data product | Shared data is copied and reinterpreted by every consumer | Publish shared data as a product with an owner, a contract and service levels | Domains must fund and operate products they do not consume | <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-data-strategy-products">Section 10.3</a> |
| Single authoritative source | Several systems master the same entity and disagree | Declare one authoritative source per master entity and distribute from it | Migration of existing masters is slow and political | <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-master-reference-data">Section 10.4</a> |
| Critical data elements | Data quality effort is spread thinly over everything | Identify the data elements that drive important decisions and services and govern those first | Other data stays at a lower quality for longer | <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-data-governance">Section 10.5</a> |



<a id="sec_e_4"></a>

## E.4 Application, Integration and Technology Patterns

These patterns shape the portfolio and the shared technical foundations (Chapters <a href="../chapters/ch11-application-portfolio-management.md#sec-application-portfolio-management">11</a> to 14).

<a id="tbl-e-4"></a>



Table E.4: Application, integration and technology patterns

| Pattern | Problem | Solution | Trade-off | See |
|:---|:---|:---|:---|:---|
| TIME rationalization | Portfolio decisions are argued application by application | Classify applications by business and technical fit as tolerate, invest, migrate or eliminate and plan by class | Classification needs evidence; scores can be contested | Sections <a href="../chapters/ch11-application-portfolio-management.md#sec-business-technical-fit">11.2</a> and <a href="../chapters/ch11-application-portfolio-management.md#sec-portfolio-rationalization">11.3</a> |
| Wrap the system of record | Direct interfaces to a legacy core block its replacement | Put APIs in front of the core and move consumers to the APIs before replacing it | Adds a layer and temporary cost | Sections <a href="../chapters/ch12-enterprise-integration-and-api-strategy.md#sec-api-strategy">12.3</a> and <a href="../chapters/ch19-enterprise-transformation-and-modernization.md#sec-transformation-worked-example">19.6</a> |
| API product | APIs are built per project and duplicated | Manage reusable APIs as products with owners, roadmaps and consumer onboarding | Product ownership must be funded | <a href="../chapters/ch12-enterprise-integration-and-api-strategy.md#sec-api-strategy">Section 12.3</a> |
| Event backbone | Systems poll each other or exchange files for state changes | Publish business events to a governed streaming backbone | Requires event governance, schemas and operational maturity | <a href="../chapters/ch12-enterprise-integration-and-api-strategy.md#sec-event-backbone">Section 12.4</a> |
| Technology radar | Technology choices are made in isolation and diverge | Publish a radar with adopt, trial, assess and hold rings, reviewed regularly | Needs active curation to stay credible | <a href="../chapters/ch13-technology-architecture-and-standards.md#sec-standards-catalogue-radar">Section 13.2</a> |
| Lifecycle-driven refresh | Obsolescence is discovered at the end of support | Track end-of-support dates for every product and plan refresh in the roadmap | Refresh competes with feature work for capacity | <a href="../chapters/ch13-technology-architecture-and-standards.md#sec-technology-lifecycle">Section 13.3</a> |
| Debt capacity allocation | Technical debt is never prioritized against features | Reserve a fixed share of capacity for debt and enablers in every value-stream budget | Capacity is unavailable for features | Sections <a href="../chapters/ch13-technology-architecture-and-standards.md#sec-portfolio-technical-debt">13.6</a> and <a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-investment-worked-example">17.6</a> |
| Landing zone | Cloud accounts are created inconsistently and controls are missed | Provide pre-configured landing zones with identity, network, logging and tagging built in | Initial build cost; teams may find it restrictive | <a href="../chapters/ch14-cloud-and-platform-strategy.md#sec-landing-zones">Section 14.2</a> |
| Platform as product | Shared platforms are built as projects and decay after delivery | Fund platforms as products with roadmaps, service levels and internal customers | Requires persistent funding and product management skills | Sections <a href="../chapters/ch14-cloud-and-platform-strategy.md#sec-platform-portfolio">14.4</a> and <a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-funding-models">17.5</a> |
| Exit plan by design | Concentration on one provider creates regulatory and commercial risk | Assess exit for strategic services, keep data portable and test the exit plan for important services | Some provider-specific advantages are forgone | <a href="../chapters/ch14-cloud-and-platform-strategy.md#sec-multicloud-sovereignty-exit">Section 14.3</a> |



<a id="sec_e_5"></a>

## E.5 Change, Organization and Investment Patterns

These patterns concern how the enterprise moves from baseline to target (Chapters <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">16</a>, <a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-investment-value">17</a>, <a href="../chapters/ch19-enterprise-transformation-and-modernization.md#sec-transformation-modernization">19</a> and <a href="../chapters/ch20-operating-model-and-organization-design.md#sec-operating-model-organization">20</a>).

<a id="tbl-e-5"></a>



Table E.5: Change, organization and investment patterns

| Pattern | Problem | Solution | Trade-off | See |
|:---|:---|:---|:---|:---|
| Transition architectures | A target that is years away gives no guidance for the next release | Define a small number of stable, valuable intermediate states with explicit bridges | Bridges cost money and must be removed | <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-transition-architectures">Section 16.4</a> |
| Strangler at portfolio scale | Big-bang replacement of a core system is too risky | Replace the core slice by slice, moving functions and consumers in stages | Coexistence lasts longer and needs reconciliation | Sections <a href="../chapters/ch19-enterprise-transformation-and-modernization.md#sec-portfolio-modernization">19.2</a> and <a href="../chapters/ch19-enterprise-transformation-and-modernization.md#sec-transformation-worked-example">19.6</a> |
| Bridge register | Temporary interfaces become permanent | Register every bridge with an owner and a removal date and report the count | Needs follow-through when budgets tighten | <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-migration-planning">Section 16.6</a> |
| Lean business case with MVP | Large business cases promise benefits that are never measured | Fund a minimum viable step, measure the outcome and fund further steps on evidence | Less certainty for long-range budgeting | Sections <a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-business-cases">17.1</a> and <a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-investment-worked-example">17.6</a> |
| Paired measures | Single measures are gamed | Pair each measure with one that reveals gaming, such as count with completeness | More measures to collect and explain | <a href="../chapters/ch21-measuring-enterprise-architecture.md#sec-measures-without-gaming">Section 21.5</a> |
| Team topology alignment | Architecture boundaries and team boundaries conflict | Align stream-aligned teams with value streams and domains, and supply platform and enabling teams | Reorganization is disruptive; boundaries need periodic review | Sections <a href="../chapters/ch20-operating-model-and-organization-design.md#sec-team-structures">20.3</a> and <a href="../chapters/ch20-operating-model-and-organization-design.md#sec-organization-worked-example">20.6</a> |
| Phased reorganization | A single reorganization overloads people and stalls delivery | Reorganize in waves, starting where the target model is clearest | Two organizational models coexist for a time | <a href="../chapters/ch20-operating-model-and-organization-design.md#sec-organization-worked-example">Section 20.6</a> |
| Change load spreading | Many changes land on the same roles at the same time | Plan changes per role on a shared change calendar and spread them | Some benefits arrive later | <a href="../chapters/ch19-enterprise-transformation-and-modernization.md#sec-change-adoption">Section 19.4</a> |



<a id="sec_e_6"></a>

## E.6 Responsible Technology Patterns

These patterns address AI, sustainability and accessibility at enterprise level (Chapters <a href="../chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-enterprise-ai">22</a> and <a href="../chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-sustainable-responsible-ea">23</a>).

<a id="tbl-e-6"></a>



Table E.6: Responsible technology patterns

| Pattern | Problem | Solution | Trade-off | See |
|:---|:---|:---|:---|:---|
| AI inventory and risk tiers | AI use spreads through tools and embedded features without oversight | Register every AI system, classify it by risk and scale controls to the tier | Discovery effort; embedded AI in products is easy to miss | <a href="../chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-ai-governance">Section 22.3</a> |
| Shared AI platform | Each team integrates models, evaluation and guardrails differently | Provide a model gateway, approved models, evaluation and curated retrieval as a platform | Platform constraints may slow experimentation | <a href="../chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-ai-platforms">Section 22.4</a> |
| Curated knowledge source | Generative assistants answer from inconsistent documents | Consolidate the source content into one owned, versioned set before connecting it to AI | Content consolidation is slow and requires business owners | <a href="../chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-ai-worked-example">Section 22.6</a> |
| Sustainability data product | Reporting data is gathered by hand each year | Publish sustainability data as a governed data product owned by the reporting function | Requires lineage from many sources | <a href="../chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-sustainability-reporting">Section 23.1</a> |
| Lifecycle extension | Device and hardware refreshes dominate the technology footprint | Extend refresh cycles where risk allows and design for reuse | Older equipment may raise support costs | <a href="../chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-green-it">Section 23.2</a> |
| Accessibility as a standard | Accessibility is fixed late and inconsistently | Make an accessibility level an enterprise standard with testing in the paved road | Additional testing and design effort | <a href="../chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-accessibility-inclusion">Section 23.4</a> |



<a id="sec_e_7"></a>

## E.7 Anti-Patterns

The anti-patterns below are the failures that the book warns about most often. Each one has a symptom that makes it detectable before it does serious harm.

<a id="tbl-e-7"></a>



Table E.7: Enterprise architecture anti-patterns

| Anti-pattern | Symptoms | Usual cause | Remedy | See |
|:---|:---|:---|:---|:---|
| Ivory tower | Architecture documents are approved but not used; teams do not know the architects | Practice measured by artefacts produced rather than decisions influenced | Engagement model, briefs and embedded domain architects | Sections <a href="../chapters/ch01-enterprise-architecture-foundations.md#sec-value-of-ea">1.3</a> and <a href="../chapters/ch02-enterprise-architecture-practice.md#sec-engagement-model">2.4</a> |
| Framework worship | Months spent tailoring a framework before any decision is supported | Framework adopted as a goal rather than a toolbox | Tailor to the decisions at hand and iterate | Sections <a href="../chapters/ch03-enterprise-architecture-frameworks.md#sec-tailoring-adm">3.2</a> and <a href="../chapters/ch03-enterprise-architecture-frameworks.md#sec-selecting-frameworks">3.7</a> |
| Shelfware repository | Repository content is out of date and nobody trusts it | Manual modelling without ownership or harvesting | Harvest data, assign attribute owners and measure completeness | <a href="../chapters/ch05-modelling-and-architecture-repository.md#sec-repository-data-quality">Section 5.5</a> |
| Platitude principles | Principles that nobody could disagree with and that never change a decision | Principles written without implications | Write implications and test principles against real choices | <a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-writing-principles">Section 6.2</a> |
| Standards without roads | Standards are published but teams build their own way | No supported path that meets the standard | Paved roads and guardrails | <a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-guardrails-paved-roads">Section 6.4</a> |
| Exception creep | The exception register grows and nothing expires | Dispensations without expiry or follow-up | Time-boxed dispensations and exception analysis | <a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-exceptions-dispensations">Section 6.5</a> |
| Capability map as org chart | Capabilities named after departments; the map changes with every reorganization | Confusing who does the work with what the business does | Name capabilities as stable abilities, independent of structure | Sections <a href="../chapters/ch08-business-capability-modelling.md#sec-capabilities-processes-functions">8.1</a> and <a href="../chapters/ch08-business-capability-modelling.md#sec-building-a-capability-map">8.2</a> |
| Target without transitions | A future-state picture with no intermediate states or dates | Target designed without migration planning | Transition architectures and work packages | <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-transition-architectures">Section 16.4</a> |
| Big-bang replacement | A core system replaced in a single cutover after years of build | Underestimating coexistence and data migration | Slice-by-slice replacement with wrapping and parallel runs | Sections <a href="../chapters/ch19-enterprise-transformation-and-modernization.md#sec-portfolio-modernization">19.2</a> and <a href="../chapters/ch19-enterprise-transformation-and-modernization.md#sec-transformation-failure">19.5</a> |
| Integration spaghetti | Hundreds of point-to-point interfaces; nobody can change the core | Project-by-project integration without standards | Integration styles, API products and a backbone | Sections <a href="../chapters/ch12-enterprise-integration-and-api-strategy.md#sec-integration-landscape">12.1</a> and <a href="../chapters/ch12-enterprise-integration-and-api-strategy.md#sec-integration-styles">12.2</a> |
| Lift and shift without exit | Workloads moved to the cloud with no cost or exit plan; costs rise | Migration measured by count of applications moved | Placement criteria, FinOps and exit assessment | Sections <a href="../chapters/ch14-cloud-and-platform-strategy.md#sec-enterprise-cloud-strategy">14.1</a> and <a href="../chapters/ch14-cloud-and-platform-strategy.md#sec-multicloud-sovereignty-exit">14.3</a> |
| Zombie applications | Applications reported as retired still run and cost money | Decommissioning declared before infrastructure is removed | Measure “switched off with infrastructure removed” | Sections <a href="../chapters/ch11-application-portfolio-management.md#sec-portfolio-rationalization">11.3</a> and <a href="../chapters/ch21-measuring-enterprise-architecture.md#sec-measures-without-gaming">21.5</a> |
| Vanity metrics | The scorecard reports activity counts that rise while outcomes do not | Measures chosen because they are easy to collect | Outcome measures, paired measures and case stories | Sections <a href="../chapters/ch21-measuring-enterprise-architecture.md#sec-ea-indicators">21.2</a> and <a href="../chapters/ch21-measuring-enterprise-architecture.md#sec-measures-without-gaming">21.5</a> |
| Governance theatre | Reviews are held, but decisions are taken elsewhere | Decision rights unclear or forums without authority | Decision rights matrix and governance effectiveness review | Sections <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-governance-structures">18.1</a> and <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-governance-effectiveness">18.6</a> |
| Reorganization as strategy | Structure changes repeatedly without changes to funding or ownership | Treating org charts as the lever for every problem | Align funding, ownership and team boundaries together | Sections <a href="../chapters/ch20-operating-model-and-organization-design.md#sec-product-orientation">20.2</a> and <a href="../chapters/ch20-operating-model-and-organization-design.md#sec-team-structures">20.3</a> |
| AI pilot purgatory | Many AI pilots, none in production, and no shared platform | Use cases funded without a portfolio or production path | AI portfolio, shared platform and stop criteria | Sections <a href="../chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-ai-portfolio">22.2</a> and <a href="../chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-ai-platforms">22.4</a> |
| Shadow AI | Staff use unapproved AI tools with company data | No approved alternative and no inventory | Approved tools, AI inventory and clear usage policy | Sections <a href="../chapters/ch11-application-portfolio-management.md#sec-saas-shadow-it">11.5</a> and <a href="../chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-ai-governance">22.3</a> |
| Green reporting without levers | Footprint is reported but no architecture decision changes it | Sustainability treated as reporting only | Link footprint measures to hosting, refresh and design decisions | Sections <a href="../chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-sustainability-reporting">23.1</a> and <a href="../chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-green-it">23.2</a> |



<a id="sec_e_8"></a>

## E.8 Using the Catalogue in Practice

A catalogue is useful only if it is used. The reference retailer used it in three ways. In architecture briefs, the domain architect named the patterns that applied to an initiative, so that teams could find the example and the standards behind each one. In reviews, reviewers cited anti-patterns by name in findings, which made findings shorter and less personal. In the yearly practice review, the core team counted how often each anti-pattern had been found and turned the most frequent into a change to a standard or a paved road; zombie applications, for example, led to the change of the decommissioning measure described in <a href="../chapters/ch21-measuring-enterprise-architecture.md#sec-measures-without-gaming">Section 21.5</a>.

Treat the catalogue as living. Add a pattern when the same solution has worked in at least two initiatives and a reviewer can state its trade-off; add an anti-pattern when the same failure has been found more than once. Retire an entry when a paved road or guardrail has made it obsolete.

---

← [Appendix D — EA Governance and Assurance Checklist](appendix-d-governance-and-assurance-checklist.md) · [Contents](../../README.md) · [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) →
