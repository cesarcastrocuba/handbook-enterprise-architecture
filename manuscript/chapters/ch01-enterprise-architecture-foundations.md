← [The Enterprise Architect Role](../front-matter/enterprise-architect-role.md) · [Contents](../../README.md) · [2. The Enterprise Architecture Practice](ch02-enterprise-architecture-practice.md) →

<a id="sec-enterprise-architecture-foundations"></a>

# 1. Enterprise Architecture Foundations

Enterprise architecture is the discipline that keeps an organization’s business and technology coherent while both change. It describes what the enterprise has today, what it needs for its strategy, and the order in which to change it, so that hundreds of separate decisions about projects, systems, data and suppliers add up to a deliberate whole. This chapter defines the discipline, the domains it covers, the value it should deliver, its place next to solutions and software architecture, and the main schools of thought that shape how it is practised.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - An organization is setting up or resetting an enterprise architecture function and needs a shared definition of what it is for.
> - Executives ask what enterprise architecture delivers and how they would notice its absence.
> - Solutions architects, software architects and enterprise architects disagree about who decides what.
> - A team must choose between a documentation-heavy and a decision-focused style of enterprise architecture.

> [!TIP]
>
> ### Key Takeaway
>
> Enterprise architecture exists to improve enterprise-wide decisions about change: what to invest in, what to standardize, what to retire and in which order. Models, principles and roadmaps are means to that end. Judge an enterprise architecture practice by the quality and consistency of the decisions it informs, not by the size of its repository.

<a id="sec-what-ea-is"></a>

## 1.1 What Enterprise Architecture Is and Is Not

Enterprise architecture is easy to describe too broadly (“everything about the enterprise”) or too narrowly (“the IT standards team”). A precise definition helps the function choose its work and helps others know when to involve it. This section gives a working definition, the questions the discipline answers and the common misconceptions it must avoid.



<a id="fig-1-1"></a>

![Enterprise architecture between strategy and change](../../assets/diagrams/rendered/ch01-ea-purpose.png)

*Figure 1.1: Enterprise architecture between strategy and change*



<a id="sec_1_1_1"></a>

### 1.1.1 A Working Definition

**Definition.** Enterprise architecture is the practice of describing the fundamental structure of an enterprise — its capabilities, information, applications, technology and the relationships between them — and of using that description, together with agreed principles, to guide the enterprise’s change towards its strategy. The *architecture* is the structure; the *practice* is the work of describing, analysing and steering it.

**Purpose.** The definition places enterprise architecture between strategy and change. Strategy states where the enterprise wants to go; change initiatives move parts of it. Enterprise architecture translates the first into constraints and priorities for the second, and feeds back what the current structure makes easy, hard or impossible.

**What it includes.** A description of the current state at the level of detail decisions need; a description of one or more target states; principles and standards that constrain how change is made; a roadmap of transitions; and the processes that connect those artifacts to investment, design and governance decisions. <a href="#fig-1-1">Figure 1.1</a> shows that flow, including the feedback from the operating enterprise in the form of measures, incidents and technical debt.

**Why it is needed.** Large organizations change through many initiatives owned by different people, each optimizing its own goal. Without a shared description and shared rules, the sum of locally sensible decisions is an enterprise with duplicated capabilities, inconsistent data and a technology estate that becomes more expensive to change every year.

<a id="sec_1_1_2"></a>

### 1.1.2 The Questions Enterprise Architecture Answers

**Definition.** The questions are the recurring decisions that need an enterprise-wide view because no single business unit, programme or system owner can answer them alone.

**Purpose.** Defining the function by its questions keeps it focused on decisions. It also makes it easier to show value: each answered question is a decision that was made better, faster or more consistently.

**What it includes.** Typical questions: Which capabilities does the strategy depend on, and how mature are they? Where do we have several applications, processes or teams doing the same thing? Which information is shared across the enterprise, and who owns it? Which technologies do we standardize on, and which do we retire? What must change first, and what depends on what? Which proposed investments overlap or conflict? What does an acquisition or a regulation change in our landscape? Each later chapter of this book addresses one or more of these questions.

**Why it is needed.** Functions defined by their outputs (“produce the target architecture”) tend to produce outputs no one uses. Functions defined by questions are pulled into the decisions where the questions arise — portfolio boards, sourcing choices, design authorities — which is where value is created.

<a id="sec_1_1_3"></a>

### 1.1.3 What Enterprise Architecture Is Not

**Definition.** The boundaries of enterprise architecture are the activities it informs but does not own: strategy setting, portfolio management, programme management, solution design and IT operations.

**Purpose.** Clear boundaries prevent two opposite failures: a function that tries to own every decision and becomes a bottleneck, and a function that owns none and becomes a documentation service.

**What it includes.** Enterprise architecture does not set strategy; executives do, and architects contribute analysis of feasibility and options. It does not approve the budget; the portfolio board does, using architectural input. It does not design individual solutions; solutions architects do, within enterprise principles (<a href="#sec-ea-sa-swa">Section 1.4</a>). It is not the IT department’s planning office alone; its scope includes business capabilities, processes and organization. And it is not a modelling exercise: a complete model with no influence on decisions has no value.

**Why it is needed.** Enterprise architecture teams are frequently set up with vague mandates and then judged by whoever is most frustrated with them. Stating what the function does not own is as important as stating what it does, and it is the basis of the charter described in <a href="ch02-enterprise-architecture-practice.md#sec-enterprise-architecture-practice">Chapter 2</a>.

<a id="sec_1_1_4"></a>

### 1.1.4 Levels of Detail and Partitions

**Definition.** Levels of detail distinguish strategic architecture (the whole enterprise, years ahead), segment architecture (one domain, business unit or programme) and capability or solution architecture (one change). Partitions divide the enterprise into manageable areas, usually by business domain, geography or business unit.

**Purpose.** No single description can cover a large enterprise at the detail every decision needs. Levels and partitions let each description be detailed enough for its purpose and no more, while staying consistent with the others.

**What it includes.** A strategic view: the capability map, the main information concepts, the application landscape at domain level and the technology standards. Segment views: the detailed architecture of one domain, for example Commerce, owned by a domain architect. Capability or solution views: the architecture of one change, which hands over to solutions architecture. A rule for consistency: lower levels refine and must not contradict higher levels; where they must, the contradiction is raised as an exception (<a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>).

**Why it is needed.** Practices that try to model the whole enterprise at solution-level detail never finish; practices that stay at strategic level cannot help a programme. Levels and partitions make the effort proportional and give each architect a clear area of responsibility.

<a id="sec_1_1_5"></a>

### 1.1.5 Enterprise Architecture in Different Kinds of Organizations

**Definition.** The context of an enterprise — its size, sector, regulation and ownership — shapes which questions enterprise architecture must answer first and how formal the practice needs to be.

**Purpose.** The same discipline looks different in a bank, a government agency, a manufacturer and a start-up that has grown to a few thousand people. Recognizing the context avoids importing practices that fit somewhere else.

**What it includes.** Regulated enterprises such as banks, insurers and healthcare providers need traceable decisions, control mappings and evidence for supervisors; enterprise architecture there often carries part of the compliance load (<a href="ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">Chapter 15</a>). Public-sector organizations work under procurement rules, mandated frameworks and interoperability obligations between agencies, which is why government frameworks exist (<a href="ch03-enterprise-architecture-frameworks.md#sec-enterprise-architecture-frameworks">Chapter 3</a>). Groups with several business units must decide how much to standardize across units, a question of operating model (<a href="ch20-operating-model-and-organization-design.md#sec-operating-model-organization">Chapter 20</a>). Growing digital companies have few legacy systems but rapidly multiplying services and teams; their enterprise architecture focuses on platforms, data ownership and team boundaries. Small organizations may not need a dedicated function at all, but still benefit from a capability map, a short list of principles and a simple roadmap maintained by one senior architect.

**Why it is needed.** Mandates, artifacts and governance that suit one context are a burden in another. Naming the context in the charter makes it easier to explain why the practice looks the way it does, and to change it when the context changes.

**Example.** The reference retailer’s enterprise architecture team kept one strategic view (a capability map with 64 level 2 capabilities, a one-page application landscape and a technology standards list), three segment views for Commerce, Supply Chain and Finance, and handed each funded initiative to a solutions architect with a short architecture brief. The retailer’s checkout redesign started from such a brief: it named the capabilities affected, the principles that applied and the target state for order capture.

> [!WARNING]
>
> ### Common Pitfall
>
> Starting with a complete current-state model. Teams spend a year documenting every application, interface and server before answering any question, and the model is out of date by the time it is finished. Start from the decisions on the table, model only what those decisions need, and let the repository grow with use.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the primary focus of the enterprise architecture function.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Decision support for portfolio and strategy | Investment overlaps and slow strategic change are the main problems | High executive relevance; needs access to portfolio processes and business leaders |
> | Standards and technology governance | Technology sprawl, risk and cost are the main problems | Quick, measurable cost and risk results; risk of being seen as an IT control function |
> | Transformation design for a major programme | A merger, replatforming or regulatory change dominates the agenda | Strong focus and visible impact; the practice may not survive the programme’s end |

<a id="sec-enterprise-as-system"></a>

## 1.2 The Enterprise as a System: Business, Data, Application and Technology

Enterprise architecture describes the enterprise in a small number of related domains so that a change in one can be traced to its effects on the others. The four classic domains — business, data, application and technology — are shared by the main frameworks, including the <span data-source="togaf-10-fundamental-content">TOGAF Standard</span>, and give a common vocabulary across the trilogy. This section describes each domain and the relationships that make them a system.



<a id="fig-1-2"></a>

![The four architecture domains and cross-cutting concerns](../../assets/diagrams/rendered/ch01-four-domains.png)

*Figure 1.2: The four architecture domains and cross-cutting concerns*



<a id="sec_1_2_1"></a>

### 1.2.1 Business Architecture

**Definition.** Business architecture describes the enterprise’s strategy, business model, capabilities, value streams, processes, organization and the information concepts the business uses.

**Purpose.** It is the starting point for every other domain: applications, data and technology exist to support business capabilities and value streams. A clear business architecture lets architects judge whether a technology change matters to the business, and lets business leaders see where technology constrains their plans.

**What it includes.** Motivation (drivers, goals, outcomes), covered in <a href="ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">Chapter 7</a>; the capability map, covered in <a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">Chapter 8</a>; value streams, processes and organization mapping, covered in <a href="ch09-value-streams-processes-and-organization.md#sec-value-streams-processes-organization">Chapter 9</a>. Each element has an owner on the business side; enterprise architects facilitate and maintain the models rather than own their content.

**Why it is needed.** Many enterprise architecture practices start from applications and technology because the data is easier to collect. They end up optimizing an IT estate without knowing which parts of it the business values most. Business architecture supplies that weighting.

<a id="sec_1_2_2"></a>

### 1.2.2 Data Architecture

**Definition.** Data architecture, at enterprise level, describes the information concepts the enterprise relies on, how they are grouped into data domains, who owns them, where authoritative data is kept and how it is governed.

**Purpose.** Information is the main thing that crosses boundaries between capabilities, applications and organizations. Describing it explicitly makes integration, analytics, privacy and regulatory reporting manageable at enterprise scale.

**What it includes.** An enterprise information model, data domains and owners, master and reference data strategy, data governance roles, privacy and data ethics governance, and the portfolio of analytics and data platforms; these are the subject of <a href="ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">Chapter 10</a>. The design of data inside one solution is described in the *Solutions Architecture Handbook* ([Solutions Architecture Handbook, Chapter 9](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch09-data-architecture.md)).

**Why it is needed.** Data problems are rarely caused by one bad system; they arise between systems that each hold a different version of the customer, the product or the order. Only an enterprise view can assign ownership and decide which version is authoritative.

<a id="sec_1_2_3"></a>

### 1.2.3 Application Architecture

**Definition.** Application architecture, at enterprise level, describes the portfolio of applications, their relationships to capabilities and data, and the integration landscape that connects them.

**Purpose.** It shows how well the application estate supports the business, where it duplicates or leaves gaps, and how expensive and risky it is to change. It is the domain where most cost and most technical debt sit.

**What it includes.** The application inventory and its fit assessments, rationalization decisions and lifecycle (<a href="ch11-application-portfolio-management.md#sec-application-portfolio-management">Chapter 11</a>); the integration and API strategy (<a href="ch12-enterprise-integration-and-api-strategy.md#sec-enterprise-integration-api">Chapter 12</a>). The internal structure of one application is software architecture; the design of a solution that spans several applications is solutions architecture. Enterprise application architecture stays at the level of the portfolio and the landscape.

**Why it is needed.** Enterprises accumulate applications faster than they retire them. Without a portfolio view, each new requirement is met with a new system or a new customization, and the landscape grows in cost and complexity until change slows to a crawl.

<a id="sec_1_2_4"></a>

### 1.2.4 Technology Architecture and Cross-Cutting Concerns

**Definition.** Technology architecture describes the platforms, infrastructure, hosting and network services and the technology standards on which applications run. Cross-cutting concerns are properties that span all domains: security, risk, resilience, sustainability and governance.

**Purpose.** Technology choices are long-lived and shared, so their cost and risk are enterprise concerns. Cross-cutting concerns cannot be handled in one domain: a security control or a resilience requirement has business, data, application and technology aspects.

**What it includes.** The technology reference model, standards, lifecycle and hosting portfolio (<a href="ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards">Chapter 13</a>); cloud and platform strategy (<a href="ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy">Chapter 14</a>); enterprise security architecture and risk (<a href="ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">Chapter 15</a>); sustainability (<a href="ch23-sustainable-and-responsible-enterprise-architecture.md#sec-sustainable-responsible-ea">Chapter 23</a>). <a href="#fig-1-2">Figure 1.2</a> shows the four domains as layers connected by “information needs”, “data served by” and “runs on” relationships, with the cross-cutting concerns applying to all of them.

**Why it is needed.** Treating technology as a purely operational matter leads to sprawl: dozens of databases, integration tools and hosting models, each chosen locally. Treating cross-cutting concerns in one domain only leads to controls that exist on paper in the technology layer but are bypassed in business processes.

**Example.** When the reference retailer faced new <span data-source="eu-directive-2022-2555">NIS2</span> continuity duties (Article 21), the enterprise architecture team traced the requirement through all four domains: the business architecture identified the important business services (taking orders, fulfilling orders, taking payments); the data architecture identified the information each needed; the application view identified 23 applications supporting those services; and the technology view showed that seven of them ran in a single data centre. That trace turned a vague regulation into a scoped resilience programme, described in <a href="ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">Chapter 15</a>.

> [!WARNING]
>
> ### Common Pitfall
>
> Treating the four domains as four separate teams with four separate repositories. Each domain becomes internally consistent and the relationships between them — which are the reason to have enterprise architecture at all — are not maintained. Keep one metamodel and one repository (<a href="ch05-modelling-and-architecture-repository.md#sec-modelling-repository">Chapter 5</a>) and assign owners to relationships as well as to elements.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where to start modelling the domains.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Business first | Strategy and investment decisions are the main use | Strong business relevance; slower to show cost savings |
> | Applications first | Cost and complexity of the estate are the main problems | Quick inventory and rationalization results; weighting by business value comes later |
> | Driven by one decision across all domains | A specific programme or regulation needs answers now | Fast, relevant and traceable; coverage grows unevenly |

<a id="sec-value-of-ea"></a>

## 1.3 Value and Outcomes of Enterprise Architecture

Enterprise architecture is often asked to justify itself, and often answers with activity measures — models produced, reviews held. Executives are interested in outcomes: lower cost, faster change, lower risk and better execution of strategy. This section explains how enterprise architecture creates value, which outcomes are realistic and how to make them visible.



<a id="fig-1-3"></a>

![How enterprise architecture creates value](../../assets/diagrams/rendered/ch01-value-logic.png)

*Figure 1.3: How enterprise architecture creates value*



<a id="sec_1_3_1"></a>

### 1.3.1 The Value Logic

**Definition.** The value logic is the chain by which enterprise architecture activities lead to business outcomes: activities produce outputs, outputs inform decisions, and decisions lead to outcomes.

**Purpose.** Making the chain explicit shows where value is created — in decisions, not in outputs — and where it can be lost: outputs that inform no decision, or decisions that are not followed through.

**What it includes.** <a href="#fig-1-3">Figure 1.3</a> shows the chain. Activities such as modelling, analysis, facilitation and review produce outputs such as maps, principles, roadmaps and decision records. Those outputs inform investment, sourcing, design and retirement decisions. Better decisions lead to outcomes: lower cost of the estate, faster delivery of change, lower operational and compliance risk, and growth from strategy executed as planned. Because outcomes depend on many factors, enterprise architecture is one contributor among several, and claims of value should be modest and specific.

**Why it is needed.** Functions that cannot explain their value logic are cut when budgets tighten. Functions that can explain it can also see which of their activities create no value and stop them.

<a id="sec_1_3_2"></a>

### 1.3.2 Typical Outcomes

**Definition.** Typical outcomes are the categories of business result that enterprise architecture has been shown to influence: efficiency, agility, risk reduction, and alignment between strategy and execution.

**Purpose.** Naming outcomes in advance lets the function agree with executives which ones matter most, and design its work and measures around them.

**What it includes.** Efficiency: fewer duplicated applications and platforms, lower cost of integration, reuse of shared capabilities. Agility: shorter lead time for business change because the landscape is understood and dependencies are known. Risk reduction: fewer unsupported technologies, fewer single points of failure, clearer data ownership for privacy and regulatory obligations. Alignment: investment concentrated on the capabilities the strategy depends on, and fewer initiatives that conflict or overlap. Ross, Weill and Robertson describe this as building a “foundation for execution”: a set of standardized and integrated processes and systems that the enterprise can rely on as it pursues new opportunities.

**Why it is needed.** Each outcome requires different work. A function focused on efficiency prioritizes application rationalization and standards; one focused on agility prioritizes integration, platforms and roadmaps. Choosing explicitly avoids spreading a small team across all four.

<a id="sec_1_3_3"></a>

### 1.3.3 Making Value Visible

**Definition.** Making value visible means recording the decisions enterprise architecture informed and the results that followed, in terms executives recognize.

**Purpose.** Value that is not recorded is forgotten, and the function is then judged by its visible outputs and its occasional delays. A simple record of informed decisions and their results is the most persuasive evidence a function can have.

**What it includes.** A decision log that records, for each significant decision, the enterprise architecture input and the outcome expected; periodic follow-up of a sample of decisions; a small set of indicators linked to the agreed outcomes, such as the number of applications retired, the share of investment mapped to target capabilities or the number of unsupported technologies in production. Measures are discussed in depth in <a href="ch21-measuring-enterprise-architecture.md#sec-measuring-ea">Chapter 21</a>.

**Why it is needed.** Many of enterprise architecture’s best results are avoided costs and risks — the duplicate platform not bought, the integration not rebuilt — which leave no trace unless they are recorded at the time.

<a id="sec_1_3_4"></a>

### 1.3.4 Costs and Failure Modes

**Definition.** The costs of enterprise architecture are the staff, tools and time it consumes, including the time others spend in its reviews and workshops. Its failure modes are the recurring ways in which the practice consumes those costs without improving decisions.

**Purpose.** An honest account of costs and failure modes keeps the function lean and lets executives weigh it against its outcomes. It also gives the team a checklist of symptoms to watch for in its own work.

**What it includes.** Typical failure modes: the ivory tower, where architects produce target states that no programme follows; the documentation trap, where the repository grows while its use does not; the bottleneck, where every decision waits for an architecture review; the IT-only practice, which optimizes the estate without reference to business value; and the programme appendage, which serves one large initiative and disappears with it. Each has visible symptoms: target states not referenced in business cases, models nobody opens, review queues measured in weeks, no business owners in architecture forums, no work outside one programme. The cost side includes the hidden cost of others’ time: a review board of ten people meeting weekly is a significant expense that must be justified by the decisions it improves.

**Why it is needed.** Most enterprise architecture functions that are disbanded fail in one of these known ways. Watching for the symptoms early is cheaper than rebuilding trust after the function has been cut.

**Example.** In its first year, the reference retailer’s enterprise architecture team recorded 41 decisions it had informed. Three illustrated its value to the board: the merger of two proposals for the same order orchestration increment, which avoided an estimated duplicate spend; the decision to retire the call-centre order tool once a shared order capture service existed; and the choice of one integration platform for the acquired company’s systems instead of a second one. Each record named the decision owner, the architectural input and the expected outcome.

> [!WARNING]
>
> ### Common Pitfall
>
> Reporting activity as value. A dashboard of reviews completed, models updated and principles published shows that the function is busy, not that it is useful. Report the decisions informed and their outcomes, and keep activity measures for internal management only.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to demonstrate enterprise architecture value.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Decision log with follow-up | Credibility with executives is the priority | Concrete evidence; needs discipline to record decisions as they happen |
> | Outcome indicators | Agreed outcomes are measurable and data exists | Trend visibility; attribution to EA is partial and must be stated honestly |
> | Case studies of selected initiatives | The function is new or the data is poor | Persuasive stories; selective and hard to generalize |

<a id="sec-ea-sa-swa"></a>

## 1.4 Enterprise, Solutions and Software Architecture

This book is the third of a trilogy. The *Solutions Architecture Handbook* covers the design of one solution across several systems and teams; the *Software Architecture Handbook* covers the internal structure of one system. Enterprise architecture provides the context both of them assume. This section explains how the three disciplines divide the work and how they exchange information.



<a id="fig-1-4"></a>

![Enterprise, solutions and software architecture in the trilogy](../../assets/diagrams/rendered/ch01-trilogy.png)

*Figure 1.4: Enterprise, solutions and software architecture in the trilogy*



<a id="sec_1_4_1"></a>

### 1.4.1 Scope, Horizon and Unit of Analysis

**Definition.** The three disciplines differ in scope (whole organization, one solution, one system), horizon (several years, typically three to five; months to two years; releases) and unit of analysis (capability and portfolio, solution and interface, module and component).

**Purpose.** These differences explain why each discipline uses different artifacts and different decision forums, and why one person can play several roles in a small organization without the roles merging.

**What it includes.** Enterprise architecture works with capability maps, portfolios, principles, standards and roadmaps. Solutions architecture works with requirements, quality attribute scenarios, high-level designs, interface agreements and decision records for one solution. Software architecture works with styles, modules, domain models, code structure and tests for one system. <a href="#fig-1-4">Figure 1.4</a> shows the three levels with what flows down and what flows back up.

The three levels differ less in technique than in scope, horizon and the decisions they own, as the table summarizes.

<a id="tbl-1-1"></a>



Table 1.1: The three levels of architecture compared

| Level | Unit of analysis | Typical horizon | Main artifacts | Decisions it owns |
|:---|:---|:---|:---|:---|
| Enterprise architecture | The enterprise or a large segment | Several years (typically three to five) | Capability maps, portfolios, principles, standards, roadmaps | Targets, standards, investment priorities |
| Solutions architecture | One solution or initiative | Months to two years (the life of the initiative) | Requirements, quality attribute scenarios, high-level designs, interface agreements | Solution design and its alignment with enterprise standards |
| Software architecture | One system | Releases of the system | Styles, modules, domain models, code structure, tests | Internal structure of the system |



**Why it is needed.** When the scopes are confused, enterprise architects review interface details they cannot judge, and solutions architects make enterprise-wide technology choices for the sake of one project. Each mistake produces either delay or inconsistency.

<a id="sec_1_4_2"></a>

### 1.4.2 What Flows Between the Levels

**Definition.** The interfaces between the disciplines are the artifacts and decisions each level provides to the next and receives back.

**Purpose.** Explicit interfaces let each level work independently most of the time and interact at known points, much like well-designed software components.

**What it includes.** Enterprise to solution: principles, standards, the target state of the affected capabilities and domains, the roadmap position of the initiative, and known constraints such as systems being retired. Solution to enterprise: exceptions requested, lessons learned, reusable components and updates to the current state. Solution to software: quality attributes, interfaces and constraints. Software to solution: feasibility, cost and the technical debt that design choices create. The *Solutions Architecture Handbook* records the solution side of this exchange in its RACI for architecture activities, where the enterprise architect is accountable for alignment with enterprise standards and roadmap ([Solutions Architecture Handbook, The Solutions Architect Role](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/front-matter/solutions-architect-role.md)).

**Why it is needed.** Without defined interfaces, enterprise input arrives late, typically at a review gate when the design is finished, and it becomes a source of rework instead of guidance. With them, a solutions architect starts from the enterprise context and raises exceptions early.

<a id="sec_1_4_3"></a>

### 1.4.3 Shared Topics, Different Perspectives

**Definition.** Shared topics are subjects all three books treat — data, integration, security, governance, evolution, organization, AI — each from its own perspective.

**Purpose.** Knowing the perspective of each book prevents duplication and tells the reader where to look for depth.

**What it includes.** Integration is an example. At enterprise level it is a question of strategy and landscape: which integration styles and platforms the enterprise standardizes on, how APIs are managed as products and how partner ecosystems connect (<a href="ch12-enterprise-integration-and-api-strategy.md#sec-enterprise-integration-api">Chapter 12</a>). At solution level it is the design of contracts, reliable delivery and consistency between the systems of one solution ([Solutions Architecture Handbook, Chapter 10](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch10-integration-architecture.md)). At software level it is the design of an API and of message handling inside one system ([Software Architecture Handbook, Chapter 12](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch12-api-design.md)). Throughout this book, each shared topic is explained first from the enterprise perspective and then linked to the sibling book that treats it in depth.

**Why it is needed.** Readers who move between roles need to know which questions belong to which level. Treating each topic at its own level also keeps each book of a manageable size.

<a id="sec_1_4_4"></a>

### 1.4.4 Roles in Practice

**Definition.** Roles are the responsibilities attached to each discipline, which in practice may be held by dedicated people, shared by one person or distributed across teams.

**Purpose.** The trilogy describes roles, not job titles. Small organizations may have one architect who plays all three; large ones may have chief, domain, solutions and software architects. In both cases the responsibilities must be covered.

**What it includes.** An enterprise architect (often organized as chief architect plus domain architects) owns the enterprise-wide description, principles and roadmap; a solutions architect owns the design of one solution and its alignment; a software architect or tech lead owns the internal structure of one system. Specialists in data, security, integration, cloud or platform architecture may work at enterprise or solution level. The enterprise architect role is described in detail in the front matter of this book.

**Why it is needed.** When one person holds several roles, the roles still need distinct moments: the enterprise question (“should we standardize?”) is decided differently from the solution question (“what does this project need?”), even when the same person answers both.

**Example.** In the reference retailer, the checkout sits in the Order Management capability. The *Solutions Architecture Handbook* designs a comparable checkout for another retailer. The enterprise architecture brief for its redesign stated three inputs: the principle “one order capture service across channels”, the standard event backbone for order events, and the planned retirement of the ERP’s order module within three years. The solutions architect requested one exception — keeping a direct ERP interface for invoicing until the ERP’s finance module was replaced — which the architecture board approved with an expiry date.

> [!WARNING]
>
> ### Common Pitfall
>
> Using enterprise architecture review as the main channel of influence on solutions. When enterprise input arrives only at a review gate, it is perceived as an obstacle and solutions are designed to pass the gate rather than to fit the target state. Provide a short brief at the start of each significant initiative and use the review to confirm, not to discover.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how enterprise architects engage with solutions.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Brief at start plus light review | Most initiatives are medium-sized and teams are experienced | Early alignment at low cost; relies on solutions architects to raise issues |
> | Embedded domain architect in major programmes | A few large programmes shape the target state | Strong alignment where it matters; capacity limits coverage elsewhere |
> | Formal gate reviews only | Regulated environments with mandatory assurance | Traceable compliance; late feedback and risk of rework |

<a id="sec-ea-schools"></a>

## 1.5 Schools and Approaches to Enterprise Architecture

Enterprise architecture has several traditions, and practitioners often disagree because they belong to different ones without saying so. Knowing the main schools and approaches helps a function choose its style deliberately and explain it to others. This section describes the schools of thought on scope, the contrast between plan-driven and decision-driven practice, and how practice has evolved.



<a id="fig-1-5"></a>

![Three schools of thought on the scope of enterprise architecture](../../assets/diagrams/rendered/ch01-schools.png)

*Figure 1.5: Three schools of thought on the scope of enterprise architecture*



<a id="sec_1_5_1"></a>

### 1.5.1 Schools of Thought on Scope

**Definition.** Lapalme distinguishes three schools of thought on enterprise architecture by scope and purpose: enterprise IT architecting, enterprise integrating and enterprise ecological adaptation.

**Purpose.** The schools explain why one organization’s enterprise architects focus on IT portfolios while another’s work on business design and a third’s on how the enterprise adapts to its market. None is wrong; each fits a different mandate.

**What it includes.** Enterprise IT architecting aims to align IT with the business and to plan the IT estate; its artifacts are application and technology portfolios and roadmaps. Enterprise integrating aims at the coherence of the whole enterprise, business and IT together; its artifacts include capability maps, value streams and operating model designs. Enterprise ecological adaptation sees the enterprise as a system evolving together with its environment; it focuses on strategy, innovation and organizational learning. <a href="#fig-1-5">Figure 1.5</a> shows the three as successive widenings of scope. This book takes the enterprise integrating view as its centre, with IT architecting as a necessary core and ecological adaptation as context for strategy and transformation.

**Why it is needed.** A function that does not know its school promises one thing and delivers another. Naming the school sets expectations with executives and determines the skills the team needs.

<a id="sec_1_5_2"></a>

### 1.5.2 Plan-Driven and Decision-Driven Practice

**Definition.** Plan-driven practice develops comprehensive current and target architectures and then manages change against them. Decision-driven practice produces architecture artifacts as needed to support specific decisions and keeps a smaller set of long-lived models up to date.

**Purpose.** The contrast reflects a long debate in the discipline. Early frameworks emphasized comprehensive planning; studies of real practice, such as Kotusev’s, find that successful functions rely on a limited set of artifacts closely tied to decision processes.

**What it includes.** Plan-driven practice offers completeness and a clear target, at the cost of effort and staleness. Decision-driven practice offers relevance and speed, at the risk of inconsistency between decisions. Most mature functions combine them: a small number of enterprise-wide models maintained continuously (capability map, principles, standards, landscape), and detailed architectures produced for specific initiatives and decisions. The tailoring of frameworks to support this balance is covered in <a href="ch03-enterprise-architecture-frameworks.md#sec-enterprise-architecture-frameworks">Chapter 3</a>.

**Why it is needed.** Choosing the balance explicitly determines how the team spends its time. Without a choice, functions drift towards documentation because it is the easiest work to plan.

<a id="sec_1_5_3"></a>

### 1.5.3 The Evolution of the Discipline

**Definition.** The evolution of the discipline is the sequence of ideas that shaped current practice: information systems planning, framework-based enterprise architecture, business-driven enterprise architecture and agile or continuous enterprise architecture.

**Purpose.** Understanding the history explains the vocabulary practitioners still use and why some practices persist after their original reason has gone.

**What it includes.** Zachman’s 1987 framework for information systems architecture introduced the idea of classifying architecture descriptions by perspective and question. Government frameworks and the <span data-source="togaf-10-fundamental-content">TOGAF Standard</span> added methods, content models and governance. Business architecture approaches moved the centre of gravity from systems to capabilities and value streams. Agile, product and platform operating models pushed enterprise architecture towards continuous, collaborative and federated practice, described in <a href="ch02-enterprise-architecture-practice.md#sec-enterprise-architecture-practice">Chapter 2</a>. The frameworks themselves are compared in <a href="ch03-enterprise-architecture-frameworks.md#sec-enterprise-architecture-frameworks">Chapter 3</a>.

**Why it is needed.** Practices inherited from earlier eras — annual target architecture documents, heavy review boards — remain common. Knowing why they arose helps a function keep what still serves a purpose and drop the rest.

<a id="sec_1_5_4"></a>

### 1.5.4 Choosing an Approach for the Enterprise

**Definition.** Choosing an approach means deciding, for a particular enterprise, the scope (school), the balance of planning and decision support, the main framework references and the operating model of the function.

**Purpose.** The right approach depends on the enterprise’s size, regulation, operating model and maturity. A deliberate choice, recorded in the function’s charter, avoids importing a style from a different context.

**What it includes.** Inputs: the problems executives want solved, the degree of standardization and integration the operating model requires (<a href="ch20-operating-model-and-organization-design.md#sec-operating-model-organization">Chapter 20</a>), regulatory obligations, the current maturity of portfolio and governance processes, and the skills available. Outputs: a short statement of approach that names the scope, the core models to maintain, the decision processes to support, the framework references and the measures of success. Revisit it every two to three years or after a major change such as an acquisition.

**Why it is needed.** Enterprise architecture approaches copied from another organization or from a framework’s full scope tend to be too heavy for the context and are abandoned. A tailored approach fits what the enterprise can sustain.

**Example.** The reference retailer chose an enterprise integrating scope, because its main problem was the fragmentation of business capabilities across channels, not only IT cost. It chose a decision-driven practice with four continuously maintained models — capability map, application landscape, information model and technology standards — and used the <span data-source="togaf-10-fundamental-content">TOGAF Standard</span> as its main reference, tailored as described in <a href="ch03-enterprise-architecture-frameworks.md#sec-enterprise-architecture-frameworks">Chapter 3</a>. It measured success by the share of investment mapped to target capabilities and by the number of applications retired.

> [!WARNING]
>
> ### Common Pitfall
>
> Adopting a framework in full as the approach. The function spends its first year producing every artifact the framework describes, regardless of whether anyone needs them, and loses executive support before it has informed a single decision. Treat frameworks as sources of practice to tailor, and start from the decisions the enterprise needs to make.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the balance between planning and decision support.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Plan-driven with comprehensive target state | Stable environment, major long-term programme, strong central governance | Clear direction; high effort and risk of staleness |
> | Decision-driven with core models | Fast-changing environment, federated organization | Relevance and speed; needs discipline to keep core models consistent |
> | Hybrid with periodic target-state refresh | Most large enterprises | Balanced effort; requires explicit rules for which models are maintained continuously |

<a id="sec-foundations-worked-example"></a>

## 1.6 Worked Example — Framing Enterprise Architecture for the Reference Retailer

*In practice:* The reference retailer — a mid-size omnichannel retailer that sells through stores, its web storefront, third-party marketplaces and its own marketplace for partner sellers — appointed a chief architect when its board approved a three-year strategy: double online sales, unify the customer experience across channels and reduce IT cost per order. The previous architecture team had been a group of technology specialists who maintained a standards list and reviewed projects at a late gate.

**Context and constraints.** The enterprise ran about 150 applications, including an on-premises ERP that was the system of record for inventory and invoices, an e-commerce platform, a store system, a SaaS CRM and a data warehouse. A regional competitor with its own ERP was being acquired, and NIS2 continuity duties (Article 21) would apply within two years. The chief architect had a team of five and a mandate from the CIO and the chief operating officer.

**Step 1 — Questions first.** In interviews with eight executives, the chief architect collected the questions they could not answer: where would online growth need investment; which of the 150 applications could be retired; what the acquisition would mean for systems and data; and which business services NIS2 continuity duties made most critical. These four questions became the function’s first-year agenda.

**Step 2 — Scope and approach.** The team chose an enterprise integrating scope and a decision-driven practice (<a href="#sec-ea-schools">Section 1.5</a>), with four core models maintained continuously. It wrote a two-page charter that stated what the function owned (the core models, principles, standards and roadmap), what it informed (portfolio, sourcing and design decisions) and what it did not own (strategy, budgets, solution designs).

**Step 3 — First models.** Within three months the team produced the capability map of <a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">Chapter 8</a>, a one-page application landscape at domain level and a first list of technology standards. It did not model servers, interfaces or processes in detail; those would be added when a decision needed them.

**Step 4 — Interfaces with the other levels.** For each funded initiative, the team issued a one-page architecture brief to the solutions architect, as described in <a href="#sec-ea-sa-swa">Section 1.4</a>. The checkout redesign received the first brief. Late gate reviews were replaced by a light review that confirmed the initiative’s alignment with its brief.

**Step 5 — Value record.** The team started a decision log from day one. After twelve months it held 41 decisions, including the merger of two overlapping proposals, the retirement of the call-centre order tool and the choice of a single integration platform for the acquired company.

**Alternatives considered.** The CIO initially proposed a plan-driven programme to produce a complete current-state model of all applications, interfaces and infrastructure before any target architecture. The team estimated nine months for that work and showed that none of the four executive questions required it. The proposal was replaced by the decision-driven approach, with a commitment to deepen the models domain by domain.

**Failure scenario.** In the fourth month, a business unit bought a SaaS order management tool for its marketplace business without consulting the architecture team. It became a fifth order capture application beside the four already identified (the checkout, the store point-of-sale, a marketplace connector and a call-centre tool; <a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">Chapter 8</a>). The team did not block the purchase after the fact; it recorded the decision, made the case for a principle on shared order capture, and secured a rule in the portfolio process that any application purchase above a threshold required an architecture brief. The marketplace tool was later included in the order capture consolidation.

**Outcome.** By the end of the first year, the board could see the capabilities that online growth depended on, the application rationalization opportunities and the first transition steps of the roadmap. The retailer’s facts established here — 150 applications, the ERP as system of record, the acquisition and the NIS2 continuity duties — are used throughout the book.

<a id="tbl-1-2"></a>



Table 1.2: Reference retailer facts established in Chapter 1

| Fact | Value |
|:---|:---|
| Strategy horizon | 3 years |
| Strategic goals | Double online sales; unify customer experience across channels; reduce IT cost per order |
| Applications in the estate | About 150 |
| Core models maintained continuously | 4 |
| Decisions recorded in the first year | 41 |
| Applications supporting important business services | 23 |



> [!NOTE]
>
> ### Review Checklist — Enterprise Architecture Foundations
>
> - The function has a written definition of enterprise architecture and the questions it answers.
> - The charter states what the function owns, what it informs and what it does not own.
> - Levels of detail and partitions are defined, with a rule for consistency between levels.
> - All four domains are covered, and relationships between them are maintained in one repository.
> - Cross-cutting concerns such as security, resilience and sustainability are traced across domains.
> - The value logic from activities to outcomes is explicit, and the targeted outcomes are agreed with executives.
> - A decision log records the decisions enterprise architecture informed and their expected outcomes.
> - The interfaces with solutions and software architecture are defined, including briefs and exceptions.
> - Shared topics are handled at enterprise level, with links to the sibling books for depth.
> - The school of thought and the balance between planning and decision support are chosen and recorded.
> - The approach is revisited after major changes such as acquisitions or new regulation.

<a id="sec_1_7"></a>

## 1.7 Chapter Review

<a id="sec_1_7_1"></a>

### 1.7.1 Key Takeaways

- Enterprise architecture is easy to define too broadly or too narrowly; a precise definition lets the function choose its work and tells others when to involve it.
- The enterprise is described in four related domains (business, data, application and technology), so that a change in one can be traced to its effects on the others.
- Executives judge enterprise architecture by outcomes such as lower cost, faster change, lower risk and better execution, not by models produced or reviews held.
- Enterprise, solutions and software architecture work at different levels and hand work to each other, for example through a one-page architecture brief.
- The schools of enterprise architecture differ in scope and style; choose the balance between planning and decision support deliberately.

<a id="sec_1_7_2"></a>

### 1.7.2 Review Questions

1.  What should the primary focus of an enterprise architecture function be, and what does each option leave out (<a href="#sec-what-ea-is">Section 1.1</a>)?
2.  Why describe the enterprise in four domains, and where should modelling start (<a href="#sec-enterprise-as-system">Section 1.2</a>)?
3.  How can enterprise architecture demonstrate value with outcomes rather than activity measures (<a href="#sec-value-of-ea">Section 1.3</a>)?
4.  How do enterprise architects engage with solutions, and what does the architecture brief carry from one level to the next (<a href="#sec-ea-sa-swa">Section 1.4</a>)?
5.  In the reference retailer example, why did the team reject a complete current-state model before any target, and what did it start with instead (<a href="#sec-foundations-worked-example">Section 1.6</a>)?

<a id="sec_1_8"></a>

## 1.8 Further Reading

<!-- library:further-reading ch01 -->

- The Open Group. *The TOGAF Standard, 10th Edition: Fundamental Content*. The Open Group, 2025. The definition of enterprise architecture, the architecture domains and the Architecture Development Method.
- Ross, J. W., Weill, P. and Robertson, D. C. *Enterprise Architecture as Strategy*. Harvard Business School Press, 2006. Operating models and the foundation for execution.
- Kotusev, S. *The Practice of Enterprise Architecture: A Modern Approach to Business and IT Alignment*. SK Publishing, 2nd edition, 2021. An evidence-based account of how enterprise architecture is practised in real organizations.
- Lapalme, J. “Three Schools of Thought on Enterprise Architecture.” *IT Professional* 14(6), 2012, pp. 37–43. The IT architecting, integrating and ecological adaptation schools.
- Zachman, J. A. “A Framework for Information Systems Architecture.” *IBM Systems Journal* 26(3), 1987, pp. 276–292. The origin of classification frameworks for architecture descriptions.
- Hohpe, G. *The Software Architect Elevator*. O’Reilly Media, 2020. The architect’s role in connecting the executive suite with the engine room.
- Bass, L., Clements, P. and Kazman, R. *Software Architecture in Practice*, 4th ed. Addison-Wesley,
  2021. Architecture and business goals, as seen from the system level.

<!-- /library -->

- *Solutions Architecture Handbook*, [Chapter 8](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch08-architecture-frameworks-methods-and-standards.md): architecture frameworks, methods and standards from the solution perspective.
- Section 1.2 in the data trilogy: *Data Architecture Handbook*, [Section 1.1, What Data Architecture Decides](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch01-data-architecture-foundations.md#sec-what-data-architecture-decides); *Data Governance Handbook*, [Section 1.3, Governance, Management and Architecture](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch01-data-governance-foundations.md#sec-governance-management-architecture).

---

← [The Enterprise Architect Role](../front-matter/enterprise-architect-role.md) · [Contents](../../README.md) · [2. The Enterprise Architecture Practice](ch02-enterprise-architecture-practice.md) →
