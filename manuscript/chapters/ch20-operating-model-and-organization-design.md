← [19. Enterprise Transformation and Modernization](ch19-enterprise-transformation-and-modernization.md) · [Contents](../../README.md) · [21. Measuring Enterprise Architecture](ch21-measuring-enterprise-architecture.md) →

<a id="sec-operating-model-organization"></a>

# 20. Operating Model and Organization Design

Architecture and organization shape each other. The way an enterprise integrates and standardizes its processes determines which platforms it needs; the way it organizes teams determines which architectures it can build and sustain; and the way it sources skills and services determines what it controls. Enterprise architects cannot design technology without considering the organization that will build and run it. This chapter explains operating models and their architectural consequences, the shift from project to product orientation, team structures at enterprise scale, sourcing, suppliers and ecosystems, and the relationship between architecture and culture. The socio-technical design of a single system and its teams is covered in the companion books.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The enterprise is unclear about which processes and data should be shared across business units.
> - Teams are organized by technology layer or by plan, build and run, and change is slow.
> - The enterprise is moving from projects to persistent product teams.
> - Important capabilities depend on suppliers whose architecture the enterprise does not control.
> - Architecture principles are agreed on paper but contradicted by how teams actually work.

> [!TIP]
>
> ### Key Takeaway
>
> Choose an operating model that states which processes and data are shared, design platforms to match it, organize persistent teams around value streams with platforms that reduce their cognitive load, source by capability classification so that the enterprise keeps the skills that differentiate it, and cultivate a culture in which information flows and architecture is a shared responsibility.

<a id="sec-operating-models"></a>

## 20.1 Operating Models: Integration and Standardization

An operating model describes how an enterprise delivers value through its organization, processes, information and technology. At enterprise level, its most consequential choices are how far business processes are standardized and how far data is integrated across business units. <a href="#fig-20-1">Figure 20.1</a> shows the four operating models by integration and standardization.



<a id="fig-20-1"></a>

![Four operating models by integration and standardization](../../assets/diagrams/rendered/ch20-operating-models.png)

*Figure 20.1: Four operating models by integration and standardization*



<a id="sec_20_1_1"></a>

### 20.1.1 The Integration and Standardization Model

**Definition.** Jeanne Ross, Peter Weill and David Robertson, in *Enterprise Architecture as Strategy*, define the operating model as the necessary level of business process integration and standardization for delivering goods and services to customers. Combining high or low integration with high or low standardization yields four models: diversification, coordination, replication and unification.

**Purpose.** It gives executives and architects a simple way to agree on what should be shared and what should be left to business units.

**What it includes.** Diversification: independent units with little shared data or process. Coordination: shared customer, product or supplier data with local processes. Replication: standardized processes with local data, typical of franchises. Unification: shared data and standardized processes across the enterprise. Different models for different parts of a large enterprise.

**Why it is needed.** Without an explicit operating model, each initiative decides what to share, and the estate becomes inconsistent. The operating model is a strategic choice that architecture must then implement through platforms and standards.

<a id="sec_20_1_2"></a>

### 20.1.2 The Foundation for Execution

**Definition.** The foundation for execution is the set of IT infrastructure and digitized business processes that automate an enterprise’s core capabilities, as defined by Ross, Weill and Robertson.

**Purpose.** It makes the operating model real, providing the shared platforms on which the enterprise’s daily operations run.

**What it includes.** The core diagram, which shows the key customers, processes, shared data and technologies that the operating model integrates or standardizes. Shared platforms and data products that implement it. Standards that apply across business units.

**Why it is needed.** An operating model that is not reflected in shared platforms remains a slogan. The foundation for execution turns the choice of coordination or unification into specific shared data and processes that new initiatives reuse.

<a id="sec_20_1_3"></a>

### 20.1.3 Architecture Maturity Stages

**Definition.** Ross, Weill and Robertson describe four stages of enterprise architecture maturity: business silos, standardized technology, optimized core and business modularity.

**Purpose.** It helps architects understand where the enterprise is on its path and what the next step requires.

**What it includes.** Business silos: each unit builds its own systems. Standardized technology: shared infrastructure and technology standards reduce cost. Optimized core: shared data and processes are digitized enterprise-wide. Business modularity: reusable modules allow fast reconfiguration of the business. The organizational learning required at each step.

**Why it is needed.** Enterprises cannot skip stages easily, because each builds the capabilities the next one needs. Recognizing the current stage helps set realistic ambitions and explains why some initiatives fail: they assume a maturity the enterprise has not yet reached.

<a id="sec_20_1_4"></a>

### 20.1.4 Operating Model Design Beyond Technology

**Definition.** Operating model design is the definition of how the enterprise organizes people, processes, governance, locations, suppliers and technology to deliver its strategy, often described using frameworks such as the operating model canvas.

**Purpose.** It ensures that organizational design and architecture design are consistent with each other.

**What it includes.** Value delivery chains linked to value streams (<a href="ch09-value-streams-processes-and-organization.md#sec-value-streams-processes-organization">Chapter 9</a>). Organization structure and decision rights. Locations and the work done at each. Suppliers and partners. Information and technology. Management system: planning, budgeting, performance measures. Links to the capability map, so that each capability’s organizational home is clear.

**Why it is needed.** Organization designers and architects often work separately and produce incompatible designs, for example a structure by channel and a platform architecture by capability. A shared view of the operating model aligns them.

<a id="sec_20_1_5"></a>

### 20.1.5 Changing the Operating Model

**Definition.** An operating model change moves the enterprise, or part of it, from one model to another, for example from diversification to coordination after an acquisition.

**Purpose.** It aligns the operating model with a changed strategy, market or structure.

**What it includes.** A clear statement of which data and processes will become shared, and when. Platform and data changes needed. Organizational changes in decision rights and roles. A transition plan linked to transition architectures (<a href="ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">Chapter 16</a>). Measures of progress, such as the share of customers in a shared customer record.

**Why it is needed.** Operating model changes are among the most demanding transformations, because they change who decides what. Architects contribute by making the implications concrete: which shared platforms must exist before decision rights can move.

<a id="sec_20_1_6"></a>

### 20.1.6 Shared Services and Locations

**Definition.** Shared services are business or technology functions, such as finance operations, human resources administration or the service desk, that serve several business units from a common organization, often in selected locations.

**Purpose.** They capture economies of scale and consistency for functions that do not differentiate the business units they serve.

**What it includes.** Choice of functions to share, based on the operating model and capability classification. Service catalogues and service levels for internal customers. Location choices balancing cost, skills, time zones and resilience. Standard processes and platforms, which are a precondition for sharing. Governance in which business units have a voice in priorities.

**Why it is needed.** Shared services that run on different platforms for each business unit deliver little of their promised saving. Architecture makes sharing possible by standardizing the processes and platforms first; organization design then moves the work.

**Example.** The reference retailer chose a coordination model: shared customer, product, order and stock data across channels, with channel-specific processes where they differ. The acquired business moved from diversification to coordination during integration. The core diagram showed customers, orders and stock as the shared data, and the order and stock data products and APIs as the foundation for execution.

> [!WARNING]
>
> ### Common Pitfall
>
> Unification by default. The architecture team assumes that every process and data set should be standardized and integrated across the enterprise. Units with genuinely different markets are forced onto common processes that serve none of them well. Decide the operating model with the business, and standardize only where the strategy requires it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose an operating model for a business area.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Coordination | Shared customers or products; distinct local processes | Shared data platforms; local process freedom |
> | Replication | Standard way of working repeated across sites | Standard processes; local data and autonomy |
> | Unification | Integrated operations and standard processes give advantage | Lowest cost and highest consistency; least local flexibility |

<a id="sec-product-orientation"></a>

## 20.2 Product and Project Orientation

The way an enterprise organizes delivery, around temporary projects or persistent products, affects its architecture as much as any technology choice. Product orientation changes funding, team design and governance, and it requires architects to define product boundaries that make sense. <a href="#fig-20-2">Figure 20.2</a> traces the path from project to product orientation.



<a id="fig-20-2"></a>

![From project to product orientation](../../assets/diagrams/rendered/ch20-orientation.png)

*Figure 20.2: From project to product orientation*



<a id="sec_20_2_1"></a>

### 20.2.1 Project Orientation

**Definition.** Project orientation organizes change into temporary initiatives with fixed scope, budget and schedule, staffed by teams that disband when the project closes.

**Purpose.** It provides control for bounded change with a clear end.

**What it includes.** Project management offices, stage gates and project-based funding (<a href="ch17-investment-portfolio-and-value-management.md#sec-investment-value">Chapter 17</a>). Separation of build (projects) from run (operations). Handovers between project teams and support teams.

**Why it is needed.** Project orientation remains appropriate for some changes, such as a data centre exit or a regulatory deadline. Its limitations appear when applied to continuously evolving software: knowledge leaves with each team, run teams inherit systems they did not design and quality suffers at each handover.

<a id="sec_20_2_2"></a>

### 20.2.2 Product Orientation

**Definition.** Product orientation organizes delivery around persistent teams that own a product, platform or value stream end to end, from discovery to operation, as described by Mik Kersten in *Project to Product*.

**Purpose.** It aligns teams with customer and business outcomes and keeps knowledge in stable teams.

**What it includes.** Product owners accountable for outcomes. Teams that build and run their products. Funding by product or value stream. Outcome measures and flow metrics. Continuous discovery and delivery.

The two orientations differ across funding, teams, governance and measures, as the table compares.

<a id="tbl-20-1"></a>



Table 20.1: Project and product orientation compared

| Dimension | Project orientation | Product orientation |
|:---|:---|:---|
| Funding | Per project, approved through a business case | Per product or value stream, for a period |
| Teams | Temporary; disband after delivery | Persistent; build and run their products |
| Accountability | Scope, time and budget | Outcomes for customers and the business |
| Governance | Stage gates and change control | Guardrails, roadmaps and outcome reviews |
| After delivery | Handover to support teams | The same team runs and evolves the product |
| Measures | Delivery against plan | Outcome measures and flow metrics |



**Why it is needed.** Digital products are never finished. Persistent teams learn their domain, improve their architecture over time and respond to change without the overhead of starting new projects.

<a id="sec_20_2_3"></a>

### 20.2.3 Defining Product Boundaries

**Definition.** Product boundary design is the definition of what each product includes, using business capabilities, value streams, customer journeys and bounded contexts as guides.

**Purpose.** It gives each team a coherent scope with minimal dependencies on others.

**What it includes.** Customer-facing products, such as the storefront or mobile app. Capability products, such as order orchestration or pricing. Platform products, such as the developer or data platform. Data products (<a href="ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">Chapter 10</a>). Alignment with capability and domain boundaries. A product catalogue in the repository linking products to capabilities, applications and teams.

**Why it is needed.** Products defined by existing applications or org charts reproduce existing dependencies. Boundaries based on capabilities and domains, the architect’s core models, produce teams that can deliver independently.

<a id="sec_20_2_4"></a>

### 20.2.4 Coexistence of Projects and Products

**Definition.** A hybrid delivery model combines product teams for continuous change with projects for bounded change, with explicit rules for how they interact.

**Purpose.** It lets the enterprise use the right model for each kind of change.

**What it includes.** Projects that deliver into products, with the receiving product team involved from the start. Product teams that host project work in their backlogs. Clear ownership of the result after the project ends. Portfolio rules on which model applies to which investment.

**Why it is needed.** Few enterprises become fully product-oriented. Without rules, projects build systems that no product team will own, and product teams are interrupted by projects they did not plan for.

<a id="sec_20_2_5"></a>

### 20.2.5 The Role of Architecture in Product Organizations

**Definition.** Architecture in product organizations shifts from designing solutions for projects to designing the boundaries, platforms and guardrails within which product teams design their own solutions.

**Purpose.** It keeps the enterprise coherent while respecting the autonomy that product teams need.

**What it includes.** Domain architects aligned with product groups. Product boundaries and interfaces as architecture decisions. Platforms and paved roads (<a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>). Guardrails and policy as code (<a href="ch18-enterprise-architecture-governance.md#sec-ea-governance">Chapter 18</a>). Product roadmaps reviewed against the target.

**Why it is needed.** Architects who keep designing every solution become a bottleneck in a product organization. Those who shape boundaries, platforms and guardrails multiply their influence across many teams.

<a id="sec_20_2_6"></a>

### 20.2.6 Measuring Products

**Definition.** Product measurement is the set of indicators that show whether a product delivers its intended outcomes and whether its team can keep improving it.

**Purpose.** It replaces project measures of scope, time and budget with measures suited to persistent products.

**What it includes.** Outcome measures linked to the goals the product serves, such as conversion or order cancellations. Flow measures such as flow velocity, flow time, flow load and flow efficiency from Mik Kersten’s flow framework. Delivery measures such as deployment frequency and change failure rate. Health measures such as technical debt and team satisfaction. Reviews of these measures in place of stage gates.

**Why it is needed.** Product funding without product measures becomes a blank cheque. Balanced measures let the portfolio see which products deserve more investment and which need attention, and they give teams evidence to improve their own work.

**Example.** The reference retailer moved its commerce, merchandising and supply chain domains to product orientation, with a product catalogue of 31 products linked to capabilities: customer-facing products, such as the storefront and the store app, capability products, such as order orchestration and pricing, and four platform products. The data centre exit and the ERP retirement remained projects that delivered into these products.

> [!WARNING]
>
> ### Common Pitfall
>
> Products that mirror applications. The enterprise renames each existing application as a product and its support team as a product team. Dependencies between “products” are as dense as before, and no team can deliver a customer outcome alone. Define products around capabilities and value streams, and accept that some applications will be split or shared.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to define product boundaries.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | By customer journey or channel | Customer experience is the main differentiator | Clear customer focus; shared capabilities may be duplicated |
> | By business capability | Capabilities are reused across journeys | Reuse and clear ownership; journeys need coordination |
> | By existing application | Short-term transition only | Easy to start; preserves old dependencies |

<a id="sec-team-structures"></a>

## 20.3 Team Structures at Enterprise Scale

Conway’s law observes that systems tend to mirror the communication structures of the organizations that build them. At enterprise scale, team structures determine which architectures are feasible. Architects and organization designers must design them together. <a href="#fig-20-3">Figure 20.3</a> shows the team types and interaction modes.



<a id="fig-20-3"></a>

![Team types and interaction modes](../../assets/diagrams/rendered/ch20-teams.png)

*Figure 20.3: Team types and interaction modes*



<a id="sec_20_3_1"></a>

### 20.3.1 Conway’s Law at Enterprise Scale

**Definition.** Conway’s law states that organizations design systems whose structure copies their communication structure. The inverse Conway manoeuvre deliberately shapes teams to produce the desired architecture.

**Purpose.** It reminds architects that team structure is an architectural decision.

**What it includes.** Analysis of how current team boundaries match or contradict the target architecture. Team designs that follow domain and capability boundaries. Recognition that reorganizations change architecture over time, and that architecture changes need organizational changes to last.

**Why it is needed.** An architecture that requires teams to coordinate constantly across organizational boundaries will erode. A target with three integration platforms, for example, will not survive an organization with four separate integration teams in different departments.

<a id="sec_20_3_2"></a>

### 20.3.2 Team Topologies

**Definition.** Team Topologies, described by Matthew Skelton and Manuel Pais, defines four fundamental team types (stream-aligned, platform, enabling and complicated-subsystem) and three interaction modes (collaboration, X-as-a-service and facilitating).

**Purpose.** It provides a vocabulary and patterns for designing teams for fast flow.

**What it includes.** Stream-aligned teams aligned to a value stream or product. Platform teams that provide internal services to reduce stream-aligned teams’ cognitive load. Enabling teams that help others acquire capabilities. Complicated-subsystem teams for areas needing deep specialist knowledge. Interaction modes chosen deliberately and changed over time.

**Why it is needed.** Ad hoc team designs create overloaded teams and unclear dependencies. A shared vocabulary allows architects, managers and teams to discuss team design explicitly and to connect it with the platform strategy (<a href="ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy">Chapter 14</a>).

<a id="sec_20_3_3"></a>

### 20.3.3 Cognitive Load and Team Size

**Definition.** Cognitive load is the amount of information and responsibility a team must hold to do its work. Team size and scope should keep it within what a team can handle.

**Purpose.** It sets limits on how much a single team can own, which shapes product and platform boundaries.

**What it includes.** Small, stable teams of around five to nine people. Scope limited to a domain the team can understand deeply. Platforms that absorb infrastructure, security and integration complexity. Regular review of team load, for example through surveys or the number of systems owned.

**Why it is needed.** Overloaded teams cut corners, accumulate debt and slow down. Architecture that increases the number of technologies or systems per team increases load; platforms and paved roads reduce it.

<a id="sec_20_3_4"></a>

### 20.3.4 Scaling Structures

**Definition.** Scaling structures group teams into larger units, such as domains, tribes, release trains or product groups, with shared leadership, planning and architecture.

**Purpose.** They coordinate many teams that contribute to the same value stream or domain.

**What it includes.** Domains aligned with the capability map and data domains (<a href="ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">Chapter 10</a>). Groups of five to twelve teams under shared product and technical leadership. Domain architects and shared planning events. Scaled frameworks such as SAFe release trains, or lighter alternatives. Communities of practice across domains for disciplines such as architecture, security and data.

**Why it is needed.** Large enterprises have more teams than any leader can coordinate directly. Scaling structures that follow architecture domains keep the dependencies inside each group, where they are easiest to manage.

<a id="sec_20_3_5"></a>

### 20.3.5 Where Architects Sit

**Definition.** Architect placement is the decision on where architects are located in the organization: in a central team, in domains, in teams or in a combination.

**Purpose.** It balances enterprise coherence with closeness to delivery.

**What it includes.** Central enterprise architects for principles, targets and cross-domain decisions. Domain architects embedded in domain leadership. Solution or software architects within teams or groups of teams. Communities of practice linking them. Reporting lines and career paths for architects (<a href="ch02-enterprise-architecture-practice.md#sec-enterprise-architecture-practice">Chapter 2</a>).

**Why it is needed.** Central architects lose touch with delivery; embedded architects lose the enterprise view. A federated placement with strong communities, as described in <a href="ch02-enterprise-architecture-practice.md#sec-enterprise-architecture-practice">Chapter 2</a>, captures both.

<a id="sec_20_3_6"></a>

### 20.3.6 Reorganizing Safely

**Definition.** Safe reorganization is the planning of team and structure changes so that services keep running, ownership is never ambiguous and knowledge is not lost during the transition.

**Purpose.** It protects operations and people while the organization changes shape.

**What it includes.** An ownership map from the repository showing which team owns each application, interface, data product and platform before and after the change. No system without an owner on any day of the transition. Handover periods with paired work between old and new owners. Updates to on-call rotas, support groups and access rights. Waves by domain rather than a single switch for the whole organization. Consultation with staff and their representatives where required.

**Why it is needed.** Reorganizations often leave systems orphaned: the old team has moved on and the new team does not yet know it owns them. Incidents during this period are handled slowly and the new structure starts with a loss of confidence. The repository’s ownership data makes the transition visible and checkable.

**Example.** The reference retailer organized technology into four domains (commerce, merchandising, supply chain and finance) with 26 stream-aligned teams, four platform teams (developer, data, integration and store edge), three enabling teams (security, reliability and data enablement) and two complicated-subsystem teams (pricing engine and demand forecasting). The integration team of nine became four enablement engineers in the integration platform team and five engineers in domain teams.

> [!WARNING]
>
> ### Common Pitfall
>
> Reorganizing without the architecture. The enterprise reorganizes into product teams but leaves the architecture unchanged. Teams that own parts of a shared monolith still need to coordinate every release, and the new structure produces frustration rather than flow. Plan team and architecture changes together, and accept that one may need to lead the other by a few months.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose a scaling structure for a domain.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Lightweight domain groups | Few teams; dependencies are low | Low overhead; relies on informal coordination |
> | Scaled framework with release trains | Many teams contribute to one value stream | Synchronized planning; process overhead |
> | Platform-centred structure | Teams share heavy infrastructure | Reduced load for stream-aligned teams; platform must be run as a product |

The *Software Architecture Handbook* applies Conway’s law and Team Topologies to the teams of a single system in [Section 24.2](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch24-socio-technical-architecture.md#sec-team-topologies).

<a id="sec-sourcing-ecosystems"></a>

## 20.4 Sourcing, Suppliers and Ecosystems

No enterprise builds everything itself. Decisions about what to build, buy, outsource or obtain from partners shape the architecture and determine which knowledge the enterprise keeps. Enterprise architects contribute the capability view that makes sourcing decisions coherent. <a href="#fig-20-4">Figure 20.4</a> shows sourcing by capability classification.



<a id="fig-20-4"></a>

![Sourcing by capability classification](../../assets/diagrams/rendered/ch20-sourcing.png)

*Figure 20.4: Sourcing by capability classification*



<a id="sec_20_4_1"></a>

### 20.4.1 Sourcing Strategy

**Definition.** A sourcing strategy defines how the enterprise obtains the skills, services and solutions it needs: internal staff, contractors, managed services, software products, outsourcing or partnerships.

**Purpose.** It aligns sourcing with strategy, cost and risk, rather than leaving it to individual contracts.

**What it includes.** Sourcing principles linked to capability classification: insource core skills for differentiating capabilities, buy products and services for parity capabilities. Criteria for outsourcing, such as scale, specialist skills and flexibility. Rules for knowledge retention, such as keeping product ownership and architecture in-house.

**Why it is needed.** Enterprises that outsource differentiating capabilities lose the knowledge that distinguishes them; those that build commodity functions waste resources. A sourcing strategy based on the capability map avoids both mistakes.

<a id="sec_20_4_2"></a>

### 20.4.2 Strategic Supplier Management

**Definition.** Strategic supplier management is the active management of the small number of suppliers on which important capabilities depend, including their architecture, roadmaps, risk and exit options.

**Purpose.** It ensures that key suppliers support the enterprise’s architecture direction and that the enterprise can respond if a supplier fails or changes.

**What it includes.** Supplier tiering by criticality (<a href="ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">Chapter 15</a>). Architecture reviews of supplier roadmaps and alignment with the target. Contract clauses on standards, data and exit (<a href="ch18-enterprise-architecture-governance.md#sec-ea-governance">Chapter 18</a>). Concentration risk analysis. Regular joint architecture sessions with strategic suppliers.

**Why it is needed.** Suppliers’ product decisions can force changes on the enterprise, such as forced upgrades or end of support. Enterprises that understand their suppliers’ roadmaps plan for these changes; those that do not are surprised by them.

<a id="sec_20_4_3"></a>

### 20.4.3 Managing Multi-Supplier Environments

**Definition.** A multi-supplier environment is one in which several suppliers provide services that must work together, sometimes managed through service integration and management (SIAM) practices.

**Purpose.** It ensures end-to-end service quality when no single supplier controls the whole.

**What it includes.** A service integrator role, internal or external. Common standards for interfaces, monitoring and incident management. Shared service levels for end-to-end services. Architecture that defines responsibilities at each interface. Collaboration agreements between suppliers.

**Why it is needed.** When an important business service crosses several suppliers, failures happen at the boundaries and each supplier blames another. Clear interfaces and end-to-end accountability are architecture decisions as much as contractual ones.

<a id="sec_20_4_4"></a>

### 20.4.4 Ecosystems and Platforms

**Definition.** A business ecosystem is a network of partners, such as marketplaces, carriers, payment providers and suppliers, that together deliver value to customers, often connected through the enterprise’s APIs and platforms.

**Purpose.** It allows the enterprise to offer more than it can produce alone.

**What it includes.** Partner onboarding processes and APIs (<a href="ch12-enterprise-integration-and-api-strategy.md#sec-enterprise-integration-api">Chapter 12</a>). Data sharing agreements. Platform business models, such as marketplaces that host third-party sellers. Governance of partner access and quality. Measures of ecosystem health, such as partner onboarding time and partner-generated revenue.

**Why it is needed.** Retail, finance and many other sectors increasingly compete as ecosystems. An architecture designed for internal use only cannot onboard partners quickly; one designed with partner APIs and clear data sharing rules can.

<a id="sec_20_4_5"></a>

### 20.4.5 Retaining Architecture Knowledge

**Definition.** Knowledge retention is the set of practices that keep critical architecture and domain knowledge in the enterprise when work is outsourced or people leave.

**Purpose.** It prevents dependency on suppliers or individuals for understanding how the enterprise works.

**What it includes.** In-house ownership of architecture, product management and key technical roles. Repository updates as supplier deliverables. Documentation of decisions and interfaces. Rotation of internal staff into supplier-run work. Exit plans that include knowledge transfer.

**Why it is needed.** Enterprises that outsource both the work and the understanding of it cannot evaluate proposals, negotiate changes or switch suppliers. Keeping the architecture function in-house is one of the most important sourcing decisions.

<a id="sec_20_4_6"></a>

### 20.4.6 Skills and Capability Building

**Definition.** Skills planning is the identification of the skills the target architecture requires and the plan to obtain them through hiring, training, partnering or rotation.

**Purpose.** It ensures that the organization can build and run the architecture it is designing.

**What it includes.** A skills inventory linked to the technology reference model (<a href="ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards">Chapter 13</a>). Gaps between current skills and those needed by the target and roadmap. Training paths for staff whose technologies are being retired. Hiring plans for scarce skills. Use of partners to bridge gaps while internal skills grow. Measures such as the number of engineers certified on paved roads.

**Why it is needed.** Architecture targets often assume skills the organization does not have. Retiring a legacy platform also threatens the roles of people who know it best. Planning skills alongside the roadmap keeps the knowledge of experienced staff and gives them a future in the new architecture.

**Example.** The reference retailer applied “insource for differentiation”: order orchestration, stock visibility and pricing were built by internal teams, with the share of internal engineers in those domains rising from 45 to 60 percent. Parity capabilities used SaaS products and managed services. Strategic technology suppliers were reduced from 14 to 6, each with a yearly architecture roadmap session.

> [!WARNING]
>
> ### Common Pitfall
>
> Outsourcing the architecture. Design authority for a critical platform is delegated to the supplier that runs it, and over time the enterprise can no longer evaluate the supplier’s proposals or plan an exit. Keep architecture, product ownership and key design decisions in-house, even when delivery is outsourced.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to source a capability.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Insource | Differentiating capability; knowledge is strategic | Control and learning; hiring and retention effort |
> | Buy product or managed service | Parity capability with mature market offerings | Speed and lower cost; dependence on supplier roadmap |
> | Partner in an ecosystem | Value comes from complementary offerings | Broader offer; governance and data sharing complexity |

The *Solutions Architecture Handbook* describes build, buy and managed services for a solution in [Section 18.2](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch18-architecture-evolution-and-economics.md#sec_18_2).

<a id="sec-architecture-culture"></a>

## 20.5 Architecture and Culture

Culture determines whether architecture is practised or only documented. The same principles produce different results in an organization where information flows freely and one where it is hidden. Enterprise architects influence culture through how they work, and they depend on it for their effectiveness. <a href="#fig-20-5">Figure 20.5</a> shows the organizational culture types and what changed at the reference retailer in two years.



<a id="fig-20-5"></a>

![Organizational culture types and what changed at the reference retailer in two years](../../assets/diagrams/rendered/ch20-culture.png)

*Figure 20.5: Organizational culture types and what changed at the reference retailer in two years*



<a id="sec_20_5_1"></a>

### 20.5.1 Culture and Delivery Performance

**Definition.** Organizational culture is the set of shared values, beliefs and behaviours that shape how people work together. Ron Westrum’s typology distinguishes pathological (power-oriented), bureaucratic (rule-oriented) and generative (performance-oriented) cultures.

**Purpose.** It links culture to measurable outcomes, as shown in research on software delivery performance.

**What it includes.** The research reported by Nicole Forsgren, Jez Humble and Gene Kim in *Accelerate*, which found that generative cultures are associated with higher software delivery and organizational performance. Characteristics of generative cultures: high cooperation, messengers trained rather than punished, shared risks, bridging encouraged, failure leading to inquiry and novelty implemented.

**Why it is needed.** Architecture depends on information flowing across boundaries: teams sharing decisions, raising exceptions and reporting problems. In pathological cultures, this information is hidden, and architecture governance sees only what people want it to see.

<a id="sec_20_5_2"></a>

### 20.5.2 Engineering Culture at Scale

**Definition.** Engineering culture at scale is the set of practices and norms that allow many teams to work on a large estate sustainably, such as code review, shared tooling, documentation and blameless post-incident reviews.

**Purpose.** It makes quality and sustainability part of everyday work rather than a separate effort.

**What it includes.** Practices described in *Software Engineering at Google* by Titus Winters, Tom Manshreck and Hyrum Wright, such as treating software engineering as programming integrated over time, investment in shared tools and policies for deprecation. Inner source and shared ownership of common libraries. Documentation as part of the definition of done.

**Why it is needed.** Many architectural problems are the accumulated result of everyday shortcuts. Engineering culture determines whether these are corrected continuously or left to grow. Architects can reinforce good practices through paved roads and standards that make them the default.

<a id="sec_20_5_3"></a>

### 20.5.3 Agile Values and Architecture

**Definition.** Agile values emphasize individuals and interactions, working software, customer collaboration and responding to change. Their relationship with architecture is often misunderstood as opposition.

**Purpose.** It helps architects work with agile teams rather than against them.

**What it includes.** Emergent design within teams, combined with intentional architecture across teams. Architecture as a collaborative activity, with architects participating in team events. Mike Cohn’s observations in *Succeeding with Agile* on how organizations adopt agile practices and the role of architecture in them. Lightweight documentation of decisions rather than heavy upfront documents.

**Why it is needed.** Architects who present themselves as gatekeepers create resistance in agile organizations; those who work as collaborators gain influence. Agile values are compatible with strong architecture when it is practised as a shared responsibility.

<a id="sec_20_5_4"></a>

### 20.5.4 Shared Ownership of Architecture

**Definition.** Shared architecture ownership is a culture in which architecture is considered a responsibility of all technical staff, with architects as facilitators, rather than the exclusive domain of an architecture team.

**Purpose.** It scales architectural thinking beyond the small number of people with architect titles.

**What it includes.** Architecture training for engineers and product owners. Communities of practice open to all. Decision records written by teams. The advice process for decisions with wide impact. Recognition of engineers who improve shared capabilities. Architects who coach rather than decide.

**Why it is needed.** No architecture team can make or check every decision in a large enterprise. When engineers understand and share architectural goals, most decisions are aligned without governance intervention.

<a id="sec_20_5_5"></a>

### 20.5.5 Changing Culture Through Architecture Practice

**Definition.** Cultural influence through architecture practice is the deliberate use of the practice’s own behaviour, processes and artefacts to encourage the culture the enterprise needs.

**Purpose.** It recognizes that architects shape culture through what they do, not only through what they say.

**What it includes.** Open publication of decisions, models and exceptions. Blameless reviews of architecture failures. Fast, helpful governance. Celebrating teams that retire systems or improve platforms. Measuring and acting on satisfaction with architecture services. Architects visibly following their own principles.

**Why it is needed.** Culture changes slowly and through example. A practice that publishes everything, admits its mistakes and serves teams well shows the behaviour it wants to see, and over time it earns the trust on which its influence depends.

<a id="sec_20_5_6"></a>

### 20.5.6 Psychological Safety and Learning

**Definition.** Psychological safety is a shared belief within a team that it is safe to take interpersonal risks, such as admitting a mistake, raising a concern or challenging a decision.

**Purpose.** It allows problems with the architecture to surface early, while they are still cheap to fix.

**What it includes.** Blameless post-incident and post-implementation reviews. Leaders and architects who ask for challenge and respond to it constructively. Exception processes that treat deviation as information rather than as misconduct. Retrospectives that cover architecture as well as process.

**Why it is needed.** Architecture problems are usually known to someone long before they become incidents. Where people fear blame, that knowledge stays hidden; where they feel safe, it reaches the people who can act on it.

**Example.** The reference retailer added Westrum’s culture questions to its yearly engineering survey. In two years, the share of teams reporting generative characteristics rose from 38 to 61 percent, the commerce teams moved from weekly to daily deployments and the architecture community of practice grew from the eight architects to more than 70 regular participants.

> [!WARNING]
>
> ### Common Pitfall
>
> The architecture ivory tower. Architects produce models and standards in isolation, present them as finished and are surprised when teams ignore them. Work in the open, invite challenge, spend time with teams and treat the adoption of architecture as the measure of its success.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how architects engage with teams.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Architects decide and teams implement | Low team maturity; high-risk changes | Consistent decisions; low engagement and slow scale |
> | Architects advise, teams decide | Mature teams; decision records in use | Scales well; needs strong guardrails and trust |
> | Architects coach and build communities | Building architectural capability across the enterprise | Long-term capability; slower initial results |

The *Software Architecture Handbook* describes how architects facilitate decisions within teams in [Section 24.5](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch24-socio-technical-architecture.md#sec-facilitating-decisions).

<a id="sec-organization-worked-example"></a>

## 20.6 Worked Example — Organizing Technology Around Value Streams

*In practice:* At the start of the strategy, the reference retailer’s technology organization was divided into plan, build and run departments, with applications grouped by technology. Delivery of changes that crossed the storefront, order management and stores took months. The chief information officer asked the chief architect and the head of people to design a new organization aligned with the target architecture.

**Context and constraints.** About 380 internal technology staff worked with several suppliers. The target architecture defined four domains, data products and four platforms. The commerce division was moving to lean portfolio management. The acquisition would add the acquired business’s technology staff during the reorganization. Labour agreements required consultation before role changes.

**Step 1 — Domains and products.** The capability map and data domains defined four technology domains. Within each, products were defined around capabilities and journeys, producing a catalogue of 31 products.

**Step 2 — Team design.** Teams were designed with Team Topologies: 26 stream-aligned teams, four platform teams, three enabling teams and two complicated-subsystem teams. Each team’s cognitive load was checked against the number of systems and technologies it would own.

**Step 3 — Architecture alignment.** For each team, the architects checked that its products could be changed and deployed without regular coordination with other teams. Where they could not, the architecture roadmap was adjusted, for example by bringing forward the Orders API so that the storefront and order teams could work independently.

**Step 4 — Sourcing.** Differentiating products were staffed mainly with internal engineers; parity products used SaaS and managed services with small internal product teams. Strategic suppliers were consolidated from 14 to 6.

**Step 5 — Transition.** The reorganization ran in three waves, domain by domain, starting with commerce. The acquired business’s staff joined their target domains in the second wave.

**Step 6 — Measures.** Each product received outcome, flow and health measures, reviewed quarterly by the domain leadership, and the engineering survey added cognitive load and culture questions.

**Alternatives considered.** Organizing by channel (online, stores, call centre) was rejected because it would have duplicated the shared order and stock capabilities that the coordination operating model required. Keeping the plan, build and run structure with agile methods inside it was rejected because handovers, not methods, were the main cause of delay.

**Failure scenario.** After the first wave, the order orchestration team owned eleven systems, including three legacy batch interfaces, and its delivery slowed. A cognitive load review moved two systems to the integration platform team and scheduled the batch interfaces for retirement, after which the team’s lead time returned to target.

**Outcome.** After two years, lead time for changes that crossed storefront and orders fell from about ten weeks to two, commerce teams deployed daily and the engineering survey showed a rise in generative culture from 38 to 61 percent.

<a id="tbl-20-2"></a>



Table 20.2: Reference retailer operating model and organization facts

| Fact | Value |
|:---|:---|
| Operating model | Coordination (shared customer, product, order and stock data) |
| Internal technology staff | ~380 |
| Technology domains | 4: commerce, merchandising, supply chain, finance |
| Product catalogue | 31 products |
| Teams | 26 stream-aligned, 4 platform, 3 enabling, 2 complicated-subsystem |
| Strategic technology suppliers | 14 → 6 |
| Internal engineers in differentiating domains | 45% → 60% |
| Cross-product lead time | ~10 weeks → 2 weeks |
| Generative culture (survey) | 38% → 61% of teams |
| Architecture community of practice | 8 architects → 70+ regular participants |



> [!NOTE]
>
> ### Review Checklist — Operating Model and Organization Design
>
> - The operating model states which data and processes are shared across units.
> - Shared platforms and data products implement the operating model’s foundation for execution.
> - The enterprise knows its architecture maturity stage and plans the next step.
> - Organization design and architecture design use the same capability and domain model.
> - Product boundaries follow capabilities, journeys and domains, not existing applications.
> - Projects deliver into products that will own the result.
> - Team boundaries match the target architecture, and mismatches are planned for.
> - Team types and interaction modes are explicit, and cognitive load is reviewed.
> - Scaling structures keep dependencies inside domains.
> - Architects are placed centrally, in domains and near teams, with strong communities.
> - Sourcing follows capability classification, and differentiating skills are kept in-house.
> - Strategic suppliers are tiered, and their roadmaps are reviewed against the target.
> - Ecosystem partners are onboarded through APIs with clear data sharing rules.
> - Architecture knowledge is retained when work is outsourced.
> - Culture is measured, for example with Westrum’s typology, and acted upon.
> - Architects work in the open and share ownership of architecture with teams.

<a id="sec_20_7"></a>

## 20.7 Chapter Review

<a id="sec_20_7_1"></a>

### 20.7.1 Key Takeaways

- The operating model (coordination, replication or unification) sets how much business areas share processes and data.
- Product orientation gives long-lived teams ownership of outcomes; define product boundaries by business capability rather than by existing application.
- Team structures at scale range from lightweight domain groups to release trains and platform-centred structures.
- Sourcing a capability means insourcing it, buying a product or managed service, or partnering in an ecosystem.
- Architecture and culture shape each other: architects who advise and coach build more capacity than architects who only decide.

<a id="sec_20_7_2"></a>

### 20.7.2 Review Questions

1.  How does the choice between coordination, replication and unification shape the architecture of a business area (<a href="#sec-operating-models">Section 20.1</a>)?
2.  How should product boundaries be defined, and why not by existing application (<a href="#sec-product-orientation">Section 20.2</a>)?
3.  Which scaling structure fits a domain, and what does each cost in coordination (<a href="#sec-team-structures">Section 20.3</a>)?
4.  How should architects engage with teams, and what does each style do to the culture (<a href="#sec-architecture-culture">Section 20.5</a>)?
5.  In the value stream example, why was organizing by channel rejected, and how was the cognitive load of the order orchestration team reduced (<a href="#sec-organization-worked-example">Section 20.6</a>)?

<a id="sec_20_8"></a>

## 20.8 Further Reading

<!-- library:further-reading ch20 -->

- Ross, J. W., Weill, P. and Robertson, D. C. *Enterprise Architecture as Strategy*. Harvard Business School Press, 2006. Operating models, the foundation for execution and architecture maturity stages.
- Skelton, M. and Pais, M. *Team Topologies: Organizing Business and Technology Teams for Fast Flow*, 2nd ed. IT Revolution, 2025. Team types, interaction modes and cognitive load.
- Kersten, M. *Project to Product*. IT Revolution, 2018. Product orientation and flow.
- Forsgren, N., Humble, J. and Kim, G. *Accelerate: The Science of Lean Software and DevOps*. IT Revolution, 2018. Delivery performance and culture.
- Winters, T., Manshreck, T. and Wright, H. *Software Engineering at Google*. O’Reilly Media, 2020. Engineering culture and practices at scale.
- Cohn, M. *Succeeding with Agile*. Addison-Wesley, 2009. Organizational change for agile delivery.
- Westrum, R. “A Typology of Organisational Cultures.” *Quality and Safety in Health Care* 13(Suppl II), 2004, pp. ii22–ii27. Pathological, bureaucratic and generative cultures.

<!-- /library -->

- *Solutions Architecture Handbook*, [Section 4.10](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch04-architecture-governance.md#sec_4_10): teams and architecture for solutions.
- *Software Architecture Handbook*, [Chapter 24](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch24-socio-technical-architecture.md): socio-technical architecture of a single system.
- Section 20.3 in the security trilogy: *Detection and Incident Response Handbook*, [Section 2.3, From Tiers to Engineering-Led Teams](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch02-security-operations-operating-model.md#sec-soc-team-structures) and [Chapter 23, Evolving the Detection and Response Capability](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch23-evolving-capability.md#sec-evolving-capability).

---

← [19. Enterprise Transformation and Modernization](ch19-enterprise-transformation-and-modernization.md) · [Contents](../../README.md) · [21. Measuring Enterprise Architecture](ch21-measuring-enterprise-architecture.md) →
