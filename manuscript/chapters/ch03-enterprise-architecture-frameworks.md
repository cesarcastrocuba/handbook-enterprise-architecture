← [2. The Enterprise Architecture Practice](ch02-enterprise-architecture-practice.md) · [Contents](../../README.md) · [4. Adjacent Frameworks and Bodies of Knowledge](ch04-adjacent-frameworks-and-bodies-of-knowledge.md) →

<a id="sec-enterprise-architecture-frameworks"></a>

# 3. Enterprise Architecture Frameworks

An enterprise architecture framework is a reusable structure for doing architecture: a method, a classification of descriptions, a content model, or a combination of them. Frameworks save an organization from inventing its own vocabulary and process, but none fits an enterprise without tailoring. This chapter explains the main frameworks in depth — the <span data-source="togaf-10-fundamental-content">TOGAF Standard</span> and its Architecture Development Method, the Zachman Framework, government and defence frameworks, and the ISO/IEC/IEEE architecture standards — together with lightweight and agile approaches, and shows how to select and combine them. Frameworks for IT governance, service management, portfolio and delivery that sit next to enterprise architecture are covered in <a href="ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-adjacent-frameworks">Chapter 4</a>.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A new enterprise architecture practice must choose a method and a vocabulary.
> - An existing practice follows a framework literally and produces more documents than decisions.
> - A regulator, a government customer or a defence programme requires a specific framework.
> - Architects from merged organizations use different frameworks and need a common basis.

> [!TIP]
>
> ### Key Takeaway
>
> Treat frameworks as libraries of practice, not as recipes. Take a method from one, a description standard from another and a content model that fits your tools, tailor each to the decisions your enterprise must make, and write the tailoring down. The framework the enterprise actually uses is its own; the published ones are sources.

<a id="sec-togaf-adm"></a>

## 3.1 The TOGAF Standard and the ADM in Practice

The <span data-source="togaf-10-fundamental-content">TOGAF Standard</span>, published by The Open Group, is the most widely used enterprise architecture framework. Its 10th Edition separates a stable Fundamental Content from Series Guides that give detailed guidance on specific topics. Its core is the Architecture Development Method (ADM), an iterative cycle for developing and governing architecture. This section explains the structure of the standard, the ADM phases and what each phase produces in practice.



<a id="fig-3-1"></a>

![The phases of the TOGAF Architecture Development Method](../../assets/diagrams/rendered/ch03-adm.png)

*Figure 3.1: The phases of the TOGAF Architecture Development Method*



<a id="sec_3_1_1"></a>

### 3.1.1 Structure of the Standard

**Definition.** The <span data-source="togaf-10-fundamental-content">TOGAF Standard, 10th Edition</span>, consists of the Fundamental Content — core concepts, the ADM, ADM techniques, guidance on applying the ADM, architecture content and the enterprise architecture capability and governance — and a set of Series Guides on topics such as business architecture, security, agile delivery and digital transformation.

**Purpose.** The separation lets the core remain stable while guidance on fast-moving topics evolves. It also signals that the standard is a body of knowledge to draw from, not a single process to follow end to end.

**What it includes.** Core concepts: architecture domains (business, data, application, technology), architecture building blocks and solution building blocks, the Enterprise Continuum that classifies assets from generic to organization-specific, and the Architecture Repository. Method: the ADM and its techniques, including stakeholder management, gap analysis, architecture principles, business scenarios, interoperability requirements and migration planning. Content: the Architecture Content Framework and its metamodel of entities and relationships. Capability: how to establish and govern the architecture function itself, which is the subject of <a href="ch02-enterprise-architecture-practice.md#sec-enterprise-architecture-practice">Chapter 2</a> of this book.

**Why it is needed.** Knowing the structure helps an enterprise use the standard selectively: a team may adopt the ADM phases and the content metamodel while taking its business architecture method from the Business Architecture Series Guide and its agile practices from another source.

<a id="sec_3_1_2"></a>

### 3.1.2 The ADM Phases

**Definition.** The ADM is a cycle of phases, each with objectives, inputs, steps and outputs, organized around a central Requirements Management process.

**Purpose.** The phases give a complete checklist of the activities an architecture effort may need, from establishing the capability to managing change after implementation. Not every effort uses every phase, but the list prevents important activities from being forgotten.

**What it includes.** <a href="#fig-3-1">Figure 3.1</a> shows the cycle. The Preliminary Phase establishes the architecture capability and tailors the framework. Phase A, Architecture Vision, defines scope, stakeholders, the vision and the Statement of Architecture Work. Phases B, C and D develop the business, information systems (data and application) and technology architectures, each with baseline, target and gap analysis. Phase E, Opportunities and Solutions, groups gaps into work packages and identifies transition architectures. Phase F, Migration Planning, sequences and costs them in an implementation and migration plan. Phase G, Implementation Governance, provides architectural oversight of implementation through architecture contracts and compliance reviews. Phase H, Architecture Change Management, monitors changes in the business and technology and decides when a new cycle is needed. Requirements Management, at the centre, keeps architecture requirements flowing into and out of every phase.

**Why it is needed.** The phases also define the vocabulary that many organizations, tools and certifications share. An enterprise architect who knows them can work with partners, auditors and tools that assume them, even when the enterprise’s own process is lighter.

<a id="sec_3_1_3"></a>

### 3.1.3 What the Phases Produce in Practice

**Definition.** The practical outputs of the ADM are the deliverables and artifacts that real organizations produce in each phase, which are usually far fewer than the full lists in the standard.

**Purpose.** Practitioners need to know which outputs matter most, so they can produce those well and skip the rest without guilt.

**What it includes.** Preliminary: the charter and the tailored framework (<a href="ch02-enterprise-architecture-practice.md#sec-enterprise-architecture-practice">Chapter 2</a>). Phase A: an architecture vision of a few pages, a stakeholder map and a Statement of Architecture Work that sets scope and approach. Phases B to D: capability and value-stream views (Chapters <a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">8</a> and <a href="ch09-value-streams-processes-and-organization.md#sec-value-streams-processes-organization">9</a>), information and application views (Chapters <a href="ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">10</a> and <a href="ch11-application-portfolio-management.md#sec-application-portfolio-management">11</a>), technology standards (<a href="ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards">Chapter 13</a>), each with a gap list rather than full baseline documentation. Phase E: work packages and transition architectures. Phase F: a roadmap and migration plan (<a href="ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">Chapter 16</a>). Phase G: architecture contracts and compliance reviews (<a href="ch18-enterprise-architecture-governance.md#sec-ea-governance">Chapter 18</a>). Phase H: change requests and a decision on whether to start a new cycle. Templates for several of these artifacts are in <a href="../appendices/appendix-b-artifact-schemas.md#sec_app_b">Appendix B</a>.

**Why it is needed.** Teams that try to produce every artifact in every phase spend most of their time on documents. Focusing on the few outputs that drive decisions makes the ADM proportionate.

**Example.** The reference retailer used the ADM for its “unified commerce” programme. The Preliminary Phase produced the charter of <a href="ch02-enterprise-architecture-practice.md#sec-enterprise-architecture-practice">Chapter 2</a>. Phase A produced a six-page architecture vision linked to the goal of doubling online sales. Phases B to D were run only for the Commerce and Supply Chain domains, producing a capability heat map, an information view for orders and stock, and an application gap list that identified the four order capture applications. Phases E and F produced three transition architectures over three years. Phase G was handled by the design authority, and Phase H by a quarterly review of the roadmap.

> [!WARNING]
>
> ### Common Pitfall
>
> Running the ADM as a waterfall. Each phase is completed and signed off before the next starts, and the technology architecture is finished long after the business context has changed. Run the phases as needed, iterate between them, and keep phase outputs as short as the decisions they support allow.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how closely to follow the ADM.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Full ADM with standard deliverables | Large, long programmes; contractual or regulatory need for traceable method | Completeness and shared vocabulary; high effort |
> | ADM phases as a checklist with tailored outputs | Most enterprises | Proportionate effort with a recognized structure; requires explicit tailoring |
> | ADM vocabulary only, lightweight own process | Agile organizations with small architecture teams | Low overhead; less guidance for large transformations |

<a id="sec-tailoring-adm"></a>

## 3.2 Tailoring and Iterating the ADM

The <span data-source="togaf-10-fundamental-content">TOGAF Standard</span> expects to be tailored: it describes the ADM as a generic method that each organization adapts to its context, and it describes several ways to iterate within and across cycles. This section explains the main tailoring decisions, iteration patterns, architecture levels and how to record the tailoring so that it is applied consistently.



<a id="fig-3-2"></a>

![ADM iteration cycles and architecture levels](../../assets/diagrams/rendered/ch03-iterations.png)

*Figure 3.2: ADM iteration cycles and architecture levels*



<a id="sec_3_2_1"></a>

### 3.2.1 Tailoring Decisions

**Definition.** Tailoring is the adaptation of a framework’s method, terminology, content and deliverables to the organization’s context, recorded as the organization’s own architecture framework.

**Purpose.** Tailoring makes the framework fit the enterprise’s size, maturity, decision processes, tools and regulatory obligations. Untailored frameworks are too heavy for most organizations and too generic for the rest.

**What it includes.** Typical decisions: which phases and steps to perform for which kinds of work; which deliverables and artifacts are required, optional or not used; which terminology to adopt or replace with the enterprise’s own words; which content metamodel to use, including any extensions; which other frameworks or methods to integrate, such as an agile delivery method or a portfolio process; and which governance points apply at each level.

**Why it is needed.** Without explicit tailoring, each architect interprets the framework differently and the practice becomes inconsistent. With it, new architects know exactly what the enterprise expects.

<a id="sec_3_2_2"></a>

### 3.2.2 Iteration Cycles

**Definition.** The <span data-source="togaf-10-fundamental-content">TOGAF Standard</span> describes iteration at several scales: around the whole ADM, between adjacent phases, and within a phase. It groups phases into four iteration cycles: architecture capability, architecture development, transition planning and architecture governance.

**Purpose.** Iteration lets architects revisit earlier results as they learn, and lets different parts of the method run at different speeds: the development of a target state can iterate quickly while the governance cycle runs on a quarterly rhythm.

**What it includes.** <a href="#fig-3-2">Figure 3.2</a> shows the four cycles. The architecture capability cycle covers the Preliminary Phase and Phase A and is revisited when the practice itself changes. The architecture development cycle covers Phases B, C and D and may iterate several times, for example starting with a baseline-first or target-first approach. The transition planning cycle covers Phases E and F and iterates as funding and priorities change. The governance cycle covers Phases G and H and runs continuously alongside implementation.

**Why it is needed.** Understanding iteration removes the main objection to the ADM — that it is sequential and slow. It also helps architects explain to delivery teams which parts of the architecture are stable and which are expected to change.

<a id="sec_3_2_3"></a>

### 3.2.3 Architecture Levels and Partitions

**Definition.** Architecture levels distinguish strategic architecture (the enterprise as a whole), segment architecture (a domain, business unit or programme) and capability architecture (a specific capability increment or change). Partitions divide the enterprise so that each architecture has a defined scope and owner.

**Purpose.** Levels let the ADM be applied at different granularities with appropriate effort: a strategic architecture may run a light cycle once a year, while a capability architecture runs a fast cycle for a single initiative.

**What it includes.** For each level: the scope, the owner, the time horizon, the typical outputs and the governance forum. Partitions by business domain usually align with domain architects in a federated practice (<a href="ch02-enterprise-architecture-practice.md#sec-enterprise-architecture-practice">Chapter 2</a>). Rules for consistency between levels: a segment architecture refines the strategic architecture and must not contradict it without an approved exception.

**Why it is needed.** Applying the full ADM at enterprise level for every decision is impossible, and applying it only at project level loses the enterprise view. Levels give each kind of decision its own cycle.

<a id="sec_3_2_4"></a>

### 3.2.4 Recording the Enterprise’s Own Framework

**Definition.** The enterprise’s own architecture framework is the documented result of tailoring: a short description of the method, deliverables, metamodel, terminology and governance the practice uses.

**Purpose.** A recorded framework is easier to teach, audit and change than one that exists only in the heads of senior architects.

**What it includes.** A one-page overview of the method and levels; a table of deliverables and artifacts by level, with templates; the metamodel and any extensions (<a href="ch05-modelling-and-architecture-repository.md#sec-modelling-repository">Chapter 5</a>); a glossary of terms that differ from the source frameworks; the governance points and forums; and a change log. Keep it in the architecture repository and review it yearly.

**Why it is needed.** Frameworks drift as people change. A short recorded version keeps the practice consistent and makes deliberate changes visible.

**Example.** The reference retailer’s own framework fitted on eight pages. It defined three levels: strategic (yearly), segment for each domain (twice a year) and capability for each funded initiative. For capability architectures it required only an architecture brief, a gap list and decision records; for segment architectures it added a domain target state and roadmap. It replaced “Statement of Architecture Work” with “architecture brief”, the term the business already used.

> [!WARNING]
>
> ### Common Pitfall
>
> Tailoring by omission. Architects skip phases and artifacts informally, each in a different way, and the practice ends up with no consistent method at all. Tailor explicitly, write the result down, and let architects deviate from the tailored framework only by recorded decision.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the iteration approach for architecture development.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Baseline first | The current state is poorly understood and risks are in the existing estate | Realistic gaps; slower to reach a target vision |
> | Target first | The strategy demands a new direction and the baseline is broadly known | Fast vision and engagement; risk of underestimating migration effort |
> | Decision-scoped iteration | Specific decisions drive the work | Relevant and fast; coverage grows unevenly |

<a id="sec-zachman"></a>

## 3.3 The Zachman Framework

The Zachman Framework is the oldest widely known enterprise architecture framework. It is not a method but an ontology: a classification of the descriptive representations of an enterprise by perspective and by question. This section explains its structure, how it is used today and its limitations.



<a id="fig-3-3"></a>

![Perspectives (rows) of the Zachman Framework and the gaps found in the reference retailer’s repository](../../assets/diagrams/rendered/ch03-zachman.png)

*Figure 3.3: Perspectives (rows) of the Zachman Framework and the gaps found in the reference retailer’s repository*



<a id="sec_3_3_1"></a>

### 3.3.1 Structure of the Framework

**Definition.** The Zachman Framework is a two-dimensional schema. Its columns are six interrogatives — What, How, Where, Who, When and Why — and its rows are six perspectives — Executive, Business Management, Architect, Engineer, Technician and Enterprise. Each cell contains the representations that answer one question from one perspective.

**Purpose.** The schema makes sure that a description of an enterprise is complete: every question is answered from every relevant perspective. It also makes the nature of each artifact explicit — a data model at the architect’s perspective is a different thing from a database schema at the technician’s.

**What it includes.** <a href="#fig-3-3">Figure 3.3</a> shows the perspectives from scope contexts at the top to operational instances at the bottom. The framework originated in John Zachman’s 1987 article on information systems architecture, which used three columns, and was extended to six columns in later work with John Sowa. Its later versions use enterprise-oriented names for rows and columns. The framework prescribes no process, notation or tool.

**Why it is needed.** Because it is a classification and not a method, the Zachman Framework can be combined with any method. It remains useful as a completeness check and as a way of explaining why different stakeholders need different representations of the same thing.

<a id="sec_3_3_2"></a>

### 3.3.2 Using Zachman Today

**Definition.** Using the Zachman Framework today means applying its classification to organize artifacts, check completeness and frame discussions, alongside a method from another source.

**Purpose.** Practitioners rarely fill every cell. They use the grid to find gaps in what they have, to classify artifacts in a repository and to explain to stakeholders which representation they are looking at.

**What it includes.** A completeness check: map the enterprise’s existing artifacts to the cells and look for empty cells in the rows and columns that matter for current decisions, typically the “Why” column (motivation) and the “Who” column (organization), which IT-centred practices often neglect. A repository classification: tag artifacts with their perspective and interrogative. A communication aid: show a stakeholder that the process view they want is in a different cell from the system view they were given.

**Why it is needed.** Repository content tends to cluster in a few cells — application inventories and technology standards — while business motivation and organization are thin. The grid makes that imbalance visible.

<a id="sec_3_3_3"></a>

### 3.3.3 Limitations

**Definition.** The limitations of the framework are the needs it deliberately does not address: method, sequencing, governance and relationships between cells.

**Purpose.** Knowing them prevents an organization from adopting Zachman alone and expecting it to tell architects what to do next.

**What it includes.** No method: the framework does not say in which order to produce artifacts or how to move from current to target. Weak relationships: the cells are independent, while much of enterprise architecture’s value lies in relationships between, for example, capabilities and applications. Volume: filling all 36 cells for a whole enterprise is impractical. These limitations are why most organizations combine Zachman with a method such as the ADM and a relationship-rich metamodel such as <span data-source="archimate-3-2">ArchiMate</span> (<a href="ch05-modelling-and-architecture-repository.md#sec-modelling-repository">Chapter 5</a>).

**Why it is needed.** Practices that adopt Zachman as their sole framework often spend years populating cells without influencing decisions. Using it as a complementary checklist avoids that.

**Example.** When the reference retailer reviewed its repository against the Zachman grid, it found many artifacts in the What and How columns at the Engineer and Technician perspectives — server inventories, interface specifications — and almost nothing in the Why column above the Architect perspective. The team added the motivation model of <a href="ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">Chapter 7</a>, linking goals and drivers to the capability map, which closed the most important gap.

> [!WARNING]
>
> ### Common Pitfall
>
> Treating the grid as a work plan. A team decides to fill all 36 cells for the enterprise and reports progress as the percentage of cells completed. The effort is large, the content is quickly outdated and no cell is linked to a decision. Use the grid to check and classify, not to plan.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the role of the Zachman Framework in the practice.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Completeness checklist | A method and metamodel already exist | Quick gap detection at low cost |
> | Repository classification scheme | The repository holds many heterogeneous documents | Consistent tagging and retrieval; adds metadata effort |
> | Primary framework | Rarely appropriate on its own | Clear classification; no method or relationships, so must be complemented |

<a id="sec-government-defense-frameworks"></a>

## 3.4 Government and Defence Frameworks

Governments and defence organizations developed their own frameworks because they must coordinate architectures across many agencies, contractors and allies. Even outside these sectors, their ideas — reference models, viewpoint grids, formal metamodels — influence enterprise architecture practice and tools. This section introduces the main frameworks and when an enterprise is likely to meet them.



<a id="fig-3-4"></a>

![Government and defence architecture frameworks](../../assets/diagrams/rendered/ch03-gov-frameworks.png)

*Figure 3.4: Government and defence architecture frameworks*



<a id="sec_3_4_1"></a>

### 3.4.1 Federal Enterprise Architecture Framework

**Definition.** The <span data-source="omb-2013-feaf-2">Federal Enterprise Architecture Framework</span> (FEAF), version 2, published by the United States Office of Management and Budget in 2013, provides a common approach for the enterprise architecture of US federal agencies.

**Purpose.** FEAF lets agencies describe their architectures in a common structure so that investment, shared services and interoperability can be managed across government.

**What it includes.** Six reference models that classify performance, business, data, applications, infrastructure and security, giving agencies a shared taxonomy for describing and comparing investments; a Collaborative Planning Methodology for developing and implementing architectures; and guidance on enterprise architecture artifacts and their use in capital planning. The reference models are the most reusable idea outside government: a common taxonomy lets an organization tag investments and applications consistently and find duplication.

**Why it is needed.** Public-sector architects and suppliers to government meet FEAF, or national frameworks inspired by it, directly. Private enterprises can borrow the reference-model idea for their own portfolio classification (<a href="ch11-application-portfolio-management.md#sec-application-portfolio-management">Chapter 11</a>).

<a id="sec_3_4_2"></a>

### 3.4.2 DoDAF and NAF

**Definition.** The Department of Defense Architecture Framework (<span data-source="dodaf-2-02">DoDAF</span>), version 2.02, and the NATO Architecture Framework (<span data-source="nato-architecture-framework-4">NAF</span>), version 4, define viewpoints and metamodels for describing defence capabilities, operations, systems and services.

**Purpose.** Defence programmes involve many organizations building interoperable systems over decades. Standardized viewpoints and metamodels let their architecture descriptions be exchanged, compared and analysed.

**What it includes.** DoDAF 2.02 organizes models into eight viewpoints — All, Capability, Data and Information, Operational, Project, Services, Standards and Systems — over a data-centric metamodel called DM2. NAF version 4 organizes viewpoints in a grid of concerns and aspects and lets organizations choose a supporting metamodel. Both place capabilities and operational needs before systems, an idea that matches capability-based planning in civil enterprises (<a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">Chapter 8</a>).

**Why it is needed.** Enterprises that supply defence customers are often required to deliver architecture descriptions in these frameworks. Others can learn from their capability-first structure and their emphasis on exchangeable, model-based descriptions.

<a id="sec_3_4_3"></a>

### 3.4.3 Unified Architecture Framework

**Definition.** The <span data-source="omg-uaf">Unified Architecture Framework</span> (UAF), published by the Object Management Group, unifies concepts from <span data-source="dodaf-2-02">DoDAF</span>, the former UK MODAF and <span data-source="nato-architecture-framework-4">NAF</span> in one domain-oriented grid with a modelling language based on SysML.

**Purpose.** UAF supports model-based systems engineering of complex systems of systems, in defence and in industries such as aerospace, energy and transport, where enterprise and systems architecture must connect.

**What it includes.** A grid of domains — such as strategic, operational, services, personnel, resources, security, projects and standards — against model kinds; a metamodel; and the UAF modelling language for tools that support SysML. <a href="#fig-3-4">Figure 3.4</a> shows UAF’s relation to DoDAF and NAF.

The government and defence frameworks share an emphasis on common taxonomies and on capabilities before systems, but differ in structure, as the table compares.

<a id="tbl-3-1"></a>



Table 3.1: Government and defence frameworks compared

| Framework | Publisher | Organizing structure | Idea worth borrowing elsewhere |
|:---|:---|:---|:---|
| <span data-source="omb-2013-feaf-2">FEAF</span> version 2 | United States Office of Management and Budget (2013) | Six reference models and the Collaborative Planning Methodology | A common taxonomy to tag investments and find duplication |
| DoDAF 2.02 | United States Department of Defense | Eight viewpoints over the DM2 metamodel | Capabilities and operational needs described before systems |
| NAF version 4 | NATO | A grid of concerns and aspects with a choice of metamodel | Viewpoints selected by concern |
| UAF | Object Management Group | A grid of domains against model kinds, with a modelling language | One metamodel shared by tools that support SysML |



**Why it is needed.** Enterprises with large engineering programmes increasingly connect enterprise architecture with model-based systems engineering. UAF provides the bridge when <span data-source="archimate-3-2">ArchiMate</span>’s level of abstraction is not enough for engineering analysis.

**Example.** The reference retailer is not a government or defence organization, but it used one idea from these frameworks. Following the reference-model approach of FEAF, it defined a simple taxonomy for its application portfolio — business area, capability, application type and hosting model — and tagged all 150 applications with it. The tags made the duplication analysis of <a href="ch11-application-portfolio-management.md#sec-application-portfolio-management">Chapter 11</a> a query instead of a project.

> [!WARNING]
>
> ### Common Pitfall
>
> Adopting a defence framework because a tool supports it. A civil enterprise buys a modelling tool with DoDAF or UAF templates and begins producing operational and systems viewpoints that its stakeholders do not understand. Use these frameworks when a customer or regulator requires them, or borrow specific ideas, but do not adopt their full viewpoint sets without need.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to use government and defence frameworks.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Mandated use | A government or defence customer requires the framework | Compliance and exchangeability; extra effort and specialized skills |
> | Borrow specific ideas | Reference models or capability-first structures would help | Low cost and useful structure; requires adaptation |
> | Not used | No mandate and no specific need | No overhead; ideas must come from other sources |

<a id="sec-iso-architecture-standards"></a>

## 3.5 ISO/IEC/IEEE 42010, 42020 and 42030

Three international standards define what an architecture description is, which processes produce and govern architecture, and how architecture is evaluated. They are not frameworks in the sense of <span data-source="togaf-10-fundamental-content">TOGAF</span>, but they provide a neutral basis against which frameworks and practices can be checked. This section explains what each standard contributes.



<a id="fig-3-5"></a>

![Core concepts of architecture description in ISO/IEC/IEEE 42010](../../assets/diagrams/rendered/ch03-42010.png)

*Figure 3.5: Core concepts of architecture description in ISO/IEC/IEEE 42010*



The <span data-source="iso-iec-ieee-42010">ISO/IEC/IEEE 42010</span> concepts of stakeholders, concerns, viewpoints and views apply at every level of the trilogy. At solution level, they shape the view set of one architecture description, which the *Solutions Architecture Handbook* covers in [Section 5.1](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch05-architecture-documentation.md#sec_5_1).

<a id="sec_3_5_1"></a>

### 3.5.1 ISO/IEC/IEEE 42010: Architecture Description

**Definition.** <span data-source="iso-iec-ieee-42010">ISO/IEC/IEEE 42010:2022</span> specifies requirements for architecture descriptions, architecture description frameworks and architecture description languages, for software, systems and enterprises.

**Purpose.** The standard gives precise meanings to terms that frameworks use loosely — stakeholder, concern, viewpoint, view, model — and defines what a description must contain to be well formed. It lets an enterprise check that its own framework is complete and consistent.

**What it includes.** <a href="#fig-3-5">Figure 3.5</a> shows the core chain: an entity of interest (an enterprise, system or software) has stakeholders; stakeholders have concerns; concerns are framed by viewpoints, which define the conventions for constructing views; views make up the architecture description. The standard also defines correspondences between elements of different views and the rationale for decisions. The 2022 edition explicitly covers enterprises as entities of interest. The *Solutions Architecture Handbook* applies the standard’s viewpoint concept to the description of a solution ([Solutions Architecture Handbook, Section 8.2](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch08-architecture-frameworks-methods-and-standards.md#sec_8_2)).

**Why it is needed.** Enterprise frameworks differ in vocabulary. Mapping them to 42010’s concepts makes them comparable and helps an enterprise define its own viewpoints (<a href="ch05-modelling-and-architecture-repository.md#sec-modelling-repository">Chapter 5</a>) with explicit stakeholders and concerns.

<a id="sec_3_5_2"></a>

### 3.5.2 ISO/IEC/IEEE 42020: Architecture Processes

**Definition.** <span data-source="iso-iec-ieee-42020">ISO/IEC/IEEE 42020:2019</span> defines a set of processes for architecting: architecture governance, architecture management, architecture conceptualization, architecture evaluation, architecture elaboration and architecture enablement.

**Purpose.** The standard describes what an architecture practice must do, independently of any particular method, and so provides a neutral checklist for designing or assessing a practice.

**What it includes.** Governance sets direction and oversight for architecture work across the enterprise. Management plans and controls architecture work. Conceptualization develops architecture concepts and options. Evaluation assesses architectures against objectives. Elaboration describes architectures in sufficient detail for their users. Enablement provides the capabilities, methods, tools and skills the other processes need. Each process has purpose, outcomes and activities.

**Why it is needed.** Practices built around one method often neglect governance or enablement. Mapping the practice to the six processes shows such gaps, and it is a useful input to the maturity assessment in <a href="ch21-measuring-enterprise-architecture.md#sec-measuring-ea">Chapter 21</a>.

<a id="sec_3_5_3"></a>

### 3.5.3 ISO/IEC/IEEE 42030: Architecture Evaluation

**Definition.** <span data-source="iso-iec-ieee-42030">ISO/IEC/IEEE 42030:2019</span> specifies a framework for architecture evaluation: its objectives, the factors to consider, the methods to use and the results to produce.

**Purpose.** Evaluation happens at every level, from a single solution to the enterprise portfolio. The standard gives a method-neutral structure so that evaluations are planned, executed and reported consistently.

**What it includes.** Evaluation objectives derived from stakeholder concerns; value assessment and quality assessment; evaluation approaches and methods, which may include scenario-based methods such as ATAM; and a defined form for evaluation results. Solution-level evaluation is covered in depth in the *Solutions Architecture Handbook* ([Solutions Architecture Handbook, Chapter 6](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch06-architecture-evaluation.md)); at enterprise level the same structure applies to evaluating segment architectures, target states and roadmaps against strategic objectives.

**Why it is needed.** Enterprise architecture rarely evaluates its own target states formally; they are approved by consensus. A structured evaluation, even a light one, exposes weak assumptions before the enterprise invests in them.

**Example.** The reference retailer used 42010 to define its four core viewpoints, each with named stakeholders and concerns: a capability viewpoint for executives, an application landscape viewpoint for the portfolio board, an information viewpoint for data owners and a technology standards viewpoint for platform teams. When the Commerce target state was proposed, it was evaluated with a light 42030-style review against the goal of doubling online sales, which revealed that the target state assumed real-time stock data the ERP could not provide.

> [!WARNING]
>
> ### Common Pitfall
>
> Treating the ISO standards as academic. Because they define concepts rather than templates, practices ignore them and keep using viewpoints with no stated stakeholders or concerns. Use 42010 to give every viewpoint a stakeholder and a concern, and 42020 to check that the practice covers governance and enablement, not only description.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to use the ISO/IEC/IEEE architecture standards.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Reference for designing the practice | Building or reviewing the enterprise’s own framework | Neutral, complete basis; requires interpretation |
> | Formal conformance | Contracts, regulators or certifications require it | Demonstrable conformance; documentation overhead |
> | Background knowledge only | Small practice with a stable tailored framework | No overhead; gaps may go unnoticed |

<a id="sec-lightweight-agile-ea"></a>

## 3.6 Lightweight and Agile Enterprise Architecture

Many organizations find comprehensive frameworks too heavy and have developed lighter approaches that focus on a small set of artifacts and on continuous, collaborative practice. Some of these approaches are based on studies of how successful practices actually work; others adapt enterprise architecture to agile delivery. This section describes the main ideas and how they relate to the classic frameworks.



<a id="fig-3-6"></a>

![Six general types of enterprise architecture artifacts (CSVLOD) and the reference retailer’s gap](../../assets/diagrams/rendered/ch03-csvlod.png)

*Figure 3.6: Six general types of enterprise architecture artifacts (CSVLOD) and the reference retailer’s gap*



<a id="sec_3_6_1"></a>

### 3.6.1 Evidence-Based Artifact Models

**Definition.** Evidence-based artifact models describe the types of artifacts that enterprise architecture practices actually use, derived from studies of real organizations rather than from prescription.

**Purpose.** They help a practice choose a small, effective set of artifacts. Kotusev’s CSVLOD model, for example, groups artifacts into six general types: Considerations, Standards, Visions, Landscapes, Outlines and Designs.

**What it includes.** <a href="#fig-3-6">Figure 3.6</a> shows the six types grouped as rules, structures and changes. Considerations are principles and policies that describe global conceptual rules. Standards are technical rules such as technology standards and patterns. Visions are high-level business-focused structures such as capability maps and roadmaps. Landscapes are technical structures such as inventories and landscape diagrams. Outlines describe proposed changes at a high level for investment decisions. Designs describe approved changes in detail for implementation. Each type has its own users, decision processes and lifecycle.

**Why it is needed.** An artifact model based on what works helps a practice resist the pressure to produce everything a framework lists, and it connects each artifact type to the decision process it supports.

<a id="sec_3_6_2"></a>

### 3.6.2 Agile Enterprise Architecture Approaches

**Definition.** Agile enterprise architecture approaches adapt architecture work to agile and product delivery: short cycles, collaboration with teams, emergent design within guardrails and continuous updates of models.

**Purpose.** They keep the enterprise view current and relevant when most change is delivered by autonomous teams in short increments.

**What it includes.** The Open Group’s Open Agile Architecture standard and the <span data-source="togaf-10-fundamental-content">TOGAF</span> Series Guide on agile delivery describe how architecture works with agile methods. Scaled agile frameworks include architecture roles and the architectural runway (<a href="ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-adjacent-frameworks">Chapter 4</a>). Common practices: architecture as part of planning events; minimum viable architecture for new initiatives; decision records written by teams; guardrails expressed as code; and continuous inventories fed by delivery pipelines. <a href="ch02-enterprise-architecture-practice.md#sec-enterprise-architecture-practice">Chapter 2</a> describes how the practice itself is organized in such settings.

**Why it is needed.** Classic frameworks were designed for periodic planning. Without adaptation, they are bypassed by teams that deliver weekly, and the enterprise view falls out of date.

<a id="sec_3_6_3"></a>

### 3.6.3 Combining Lightweight and Classic Approaches

**Definition.** Combining approaches means using a classic framework for vocabulary, structure and large transformations, and lightweight practices for day-to-day work.

**Purpose.** The combination keeps the benefits of both: a recognized structure that partners, auditors and new staff understand, and an efficient practice that teams find helpful.

**What it includes.** The ADM as the structure for strategic and segment cycles; CSVLOD-style artifact selection for deciding which artifacts to maintain; agile practices for capability-level work inside product teams; and the ISO standards as a neutral check. The tailored framework of Section 3.2 records which practice applies at which level.

**Why it is needed.** Practices that choose only one style either become heavy or lose the ability to plan large changes. Combining them deliberately avoids both outcomes.

**Example.** The reference retailer mapped its artifacts to the six CSVLOD types and found that it maintained eleven types of Designs but no Outlines: investment proposals went to the portfolio board without an architecture view. It introduced a one-page architecture outline for every proposal above the cost threshold, which became the architecture brief of <a href="ch02-enterprise-architecture-practice.md#sec-enterprise-architecture-practice">Chapter 2</a>.

> [!WARNING]
>
> ### Common Pitfall
>
> Calling the absence of architecture “agile”. A practice stops maintaining any enterprise-wide model, declares itself agile and relies on teams to coordinate informally. Lightweight is not the same as absent: keep a small set of maintained artifacts and make them easy to update.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the style of the enterprise architecture approach.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Classic framework, tailored | Large transformations, regulated contexts, mixed delivery methods | Structure and recognizability; risk of weight |
> | Lightweight artifact-based practice | Mature organization with clear decision processes | Efficient and relevant; less guidance for large programmes |
> | Agile architecture approach | Product organization with autonomous teams | Continuous relevance; enterprise view needs deliberate care |

<a id="sec-selecting-frameworks"></a>

## 3.7 Selecting and Combining Enterprise Architecture Frameworks

No single framework covers method, description, content, governance and domain specifics equally well. Most enterprises therefore combine several, explicitly or by accident. This section gives a structured way to select and combine frameworks, and to keep the combination coherent.



<a id="fig-3-7"></a>

![From enterprise needs to a tailored framework](../../assets/diagrams/rendered/ch03-selection.png)

*Figure 3.7: From enterprise needs to a tailored framework*



<a id="sec_3_7_1"></a>

### 3.7.1 Selection Criteria

**Definition.** Selection criteria are the properties of the enterprise and of candidate frameworks that determine which frameworks to use for which purpose.

**Purpose.** Explicit criteria replace habit or tool vendor influence as the basis of the choice.

**What it includes.** Enterprise properties: mandates from customers or regulators; sector and the availability of industry reference models; size and operating model; maturity of the architecture practice; existing tools and skills; delivery methods in use. Framework properties: coverage of method, description, content and governance; community and training availability; tool support; licensing terms; and stability. The *Solutions Architecture Handbook* positions the main frameworks from the solution perspective ([Solutions Architecture Handbook, Section 8.1](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch08-architecture-frameworks-methods-and-standards.md#sec_8_1)); at enterprise level the decisive criteria are usually the operating model and the decisions the practice must support.

**Why it is needed.** Enterprises that choose by fashion or by tool often find that the framework does not support their main decisions, and switch frameworks after a few years at considerable cost.

<a id="sec_3_7_2"></a>

### 3.7.2 Combining by Purpose

**Definition.** Combining by purpose means taking each element of the enterprise’s framework — method, description standard, modelling language, content model, domain frameworks — from the source that best fits that purpose.

**Purpose.** Different frameworks are strong in different areas. A combination chosen by purpose uses each where it is strongest.

**What it includes.** <a href="#fig-3-7">Figure 3.7</a> shows a typical combination: a method (the <span data-source="togaf-10-fundamental-content">TOGAF</span> ADM, tailored, or a lightweight cycle); a description and language layer (<span data-source="iso-iec-ieee-42010">ISO/IEC/IEEE 42010</span> concepts, <span data-source="archimate-3-2">ArchiMate</span> notation, Zachman as a completeness check); and domain frameworks where they apply (<span data-source="omb-2013-feaf-2">FEAF</span>, <span data-source="dodaf-2-02">DoDAF</span>, <span data-source="nato-architecture-framework-4">NAF</span>, <span data-source="omg-uaf">UAF</span> or industry reference models). Adjacent frameworks for governance, service management and delivery are mapped separately in <a href="ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-adjacent-frameworks">Chapter 4</a>. The result is the enterprise’s own tailored framework.

**Why it is needed.** Combinations made by accident contain overlaps and contradictions — two sets of viewpoints, two definitions of capability. Combining by purpose, with a recorded mapping, avoids them.

<a id="sec_3_7_3"></a>

### 3.7.3 Keeping the Combination Coherent

**Definition.** Coherence means that the combined frameworks share one set of definitions, one metamodel and one set of governance points, so that architects do not have to translate between them.

**Purpose.** A coherent combination is easy to teach and to use; an incoherent one forces architects to remember which framework’s meaning applies where.

**What it includes.** A single glossary that defines each term once and notes its source; a single metamodel that maps the concepts of each framework to one set of elements and relationships (<a href="ch05-modelling-and-architecture-repository.md#sec-modelling-repository">Chapter 5</a>); a mapping table showing which framework each part of the practice draws on; and an owner for the tailored framework who approves changes.

**Why it is needed.** Without explicit coherence, every new architect brings a different interpretation, and the practice gradually fragments.

**Example.** The reference retailer’s tailored framework combined the <span data-source="togaf-10-fundamental-content">TOGAF</span> ADM for strategic and segment cycles, CSVLOD-style artifact selection, <span data-source="archimate-3-2">ArchiMate</span> for models, <span data-source="iso-iec-ieee-42010">ISO/IEC/IEEE 42010</span> for viewpoint definitions and Zachman as a yearly completeness check. A mapping table in the repository showed which source each element came from, and the chief architect owned changes to it.

> [!WARNING]
>
> ### Common Pitfall
>
> Combining frameworks without a shared metamodel. The practice uses TOGAF terms in its method, a tool’s built-in metamodel in its repository and a third vocabulary in its capability map. Reports from the repository do not match the method’s deliverables, and architects spend their time translating. Define one metamodel first and map every framework to it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how many frameworks to combine.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One primary framework, lightly tailored | Small practice, no external mandates | Simplicity; gaps in areas the framework covers weakly |
> | Purpose-based combination with a mapping | Most enterprises | Best fit for each purpose; requires a shared metamodel and an owner |
> | Multiple frameworks per business unit | Rarely appropriate; temporary after mergers | Local fit; enterprise view lost until harmonized |

<a id="sec-frameworks-worked-example"></a>

## 3.8 Worked Example — Tailoring a Framework for the Reference Retailer

*In practice:* When the reference retailer acquired a regional competitor, it inherited a second architecture team that had used a different approach: a Zachman-based repository with hundreds of documents classified by cell, and no method for planning change. The two teams had to agree on one framework within three months, before the integration roadmap was developed.

**Context and constraints.** The retailer’s own practice used a tailored ADM with <span data-source="archimate-3-2">ArchiMate</span> models and a decision-driven artifact set (<a href="ch01-enterprise-architecture-foundations.md#sec-enterprise-architecture-foundations">Chapter 1</a>). The acquired team had good documentation of its company’s systems, in a different tool. The integration programme needed a common capability map, a common application landscape and a roadmap. No external mandate required a particular framework.

**Step 1 — Inventory of practices.** Both teams listed their methods, artifacts, terms and tools. The comparison showed that the acquired team’s strengths were in the Engineer and Technician rows of Zachman, while the retailer’s were in business and portfolio views.

**Step 2 — Selection by purpose.** The teams agreed to keep the tailored ADM as the method, ArchiMate as the modelling language and the retailer’s repository as the single store. Zachman was kept as the completeness check and as the classification for legacy documents imported from the acquired company. <span data-source="iso-iec-ieee-42010">ISO/IEC/IEEE 42010</span> was used to redefine the four core viewpoints with stakeholders from both companies.

**Step 3 — Metamodel mapping.** The data architect mapped the acquired company’s document classes to the retailer’s metamodel. Of 412 legacy documents, 96 were converted into model elements (applications, interfaces, data stores), 140 were attached as references to those elements and the rest were archived.

**Step 4 — Recording the combined framework.** The eight-page framework document was updated with a mapping table, a merged glossary and the levels and governance points for the integration programme.

**Alternatives considered.** The acquired team proposed adopting its Zachman repository as the enterprise standard because it was more complete at the technical level. The chief architect showed that it could not support the integration’s key decisions — which capabilities to consolidate and which applications to retire — without a relationship-rich metamodel, and that the technical content could be imported into the existing repository.

**Failure scenario.** In the first integration workshop, the two teams used “capability” in different senses: the acquired team meant an application function. The resulting draft mapped applications to applications. The teams stopped, adopted the definition in <a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">Chapter 8</a>, and redid the mapping in two days.

**Outcome.** Within ten weeks both teams worked in one framework and one repository. The integration roadmap described in <a href="ch19-enterprise-transformation-and-modernization.md#sec-transformation-modernization">Chapter 19</a> was built on this basis.

<a id="tbl-3-2"></a>



Table 3.2: Reference retailer framework facts

| Fact | Value |
|:---|:---|
| Method | <span data-source="togaf-10-fundamental-content">TOGAF</span> ADM, tailored, three levels |
| Modelling language | ArchiMate |
| Completeness check | Zachman, yearly |
| Viewpoint definitions | ISO/IEC/IEEE 42010, 4 core viewpoints |
| Legacy documents converted / referenced / archived | 96 / 140 / 176 |
| Time to one framework after the acquisition | 10 weeks |



> [!NOTE]
>
> ### Review Checklist — Enterprise Architecture Frameworks
>
> - The enterprise has a recorded, tailored framework rather than an informal set of habits.
> - The ADM, if used, is applied with explicit tailoring of phases, outputs and levels.
> - Iteration cycles and architecture levels are defined, each with an owner and a rhythm.
> - The Zachman Framework, if used, serves as a checklist or classification, not as a work plan.
> - Government or defence frameworks are used where mandated, or specific ideas are borrowed deliberately.
> - Every viewpoint has named stakeholders and concerns, consistent with ISO/IEC/IEEE 42010.
> - The practice has been checked against the six processes of <span data-source="iso-iec-ieee-42020">ISO/IEC/IEEE 42020</span>.
> - Target states and roadmaps are evaluated against strategic objectives before major investment.
> - The artifact set is limited to types that support identified decisions.
> - Lightweight and agile practices are used where they fit, without abandoning enterprise-wide models.
> - All frameworks in use are mapped to one metamodel and one glossary.
> - An owner approves changes to the tailored framework.

<a id="sec_3_9"></a>

## 3.9 Chapter Review

<a id="sec_3_9_1"></a>

### 3.9.1 Key Takeaways

- The <span data-source="togaf-10-fundamental-content">TOGAF Standard</span> is the most widely used framework; its ADM is a generic method that each organization tailors and iterates.
- The Zachman Framework is an ontology, not a method: a classification of descriptive representations by perspective and question, useful as a completeness check.
- Government and defence frameworks contribute reference models, viewpoints and federation ideas that other sectors can borrow.
- <span data-source="iso-iec-ieee-42010">ISO/IEC/IEEE 42010</span>, 42020 and 42030 give a neutral reference for architecture descriptions, processes and evaluation.
- Lightweight and agile approaches focus on a small set of artifacts and continuous, collaborative practice.
- No single framework covers everything: combine them by purpose and record the mapping, so the combination is explicit rather than accidental.

<a id="sec_3_9_2"></a>

### 3.9.2 Review Questions

1.  How closely should an enterprise follow the ADM, and what does tailoring it involve (<a href="#sec-togaf-adm">Section 3.1</a>)?
2.  When is a baseline-first, a target-first or a decision-scoped iteration the right choice (<a href="#sec-tailoring-adm">Section 3.2</a>)?
3.  What role can the Zachman Framework play in a practice that uses another method (<a href="#sec-zachman">Section 3.3</a>)?
4.  How do <span data-source="iso-iec-ieee-42010">ISO/IEC/IEEE 42010</span>, 42020 and 42030 differ from a framework such as <span data-source="togaf-10-fundamental-content">TOGAF</span> (<a href="#sec-iso-architecture-standards">Section 3.5</a>)?
5.  In the acquisition example, how did the two teams combine their frameworks, and what went wrong in the first workshop with the word “capability” (<a href="#sec-frameworks-worked-example">Section 3.8</a>)?

<a id="sec_3_10"></a>

## 3.10 Further Reading

<!-- library:further-reading ch03 -->

- The Open Group. *The TOGAF Standard, 10th Edition: Fundamental Content*. The Open Group, 2025. The Architecture Development Method, its techniques and the architecture content framework.
- The Open Group. *The TOGAF Standard, 10th Edition: Series Guides*. The Open Group, 2025. Guidance on business architecture, security, agile delivery and other topics.
- Zachman, J. A. “A Framework for Information Systems Architecture.” *IBM Systems Journal* 26(3), 1987, pp. 276–292. The origin of the framework.
- Office of Management and Budget. *Federal Enterprise Architecture Framework*, version 2, 2013. Reference models and the Collaborative Planning Methodology.
- US Department of Defense. *DoD Architecture Framework (DoDAF)*, version 2.02. Viewpoints and the DM2 metamodel.
- NATO. *NATO Architecture Framework*, version 4. The NAF grid of viewpoints.
- Object Management Group. *Unified Architecture Framework (UAF)*. Domains, metamodel and modelling language.
- ISO/IEC/IEEE 42010:2022. *Software, Systems and Enterprise — Architecture Description*. Architecture description.
- ISO/IEC/IEEE 42020:2019, *Software, systems and enterprise — Architecture processes*. Architecture processes.
- ISO/IEC/IEEE 42030:2019, *Software, systems and enterprise — Architecture evaluation framework*. Architecture evaluation.
- Kotusev, S. *The Practice of Enterprise Architecture: A Modern Approach to Business and IT Alignment*. SK Publishing, 2nd edition, 2021. The CSVLOD model of enterprise architecture artifacts.

<!-- /library -->

- *Solutions Architecture Handbook*, [Chapter 8](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch08-architecture-frameworks-methods-and-standards.md): frameworks, methods and standards from the solution perspective.

---

← [2. The Enterprise Architecture Practice](ch02-enterprise-architecture-practice.md) · [Contents](../../README.md) · [4. Adjacent Frameworks and Bodies of Knowledge](ch04-adjacent-frameworks-and-bodies-of-knowledge.md) →
