← [6. Enterprise Principles, Policies and Standards](ch06-enterprise-principles-policies-and-standards.md) · [Contents](../../README.md) · [8. Business Capability Modelling](ch08-business-capability-modelling.md) →

<a id="sec-strategy-business-motivation"></a>

# 7. Strategy and Business Motivation

Enterprise architecture exists to help an enterprise carry out its strategy, so it must start from that strategy: what the enterprise is trying to achieve, why, against which forces and with which choices. Strategies are often expressed as ambitions and slogans that do not say what must change. The architect’s contribution is to make strategy explicit enough to act on — to model the drivers, goals and outcomes, to analyse the business model and the ecosystem, to apply analysis techniques that expose choices, and to translate the result into an architecture vision that stakeholders agree to. This chapter opens Part II, on strategy and business architecture; capabilities, value streams and information, which build on it, follow in Chapters <a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">8</a> to 10.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A new strategy has been approved and the enterprise must decide what it means for its architecture.
> - Initiatives cannot be traced to strategic goals, or goals cannot be traced to initiatives.
> - Strategic statements are ambitious but do not say which choices have been made.
> - A major programme needs an architecture vision and sponsor agreement before planning starts.
> - The enterprise is reconsidering its business model, channels or partners.

> [!TIP]
>
> ### Key Takeaway
>
> Treat strategy as a set of choices that must be made explicit, not as a slogan to be decorated. Model the drivers, goals and outcomes, test them against the business model and the evolution of each component, and turn them into an architecture vision that a sponsor approves and that later decisions can cite.

<a id="sec-strategy-to-architecture"></a>

## 7.1 From Strategy to Architecture

Strategy and architecture are connected by a chain of translation: from the diagnosis of the situation, through the choices made, to objectives, capabilities, target states and investments. This section explains what good strategy contains, the architect’s role in the chain and the most common ways the chain breaks. <a href="#fig-7-1">Figure 7.1</a> shows the chain from strategic diagnosis to roadmap.



<a id="fig-7-1"></a>

![The chain from strategic diagnosis to roadmap](../../assets/diagrams/rendered/ch07-strategy-to-architecture.png)

*Figure 7.1: The chain from strategic diagnosis to roadmap*



<a id="sec_7_1_1"></a>

### 7.1.1 What Good Strategy Contains

**Definition.** Richard Rumelt, in *Good Strategy/Bad Strategy*, describes the kernel of a good strategy as three elements: a diagnosis that defines the challenge, a guiding policy that sets the approach to dealing with it, and coherent actions that carry out the policy.

**Purpose.** The kernel distinguishes strategy from goals and aspirations. “Become the customer’s favourite retailer” is an aspiration; a diagnosis of why customers leave, a policy of competing on delivery reliability and the actions that implement it are a strategy.

**What it includes.** The diagnosis: the forces at work, the critical obstacles and the enterprise’s position. The guiding policy: the choices that focus effort and rule out alternatives. Coherent actions: resource commitments that reinforce one another. Rumelt’s signs of bad strategy — fluff, failure to face the challenge, mistaking goals for strategy and bad objectives — give a checklist for reading strategic documents.

**Why it is needed.** Architects receive strategies in many forms. Recognizing which parts are diagnosis, which are choices and which are only aspirations tells them where they can act directly and where they must ask for the missing choices before designing anything.

<a id="sec_7_1_2"></a>

### 7.1.2 The Architect’s Role in Strategy

**Definition.** The architect’s role in strategy is to inform strategic choices with knowledge of the enterprise’s capabilities, systems and constraints, and to translate the choices into architecture.

**Purpose.** Strategy formed without architecture knowledge commits the enterprise to things it cannot deliver in time or at the expected cost; architecture formed without strategy optimizes for the wrong goals.

**What it includes.** Before strategy is set: providing facts on capability maturity, technology constraints, cost and risk; exploring the feasibility of options. After it is set: modelling drivers, goals and outcomes; identifying the capabilities and changes the strategy depends on; proposing the target state and roadmap; and reporting whether the architecture is moving the enterprise towards the strategy.

**Why it is needed.** Enterprises in which architects are only consulted after strategy is set find that major strategic choices — entering a channel, acquiring a company, adopting a platform — were made without knowledge of their architectural cost. Being present earlier is one of the main sources of value the practice can offer, as <a href="ch01-enterprise-architecture-foundations.md#sec-enterprise-architecture-foundations">Chapter 1</a> explains.

<a id="sec_7_1_3"></a>

### 7.1.3 Strategy Horizons and Cadence

**Definition.** Strategy horizons are the time frames over which an enterprise plans — for example, a multi-year strategic plan, a yearly plan and quarterly objectives — and the cadence is the rhythm at which each is reviewed.

**Purpose.** Aligning the architecture’s planning cycles with the strategy’s horizons ensures that architecture work is ready when strategic decisions are taken.

**What it includes.** A multi-year horizon for the target state, typically three to five years. A yearly horizon for the roadmap and investment plan. A quarterly horizon for objectives, often expressed as objectives and key results (OKRs). A calendar showing when strategy, budget and portfolio decisions are made, and when the corresponding architecture outputs must be ready.

**Why it is needed.** A capability assessment delivered after the budget has been set influences nothing. Synchronizing calendars is unglamorous work, but it decides whether architecture affects investment.

<a id="sec_7_1_4"></a>

### 7.1.4 Where the Chain Breaks

**Definition.** Breaks in the strategy-to-architecture chain are the points where strategic intent is lost: unclear choices, goals without measures, capabilities not linked to goals and investments not linked to capabilities.

**Purpose.** Knowing the usual breaks lets the architect check for them and repair them early.

**What it includes.** Typical breaks: a strategy with goals but no guiding policy, so every initiative claims alignment; goals without measures, so progress cannot be shown; capability targets set without reference to goals; portfolios funded by department rather than by goal; and no feedback from results to strategy. A traceability view in the repository that shows each link and its gaps.

**Why it is needed.** Most enterprises believe their initiatives are aligned with strategy because every business case says so. A traceable chain shows which ones actually are.

<a id="sec_7_1_5"></a>

### 7.1.5 Strategic Themes and Investment Themes

**Definition.** Strategic themes are a small number of named areas of focus that group goals and outcomes — such as “unified commerce” or “operational resilience” — and investment themes allocate a share of the change budget to each.

**Purpose.** Themes give the portfolio a structure that mirrors the strategy, so that investment can be compared with intent and imbalances can be seen.

**What it includes.** Three to six themes, each with its goals, outcomes and sponsor. A target share of the change budget per theme, including a share for keeping the lights on and for reducing technical debt. A view of the portfolio by theme, showing planned and actual spend. Links from initiatives to themes in the repository and the portfolio tool.

**Why it is needed.** Without themes, the portfolio is a list of initiatives sorted by department, and nobody can say whether the investment reflects the strategy. Themes make the comparison simple enough to discuss at executive level, and they connect directly to the lean portfolio management of <a href="ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-adjacent-frameworks">Chapter 4</a> and the investment management of <a href="ch17-investment-portfolio-and-value-management.md#sec-investment-value">Chapter 17</a>.

**Example.** The reference retailer’s three-year strategy — double online sales, unify the customer experience across channels and reduce IT cost per order — had goals but no explicit guiding policy. The chief architect asked the executive team which choices it had made, and two emerged in the discussion: compete on delivery reliability and stock availability rather than on price, and build only where the retailer differentiated. Both were written into the strategy document and became the basis for the retailer’s principles (<a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>).

> [!WARNING]
>
> ### Common Pitfall
>
> Aligning by assertion. Every business case contains a paragraph claiming strategic alignment, and the portfolio approves them all. Require each initiative to name the goal, the outcome measure and the capability it changes, and check the links in the repository.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how involved architecture is in strategy formation.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Architecture contributes to strategy formation | Technology is central to the business model | Feasible strategies; requires credible, business-literate architects |
> | Architecture translates an approved strategy | Strategy function is strong and established | Clear roles; feasibility issues found later |
> | Architecture informs only through portfolio reviews | Early practice | Low effort; little strategic influence |

<a id="sec-motivation-modelling"></a>

## 7.2 Motivation Modelling: Drivers, Goals and Outcomes

Motivation modelling makes the reasons for change explicit and traceable. It records who cares about what, which forces drive change, what the enterprise wants to achieve and how it will know it has. This section explains the concepts, how to model them and how to connect them to the rest of the enterprise model. <a href="#fig-7-2">Figure 7.2</a> shows the motivation concepts and their relationships.



<a id="fig-7-2"></a>

![Motivation concepts and their relationships](../../assets/diagrams/rendered/ch07-motivation.png)

*Figure 7.2: Motivation concepts and their relationships*



<a id="sec_7_2_1"></a>

### 7.2.1 Motivation Concepts

**Definition.** Motivation concepts describe why the enterprise and its architecture are as they are or should change. The <span data-source="archimate-3-2">ArchiMate</span> motivation elements are stakeholder, driver, assessment, goal, outcome, principle, requirement, constraint, meaning and value; the Object Management Group’s Business Motivation Model (BMM) offers a related vocabulary of ends, means, influencers and assessments.

**Purpose.** The concepts give a consistent way to record and connect the reasons behind decisions, so that the effect of a change in the reasons — a new regulation, a revised goal — can be traced to the architecture.

**What it includes.** Stakeholders: individuals or groups with interests in the outcome. Drivers: internal or external forces that motivate change, such as a market shift or a regulation. Assessments: the result of analysing a driver, such as a strength, weakness, opportunity or threat. Goals: high-level statements of intent. Outcomes: measurable end results. Principles, requirements and constraints: the means by which outcomes are realized. Value: the worth an element provides to a stakeholder.

**Why it is needed.** Decisions recorded without their reasons cannot be revisited sensibly when the reasons change. Motivation models preserve the reasons in a form that can be queried.

<a id="sec_7_2_2"></a>

### 7.2.2 Goals, Objectives and Outcomes

**Definition.** A goal is a statement of intent without a specific measure; an objective or outcome adds a measure, a target and a date — for example, “online sales reach twice the baseline within three years”.

**Purpose.** Measurable outcomes let the enterprise know whether the architecture changes it funds are working, and let architects judge which capabilities matter most.

**What it includes.** For each goal, two to four outcomes with a metric, a baseline, a target and a date. Leading indicators that show progress before the final outcome is visible, such as the share of online orders fulfilled from store stock. An owner for each outcome. Links from outcomes to the capabilities they depend on (<a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">Chapter 8</a>).

**Why it is needed.** Goals without measures cannot be traced into capability targets or investment priorities. Outcomes with measures turn strategy into something that can be planned and tracked.

<a id="sec_7_2_3"></a>

### 7.2.3 Drivers and Assessments

**Definition.** Drivers are the forces that create a need for change, and assessments record what the enterprise concluded about each driver — often in the form of a SWOT or PESTLE analysis.

**Purpose.** Recording drivers and assessments shows why goals exist and helps distinguish goals that respond to lasting forces from those that reflect a passing concern.

**What it includes.** External drivers: market and customer trends, competitors, technology changes, regulation, economic conditions. Internal drivers: cost, performance problems, end of support for key systems, skills. For each driver, an assessment of its impact and urgency, and links to the goals it motivates. Periodic review, because drivers change faster than strategies.

**Why it is needed.** When a driver changes — a regulation is delayed, a competitor exits — the goals it motivated may no longer be urgent. Linked drivers make that visible.

<a id="sec_7_2_4"></a>

### 7.2.4 Connecting Motivation to the Enterprise Model

**Definition.** Connecting motivation to the enterprise model means linking goals and outcomes to the capabilities, value streams, requirements and initiatives that realize them, through the relationships of the metamodel (<a href="ch05-modelling-and-architecture-repository.md#sec-modelling-repository">Chapter 5</a>).

**Purpose.** It creates the traceability chain of <a href="#sec-strategy-to-architecture">Section 7.1</a> in the repository, so that alignment can be shown rather than asserted.

**What it includes.** Realization relationships from capabilities and initiatives to outcomes. Influence relationships between goals, to show which goals support or conflict with others. Views that show, for each goal, the capabilities, initiatives and measures involved, and for each initiative, the goals it serves. Rules that every initiative above a threshold must link to at least one outcome.

**Why it is needed.** A motivation model kept separate from the capability map and the portfolio is an academic exercise. Linked, it becomes the basis for prioritization and for reporting progress to executives.

**Example.** The reference retailer modelled six drivers: the shift of customers to online and marketplace channels, competitors’ faster delivery promises, the end of support for the ERP version in four years, the <span data-source="eu-directive-2022-2555">NIS2</span> continuity duties, the acquisition and cost pressure from energy and labour. The three goals were refined into nine outcomes, among them online sales at twice the baseline, 80% of online orders promised from a single view of stock, and IT cost per order reduced by 20%. Every initiative above the portfolio threshold had to link to one of the nine outcomes.

> [!WARNING]
>
> ### Common Pitfall
>
> Modelling motivation exhaustively. Teams record every stakeholder concern, driver and goal they hear, and the motivation model becomes too large to use. Model the drivers and outcomes that executives recognize and that initiatives must link to, and keep the rest in interview notes.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how formally to model motivation.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Motivation elements in the repository, linked to capabilities and initiatives | Repository in use; portfolio traceability required | Alignment queryable; needs maintenance when strategy changes |
> | Goal and outcome table in the strategy document | Early practice; no repository | Simple; traceability manual |
> | OKRs managed by the strategy office, referenced by architecture | OKR practice established | Uses existing measures; architecture links need agreement |

The business drivers behind a single solution and their translation into requirements are covered in the [*Solutions Architecture Handbook*, Section 1.1](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch01-architecture-requirements.md#sec_1_1).

<a id="sec-business-model-ecosystem"></a>

## 7.3 Business Model and Ecosystem Analysis

Strategy is pursued through a business model — how the enterprise creates, delivers and captures value — in an ecosystem of customers, partners, suppliers and competitors. Architects who understand both can see which parts of the enterprise create value and which only support it, and where partners rather than internal systems should do the work. <a href="#fig-7-3">Figure 7.3</a> shows the reference retailer’s ecosystem.



<a id="fig-7-3"></a>

![The reference retailer’s ecosystem](../../assets/diagrams/rendered/ch07-ecosystem.png)

*Figure 7.3: The reference retailer’s ecosystem*



<a id="sec_7_3_1"></a>

### 7.3.1 Business Model Canvas

**Definition.** The Business Model Canvas, introduced by Alexander Osterwalder and Yves Pigneur in *Business Model Generation*, describes a business model in nine building blocks: customer segments, value propositions, channels, customer relationships, revenue streams, key resources, key activities, key partnerships and cost structure.

**Purpose.** The canvas gives a one-page shared picture of how the enterprise makes money, which can be discussed with executives and compared across options.

**What it includes.** A canvas for the current business model and, where strategy changes it, for the target. The value proposition canvas, which details customer jobs, pains and gains against products and services. Links from key activities and key resources to capabilities, and from channels to value streams.

**Why it is needed.** Executives think in business models, not in capability maps. Starting from the canvas, and then showing which capabilities realize its key activities, lets architects join a strategic conversation in its own language.

<a id="sec_7_3_2"></a>

### 7.3.2 Ecosystem and Value Network Analysis

**Definition.** Ecosystem analysis maps the external parties with which the enterprise exchanges value — customers, suppliers, marketplaces, logistics and payment partners, regulators — and the flows of goods, information and money between them.

**Purpose.** It shows the enterprise’s dependence on partners, the opportunities for partners to perform activities the enterprise performs today, and the integration and data-sharing obligations that follow.

**What it includes.** An ecosystem map of parties and flows. For each partner, the value exchanged, the integration channel and the dependency level. Platform and marketplace dynamics, where the enterprise both sells through and competes with others. Links to the supplier inventory of <a href="ch05-modelling-and-architecture-repository.md#sec-modelling-repository">Chapter 5</a> and the integration architecture of <a href="ch12-enterprise-integration-and-api-strategy.md#sec-enterprise-integration-api">Chapter 12</a>.

**Why it is needed.** Many strategic moves — selling through marketplaces, outsourcing last-mile delivery, opening application programming interfaces to partners — are ecosystem moves with direct architectural consequences. Without an ecosystem view, they are treated as isolated projects.

<a id="sec_7_3_3"></a>

### 7.3.3 Operating Model Choices

**Definition.** An operating model describes how the enterprise organizes itself to deliver its business model: the degree of business process integration and standardization across units, as framed by Jeanne Ross, Peter Weill and David Robertson in *Enterprise Architecture as Strategy*.

**Purpose.** The operating model determines how much should be shared and standardized across business units, which is one of the most consequential inputs to enterprise architecture.

**What it includes.** The four archetypes: diversification (low integration, low standardization), coordination (high integration, low standardization), replication (low integration, high standardization) and unification (high integration, high standardization). The current and target position of each business unit. The implications for shared data, shared processes and shared platforms. The organizational side of the operating model is developed in <a href="ch20-operating-model-and-organization-design.md#sec-operating-model-organization">Chapter 20</a>.

**Why it is needed.** An architecture that standardizes processes for a diversified enterprise wastes money and meets resistance; one that leaves processes fragmented in a unification model fails the strategy. Making the choice explicit prevents both.

<a id="sec_7_3_4"></a>

### 7.3.4 Business Model Change and Its Architecture Implications

**Definition.** Business model change is a shift in one or more building blocks of the business model — a new channel, a subscription revenue stream, a new customer segment, a platform role — and its architecture implications are the capabilities, information and systems the change requires.

**Purpose.** Identifying the implications early lets the enterprise judge the true cost and time of a business model change and plan the architecture work before the commercial launch date is fixed.

**What it includes.** A comparison of current and target canvases. For each changed building block, the capabilities to create or strengthen, the information concepts added, the ecosystem partners involved and the systems affected. An estimate of effort and lead time, and the risks to existing operations.

**Why it is needed.** Business model changes are often announced before their architecture implications are known, and the delivery programme then inherits an impossible date. An early implications analysis gives the executive team a realistic basis for commitments.

<a id="sec_7_3_5"></a>

### 7.3.5 Value Propositions and Customer Journeys

**Definition.** A value proposition states why a customer segment should choose the enterprise; a customer journey describes the sequence of interactions through which a customer experiences it, across channels and over time.

**Purpose.** Journeys connect the business model to the enterprise’s operations: they show where the value proposition is delivered or broken, and which capabilities and systems each step depends on.

**What it includes.** For each key segment, the value proposition and the two or three journeys that matter most, such as ordering, delivery and returns. For each journey step: the channel, the customer’s expectation, the capability involved and the current pain points. Measures such as conversion, delivery promise accuracy and effort scores. Links from journey steps to value stream stages (<a href="ch09-value-streams-processes-and-organization.md#sec-value-streams-processes-organization">Chapter 9</a>) and capabilities (<a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">Chapter 8</a>).

**Why it is needed.** Executives describe strategy in terms of customer experience. Journeys translate that language into the capabilities and systems the architecture must change, and they reveal breaks between channels that no single department owns.

**Example.** The reference retailer’s canvas showed marketplaces in both the channels block and the competitor list. Ecosystem analysis showed that marketplace orders were captured by a separate connector (one of the four order capture applications of <a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">Chapter 8</a>) and fulfilled outside the main orchestration. Under the strategy, marketplace orders were to be fulfilled from the same stock view as online orders, which made marketplace integration part of the Order Orchestration increment rather than a separate project. The operating model was confirmed as coordination for stores and online — shared customer and order data with local store processes — and the acquired business was planned to move from diversification to coordination over the integration tranches.

<a id="sec_7_3_6"></a>

### 7.3.6 Assistants and Agents as Sales Channels

**Definition.** Assistants and agents as channels are the paths by which customers find, compare and buy products through AI assistants rather than through the enterprise’s own website or app.

**Purpose.** They let the architecture treat a shift in customer behaviour as a business model question, with owners and investments, rather than as a technical curiosity.

**What it includes.** Three stages, which arrive at different speeds. *Discovery*: an assistant answers “which waterproof jacket under 100 euros?” from what it finds on the web, and the customer may never see a search results page. *Comparison and recommendation*: the assistant reads product data, reviews and prices from several retailers. *Purchase*: an agent completes the order with the customer’s permission, through checkout protocols, which the *AI Systems Architecture Handbook* describes in [Section 8.2.6](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch08-integration-and-tool-architecture.md#sec_8_2_6) and the *Enterprise AI Governance Handbook* governs in [Section 19.4.6](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch19-enterprise-agent-architecture.md#sec_19_4_6).

The architecture consequences are concrete. Product data becomes a channel asset: complete, structured and machine-readable, with prices and stock that agree everywhere. A crawler policy decides which AI crawlers may read which content, and whether content is licensed; the *Security Architecture Handbook* treats the bot side in [Section 8.2.3](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch08-customer-and-partner-identity.md#sec_8_2_3). Measurement needs new signals, since a sale prepared by an assistant may arrive without a click. Customer relationships change, because the assistant, not the retailer, holds the conversation.

**Why it is needed.** Many strategy documents still mention AI only as an internal productivity tool. A shift in how customers discover products changes channel economics, marketing budgets and the value of product data. Without an owner, each department reacts alone: marketing buys tools, e-commerce blocks crawlers and nobody decides.

**Example.** The reference retailer’s e-commerce analytics showed referrals from AI assistants rising from almost nothing to a small but fast-growing share of new visitors during 2026. The architecture board assigned the channel to the e-commerce director, made product data quality a measured objective, and decided to allow the major assistants’ crawlers on product pages while keeping prices for logged-in customers and member offers closed.

> [!WARNING]
>
> ### Common Pitfall
>
> Analysing the enterprise in isolation. The architecture describes the enterprise’s own applications and processes in detail and treats partners as external boxes. Map the ecosystem flows and dependencies, because many strategic risks and opportunities lie in them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the operating model the architecture supports.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Unification | Units serve the same customers with the same processes | Maximum sharing and efficiency; low local flexibility |
> | Coordination | Shared customers and data, different local processes | Shared data platforms; process diversity remains |
> | Replication or diversification | Units are independent or franchised | Local autonomy; limited shared architecture beyond standards |

<a id="sec-strategic-analysis"></a>

## 7.4 Strategic Analysis Techniques, including Wardley Maps

Architects use analysis techniques to expose strategic choices that are implicit in the enterprise’s plans. This section covers Wardley mapping in depth, together with scenario planning, classic strategic analysis and the analysis of business goals as drivers of quality.



<a id="fig-7-4"></a>

![A simplified Wardley-style value chain for order fulfilment, labelled by evolution stage](../../assets/diagrams/rendered/ch07-wardley.png)

*Figure 7.4: A simplified Wardley-style value chain for order fulfilment, labelled by evolution stage*



A Wardley map shows which components are commodities and which differentiate the business. At solution level, the same distinction drives the choice to build, buy or compose a capability, which the *Solutions Architecture Handbook* treats in [Section 17.11](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch17-platform-architecture.md#sec_17_11).

<a id="sec_7_4_1"></a>

### 7.4.1 Wardley Maps

**Definition.** A Wardley map, developed by Simon Wardley, places the components needed to meet a user need along two axes: visibility to the user, in a value chain from the need downward, and evolution, from genesis through custom-built and product to commodity or utility.

**Purpose.** The map shows which components are novel and worth building, which are mature enough to buy or consume as a service, and how components will evolve, so that sourcing and investment choices match each component’s position.

**What it includes.** An anchor, usually a user need. A value chain of components that satisfy it. An evolution axis with four stages. Movement arrows that show expected evolution. Climatic patterns — forces that act on all maps, such as components evolving through supply and demand competition — and doctrine, principles that apply to most organizations, such as using appropriate methods for each stage.

**Why it is needed.** Architects frequently face build-or-buy questions with no shared basis for deciding. A map turns them into a visible discussion: building a commodity wastes money, and buying a component where the enterprise differentiates gives away its advantage.

<a id="sec_7_4_2"></a>

### 7.4.2 Using Wardley Maps in Architecture Decisions

**Definition.** Using Wardley maps in architecture means mapping a value chain for a strategic need, identifying each component’s stage and deriving sourcing, method and investment choices from it.

**Purpose.** It connects strategy to concrete choices about platforms, products and teams.

**What it includes.** Mapping with business and technology stakeholders together. Sourcing rules by stage: build in genesis and custom-built, buy products, consume commodities and utilities. Method rules by stage: exploratory methods for genesis, lean and agile for custom-built, more standardized practices for products and commodities. Identification of inertia — components the enterprise keeps building that the market has commoditized — and of opportunities to move components towards commodity to free resources.

**Why it is needed.** The “buy for parity, build for differentiation” principle of <a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a> needs a way to decide what is parity. Mapping gives it one.

<a id="sec_7_4_3"></a>

### 7.4.3 Scenario Planning

**Definition.** Scenario planning develops several plausible, internally consistent futures based on the most uncertain and most important drivers, and tests strategies and architectures against each.

**Purpose.** It makes the enterprise’s choices robust to uncertainty, rather than optimized for one forecast that is unlikely to occur exactly.

**What it includes.** Identification of key uncertainties, such as the pace of channel shift or the scope of a regulation. Two to four scenarios built from combinations of them. For each scenario, the implications for capabilities and the target state. Identification of “no regret” moves, which help in all scenarios, and of options that preserve flexibility, such as modular platforms or short contracts.

**Why it is needed.** Architecture decisions such as core platform replacement last longer than any forecast. Testing them against scenarios shows which are robust and which bet on a particular future.

<a id="sec_7_4_4"></a>

### 7.4.4 Classic Strategic Analysis and Business Goal Elicitation

**Definition.** Classic strategic analysis techniques include SWOT, PESTLE, Porter’s five forces and value chain analysis; business goal elicitation is the structured capture of the business goals that shape quality priorities, as described in *Software Architecture in Practice* by Len Bass, Paul Clements and Rick Kazman.

**Purpose.** These techniques provide shared, familiar ways to structure strategic information and to derive what the architecture must be good at.

**What it includes.** SWOT for internal strengths and weaknesses against external opportunities and threats; PESTLE for political, economic, social, technological, legal and environmental forces; five forces for competitive pressure; value chain analysis for where the enterprise adds value. Business goal elicitation that records each goal’s source, subject, object, environment, measure and value, and uses it to set quality priorities such as availability or time to market for the enterprise’s key systems.

Each classic technique answers a different question, and architects use them for different inputs, as the table shows.

<a id="tbl-7-1"></a>



Table 7.1: Classic strategy techniques and their use in architecture

| Technique | Question it answers | Typical use in architecture |
|:---|:---|:---|
| SWOT | Which internal strengths and weaknesses meet which external opportunities and threats? | Framing the architecture vision with the sponsor |
| PESTLE | Which political, economic, social, technological, legal and environmental forces act on the enterprise? | Finding drivers and constraints, such as regulation |
| Five forces | Where does competitive pressure come from? | Judging which capabilities must differentiate |
| Value chain analysis | Where does the enterprise add value? | Linking capabilities and investment to value |
| Business goal elicitation | Which measurable goals shape quality priorities? | Setting quality attributes for key systems |
| Wardley map | How evolved is each component that meets a user need? | Sourcing and method choices per component |
| Scenario planning | How do strategies hold up in different plausible futures? | Testing targets and roadmaps against uncertainty |



**Why it is needed.** Executives and strategy teams already use these techniques. Architects who build on them avoid introducing new vocabulary, and those who connect business goals to quality priorities give solution architects a firm basis for their trade-offs.

<a id="sec_7_4_5"></a>

### 7.4.5 Evaluating Strategic Options

**Definition.** Option evaluation compares alternative ways of achieving a strategic goal — for example, replacing a platform, extending it or partnering — against criteria derived from the outcomes, constraints and risks, before an architecture direction is chosen.

**Purpose.** It ensures that the direction recorded in the architecture vision was chosen, not assumed, and that the reasoning is available when circumstances change.

**What it includes.** Two to four options, including doing less. Criteria with weights agreed with the sponsor: contribution to outcomes, time to value, cost, risk, fit with principles and reversibility. Evidence for each rating, such as capability gaps, market analysis or the evolution stage of the components involved. Sensitivity checks against the scenarios of <a href="#sec_7_4_3">Section 7.4.3</a>. A recorded decision with the options rejected and why.

**Why it is needed.** Strategic architecture decisions are expensive to reverse. A transparent comparison makes them defensible, exposes hidden assumptions and lets the enterprise revisit the choice deliberately if a key assumption fails. <a href="ch17-investment-portfolio-and-value-management.md#sec-investment-value">Chapter 17</a> develops the financial side of the evaluation.

**Example.** The reference retailer’s chief architect and the head of e-commerce mapped the value chain for “reliable delivery of the order” (<a href="#fig-7-4">Figure 7.4</a>). Order orchestration and stock visibility were in the custom-built stage and differentiating, so the retailer kept building them. Payments and tax calculation were commodities and were consumed from providers; this confirmed the earlier decision to use an external payment provider and a tax calculation service. The checkout was custom-built but evolving towards product, so the team planned to review the market for checkout products before its next major redesign. Two scenarios — rapid and slow channel shift — showed that the orchestration investment was a no-regret move in both.

> [!WARNING]
>
> ### Common Pitfall
>
> Using analysis techniques as rituals. A SWOT is produced for every strategy, filled with generic statements, and never referenced again. Use each technique to answer a specific question, and record the decision it supported.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to decide sourcing for a component.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Build | Component in genesis or custom-built and differentiating | Control and advantage; cost and talent needed |
> | Buy and configure | Component is a mature product and not differentiating | Faster and cheaper; adapt processes to the product |
> | Consume as a service | Component is a commodity or utility | Lowest effort; dependence on provider terms |

<a id="sec-architecture-vision"></a>

## 7.5 Architecture Vision and Stakeholder Management

The architecture vision is the bridge between strategy and the detailed architecture work: a short, high-level description of the target, its value and its scope, agreed with the sponsor before detailed work begins. It corresponds to Phase A of the <span data-source="togaf-10-fundamental-content">TOGAF</span> Architecture Development Method. This section explains how to identify and manage stakeholders, write the vision and obtain agreement. <a href="#fig-7-5">Figure 7.5</a> shows the inputs and outputs of the architecture vision.



<a id="fig-7-5"></a>

![Inputs and outputs of the architecture vision](../../assets/diagrams/rendered/ch07-vision.png)

*Figure 7.5: Inputs and outputs of the architecture vision*



<a id="sec_7_5_1"></a>

### 7.5.1 Stakeholder Identification and Mapping

**Definition.** Stakeholder mapping identifies the people and groups affected by or able to affect an architecture effort, and classifies them by interest and influence to decide how to engage each.

**Purpose.** Architecture efforts fail more often for lack of support than for technical reasons. Mapping stakeholders shows whose support is needed, whose concerns must be addressed and who must only be kept informed.

**What it includes.** A list of stakeholders with their roles, concerns and current attitudes. An interest-influence grid with four engagement strategies: manage closely, keep satisfied, keep informed and monitor. The viewpoints each stakeholder needs (<a href="ch05-modelling-and-architecture-repository.md#sec-modelling-repository">Chapter 5</a>). An engagement plan with owners and timing.

**Why it is needed.** A vision that a powerful stakeholder learns about late is likely to be opposed, regardless of its merits. Early mapping avoids surprises.

<a id="sec_7_5_2"></a>

### 7.5.2 Business Scenarios

**Definition.** A business scenario, as described in the <span data-source="togaf-10-fundamental-content">TOGAF Standard</span>, is a structured description of a business problem, the environment in which it occurs, the people and systems involved and the desired outcome, used to derive architecture requirements.

**Purpose.** Scenarios make abstract goals concrete for stakeholders and architects, and expose requirements that statements of goals miss.

**What it includes.** The problem; the business and technical environment; the objectives and measures; the human and computer actors; the roles and responsibilities; and the refined outcome. A small number of scenarios that cover the main goals, such as “a customer orders online and collects in store the same day”.

**Why it is needed.** Executives agree readily to goals stated in general terms and disagree about what they mean in practice. Scenarios surface the disagreement before the architecture is designed.

<a id="sec_7_5_3"></a>

### 7.5.3 Writing the Architecture Vision

**Definition.** The architecture vision is a short document, typically a few pages, that states the problem, the goals and outcomes, a high-level sketch of the target state, the value expected, the scope, the key constraints and risks, and the approach to the next steps.

**Purpose.** It aligns the sponsor and key stakeholders on what the architecture effort will achieve and gives later decisions a reference point.

**What it includes.** A one-page summary for executives. A sketch of the target state in business terms, often a capability heat map and a high-level landscape. Value and benefits linked to outcomes. Scope, including what is explicitly out of scope. Constraints, assumptions and principles applied. Main risks and how they will be handled. The architecture brief that follows from it (<a href="ch02-enterprise-architecture-practice.md#sec-enterprise-architecture-practice">Chapter 2</a>), with plan and governance.

**Why it is needed.** Detailed architecture work started without an agreed vision tends to change direction repeatedly as stakeholders discover what they actually wanted. A short vision, agreed early, saves weeks.

<a id="sec_7_5_4"></a>

### 7.5.4 Obtaining and Maintaining Agreement

**Definition.** Agreement is the sponsor’s formal approval of the vision and the stakeholders’ acknowledgement of its scope, and maintenance is the ongoing engagement that keeps the agreement valid as circumstances change.

**Purpose.** Formal approval gives the architecture effort a mandate; maintained engagement keeps it from being undermined by changes nobody discussed.

**What it includes.** A review of the vision with each key stakeholder before the approval meeting. Approval recorded in the decision log. Regular, short updates to stakeholders on progress and changes. A rule that changes to scope or target are reapproved by the sponsor. Measures of stakeholder satisfaction at milestones.

**Why it is needed.** Agreement obtained once and never renewed decays as people change roles and priorities shift. Small, regular engagement is cheaper than recovering lost support.

**Example.** For the unified commerce programme, the reference retailer’s architects mapped 34 stakeholders. The chief operating officer, the head of e-commerce and the supply-chain director were in the “manage closely” quadrant; store managers’ representatives were moved there after the first interviews showed that store picking was the largest operational change. Three business scenarios — order online and collect in store, order online and ship from store, return an online order in store — anchored the vision, which ran to six pages and was approved by the chief operating officer as sponsor.

> [!WARNING]
>
> ### Common Pitfall
>
> A vision written for architects. The document is full of models and terminology, and the sponsor approves it without understanding it. Write the summary and the target sketch in business terms, and test them with a stakeholder who is not an architect.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the depth of the architecture vision.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Short vision (a few pages) with sponsor approval | Most programmes | Fast alignment; detail deferred to later phases |
> | Detailed vision with business case | Large investments needing board approval | Stronger basis for funding; takes longer |
> | Vision embedded in the architecture brief | Small initiatives | Minimal overhead; less visibility for stakeholders |

<a id="sec-strategy-worked-example"></a>

## 7.6 Worked Example — From Strategy to Architecture Vision at the Reference Retailer

*In practice:* When the reference retailer’s board approved its three-year strategy, the chief architect was asked to turn it into an architecture vision for the “unified commerce” programme within six weeks, in time for the yearly budget. The strategy document contained the three goals but few explicit choices, and the executives held different views of what “unified commerce” meant.

**Context and constraints.** About 150 applications, four order capture applications (<a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">Chapter 8</a>), an ERP approaching the end of support, an acquisition in progress and a regulation due within two years. Budget decisions were taken in the eighth week. The chief architect had two architects available for the work.

**Step 1 — Diagnosis and choices.** In interviews with the eight executives, the architects asked what the strategy ruled out. The answers produced the two guiding choices of <a href="#sec-strategy-to-architecture">Section 7.1</a> — compete on delivery reliability and stock availability, and build only where the retailer differentiated — which the chief executive confirmed in writing.

**Step 2 — Motivation model.** Six drivers, three goals and nine measurable outcomes were modelled in the repository and linked to the capability map. Five capabilities were found to be critical for the online sales goal.

**Step 3 — Business model and ecosystem.** The canvas and the ecosystem map showed that marketplace orders bypassed the main orchestration, and that last-mile partners received orders by three different channels. Both findings entered the scope.

**Step 4 — Wardley map and scenarios.** The order fulfilment map identified what to build and what to consume, and two channel-shift scenarios confirmed the orchestration investment as a no-regret move.

**Step 5 — Stakeholders and scenarios.** Thirty-four stakeholders were mapped, and three business scenarios were walked through with store, e-commerce and supply-chain managers.

**Step 6 — Vision and approval.** The six-page vision stated the target in business terms: one view of stock, one orchestration of all orders, consistent customer journeys across channels. It included a capability heat map, a high-level landscape, three transition steps and the main risks. The chief operating officer approved it in the sixth week.

**Alternatives considered.** The head of e-commerce proposed replacing the e-commerce platform first, as the most visible step towards unified commerce. The Wardley map and the outcome analysis showed that the storefront was not the constraint: orders were lost or delayed in orchestration and stock visibility. Replacing the storefront was moved to a later transition and reconsidered against the checkout’s evolution.

**Failure scenario.** The first draft of the vision used “unified commerce” without definition, and in the review the finance director understood it as a single e-commerce platform for both companies after the acquisition, with a much larger budget. The architects added a definition and an explicit out-of-scope list, and the misunderstanding was resolved before the budget meeting.

**Outcome.** The vision was approved in time for the budget, and the first year’s funding was allocated to the Order Orchestration increment, stock visibility and marketplace integration. In the following year, the outcome measures were reported quarterly against the vision.

<a id="tbl-7-2"></a>



Table 7.2: Reference retailer strategy and motivation facts

| Fact | Value |
|:---|:---|
| Guiding choices | Compete on delivery reliability and stock availability; build only where differentiating |
| Drivers modelled | 6 |
| Goals / measurable outcomes | 3 / 9 |
| Selected outcomes | Online sales twice baseline; 80% of online orders promised from one stock view; IT cost per order down 20% |
| Capabilities critical to the online sales goal | 5 |
| Stakeholders mapped | 34 |
| Business scenarios | 3 (click and collect, ship from store, return in store) |
| Architecture vision | 6 pages, approved in week 6 by the chief operating officer |
| Operating model | Coordination (stores and online); acquired business moving from diversification to coordination |



> [!NOTE]
>
> ### Review Checklist — Strategy and Business Motivation
>
> - The strategy’s diagnosis, guiding choices and coherent actions are identified, and missing choices have been requested.
> - Architecture planning cycles are aligned with the strategy, budget and portfolio calendar.
> - The chain from goals to outcomes, capabilities, initiatives and investments is traceable in the repository.
> - Each goal has measurable outcomes with baselines, targets, dates and owners.
> - Drivers and assessments are recorded and reviewed as conditions change.
> - Every initiative above the portfolio threshold links to at least one outcome.
> - The business model canvas links key activities and resources to capabilities.
> - The ecosystem map shows partners, flows and dependencies.
> - The operating model is stated, with its implications for shared data, processes and platforms.
> - Business model changes have an implications analysis before commercial dates are fixed.
> - Sourcing choices for strategic components are based on their evolution stage.
> - Major, long-lived decisions have been tested against scenarios.
> - Stakeholders are mapped by interest and influence, with an engagement plan.
> - The architecture vision is short, written in business terms and approved by the sponsor.

<a id="sec_7_7"></a>

## 7.7 Chapter Review

<a id="sec_7_7_1"></a>

### 7.7.1 Key Takeaways

- Architecture turns strategy into decisions: it can contribute to forming strategy, translate an approved one, or inform it only through portfolio reviews.
- Motivation modelling links drivers, goals and measurable outcomes to the capabilities and initiatives that serve them.
- The operating model (unification, coordination, replication or diversification) decides what the architecture must standardize and integrate.
- Strategic analysis techniques such as Wardley maps show which components differentiate the business and which should be bought or consumed as a service.
- An architecture vision is short, approved by the sponsor and written in terms its stakeholders understand; an undefined term in it will be read differently by each of them.

<a id="sec_7_7_2"></a>

### 7.7.2 Review Questions

1.  How involved should architecture be in forming strategy, and what changes when it only translates an approved strategy (<a href="#sec-strategy-to-architecture">Section 7.1</a>)?
2.  How are drivers, goals and outcomes modelled, and how do they link to capabilities and initiatives (<a href="#sec-motivation-modelling">Section 7.2</a>)?
3.  How does the choice between unification, coordination and replication shape the architecture an enterprise needs (<a href="#sec-business-model-ecosystem">Section 7.3</a>)?
4.  How does a Wardley map inform whether a component is built, bought or consumed as a service (<a href="#sec-strategic-analysis">Section 7.4</a>)?
5.  In the retailer example, why was replacing the e-commerce platform first rejected, and how did the undefined term “unified commerce” mislead the finance director (<a href="#sec-strategy-worked-example">Section 7.6</a>)?

<a id="sec_7_8"></a>

## 7.8 Further Reading

<!-- library:further-reading ch07 -->

- Rumelt, R. *Good Strategy/Bad Strategy: The Difference and Why It Matters*. Crown Business, 2011. The kernel of strategy.
- Osterwalder, A. and Pigneur, Y. *Business Model Generation*. Wiley, 2010. The Business Model Canvas.
- Wardley, S. *Wardley Maps*. Published online under a Creative Commons licence. Value chains, evolution, climatic patterns and doctrine.
- Ross, J. W., Weill, P. and Robertson, D. C. *Enterprise Architecture as Strategy*. Harvard Business School Press, 2006. Operating models and the foundation for execution.
- The Open Group. *ArchiMate 3.2 Specification*. 2022. Motivation and strategy elements.
- Object Management Group. *Business Motivation Model (BMM)*. Ends, means, influencers and assessments.
- The Open Group. *The TOGAF Standard, 10th Edition: Fundamental Content*. The Open Group, 2025. Phase A, stakeholder management and business scenarios.
- Bass, L., Clements, P. and Kazman, R. *Software Architecture in Practice*, 4th ed. Addison-Wesley,
  2021. Business goals and their influence on architecture.

<!-- /library -->

- *Solutions Architecture Handbook*, [Chapter 1](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch01-architecture-requirements.md): from business drivers to solution requirements.

---

← [6. Enterprise Principles, Policies and Standards](ch06-enterprise-principles-policies-and-standards.md) · [Contents](../../README.md) · [8. Business Capability Modelling](ch08-business-capability-modelling.md) →
