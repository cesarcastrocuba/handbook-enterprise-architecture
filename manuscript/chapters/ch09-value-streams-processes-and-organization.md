← [8. Business Capability Modelling](ch08-business-capability-modelling.md) · [Contents](../../README.md) · [10. Enterprise Information and Data Architecture](ch10-enterprise-information-and-data-architecture.md) →

<a id="sec-value-streams-processes-organization"></a>

# 9. Value Streams, Processes and Organization

Capabilities describe what an enterprise can do; they do not show how value reaches a customer, how work flows, or who does it. Value streams show the stages through which the enterprise delivers value to a stakeholder. Process architecture shows how work is organized and performed. Organization mapping shows which units and roles own and carry out that work. Customer journeys show how all of it looks from the outside, across channels. This chapter explains each of these views, how to model and analyse them, and how to connect them with the capability map of <a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">Chapter 8</a> so that the enterprise can find where value is lost and where change will help most.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Customers experience delays or breaks between channels that no single department owns.
> - Improvement initiatives optimize individual departments while end-to-end lead time stays long.
> - Process documentation exists, but nobody can say which processes matter most or who owns them.
> - An organization redesign, a merger or a move to product teams needs a view of who does what.
> - The capability map is complete and the enterprise wants to see how capabilities combine to deliver value.

> [!TIP]
>
> ### Key Takeaway
>
> Look at the enterprise from the customer’s side first: define value streams, measure their flow, and only then descend into processes and organization. Cross-map every stage to capabilities, processes and owners, so that a problem found in the flow leads directly to what must change and who must change it.

<a id="sec-value-streams"></a>

## 9.1 Value Streams

A value stream is an end-to-end collection of stages that creates a result of value for a customer or another stakeholder. It is the bridge between the capability map, which is stable and abstract, and the operational reality of processes and journeys. <a href="#fig-9-1">Figure 9.1</a> shows the stages of the reference retailer’s “Fulfil order” value stream.



<a id="fig-9-1"></a>

![The stages of the reference retailer’s “Fulfil order” value stream](../../assets/diagrams/rendered/ch09-value-stream.png)

*Figure 9.1: The stages of the reference retailer’s “Fulfil order” value stream*



<a id="sec_9_1_1"></a>

### 9.1.1 What a Value Stream Is

**Definition.** In business architecture, as described in the BIZBOK Guide and the <span data-source="togaf-10-fundamental-content">TOGAF</span> Series Guide on value streams, a value stream is an end-to-end collection of value-adding stages that create an overall result for a triggering stakeholder. Each stage creates an intermediate value item.

**Purpose.** Value streams show how the enterprise delivers value, independently of how it is organized and of the systems it uses. They let executives discuss performance in the terms customers experience.

**What it includes.** A name in verb-noun form, such as “Fulfil order”. A triggering stakeholder and the event that starts the stream. Stages, each with entrance and exit criteria, the value item it produces and the participating stakeholders. The final value proposition. Value streams are usually few: a typical enterprise has between ten and twenty at the top level.

**Why it is needed.** Capability maps do not show sequence or handoffs, and process models are too detailed for executive discussion. Value streams fill the gap with a view that is both end to end and simple.

<a id="sec_9_1_2"></a>

### 9.1.2 Value Streams and Lean Value Streams

**Definition.** The term “value stream” is used in two related ways: the business architecture value stream described above, which is stable and organization-independent, and the lean value stream, which describes the actual flow of material and information through operations and is the subject of value stream mapping (<a href="#sec-value-stream-mapping">Section 9.2</a>).

**Purpose.** Distinguishing the two avoids confusion between a stable model of how value is delivered and a time-bound analysis of how well it is delivered today.

**What it includes.** The business architecture value stream as the reference structure, held in the repository and cross-mapped to capabilities. Lean value stream maps as analyses of specific instances, such as “fulfil a ship-from-store online order”, with measured times and quality. Development value streams in scaled agile frameworks (<a href="ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-adjacent-frameworks">Chapter 4</a>), which describe how the enterprise builds solutions, as a third related use.

**Why it is needed.** Teams that confuse the two produce models that are neither stable enough to serve as structure nor detailed enough to support improvement. Each has its role.

<a id="sec_9_1_3"></a>

### 9.1.3 Identifying and Decomposing Value Streams

**Definition.** Identifying value streams means listing the results of value the enterprise delivers to each key stakeholder, and decomposing them means dividing each stream into stages at a consistent level.

**Purpose.** A clear, complete set of value streams gives the enterprise a shared view of what it does for whom, which becomes the frame for performance measures and investment.

**What it includes.** A stakeholder-first approach: for each customer, partner and internal stakeholder, the results they seek. Typical streams for a retailer: acquire and engage customer, fulfil order, resolve customer issue, source product, replenish stock and onboard supplier. Three to eight stages per stream, each producing a distinct value item. Rules that stages are named for the value they add, not for the department that performs them.

**Why it is needed.** Streams identified from the organization chart reproduce departmental boundaries and hide handoffs. Streams identified from stakeholders’ results expose them.

<a id="sec_9_1_4"></a>

### 9.1.4 Cross-Mapping Value Streams to Capabilities

**Definition.** Cross-mapping links each value stream stage to the capabilities that enable it, producing a matrix that shows which capabilities are needed where.

**Purpose.** It connects the dynamic view of value delivery to the stable view of capabilities, so that a problem in a stage can be traced to the capabilities that need improvement, and an investment in a capability can be traced to the stages it improves.

**What it includes.** A matrix of stages against capabilities, held in the repository. Heat maps that overlay capability maturity on stages (<a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">Chapter 8</a>). Identification of capabilities that enable many stages, which are candidates for shared platforms, and of stages enabled by weak capabilities, which are candidates for investment.

**Why it is needed.** Capability investment decided without reference to value streams often strengthens capabilities that are not on the critical path of any stream. Cross-mapping keeps investment focused on value delivery.

**Example.** The reference retailer defined six value streams. “Fulfil order” had five stages: capture order, promise and source, pick and pack, deliver or hand over, and confirm and settle. Cross-mapping showed that “promise and source” depended on Order Orchestration and Inventory Visibility, both rated at maturity 1, which confirmed the capability assessment of <a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">Chapter 8</a> from the customer’s side.

> [!WARNING]
>
> ### Common Pitfall
>
> Value streams named after departments. Streams such as “online sales” and “store sales” reproduce the organization and hide the cross-channel handoffs where customers are let down. Name streams for the result delivered to the stakeholder, whatever the channel.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to use value streams.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Business architecture value streams cross-mapped to capabilities | Capability map exists; planning by value | Stable structure for investment; needs modelling discipline |
> | Lean value stream maps for selected flows only | Improvement focus; operations-led change | Fast, measurable improvements; no enterprise-wide structure |
> | Both, with lean maps attached to stream stages | Mature practice | Structure and evidence together; more effort |

<a id="sec-value-stream-mapping"></a>

## 9.2 Value Stream Mapping and Flow

Value stream mapping is the lean technique of drawing and measuring the actual flow of work through a value stream, to find waste and design a better future state. Applied to enterprise architecture, it provides the evidence that turns a capability gap into a measurable improvement target.



<a id="fig-9-2"></a>

![Current-state value stream map of a ship-from-store online order](../../assets/diagrams/rendered/ch09-vsm.png)

*Figure 9.2: Current-state value stream map of a ship-from-store online order*



Flow measured along a value stream depends partly on how the systems that support it are built: tightly coupled systems force coordinated releases and slow every step. The *Software Architecture Handbook* relates architecture to delivery performance in [Section 24.4](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch24-socio-technical-architecture.md#sec-delivery-performance).

<a id="sec_9_2_1"></a>

### 9.2.1 The Value Stream Mapping Technique

**Definition.** Value stream mapping, as described by Karen Martin and Mike Osterling in *Value Stream Mapping*, is a technique for visualizing, analysing and improving the flow of work through a value stream, from request to delivery, with data on time, quality and handoffs.

**Purpose.** It shows where time is spent, where work waits and where errors are introduced, so that improvement targets the constraint rather than the most visible activity.

**What it includes.** A defined scope: one value stream instance, with a clear start and end. A current state map with process blocks, the people and systems involved, the information flows and, for each block, the process time, lead time and percent complete and accurate. Timeline totals. A future state map designed to remove waste. A transformation plan to reach it. Mapping done with the people who do the work.

**Why it is needed.** Most improvement efforts start from opinions about where the problem lies. Mapping replaces opinions with data, and it frequently shows that the slowest part of a flow is waiting between activities, not the activities themselves.

<a id="sec_9_2_2"></a>

### 9.2.2 Key Flow Metrics

**Definition.** Flow metrics quantify the performance of a value stream: process time, lead time, flow efficiency, percent complete and accurate, throughput and work in progress.

**Purpose.** Metrics give each value stream a baseline and a target, and let the enterprise judge whether architecture changes improve the flow.

**What it includes.** Process time: the time spent working on an item. Lead time: the elapsed time from request to delivery, including waiting. Flow efficiency: process time divided by lead time. Percent complete and accurate (%C&A;): the share of items a stage receives that it can use without correction. Rolled %C&A;: the product of each stage’s value, showing the share of items that pass through untouched. Throughput and work in progress. For technology delivery value streams, Mik Kersten’s flow metrics in *Project to Product* — flow velocity, flow time, flow load, flow efficiency and flow distribution — apply the same ideas.

**Why it is needed.** Executives understand lead time and error rates directly. Expressing architecture targets in these terms — for example, reducing the lead time of an online order from two days to one — makes the value of architecture work visible.

<a id="sec_9_2_3"></a>

### 9.2.3 Information Flow and Systems in the Map

**Definition.** The information layer of a value stream map shows the systems, data and messages that trigger, support or delay each process block, and the manual steps that bridge gaps between systems.

**Purpose.** It is where the enterprise architect contributes most: many delays and errors in value streams are caused by information arriving late, incomplete or in the wrong system.

**What it includes.** For each process block, the applications used, the data received and passed on, the batch or real-time nature of each information flow, and manual workarounds such as re-keying or spreadsheets. Links to applications and interfaces in the repository (<a href="ch05-modelling-and-architecture-repository.md#sec-modelling-repository">Chapter 5</a>). Identification of batch interfaces that create waiting time and of duplicate data entry that lowers %C&A.;

**Why it is needed.** A process improvement that ignores the information flow often moves the delay rather than removing it. Adding the systems layer shows which architectural changes — an event instead of a nightly batch, one source of stock data instead of three — would improve the flow most.

<a id="sec_9_2_4"></a>

### 9.2.4 From Future State to Architecture Change

**Definition.** Translating a future-state map into architecture change means identifying the capability, process, information and application changes that the future state requires, and placing them on the roadmap.

**Purpose.** It ensures that the improvement designed in the mapping workshop is actually delivered, and that the architecture changes are justified by measured improvements.

**What it includes.** A list of changes per future-state improvement, classified by the four capability dimensions of people, process, information and technology (<a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">Chapter 8</a>). Expected effects on lead time, %C&A; and other metrics. Capability increments that group the changes. Work packages on the roadmap (<a href="ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">Chapter 16</a>). A plan to measure the flow again after each increment.

**Why it is needed.** Future-state maps are often produced with enthusiasm and then filed. Linking them to increments and roadmap items turns them into commitments.

<a id="sec_9_2_5"></a>

### 9.2.5 Value Stream Measures in Governance

**Definition.** Using value stream measures in governance means reporting the flow metrics of key value streams to the forums that set priorities and fund change, and using them as the success criteria of architecture initiatives.

**Purpose.** It keeps attention on end-to-end results rather than on the delivery of individual projects, and it shows whether the architecture is improving what customers experience.

**What it includes.** A small set of measures per strategic value stream, such as lead time, %C&A; at key stages and cancellation rate, with baselines and targets. A regular report to the portfolio and architecture forums. Success criteria for capability increments expressed as changes in these measures. Ownership of each measure by the value stream or process owner, not by the architecture team.

**Why it is needed.** Initiatives are usually judged on whether they were delivered on time and on budget. Value stream measures ask the more useful question — did the flow improve — and they give architects a way to show the effect of their work in operational terms.

**Example.** The reference retailer mapped a ship-from-store online order (<a href="#fig-9-2">Figure 9.2</a>). The total lead time was about 52 hours, of which process time was 21 minutes. The largest wait, nine hours, came from a nightly batch that sent online orders from the e-commerce platform to the ERP for sourcing. Picking in store took 12 minutes of work within 18 hours, and handing the order to the carrier 5 minutes within 20 hours. The sourcing stage received orders with correct and complete stock data only 72% of the time, because store stock was updated once a day. The future state used the orchestration service and the 60-second stock data product of the Order Orchestration increment (<a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">Chapter 8</a>), with a target lead time of 24 hours.

> [!WARNING]
>
> ### Common Pitfall
>
> Mapping a value stream from the meeting room. Architects draw the flow from documentation and interviews with managers, and the map shows the process as designed rather than as performed. Walk the flow with the people who do the work, and collect times from systems and observation.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose which value streams to map in detail.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Streams on the critical path of a strategic goal | Strategy-driven improvement | Evidence where it matters most; others remain unknown |
> | Streams with known customer pain | Customer experience problems | Quick wins; may miss strategic constraints |
> | All top-level streams in a cycle | Mature practice with lean support | Complete view; significant effort |

<a id="sec-process-architecture"></a>

## 9.3 Business Process Architecture and Process Reference Frameworks

Processes describe how work is performed: the sequence of activities, decisions, roles and systems that produce an output. Enterprise architecture does not model every process in detail; it provides the process architecture — the structure, ownership and relationships of processes — and connects it to capabilities, value streams and applications. <a href="#fig-9-3">Figure 9.3</a> shows the levels of the process architecture and their links.



<a id="fig-9-3"></a>

![Levels of the process architecture and their links](../../assets/diagrams/rendered/ch09-process-architecture.png)

*Figure 9.3: Levels of the process architecture and their links*



<a id="sec_9_3_1"></a>

### 9.3.1 Process Hierarchy and Levels

**Definition.** A process architecture is a hierarchical classification of the enterprise’s processes, typically from process categories at the top, through process groups and processes, to activities and tasks.

**Purpose.** The hierarchy gives every process model a place, lets owners be assigned at the right level and makes processes comparable across business units and with benchmarks.

**What it includes.** Four or five levels, with definitions and naming rules for each. Identifiers that remain stable. A rule for which levels enterprise architecture maintains — usually the first three — and which are maintained by process owners and teams. Process reference frameworks such as the APQC Process Classification Framework (<a href="ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-adjacent-frameworks">Chapter 4</a>) as a starting point for the upper levels.

**Why it is needed.** Process models produced project by project, without a common structure, overlap and contradict one another, and nobody knows which is current. A hierarchy brings order and lets the enterprise see coverage and gaps.

<a id="sec_9_3_2"></a>

### 9.3.2 Process Ownership and Governance

**Definition.** Process ownership assigns a person accountable for the design, performance and improvement of each process at the level where ownership is meaningful, usually level 2 or 3.

**Purpose.** Owners ensure that processes are designed end to end, measured and improved, and that changes across departmental boundaries are decided by someone with the authority to do so.

**What it includes.** An owner for each process at the chosen level, with responsibilities for design, measures and improvement. A process council or equivalent for cross-process decisions. Performance measures for each owned process, aligned with the value stream metrics of <a href="#sec-value-stream-mapping">Section 9.2</a>. Links between process owners and capability owners, who are often but not always the same people.

**Why it is needed.** Processes that cross departments without an owner are optimized locally by each department, and the end-to-end result suffers. Ownership is the organizational answer to the handoff problem that value stream maps expose.

<a id="sec_9_3_3"></a>

### 9.3.3 Process Modelling Notations and Levels of Detail

**Definition.** Process modelling at different levels uses different notations: high-level process maps and <span data-source="archimate-3-2">ArchiMate</span> business processes for the architecture view, and Business Process Model and Notation (BPMN) for detailed and executable models.

**Purpose.** The right notation at each level communicates with its audience and allows automation where needed.

**What it includes.** ArchiMate business processes and their relationships to capabilities, applications and data at levels 1 to 3. BPMN at level 4 and below, maintained by process owners, linked to the architecture model by process identifier (<a href="ch05-modelling-and-architecture-repository.md#sec-modelling-repository">Chapter 5</a>). Decision Model and Notation (DMN) for business rules that are separated from process flow. Conventions for each notation.

**Why it is needed.** Enterprise architects who model processes in BPMN at full detail spend their time on work that process owners should do; those who do not link to the detailed models lose traceability. The division of labour by level solves both.

<a id="sec_9_3_4"></a>

### 9.3.4 Process Mining and Evidence

**Definition.** Process mining reconstructs the actual flow of processes from event logs recorded by information systems, and compares it with the designed process, as developed by Wil van der Aalst and others.

**Purpose.** It shows how processes are really performed, including variants, rework and delays, with data rather than interviews.

**What it includes.** Event logs with a case identifier, an activity name and a timestamp, extracted from applications such as order management, the ERP and the warehouse system. Discovery of the process model from the logs. Conformance checking against the designed model. Performance analysis of waiting times and bottlenecks. Prerequisites: consistent case identifiers across systems, which is itself an architecture concern.

**Why it is needed.** Value stream maps based on observation cover a few instances; process mining covers all of them. It also shows the architectural root causes of process problems, such as a missing identifier that forces manual matching between systems.

<a id="sec_9_3_5"></a>

### 9.3.5 Process Automation in the Architecture

**Definition.** Process automation covers the technologies that execute or support processes: workflow and case management engines, business rules engines, robotic process automation that operates user interfaces, integration flows and, increasingly, software agents that use language models.

**Purpose.** Placing automation within the architecture ensures that each technology is used where it fits and that process logic does not become scattered and invisible across many tools.

**What it includes.** A standard for each automation type with its intended use: workflow engines for long-running, human-centred processes; rules engines for decisions that change often; robotic process automation only as a bridge where no interface exists; integration platforms for system-to-system flows. A register of automated processes linked to the process architecture. Ownership of automated logic by the process owner, with technical support from the platform team. <a href="ch22-enterprise-ai-strategy-and-governance.md#sec-enterprise-ai">Chapter 22</a> covers the governance of AI-based agents.

**Why it is needed.** Automation adopted tool by tool produces process logic hidden in scripts, robots and integration flows that nobody can see as a whole. When a process changes, nobody knows where to change it. A register and clear standards keep the logic visible and maintainable.

**Example.** The reference retailer’s process architecture used five levels, with the upper three adapted from the APQC retail framework (<a href="ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-adjacent-frameworks">Chapter 4</a>) and about 190 processes at level 3, each with an owner. Process mining on the order management and ERP event logs found that 14% of online orders went through a manual correction step in the sourcing stage, caused by orders that arrived with stock data older than the last store sale — the same %C&A; problem the value stream map had found.

> [!WARNING]
>
> ### Common Pitfall
>
> Documenting every process in detail before using any of them. A process documentation programme models hundreds of processes in BPMN over two years, and the models are out of date before they are complete. Maintain the upper levels as architecture, and model detail only where an improvement or automation needs it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how process architecture is maintained.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Upper levels by architecture, detail by process owners | Most enterprises | Clear division; needs linking by identifier |
> | Central process office for all levels | Strong process management culture; regulated processes | Consistency and compliance; can become a documentation function |
> | Detail only where automated or mined | Agile organizations | Low effort; little cross-process visibility |

<a id="sec-organization-mapping"></a>

## 9.4 Organization Mapping

Organization mapping shows who owns and performs capabilities and processes, where they are located and how decision rights are distributed. It is essential for impact analysis, for organizational design and for any change that moves work between units. <a href="#fig-9-4">Figure 9.4</a> shows the organization mapping and its links to capabilities and value streams.



<a id="fig-9-4"></a>

![Organization mapping and its links to capabilities and value streams](../../assets/diagrams/rendered/ch09-org-mapping.png)

*Figure 9.4: Organization mapping and its links to capabilities and value streams*



<a id="sec_9_4_1"></a>

### 9.4.1 Organization Units, Roles and Locations

**Definition.** Organization mapping models the enterprise’s organization units, roles and locations as elements of the enterprise model, with their relationships to capabilities, processes, value streams and applications.

**Purpose.** It makes the organization a queryable part of the architecture, so that the effects of change on people and units can be assessed alongside the effects on processes and systems.

**What it includes.** Organization units from the human resources system, at a level of detail that matches the capability map. Roles that are relevant to architecture, such as capability owners, process owners and application owners. Locations, such as stores, distribution centres, offices and data centres. Relationships: units own or perform capabilities, roles are accountable for them, units are located at locations and use applications.

**Why it is needed.** Many architecture changes are organizational changes in disguise: consolidating applications moves work between teams, and changing a process changes roles. Without an organization map, these effects are discovered late.

<a id="sec_9_4_2"></a>

### 9.4.2 Capability-to-Organization Mapping

**Definition.** Capability-to-organization mapping shows which units own each capability and which units perform it, highlighting capabilities performed by many units or owned by none.

**Purpose.** It reveals duplication, fragmentation and gaps in accountability that the organization chart hides.

**What it includes.** A matrix of capabilities against units, with ownership and performance marked. Heat maps of capabilities performed by several units, which may indicate duplication or legitimate specialization. Capabilities with no owner. A comparison with the operating model (<a href="ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">Chapter 7</a>), which determines whether duplication across units is intended.

**Why it is needed.** Duplication is often justified by local differences that turn out, on inspection, to be historical. The matrix starts the conversation with evidence.

<a id="sec_9_4_3"></a>

### 9.4.3 Decision Rights and Accountability

**Definition.** Decision rights mapping records which roles decide, approve, contribute to and are informed about key decisions for each capability or process, often in a RACI form.

**Purpose.** It clarifies who can change a capability, a process or a standard, which speeds decisions and reduces conflict.

**What it includes.** Key decision types per capability: changing the process, choosing the application, setting the policy, funding improvement. For each, the responsible, accountable, consulted and informed roles. Consistency with the governance structures of <a href="ch18-enterprise-architecture-governance.md#sec-ea-governance">Chapter 18</a> and the operating model of <a href="ch20-operating-model-and-organization-design.md#sec-operating-model-organization">Chapter 20</a>.

**Why it is needed.** Cross-channel capabilities, such as order management in an omnichannel retailer, are frequently contested between divisions. Explicit decision rights resolve the contest once instead of in every project.

<a id="sec_9_4_4"></a>

### 9.4.4 Organization Mapping in Change and Mergers

**Definition.** Organization mapping in change uses the organization model to assess the impact of a proposed change — a reorganization, a shared service, a merger — on capabilities, processes, people and systems.

**Purpose.** It gives decision makers a view of what will move, what will be duplicated and what will be lost before the change is announced.

**What it includes.** Current and target organization mapped to the same capabilities. A list of capabilities that change owner or performer. Effects on roles, locations and applications. Risks to capabilities that lose their owner or knowledge during the transition. For mergers, the mapping of both organizations onto one capability map, which <a href="ch19-enterprise-transformation-and-modernization.md#sec-transformation-modernization">Chapter 19</a> develops.

**Why it is needed.** Reorganizations designed only on the organization chart regularly break processes that no one knew crossed the changed boundaries. Mapping the change to capabilities prevents that.

<a id="sec_9_4_5"></a>

### 9.4.5 Locations and the Physical Footprint

**Definition.** The physical footprint is the set of locations where the enterprise operates — stores, distribution centres, offices, data centres, partner sites — with their roles and their dependencies on capabilities, processes and technology.

**Purpose.** For enterprises with physical operations, location is often the dimension in which architecture decisions have their largest practical effect: network, devices, local systems, staff skills and resilience.

**What it includes.** A location inventory with type, capabilities performed, systems used and connectivity. Classes of locations with standard technology profiles, such as large store, small store and distribution centre. Dependencies of important business services on specific locations, needed for the resilience analysis of <a href="ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">Chapter 15</a>. Plans for location changes, such as store openings, closures and new fulfilment centres.

**Why it is needed.** Omnichannel strategies turn stores into fulfilment points, which changes what each store needs from the architecture. A location view shows which stores can support ship from store and which cannot, and what it would take to change that.

**Example.** The reference retailer’s capability-to-organization matrix showed that Order Management capabilities were performed by five units: the store, online and marketplace divisions, the call centre and finance. Following the decision recorded in <a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">Chapter 8</a>, the executive team appointed a cross-channel owner for Order Management, the head of customer operations, and the decision rights for order processes and applications were moved from the three divisions to that owner.

> [!WARNING]
>
> ### Common Pitfall
>
> Treating organization data as confidential and leaving it out of the model. Architects avoid modelling units and roles because reorganizations are sensitive, and impact analyses stop at the system boundary. Model units and roles at the level needed, and restrict access to future-state scenarios rather than omitting the organization altogether.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the ownership of cross-unit capabilities.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Single cross-unit owner | Shared customers and data; coordination or unification model | Consistent design; owner needs authority across units |
> | Owner per unit with a coordinating council | Units differ legitimately | Local fit; slower cross-unit decisions |
> | No owner; projects decide | Not recommended beyond small enterprises | Fast locally; fragmentation and duplication |

<a id="sec-customer-journeys"></a>

## 9.5 Customer Journeys and Omnichannel

Customer journeys show the enterprise from the outside: the sequence of interactions through which a customer pursues a goal, across channels and over time. In omnichannel businesses, journeys cross the boundaries of channels, divisions and systems, which makes them a powerful test of whether the architecture serves the customer. <a href="#fig-9-5">Figure 9.5</a> shows an omnichannel journey and its links to value stream stages.



<a id="fig-9-5"></a>

![An omnichannel journey and its links to value stream stages](../../assets/diagrams/rendered/ch09-journey.png)

*Figure 9.5: An omnichannel journey and its links to value stream stages*



An omnichannel journey is delivered through several client channels that share the same back-end capabilities. The *Solutions Architecture Handbook* covers how a solution supports those channels in [Section 11.6](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch11-application-architecture.md#sec_11_6), and the *Software Architecture Handbook* shows how a back end for each front end composes them in [Section 13.3](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch13-front-end-architecture.md#sec-bff).

<a id="sec_9_5_1"></a>

### 9.5.1 Journey Maps

**Definition.** A customer journey map describes, for a persona and a goal, the steps the customer takes, the channels and touchpoints used, the customer’s expectations and emotions and the pain points at each step.

**Purpose.** It makes customer experience concrete and shared, and shows where the experience breaks.

**What it includes.** A persona and a goal, such as “a busy parent orders online and collects in store the same day”. Steps from awareness to after-sales. Touchpoints and channels at each step. Customer expectations, emotions and pain points. Measures such as conversion, effort scores and complaints. Behind-the-scenes layers, as in service blueprints, that show the internal actions and systems supporting each step.

**Why it is needed.** Executives and designers relate to journeys more easily than to capability maps, and journey pain points are often the first visible symptoms of architectural problems.

<a id="sec_9_5_2"></a>

### 9.5.2 Omnichannel Patterns

**Definition.** Omnichannel patterns are recurring journey designs that combine channels, such as buy online and pick up in store, ship from store, reserve online, endless aisle in store and return anywhere.

**Purpose.** Recognizing the patterns lets the enterprise plan the capabilities and information each one requires, rather than designing each as a project.

**What it includes.** For each pattern: the journey steps, the capabilities involved, the information that must be shared across channels in real time — typically stock, orders, customer identity and payments — and the operational changes in stores and distribution. Dependencies between patterns: most depend on a single view of stock and a single order orchestration.

The three journeys the reference retailer mapped illustrate what each omnichannel pattern needs from the shared services.

<a id="tbl-9-1"></a>



Table 9.1: Omnichannel patterns and what they need from shared services

| Pattern | Information shared in real time | Operational change | Typical risk |
|:---|:---|:---|:---|
| Click and collect | Store stock, order status, customer identity | Store staff pick and hold orders | Orders not ready at the promised time |
| Ship from store | Store stock, order allocation, delivery promise | Stores act as small fulfilment centres | Stock sold in store before picking |
| Return in store | Online order, payment, customer identity | The point of sale handles online orders | Manual refunds without the online order |



**Why it is needed.** Omnichannel patterns launched channel by channel, each with its own integration, multiply the problems they are meant to solve. Seen together, they reveal the shared foundations that should be built first.

<a id="sec_9_5_3"></a>

### 9.5.3 Linking Journeys to Value Streams and Capabilities

**Definition.** Linking journeys to the enterprise model means mapping each journey step to the value stream stage and the capabilities behind it, so that a pain point can be traced to its cause.

**Purpose.** It turns customer experience findings into architecture findings, and lets architects show executives how a capability investment will change what customers experience.

**What it includes.** A mapping of journey steps to value stream stages; usually several journeys share the same stages. Links from pain points to the capabilities, processes and applications involved. Views that overlay capability maturity on journeys. Measures that connect journey outcomes, such as on-time collection, to value stream metrics, such as lead time.

**Why it is needed.** Customer experience teams and architecture teams often analyse the same problems separately. Shared mapping lets them find causes together and agree on fixes.

<a id="sec_9_5_4"></a>

### 9.5.4 Designing for Consistent Experience

**Definition.** Designing for consistent experience means ensuring that the information, rules and service a customer meets are the same whichever channel they use, through shared capabilities and services rather than duplicated channel logic.

**Purpose.** It implements the retailer’s principle that customer journeys are consistent across channels (<a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>).

**What it includes.** Shared services for prices, promotions, stock availability, delivery promises, orders and customer identity, used by all channels. Channel-specific presentation built on these shared services. Measures of consistency, such as the share of price or stock disagreements between channels. Governance that requires new channels and touchpoints to use the shared services.

**Why it is needed.** Customers notice inconsistency immediately — a price that differs between app and store, a stock promise that the store cannot honour — and it damages trust. Consistency is an architectural property: it comes from shared capabilities, not from coordination between channel teams.

<a id="sec_9_5_5"></a>

### 9.5.5 Journeys of Employees and Partners

**Definition.** Employee and partner journeys apply the journey technique to the people inside and around the enterprise — store staff picking online orders, call-centre agents handling a delivery problem, suppliers onboarding new products, carriers collecting parcels.

**Purpose.** Customer experience depends on these journeys. A store picker who must use three systems to find an item, or a supplier who waits weeks to list a product, creates the delays customers see.

**What it includes.** Journeys for the roles that most affect key customer journeys, with the same layers of steps, touchpoints, pain points and supporting systems. Measures such as task time, error rate and training effort. Links to the same value stream stages and capabilities as the customer journeys they support.

**Why it is needed.** Architecture initiatives often improve customer touchpoints while adding work for staff, which then degrades the customer experience it was meant to improve. Mapping both sides keeps the design balanced.

**Example.** The reference retailer mapped its three key journeys — click and collect, ship from store and return in store — against the “Fulfil order” and “Resolve customer issue” value streams. The largest pain point, collection orders not ready at the promised time, traced to the same sourcing stage and stock data freshness as the value stream map. Returns of online orders in store were handled by the point-of-sale system without access to the online order, which forced manual refunds; this became part of the Returns Management increment.

> [!WARNING]
>
> ### Common Pitfall
>
> Journey maps that stop at the front stage. Teams map the customer’s steps and emotions in detail and leave out the internal actions and systems, so the map produces design ideas but no causes. Add the behind-the-scenes layer and link it to the enterprise model.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to achieve cross-channel consistency.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Shared services for core information, channel-specific front ends | Most omnichannel enterprises | Consistency by design; shared services become critical dependencies |
> | Single platform for all channels | Few channels with similar needs | Strong consistency; less channel flexibility |
> | Synchronization between channel systems | Short-term, during migration | Fast to start; inconsistency and reconciliation effort persist |

<a id="sec-value-stream-worked-example"></a>

## 9.6 Worked Example — Improving the “Fulfil Order” Value Stream

*In practice:* Six months into the unified commerce programme, the reference retailer’s chief operating officer asked why ship-from-store orders still took two days to reach customers, when store staff said picking took minutes. The enterprise architects, together with the head of customer operations and a lean coach, were asked to find out and propose changes within eight weeks.

**Context and constraints.** The “Fulfil order” value stream and its cross-mapping to capabilities existed (<a href="#sec-value-streams">Section 9.1</a>). Order Orchestration was at maturity 1, with sourcing embedded in the ERP. The new orchestration service was in development. Store processes differed between the retailer’s 180 stores and the acquired company’s stores, which were out of scope for this round.

**Step 1 — Scope.** The team chose one value stream instance: a ship-from-store online order from placement to delivery, for the retailer’s own stores.

**Step 2 — Current-state map.** The team walked the flow in two stores and the e-commerce operations centre and collected times from systems. The current state showed a lead time of about 52 hours, a process time of 21 minutes, 11 handoffs and a sourcing %C&A; of 72%.

**Step 3 — Process mining.** Event logs from the order management system and the ERP confirmed the map on all orders over three months, and found the 14% of orders that needed manual correction in sourcing.

**Step 4 — Root causes.** Three causes accounted for most of the lead time: the nightly batch to the ERP for sourcing, store stock updated once a day, and the carrier pick-up booked only after packing.

**Step 5 — Future state and changes.** The future-state map removed the batch by routing orders through the orchestration service, used the 60-second stock data product, and booked carrier collection at sourcing time. The changes were grouped into the first Order Orchestration increment, with a new store picking process owned by the head of customer operations.

**Step 6 — Measurement.** The flow was measured again three months after the increment went live.

**Alternatives considered.** Store operations proposed adding staff for online picking in the largest stores. The map showed that picking was 12 minutes of a 52-hour lead time, so more staff would not change what customers experienced. The e-commerce team proposed raising the batch frequency to hourly as a quick fix; it was adopted as an interim measure for six weeks, but kept off the roadmap because the orchestration service would replace it.

**Failure scenario.** In the first week after go-live, orders sourced to stores that had just closed were not picked until the next morning, and their lead time rose. The sourcing rules had not included store opening hours, which were held in a separate store system. The hours were added to the stock data product, and the orchestration rules excluded stores within an hour of closing.

**Outcome.** Lead time fell from about 52 to 24 hours, handoffs from 11 to 6 and sourcing %C&A; from 72% to 94%. Cancellations caused by unavailable stock fell from 6.5% to 2.1% of ship-from-store orders.

<a id="tbl-9-2"></a>



Table 9.2: Reference retailer value stream, process and organization facts

| Fact | Value |
|:---|:---|
| Value streams defined | 6 (acquire and engage customer, fulfil order, resolve customer issue, source product, replenish stock, onboard supplier) |
| “Fulfil order” stages | Capture order; promise and source; pick and pack; deliver or hand over; confirm and settle |
| Ship-from-store lead time before / after | about 52 h / 24 h |
| Process time | 21 minutes |
| Handoffs before / after | 11 / 6 |
| Sourcing %C&A; before / after | 72% / 94% |
| Orders needing manual sourcing correction (process mining) | 14% |
| Stock-related cancellations before / after | 6.5% / 2.1% |
| Level 3 processes with owners | about 190 |
| Units performing Order Management | 5; one cross-channel owner (head of customer operations) |
| Retailer’s own stores | 180 |



> [!NOTE]
>
> ### Review Checklist — Value Streams, Processes and Organization
>
> - Value streams are defined from stakeholders’ results, named in verb-noun form and independent of departments.
> - Each value stream stage has entrance and exit criteria and a value item.
> - Every stage is cross-mapped to the capabilities that enable it.
> - Value stream maps for strategic flows have measured lead time, process time and %C&A.;
> - The information and systems layer of each map is linked to the repository.
> - Future-state improvements are grouped into capability increments and placed on the roadmap.
> - The process architecture has defined levels, stable identifiers and owners at the chosen level.
> - Detailed process models are linked to the architecture model by identifier.
> - Process mining is used where event logs allow, and case identifiers are consistent across systems.
> - Organization units, roles and locations are modelled and linked to capabilities.
> - Capabilities performed by many units, or owned by none, have been reviewed.
> - Decision rights are recorded for contested cross-unit capabilities.
> - Key customer journeys are mapped with their behind-the-scenes layer and linked to value stream stages.
> - Omnichannel patterns are built on shared services for core information.

<a id="sec_9_7"></a>

## 9.7 Chapter Review

<a id="sec_9_7_1"></a>

### 9.7.1 Key Takeaways

- A value stream describes how value reaches a stakeholder end to end; cross-mapped to capabilities, it shows which capabilities each stage depends on.
- Map in detail only the streams on the critical path of a strategic goal or with known customer pain, and measure their flow (lead time, handoffs, %C&A;).
- Process architecture is kept at upper levels by architecture and in detail by process owners.
- Cross-unit capabilities need a clear owner, or projects end up deciding for them.
- Omnichannel consistency comes from shared services for core information with channel-specific front ends.

<a id="sec_9_7_2"></a>

### 9.7.2 Review Questions

1.  How do business architecture value streams and lean value stream maps differ, and when is each used (<a href="#sec-value-streams">Section 9.1</a>)?
2.  Which value streams deserve detailed mapping, and which flow measures show where time is lost (<a href="#sec-value-stream-mapping">Section 9.2</a>)?
3.  Who should own a capability that several business units use (<a href="#sec-organization-mapping">Section 9.4</a>)?
4.  What are the ways to achieve consistency across channels, and what does each cost (<a href="#sec-customer-journeys">Section 9.5</a>)?
5.  In the “Fulfil order” example, why would more picking staff not have helped, and what did the store opening hours teach the team after go-live (<a href="#sec-value-stream-worked-example">Section 9.6</a>)?

<a id="sec_9_8"></a>

## 9.8 Further Reading

<!-- library:further-reading ch09 -->

- Business Architecture Guild. *A Guide to the Business Architecture Body of Knowledge (BIZBOK Guide)*. Value streams, stages and cross-mapping to capabilities.
- The Open Group. *TOGAF Series Guide: Value Streams*. The TOGAF Standard, 10th Edition. Value streams in the context of the TOGAF Standard.
- Martin, K. and Osterling, M. *Value Stream Mapping*. McGraw-Hill, 2013. Mapping and improving the flow of work.
- Kersten, M. *Project to Product*. IT Revolution, 2018. Flow metrics for technology value streams.
- van der Aalst, W. M. P. *Process Mining: Data Science in Action*, 2nd ed. Springer, 2016. Discovering and checking processes from event logs.
- APQC. *Process Classification Framework*, cross-industry and retail versions. Reference structure for process architecture.
- Object Management Group. *Business Process Model and Notation (BPMN)*. The process modelling notation.
- Object Management Group. *Decision Model and Notation (DMN)*. The decision modelling notation.
- The Open Group. *ArchiMate 3.2 Specification*. 2022. Business processes, actors, roles and value streams.

<!-- /library -->

---

← [8. Business Capability Modelling](ch08-business-capability-modelling.md) · [Contents](../../README.md) · [10. Enterprise Information and Data Architecture](ch10-enterprise-information-and-data-architecture.md) →
