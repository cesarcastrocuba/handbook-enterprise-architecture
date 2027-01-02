← [1. Enterprise Architecture Foundations](ch01-enterprise-architecture-foundations.md) · [Contents](../../README.md) · [3. Enterprise Architecture Frameworks](ch03-enterprise-architecture-frameworks.md) →

<a id="sec-enterprise-architecture-practice"></a>

# 2. The Enterprise Architecture Practice

An enterprise architecture practice is the function, people and routines through which an organization does enterprise architecture. Its design matters as much as its methods: a capable team with a vague mandate, the wrong operating model or no route into decision forums will produce good models that change nothing. This chapter covers the charter that sets the mandate, the operating models for organizing architects, the roles and competencies the practice needs, the services and engagement model through which it works, and how it adapts to agile and product organizations.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - An organization is creating an enterprise architecture function or reorganizing an existing one.
> - Architects are busy but executives cannot say what the function is for.
> - Delivery teams experience enterprise architecture as a gate rather than as help.
> - The enterprise is moving to product teams, platforms or a federated structure, and the old architecture practice no longer fits.

> [!TIP]
>
> ### Key Takeaway
>
> Design the practice around the decisions it must influence. Write a charter that states mandate and decision rights, choose an operating model that matches how the enterprise is organized, staff it with the competencies those decisions need, and publish a small catalogue of services with a clear way to engage. A practice that is easy to use early is consulted early; one that can only block is avoided.

<a id="sec-mandate-and-charter"></a>

## 2.1 Mandate and Charter

The charter is the founding document of an enterprise architecture practice. It records why the function exists, what it may decide, what it only advises on and how its success is judged. This section describes the purpose of a charter, its contents and how to keep the mandate real after the document is signed.



<a id="fig-2-1"></a>

![The charter and the scope of the enterprise architecture mandate](../../assets/diagrams/rendered/ch02-charter.png)

*Figure 2.1: The charter and the scope of the enterprise architecture mandate*



<a id="sec_2_1_1"></a>

### 2.1.1 Purpose of the Charter

**Definition.** An enterprise architecture charter is a short document, approved by an executive sponsor, that defines the purpose, scope, mandate, decision rights, services and measures of the enterprise architecture function.

**Purpose.** The charter converts a general expectation (“we need architecture”) into explicit commitments. It protects the function from being judged by expectations it never accepted, and it protects the rest of the organization from a function that expands its authority without agreement.

**What it includes.** <a href="#fig-2-1">Figure 2.1</a> shows the structure: an executive sponsor approves the charter, and the charter separates what the function owns (core models, principles, standards, roadmap), what it informs (portfolio, sourcing and design decisions) and what it does not own (strategy, budgets, solution designs). The <span data-source="togaf-10-fundamental-content">TOGAF Standard</span> treats the establishment of the architecture capability as the Preliminary Phase of its method; the charter is the main output of that work.

**Why it is needed.** Without a charter, every conflict about architecture becomes a conflict about authority. With one, the question is simpler: does the charter give the function this decision, and if not, who does it advise?

<a id="sec_2_1_2"></a>

### 2.1.2 Contents of a Charter

**Definition.** The contents of a charter are the sections that, together, make the mandate unambiguous: purpose, scope, principles of operation, decision rights, services, governance links, resources and measures.

**Purpose.** A complete but short charter — usually two to four pages — can be read by executives and delivery leaders alike. Each section answers a question that would otherwise be negotiated case by case.

**What it includes.** Purpose: the problems the function exists to solve, in business terms. Scope: the parts of the enterprise covered, including any exclusions such as a separately governed subsidiary. Principles of operation: for example, “decisions are made as close to the work as possible” or “architecture artifacts are produced when a decision needs them”. Decision rights: which decisions the function makes, which it recommends and which it is consulted on. Services: the catalogue described in <a href="#sec-engagement-model">Section 2.4</a>. Governance links: the forums in which architecture input is required, such as the portfolio board and the design authority (<a href="ch18-enterprise-architecture-governance.md#sec-ea-governance">Chapter 18</a>). Resources: team size, budget and tools. Measures: the outcomes the function will be judged on (<a href="ch21-measuring-enterprise-architecture.md#sec-measuring-ea">Chapter 21</a>).

**Why it is needed.** Missing sections are where conflicts appear. A charter without decision rights leads to arguments about who approves exceptions; one without measures leads to judgement by anecdote.

<a id="sec_2_1_3"></a>

### 2.1.3 Sponsorship and Positioning

**Definition.** Sponsorship is the executive backing that gives the function legitimacy. Positioning is where the function reports and which forums it sits in.

**Purpose.** The reporting line shapes the function’s perspective and reach. A function reporting deep inside IT operations will be seen as an IT standards team; one reporting to the CIO, a chief digital officer or a chief operating officer can address business and technology together.

**What it includes.** A named sponsor who has authority over both investment and technology decisions, or two co-sponsors from business and IT. A reporting line at a level where the chief architect can attend the portfolio board and executive technology forums. Seats, voting or advisory, in the forums named in the charter. A regular review with the sponsor, typically quarterly, to check that the mandate still matches what the enterprise needs.

**Why it is needed.** Enterprise architecture influences decisions owned by others. Without visible sponsorship and a seat in the right forums, its input arrives as an opinion from outside the room.

<a id="sec_2_1_4"></a>

### 2.1.4 Keeping the Mandate Real

**Definition.** Keeping the mandate real means making sure that the decision rights written in the charter are exercised and respected in practice.

**Purpose.** Many charters are approved and then quietly ignored: projects bypass reviews, exceptions are granted by project sponsors, and the function adapts by lowering its ambitions. Regular checks detect this drift.

**What it includes.** A small set of hooks in other processes: the portfolio process requires an architecture brief above a cost threshold; procurement requires architecture review for new applications; the design authority’s decisions are recorded with the architecture input. Periodic evidence that the hooks work, such as the share of funded initiatives with a brief. Escalation to the sponsor when a decision in the function’s mandate is taken elsewhere — used rarely, but used.

**Why it is needed.** A mandate that is never exercised becomes a fiction, and the function loses credibility both with those who bypass it and with those who follow the rules.

<a id="sec_2_1_5"></a>

### 2.1.5 Funding the Practice

**Definition.** Funding is the way the enterprise architecture practice is paid for: a central budget, charges to the programmes and domains it serves, or a combination.

**Purpose.** The funding model shapes behaviour. A centrally funded practice can work on enterprise-wide models that no single programme would pay for; a practice funded by programmes follows the money and neglects the enterprise view.

**What it includes.** Central funding for the core: the capability map, principles, standards, repository, roadmap and governance forums. Programme or domain funding for embedded or dedicated architects whose work serves one initiative. A transparent cost model that shows the sponsor what each part of the practice costs and which services it delivers. A rule that architects funded by a programme still follow the enterprise methods and contribute to the shared models.

**Why it is needed.** Practices funded entirely by programmes become delivery support and lose the enterprise view; practices funded entirely centrally can drift away from delivery. A mixed model keeps both the enterprise perspective and the connection to change.

**Example.** The reference retailer’s charter fitted on three pages. Its purpose named the four executive questions of <a href="ch01-enterprise-architecture-foundations.md#sec-enterprise-architecture-foundations">Chapter 1</a>. Its decision rights gave the architecture function authority over technology standards and over the content of the capability map, a recommending role on investment and sourcing, and a consulted role on solution designs. The portfolio process was changed so that any initiative above a set cost threshold, and any new application purchase, required an architecture brief. After six months, 92% of funded initiatives above the threshold had a brief; the remaining cases were raised with the sponsor.

> [!WARNING]
>
> ### Common Pitfall
>
> Writing a charter that claims every decision. A charter that makes the architecture function the approver of all technology choices looks strong on paper and fails in practice: the function becomes a bottleneck, sponsors find ways round it and the charter is abandoned. Claim few decisions, advise on many, and make the advice easy to obtain.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the strength of the enterprise architecture mandate.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Advisory only | Low architecture maturity, strong business-unit autonomy | Easy to accept; influence depends on persuasion and relationships |
> | Decision rights on standards and core models, advisory elsewhere | Most enterprises | Clear authority where consistency matters; requires good service to stay relevant |
> | Approval authority on investments and designs | Highly regulated or heavily centralized enterprises | Strong control; risk of bottlenecks and of teams designing to pass the gate |

<a id="sec-ea-operating-models"></a>

## 2.2 Operating Models of the EA Function

The operating model of the function determines where architects sit, whom they work for and how consistency is maintained. The three common models are centralized, federated and embedded; most enterprises use a combination. This section describes each model, how to choose between them and how to keep a distributed practice coherent.



<a id="fig-2-2"></a>

![Centralized, federated and embedded operating models for enterprise architecture](../../assets/diagrams/rendered/ch02-operating-models.png)

*Figure 2.2: Centralized, federated and embedded operating models for enterprise architecture*



<a id="sec_2_2_1"></a>

### 2.2.1 Centralized Practice

**Definition.** In a centralized practice, all enterprise architects belong to one central team that serves the whole enterprise, assigning architects to business units and programmes as needed.

**Purpose.** Centralization maximizes consistency and makes it easy to share knowledge, methods and tools. It suits enterprises that are standardizing and integrating heavily.

**What it includes.** One team under the chief architect, a common repository and method, and a pool of architects allocated by demand. Business units receive architecture support as a service from the centre.

**Why it is needed.** When the main problem is fragmentation — many units choosing different systems for the same capability — a central team is best placed to see and reduce it. Its weakness is distance: central architects may lack domain knowledge and may be seen as outsiders by business units.

<a id="sec_2_2_2"></a>

### 2.2.2 Federated Practice

**Definition.** In a federated practice, a small central core owns enterprise-wide models, principles, standards and methods, while domain architects work inside or alongside business domains and are responsible for architecture within them.

**Purpose.** Federation combines enterprise consistency with domain knowledge and proximity. It suits large enterprises with distinct business domains that still share platforms, data and standards.

**What it includes.** A central core with the chief architect, a small number of enterprise-wide specialists and the repository owner. Domain architects for each business domain, with a dual line: solid to the domain for priorities, dotted to the chief architect for methods and standards, or the reverse. An architecture community or council where domain architects agree shared decisions. The two-way link between core and domains is shown in <a href="#fig-2-2">Figure 2.2</a>.

**Why it is needed.** In large enterprises a central team cannot know every domain well enough, and fully independent domain teams diverge. Federation is the most common answer, but it works only if the shared models and the council are real; otherwise it degenerates into independent teams with a common title.

<a id="sec_2_2_3"></a>

### 2.2.3 Embedded Practice

**Definition.** In an embedded practice, most architectural work is done by architects or senior engineers inside product or platform teams, supported by a small enabling core that provides methods, standards and facilitation.

**Purpose.** Embedding puts architectural thinking where decisions are made every day. It suits product-oriented organizations with mature engineering practices and strong team autonomy.

**What it includes.** A small enabling core that maintains the capability map, principles and guardrails, runs communities of practice and facilitates cross-team decisions. Architects or senior engineers in teams who make most decisions locally, record them and raise cross-cutting issues. Lightweight mechanisms for consistency: shared decision records, architecture fitness functions and platform defaults. The dashed link in <a href="#fig-2-2">Figure 2.2</a> reflects that the core enables rather than directs.

**Why it is needed.** In a product organization, a central function that tries to make design decisions for teams is too slow and too far away. Embedded practice keeps the speed, provided the enterprise view is maintained by someone and cross-team decisions have a forum.

<a id="sec_2_2_4"></a>

### 2.2.4 Choosing and Evolving the Model

**Definition.** Choosing the model means matching the practice’s structure to the enterprise’s operating model, size, regulation and maturity, and planning how the model will change as those factors change.

**Purpose.** The model should mirror how the enterprise makes decisions. A centralized practice in a decentralized enterprise is ignored; an embedded practice in an enterprise without engineering maturity produces inconsistency.

**What it includes.** Inputs to the choice: the enterprise operating model, especially how much it standardizes and integrates across units (<a href="ch20-operating-model-and-organization-design.md#sec-operating-model-organization">Chapter 20</a>); the number and distinctness of business domains; regulatory demands for central assurance; engineering maturity of teams; and the size of the architecture budget. A typical path is centralized at the start, to establish core models and methods, then federated as domains mature, with embedded elements in product areas. Record the choice and the triggers for revisiting it in the charter.

**Why it is needed.** Operating models are often inherited rather than chosen. An explicit choice, with a planned evolution, prevents the practice from being reorganized by each new executive without a rationale.

**Example.** The reference retailer started with a central team of five. After the capability map and domains were stable, it moved to a federated model: a core of three (chief architect, data architect, technology and platform architect) and domain architects for Commerce, Merchandising and Supply Chain, with Finance covered by the chief architect. The Commerce domain architect sat with the commerce leadership team and was responsible for the order capture consolidation; standards and the repository remained with the core.

> [!WARNING]
>
> ### Common Pitfall
>
> Federating without shared models. Domain architects are appointed, each builds a domain view in their own tool and vocabulary, and the council meets only to exchange updates. After a year there are four architectures and no enterprise architecture. Make the shared capability map, metamodel and repository a condition of federation, and give the council real decisions to make.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the operating model of the enterprise architecture function.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Centralized | Small or highly standardized enterprise, early maturity | Strong consistency and shared methods; weaker domain knowledge and proximity |
> | Federated | Large enterprise with distinct domains and shared platforms | Balance of consistency and domain relevance; needs a strong core and a working council |
> | Embedded with enabling core | Product organization with mature engineering | Speed and proximity; enterprise view and cross-team decisions need explicit care |

<a id="sec-ea-roles-competencies"></a>

## 2.3 Roles and Competencies

An enterprise architecture practice needs a mix of roles and competencies that no single person has. This section describes the main roles, the competencies they need, and how to develop architects over time. The enterprise architect role itself, including its relationships with executives and other architects, is described in more detail in the front matter.



<a id="fig-2-3"></a>

![Typical roles in an enterprise architecture practice](../../assets/diagrams/rendered/ch02-roles.png)

*Figure 2.3: Typical roles in an enterprise architecture practice*



<a id="sec_2_3_1"></a>

### 2.3.1 Core Roles

**Definition.** Core roles are the recurring responsibilities in an enterprise architecture practice: chief architect, business architect, domain architect, data architect, technology and platform architect, and security architect.

**Purpose.** Naming the roles clarifies who owns which models and which decisions, and shows the gaps when a role is missing.

**What it includes.** The chief architect leads the practice, owns the charter and the enterprise-wide roadmap and represents architecture in executive forums. The business architect owns the methods for capabilities, value streams and organization mapping and facilitates their content with business owners. Domain architects own the architecture of one business domain across all four layers. The data architect owns the enterprise information model, data domains and data governance links. The technology and platform architect owns the technology reference model, standards and platform strategy. The security architect owns the enterprise security architecture. <a href="#fig-2-3">Figure 2.3</a> shows the relationships, including the guidance domain architects give to solutions architects on the delivery side.

The core roles divide ownership of the enterprise description between them, as the table shows.

<a id="tbl-2-1"></a>



Table 2.1: Core roles of the architecture practice

| Role | Owns | Main counterparts |
|:---|:---|:---|
| Chief architect | Charter, enterprise-wide roadmap, practice leadership | Executive forums, sponsors |
| Business architect | Methods for capabilities, value streams and organization mapping | Business owners |
| Domain architect | Architecture of one business domain across all four layers | Domain leadership, solutions architects |
| Data architect | Enterprise information model, data domains, links to data governance | Data owners, data governance bodies |
| Technology and platform architect | Technology reference model, standards, platform strategy | Platform and infrastructure teams |
| Security architect | Enterprise security architecture | Security and risk functions |



**Why it is needed.** Practices that consist only of technology architects cannot do business architecture, and practices without a technology architect lose control of standards. A deliberate set of roles covers the four domains and the cross-cutting concerns.

<a id="sec_2_3_2"></a>

### 2.3.2 Competencies

**Definition.** Competencies are the combinations of knowledge, skills and behaviours an architect needs to perform a role effectively.

**Purpose.** A competency model guides hiring, development and performance discussions, and it helps the practice see where the team as a whole is strong or weak.

**What it includes.** Business competencies: strategy, finance and investment, business models, industry knowledge. Technical competencies: breadth across applications, data, integration, infrastructure, cloud and security, with depth in at least one area. Architecture competencies: modelling, analysis of options and trade-offs, framework knowledge, roadmapping, governance. Interpersonal competencies: facilitation, negotiation, communication with executives and engineers, writing. Hohpe describes the architect as someone who “rides the elevator” between the executive floor and the engine room; the interpersonal competencies make that possible.

**Why it is needed.** The most common skill gap in enterprise architecture is not technical. Architects who cannot explain a trade-off to an executive or facilitate a workshop with business leaders produce analyses that nobody acts on.

<a id="sec_2_3_3"></a>

### 2.3.3 Developing Architects

**Definition.** Developing architects means creating the paths by which engineers, solutions architects and business analysts grow into enterprise architecture roles, and by which enterprise architects keep their skills current.

**Purpose.** Enterprise architects are scarce and expensive to hire. A practice that grows its own architects builds knowledge of the enterprise into the team and gives engineers and analysts a career path.

**What it includes.** Rotation between solutions and enterprise roles; mentoring by senior architects; participation in architecture boards as observers; structured learning in frameworks and methods, without making certification an end in itself; and time for architects to stay close to delivery, for example by spending part of their time on a programme. Clear role descriptions at each level, linked to the competency model, make progression visible.

**Why it is needed.** Practices staffed only by external hires lack enterprise knowledge, and practices whose architects have left delivery long ago lose technical credibility. Development paths address both.

<a id="sec_2_3_4"></a>

### 2.3.4 Sizing the Team

**Definition.** Sizing decides how many architects of which roles the practice needs, given the size of the enterprise, its change portfolio and the chosen operating model.

**Purpose.** Undersized practices spread themselves too thin and become reactive; oversized ones generate work to fill their time. Sizing by demand keeps the team proportionate.

**What it includes.** A demand-based estimate: the number of domains needing a domain architect, the number of significant initiatives per year needing a brief, the forums the practice must staff, and the core models it maintains. A rule of thumb sometimes used is one domain architect per major business domain and one enterprise-wide specialist per cross-cutting area, but the estimate should come from the demand, not from a ratio. Review the size annually with the sponsor.

**Why it is needed.** Without a demand-based rationale, team size is set by budget history or by the chief architect’s negotiating skill, and the charter’s commitments may be impossible to meet.

<a id="sec_2_3_5"></a>

### 2.3.5 Working with Partners and Consultants

**Definition.** Partners and consultants are external architects engaged to add capacity, bring specialist knowledge or provide an independent view, for a defined period or scope.

**Purpose.** External support can accelerate the start of a practice, fill a specialist gap such as security or data, or support a peak such as an acquisition. Used without a plan, it leaves the enterprise dependent on people who will leave with the knowledge.

**What it includes.** A clear scope for each engagement, tied to the service catalogue; deliverables stored in the enterprise repository using the enterprise metamodel, never in the consultant’s own format; pairing of each external architect with an internal one; and an exit plan that transfers ownership of every model and decision record. Independence matters for some services, such as an assessment of the practice itself or due diligence before an acquisition; for those, use advisers who are not also bidding for the delivery work that follows.

**Why it is needed.** Practices built mainly by consultants often look mature in the first year and collapse in the second, when the consultants leave and their models cannot be maintained. A transfer plan from the start prevents that.

**Example.** The reference retailer’s federated practice had eight architects after eighteen months: the chief architect; a business architect who also maintained the capability map; a data architect; a technology and platform architect; a security architect shared with the security function; and three domain architects. Two of the domain architects had been solutions architects in the same domains, which gave them credibility with delivery teams from the first week.

> [!WARNING]
>
> ### Common Pitfall
>
> Hiring only senior technologists. A team of excellent infrastructure and application architects is recruited, and the practice becomes an IT standards function that business leaders do not consult. Include business architecture and facilitation skills from the start, and assess interpersonal competencies in hiring as seriously as technical ones.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to staff the practice.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Grow from internal solutions architects and analysts | Enterprise knowledge is critical and talent exists inside | Strong context and credibility; slower to bring in new methods |
> | Hire experienced enterprise architects | The practice is new and methods must be established quickly | Fast method maturity; time needed to learn the enterprise |
> | Mixed, with external support for a defined period | Most situations | Combines both; requires a plan to transfer knowledge to permanent staff |

<a id="sec-engagement-model"></a>

## 2.4 Engagement Model and Architecture Services

An engagement model defines how the rest of the organization obtains help from enterprise architecture and when the practice is involved by default. A catalogue of services makes that help visible and predictable. This section describes the service catalogue, the engagement flow, intake and prioritization, and how to measure the experience of the practice’s users.



<a id="fig-2-4"></a>

![Engagement flow from demand to repository update](../../assets/diagrams/rendered/ch02-engagement.png)

*Figure 2.4: Engagement flow from demand to repository update*



<a id="sec_2_4_1"></a>

### 2.4.1 Service Catalogue

**Definition.** A service catalogue lists the services the enterprise architecture practice offers, with their purpose, typical outputs, who can request them and the expected lead time.

**Purpose.** A catalogue turns the practice from a group of experts into a function that others can use without knowing whom to ask. It also limits the practice to services it can deliver well.

**What it includes.** Typical services: architecture briefs for initiatives; options analysis for significant decisions; capability and application assessments; target-state and roadmap development for a domain; technology standard requests and evaluations; exception and dispensation handling; architecture review for alignment; due diligence for acquisitions; and coaching for solutions architects. Each service lists its trigger, output, lead time and owner role.

**Why it is needed.** Without a catalogue, every request is a special case, priorities are set by whoever asks most loudly and the practice cannot show what it delivers.

<a id="sec_2_4_2"></a>

### 2.4.2 The Engagement Flow

**Definition.** The engagement flow is the standard path an initiative follows through enterprise architecture, from first idea to update of the enterprise models.

**Purpose.** A predictable flow lets programme managers plan architecture work, and lets the practice engage early, when its input is cheapest to apply.

**What it includes.** <a href="#fig-2-4">Figure 2.4</a> shows a typical flow. A new idea or demand is triaged; significant initiatives receive an architecture brief naming the capabilities affected, applicable principles, the target state and constraints; the solutions architect designs within the brief; a light alignment review confirms the result or records exceptions; and the repository and roadmap are updated with the change, ready for the next initiative. Smaller changes follow a shortened path, often self-service against published standards.

**Why it is needed.** When enterprise architecture is involved only at a late review, its findings cause rework and resentment. Early briefs and light reviews reverse that pattern: most alignment happens before design starts.

<a id="sec_2_4_3"></a>

### 2.4.3 Intake and Prioritization

**Definition.** Intake is how requests reach the practice; prioritization is how the practice decides which requests to serve first with its limited capacity.

**Purpose.** Demand for architecture usually exceeds capacity. Transparent prioritization prevents the practice from being captured by one programme or one executive.

**What it includes.** A single intake channel, such as a request form linked to the portfolio process. Prioritization criteria agreed with the sponsor: strategic importance of the capabilities affected, cost and risk of the initiative, and reversibility of the decisions involved. A visible queue with expected start dates. Explicit decisions to decline or defer low-priority requests, with a pointer to self-service material such as standards and patterns.

**Why it is needed.** Practices that try to serve every request equally end up serving the most persistent requesters. Agreed criteria let the practice say no with a reason.

<a id="sec_2_4_4"></a>

### 2.4.4 Measuring the Experience of the Practice

**Definition.** Measuring the experience means collecting feedback from those who use enterprise architecture services — programme managers, solutions architects, business owners — about usefulness, timeliness and clarity.

**Purpose.** Outcome measures (<a href="ch21-measuring-enterprise-architecture.md#sec-measuring-ea">Chapter 21</a>) show whether enterprise architecture improves decisions; experience measures show whether people find it easy to work with. Both are needed, because a practice that is hard to use is bypassed before its outcomes can show.

**What it includes.** A short survey after each brief or review; lead times for each service compared with the catalogue; a periodic qualitative review with key stakeholders. Results are published to the team and the sponsor, and the catalogue and flow are adjusted.

**Why it is needed.** Architects tend to measure the quality of their outputs; users judge the experience. Measuring both closes that gap.

**Example.** The reference retailer published a catalogue of nine services. Architecture briefs had a target lead time of ten working days; the first quarter’s average was seventeen, mostly because briefs were written from scratch. The team introduced a brief template that pre-filled capabilities and principles from the repository, and the average fell to eight days. Survey scores from solutions architects rose from 3.1 to 4.2 out of 5 over the same period.

> [!WARNING]
>
> ### Common Pitfall
>
> Defining the engagement model as a list of mandatory gates. Every initiative must pass three architecture reviews regardless of size, and the practice spends its time reviewing small changes while large ones negotiate exceptions. Make the flow proportional to significance, and invest in early briefs rather than late gates.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the default engagement point for initiatives.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Early brief for significant initiatives | Initiatives vary in size and teams are reasonably experienced | Alignment before design; requires capacity to write briefs quickly |
> | Embedded architect for the duration | A few large programmes dominate change | Continuous alignment; limited coverage elsewhere |
> | Review gate only | Mandatory assurance in regulated contexts | Traceable compliance; late findings and rework |

<a id="sec-ea-agile-product"></a>

## 2.5 Enterprise Architecture in Agile and Product Organizations

Agile delivery, product teams and platform operating models change how decisions are made: more decisions are taken by autonomous teams, more often, with less up-front design. Enterprise architecture remains necessary — someone must maintain the enterprise view and the shared guardrails — but it works through different mechanisms. This section describes those mechanisms.



<a id="fig-2-5"></a>

![Architectural intent, runway and team decisions in a product organization](../../assets/diagrams/rendered/ch02-agile-ea.png)

*Figure 2.5: Architectural intent, runway and team decisions in a product organization*



In a product organization, most architecture decisions are taken inside teams, and the enterprise architect’s influence depends on how well those teams decide. Enterprise guardrails and principles set the frame; the decisions themselves are facilitated in the team. The *Software Architecture Handbook* describes how teams facilitate architecture decisions in [Section 24.5](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch24-socio-technical-architecture.md#sec-facilitating-decisions).

<a id="sec_2_5_1"></a>

### 2.5.1 Intent, Guardrails and Autonomy

**Definition.** Architectural intent is the set of principles, target-state direction and guardrails that the enterprise expresses; autonomy is the freedom of teams to make decisions within that intent.

**Purpose.** Agile organizations work best when teams decide most things locally. Enterprise architecture enables this by stating the few things that must be consistent and leaving the rest to teams.

**What it includes.** A short set of principles and guardrails, expressed where possible as automated checks or platform defaults rather than documents (<a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>); a target-state direction at capability and domain level, not solution level; and clear rules for which decisions need wider consultation, for example those that affect shared data, cross-team interfaces or enterprise standards. <a href="#fig-2-5">Figure 2.5</a> shows the loop from intent through runway and team decisions back to intent.

**Why it is needed.** Without explicit intent, autonomous teams optimize locally and the enterprise fragments. With too much prescription, teams lose the speed that justified autonomy. Intent and guardrails mark the boundary.

<a id="sec_2_5_2"></a>

### 2.5.2 Architectural Runway and Platforms

**Definition.** The architectural runway is the existing technical foundation — platforms, shared services, standards and reference implementations — that lets teams deliver features without first building infrastructure. The term comes from scaled agile practice.

**Purpose.** Enterprise architecture in a product organization influences teams most effectively by making the right thing easy: a well-designed platform or shared service is adopted because it saves work, not because it is mandated.

**What it includes.** Identification of runway needs from the roadmap and capability gaps; funding of platform and enabling work alongside features; and coordination with platform teams so that shared capabilities are designed as products for their internal users. Platform strategy at enterprise scale is covered in <a href="ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy">Chapter 14</a>, and the design of internal platforms in the *Solutions Architecture Handbook* ([Solutions Architecture Handbook, Chapter 17](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch17-platform-architecture.md)).

**Why it is needed.** If the runway is not planned, teams build their own foundations, each slightly different, and the enterprise pays for the duplication later.

<a id="sec_2_5_3"></a>

### 2.5.3 Continuous Architecture Practices

**Definition.** Continuous architecture practices keep enterprise architecture current through small, frequent updates tied to delivery, instead of large periodic documents.

**Purpose.** Product teams change the landscape every week. An enterprise view updated once a year is wrong most of the time; one that updates with delivery stays useful.

**What it includes.** Architecture decision records written by teams and harvested into the repository; automated updates of inventories from deployment pipelines and service catalogues; regular, short architecture syncs between domain architects and team leads; and quarterly reviews of target-state direction aligned with planning cycles. Architects participate in planning events to identify cross-team dependencies early.

**Why it is needed.** Continuous practices reduce the gap between the documented architecture and the real one, and they make enterprise architecture part of the delivery rhythm rather than an external calendar.

<a id="sec_2_5_4"></a>

### 2.5.4 Cross-Team Decisions

**Definition.** Cross-team decisions are architectural decisions that affect several teams or domains, such as shared data ownership, interface standards or platform choices.

**Purpose.** These are the decisions autonomous teams cannot make alone, and where enterprise architecture adds most value in a product organization.

**What it includes.** A lightweight forum, such as an architecture council or advice process, where affected teams and the domain architect decide together; a decision record template; and an escalation path to the design authority (<a href="ch18-enterprise-architecture-governance.md#sec-ea-governance">Chapter 18</a>) when agreement is not reached. In an advice process, any team may make a cross-team decision after seeking advice from those affected and from the architects, and records the advice received.

**Why it is needed.** Without a forum, cross-team decisions are made by whichever team moves first, and others adapt or diverge. A forum with a clear process keeps decisions fast and visible.

<a id="sec_2_5_5"></a>

### 2.5.5 Enterprise Architecture in Scaled Agile Frameworks

**Definition.** Scaled agile frameworks, such as SAFe and its alternatives, define roles, events and artifacts for coordinating many agile teams, and several of them include explicit architecture roles and practices.

**Purpose.** Where such a framework is in use, enterprise architecture must connect to its roles and cadence rather than run a parallel process. Knowing the framework’s architecture elements avoids duplicate roles and conflicting artifacts.

**What it includes.** Typical elements: enterprise, solution and system architect roles; architectural runway and enabler work; architecture participation in planning events; and lean portfolio management with strategic themes and epics. Map these to the practice’s own roles and services: the enterprise architect contributes strategic themes and portfolio guardrails, domain architects participate in planning, and enabler work carries runway items from the roadmap. The frameworks themselves, and how they relate to other management frameworks, are described in <a href="ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-adjacent-frameworks">Chapter 4</a>.

**Why it is needed.** In enterprises that adopt a scaled agile framework, the framework’s events become the place where priorities are set. An architecture practice that is absent from them loses influence, however good its models.

**Example.** When the reference retailer reorganized its commerce teams into product teams, the Commerce domain architect replaced quarterly design reviews with a fortnightly architecture sync and an advice process for cross-team decisions. The first decision through the process — the ownership of the order validation policy shared by three order capture contexts — took eight days from proposal to record, instead of the two months a previous similar decision had taken through the review board.

> [!WARNING]
>
> ### Common Pitfall
>
> Declaring enterprise architecture incompatible with agility and disbanding it. Teams move fast for a year, then discover five integration platforms, three customer identities and no shared view of what they own. Agile organizations still need an enterprise view; change the mechanisms, not the existence of the function.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how cross-team architecture decisions are made.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Advice process with recorded decisions | Mature teams and a culture of transparency | Fast and decentralized; relies on teams seeking advice in good faith |
> | Architecture council with domain architects | Several domains share platforms and data | Balanced and visible; adds a meeting cadence and some latency |
> | Central design authority | Highly regulated or early-maturity contexts | Strong consistency; slower and can reduce team ownership |

<a id="sec-practice-worked-example"></a>

## 2.6 Worked Example — Standing Up a Federated Practice at the Reference Retailer

*In practice:* After the first year described in <a href="ch01-enterprise-architecture-foundations.md#sec-enterprise-architecture-foundations">Chapter 1</a>, the reference retailer’s architecture function had shown value but was close to its limits: five central architects served all initiatives, briefs were late and the Commerce division, which carried the online growth target, wanted an architect of its own. The chief architect proposed a federated practice to the sponsor.

**Context and constraints.** The budget allowed three additional architects. The acquisition of a regional competitor was expected to close within nine months, bringing its own ERP and an architecture team of two. Commerce teams were moving to a product model, while Finance and Supply Chain stayed project-based for at least two more years.

**Step 1 — Charter revision.** The charter was revised to state the federated model, the decision rights of the core (standards, capability map, metamodel, repository) and of domain architects (domain target state and roadmap within enterprise principles), and the role of the architecture council in cross-domain decisions.

**Step 2 — Roles and staffing.** The core kept the chief architect, the data architect and the technology and platform architect. Two experienced solutions architects became domain architects for Commerce and Supply Chain; one new hire became domain architect for Merchandising, and Finance was covered by the chief architect until the acquisition. The business architect role was created to own capability and value-stream methods.

**Step 3 — Services and engagement.** The catalogue of nine services was confirmed, with briefs delegated to domain architects. A template pre-filled from the repository reduced the brief lead time to eight days. In Commerce, the advice process replaced design reviews for cross-team decisions.

**Step 4 — Consistency mechanisms.** All domain architects used the shared metamodel and repository. The council met every two weeks with a fixed agenda: decisions requested, exceptions, and changes to standards. Each domain architect reported quarterly against the domain roadmap.

**Alternatives considered.** The Commerce director proposed a fully independent Commerce architecture team. The chief architect showed that Commerce shared order, inventory and customer data with Supply Chain and Finance, and that an independent team would duplicate the data and integration decisions. Federation gave Commerce a dedicated architect without separating its models.

**Failure scenario.** Three months in, the Supply Chain domain architect produced a warehouse target state in a separate tool with its own notation, because the shared repository lacked a warehouse location model. The council treated it as a gap in the metamodel, not a breach: the data architect extended the metamodel, the target state was migrated, and the rule “extend the shared model, do not fork it” was added to the charter.

**Outcome.** After eighteen months the practice had eight architects, 92% of significant initiatives had a brief, solutions architects rated the practice 4.2 out of 5, and the acquired company’s two architects joined the federated model as part of the integration described in <a href="ch19-enterprise-transformation-and-modernization.md#sec-transformation-modernization">Chapter 19</a>.

<a id="tbl-2-2"></a>



Table 2.2: Reference retailer architecture practice facts

| Fact | Value |
|:---|:---|
| Operating model | Federated: core of 3, domain architects for Commerce, Merchandising, Supply Chain |
| Architects after 18 months | 8 |
| Services in the catalogue | 9 |
| Brief lead time (target / achieved) | 10 / 8 working days |
| Initiatives above threshold with a brief | 92% |
| Solutions architects’ rating of the practice | 4.2 out of 5 |



> [!NOTE]
>
> ### Review Checklist — The Enterprise Architecture Practice
>
> - A charter approved by a named sponsor states purpose, scope, decision rights, services and measures.
> - The charter separates what the function owns, what it informs and what it does not own.
> - Hooks in the portfolio and procurement processes ensure the practice is engaged when it should be.
> - The operating model is chosen deliberately and matches the enterprise’s operating model.
> - In a federated or embedded model, shared models and a decision forum keep the practice coherent.
> - Roles cover the four domains and cross-cutting concerns, with named owners for core models.
> - A competency model includes business, technical, architecture and interpersonal competencies.
> - Team size is justified by demand and reviewed with the sponsor.
> - A service catalogue with lead times is published and used.
> - Significant initiatives receive an early brief; reviews are proportional to significance.
> - Intake and prioritization criteria are agreed and visible.
> - User experience of the practice is measured and acted on.
> - In product organizations, intent, guardrails, runway and cross-team decision mechanisms are explicit.

<a id="sec_2_7"></a>

## 2.7 Chapter Review

<a id="sec_2_7_1"></a>

### 2.7.1 Key Takeaways

- The charter records why the practice exists, what it may decide, what it only advises on and how its success is judged.
- The operating model (centralized, federated or embedded) decides where architects sit, whom they work for and how consistency is kept; most enterprises combine them.
- A practice needs a mix of roles and competencies that no single person has, and a plan to develop architects over time.
- An engagement model and a catalogue of services make the help of enterprise architecture visible and predictable, with an early brief for significant initiatives.
- In agile and product organizations, more decisions are taken by autonomous teams; enterprise architecture keeps them coherent through an advice process, a council or a design authority.

<a id="sec_2_7_2"></a>

### 2.7.2 Review Questions

1.  How strong should the mandate of an enterprise architecture practice be, and what does the charter record about it (<a href="#sec-mandate-and-charter">Section 2.1</a>)?
2.  What are the trade-offs of a centralized, a federated and an embedded operating model (<a href="#sec-ea-operating-models">Section 2.2</a>)?
3.  When should enterprise architecture be involved in an initiative by default, and what does an early brief give that a review gate does not (<a href="#sec-engagement-model">Section 2.4</a>)?
4.  How are cross-team architecture decisions made in a product organization without a central bottleneck (<a href="#sec-ea-agile-product">Section 2.5</a>)?
5.  In the federated practice example, why was a fully independent Commerce architecture team rejected, and how was the separate warehouse model brought back into the shared repository (<a href="#sec-practice-worked-example">Section 2.6</a>)?

<a id="sec_2_8"></a>

## 2.8 Further Reading

<!-- library:further-reading ch02 -->

- Kotusev, S. *The Practice of Enterprise Architecture: A Modern Approach to Business and IT Alignment*. SK Publishing, 2nd edition, 2021. How enterprise architecture functions are organized and engaged in practice.
- The Open Group. *The TOGAF Standard, 10th Edition: Fundamental Content*. The Open Group, 2025. The Preliminary Phase and the establishment of an architecture capability.
- Hohpe, G. *The Software Architect Elevator*. O’Reilly Media, 2020. The architect’s role between executives and engineers, and the organizational side of architecture.
- Skelton, M. and Pais, M. *Team Topologies: Organizing Business and Technology Teams for Fast Flow*, 2nd ed. IT Revolution, 2025. Team types and interaction modes, relevant to embedded and enabling architecture roles.
- Harmel-Law, A. *Facilitating Software Architecture*. O’Reilly, 2024. The advice process and decentralized architecture decisions.

<!-- /library -->

- *Solutions Architecture Handbook*, [The Solutions Architect Role](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/front-matter/solutions-architect-role.md): the engagement lifecycle and RACI from the solution perspective.
- Section 2.2 in the security trilogy: *Security Architecture Handbook*, [Section 2.2, Roles and Federation](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch02-security-architecture-practice.md#sec-security-practice-roles).
- Section 2.4 in the security trilogy: *Security Architecture Handbook*, [Section 2.1, Mandate, Charter and Services](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch02-security-architecture-practice.md#sec-security-practice-mandate).

---

← [1. Enterprise Architecture Foundations](ch01-enterprise-architecture-foundations.md) · [Contents](../../README.md) · [3. Enterprise Architecture Frameworks](ch03-enterprise-architecture-frameworks.md) →
