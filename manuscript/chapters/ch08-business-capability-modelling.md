← [7. Strategy and Business Motivation](ch07-strategy-and-business-motivation.md) · [Contents](../../README.md) · [9. Value Streams, Processes and Organization](ch09-value-streams-processes-and-organization.md) →

<a id="sec-business-capability-modelling"></a>

# 8. Business Capability Modelling

A business capability map describes what an enterprise must be able to do, independently of how it is organized, which processes it runs or which applications it uses today. Because that answer changes slowly, the map becomes the stable reference against which strategy, investment, applications, data and teams are compared. This chapter defines capabilities, shows how to build, assess and plan with a capability map, and connects the map to the domain models of software design.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Strategy is expressed in goals and initiatives, but nobody can say which parts of the business they change.
> - Investment requests, application inventories and organization charts use different vocabularies and cannot be compared.
> - Two business units, or an acquired company, claim to “do the same thing” in different ways.
> - A transformation, a merger or a platform programme needs a stable structure to plan against.

> [!TIP]
>
> ### Key Takeaway
>
> Model what the enterprise does, not how it does it today or who does it. A capability map with clear naming rules, a fixed decomposition depth and named owners becomes the shared key that links strategy, applications, information, cost and teams; a map built from the organization chart only repeats the problems it was meant to reveal.

<a id="sec-capabilities-processes-functions"></a>

## 8.1 Capabilities, Processes and Functions

Capability modelling only works when everyone agrees what a capability is not. Processes, functions, departments and applications all describe parts of the same business, but each answers a different question and changes at a different speed. This section separates them and shows why the capability is the element that the rest can be anchored to.



<a id="fig-8-1"></a>

![A capability and the elements that refer to it](../../assets/diagrams/rendered/ch08-capability-concepts.png)

*Figure 8.1: A capability and the elements that refer to it*



<a id="sec_8_1_1"></a>

### 8.1.1 What a Capability Describes

**Definition.** A capability describes *what* the enterprise is able to do, at a level of abstraction that ignores *how* the work is done, *who* does it and *with which* systems. It is expressed as a noun (“Inventory Management”), has an outcome (“accurate, available stock positions for every location”) and can be assessed for importance and maturity.

**Purpose.** The abstraction makes capabilities stable. A retailer has needed to manage orders since long before e-commerce and will need to after its next replatforming; the processes, teams and systems that perform order management will change several times in that period. A stable element is the only safe anchor for long-lived plans, budgets and portfolio views.

**What it includes.** Every capability combines four kinds of resource: people with skills and roles, processes and procedures, information, and technology. A capability is “mature” only when all four are adequate; buying a system does not create a capability if the process, skills and data are missing. A capability also has a business owner who is accountable for its performance, even when several units contribute to it.

**Why it is needed.** Strategies are usually written as goals and initiatives, and investment requests are written as projects. Neither says which part of the business they change, so overlaps and gaps between initiatives stay invisible. Expressing both in capabilities turns that question into a lookup.

<a id="sec_8_1_2"></a>

### 8.1.2 Capabilities and Processes

**Definition.** A business process is a sequence of activities, triggered by an event, that produces a result for a customer or for the enterprise. A capability is exercised by one or more processes; a process usually uses several capabilities along its path.

**Purpose.** Separating the two prevents the most frequent modelling error: a capability map that is really a high-level process model. Processes answer “how does the work flow?”, capabilities answer “what must we be able to do?”; both views are needed, and each is maintained by different people.

**What it includes.** A simple test distinguishes them. A process has a start, an end and an order of steps; a capability has none of these. “Handle a return” is a process that uses Customer Order Service, Returns Management, Inventory Management and Finance and Accounting. Process architecture, including process reference frameworks, is covered in <a href="ch09-value-streams-processes-and-organization.md#sec-value-streams-processes-organization">Chapter 9</a>; the capability map provides the vocabulary that process models refer to when they say which ability each step relies on.

**Why it is needed.** If processes are modelled as capabilities, the map changes whenever a process is redesigned, and a process improvement programme looks like a change to the enterprise’s abilities. Keeping them apart lets process teams optimize flow without destabilizing the reference that investment and portfolio decisions depend on.

<a id="sec_8_1_3"></a>

### 8.1.3 Capabilities, Functions, Organization and Applications

**Definition.** A business function is a grouping of activities by skill or discipline, often reflected in departments (“Finance”, “Logistics”). An organization unit is a part of the formal structure with a manager and a budget. An application is a software system that automates or supports part of the work.

**Purpose.** Each of these elements refers to capabilities but is not one. <a href="#fig-8-1">Figure 8.1</a> shows the relationships: processes exercise capabilities, organization units perform them, applications realize them, value-stream stages are enabled by them, and capabilities use information concepts. Mapping these relationships is what makes the capability map analytically useful.

**What it includes.** Functions and capabilities often share names at level 1 — “Finance and Accounting” can be both — and the overlap is harmless as long as the capability is defined by its outcome, not by the department. Organization mapping (<a href="ch09-value-streams-processes-and-organization.md#sec-value-streams-processes-organization">Chapter 9</a>) records which units perform which capabilities and reveals duplication across business units or acquired companies. Application mapping (<a href="ch11-application-portfolio-management.md#sec-application-portfolio-management">Chapter 11</a>) records which systems realize each capability and reveals redundancy and gaps in the portfolio. Information mapping (<a href="ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">Chapter 10</a>) records which information concepts each capability creates or uses and is the starting point for data ownership.

The concepts describe the same business from different angles, answer different questions and change at different speeds, as the table shows.

<a id="tbl-8-1"></a>



Table 8.1: Capability and related concepts compared

| Concept | Question it answers | Changes when | Example |
|:---|:---|:---|:---|
| Capability | What can the enterprise do? | The business model or strategy changes | Order Orchestration |
| Process | How, and in which order, is the work done? | Ways of working are improved | Handle a return |
| Function | Which skills or disciplines group the work? | Rarely; it follows professional disciplines | Finance and Accounting |
| Organization unit | Who is accountable for the work? | The enterprise reorganizes | The logistics department |
| Application | Which system supports the work? | Systems are replaced or consolidated | The order management system |



**Why it is needed.** Without explicit relationships, the map is a picture. With them, it answers questions that nothing else in the enterprise answers cheaply: which capabilities have no system support, which are realized by four overlapping applications, which are performed by three units in three different ways, and which strategic goal depends on a capability rated as immature.

<a id="sec_8_1_4"></a>

### 8.1.4 Capability Types and Tiers

**Definition.** Capability types classify capabilities by their role in the enterprise, typically strategic, core or customer-facing, and supporting. Some methods add a classification by differentiation, such as differentiating, competitive parity and commodity.

**Purpose.** Types guide layout and attention; differentiation guides investment and sourcing. A differentiating capability deserves custom investment and close control, while a commodity capability is a candidate for standard software, shared services or outsourcing.

**What it includes.** Keep the two classifications separate. The type is a stable property used for the layout of the map (<a href="#sec_8_2_3">Section 8.2.3</a>); differentiation is an assessment that can change with strategy and is recorded with importance and maturity (<a href="#sec-capability-assessment">Section 8.3</a>). Mark differentiation with the business, not for it: architects can propose, but executives must agree which few capabilities make the enterprise different, otherwise every leader rates their own area as differentiating. Software design uses a closely related classification of subdomains as core, supporting and generic; <a href="#sec-capabilities-domains">Section 8.5</a> shows how the two connect.

**Why it is needed.** Treating every capability as equally important spreads investment thinly and leads to custom builds of commodity functions. An agreed differentiation classification is one of the most useful outcomes of capability modelling, because it turns sourcing debates into a consistent rule.

**Example.** The reference retailer classified 64 level 2 capabilities. Executives agreed that only five were differentiating: Assortment Planning, Pricing and Promotion, Order Orchestration across channels, Customer Insight and Last-Mile Fulfilment. Finance and Accounting, Workforce Management and most of Information and Technology Management were rated commodity. The rule that followed was simple: commodity capabilities are realized with standard software configured as delivered, and any request to customize one needs a dispensation from the architecture board.

> [!WARNING]
>
> ### Common Pitfall
>
> Naming capabilities after systems or processes because those are the words people use every day. “ERP Order Entry” and “Process online orders” both look like capabilities in a workshop, but the first disappears when the ERP is retired and the second describes one channel’s steps. Rename them to the ability they stand for — Order Capture — and record the system and the process as relationships, not as names.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how much to classify capabilities.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Type only (strategic, core, supporting) | The map is new and its first use is communication | Quick agreement and a readable layout; no guidance for sourcing or investment |
> | Type plus differentiation | Investment, sourcing or platform decisions depend on the map | Clear sourcing rules; needs executive agreement and periodic review |
> | Full assessment per capability | Capability-based planning drives the portfolio | Strongest decision support; highest effort to keep the ratings current |

<a id="sec-building-a-capability-map"></a>

## 8.2 Building a Capability Map

Building a capability map is a modelling exercise with clear rules, not a brainstorming session. The map has to be stable enough to plan against for several years and precise enough that two people classify the same application, cost or initiative under the same capability. This section covers the rules that make a map usable, the sources it is built from, how it is structured and how it is kept alive.



<a id="fig-8-2"></a>

![Capability levels and the elements a capability links together](../../assets/diagrams/rendered/ch08-capability-levels.png)

*Figure 8.2: Capability levels and the elements a capability links together*



<a id="sec_8_2_1"></a>

### 8.2.1 Scope, Levels and Naming Rules

**Definition.** A business capability is an ability that the enterprise has, or obtains from partners, to achieve a specific outcome, such as “Order Management” or “Supplier Management”. A capability map is a hierarchy of such capabilities, usually two or three levels deep, covering the whole scope of the enterprise or of one business domain.

**Purpose.** Naming and level rules make the map consistent: every capability means one thing, sits in one place and is decomposed in the same way as its siblings. Without them, the map becomes a list of mixed concepts — departments, systems, projects and processes — that cannot be compared or heat-mapped.

**What it includes.** A scope statement that says which legal entities, business units and channels the map covers. Level definitions: level 1 for the ten to twenty broad areas that summarize the whole enterprise on one page, level 2 for the capabilities that strategy and investment usually target, and level 3 only where a decision needs that resolution. Naming rules: a noun or noun phrase that names the ability (“Order Orchestration”), never a verb phrase that names an activity (“Process orders”), a department (“Order Desk”), a system (“ERP Sales Module”) or a project (“Order Replatforming”). A one-sentence definition per capability that states its outcome and its boundary with its neighbours. Three structural rules: each capability appears exactly once; a parent is fully described by its children, with no orphan gap; and siblings are mutually exclusive, so an application or cost can be assigned without debate.

**Why it is needed.** The value of the map lies in what it connects. <a href="#fig-8-2">Figure 8.2</a> shows a level 2 capability linked to the value stage it enables, the applications that realize it and the information it uses; those links only hold if the capability has one meaning and one place. When naming slips into departments or systems, the map changes with every reorganization or replacement and loses its role as the stable reference.

<a id="sec_8_2_2"></a>

### 8.2.2 Sources and Elicitation

**Definition.** Elicitation is the work of collecting candidate capabilities from existing material and from the people who run the business, and then normalizing them into a draft map.

**Purpose.** A map built only by architects is not trusted; a map built only from workshops is inconsistent. Combining documentary sources with a small number of facilitated sessions produces a draft that both reflects the business and follows the modelling rules.

**What it includes.** Documentary sources: the strategy and its stated goals; the business model; annual reports and regulatory filings, which describe what the enterprise is accountable for; process inventories; product and service catalogues; and the application inventory, read for the functions it supports rather than for the system names. Reference models: an industry reference model or a generic cross-industry capability model gives a starting structure and a vocabulary, which is then tailored rather than adopted wholesale. Interviews and workshops: short sessions with the leaders of each business area to test the draft, rename capabilities in the business’s own language and find what the documents missed. Normalization: the architect merges duplicates, splits mixed concepts, removes organizational and technical names and writes definitions. The *Software Architecture Handbook* uses collaborative modelling techniques such as event storming to discover a domain inside one system ([Software Architecture Handbook, Section 8.5](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch08-strategic-ddd.md#sec-collaborative-modeling)); at enterprise level the same facilitation skills serve a broader and slower-changing model.

**Why it is needed.** Business leaders recognize their own vocabulary and reject a map that sounds like a framework or a vendor catalogue. Starting from a reference model avoids an empty page; tailoring it with the business turns it into a model the business will use in its own decisions.

<a id="sec_8_2_3"></a>

### 8.2.3 Structuring the Map

**Definition.** Structuring decides how capabilities are grouped and laid out on the one-page view: which level 1 areas exist, how they are ordered and which visual categories distinguish them.

**Purpose.** A capability map is read before it is analysed. A layout that separates strategic, customer-facing and supporting capabilities lets executives find their area quickly and makes heat maps, investment overlays and ownership views legible at a glance.

**What it includes.** A common layout uses three bands. Strategic capabilities set direction and control the enterprise: strategy, risk, compliance, brand. Customer-facing and core capabilities create and deliver the value the enterprise is paid for: customer, product, pricing, order, inventory and fulfilment in a retailer. Supporting capabilities keep the enterprise running: finance, workforce, supplier management, information and technology. <a href="#fig-8-3">Figure 8.3</a> applies this layout to the reference retailer. The bands are a presentation choice, not a value judgement: a supporting capability can still be critical, and differentiation is assessed separately (<a href="#sec-capability-assessment">Section 8.3</a>). Order the core band to follow the main value stream from left to right, so that the map and the value stream view read in the same direction. Keep the level 1 view to one page, with level 2 inside each level 1 box; publish level 3 only on the detail page of the capability that needs it.



<a id="fig-8-3"></a>

![Level 1 capability map of the reference retailer](../../assets/diagrams/rendered/ch08-retail-capability-map.png)

*Figure 8.3: Level 1 capability map of the reference retailer*



**Why it is needed.** The same content in an unstructured list hides the pattern that matters: where investment, risk and duplication concentrate. A stable layout also makes successive versions of the map comparable, which is the basis of capability-based planning (<a href="#sec-capability-based-planning">Section 8.4</a>).

<a id="sec_8_2_4"></a>

### 8.2.4 Validating, Publishing and Maintaining the Map

**Definition.** Validation tests whether the draft map can classify real things without ambiguity. Publishing makes the approved version the reference that other artifacts must use. Maintenance keeps it current with an owner, a change process and a version history.

**Purpose.** A map that is never tested against real data looks complete and fails at its first use. A map without an owner and a change process drifts from the business or is quietly replaced by local copies.

**What it includes.** Validation by classification: map a sample of real items — fifty applications, the current investment portfolio, the top processes and one organizational unit — onto the draft and record every item that fits nowhere or fits twice; each one points to a missing, overlapping or badly defined capability. Validation by walkthrough: trace one value stream end to end and check that every stage is enabled by at least one capability. Publishing: store the approved map in the architecture repository as the controlled list of capabilities, with stable identifiers, definitions and owners, so that application fact sheets, business cases and roadmaps reference capability identifiers rather than free text; the repository is described in <a href="ch05-modelling-and-architecture-repository.md#sec-modelling-repository">Chapter 5</a>. Maintenance: one accountable business owner per level 1 capability, an architect as custodian of the model, a change request for any addition, split or merge, and a yearly review aligned with strategic planning. Changes are versioned so that historic heat maps and plans remain interpretable.

**Why it is needed.** The map earns its place when other processes depend on it: when the portfolio board asks “which capability does this investment improve?” and the answer is an identifier, and when the application inventory can report how many systems support each capability. That dependency only forms if the map is tested, controlled and owned.

**Example.** The reference retailer drafted its map from a cross-industry reference model, its annual report and its application inventory. Classification of 50 applications against the draft left six that fitted nowhere: they supported marketplace sales, which the draft had folded into “Order Management”. The team added “Channel and Marketplace Management” as a level 2 capability under “Customer Management”, wrote its boundary with “Order Capture” and reran the classification without gaps. The approved map was published with identifiers such as `CAP-ORD-02 Order Orchestration`, and the next quarterly portfolio review required every business case to cite at least one identifier.

> [!WARNING]
>
> ### Common Pitfall
>
> Copying the organization chart. A map whose level 1 boxes are the current departments and whose level 2 boxes are their teams looks familiar and is approved quickly, but it changes at every reorganization and hides the most important finding: the same capability performed by several units with different processes and systems. Check every level 1 name against the question “would this still exist if the organization were redrawn tomorrow?”

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to start the capability map.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Tailor an industry reference model | A credible model exists for the industry and comparison with peers or acquired companies matters | Fast, comparable start; vocabulary must be adapted or the business rejects it |
> | Tailor a generic cross-industry model | The enterprise spans industries or no industry model fits | Good structure for supporting capabilities; core capabilities need significant work |
> | Build from the enterprise’s own sources | The business model is unusual or the map serves one domain only | Strong ownership and fit; slower, and harder to compare with peers |

<a id="sec-capability-assessment"></a>

## 8.3 Capability Assessment and Heat Maps

A capability map becomes a decision tool when each capability carries an assessment: how important it is to the strategy, how well the enterprise performs it today and what it costs. Heat maps present those assessments on the map so that executives can see where attention and investment belong. This section covers the assessment dimensions, the method and the presentation.



<a id="fig-8-4"></a>

![Ratings behind the heat map of Order Management at level 2 in the reference retailer](../../assets/diagrams/rendered/ch08-heat-map.png)

*Figure 8.4: Ratings behind the heat map of Order Management at level 2 in the reference retailer*



<a id="sec_8_3_1"></a>

### 8.3.1 Assessment Dimensions

**Definition.** An assessment dimension is a property rated for every capability on a common scale. The usual dimensions are strategic importance, current maturity or performance, target maturity, and cost; optional dimensions include risk, differentiation and application health.

**Purpose.** Each dimension answers one question. Importance asks how much the strategy depends on the capability. Maturity asks how well the enterprise performs it today across people, process, information and technology. Target maturity asks what level the strategy needs. Cost asks what the enterprise spends on it. Combining them shows gaps and imbalances that no single dimension reveals.

**What it includes.** A small number of dimensions with written scales. A five-point maturity scale is common: 1, ad hoc and dependent on individuals; 2, repeatable within one unit; 3, defined and consistent across the enterprise; 4, measured and managed; 5, continuously improved. Importance can use three levels — high, medium, low — derived from the number and weight of strategic goals that depend on the capability. Cost needs a mapping of budgets, applications and staff to capabilities, which is only feasible once applications are classified (<a href="#sec_8_2_4">Section 8.2.4</a>).

**Why it is needed.** Without explicit dimensions, heat maps show opinions in colour. Written scales make ratings comparable across business areas and over time, and they make disagreements specific: two leaders who disagree about a “red” capability can compare evidence against the scale rather than argue about the colour.

<a id="sec_8_3_2"></a>

### 8.3.2 Assessing with Evidence

**Definition.** An evidence-based assessment rates each capability against its scale using facts that someone other than the owner can check: incidents, process measures, customer complaints, application health, audit findings and cost data.

**Purpose.** Self-assessment by capability owners is fast but biased: owners rate their own area either too high, to avoid scrutiny, or too low, to attract investment. Evidence and calibration keep the ratings comparable.

**What it includes.** For each capability, a short assessment record: the rating per dimension, the evidence behind it, the assessor, the date and the main issues. A calibration session in which owners present their ratings to peers and the architecture team, adjusting where the evidence does not support the rating. Explicit treatment of uncertainty: mark ratings with low confidence instead of guessing. A repeat cycle, usually yearly with strategy and after major events such as an acquisition.

**Why it is needed.** Heat maps influence funding. A map rated without evidence rewards the most persuasive owner, and once that becomes visible the business stops trusting the map. Evidence costs more at the first assessment and much less in every later argument.

<a id="sec_8_3_3"></a>

### 8.3.3 Heat Maps and Overlays

**Definition.** A heat map is a capability map on which one dimension or a combination of dimensions is shown by colour, shading or annotation. An overlay adds another data set to the map, such as applications, investment, organization units or risks.

**Purpose.** Heat maps and overlays make patterns visible at the level executives decide: where the gap between importance and maturity is largest, where spending is concentrated on low-importance capabilities, and where several applications or units overlap on one capability.

**What it includes.** A gap heat map that colours capabilities by the difference between target and current maturity, weighted by importance; <a href="#fig-8-4">Figure 8.4</a> shows the annotations behind such a view for Order Management, where Order Orchestration combines high importance with the lowest maturity. A cost overlay that shows spending per capability against importance. An application overlay that shows the number and health of applications per capability. An investment overlay that shows which current initiatives touch which capabilities. Use a colour-blind-safe palette and always include a legend with the scale; in print, add the rating as text, as in the figure.

**Why it is needed.** The same data in a spreadsheet hides its pattern. A one-page heat map lets a board see in minutes that most of the change budget is going to capabilities rated as commodity, or that the capability behind its main goal has no planned investment.

<a id="sec_8_3_4"></a>

### 8.3.4 Using Assessment Results

**Definition.** Using results means converting the assessment into decisions: which capabilities to invest in, which to sustain, which to standardize or source externally and which to leave alone.

**Purpose.** An assessment that ends as a slide changes nothing. Linking it to the portfolio, sourcing and roadmap processes is what justifies its cost.

**What it includes.** A simple decision rule agreed with the portfolio board: invest where importance is high and the gap is large; sustain where importance and maturity are both high; standardize or outsource where the capability is a commodity and cost is high; tolerate where importance and cost are both low. The rule feeds capability-based planning (<a href="#sec-capability-based-planning">Section 8.4</a>), investment prioritization (<a href="ch17-investment-portfolio-and-value-management.md#sec-investment-value">Chapter 17</a>) and application rationalization (<a href="ch11-application-portfolio-management.md#sec-application-portfolio-management">Chapter 11</a>). Publish the assessment with its date and evidence so that later decisions can be traced back to it.

**Why it is needed.** Decision rules make the link between assessment and investment repeatable. They also protect the assessment from becoming a negotiation: if the rule is agreed before the ratings, owners have less reason to adjust ratings to influence the outcome.

**Example.** In the reference retailer, the gap heat map showed that Order Orchestration combined high importance with maturity 1: sourcing decisions were coded inside the ERP, each channel had its own rules and store stock could not be promised to online customers. Order Capture had maturity 2 because four applications validated orders differently. The cost overlay showed that 22% of application spending in Order Management went to maintaining the four capture applications. The board applied its rule: invest in Order Orchestration and consolidate Order Capture, and accept current maturity in Returns Management for two more years.

> [!WARNING]
>
> ### Common Pitfall
>
> Turning the heat map into a traffic light of satisfaction. When colours reflect how owners feel about their area, every map is mostly amber and nothing changes. Colour the map only by defined dimensions with evidence, and keep “red” for capabilities whose gap matters to the strategy, not for every capability that is imperfect.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the depth of capability assessment.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Workshop rating by owners | First cycle, low data availability, need for quick orientation | Fast and engaging; biased and hard to compare over time |
> | Rating with evidence and calibration | Ratings will influence investment | Comparable, defensible ratings; requires data collection and a calibration session |
> | Measured capability indicators | Capabilities have operational measures and the assessment repeats often | Objective trends; needs measurement infrastructure and careful choice of indicators |

<a id="sec-capability-based-planning"></a>

## 8.4 Capability-Based Planning

Capability-based planning organizes change around the capabilities the strategy needs rather than around projects or systems. It connects the assessment of <a href="#sec-capability-assessment">Section 8.3</a> to roadmaps and investment, and keeps a programme focused on outcomes when its projects are delivered by many teams.



<a id="fig-8-5"></a>

![From strategic goal to capability increments and work packages](../../assets/diagrams/rendered/ch08-capability-planning.png)

*Figure 8.5: From strategic goal to capability increments and work packages*



<a id="sec_8_4_1"></a>

### 8.4.1 From Goals to Target Capabilities

**Definition.** A target capability is a capability with a defined target maturity or performance level and a date by which the strategy needs it. Capability-based planning derives target capabilities from strategic goals and plans the changes needed to reach them.

**Purpose.** Goals such as “double online sales” do not say what must change. Translating each goal into the capabilities it depends on, and the level each must reach, gives architects and portfolio managers a common definition of “done” that does not depend on any particular project.

**What it includes.** For each strategic goal, the list of capabilities it depends on and the reason; for each such capability, the target maturity, the target date and the measures that will show the target has been reached. <a href="#fig-8-5">Figure 8.5</a> shows the flow from goal to measure. Goals and drivers are modelled in <a href="ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">Chapter 7</a>; this section starts from them.

**Why it is needed.** Without explicit targets, programmes measure progress by deliverables (systems installed, processes documented) and declare success while the capability is still immature. A target capability with a measure keeps the attention on the outcome.

<a id="sec_8_4_2"></a>

### 8.4.2 Capability Increments

**Definition.** A capability increment is a defined step in the maturity of a capability, delivered as a coordinated change across people, process, information and technology, with its own measurable result.

**Purpose.** Capabilities rarely jump from maturity 1 to 4 in one release. Planning in increments lets the enterprise realize value early, learn, and adjust the next increment, and it makes dependencies between capabilities explicit.

**What it includes.** For each increment: the capability, the before and after maturity, the changes in each of the four resource dimensions, the dependencies on other increments, the expected benefit and how it will be measured. Increments are then grouped into work packages and transition architectures, which are covered in <a href="ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">Chapter 16</a>; capability-based planning supplies the content, roadmapping supplies the sequence and the plateaus.

**Why it is needed.** Planning only the technology dimension is the most common cause of a system that is delivered but not used. Requiring every increment to describe the people, process and information changes makes that gap visible before funding is approved.

<a id="sec_8_4_3"></a>

### 8.4.3 Capability-Based Planning in the Portfolio

**Definition.** Portfolio integration means that investment proposals, prioritization and benefits tracking all refer to capabilities and their increments.

**Purpose.** When every proposal states which capability increment it delivers, the portfolio board can see overlaps, gaps and dependencies across proposals, and can compare proposals by their contribution to target capabilities rather than by the persuasiveness of their sponsors.

**What it includes.** A required field in business cases for the capability identifiers and increments a proposal addresses. A portfolio view per capability that lists funded, proposed and completed increments. A rule that two proposals addressing the same increment are merged or one is stopped. Benefits tracking per increment after delivery. Business cases and portfolio balancing are covered in <a href="ch17-investment-portfolio-and-value-management.md#sec-investment-value">Chapter 17</a>.

**Why it is needed.** Large enterprises routinely fund several initiatives that build the same capability in different units. Capability-based portfolio views are the cheapest way to find them before the money is spent.

**Example.** For the goal “double online sales in three years”, the reference retailer identified five dependent capabilities. Order Orchestration needed to move from maturity 1 to 3 within 18 months, because promising store stock to online customers was the largest expected source of additional sales. The first increment, “single sourcing decision for online orders”, combined a new orchestration service, a cross-channel sourcing policy owned by the supply-chain director, a stock availability data product with a 60-second freshness target, and training for store staff on picking online orders. Two proposals in the portfolio — a store app for online picking and an ERP enhancement for split shipments — were found to address the same increment and were merged.

> [!WARNING]
>
> ### Common Pitfall
>
> Using capability-based planning as a relabelling of the existing project list. Each project is given a capability identifier after it has been approved, and the planning cycle changes nothing. Require the capability increment and its measure before approval, and stop or merge proposals that do not map to a target capability.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how strongly to tie the portfolio to capabilities.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Capabilities as a reporting view | The portfolio process is mature and project-based funding will stay | Better visibility of overlaps; little influence on what is funded |
> | Capability increments required in business cases | Overlaps and unused deliveries are recurring problems | Comparable proposals and earlier merge decisions; more effort per proposal |
> | Funding allocated per capability or value stream | The enterprise moves to product or lean portfolio funding | Stable teams and outcome focus; requires a mature map and changes to finance processes |

<a id="sec-capabilities-domains"></a>

## 8.5 Capabilities, Domains and Bounded Contexts

Capabilities are an enterprise view of the business; bounded contexts are a software view of a model and its language. Connecting them lets enterprise plans flow into system design and lets design decisions be traced back to business priorities. This section shows how capabilities group into business domains, how domains relate to subdomains and bounded contexts, and where the mapping stops.



<a id="fig-8-6"></a>

![From capability map to domains, subdomains and bounded contexts](../../assets/diagrams/rendered/ch08-capabilities-domains.png)

*Figure 8.6: From capability map to domains, subdomains and bounded contexts*



<a id="sec_8_5_1"></a>

### 8.5.1 Business Domains

**Definition.** A business domain is a group of closely related capabilities that share information, expertise and a natural owner, such as “Commerce”, “Supply Chain” or “Finance”. Domains are the unit at which enterprises usually assign domain architects, product portfolios and, increasingly, data ownership.

**Purpose.** A capability map with 60 or more level 2 capabilities is too fine-grained for organization and ownership decisions. Grouping capabilities into a handful of domains gives a structure for federated architecture, product teams and data domains that still traces to the map.

**What it includes.** Each domain lists its capabilities, its business owner, its domain architect and its main information concepts. Domains follow capability cohesion, not the current organization: capabilities that exchange the most information and change together belong in the same domain. Level 1 capabilities are a good first approximation but not always the answer; the retailer placed Pricing and Promotion with Product and Assortment in a “Merchandising” domain because they share product data and decision cycles.

**Why it is needed.** Data ownership (<a href="ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">Chapter 10</a>), federated governance (<a href="ch18-enterprise-architecture-governance.md#sec-ea-governance">Chapter 18</a>) and team structures (<a href="ch20-operating-model-and-organization-design.md#sec-operating-model-organization">Chapter 20</a>) all need a business-aligned partition of the enterprise. Deriving it from the capability map keeps those three partitions consistent with each other.

<a id="sec_8_5_2"></a>

### 8.5.2 From Domains to Subdomains and Bounded Contexts

**Definition.** In domain-driven design, a subdomain is a part of the business problem space, classified as core, supporting or generic, and a bounded context is the boundary within which one software model and its language are consistent.

**Purpose.** Capability differentiation (<a href="#sec_8_1_4">Section 8.1.4</a>) and subdomain classification answer the same question at different levels: where does the enterprise compete, and where can it use standard solutions? Aligning them prevents an enterprise plan that calls a capability differentiating while the software team treats its subdomain as generic, or the reverse.

**What it includes.** <a href="#fig-8-6">Figure 8.6</a> shows the chain: the capability map groups into domains; within a domain, architects and software teams identify subdomains, using differentiating capabilities as strong candidates for core subdomains; bounded contexts implement one or more subdomains inside software; teams or products own them. The mapping is many-to-many at the lower levels — one bounded context can realize parts of several capabilities, and one capability can need several contexts — so record it as relationships in the repository rather than forcing one-to-one boundaries. How a software team finds and shapes bounded contexts is covered in depth in the *Software Architecture Handbook* ([Software Architecture Handbook, Section 8.3](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch08-strategic-ddd.md#sec-bounded-contexts)).

**Why it is needed.** Enterprise architects and software architects use different vocabularies for overlapping ideas. A recorded mapping between capabilities and bounded contexts lets a capability increment be traced to the contexts that must change, and lets a context boundary change be checked against the capabilities it affects.

<a id="sec_8_5_3"></a>

### 8.5.3 Limits of the Mapping

**Definition.** The limits of the mapping are the points at which capability boundaries stop being useful as software boundaries.

**Purpose.** Capabilities are deliberately stable and technology-free; bounded contexts follow models and language, which can differ inside one capability. Treating the capability map as a service decomposition produces services that are too coarse in some areas and too fine in others.

**What it includes.** Three rules. A capability is not automatically a service or an application: Order Capture in the retailer is realized by a checkout context, a store point-of-sale context and a marketplace integration context. One bounded context may support several capabilities when the model is genuinely shared, such as a pricing engine that serves Pricing and Promotion and Order Capture. The capability map guides priorities and ownership; the internal decomposition of a system remains a software architecture decision informed by the domain model, as described in the *Software Architecture Handbook* ([Software Architecture Handbook, Section 8.6](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch08-strategic-ddd.md#sec-contexts-to-architecture)).

**Why it is needed.** Mandating one service per capability is a recurring enterprise anti-pattern. It creates distributed systems shaped by a planning artifact rather than by the model, with the coupling costs that follow. Stating the limits keeps enterprise and software architects in their own decisions while sharing a vocabulary.

**Example.** The retailer’s Commerce domain contains Customer Management, Order Management and Channel and Marketplace Management. Order Orchestration, rated differentiating, became the core subdomain of the domain; its software team modelled it as one bounded context with its own sourcing rules and language. Order Capture was split across three contexts by channel, with one shared order validation policy published by Order Orchestration. Payment handling stayed a generic subdomain realized by the Payments service of the reference checkout, which in turn uses an external provider.

> [!WARNING]
>
> ### Common Pitfall
>
> Declaring that each level 2 capability will become one microservice. The decision looks tidy on the capability map and gives every capability a visible owner, but it ignores where models and language actually differ and produces chatty services around shared data. Use capabilities to decide priorities and ownership, and let bounded contexts decide service boundaries.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to relate capabilities to software boundaries.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Capabilities as planning view only | Software teams are mature in domain modelling | Free software decomposition; mapping to plans must be maintained separately |
> | Recorded many-to-many mapping | Capability-based planning drives software change | Traceable impact of plans on systems; requires repository discipline |
> | One service per capability | Rarely appropriate; small, stable capabilities with little shared data | Simple ownership; high risk of coupling and boundaries that do not follow the model |

<a id="sec-capability-modelling-worked-example"></a>

## 8.6 Worked Example — Building the Retailer’s Capability Map

*In practice:* The reference retailer had three views of itself that did not match. The strategy spoke of “unified commerce” and “doubling online sales”; the application inventory listed about 150 systems by name; and the organization chart had separate store, online and marketplace divisions. The board asked the enterprise architecture team where the online growth target would require investment, and nobody could answer with evidence.

**Context and constraints.** The team had six weeks before the annual planning cycle, two architects, one business analyst and access to the leaders of each division for two hours each. The map had to cover the whole retailer, including the marketplace business, but not the regional competitor that was being acquired; that company would be mapped onto the same structure after the deal closed (<a href="ch19-enterprise-transformation-and-modernization.md#sec-transformation-modernization">Chapter 19</a>). Every figure below is a fact of the reference scenario and is reused in later chapters.

**Step 1 — Draft from sources.** The team started from a generic cross-industry model and the retailer’s annual report, which together produced a draft of 14 level 1 and 71 level 2 capabilities. Each capability received a provisional identifier and a one-sentence definition.

**Step 2 — Workshops and normalization.** Four workshops with the leaders of commerce, supply chain, finance and technology renamed 18 capabilities into the retailer’s language, merged eight duplicates and split “Sales” into “Order Management” and “Customer Management”. Two proposed level 1 boxes, “E-commerce” and “Stores”, were rejected because they were channels, not abilities; their content was redistributed across Customer Management, Order Management and Fulfilment and Logistics.

**Step 3 — Validation by classification.** Classification of 50 applications found the marketplace gap described in <a href="#sec_8_2_4">Section 8.2.4</a> and three applications assigned to two capabilities, which led to sharper boundary definitions between “Order Capture” and “Order Orchestration”. A walkthrough of the “Fulfil order” value stream confirmed that every stage was enabled by at least one capability.

**Step 4 — Approval and publication.** The approved map had 12 level 1 and 64 level 2 capabilities (<a href="#fig-8-3">Figure 8.3</a>). “Order Management”, the capability that contains the retailer’s checkout, had five level 2 children: Order Capture, Order Orchestration, Returns Management, Order Payment Handling and Customer Order Service. Only Order Orchestration needed level 3, because the coming ERP retirement would move sourcing decisions out of the ERP. The map was loaded into the architecture repository with identifiers, definitions and owners.

**Step 5 — Assessment.** With all 150 applications classified, the team ran the first assessment (<a href="#sec-capability-assessment">Section 8.3</a>). The decisive facts were these: Order Capture was realized by four applications — the checkout, the store point-of-sale, a marketplace connector and a call-centre tool — each with its own validation rules; Order Orchestration was rated maturity 1 because sourcing logic was embedded in the ERP; and 22% of Order Management application spending went to the four capture applications.

**Alternatives considered.** The team considered starting from an industry reference model for retail. It rejected that option for the first version because the available models were strongest in store operations and weaker in marketplace and online fulfilment, and because comparison with peers was not an objective yet. The decision was recorded with a review date after the acquisition, when comparison with the acquired company would matter.

**Failure scenario.** Halfway through, the head of online sales asked for “Online Order Management” as a separate level 1 capability so that the online division would own it. Accepting would have duplicated Order Management by channel and hidden the very problem the board had asked about. The team showed the classification result — four capture applications for one ability — and the request was withdrawn in favour of a cross-channel owner for Order Management.

**Outcome.** The map answered the board’s question with evidence: online growth depended first on one order capture capability across channels and on a mature order orchestration capability outside the ERP. Those two capability increments became the first items of the retailer’s capability-based plan (<a href="#sec-capability-based-planning">Section 8.4</a>) and the starting point of the roadmap in <a href="ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">Chapter 16</a>.

<a id="tbl-8-2"></a>



Table 8.2: Reference retailer capability facts used in later chapters

| Fact | Value |
|:---|:---|
| Level 1 / level 2 capabilities | 12 / 64 |
| Differentiating level 2 capabilities | 5 |
| Applications classified | 150 |
| Applications realizing Order Capture | 4 |
| Order Orchestration maturity (current → target) | 1 → 3 within 18 months |
| Share of Order Management application spend on capture | 22% |



> [!NOTE]
>
> ### Review Checklist — Business Capability Modelling
>
> - The map has a written scope, level definitions and naming rules.
> - Capabilities are distinguished from processes, functions, organization units and applications.
> - Every capability has a stable identifier, a one-sentence definition and a named business owner.
> - No capability is named after a department, a channel, a system, a project or an activity.
> - Each capability appears once, siblings do not overlap and children fully describe their parent.
> - A sample of real applications, investments and processes has been classified without gaps or double assignments.
> - The level 1 view fits on one page and follows the main value stream in the core band.
> - Differentiation has been agreed with executives, not assigned by architects alone.
> - Assessment ratings use written scales and recorded evidence, with a date and an assessor.
> - Heat maps show defined dimensions with a legend and remain readable without colour.
> - Strategic goals are traced to target capabilities with target maturity, date and measure.
> - Capability increments describe changes to people, process, information and technology.
> - Business cases, application fact sheets and roadmaps cite capability identifiers.
> - The mapping between capabilities, domains and bounded contexts is recorded, and no rule forces one service per capability.
> - Changes to the map go through a change request and are versioned.

<a id="sec_8_7"></a>

## 8.7 Chapter Review

<a id="sec_8_7_1"></a>

### 8.7.1 Key Takeaways

- A capability is what the business does, independent of how, who or where; it differs from a process and from an organizational function.
- Start a capability map from a reference model or from the enterprise’s own sources, and keep one capability for one business ability, not one per channel or unit.
- Assessment and heat maps show where capability gaps limit strategy, with ratings backed by evidence and calibration.
- Capability-based planning ties the portfolio to the capability increments that strategy needs.
- Capabilities, domains and bounded contexts are related many-to-many; a capability is a planning view, not a service boundary.

<a id="sec_8_7_2"></a>

### 8.7.2 Review Questions

1.  How do capabilities differ from processes and functions, and how much should they be classified (<a href="#sec-capabilities-processes-functions">Section 8.1</a>)?
2.  Where should a capability map start, and what are the risks of tailoring an industry reference model (<a href="#sec-building-a-capability-map">Section 8.2</a>)?
3.  How deep should capability assessment go, and what makes a heat map credible (<a href="#sec-capability-assessment">Section 8.3</a>)?
4.  Why is “one service per capability” a weak way to relate capabilities to software boundaries (<a href="#sec-capabilities-domains">Section 8.5</a>)?
5.  In the retailer’s capability map, why was “Online Order Management” not accepted as a separate level 1 capability, and what did the map show the board (<a href="#sec-capability-modelling-worked-example">Section 8.6</a>)?

<a id="sec_8_8"></a>

## 8.8 Further Reading

<!-- library:further-reading ch08 -->

- Business Architecture Guild. *A Guide to the Business Architecture Body of Knowledge (BIZBOK Guide)*. Capability mapping rules, tiers and the relation between capabilities, value streams and information.
- The Open Group. *The TOGAF Standard, 10th Edition: Series Guides*. The Open Group, 2025. Business capabilities and business capability planning within the TOGAF Architecture Development Method.
- Ulrich, W. and McWhorter, N. *Business Architecture: The Art and Practice of Business Transformation*. Meghan-Kiffer Press, 2010. Capability mapping as the basis of business transformation.
- Kotusev, S. *The Practice of Enterprise Architecture: A Modern Approach to Business and IT Alignment*. SK Publishing, 2nd edition, 2021. Business capability models as one of the most widely used artifacts in real EA practices.
- The Open Group. *ArchiMate 3.2 Specification*. 2022. The capability element and its relationships to value streams, resources and behaviour.
- Khononov, V. *Learning Domain-Driven Design*. O’Reilly, 2022. Subdomains and their relation to business strategy, the counterpart of capabilities inside software design.

<!-- /library -->

- *Software Architecture Handbook*, [Chapter 8](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch08-strategic-ddd.md): subdomains and bounded contexts inside one system.

---

← [7. Strategy and Business Motivation](ch07-strategy-and-business-motivation.md) · [Contents](../../README.md) · [9. Value Streams, Processes and Organization](ch09-value-streams-processes-and-organization.md) →
