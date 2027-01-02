← [4. Adjacent Frameworks and Bodies of Knowledge](ch04-adjacent-frameworks-and-bodies-of-knowledge.md) · [Contents](../../README.md) · [6. Enterprise Principles, Policies and Standards](ch06-enterprise-principles-policies-and-standards.md) →

<a id="sec-modelling-repository"></a>

# 5. Modelling and the Architecture Repository

Enterprise architecture depends on models: structured descriptions of capabilities, processes, information, applications and technology and of the relationships between them. A drawing on a slide can explain an idea, but only a model held in a repository can answer questions such as which applications support a capability, which business services depend on a data centre or what an initiative will change. This chapter explains how to define the metamodel that structures those models, how to use the <span data-source="archimate-3-2">ArchiMate</span> language, how to communicate through viewpoints, how to build and populate the repository, how to keep its data trustworthy and how to manage parts of the enterprise model as code. Choosing the framework that frames this work is the subject of <a href="ch03-enterprise-architecture-frameworks.md#sec-enterprise-architecture-frameworks">Chapter 3</a>.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The architecture practice is choosing or replacing a modelling tool or repository.
> - Diagrams are drawn by hand and contradict one another.
> - Executives ask questions the architecture team cannot answer without weeks of analysis.
> - The application inventory is incomplete, out of date or owned by nobody.
> - Teams already keep architecture descriptions as code and want them connected to the enterprise view.

> [!TIP]
>
> ### Key Takeaway
>
> Model only what supports a decision, in one metamodel and one repository, with an owner for every element type and a measured standard of data quality. A small model that people trust is worth more than a large one that nobody updates.

<a id="sec-metamodels"></a>

## 5.1 Metamodels and the Content Framework

A metamodel defines the types of element an enterprise model may contain, the attributes each type carries and the relationships allowed between types. It is the schema of the repository. A content framework adds the artifacts — catalogues, matrices and diagrams — that the metamodel supports. This section explains how to design a metamodel that is complete enough for the enterprise’s decisions and small enough to maintain. <a href="#fig-5-1">Figure 5.1</a> shows a minimal enterprise metamodel centred on business capabilities.



<a id="fig-5-1"></a>

![A minimal enterprise metamodel centred on business capabilities](../../assets/diagrams/rendered/ch05-metamodel.png)

*Figure 5.1: A minimal enterprise metamodel centred on business capabilities*



<a id="sec_5_1_1"></a>

### 5.1.1 What a Metamodel Is

**Definition.** A metamodel is a model of the models: the element types, attributes and relationship types that the enterprise uses to describe itself, with rules about which relationships are allowed between which types.

**Purpose.** It makes descriptions comparable and queryable. When every architect records applications with the same attributes and links them to capabilities with the same relationship, the repository can answer cross-cutting questions automatically.

**What it includes.** Element types, such as capability, value stream stage, organization unit, application, interface, information concept, technology component and initiative. Attributes for each type, such as owner, lifecycle state, criticality and cost. Relationship types, such as supports, uses, hosts, realizes and changes, with direction and allowed endpoints. Rules for identifiers and naming.

**Why it is needed.** Without a metamodel, each architect invents structure, and the repository becomes a collection of diagrams that cannot be combined. The capability heat maps of <a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">Chapter 8</a> and the application portfolio analyses of <a href="ch11-application-portfolio-management.md#sec-application-portfolio-management">Chapter 11</a> are possible only because applications and capabilities are linked in a consistent way.

<a id="sec_5_1_2"></a>

### 5.1.2 Published Content Frameworks

**Definition.** Published content frameworks are reference metamodels and artifact sets from enterprise architecture frameworks and languages, such as the <span data-source="togaf-10-fundamental-content">TOGAF</span> Architecture Content Framework and its metamodel, the <span data-source="archimate-3-2">ArchiMate</span> metamodel, and the metamodels of <span data-source="dodaf-2-02">DoDAF</span>, the <span data-source="nato-architecture-framework-4">NATO Architecture Framework</span> and the <span data-source="omg-uaf">Unified Architecture Framework</span>.

**Purpose.** They provide a tested starting point, a shared vocabulary with tool vendors and other enterprises, and a basis for training.

**What it includes.** The TOGAF metamodel’s core entities — such as actors, roles, business services, functions, data entities, application components and technology components — and its optional extensions for governance, services, process modelling, data and infrastructure consolidation. The TOGAF catalogues, matrices and diagrams, organized by architecture domain. The ArchiMate concepts and relationships, described in <a href="#sec-archimate">Section 5.2</a>.

**Why it is needed.** Designing a metamodel from scratch takes months and usually rediscovers the same structure. Starting from a published one and tailoring it saves time and keeps the enterprise compatible with tools and practitioners.

<a id="sec_5_1_3"></a>

### 5.1.3 Designing a Fit-for-Purpose Metamodel

**Definition.** A fit-for-purpose metamodel is one derived from the questions the enterprise needs to answer: each element type, attribute and relationship is included because a named decision or report depends on it.

**Purpose.** It keeps the cost of maintaining the repository proportionate to the value of the answers it provides.

**What it includes.** A list of the decisions and questions the practice supports, taken from the charter (<a href="ch02-enterprise-architecture-practice.md#sec-enterprise-architecture-practice">Chapter 2</a>). For each question, the elements, attributes and relationships needed to answer it. A trace from each metamodel item back to a question, and the removal of items no question needs. A decision about which items are mandatory, which optional and which derived.

**Why it is needed.** Metamodels tend to grow: each new stakeholder adds an attribute, and few are ever removed. A metamodel with two hundred attributes per application cannot be kept current, and partial data is worse than a smaller set that is complete.

<a id="sec_5_1_4"></a>

### 5.1.4 Evolving the Metamodel

**Definition.** Metamodel evolution is the controlled change of element types, attributes and relationships as the enterprise’s questions change, with migration of existing data.

**Purpose.** It lets the repository serve new decisions — for example, operational resilience or artificial intelligence governance — without breaking existing views and reports.

**What it includes.** A change request with the question that motivates it, an impact assessment on views, reports and integrations, a migration plan for existing data, a version number for the metamodel and a change log. A rule that new mandatory attributes come with a population plan and an owner.

**Why it is needed.** Uncontrolled metamodel changes leave half-populated attributes and broken reports. Controlled changes keep the repository coherent while it grows with the practice.

**Example.** The reference retailer’s metamodel started from the <span data-source="archimate-3-2">ArchiMate</span> core concepts with twelve element types in use and fourteen relationship types. Each application carried twelve mandatory attributes, including owner, lifecycle state, criticality, hosting and annual cost. When <span data-source="eu-directive-2022-2555">NIS2</span> continuity duties arrived, the metamodel was extended with an important business service element type and an impact tolerance attribute, so that the 23 applications supporting important services (<a href="ch01-enterprise-architecture-foundations.md#sec-enterprise-architecture-foundations">Chapter 1</a>) could be traced to the services, data centres and suppliers they depended on.

> [!WARNING]
>
> ### Common Pitfall
>
> Importing the full metamodel of a tool or framework. Every element type and attribute is available, so architects fill some of them inconsistently and leave most empty. Enable only the types and attributes that answer a recorded question, and add others when a question requires them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the starting point for the metamodel.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | <span data-source="archimate-3-2">ArchiMate</span> core, tailored | Most enterprises using an ArchiMate tool | Shared language and tooling; must restrict to the concepts in use |
> | <span data-source="togaf-10-fundamental-content">TOGAF</span> content metamodel, tailored | Practices following the ADM closely | Close fit with ADM artifacts; less precise notation |
> | Own minimal metamodel | Small practice; inventory-focused tools | Fast and simple; harder to exchange models and train staff |

<a id="sec-archimate"></a>

## 5.2 ArchiMate Modelling

<span data-source="archimate-3-2">ArchiMate</span> is the open modelling language for enterprise architecture published by The Open Group. It provides a uniform set of concepts and relationships for describing strategy, business, applications, technology and change, and a graphical notation that tools implement consistently. <a href="#fig-5-2">Figure 5.2</a> shows the main groups of ArchiMate concepts and how they relate.



<a id="fig-5-2"></a>

![The main groups of ArchiMate concepts and how they relate](../../assets/diagrams/rendered/ch05-archimate.png)

*Figure 5.2: The main groups of ArchiMate concepts and how they relate*



<a id="sec_5_2_1"></a>

### 5.2.1 Structure of the Language

**Definition.** <span data-source="archimate-3-2">ArchiMate</span> defines generic concepts — active structure elements that perform behaviour, behaviour elements, passive structure elements that are acted upon — and specializes them across strategy, business, application, technology and physical concerns, together with motivation and implementation and migration concepts.

**Purpose.** The uniform structure lets an architect describe every domain with the same pattern and trace dependencies across domains with a small set of relationships.

**What it includes.** In version 3.2 (2022): strategy elements such as capability, value stream, resource and course of action; business elements such as business actor, role, process, function, service and object; application elements such as application component, service, interface and data object; technology and physical elements such as node, device, system software, network and equipment; motivation elements such as stakeholder, driver, goal, outcome, principle and requirement; and implementation and migration elements such as work package, deliverable and plateau. Structural, dependency, dynamic and other relationships, such as composition, assignment, realization, serving, access, triggering and flow.

**Why it is needed.** A common language prevents the most frequent cause of misunderstanding in architecture diagrams: boxes and lines whose meaning only the author knows.

<a id="sec_5_2_2"></a>

### 5.2.2 ArchiMate 4

**Definition.** <span data-source="archimate-4">ArchiMate 4</span> is the next major version of the specification, announced by The Open Group in 2026. It simplifies the language, reducing it from about sixty concepts in version 3.2 to forty-two by generalizing concepts so that one idea can be applied consistently across domains, while keeping strong user-level compatibility.

**Purpose.** The revision addresses a long-standing criticism: that the language is too large to learn and that many concepts are used rarely or inconsistently.

**What it includes.** Fewer, more general element types; a move from rigid layers towards domains; and guidance and tool support for converting existing models. Detailed changes should be taken from the specification itself, because early commentary was based on draft snapshots that changed before publication.

**Why it is needed.** Enterprises choosing or renewing a modelling tool should check its support for <span data-source="archimate-3-2">ArchiMate</span> 4 and plan model conversion. Because most enterprises already use only a subset of version 3.2, the practical impact is usually smaller than the change in concept count suggests.

<a id="sec_5_2_3"></a>

### 5.2.3 Modelling Conventions

**Definition.** Modelling conventions are the enterprise’s rules for using the language: which concepts are used, how elements are named, at what level of detail each domain is modelled and how diagrams are laid out.

**Purpose.** Conventions make models produced by different architects consistent and readable, and keep the subset of the language in use small.

**What it includes.** A list of the concepts in use for each viewpoint, for example application component but not application collaboration. Naming rules, such as nouns for capabilities and verb phrases for processes. Granularity rules, such as modelling applications as deployable products rather than modules. Layout rules, such as placing business concerns above application concerns and using nesting for composition. A colour scheme used consistently across views.

**Why it is needed.** The language allows many correct ways to model the same thing. Without conventions, two architects model the same interface as a flow, a serving relationship and an application interface, and queries return incomplete results.

<a id="sec_5_2_4"></a>

### 5.2.4 Beyond ArchiMate: Other Notations

**Definition.** Other notations used in enterprise architecture include BPMN for executable and detailed process models, UML and SysML for system and software design, entity relationship and conceptual data model notations, and the C4 model for software structure.

**Purpose.** Each notation is designed for a specific audience and level of detail; enterprise models must connect to them without replacing them.

**What it includes.** A rule for each notation: which kind of model it is used for, who owns it and how it links to the enterprise model — for example, a BPMN process model linked to the <span data-source="archimate-3-2">ArchiMate</span> business process with the same identifier, or a C4 container diagram linked to the application component in the repository.

**Why it is needed.** Forcing every description into ArchiMate creates models that delivery teams ignore; ignoring other notations creates disconnected islands. Links by identifier let each audience work in its own notation.

<a id="sec_5_2_5"></a>

### 5.2.5 Model-Based Analysis

**Definition.** Model-based analysis is the use of the relationships in the enterprise model to answer questions by query rather than by investigation: impact analysis, dependency analysis, gap analysis, coverage analysis and roll-up of attributes such as cost or risk.

**Purpose.** Analysis is the main return on the investment in modelling. A question that once needed a workshop and several weeks — which business services stop if this data centre fails — becomes a query that runs in seconds.

**What it includes.** Impact analysis, which follows relationships from a changed element to everything that depends on it. Gap analysis, which compares a baseline and a target plateau to list the elements added, changed and removed. Coverage analysis, such as capabilities without supporting applications or applications without capabilities. Roll-up of cost, risk or technical debt from technology through applications to capabilities. Lankhorst’s *Enterprise Architecture at Work* describes quantitative analysis techniques, such as performance and cost propagation, on <span data-source="archimate-3-2">ArchiMate</span> models.

**Why it is needed.** Executives value the architecture practice for the answers it gives, not for its diagrams. Each recurring question that becomes a query makes the repository more valuable and gives owners a reason to keep it current.

**Example.** The reference retailer’s conventions allowed 21 ArchiMate concepts across its four core viewpoints. Business processes were modelled at the level of the APQC-based process map (<a href="ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-adjacent-frameworks">Chapter 4</a>); detailed process flows stayed in BPMN in the process office’s tool, linked by process identifier. Software teams kept C4 diagrams in their repositories, linked to the application component by its application identifier.

> [!WARNING]
>
> ### Common Pitfall
>
> Modelling for completeness rather than for communication. Diagrams with every concept and relationship satisfy the modeller and lose every other reader. Use the full model for analysis and show stakeholders views that contain only what their concern requires.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how formally to model.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | ArchiMate in a repository tool, with conventions | Most enterprise practices | Queryable, consistent models; tool cost and modelling skill needed |
> | ArchiMate notation in drawing tools | Early practice; small team | Shared notation at low cost; no analysis across diagrams |
> | Informal diagrams with a legend | Communication-only needs | Fast and accessible; no reuse or analysis |

The solution-level practice of views, documentation and right-sized descriptions is covered in the [*Solutions Architecture Handbook*, Chapter 5](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch05-architecture-documentation.md).

<a id="sec-viewpoints-communication"></a>

## 5.3 Viewpoints and Stakeholder Communication

A repository holds one model; stakeholders need many views of it. Viewpoints define what each view shows, for whom and why. This section explains how to define the enterprise’s core viewpoints, design views for executives and how to keep views generated from the model rather than drawn by hand. <a href="#fig-5-3">Figure 5.3</a> shows one model serving several viewpoints and views.



<a id="fig-5-3"></a>

![One model, several viewpoints, several views](../../assets/diagrams/rendered/ch05-viewpoints.png)

*Figure 5.3: One model, several viewpoints, several views*



<a id="sec_5_3_1"></a>

### 5.3.1 Viewpoints and Views

**Definition.** Following <span data-source="iso-iec-ieee-42010">ISO/IEC/IEEE 42010</span>, a viewpoint is a specification of the conventions for constructing and using a view to address specific concerns of specific stakeholders; a view is an instance of a viewpoint for a particular subject.

**Purpose.** Viewpoints turn the repository into communication: each one selects the elements, relationships and visual conventions that answer a concern.

**What it includes.** For each viewpoint: name, stakeholders, concerns, model kinds and elements included, notation and visual encoding, typical questions answered and the decisions it supports. <span data-source="archimate-3-2">ArchiMate</span> offers a library of example viewpoints, and <a href="ch03-enterprise-architecture-frameworks.md#sec-enterprise-architecture-frameworks">Chapter 3</a> describes how 42010 frames them.

**Why it is needed.** Without defined viewpoints, every view is designed from scratch and stakeholders see different representations of the same facts in each meeting.

<a id="sec_5_3_2"></a>

### 5.3.2 Core Enterprise Viewpoints

**Definition.** Core enterprise viewpoints are the small set of viewpoints that the practice maintains for recurring decisions, as opposed to ad hoc views created for a single analysis.

**Purpose.** They provide stable, recognizable views that executives and portfolio managers learn to read, so that each review starts from understanding rather than explanation.

**What it includes.** Typically: a capability heat map for strategy and investment (<a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">Chapter 8</a>); an application landscape mapped to capabilities for portfolio decisions (<a href="ch11-application-portfolio-management.md#sec-application-portfolio-management">Chapter 11</a>); a layered domain view from business service to technology for risk and resilience; and an initiative impact view that shows what a change affects, for project and portfolio decisions (<a href="ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">Chapter 16</a>).

**Why it is needed.** A practice that produces a different view for each request spends its time on drawing. A few stable viewpoints, generated from the repository, free architects for analysis.

<a id="sec_5_3_3"></a>

### 5.3.3 Visual Encoding and Storytelling

**Definition.** Visual encoding is the deliberate use of position, colour, size and grouping to convey attributes of the model; storytelling is the arrangement of views into a sequence that leads a stakeholder to a decision.

**Purpose.** Executives make decisions from a few views in limited time. Encoding the decisive attributes visually, and presenting views in a logical order, lets them see the point without reading the model.

**What it includes.** Encoding rules such as colour for maturity or risk, size for cost and grouping for ownership, applied consistently across views. Legends on every view. A narrative that starts with the business question, shows the evidence and ends with options and a recommendation. Accessibility considerations, such as not relying on colour alone.

**Why it is needed.** A technically correct view that does not support a decision is noise. Gregor Hohpe’s advice in *The Software Architect Elevator* — that an architect’s value lies in riding the elevator between the engine room and the penthouse — depends on views that executives can read.

<a id="sec_5_3_4"></a>

### 5.3.4 Generated Views and Reports

**Definition.** Generated views are views produced automatically from the repository by queries and layout rules, rather than drawn and maintained by hand.

**Purpose.** They stay consistent with the model, can be refreshed at any time and cost little to reproduce for a different scope.

**What it includes.** Queries that select elements and relationships for a viewpoint; layout templates; filters for scope, such as one domain or one initiative; publication to a portal where stakeholders can browse them; and a timestamp showing the data’s currency.

**Why it is needed.** Hand-drawn views are out of date as soon as the model changes, and they diverge from one another. Generated views make the repository the single source of truth in practice, not only in principle.

**Example.** The reference retailer published its four core viewpoints on an internal portal, generated nightly from the repository. The capability heat map used colour for maturity and a border for differentiating capabilities. The layered resilience view, added for the regulation, traced each important business service through applications to data centres and suppliers, and was the first view the risk committee asked to see each quarter.

> [!WARNING]
>
> ### Common Pitfall
>
> One view for everyone. A single large diagram is shown to executives, project managers and engineers, and each audience finds it too detailed or too abstract. Define viewpoints by stakeholder and concern, and generate a view for each.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how views are produced.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Generated from the repository, published on a portal | Repository data is reasonably complete | Consistent and current; needs query and layout effort up front |
> | Hand-drawn from the model for each audience | Few, high-stakes presentations | Best visual quality; quickly out of date |
> | Exported diagrams from the modelling tool | Transitional stage | Consistent notation; manual refresh |

<a id="sec-repository-inventories"></a>

## 5.4 Repository, Inventories and Configuration Data

The architecture repository stores the enterprise model and the artifacts built on it. Much of its content already exists elsewhere — in the configuration database, the integration catalogue, finance systems and the portfolio tool. This section explains what the repository should hold, which sources should feed it and how to integrate them. <a href="#fig-5-4">Figure 5.4</a> shows the sources that feed the architecture repository.



<a id="fig-5-4"></a>

![Sources that feed the architecture repository](../../assets/diagrams/rendered/ch05-repository-sources.png)

*Figure 5.4: Sources that feed the architecture repository*



<a id="sec_5_4_1"></a>

### 5.4.1 What the Repository Holds

**Definition.** The architecture repository is the managed store of the enterprise model, together with the architecture artifacts, standards, decisions and reference material of the practice.

**Purpose.** It is the single place where the enterprise’s architecture can be found, queried and trusted.

**What it includes.** Following the <span data-source="togaf-10-fundamental-content">TOGAF Standard</span>, an architecture repository typically contains the architecture metamodel, the architecture capability (charter, processes, roles), the architecture landscape at strategic, segment and capability levels, the standards information base, reference libraries, the governance log of decisions and compliance assessments, and architecture requirements. In practice, the enterprise model of capabilities, applications, information, technology and initiatives is the most used part.

**Why it is needed.** Architecture held in documents and personal drives is lost when people leave and cannot be combined for analysis. A repository makes the architecture a shared, durable asset.

<a id="sec_5_4_2"></a>

### 5.4.2 Authoritative Sources and Integration

**Definition.** An authoritative source is the system designated as master for a given element type or attribute; integration copies or links that data into the repository rather than re-entering it.

**Purpose.** Integration reduces manual effort and keeps the repository consistent with operational reality.

**What it includes.** A source map listing, for each element type and attribute, the authoritative source and the synchronization method — import, scheduled synchronization or federated query. Typical sources: the configuration database for deployed instances and technology, the integration catalogue or API gateway for interfaces, finance for cost and contracts, the portfolio tool for initiatives, and the human resources system for organization units. Architects remain the source for capabilities, target states and relationships that no operational system records.

A source map for a typical enterprise looks like the table below: architects maintain only what no operational system records.

<a id="tbl-5-1"></a>



Table 5.1: Source map of a typical enterprise repository

| Element type | Authoritative source | Synchronization method |
|:---|:---|:---|
| Deployed instances and technology | Configuration database | Scheduled synchronization |
| Interfaces | Integration catalogue or API gateway | Import or scheduled synchronization |
| Cost and contracts | Finance systems | Periodic import |
| Initiatives | Portfolio tool | Scheduled synchronization |
| Organization units | Human resources system | Periodic import |
| Capabilities, target states, cross-layer relationships | Architects, in the repository | Maintained directly |



**Why it is needed.** Repositories maintained by manual entry decay quickly. <a href="ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-adjacent-frameworks">Chapter 4</a> describes how the reference retailer agreed that the repository is master for applications and their capabilities and the configuration database for deployed instances; that agreement is implemented here.

<a id="sec_5_4_3"></a>

### 5.4.3 Inventories as the Foundation

**Definition.** Inventories are the complete lists of instances of key element types — applications, interfaces, information concepts, technology components, suppliers — with their mandatory attributes.

**Purpose.** Complete inventories are the base for almost every enterprise analysis: rationalization, risk, cost, compliance and impact.

**What it includes.** An application inventory with owner, lifecycle, criticality, capabilities supported and cost. An interface inventory, often harvested from integration platforms. A technology inventory aligned with technology standards (<a href="ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards">Chapter 13</a>). A supplier inventory linked to contracts and applications. Coverage targets for each.

An AI inventory belongs among them. It records the AI systems the enterprise builds, buys and uses, AI features embedded in purchased products and AI agents included, and links each to the applications, data and suppliers already in the repository rather than keeping a separate list (<a href="ch22-enterprise-ai-strategy-and-governance.md#sec_22_2_1">Section 22.2.1</a>). At the reference retailer, discovery found 47 AI systems, 19 of them embedded in purchased products and 9 unapproved employee tools; most were features of applications the repository already held.

**Why it is needed.** An analysis based on an incomplete inventory produces confident but wrong conclusions — for example, a resilience assessment that misses an application hosted in a forgotten data centre.

<a id="sec_5_4_4"></a>

### 5.4.4 Selecting Repository Tooling

**Definition.** Repository tooling ranges from dedicated enterprise architecture management tools, with modelling, inventory, analysis and portal features, to general-purpose modelling tools, configuration databases with architecture extensions, and model-as-code approaches.

**Purpose.** The tool must support the metamodel, the viewpoints and the integrations the practice needs, at a cost and complexity the enterprise can sustain.

**What it includes.** Evaluation criteria: metamodel flexibility; support for the modelling language and its versions, including <span data-source="archimate-4">ArchiMate 4</span>; import and synchronization interfaces; query and reporting; view generation and portal publication; access control; model exchange formats such as the Open Group <span data-source="archimate-3-2">ArchiMate</span> Model Exchange File Format; and total cost. A proof of concept with the enterprise’s own data and questions.

<a id="tbl-5-2"></a>



Table 5.2: Market examples of architecture modelling and repository tools (December 2026)

| Kind | Examples | Strength |
|:---|:---|:---|
| Dedicated enterprise architecture management tools | <span data-product="ardoq">Ardoq</span>, <span data-product="avolution-abacus">Avolution ABACUS</span>, <span data-product="mega-hopex">Bizzdesign Hopex</span>, <span data-product="bizzdesign-horizzon">Bizzdesign Horizzon</span>, <span data-product="orbus-iserver">OrbusInfinity</span>, <span data-product="sap-leanix">SAP LeanIX</span> | Inventories, surveys, analysis and portals for many contributors |
| General modelling tools | <span data-product="archi">Archi</span> (open source), <span data-product="sparx-enterprise-architect">Sparx Systems Enterprise Architect</span>, <span data-product="visual-paradigm">Visual Paradigm</span> | Rich ArchiMate and UML modelling at low cost |
| Configuration databases with architecture features | Service management platforms with application portfolio modules | Close to operational data; weak in modelling |
| Models as code | <span data-product="structurizr">Structurizr</span>; ArchiMate exchange files in version control | Reviews and checks like software (<a href="#sec-models-as-code">Section 5.6</a>) |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

Dedicated tools suit a practice that wants many people to maintain inventories and to read portals, and they are the most expensive option. General modelling tools suit a small team that models in depth; they rarely work as an inventory for the whole enterprise. Configuration databases already hold applications and servers, and extending them avoids a second inventory, at the cost of weaker views. Models as code suit teams that already work with version control and want automated checks. Many enterprises combine an inventory in one tool with detailed models in another, connected through the exchange format; what fails is buying the tool before the metamodel and the questions are known.

**Why it is needed.** Tools are often chosen for the quality of their diagrams, then fail at the integration and data-quality work that determines whether the repository is used. Evaluating with real questions avoids that.

<a id="sec_5_4_5"></a>

### 5.4.5 Access, Confidentiality and Publication

**Definition.** Repository access control defines who can read, create and change which content, and which content is published to the wider enterprise or kept confidential.

**Purpose.** The repository holds sensitive information — security weaknesses, acquisition plans, costs and supplier contracts — next to content that should be visible to every team. Access rules let it serve both.

**What it includes.** Roles such as reader, owner, contributor, architect and administrator. Restricted content classes, such as merger and acquisition scenarios, vulnerability data and contract terms, with named readers. A default of openness for everything else, so that delivery teams can find standards, owners and dependencies without asking. An audit trail of changes. Rules for exporting views outside the enterprise, for example to regulators or partners.

**Why it is needed.** A repository closed to everyone except architects is not used, and one open without distinction leaks sensitive plans. Explicit classes keep most content open and the rest protected. <a href="ch19-enterprise-transformation-and-modernization.md#sec-transformation-modernization">Chapter 19</a> returns to the confidentiality of architecture work in acquisitions.

**Example.** The reference retailer’s repository took applications, deployed instances and technology from the configuration database, interfaces from the API gateway and integration platform catalogues, annual run cost from finance and initiatives from the portfolio tool. Architects maintained capabilities, value streams, information concepts and target states. The first harvest from the integration catalogues found 412 interfaces, about a third more than the architects had modelled by hand.

> [!WARNING]
>
> ### Common Pitfall
>
> Treating the repository as a second configuration database. Architects import every server and software instance and spend their time reconciling operational data. Hold in the repository only what architecture questions need, and link to operational records for the rest.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to populate the repository.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Integrated with authoritative sources | Sources exist with usable identifiers | Current and low-effort data; integration work up front |
> | Manual entry with periodic attestation | Sources missing or unreliable | Possible everywhere; decays without discipline |
> | Federated queries, no copy | Strong operational data platform | No duplication; dependent on source availability |

<a id="sec-repository-data-quality"></a>

## 5.5 Repository Data Quality and Ownership

A repository is useful only if its data is trusted. Trust comes from defined ownership, measured quality and visible use. This section explains how to assign ownership, measure quality, attest data and build a routine that keeps the repository current. <a href="#fig-5-5">Figure 5.5</a> shows the repository data quality cycle.



<a id="fig-5-5"></a>

![The repository data quality cycle](../../assets/diagrams/rendered/ch05-data-quality.png)

*Figure 5.5: The repository data quality cycle*



<a id="sec_5_5_1"></a>

### 5.5.1 Ownership of Repository Data

**Definition.** Repository data ownership assigns, for each element instance or type, a person accountable for the accuracy of its data — usually the business or technical owner of the thing described, not the architect.

**Purpose.** Owners know their applications, capabilities and suppliers best; making them accountable places the knowledge and the responsibility together.

**What it includes.** An owner attribute on every element of the main types. A separation between the business owner, accountable for the application’s purpose and value, and the technical owner, accountable for its technical data. An escalation path for elements without owners, and a rule that ownerless applications are flagged in portfolio reviews.

**Why it is needed.** When architects are the only maintainers, the repository’s freshness depends on their capacity, which is always insufficient. Owners spread the work and raise the accuracy.

<a id="sec_5_5_2"></a>

### 5.5.2 Quality Dimensions and Measures

**Definition.** Repository data quality is measured on dimensions such as completeness, accuracy, freshness, consistency and uniqueness, each with a metric and a target.

**Purpose.** Measuring quality makes it manageable: it shows where data is weak, whether it is improving and whether a given analysis can rely on it.

**What it includes.** Completeness: share of mandatory attributes populated. Freshness: share of elements reviewed within the attestation period. Accuracy: share of sampled elements confirmed correct by their owners. Consistency: violations of metamodel rules, such as an application that supports no capability. Uniqueness: duplicates detected. A dashboard with targets per element type and domain. The data quality dimensions of DAMA-DMBOK (<a href="ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-adjacent-frameworks">Chapter 4</a>) provide a common vocabulary.

**Why it is needed.** Executives who discover one wrong number in a view stop trusting all of them. Publishing the quality measures alongside the views tells them how far each view can be relied on.

<a id="sec_5_5_3"></a>

### 5.5.3 Attestation and Data Maintenance Routines

**Definition.** Attestation is the periodic confirmation by an owner that the data about their elements is correct, combined with event-driven updates when something changes.

**Purpose.** It keeps data current with modest effort, spread across the year and across owners.

**What it includes.** An attestation cycle, often twice a year for applications and yearly for capabilities. Triggers for event-driven updates: initiative closure, contract renewal, major change, reorganization. Short attestation tasks — a list of the owner’s elements with the attributes to confirm — rather than long questionnaires. Reminders and escalation. Updates as part of the definition of done for initiatives that change the architecture.

**Why it is needed.** Data maintained only in yearly campaigns is stale for most of the year. Data updated as part of ordinary work, and confirmed periodically, stays usable.

<a id="sec_5_5_4"></a>

### 5.5.4 Making Use Drive Quality

**Definition.** Use-driven quality is the principle that data is kept current mainly because it is used in decisions that matter to its owners.

**Purpose.** Owners update data that affects their budget, risk rating or roadmap; they ignore data used only by architects.

**What it includes.** Linking repository data to processes owners care about: budget planning uses the application cost and lifecycle data; risk assessment uses criticality and hosting; the roadmap uses capability and initiative data. Publishing views that show owners’ own elements. Showing in each decision forum which data was used and how current it was.

**Why it is needed.** Campaigns, reminders and escalation produce compliance; use produces quality. Repositories whose data feeds budget and risk decisions tend to be the most accurate.

<a id="sec_5_5_5"></a>

### 5.5.5 Archiving and Retiring Repository Content

**Definition.** Archiving is the controlled removal from the current model of elements that no longer exist or are no longer relevant, while keeping their history for traceability.

**Purpose.** It keeps the current model accurate and readable, and keeps past states available for audits, post-implementation reviews and comparisons over time.

**What it includes.** Lifecycle states that mark elements as retired rather than deleting them. Rules for when retired elements leave current views. Snapshots of the model at key dates, such as each roadmap review or the closing of a transition architecture. Retention periods aligned with the enterprise’s records policy.

**Why it is needed.** Models that keep every retired application in current views overstate the landscape, and models that delete them lose the evidence that decisions were implemented. Archiving solves both problems.

**Example.** The reference retailer assigned a business and a technical owner to each of its 150 applications. Completeness of the twelve mandatory attributes was 61% at the start; after the application cost and criticality data began to drive the annual budget and the resilience assessment, it rose to 93% within nine months, and the share of applications not reviewed in the last six months fell from 38% to 7%.

> [!WARNING]
>
> ### Common Pitfall
>
> Data quality campaigns without use. Owners are asked to fill in attributes that appear in no decision, complete them once and never return. Connect each mandatory attribute to a process its owner cares about before asking for it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who maintains repository data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Element owners, with architects as stewards | Most enterprises | Scales and stays accurate; requires owner engagement and tooling |
> | Architects only | Very small portfolio; early practice | Simple; does not scale and decays |
> | Central data team | Large enterprise with strong data management | Consistent; distant from the knowledge of the elements |

<a id="sec-models-as-code"></a>

## 5.6 Enterprise Models as Code

Software teams increasingly keep architecture descriptions as code: diagrams generated from text, decision records in version control and architecture rules tested in pipelines. Parts of the enterprise model can be managed the same way, and the enterprise view must connect to the code-level descriptions teams maintain. <a href="#fig-5-6">Figure 5.6</a> shows how enterprise models are managed as code.



<a id="fig-5-6"></a>

![Managing enterprise models as code](../../assets/diagrams/rendered/ch05-models-as-code.png)

*Figure 5.6: Managing enterprise models as code*



<a id="sec_5_6_1"></a>

### 5.6.1 What Models as Code Means at Enterprise Level

**Definition.** Enterprise models as code are parts of the enterprise model — catalogues, standards, principles, reference architectures or element definitions — kept as structured text files in version control, reviewed through pull requests and transformed into views and repository content by automated pipelines.

**Purpose.** The approach brings the practices of software engineering to architecture content: history, review, automation and reproducibility.

**What it includes.** Structured formats such as YAML or JSON for catalogues and element definitions, text-based diagram languages for views, Markdown for standards and principles, and decision records in the repositories where decisions are made. Pipelines that validate content against metamodel rules and publish it.

**Why it is needed.** Content kept in a closed tool is invisible to the delivery teams who should use and contribute to it. Content kept as code can be reviewed by engineers, linked from their repositories and checked automatically.

<a id="sec_5_6_2"></a>

### 5.6.2 Validation and Fitness Checks

**Definition.** Validation of models as code is the automated checking of model content against the metamodel and policies, run on every change.

**Purpose.** It keeps the model consistent without manual review of every change and surfaces problems at the point where they are cheapest to fix.

**What it includes.** Schema checks for mandatory attributes and allowed values; reference checks that every relationship points to an existing element; policy checks, such as that every application in production supports at least one capability or that no new interface uses a retired technology; and reports of violations on the pull request.

**Why it is needed.** Repositories maintained by many contributors drift from their rules. Automated checks enforce the metamodel continuously, the way tests enforce behaviour in code.

<a id="sec_5_6_3"></a>

### 5.6.3 Connecting Enterprise and Team Descriptions

**Definition.** Connecting enterprise and team descriptions means linking the enterprise model to the architecture descriptions teams keep with their code — such as C4 diagrams, decision records and service catalogues — through shared identifiers and automated harvesting.

**Purpose.** It gives the enterprise view current information about what teams build, and gives teams the enterprise context — capabilities, standards, ownership — for their own descriptions.

**What it includes.** An application identifier in each team repository’s metadata or service catalogue entry. Harvesting of team metadata, such as runtime, dependencies and owners, into the enterprise repository. Links from enterprise views to team documentation, and from team documentation to the enterprise elements it realizes.

**Why it is needed.** Without links, the enterprise view and team descriptions describe the same systems differently and both lose credibility.

<a id="sec_5_6_4"></a>

### 5.6.4 Hybrid Repositories

**Definition.** A hybrid repository combines a repository tool, used for analysis, visualization and business-facing views, with model-as-code sources for content that engineers maintain.

**Purpose.** It lets each audience work where it is most effective, while keeping one model.

**What it includes.** A rule for each content type: maintained in the tool, maintained as code and imported, or harvested from team metadata. Synchronization in one direction for each content type, to avoid conflicts. A single identifier scheme across both.

**Why it is needed.** Pure models-as-code approaches struggle to serve business stakeholders, and pure tool approaches struggle to engage engineers. Most enterprises need both.

**Example.** The reference retailer kept its technology standards, reference architectures and the integration catalogue as code in a shared repository, reviewed by pull request and imported nightly into the repository tool. Each team’s service catalogue entry carried the application identifier, so the runtime and dependency data harvested from 38 team repositories appeared on the application’s page in the portal.

> [!WARNING]
>
> ### Common Pitfall
>
> Two-way synchronization between the repository tool and code sources. Edits on both sides overwrite one another, and nobody knows which version is right. Give each content type one master, and synchronize in one direction.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where enterprise content is maintained.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Hybrid: tool for analysis, code for engineer-maintained content | Most enterprises with active engineering teams | Each audience served; needs clear rules per content type |
> | Repository tool only | Business-led practice; low engineering engagement | Simple; content invisible to engineers |
> | Models as code only | Engineering-centric organization | Strong automation; weak executive views without extra work |

At the level of a single system, documentation close to the code, diagrams as code and decision records are developed in the [*Software Architecture Handbook*, Chapter 22](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch22-architecture-as-code.md).

<a id="sec-repository-worked-example"></a>

## 5.7 Worked Example — Building a Trusted Repository at the Reference Retailer

*In practice:* Eighteen months into the architecture practice, the reference retailer’s risk committee asked which applications, data centres and suppliers each important business service depended on, as required by the new NIS2 continuity duties. The repository existed, but its data was incomplete and partly out of date. The architects had three months to produce answers the committee and the regulator could rely on.

**Context and constraints.** The repository held the 150 applications reconciled with the configuration database (<a href="ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-adjacent-frameworks">Chapter 4</a>), the capability map of <a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">Chapter 8</a> and the acquired company’s converted content (<a href="ch03-enterprise-architecture-frameworks.md#sec-enterprise-architecture-frameworks">Chapter 3</a>). Completeness of mandatory application attributes was 61%. Interfaces had been modelled by hand and only for the Commerce domain. No additional architects were available; the work had to be spread across owners.

**Step 1 — Questions to metamodel.** The architects listed the committee’s questions and derived the metamodel changes: an important business service element type, an impact tolerance attribute, a realization relationship from applications to services, and supplier and data centre attributes for deployed instances.

**Step 2 — Harvesting.** Interfaces were harvested from the API gateway and integration platform catalogues, deployed instances and hosting from the configuration database, and supplier contracts from finance. The harvest found 412 interfaces.

**Step 3 — Ownership and attestation.** Each application received a business and a technical owner. Owners of the 23 important-service applications attested their data first, in short tasks generated from the repository.

**Step 4 — Quality dashboard.** Completeness, freshness and consistency were published per domain, next to the resilience views, so the committee could see how far to trust each view.

**Step 5 — Generated views.** A layered resilience view was defined and generated nightly for each important business service, from the service through applications and interfaces to deployed instances, data centres and suppliers.

**Alternatives considered.** The risk team proposed a separate spreadsheet-based resilience register, which could be produced faster. The architects showed that it would duplicate the application inventory and diverge within months, and that the regulator expected the register to stay current. A one-off consulting exercise was also rejected for the same reason.

**Failure scenario.** The first generated view for the online ordering service showed no dependency on the payment provider, because the provider’s interface was registered in the gateway under a legacy application name. The consistency check found 17 interfaces whose endpoints did not resolve to known applications; owners corrected them within two weeks, and a rule was added to the gateway onboarding process requiring the application identifier.

**Outcome.** The committee received resilience views for all important business services within the three months. Completeness rose to 93% within nine months, and repository use grew from about 25 regular users, mostly architects, to about 140 monthly readers, mostly owners, risk and portfolio managers.

<a id="tbl-5-3"></a>



Table 5.3: Reference retailer repository facts

| Fact | Value |
|:---|:---|
| Metamodel | <span data-source="archimate-3-2">ArchiMate</span> core, 12 element types in use, 14 relationship types, 21 concepts in conventions |
| Mandatory application attributes | 12 |
| Applications with business and technical owners | 150 of 150 |
| Interfaces harvested from catalogues | 412 (17 unresolved endpoints corrected) |
| Completeness before / after nine months | 61% / 93% |
| Applications not reviewed in six months before / after | 38% / 7% |
| Team repositories harvested | 38 |
| Monthly repository readers before / after | about 25 / about 140 |



> [!NOTE]
>
> ### Review Checklist — Modelling and the Architecture Repository
>
> - Every element type, attribute and relationship in the metamodel traces to a question or decision.
> - The metamodel has a version, a change log and an owner.
> - Modelling conventions define the concepts in use, naming, granularity and layout.
> - The impact of <span data-source="archimate-4">ArchiMate 4</span> on models and tools has been assessed.
> - Links by identifier connect ArchiMate models to BPMN, data models and team descriptions.
> - Core viewpoints are defined with stakeholders, concerns and decisions supported.
> - Views for recurring decisions are generated from the repository, not drawn by hand.
> - Every element type has an authoritative source and a synchronization method.
> - Application, interface, technology and supplier inventories have coverage targets.
> - Every application has a business owner and a technical owner.
> - Completeness, freshness, accuracy and consistency are measured and published with the views.
> - Attestation cycles and event-driven updates keep the data current.
> - Repository data feeds budget, risk and roadmap decisions.
> - Content maintained as code is validated automatically and synchronized in one direction.

<a id="sec_5_8"></a>

## 5.8 Chapter Review

<a id="sec_5_8_1"></a>

### 5.8.1 Key Takeaways

- A metamodel defines the element types, attributes and relationships the enterprise model may contain; it is the schema of the repository.
- <span data-source="archimate-3-2">ArchiMate</span> gives a uniform language for strategy, business, applications, technology and change; choose how formally to model it.
- Stakeholders need many views of one model; viewpoints define what each view shows, for whom and why.
- Much repository content already exists in configuration, integration, finance and portfolio systems; integrate with authoritative sources rather than re-entering data.
- A repository is useful only if its data is trusted, through defined ownership, measured quality and visible use.
- Content maintained by engineers can live as code, beside a repository tool used for enterprise analysis.

<a id="sec_5_8_2"></a>

### 5.8.2 Review Questions

1.  Where should a metamodel start, and why is it described as the schema of the repository (<a href="#sec-metamodels">Section 5.1</a>)?
2.  What are the trade-offs of generating views from the repository rather than drawing them by hand for each audience (<a href="#sec-viewpoints-communication">Section 5.3</a>)?
3.  How should the repository be populated, and why is integration with authoritative sources preferred to manual entry (<a href="#sec-repository-inventories">Section 5.4</a>)?
4.  Who should maintain repository data, and which measures show how far it can be trusted (<a href="#sec-repository-data-quality">Section 5.5</a>)?
5.  In the resilience example, why did the first generated view miss the payment provider, and why was a separate spreadsheet register rejected (<a href="#sec-repository-worked-example">Section 5.7</a>)?

<a id="sec_5_9"></a>

## 5.9 Further Reading

<!-- library:further-reading ch05 -->

- The Open Group. *ArchiMate 3.2 Specification*. 2022. The enterprise architecture modelling language.
- The Open Group. *ArchiMate 4 Specification*. The Open Group, 2026. The current version of the modelling language.
- Lankhorst, M. et al. *Enterprise Architecture at Work: Modelling, Communication and Analysis*. Springer, 4th edition, 2017. The foundations of ArchiMate and model-based analysis.
- The Open Group. *The TOGAF Standard, 10th Edition: Fundamental Content*. The Open Group, 2025. The Architecture Content Framework, metamodel and architecture repository.
- ISO/IEC/IEEE 42010:2022. *Software, Systems and Enterprise — Architecture Description*. Viewpoints, views and architecture descriptions.
- Clements, P. et al. *Documenting Software Architectures: Views and Beyond*. Addison-Wesley, 2002. Views and their documentation.
- Martraire, C. *Living Documentation*. Addison-Wesley, 2019. Documentation generated from and kept with the system it describes.
- Hohpe, G. *The Software Architect Elevator*. O’Reilly Media, 2020. Communicating architecture to executives.

<!-- /library -->

- *Solutions Architecture Handbook*, [Chapter 5](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch05-architecture-documentation.md): views and documentation practice for a solution.
- *Software Architecture Handbook*, [Chapter 22](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch22-architecture-as-code.md): architecture as code within a system.
- Section 5.5 in the data trilogy: *Data Governance Handbook*, [Section 7.2, Rules, Thresholds and Critical Data Elements](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch07-data-quality-management.md#sec-rules-thresholds).

---

← [4. Adjacent Frameworks and Bodies of Knowledge](ch04-adjacent-frameworks-and-bodies-of-knowledge.md) · [Contents](../../README.md) · [6. Enterprise Principles, Policies and Standards](ch06-enterprise-principles-policies-and-standards.md) →
