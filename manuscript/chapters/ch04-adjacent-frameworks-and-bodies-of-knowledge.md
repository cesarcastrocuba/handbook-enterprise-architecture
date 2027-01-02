← [3. Enterprise Architecture Frameworks](ch03-enterprise-architecture-frameworks.md) · [Contents](../../README.md) · [5. Modelling and the Architecture Repository](ch05-modelling-and-architecture-repository.md) →

<a id="sec-adjacent-frameworks"></a>

# 4. Adjacent Frameworks and Bodies of Knowledge

Enterprise architecture is never the only management framework in an enterprise. The board governs information technology through a governance standard, auditors assess controls against COBIT, service management follows ITIL or ISO/IEC 20000, delivery runs on a scaled agile framework or a project method, and analysts, business architects and data managers each bring their own body of knowledge. Each framework has its own vocabulary, roles and artifacts, and most of them describe some part of the work that enterprise architecture also claims. This chapter explains the frameworks that sit next to enterprise architecture, what each one is for, where it touches the architecture practice and how to connect them so that they reinforce one another instead of producing duplicate reviews and conflicting inventories. The enterprise architecture frameworks themselves are the subject of <a href="ch03-enterprise-architecture-frameworks.md#sec-enterprise-architecture-frameworks">Chapter 3</a>.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Internal audit or a regulator assesses information technology governance against COBIT or <span data-source="iso-iec-38500">ISO/IEC 38500</span>.
> - Service management, portfolio management or delivery frameworks are being introduced or revised.
> - Architecture reviews duplicate change approvals, stage gates or portfolio reviews.
> - The application inventory in the architecture repository disagrees with the configuration database.
> - A business architecture, business analysis or data management function is being set up.
> - An industry reference model is being considered as a starting point for capability or process maps.

> [!TIP]
>
> ### Key Takeaway
>
> Map every adjacent framework to the enterprise architecture practice by interface, not by territory: for each one, name what architecture provides to it, what it provides to architecture and which single artifact or decision point both use. One inventory, one roadmap and one review per decision is the goal.

<a id="sec-it-governance-frameworks"></a>

## 4.1 IT Governance: ISO/IEC 38500 and COBIT

Governance decides who sets direction for the use of information technology, who is accountable for its results and how performance is monitored. Two references dominate: <span data-source="iso-iec-38500">ISO/IEC 38500</span>, a short standard addressed to the governing body, and COBIT, a detailed framework from ISACA that translates governance into objectives that management can implement and auditors can assess. Enterprise architecture is one of those objectives, which makes the relationship direct. <a href="#fig-4-1">Figure 4.1</a> shows the governance and management objectives and the place of enterprise architecture.



<a id="fig-4-1"></a>

![Governance and management objectives and the place of enterprise architecture](../../assets/diagrams/rendered/ch04-edm-cobit.png)

*Figure 4.1: Governance and management objectives and the place of enterprise architecture*



<a id="sec_4_1_1"></a>

### 4.1.1 ISO/IEC 38500: Governance of IT for the Organization

**Definition.** <span data-source="iso-iec-38500">ISO/IEC 38500</span> is the international standard that gives principles, definitions and a model for the governing body of an organization — the board or its equivalent — to govern the current and future use of information technology. The 2024 edition builds on the model and principles of the 2015 edition and aligns them with ISO 37000, the standard for the governance of organizations.

**Purpose.** The standard makes information technology a governance matter rather than a technical one. It places accountability for its use with the governing body, which delegates management but cannot delegate accountability.

**What it includes.** The Evaluate–Direct–Monitor model: the governing body evaluates current and future use of information technology, directs the preparation and implementation of strategies and policies, and monitors conformance and performance. Principles that, in the 2015 edition, covered responsibility, strategy, acquisition, performance, conformance and human behaviour; the 2024 edition restates them in the language of organizational governance. The standard deliberately does not prescribe processes.

**Why it is needed.** A board that does not recognize its role in technology decisions leaves strategic choices — such as replacing a core system or adopting artificial intelligence at scale — to management alone. For enterprise architecture, the standard explains why the target state and the major roadmap decisions must be presented to the governing body for direction, and why monitoring their progress is a board responsibility rather than an internal architecture report.

<a id="sec_4_1_2"></a>

### 4.1.2 COBIT 2019: Governance and Management Objectives

**Definition.** COBIT 2019 is ISACA’s framework for the governance and management of enterprise information and technology. It defines 40 governance and management objectives, grouped in five domains, and explains how to design a governance system tailored to the enterprise.

**Purpose.** COBIT turns governance principles into objectives with defined practices, activities, information flows and metrics, so that management can implement them and auditors can assess them on a common scale.

**What it includes.** One governance domain, Evaluate, Direct and Monitor (EDM), consistent with ISO/IEC 38500, and four management domains: Align, Plan and Organize (APO); Build, Acquire and Implement (BAI); Deliver, Service and Support (DSS); and Monitor, Evaluate and Assess (MEA). Seven components of a governance system: processes; organizational structures; principles, policies and frameworks; information; culture, ethics and behaviour; people, skills and competencies; and services, infrastructure and applications. Design factors — such as enterprise strategy, risk profile, threat landscape and the role of information technology — that set the priority of each objective. A goals cascade that links stakeholder needs to enterprise goals and to alignment goals. Capability levels from 0 to 5, used to assess processes.

**Why it is needed.** COBIT is the framework most internal and external auditors use to assess information technology. An architecture practice that ignores it will be assessed against it anyway, usually by people who do not know how the practice actually works. Using COBIT’s structure to describe the practice makes assessments faster and their findings more useful.

<a id="sec_4_1_3"></a>

### 4.1.3 Enterprise Architecture in COBIT: APO03

**Definition.** APO03, Managed Enterprise Architecture, is the COBIT management objective that covers the establishment of a common architecture of business processes, information, data, applications and technology, so that the enterprise can achieve its strategy effectively and efficiently.

**Purpose.** APO03 gives the architecture practice a recognized place in the governance system, with a defined set of practices against which its capability can be assessed and improved.

**What it includes.** Management practices that develop the enterprise architecture vision, define the reference architecture, select opportunities and solutions, define the architecture implementation and provide enterprise architecture services. Related objectives that architecture depends on or serves: APO02 Managed Strategy, APO05 Managed Portfolio, APO11 Managed Quality, APO12 Managed Risk, BAI02 Managed Requirements Definition, BAI03 Managed Solutions Identification and Build, and BAI06 Managed IT Changes. Example metrics, such as the share of projects that use enterprise architecture services and the number of exceptions to architecture standards.

**Why it is needed.** When the architecture function’s charter (<a href="ch02-enterprise-architecture-practice.md#sec-enterprise-architecture-practice">Chapter 2</a>) is mapped to APO03, its services, deliverables and metrics can be compared with an accepted reference. Gaps become visible — a practice that has a reference architecture but no process for selecting opportunities is incomplete in a way the business can understand. Measuring the practice is covered in more depth in <a href="ch21-measuring-enterprise-architecture.md#sec-measuring-ea">Chapter 21</a>.

<a id="sec_4_1_4"></a>

### 4.1.4 Using COBIT Without Bureaucracy

**Definition.** Using COBIT proportionately means selecting and prioritizing the objectives that matter for the enterprise through its design factors and focus areas, and implementing them through existing processes rather than creating a parallel compliance structure.

**Purpose.** The aim is to obtain COBIT’s benefits — a shared language with auditors, a complete view of governance and a basis for improvement — without paperwork that adds no control.

**What it includes.** A design workshop that applies the design factors and selects target capability levels for the priority objectives. A mapping of each priority objective to the processes, roles and artifacts that already implement it. An assessment cycle aligned with the audit plan. Evidence drawn from working records — decision logs, roadmaps, review records — rather than from documents produced for the assessment.

**Why it is needed.** COBIT implemented as a checklist of every activity produces evidence folders and little change in behaviour. Implemented through the design factors, it focuses attention on the few objectives that carry real risk.

**Example.** At the reference retailer, internal audit assessed APO03 at capability level 1 at the start of the architecture practice: architecture work was performed, but inconsistently. The design workshop placed APO03, APO05 and BAI06 among the priority objectives because of the unified commerce programme and the <span data-source="eu-directive-2022-2555">NIS2</span> continuity duties. The target was level 3 within eighteen months. The evidence offered was the decision log, the architecture briefs and the roadmap, not new documents.

> [!WARNING]
>
> ### Common Pitfall
>
> Treating COBIT as a second architecture framework. Teams rewrite their architecture process in COBIT terms and maintain two descriptions of the same work. Keep one practice description and add a mapping table from its services and artifacts to APO03 and related objectives; auditors need the mapping, not a rewrite.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to relate the architecture practice to the governance framework.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Map the practice to APO03 and related objectives | Most enterprises with internal audit | Shared language with auditors; little extra effort |
> | Adopt COBIT as the governance system, with architecture inside it | Regulated sectors; governance programme already under way | Complete and assessable; needs sponsorship and sustained effort |
> | Reference <span data-source="iso-iec-38500">ISO/IEC 38500</span> only, at board level | Small enterprises; no audit requirement | Clear accountability; no detailed assessment basis |

<a id="sec-service-management-frameworks"></a>

## 4.2 Service Management: ITIL and ISO/IEC 20000

Service management is how an enterprise designs, delivers, operates and improves the technology services its customers and employees use. Its frameworks own processes — change, incident, configuration, service level — that architecture depends on, and they own inventories that architecture also maintains. This section explains ITIL and ISO/IEC 20000 and the interfaces that matter. <a href="#fig-4-2">Figure 4.2</a> shows the service value system and its links to architecture and certification.



<a id="fig-4-2"></a>

![The service value system and its links to architecture and certification](../../assets/diagrams/rendered/ch04-itil-svs.png)

*Figure 4.2: The service value system and its links to architecture and certification*



Service management practices reach each solution as production readiness criteria and as the incident, change and service-level processes it must join before go-live. The *Solutions Architecture Handbook* applies them to a single solution in [Section 15.3](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch15-deployment-and-operations.md#sec_15_3).

<a id="sec_4_2_1"></a>

### 4.2.1 ITIL 4 and the Service Value System

**Definition.** ITIL is a widely used body of guidance for service management, now published by PeopleCert. <span data-source="axelos-itil-4">ITIL 4</span>, published in 2019, describes a service value system in which opportunity and demand are turned into value through guiding principles, governance, a service value chain, practices and continual improvement.

**Purpose.** ITIL helps organizations co-create value with consumers through products and services, rather than only run processes. It provides a common vocabulary for the people who build, run and support services.

**What it includes.** Seven guiding principles, such as “focus on value” and “progress iteratively with feedback”. Four dimensions of service management: organizations and people, information and technology, partners and suppliers, and value streams and processes. A service value chain of six activities: plan, improve, engage, design and transition, obtain or build, and deliver and support. Thirty-four practices grouped as general management, service management and technical management practices.

**Why it is needed.** Most enterprises run their operations on ITIL concepts even when they do not name them. An architect who speaks the same language can connect target states and roadmaps to the services, changes and configuration records that operations teams actually manage.

<a id="sec_4_2_2"></a>

### 4.2.2 Architecture Management Within ITIL

**Definition.** Architecture management is one of the general management practices of <span data-source="axelos-itil-4">ITIL 4</span>. Its stated purpose is to provide an understanding of all the elements that make up an organization and how they relate, so that the organization can achieve its current and future objectives.

**Purpose.** Recognizing the practice inside ITIL places enterprise architecture in the service management system rather than beside it, and connects it to the practices that consume its output.

**What it includes.** ITIL’s description of business, service, information, technology and environmental architecture, and of the movement from baseline to target state through transitions — broadly consistent with the enterprise architecture frameworks of <a href="ch03-enterprise-architecture-frameworks.md#sec-enterprise-architecture-frameworks">Chapter 3</a>. The interfaces that matter most in practice: service configuration management, which holds the operational inventory; change enablement, which authorizes changes; portfolio management; service design; and information security management.

**Why it is needed.** If the architecture team and the service management team do not agree where the architecture practice sits, both will claim the same inventory and the same reviews. The ITIL description gives a neutral basis for agreeing responsibilities: architecture owns the target and the roadmap, service management owns the operational records and the change authorization, and both use the same identifiers.

<a id="sec_4_2_3"></a>

### 4.2.3 ITIL Version 5

**Definition.** ITIL Version 5 is the successor to <span data-source="axelos-itil-4">ITIL 4</span>, released by PeopleCert from 2026. It keeps the guiding principles, the four dimensions, the value system and continual improvement of ITIL 4 and organizes guidance around an end-to-end product and service lifecycle.

**Purpose.** The revision responds to the convergence of product management, digital delivery and service management, and to the use of artificial intelligence in operations, for which a separate governance module has been published.

**What it includes.** A product and service lifecycle that covers discovery, design, delivery, operation and improvement in one model; guidance for working with agile, DevOps and project methods; practice guides organized around roles; and an extension on the governance of artificial intelligence. The change enablement practice and the idea of a change authority are retained.

**Why it is needed.** Enterprises that are updating their service management will adopt the new structure gradually. Architects should check which version the operations function uses and map to its terms; because ITIL Version 5 is recent, the current publications should be consulted for detail rather than secondary summaries.

<a id="sec_4_2_4"></a>

### 4.2.4 ISO/IEC 20000 and the Service Management System

**Definition.** <span data-source="iso-iec-20000-1">ISO/IEC 20000-1:2018</span> specifies requirements for establishing, implementing, maintaining and continually improving a service management system. It is certifiable, which ITIL is not.

**Purpose.** The standard lets an organization demonstrate to customers and regulators that its service management meets a defined level, independently of the guidance it uses to get there.

**What it includes.** Requirements organized in the common management system structure shared with <span data-source="iso-iec-27001">ISO/IEC 27001</span> and ISO 9001: context, leadership, planning, support, operation, performance evaluation and improvement. Operational requirements for service portfolio, relationship and agreement, supply and demand, service design, build and transition, resolution and fulfilment, and service assurance. The structure makes integrated management systems — service, security and quality — practical.

**Why it is needed.** Where a certified service management system exists, architecture outputs that change services, such as transition architectures, enter its controlled processes. Knowing the clauses helps architects produce evidence once, in the form the system needs.

**Example.** The reference retailer’s operations function used <span data-source="axelos-itil-4">ITIL 4</span> terms and held a configuration database with 187 application entries, against 150 applications in the architecture repository. The two teams agreed that the repository would be the master for applications and their capabilities and the configuration database the master for deployed instances, and they shared one application identifier. Reconciliation removed 37 entries that were duplicates, retired systems or components of other applications.

> [!WARNING]
>
> ### Common Pitfall
>
> Two inventories with two owners and no shared identifier. The architecture repository and the configuration database drift apart within months, and each team distrusts the other’s data. Agree on which record is master for which attributes, use one identifier and reconcile on a schedule.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how architecture connects to change enablement.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Architecture review before normal changes above a risk threshold | Most enterprises | Architecture conformance checked once, at design time; change authority checks readiness |
> | Architecture representative on the change authority | Low maturity; few design-time reviews | Late but visible control; slows changes |
> | No link; conformance checked only in projects | Mature teams with strong guardrails | Fast; relies on automated guardrails and good design reviews |

The details of change types and approval models are a delivery concern, covered from the solution perspective in the [*Solutions Architecture Handbook*, Section 15.4](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch15-deployment-and-operations.md#sec_15_4).

<a id="sec-it4it"></a>

## 4.3 The IT Value Chain: IT4IT

Service management frameworks describe practices; they say less about how information and tools should flow across the whole technology lifecycle. The <span data-source="it4it-3-0-1">IT4IT Standard</span> from The Open Group fills that gap with a reference architecture for managing the business of technology. For enterprise architects it is both a reference model for the technology function’s own landscape and a description of where architecture roadmaps enter the delivery lifecycle. <a href="#fig-4-3">Figure 4.3</a> shows the seven IT4IT value streams.



<a id="fig-4-3"></a>

![The seven IT4IT value streams](../../assets/diagrams/rendered/ch04-it4it.png)

*Figure 4.3: The seven IT4IT value streams*



<a id="sec_4_3_1"></a>

### 4.3.1 Structure of the IT4IT Standard

**Definition.** The <span data-source="it4it-3-0-1">IT4IT Standard</span>, version 3.0.1, is a reference architecture for digital management: it defines the value streams, functional components and data objects that an organization needs to manage digital products and services across their lifecycle.

**Purpose.** IT4IT gives the technology function a model of its own business, so that its management tools — portfolio, backlog, build, deployment, catalogue, monitoring — can be integrated around shared data rather than connected point to point.

**What it includes.** Seven value streams: Evaluate, which assesses the digital product portfolio to guide strategy and investment; Explore, which details and budgets portfolio items into a product backlog and roadmap; Integrate, which plans, builds and tests a product release; Deploy, which installs or updates a release in production; Release, which publishes service offers; Consume, which manages the consumer’s journey from selection to support; and Operate, which monitors and maintains running product instances. A metamodel of data objects such as digital product, portfolio backlog item, product release, service offer and architecture roadmap. Functional components that hold and manage those objects.

**Why it is needed.** Many technology functions run a dozen management tools that do not share identifiers, so nobody can trace a strategic decision to the products, releases and incidents it caused. IT4IT provides a vendor-neutral target for that landscape.

<a id="sec_4_3_2"></a>

### 4.3.2 IT4IT and Enterprise Architecture

**Definition.** The relationship between <span data-source="it4it-3-0-1">IT4IT</span> and enterprise architecture runs in two directions: architecture roadmaps are inputs to the Evaluate and Explore value streams, and IT4IT is a reference architecture that the enterprise architect applies to the technology function itself.

**Purpose.** Making both directions explicit lets the architecture practice place its outputs where decisions are taken, and lets it design the toolchain that holds them.

**What it includes.** In the Evaluate stream, the architecture roadmap and capability assessments inform portfolio decisions (Chapters <a href="ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">16</a> and <a href="ch17-investment-portfolio-and-value-management.md#sec-investment-value">17</a>). In the Explore stream, architecture briefs shape the scope of portfolio items before they enter product backlogs. In the Integrate and Deploy streams, standards and guardrails are checked automatically where possible. Applied to the technology function, IT4IT serves as a capability and application reference model when the enterprise rationalizes its management tools.

**Why it is needed.** Architecture outputs that do not enter the portfolio and backlog streams do not influence what gets built. IT4IT names the points where they must enter.

<a id="sec_4_3_3"></a>

### 4.3.3 Adopting IT4IT Selectively

**Definition.** Selective adoption uses <span data-source="it4it-3-0-1">IT4IT</span> as a reference for specific decisions — integrating two management tools, defining a data object, rationalizing a tool portfolio — rather than implementing the full reference architecture.

**Purpose.** It obtains the model’s main benefit, shared data across the technology lifecycle, at a cost proportionate to the problem being solved.

**What it includes.** A mapping of current management tools to IT4IT functional components; a list of the data objects that must be shared, with their master tool; and a short target state for the technology management landscape, maintained in the same repository as other architecture models.

**Why it is needed.** A full implementation is a multi-year programme that few organizations need. Most gain more from fixing two or three broken flows, such as from portfolio item to product backlog or from incident to the application record.

**Example.** The reference retailer mapped its eleven technology management tools to the IT4IT functional components and found that the portfolio tool and the team backlog tools shared no identifier. A single initiative identifier, carried from the architecture brief to the portfolio item and to every epic, made it possible to report the progress of each roadmap item from delivery data.

> [!WARNING]
>
> ### Common Pitfall
>
> Implementing the reference architecture as a programme. A team designs the complete target toolchain before fixing any flow, and the work loses sponsorship before it delivers. Start from the broken flows that hurt decisions, and use IT4IT to make each fix consistent with the next.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to use <span data-source="it4it-3-0-1">IT4IT</span>.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Reference for targeted integrations | Most enterprises | Low cost; consistent data flows over time |
> | Target architecture for a toolchain rationalization | Many overlapping management tools; tool contracts renewing | Clear end state; needs a funded programme |
> | Not used | Small technology function with one integrated platform | No effort; no reference when the landscape grows |

<a id="sec-scaled-agile-lpm"></a>

## 4.4 Scaled Agile and Lean Portfolio Management: SAFe and Alternatives

Many enterprises deliver through agile teams organized around products or value streams and coordinate them with a scaling framework. These frameworks reshape how investment decisions are taken and how architecture reaches teams, so the enterprise architecture practice must fit them rather than run beside them. <a href="#fig-4-4">Figure 4.4</a> shows lean portfolio management and the inputs from enterprise architecture.



<a id="fig-4-4"></a>

![Lean portfolio management and the inputs from enterprise architecture](../../assets/diagrams/rendered/ch04-lpm.png)

*Figure 4.4: Lean portfolio management and the inputs from enterprise architecture*



<a id="sec_4_4_1"></a>

### 4.4.1 SAFe and Its Architecture Roles

**Definition.** The Scaled Agile Framework (SAFe), maintained by Scaled Agile, Inc., whose current version, AI-Native SAFe, followed the version 6 releases in August 2026, is a knowledge base of roles, events and artifacts for applying lean and agile practices across teams of teams, portfolios and the enterprise.

**Purpose.** SAFe aligns many agile teams on shared objectives and cadences, and connects their work to strategy through a portfolio layer.

**What it includes.** Agile release trains, groups of teams that plan and deliver together on a common cadence. Architecture roles at different levels: system architects for trains and solution architects for large solutions, and an enterprise architect who promotes adaptive design and holistic technology strategy across value streams. The architectural runway — existing technical foundations that allow near-term features to be delivered without excessive redesign — and enablers, the work that extends it. Strategic themes that connect enterprise strategy to portfolios.

**Why it is needed.** In a SAFe enterprise, architecture that is not expressed as runway, enablers, guardrails and portfolio epics does not enter the plan. The enterprise architect’s work must be shaped into those forms.

<a id="sec_4_4_2"></a>

### 4.4.2 Lean Portfolio Management

**Definition.** Lean portfolio management (LPM) is SAFe’s approach to aligning strategy and execution by applying lean and systems thinking to strategy and investment funding, agile portfolio operations and governance.

**Purpose.** LPM replaces project-based annual budgeting with funding of value streams and lightweight, evidence-based decisions about which large initiatives to start.

**What it includes.** Strategy and investment funding: strategic themes, a portfolio vision, value stream budgets and participatory budgeting. Agile portfolio operations: coordination of value streams and support for operational excellence. Lean governance: spending guardrails, forecasting and measurement. A portfolio kanban through which epics move from funnel to implementation, each with a lean business case and a minimum viable product to test its hypothesis.

**Why it is needed.** When funding follows value streams, the architecture roadmap no longer drives investment by itself through approved projects. It has to inform budgets, guardrails and epics. The target state and roadmap of <a href="ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">Chapter 16</a> become inputs to the portfolio vision, and enabler epics carry the architecture changes that no single value stream would fund.

<a id="sec_4_4_3"></a>

### 4.4.3 Alternatives to SAFe

**Definition.** Other approaches to scaling agile include Large-Scale Scrum (LeSS), Scrum@Scale, Disciplined Agile from the Project Management Institute, and flight levels. Each scales agile practices with a different balance of structure and autonomy.

**Purpose.** Knowing the alternatives helps the architecture practice adapt to the approach the enterprise has chosen, or advise on the choice when the decision is open.

**What it includes.** LeSS keeps one product backlog and one product owner for many teams and minimizes added roles. Scrum@Scale scales Scrum through networks of teams and a scaled product owner and Scrum Master structure. Disciplined Agile offers a toolkit of choices rather than one method. Flight levels focus on coordination at operational, coordination and strategic levels. Mike Cohn’s *Succeeding with Agile* explains the organizational patterns common to them, including communities of practice, which are often the most effective channel for architectural guidance.

**Why it is needed.** Architecture guidance written for one scaling framework fails in another. In LeSS, for example, there is no dedicated architecture role at team-of-teams level, so guidance travels through communities of practice and the product backlog.

<a id="sec_4_4_4"></a>

### 4.4.4 Fitting Enterprise Architecture into Agile Portfolios

**Definition.** Fitting enterprise architecture into an agile portfolio means expressing architecture outputs as artifacts the portfolio already uses — guardrails, enablers, epics, runway and acceptance criteria — and taking part in its events.

**Purpose.** It ensures that architecture shapes funded work without adding a separate approval stage.

**What it includes.** Architecture guardrails published as part of lean governance. Enabler epics for cross-cutting changes, with a lean business case written with the architecture team. Participation in portfolio sync and planning events. Architecture briefs (<a href="ch02-enterprise-architecture-practice.md#sec-enterprise-architecture-practice">Chapter 2</a>) attached to epics before they are approved. Measures of runway health, such as the share of planned features that need no new foundations.

**Why it is needed.** Agile organizations reject stage gates that sit outside their cadence. Architecture that travels inside the portfolio’s own artifacts is used; architecture that requires a separate gate is bypassed.

**Example.** At the reference retailer, the commerce division adopted lean portfolio management for its two agile release trains. The domain architect for Commerce attended portfolio sync, the Order Orchestration improvement from <a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">Chapter 8</a> became an enabler epic with a lean business case, and the architecture brief was attached to every epic before it left the analysis state.

> [!WARNING]
>
> ### Common Pitfall
>
> Adding an architecture gate to the portfolio kanban that meets on its own calendar. Epics wait for the architecture board, teams start work anyway and the gate becomes a formality. Review epics during the analysis state, at the portfolio’s own cadence, and publish guardrails so most epics need no review.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how architecture enters the agile portfolio.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Guardrails and enabler epics inside LPM | SAFe or similar portfolio layer in place | Architecture funded and visible; requires architects in portfolio events |
> | Communities of practice and backlog items | LeSS or minimal-role scaling | Low ceremony; depends on architects’ influence |
> | Separate architecture approval of epics | High regulatory exposure | Strong control; risk of delay and bypass |

The architectural runway and enablers are also discussed from the solution perspective in the [*Solutions Architecture Handbook*, Section 8.2](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch08-architecture-frameworks-methods-and-standards.md#sec_8_2).

<a id="sec-programme-project-management"></a>

## 4.5 Programme and Project Management: PMBOK, PRINCE2 and MSP

Not all change is delivered by persistent agile teams. Large transformations, regulatory programmes, acquisitions and infrastructure moves are still run as programmes and projects. Their methods define when architecture decisions are taken, who owns them and how compliance is checked. <a href="#fig-4-5">Figure 4.5</a> shows the portfolio, programme and project layers and their architecture inputs.



<a id="fig-4-5"></a>

![Portfolio, programme and project layers and their architecture inputs](../../assets/diagrams/rendered/ch04-pm-layers.png)

*Figure 4.5: Portfolio, programme and project layers and their architecture inputs*



<a id="sec_4_5_1"></a>

### 4.5.1 The PMBOK Guide

**Definition.** *A Guide to the Project Management Body of Knowledge* (<span data-source="pmi-2025-pmbok-guide-8">PMBOK Guide</span>), published by the Project Management Institute together with *The Standard for Project Management*, describes principles, performance domains and practices for managing projects. The seventh edition (2021) replaced the earlier process groups with principles and performance domains; the eighth edition, released at the end of 2025, consolidates the principles and performance domains and reintroduces a set of non-prescriptive processes.

**Purpose.** The PMBOK Guide gives project managers a shared body of knowledge that is independent of industry and of predictive, adaptive or hybrid delivery.

**What it includes.** Principles for project delivery; performance domains such as stakeholders, team, planning, delivery, measurement and uncertainty; tailoring guidance; and models, methods and artifacts. The eighth edition’s processes give practitioners concrete steps again, without mandating them.

**Why it is needed.** Most project managers have been trained in the PMBOK Guide. Architecture inputs framed in its terms — scope, risk, stakeholders, quality requirements — reach the project plan more reliably than architecture documents that project managers must interpret.

<a id="sec_4_5_2"></a>

### 4.5.2 PRINCE2

**Definition.** PRINCE2 is a process-based project management method published by PeopleCert. Its seventh edition (2023) is organized around principles, practices, processes, the project context and people.

**Purpose.** PRINCE2 provides a controlled structure with clear roles, management stages, tolerances and a business case that must remain valid throughout the project.

**What it includes.** Seven principles, including continued business justification, manage by stages and manage by exception. Seven practices: business case, organizing, plans, quality, risk, issues and progress. Seven processes from starting up to closing a project. A project board with executive, senior user and senior supplier roles, and project assurance that can include architecture assurance.

**Why it is needed.** In PRINCE2 projects, architecture conformance has a natural home in project assurance and in the quality practice, and stage boundaries are the points where architecture decisions should be confirmed. Using these points avoids separate architecture gates.

<a id="sec_4_5_3"></a>

### 4.5.3 Managing Successful Programmes

**Definition.** Managing Successful Programmes (MSP), fifth edition (2020), is a method for programme management: coordinating a set of projects and other work to deliver outcomes and benefits that contribute to strategic objectives.

**Purpose.** MSP manages transformational change whose value appears only when outputs from several projects are combined and adopted.

**What it includes.** Principles, governance themes — such as organization, design, justification, knowledge, assurance, decisions and benefits — and a transformational flow of processes from identification to closure. A programme design that describes the target operating model and the tranches through which it is reached.

The three methods work at different levels and give architecture different entry points, as the table compares.

<a id="tbl-4-1"></a>



Table 4.1: Three methods and where architecture enters them

| Method | Owner and edition | Level | Core structure | Where architecture enters |
|:---|:---|:---|:---|:---|
| <span data-source="pmi-2025-pmbok-guide-8">PMBOK Guide</span> | Project Management Institute, eighth edition | Project | Principles, performance domains, tailoring, models and methods | Planning, delivery and uncertainty domains |
| PRINCE2 | PeopleCert, seventh edition (2023) | Project | Seven principles, seven practices, seven processes | Project assurance at stage boundaries |
| MSP | AXELOS, now PeopleCert, fifth edition (2020) | Programme | Principles, governance themes, transformational flow | Programme design and tranches as transition architectures |



**Why it is needed.** MSP’s programme design and tranches correspond closely to the target state and the transition architectures of enterprise architecture (<a href="ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">Chapter 16</a>). Programmes run without that correspondence often redesign the target state in parallel with the architecture team.

<a id="sec_4_5_4"></a>

### 4.5.4 Architecture in Programmes and Projects

**Definition.** Architecture in programmes and projects is the set of interfaces through which the enterprise architecture practice shapes and checks change delivered by programmes and projects.

**Purpose.** It makes the enterprise target state and its transitions binding on the programmes that implement them, without duplicating their governance.

**What it includes.** Transition architectures that define programme tranches. Architecture briefs at project initiation. Architecture contracts — agreements on scope, standards and deviations — signed at the start of design (<a href="ch18-enterprise-architecture-governance.md#sec-ea-governance">Chapter 18</a>). Architecture assurance within project assurance or the quality practice. Confirmation of architecture decisions at stage boundaries and at programme tranche reviews.

**Why it is needed.** Without these interfaces, projects optimize for their own scope and schedule and accumulate exceptions that the enterprise inherits. With them, deviations become explicit decisions, recorded and funded where necessary.

**Example.** The reference retailer ran the integration of the acquired competitor as an MSP programme with three tranches, each matching a transition architecture. Each project under it started with an architecture brief, and the domain architect provided architecture assurance to the project board at stage boundaries.

> [!WARNING]
>
> ### Common Pitfall
>
> Programme design and enterprise architecture developed by different teams. The programme’s target operating model and the architecture target state disagree, and projects follow whichever is more convenient. Make the transition architectures the programme’s tranche definitions, maintained by one team.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where architecture assurance sits in projects.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Inside project assurance and stage boundaries | PRINCE2 or stage-based projects | No extra gates; depends on assurance being exercised |
> | Architecture contract with design-authority review | Large or high-risk projects | Explicit commitments; added effort for both sides |
> | Self-assessment against guardrails | Small, low-risk projects | Minimal overhead; relies on spot checks |

<a id="sec-bodies-of-knowledge"></a>

## 4.6 Bodies of Knowledge: BIZBOK, BABOK and DAMA-DMBOK

Three bodies of knowledge cover disciplines that overlap closely with enterprise architecture: business architecture, business analysis and data management. Each comes from a professional association and reflects the accumulated practice of its community. <a href="#fig-4-6">Figure 4.6</a> shows the bodies of knowledge that contribute to the enterprise architecture practice.



<a id="fig-4-6"></a>

![Bodies of knowledge that contribute to the enterprise architecture practice](../../assets/diagrams/rendered/ch04-boks.png)

*Figure 4.6: Bodies of knowledge that contribute to the enterprise architecture practice*



<a id="sec_4_6_1"></a>

### 4.6.1 The BIZBOK Guide

**Definition.** *A Guide to the Business Architecture Body of Knowledge* (BIZBOK Guide), published and regularly revised by the Business Architecture Guild, describes the practice of business architecture: its domains, blueprints, techniques and use in planning.

**Purpose.** The BIZBOK Guide gives business architects a shared method for representing the business in a way that supports strategy execution, independently of technology.

**What it includes.** Core domains — capabilities, value streams, information and organization — and extended domains such as stakeholders, policies, products, initiatives and metrics. Guidance on capability mapping, value stream mapping and cross-mapping them. Scenarios for using business architecture in strategy, investment, mergers and transformation. Industry reference models contributed by members.

**Why it is needed.** The capability and value stream techniques of Chapters <a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">8</a> and <a href="ch09-value-streams-processes-and-organization.md#sec-value-streams-processes-organization">9</a> follow the BIZBOK approach in many respects. Aligning with it makes the enterprise’s business architecture recognizable to practitioners and consistent with published reference models.

<a id="sec_4_6_2"></a>

### 4.6.2 The BABOK Guide

**Definition.** *A Guide to the Business Analysis Body of Knowledge* (BABOK Guide), version 3, published by the International Institute of Business Analysis (IIBA), defines business analysis as the practice of enabling change by defining needs and recommending solutions that deliver value to stakeholders.

**Purpose.** BABOK provides the vocabulary, tasks and techniques of business analysis across predictive and adaptive approaches.

**What it includes.** The Business Analysis Core Concept Model, with six concepts: change, need, solution, stakeholder, value and context. Six knowledge areas: planning and monitoring, elicitation and collaboration, requirements life cycle management, strategy analysis, requirements analysis and design definition, and solution evaluation. Fifty techniques, among them business capability analysis, business model canvas and process modelling.

**Why it is needed.** Business analysts and architects work on the same initiatives. The strategy analysis knowledge area overlaps with architecture work on current state, future state and change strategy. Agreeing who does what — for example, that architects own the capability map and analysts use it to scope requirements — prevents parallel models.

<a id="sec_4_6_3"></a>

### 4.6.3 DAMA-DMBOK

**Definition.** The *DAMA Guide to the Data Management Body of Knowledge* (DAMA-DMBOK), second edition, published by DAMA International, describes data management as a set of knowledge areas coordinated by data governance.

**Purpose.** DMBOK gives data managers a common framework for the policies, roles, processes and architecture that make data a reliable, governed asset.

**What it includes.** The DAMA wheel of eleven knowledge areas with data governance at its centre: data architecture; data modelling and design; data storage and operations; data security; data integration and interoperability; document and content management; reference and master data; data warehousing and business intelligence; metadata; and data quality. Environmental factors for each area — goals, activities, roles, deliverables, techniques and tools.

**Why it is needed.** Data architecture is both a DMBOK knowledge area and a domain of enterprise architecture. The two communities must agree on one data architecture function, its models and its place in data governance. <a href="ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">Chapter 10</a> develops the enterprise information and data perspective.

<a id="sec_4_6_4"></a>

### 4.6.4 Combining the Bodies of Knowledge

**Definition.** Combining the bodies of knowledge means assigning each discipline’s artifacts to an owner and placing them in one metamodel, so that business architecture, business analysis and data management build on shared models.

**Purpose.** It lets each discipline work with its own techniques while the enterprise keeps one set of capabilities, value streams, information concepts and data entities.

**What it includes.** A responsibility table that names the owner of each shared artifact: capability map, value streams, information concepts, logical data models, requirements. Mappings from each body of knowledge’s terms to the enterprise glossary. Joint communities of practice for the overlapping techniques.

**Why it is needed.** Each body of knowledge claims capability analysis, information modelling or current-state assessment as its own. Without explicit assignment, an enterprise ends up with three capability maps.

**Example.** At the reference retailer, the business analysis team had started its own capability list for requirements scoping. It was replaced by the enterprise capability map of <a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">Chapter 8</a>, owned by the business architect. The data architect, a member of both the architecture practice and the data governance council, owned the information concepts and the logical data models.

> [!WARNING]
>
> ### Common Pitfall
>
> Each discipline maintaining its own version of the same model. Business architects, analysts and data managers each keep a list of capabilities or information concepts, and the lists disagree. Assign one owner per shared model and have the other disciplines use and challenge it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where business architecture sits.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Inside the enterprise architecture practice | Most enterprises | One metamodel; business architecture may be seen as an IT activity |
> | In the strategy or transformation office, linked to EA | Strong strategy function; business-led transformation | Business ownership; needs firm model-sharing agreements |
> | Distributed among business analysts | Small organizations | Low cost; models fragment without a coordinating owner |

<a id="sec-industry-reference-models"></a>

## 4.7 Industry Reference Models: APQC PCF, ARTS, BIAN and TM Forum

Industry reference models are published capability, process, information and interface models that a sector shares. They save effort, give a vocabulary that suppliers and peers understand and make benchmarks possible, but they are generic by design and must be adapted. <a href="#fig-4-7">Figure 4.7</a> shows the industry reference models as seeds for the enterprise’s own models.



<a id="fig-4-7"></a>

![Industry reference models as seeds for the enterprise’s own models](../../assets/diagrams/rendered/ch04-industry-models.png)

*Figure 4.7: Industry reference models as seeds for the enterprise’s own models*



<a id="sec_4_7_1"></a>

### 4.7.1 Cross-Industry Process Models: APQC PCF

**Definition.** The <span data-source="apqc-process-classification-framework">APQC Process Classification Framework</span> (PCF) is a taxonomy of business processes maintained by APQC, available in a cross-industry version and in industry-specific versions, including retail.

**Purpose.** The PCF lets organizations describe their processes in a common structure and compare performance against benchmarks that use the same structure.

**What it includes.** Process categories divided into operating processes, such as developing products and services and delivering physical products, and management and support processes, such as managing human capital and information technology. A hierarchy from category to process group, process, activity and task, with stable identifiers. Associated measures used in APQC benchmarking.

**Why it is needed.** A process map built on the PCF can be completed quickly and compared with benchmarks. It is also a useful cross-check for a capability map: a capability without corresponding processes, or a process without a capability, deserves a question.

<a id="sec_4_7_2"></a>

### 4.7.2 Retail Standards: ARTS

**Definition.** <span data-source="omg-arts-retail-standards">ARTS</span> (Association for Retail Technology Standards) is a set of retail technology standards, originally developed under the National Retail Federation and transferred to the Object Management Group in 2017.

**Purpose.** ARTS gives retailers and their suppliers common data models, interface specifications and technical reports, so that store, commerce and enterprise systems can be integrated with less custom mapping.

**What it includes.** The ARTS data model, which describes retail business entities such as items, locations, transactions, customers and inventory; interface standards for point-of-sale and related systems; and guidance documents on retail technology topics.

**Why it is needed.** For a retailer, ARTS is a ready source of information concepts and terms that suppliers recognize. Using it as a reference for the enterprise information model reduces arguments about names and helps with the integration of acquired businesses.

<a id="sec_4_7_3"></a>

### 4.7.3 Banking and Telecommunications: BIAN and TM Forum

**Definition.** BIAN (Banking Industry Architecture Network) publishes a service landscape of several hundred service domains, each a discrete business capability with standard service operations, for banking. TM Forum publishes Frameworx and the Open Digital Architecture (ODA) for telecommunications, including the Business Process Framework (eTOM), the Information Framework (SID) and a library of Open APIs.

**Purpose.** These models give their industries a shared decomposition of the business and a basis for interoperable software components and interfaces.

**What it includes.** For BIAN, service domains grouped by business area, business object models and semantic APIs. For TM Forum, process, information and application frameworks, the ODA component model and Open API specifications widely implemented by suppliers.

**Why it is needed.** Enterprises in these sectors can start their capability and information models from these references and buy components that conform to them. Enterprises in other sectors can study them as examples of how a mature industry model is structured and governed.

<a id="sec_4_7_4"></a>

### 4.7.4 Adapting Reference Models

**Definition.** Adapting a reference model means selecting the parts relevant to the enterprise, renaming or merging elements to fit its language and strategy, recording the mapping and tracking the model’s versions.

**Purpose.** It obtains a reference model’s speed and comparability while keeping the enterprise’s models a description of its own business.

**What it includes.** A scope decision, a mapping table from reference elements to enterprise elements, a record of elements added for differentiating capabilities and of elements removed, and a version reference so that later releases can be compared.

**Why it is needed.** A reference model adopted unchanged describes a generic company. Differentiating capabilities, which matter most for strategy, are exactly the ones a generic model treats as ordinary.

**Example.** The reference retailer started its process map from the APQC retail PCF and its information model from the <span data-source="omg-arts-retail-standards">ARTS</span> data model. Of the PCF’s level-two process groups, about two-thirds were kept, the rest were merged or removed, and omnichannel processes such as ship-from-store were added. The mapping table is kept in the repository with the version of each reference.

> [!WARNING]
>
> ### Common Pitfall
>
> Adopting a reference model as the enterprise model. Its generic categories hide the differentiating capabilities, and stakeholders do not recognize their business. Use the reference as a seed and a checklist, and record every adaptation.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to use an industry reference model.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Seed and checklist, adapted and mapped | Most enterprises | Fast start with enterprise relevance; requires mapping maintenance |
> | Adopt as enterprise standard | Regulated or highly standardized sector; component market built on it | Interoperability and comparability; less expression of differentiation |
> | Build own models only | No mature reference exists for the sector | Full fit; slower and harder to benchmark |

Industry reference models are also introduced, with a wider list of sectors, in the [*Solutions Architecture Handbook*, Section 8.2](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch08-architecture-frameworks-methods-and-standards.md#sec_8_2).

<a id="sec-mapping-frameworks"></a>

## 4.8 Mapping Frameworks to the Enterprise Architecture Practice

With so many frameworks in use, the architecture practice needs one view of how they fit together. This section describes a simple mapping that makes the interfaces explicit and assigns each shared artifact to one owner. <a href="#fig-4-8">Figure 4.8</a> shows how adjacent frameworks connect to the enterprise architecture practice.



<a id="fig-4-8"></a>

![How adjacent frameworks connect to the enterprise architecture practice](../../assets/diagrams/rendered/ch04-mapping.png)

*Figure 4.8: How adjacent frameworks connect to the enterprise architecture practice*



<a id="sec_4_8_1"></a>

### 4.8.1 The Interface Map

**Definition.** An interface map is a table that lists, for each adjacent framework in use, what the enterprise architecture practice provides to it, what it provides to the practice and the artifact or decision point where they meet.

**Purpose.** The map replaces arguments about territory with agreements about interfaces, and makes gaps and duplications visible.

**What it includes.** One row per framework or function, with columns for provides to architecture, receives from architecture, shared artifact, shared identifier, decision point and owner (<a href="#tbl-4-2">Table 4.2</a>).

<a id="tbl-4-2"></a>



Table 4.2: Example interface map between enterprise architecture and adjacent frameworks

| Framework or function | Provides to EA | Receives from EA | Shared artifact or decision point |
|:---|:---|:---|:---|
| Governance (<span data-source="iso-iec-38500">ISO/IEC 38500</span>, COBIT) | Mandate, objectives, assessment | Target state, roadmap, APO03 evidence | Board direction on roadmap; audit assessment |
| Service management (ITIL, ISO/IEC 20000) | Operational inventory, incidents, changes | Standards, lifecycle states, target state | Application identifier; change risk threshold |
| <span data-source="it4it-3-0-1">IT4IT</span> toolchain | Portfolio and delivery data | Architecture roadmap, briefs | Initiative identifier |
| Agile portfolio (SAFe/LPM) | Epics, budgets, runway status | Guardrails, enabler epics | Epic analysis state |
| Programmes and projects (MSP, PRINCE2, <span data-source="pmi-2025-pmbok-guide-8">PMBOK</span>) | Plans, stage boundaries, assurance | Transition architectures, contracts | Tranche reviews; stage boundaries |
| Bodies of knowledge (BIZBOK, BABOK, DMBOK) | Techniques, analysis, data governance | Capability map, information model | Model ownership table |
| Industry reference models | Seeds, vocabulary, benchmarks | Mapping and adaptation | Mapping table with versions |



**Why it is needed.** Without a map, every framework introduction reopens the same questions about who reviews what. With one, a new framework is added by writing its row.

<a id="sec_4_8_2"></a>

### 4.8.2 Removing Duplicate Controls

**Definition.** Removing duplicate controls means identifying the points where two frameworks check the same thing — such as architecture conformance in both a design review and a change approval — and keeping only the one that is most effective.

**Purpose.** The purpose is to reduce lead time and effort without weakening control, and to make each remaining control meaningful.

**What it includes.** A walk-through of a typical initiative from idea to operation, listing every review, gate and approval and what each checks. A decision on which check to keep for each concern, usually the earliest one with sufficient information. Agreement from the owners of the removed checks, who must trust the evidence from the remaining one.

**Why it is needed.** Each framework adds controls in good faith. Together they can require an initiative to explain the same design to four boards. Duplicate controls teach teams to treat all reviews as formalities.

<a id="sec_4_8_3"></a>

### 4.8.3 Keeping the Map Current

**Definition.** Keeping the map current is the routine of reviewing the interface map when a framework is introduced, upgraded or retired, and at least once a year.

**Purpose.** Frameworks change — COBIT, ITIL, SAFe and the <span data-source="pmi-2025-pmbok-guide-8">PMBOK Guide</span> have all been revised in recent years — and the enterprise’s use of them changes with reorganizations.

**What it includes.** An owner of the map, usually the chief architect. A trigger list: new framework version, reorganization, audit findings about duplicated or missing controls. A short review with the owners of each adjacent function. The map stored with the tailored framework description of <a href="ch03-enterprise-architecture-frameworks.md#sec-enterprise-architecture-frameworks">Chapter 3</a>.

**Why it is needed.** An outdated interface map is worse than none: it gives false assurance that responsibilities are clear.

**Example.** The reference retailer’s chief architect reviewed the map when the operations function began planning its move to ITIL Version 5 and found that the change enablement interface would not change, but that the new guidance on artificial intelligence governance overlapped with the enterprise AI principles of <a href="ch22-enterprise-ai-strategy-and-governance.md#sec-enterprise-ai">Chapter 22</a>. The two owners agreed that the enterprise principles would be the master and the operations guidance would reference them.

> [!WARNING]
>
> ### Common Pitfall
>
> Mapping frameworks in a slide deck rather than in operational agreements. The mapping looks complete but nobody changes a review, an identifier or a template. Each row of the map should change at least one working practice or record why none is needed.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to manage the relationships between frameworks.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Interface map owned by the architecture practice | Most enterprises | Clear owner; architecture seen as coordinator |
> | Integrated management system owned by a governance office | Several certified management systems | Strong integration; heavier process |
> | Informal coordination | Few frameworks; small organization | No overhead; gaps found late |

<a id="sec-adjacent-frameworks-worked-example"></a>

## 4.9 Worked Example — Aligning Architecture with the Management Frameworks of the Reference Retailer

*In practice:* A year after the architecture practice was established, the reference retailer’s internal audit planned a review of information technology governance against COBIT, prompted by the new NIS2 continuity duties. At the same time, teams complained that an initiative had to pass an architecture review, a portfolio review, a project stage gate and a change approval that all asked similar questions. The chief architect was asked to align the practice with the other frameworks before the audit.

**Context and constraints.** The frameworks in use were COBIT for audit, <span data-source="axelos-itil-4">ITIL 4</span> for operations, lean portfolio management for the commerce division’s two release trains, PRINCE2-style stage boundaries for other projects, and the tailored ADM of <a href="ch03-enterprise-architecture-frameworks.md#sec-enterprise-architecture-frameworks">Chapter 3</a> for architecture. The 23 applications supporting important business services (<a href="ch01-enterprise-architecture-foundations.md#sec-enterprise-architecture-foundations">Chapter 1</a>) had to show traceable governance from roadmap to change. No new staff were available, and the audit was due in four months.

**Step 1 — Walk-through of an initiative.** The architects traced the Order Orchestration enabler epic from idea to production. They found 14 points where the initiative interacted with a framework, of which five checked architecture conformance in some form.

**Step 2 — Interface map.** The team built the interface map of <a href="#tbl-4-2">Table 4.2</a> with the owners of each function. Each row named a shared artifact and a shared identifier. The application identifier from the architecture repository was adopted in the configuration database, and the initiative identifier was carried from the architecture brief to the portfolio item and its epics.

**Step 3 — Removing duplicates.** Of the five conformance checks, two were kept: the architecture brief review in the analysis state of the portfolio kanban, and the design-authority review for designs above a risk threshold. The project stage gate accepted the brief and design-authority record as evidence, and the change authority checked only readiness for normal changes, relying on the design-time review for conformance.

**Step 4 — APO03 mapping.** The charter’s services and the artifact set were mapped to the APO03 practices, with links to working records as evidence. The mapping fit on two pages.

**Step 5 — Inventory reconciliation.** The repository and the configuration database were reconciled: 187 entries became 150 applications, and the 23 important-service applications were tagged in both.

**Alternatives considered.** Operations proposed making the change authority the only architecture control, because it saw every change. The architects showed that by the time a change reached it, the design was built and the cost of rejection was high, and that most changes were standard changes that never reached the authority. Audit proposed a full COBIT implementation across all 40 objectives; the chief information officer limited it to the priority objectives from the design workshop.

**Failure scenario.** In the first month, a project manager treated the brief as optional because the project had passed its stage gate, and a new integration bypassed the integration standards of <a href="ch12-enterprise-integration-and-api-strategy.md#sec-enterprise-integration-api">Chapter 12</a>. The interface map was updated so that the stage gate required the brief’s identifier, and the integration was brought into line during the next release.

**Outcome.** The audit rated APO03 at capability level 2, with a plan to reach level 3, and found no gaps in traceability for the important-service applications. The median time from portfolio approval to the start of delivery fell from nine to six weeks, mainly because three duplicate reviews were removed.

<a id="tbl-4-3"></a>



Table 4.3: Reference retailer adjacent framework facts

| Fact | Value |
|:---|:---|
| Frameworks mapped | COBIT, ITIL 4, LPM, PRINCE2-style stages, <span data-source="it4it-3-0-1">IT4IT</span> (selective), BIZBOK, DMBOK, <span data-source="apqc-process-classification-framework">APQC PCF</span>, <span data-source="omg-arts-retail-standards">ARTS</span> |
| Framework touchpoints in one initiative | 14, of which 5 conformance checks |
| Conformance checks kept | 2 (brief review in LPM analysis; design authority above risk threshold) |
| Application records before / after reconciliation | 187 / 150 |
| Technology management tools mapped to IT4IT | 11 |
| APO03 capability level before / after / target | 1 / 2 / 3 |
| Approval-to-start lead time before / after | 9 / 6 weeks |



> [!NOTE]
>
> ### Review Checklist — Adjacent Frameworks and Bodies of Knowledge
>
> - The governing body gives direction on the enterprise target state and major roadmap decisions.
> - The architecture practice is mapped to COBIT APO03 and the related objectives, with working records as evidence.
> - COBIT objectives are prioritized through design factors rather than implemented in full by default.
> - The architecture repository and the configuration database share an application identifier and agreed master attributes.
> - The interface between architecture review and change enablement is defined by risk.
> - The version of ITIL in use is known, and architecture terms are mapped to it.
> - Architecture roadmaps enter portfolio evaluation and backlog exploration at named points.
> - In agile portfolios, architecture is expressed as guardrails, enabler epics and runway.
> - Programme tranches correspond to transition architectures.
> - Architecture assurance uses project stage boundaries rather than separate gates.
> - Business architecture, business analysis and data management share one capability map and one information model, each with one owner.
> - Industry reference models are used as seeds, with recorded mappings and versions.
> - An interface map lists every adjacent framework, its shared artifact and its decision point.
> - Duplicate conformance checks have been identified and removed.

<a id="sec_4_10"></a>

## 4.10 Chapter Review

<a id="sec_4_10_1"></a>

### 4.10.1 Key Takeaways

- Enterprise architecture works alongside governance, service management, portfolio, programme and data frameworks that each own part of the lifecycle.
- <span data-source="iso-iec-38500">ISO/IEC 38500</span> and COBIT set direction and accountability for IT; the architecture practice maps to COBIT objectives such as APO03.
- ITIL and ISO/IEC 20000 own change, incident, configuration and service level; architecture connects to change enablement above a risk threshold.
- Scaling frameworks and lean portfolio management reshape how investment decisions are taken, and architecture enters them as guardrails and enabler epics.
- Bodies of knowledge (BIZBOK, BABOK, DAMA-DMBOK) and industry reference models (APQC, <span data-source="omg-arts-retail-standards">ARTS</span>, BIAN, TM Forum) are seeds and checklists to adapt, not standards to adopt whole.
- One interface map that assigns each shared artifact to one owner removes duplicate checks between frameworks.

<a id="sec_4_10_2"></a>

### 4.10.2 Review Questions

1.  How does the architecture practice relate to COBIT and <span data-source="iso-iec-38500">ISO/IEC 38500</span> (<a href="#sec-it-governance-frameworks">Section 4.1</a>)?
2.  How should architecture connect to change enablement in service management (<a href="#sec-service-management-frameworks">Section 4.2</a>)?
3.  How does architecture enter an agile portfolio run with lean portfolio management (<a href="#sec-scaled-agile-lpm">Section 4.4</a>)?
4.  How should an industry reference model be used, and what is the risk of adopting it as the enterprise standard (<a href="#sec-industry-reference-models">Section 4.7</a>)?
5.  In the audit example, how many conformance checks did the walk-through find, which ones were kept, and why was the change authority not enough as the only architecture control (<a href="#sec-adjacent-frameworks-worked-example">Section 4.9</a>)?

<a id="sec_4_11"></a>

## 4.11 Further Reading

<!-- library:further-reading ch04 -->

- ISO/IEC 38500:2024. *Information Technology — Governance of IT for the Organization*. Principles and the governance model for the governing body.
- ISACA. *COBIT 2019 Framework: Introduction and Methodology*. ISACA, 2018. Design factors, the goals cascade and the governance system.
- ISACA. *COBIT 2019 Framework: Governance and Management Objectives*. 2018. The 40 governance and management objectives.
- AXELOS. *ITIL 4: Foundation*, ITIL 4 edition. TSO, 2019. The service value system and its practices.
- PeopleCert. *ITIL (Version 5)*. PeopleCert, 2026. The product and service lifecycle and practice guidance.
- ISO/IEC 20000-1:2018. *Information Technology — Service Management — Part 1: Service Management System Requirements*.
- The Open Group. *The IT4IT Standard*, version 3.0.1. Value streams, functional components and the data metamodel for digital management.
- Scaled Agile, Inc. *AI-Native SAFe*. Scaled Agile, 2026. Lean portfolio management, architectural runway and architecture roles.
- Cohn, M. *Succeeding with Agile*. Addison-Wesley, 2009. Organizational patterns for scaling agile.
- Project Management Institute. *The Standard for Project Management and A Guide to the Project Management Body of Knowledge (PMBOK Guide)*, 7th ed. PMI, 2021. The principle-based edition.
- Project Management Institute. *A Guide to the Project Management Body of Knowledge (PMBOK Guide)*, 8th ed. PMI, 2025. The current edition.
- PeopleCert. *Managing Successful Projects with PRINCE2*, 7th ed. PeopleCert, 2023. Project management method: principles, practices and processes.
- AXELOS. *Managing Successful Programmes*, 5th ed. TSO, 2020. Programme management for transformational change.
- Business Architecture Guild. *A Guide to the Business Architecture Body of Knowledge (BIZBOK Guide)*.
- International Institute of Business Analysis. *A Guide to the Business Analysis Body of Knowledge (BABOK Guide)*, version 3. 2015.
- DAMA International. *DAMA-DMBOK: Data Management Body of Knowledge*. Technics Publications, 2nd edition, 2017.
- APQC. *Process Classification Framework*, cross-industry and retail versions.
- Object Management Group. *ARTS* retail standards. Retail reference data and process models.
- BIAN. *Banking Industry Architecture Network Service Landscape*. bian.org. The banking industry reference architecture.
- TM Forum. *Open Digital Architecture (ODA)* and *Open APIs*. tmforum.org. The telecommunications reference architecture.

<!-- /library -->

- *Solutions Architecture Handbook*, [Chapter 8](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch08-architecture-frameworks-methods-and-standards.md) and [Chapter 15](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch15-deployment-and-operations.md): frameworks and change enablement from the solution perspective.
- Section 4.6 in the data trilogy: *Data Governance Handbook*, [Section 1.3, Governance, Management and Architecture](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch01-data-governance-foundations.md#sec-governance-management-architecture).

---

← [3. Enterprise Architecture Frameworks](ch03-enterprise-architecture-frameworks.md) · [Contents](../../README.md) · [5. Modelling and the Architecture Repository](ch05-modelling-and-architecture-repository.md) →
