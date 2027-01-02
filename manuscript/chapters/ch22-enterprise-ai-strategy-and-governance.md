← [21. Measuring Enterprise Architecture](ch21-measuring-enterprise-architecture.md) · [Contents](../../README.md) · [23. Sustainable and Responsible Enterprise Architecture](ch23-sustainable-and-responsible-enterprise-architecture.md) →

<a id="sec-enterprise-ai"></a>

# 22. Enterprise AI Strategy and Governance

Artificial intelligence, and generative AI in particular, has moved from experiments in data science teams to a concern for every part of the enterprise. Employees use AI assistants, vendors embed models in their products, and business units launch use cases faster than any central team can review them. The questions this raises are enterprise questions: which capabilities AI should transform, which use cases deserve investment, how risks and regulation are governed, which shared platforms and data foundations are needed, and how the architecture practice itself should use AI. This chapter answers them. The architecture of a single AI solution and of model-backed components inside a system is covered in the companion books.

The AI trilogy develops the subject of this chapter in three books. The *Enterprise AI Governance Handbook* covers the enterprise level from [Section 1.1](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch01-enterprise-ai-foundations.md#sec-what-enterprise-ai-governance-covers). The *AI Systems Architecture Handbook* covers the design of one AI system from [Section 1.1](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch01-ai-systems-architecture-foundations.md#sec-what-ai-system-is-made-of). The *AI Software Engineering Handbook* covers the software and the work with coding agents from [Section 1.1](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch01-ai-software-engineering-foundations.md#sec-with-models-by-agents).

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Business units are launching AI use cases without a shared strategy or priorities.
> - The enterprise does not know how many AI systems it uses, including those embedded in purchased products.
> - Regulation such as the <span data-source="eu-regulation-2024-1689">EU AI Act</span> applies, and the enterprise must classify and govern its AI systems.
> - Several teams are building their own access to models, retrieval and evaluation.
> - Architects want to use AI in their own work without weakening the quality of decisions.

> [!TIP]
>
> ### Key Takeaway
>
> Tie AI strategy to business capabilities and outcomes, manage AI use cases as a portfolio with explicit value and risk, govern AI through an inventory, risk tiers and a management system aligned with recognized standards and regulation, provide shared AI platforms on governed data foundations, and use AI in the architecture practice as an assistant whose output architects verify.

<a id="sec-ai-strategy"></a>

## 22.1 AI Strategy and Capabilities

An enterprise AI strategy states where AI will create value, what the enterprise must build or acquire to realize it and how it will manage the risks. It is not a technology plan; it is part of business strategy, expressed through capabilities. <a href="#fig-22-1">Figure 22.1</a> traces the path from goals to AI-enabled capabilities and use cases.



<a id="fig-22-1"></a>

![From goals to AI-enabled capabilities and use cases](../../assets/diagrams/rendered/ch22-strategy.png)

*Figure 22.1: From goals to AI-enabled capabilities and use cases*



<a id="sec_22_1_1"></a>

### 22.1.1 What an Enterprise AI Strategy Is

**Definition.** An enterprise AI strategy is a set of decisions about how the enterprise will use AI to achieve its goals: where to apply it, how ambitious to be, what to build, buy or partner for, and how to govern it.

**Purpose.** It aligns the many AI initiatives across the enterprise with its strategy and prevents both paralysis and uncontrolled proliferation.

**What it includes.** The business goals AI will serve. Target capabilities and value streams. An ambition level, from efficiency in support functions to new products. Sourcing choices for models and platforms. Principles for responsible AI. The foundations needed: data, platforms, skills and governance. Measures of progress.

**Why it is needed.** Without a strategy, AI adoption is driven by vendor offers and enthusiasm. The result is many pilots, few scaled solutions, duplicated platforms and unmanaged risks. A strategy focuses investment where it matters.

<a id="sec_22_1_2"></a>

### 22.1.2 AI and the Capability Map

**Definition.** Capability-based AI planning uses the capability map (<a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">Chapter 8</a>) to identify where AI can improve or transform how the enterprise performs its capabilities.

**Purpose.** It expresses AI opportunities in business terms and connects them to strategic priorities.

**What it includes.** Assessment of each capability’s potential for AI: prediction, generation, classification, optimization or automation. Heat maps of AI potential and readiness. Links to differentiating capabilities, where AI may create advantage, and to parity capabilities, where purchased AI features may be enough. Identification of capabilities whose data is not yet ready.

**Why it is needed.** AI opportunities listed as technologies (“we need a chatbot”) are hard to prioritize. Expressed as capability improvements (“reduce effort in customer order service”), they can be compared with other investments and tied to outcomes.

<a id="sec_22_1_3"></a>

### 22.1.3 Build, Buy and Partner for AI

**Definition.** AI sourcing decisions determine whether the enterprise builds models or AI features itself, uses AI embedded in purchased products, consumes models through external services or partners with specialists.

**Purpose.** It applies the enterprise’s sourcing principles to AI, where the options and costs are changing rapidly.

**What it includes.** Use of AI features in SaaS products for parity capabilities. Use of external or open-weight foundation models through a shared platform for most generative use cases. Custom models or fine-tuning only where data or domain knowledge creates advantage. Criteria such as data sensitivity, cost, latency, portability and regulatory obligations. Exit plans for model providers.

**Why it is needed.** Building custom models for problems that purchased features solve wastes money; depending entirely on external providers for differentiating capabilities creates lock-in and exposes sensitive data. The principle “buy for parity, build for differentiation” (<a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>) applies, with extra attention to data and portability.

<a id="sec_22_1_4"></a>

### 22.1.4 Data Readiness

**Definition.** Data readiness is the degree to which the data an AI use case needs is available, of known quality, legally usable and accessible through governed channels.

**Purpose.** It identifies the foundations that must be built before AI use cases can succeed.

**What it includes.** Availability of data products for the relevant domains (<a href="ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">Chapter 10</a>). Data quality measures. Legal basis and consent for use in AI. Knowledge content, such as policies and product information, with owners and currency. Metadata and lineage. Access controls that the AI system can respect.

**Why it is needed.** Most AI initiatives that fail do so because of data, not models. A generative assistant answering from outdated or conflicting documents gives wrong answers with confidence. Data readiness assessment directs investment to the foundations that make AI reliable.

<a id="sec_22_1_5"></a>

### 22.1.5 AI Ambition and Pacing

**Definition.** AI ambition is the extent to which the enterprise intends to use AI to change its business, and pacing is the speed at which it moves, given its risk appetite, skills and foundations.

**Purpose.** It sets realistic expectations and prevents both over-reach and missed opportunity.

**What it includes.** Horizons such as productivity for employees, augmentation of existing processes, and new products or business models. Readiness criteria for moving between horizons. Alignment with the risk appetite approved by the board (<a href="ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">Chapter 15</a>). Experiments with clear stop criteria.

**Why it is needed.** AI hype pushes enterprises to promise transformation before they have the foundations, while caution can leave them behind competitors. An explicit ambition, reviewed as technology and regulation change, gives a defensible middle path.

<a id="sec_22_1_6"></a>

### 22.1.6 Skills and Organization for AI

**Definition.** AI organization design defines where AI skills sit, such as a central AI team, embedded specialists in domains or a platform team, and how the enterprise builds AI literacy.

**Purpose.** It ensures that the enterprise has the people to deliver and govern AI.

**What it includes.** A small central team for platforms, evaluation and governance. Data scientists and AI engineers embedded in product teams for differentiating use cases. AI literacy programmes for staff and leaders. Roles for AI product ownership and AI risk. Communities of practice across domains.

**Why it is needed.** Centralizing all AI work creates a bottleneck; decentralizing it fully creates inconsistent quality and duplicated platforms. A hub-and-spoke model, similar to the federated architecture practice (<a href="ch02-enterprise-architecture-practice.md#sec-enterprise-architecture-practice">Chapter 2</a>), balances speed and control.

**Example.** The reference retailer’s AI strategy focused on three capabilities: customer order service (generative assistants for customers and agents), demand forecasting and replenishment (prediction), and product content (generation of product descriptions in the PIM). AI features in SaaS products were accepted for parity capabilities such as finance and workforce scheduling, subject to governance.

> [!WARNING]
>
> ### Common Pitfall
>
> Pilot purgatory. The enterprise runs dozens of AI pilots, each with its own model access, data copy and evaluation, and few reach production because none was designed to scale. Choose fewer use cases tied to capabilities and outcomes, build them on shared platforms and decide early which to scale and which to stop.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose an AI sourcing posture for a capability.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | AI embedded in purchased products | Parity capability; vendor features are adequate | Fast; limited control and visibility of models |
> | Foundation models through a shared platform | Most generative use cases | Reuse and control; dependence on model providers |
> | Custom or fine-tuned models | Differentiating capability with proprietary data | Potential advantage; cost, skills and governance burden |

The *Solutions Architecture Handbook* describes AI architecture fundamentals for a solution in [Section 19.1](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch19-ai-and-machine-learning-architecture.md#sec_19_1).

<a id="sec-ai-portfolio"></a>

## 22.2 AI Use-Case Portfolio

AI use cases compete for the same funding, data and skills as other investments, and they carry distinctive risks. Managing them as a portfolio, with explicit value, feasibility and risk, keeps AI investment focused. <a href="#fig-22-2">Figure 22.2</a> shows the first year of the use-case portfolio.



<a id="fig-22-2"></a>

![AI use cases in the first year: proposed, funded and stopped after experiments](../../assets/diagrams/rendered/ch22-portfolio.png)

*Figure 22.2: AI use cases in the first year: proposed, funded and stopped after experiments*



<a id="sec_22_2_1"></a>

### 22.2.1 AI Inventory

**Definition.** An AI inventory is a register of all AI systems the enterprise develops, buys or uses, including AI features embedded in purchased products and AI tools used by employees.

**Purpose.** It provides the basis for governance, risk classification and regulatory compliance.

**What it includes.** For each AI system: purpose, owner, capability supported, model and provider, data used, users affected, risk tier, status and controls. Discovery through procurement, SaaS management (<a href="ch11-application-portfolio-management.md#sec-application-portfolio-management">Chapter 11</a>), network data and surveys. Links to applications in the architecture repository.

AI agents need further attributes, because they act rather than answer. For each agent the inventory records its level of autonomy, the tools and systems it can call, the identity and authority under which it acts, the human who approves its consequential actions, and the limits on what it may spend or change. An agent whose tools reach payments or customer data is tiered on those actions, not on the model it uses (<a href="#sec_22_3_4">Section 22.3.4</a>).

**Why it is needed.** Enterprises cannot govern what they do not know. Regulation such as the <span data-source="eu-regulation-2024-1689">EU AI Act</span> assigns obligations according to the role and risk of each AI system, which requires knowing which systems exist. Embedded AI in purchased products is the category most often missed.

<a id="sec_22_2_2"></a>

### 22.2.2 Use-Case Intake and Assessment

**Definition.** Use-case intake is the process by which proposed AI use cases are captured, described and assessed against value, feasibility and risk before investment.

**Purpose.** It filters ideas into a manageable portfolio and ensures that risks are considered from the start.

**What it includes.** A short intake form: problem, capability, expected benefit, users, data, autonomy level. Assessment of value, such as effort saved or revenue enabled. Feasibility: data readiness, technical maturity, integration effort. Risk tier (<a href="#sec-ai-governance">Section 22.3</a>). A decision to experiment, build, buy, defer or reject.

**Why it is needed.** Without a standard intake, the loudest proposals are funded and the riskiest are discovered late. A light, consistent intake process lets the enterprise compare use cases and move good ones quickly.

<a id="sec_22_2_3"></a>

### 22.2.3 Prioritization and Value

**Definition.** AI prioritization ranks use cases by expected value relative to cost and risk, considering also their contribution to shared foundations.

**Purpose.** It focuses scarce AI skills and budget on the use cases with the best return.

**What it includes.** Value estimates with ranges, recognizing uncertainty. Total cost, including model usage, evaluation, monitoring and human oversight. Reuse potential: use cases that build shared platforms or knowledge bases score higher. Mandatory items, such as removing prohibited uses. Integration with the enterprise portfolio process (<a href="ch17-investment-portfolio-and-value-management.md#sec-investment-value">Chapter 17</a>).

**Why it is needed.** AI use cases are often justified by impressive demonstrations rather than by measured value. Including operating costs, such as model usage at scale and human review, often changes the ranking significantly.

<a id="sec_22_2_4"></a>

### 22.2.4 Experimentation and Evaluation

**Definition.** AI experimentation tests a use case’s value and feasibility with real data and users before full investment, using defined evaluation criteria.

**Purpose.** It reduces the risk of scaling use cases that do not work well enough.

**What it includes.** Hypotheses and success criteria agreed before the experiment. Evaluation datasets and measures of quality, such as accuracy, groundedness and harmful output rates. Comparison with the current process. Limited scope, time and users. Stop criteria. Results recorded in the portfolio.

**Why it is needed.** Generative AI produces convincing demonstrations that hide error rates. Structured evaluation reveals whether quality is good enough for the intended use, and stop criteria prevent experiments from drifting into production without decision.

<a id="sec_22_2_5"></a>

### 22.2.5 Scaling and Retirement

**Definition.** Scaling moves a successful AI use case from experiment to production across its full user population; retirement ends use cases that no longer deliver value or whose risks are no longer acceptable.

**Purpose.** It manages the full lifecycle of AI systems, not only their launch.

**What it includes.** Production readiness criteria: platform use, monitoring, human oversight, incident processes and documentation. Change management for users. Benefits tracking (<a href="ch17-investment-portfolio-and-value-management.md#sec-investment-value">Chapter 17</a>). Periodic reviews of performance and risk. Retirement when value falls, models are superseded or obligations change.

**Why it is needed.** AI systems degrade as data, models and user behaviour change. Without lifecycle management, the portfolio accumulates systems that nobody monitors. Treating scaling and retirement as portfolio decisions keeps the portfolio healthy.

<a id="sec_22_2_6"></a>

### 22.2.6 Measuring AI Value

**Definition.** AI value measurement tracks the benefits that AI use cases deliver against their costs and risks, using the same discipline as other investments.

**Purpose.** It shows whether AI investment is paying off and guides future priorities.

**What it includes.** Benefit measures such as contact resolution rates, handling time, forecast accuracy or content production time. Cost measures such as model usage per transaction and human review effort. Quality and risk measures such as error rates and complaints. Comparison groups where possible.

**Why it is needed.** Claims of AI productivity are easy to make and hard to verify. Measured value, with costs included, gives the board a credible view and prevents both over-investment and premature abandonment.

**Example.** The reference retailer’s first inventory found 47 AI systems, including 19 embedded in purchased products and 9 employee tools used without approval. Of 31 proposed use cases, 12 were funded, including the customer service assistant, demand forecasting improvements and generated product descriptions; 6 were stopped after experiments failed their quality criteria. Intake was federated to the domains, with central risk tiering; minimal-risk uses on the shared platform were self-service.

> [!WARNING]
>
> ### Common Pitfall
>
> Forgetting embedded AI. The AI inventory lists only systems built in-house, while AI features in purchased HR, finance and customer service products make decisions about employees and customers unseen. Include procurement and SaaS management in AI discovery, and require suppliers to disclose AI features and their risks.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to manage AI use-case intake.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Central intake and review | Early AI adoption; risks poorly understood | Consistent; can become a bottleneck |
> | Federated intake with central risk tiering | Several domains with AI capability | Faster; requires shared criteria and inventory |
> | Self-service within guardrails for low-risk uses | Mature platform and governance | Fast for minimal-risk uses; relies on accurate tiering |

<a id="sec-ai-governance"></a>

## 22.3 AI Governance and Regulation

AI introduces risks that existing governance does not fully cover: opaque decisions, bias, hallucinated output, misuse, intellectual property questions and new regulatory obligations. AI governance extends enterprise governance to address them, using recognized frameworks and standards. <a href="#fig-22-3">Figure 22.3</a> shows the elements of AI governance and the reference retailer’s risk tiers.



<a id="fig-22-3"></a>

![Elements of AI governance and the reference retailer’s risk tiers](../../assets/diagrams/rendered/ch22-governance.png)

*Figure 22.3: Elements of AI governance and the reference retailer’s risk tiers*



<a id="sec_22_3_1"></a>

### 22.3.1 Frameworks for AI Risk Management

**Definition.** AI risk management frameworks provide structured approaches for identifying, assessing and treating AI risks. The NIST AI Risk Management Framework (<span data-source="nist-2023-artificial-intelligence-risk">AI RMF 1.0</span>) organizes AI risk management into four functions: govern, map, measure and manage. <span data-source="iso-iec-23894">ISO/IEC 23894</span> gives guidance on AI risk management based on ISO 31000.

**Purpose.** They give the enterprise a recognized structure for AI risk management that auditors and regulators understand.

**What it includes.** Governance structures and policies (govern). Context, purpose and impact of each system (map). Evaluation of risks and trustworthiness characteristics such as validity, safety, security, accountability, explainability, privacy and fairness (measure). Prioritized treatment and monitoring (manage). NIST’s <span data-source="nist-2024-artificial-intelligence-risk">Generative AI Profile</span> (NIST AI 600-1), which addresses risks specific to generative models.

Security-focused frameworks complement them. The <span data-source="ogsp-2026-owasp-top-10">OWASP Top 10 for LLM Applications</span>, in its 2026 edition, and the <span data-source="ogsp-2025-owasp-top-10">OWASP Top 10 for Agentic Applications</span> for 2026 catalogue the application and agent risks, such as prompt injection, excessive agency, tool misuse and identity and privilege abuse, that tier controls must address; the agentic list was published in 2025. <span data-source="etsi-en-304-223">ETSI EN 304 223</span> sets baseline cyber security requirements for AI models and systems across their life, from design to end of life, and can serve as the security baseline of the enterprise’s AI standards. Enterprise-wide AI security is covered by the *Security Architecture Handbook*, [Section 20.4, AI Security Frameworks and Regulation](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-frameworks-regulation).

**Why it is needed.** AI risks are new enough that enterprises often invent ad hoc approaches. Adopting recognized frameworks saves effort, covers known risks systematically and supports compliance.

<a id="sec_22_3_2"></a>

### 22.3.2 AI Management Systems

**Definition.** <span data-source="iso-iec-42001">ISO/IEC 42001:2023</span> specifies requirements for an AI management system: policies, objectives, processes and controls for the responsible development and use of AI, structured like other ISO management system standards.

**Purpose.** It embeds AI governance into the enterprise’s management system and allows certification.

**What it includes.** Scope and context of the AI management system. Leadership commitment and AI policy. AI risk assessment and treatment. AI system impact assessment, for which <span data-source="iso-iec-42005">ISO/IEC 42005</span> provides guidance. Controls for data, development, operation and third parties. Monitoring, internal audit and continual improvement. Integration with <span data-source="iso-iec-27001">ISO/IEC 27001</span> where both are used.

The main AI frameworks and regulations play different roles in one governance system, as the table summarizes.

<a id="tbl-22-1"></a>



Table 22.1: AI frameworks and regulations in one governance system

| Instrument | Type | What it provides |
|:---|:---|:---|
| NIST AI Risk Management Framework, with the <span data-source="nist-2024-artificial-intelligence-risk">Generative AI Profile</span> (NIST AI 600-1) | Voluntary framework | Govern, map, measure and manage functions for AI risk |
| ISO/IEC 42001:2023 | Certifiable management system standard | Policy, risk treatment, controls and continual improvement for AI |
| ISO/IEC 42005 | Guidance standard | Method for AI system impact assessment |
| <span data-source="eu-regulation-2024-1689">EU AI Act</span> | Regulation | Prohibitions, transparency duties and obligations by risk tier |
| <span data-source="ogsp-2026-owasp-top-10">OWASP Top 10 for LLM Applications</span> and for Agentic Applications | Community risk catalogues | Application and agent risks that controls must address |
| <span data-source="etsi-en-304-223">ETSI EN 304 223</span> | European standard | Baseline cyber security requirements for AI models and systems |



**Why it is needed.** A management system makes AI governance repeatable and auditable instead of dependent on individuals. Enterprises that already run ISO/IEC 27001 can extend familiar processes rather than build new ones.

<a id="sec_22_3_3"></a>

### 22.3.3 The EU AI Act and Risk Tiers

**Definition.** <span data-source="eu-regulation-2024-1689">Regulation (EU) 2024/1689</span>, the EU AI Act, regulates AI systems according to risk: prohibited practices, high-risk systems with extensive obligations, systems with transparency obligations and general-purpose AI models with specific obligations for their providers. It distinguishes the roles of providers and deployers.

**Purpose.** It sets legally binding requirements for AI systems placed on the market or used in the European Union.

**What it includes.** Prohibited practices, applying since February 2025. Obligations for general-purpose AI model providers, applying since August 2025. Transparency obligations, such as informing people that they are interacting with an AI system and marking generated content. Transparency obligations under Article 50 have applied since 2 August 2026. Systems placed on the market before that date must mark generated content by 2 December 2026. High-risk obligations, such as risk management, data governance, documentation, human oversight and post-market monitoring for systems in areas such as employment and access to essential services. The Digital Omnibus on AI, Regulation (EU) 2026/1744, postponed the main high-risk obligations to December 2027 for the areas listed in Annex III and to August 2028 for AI in regulated products. Deployers of high-risk systems have their own obligations, including human oversight and monitoring. An employer that deploys a high-risk system at the workplace must first inform workers’ representatives and the affected workers. Deployers also keep logs and follow the provider’s instructions for use.

**Why it is needed.** The AI Act applies to enterprises that deploy AI, not only to those that build it. A retailer that uses an AI tool to screen job candidates is a deployer of a high-risk system. Architects contribute the inventory, the classification and the controls that compliance requires. Because the dates and details have changed and may change again, the enterprise should track the regulation through its legal function rather than relying on fixed assumptions.

<a id="sec_22_3_4"></a>

### 22.3.4 Risk Tiering in Practice

**Definition.** Enterprise AI risk tiering assigns every AI system a tier that determines the controls it needs, combining regulatory categories with the enterprise’s own risk criteria.

**Purpose.** It makes governance proportionate: light for low-risk uses, rigorous for high-risk ones.

**What it includes.** Tiers such as prohibited, high, elevated and minimal. Criteria such as effect on people’s rights or access to services, autonomy of decisions, customer exposure, data sensitivity and regulatory category. For agents, the actions they can take, with or without human approval, and the authority they act under. Controls per tier, such as impact assessment, evaluation thresholds, human oversight, logging, red-teaming and approval level. Reassessment when the system’s use changes.

**Why it is needed.** Applying the heaviest controls to every AI use stops beneficial low-risk uses; applying the lightest to every use leaves serious risks unmanaged. Tiering, like risk-based architecture reviews (<a href="ch18-enterprise-architecture-governance.md#sec-ea-governance">Chapter 18</a>), puts effort where risk is.

<a id="sec_22_3_5"></a>

### 22.3.5 Responsible AI Principles and Practices

**Definition.** Responsible AI principles are the enterprise’s commitments on how AI will be used, such as fairness, transparency, human oversight, privacy, safety and accountability, translated into practices.

**Purpose.** They guide decisions that regulation does not settle and express the enterprise’s values.

**What it includes.** Principles approved by the executive and included in the architecture principles catalogue (<a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>). Practices such as impact assessments, bias testing, red-teaming, human review of consequential decisions, disclosure to users and channels for complaints. Daniel J. Barrett’s *Responsible Software Engineering* offers case studies of how engineering organizations put such principles into practice.

**Why it is needed.** Many AI decisions, such as whether to personalize prices or how to handle errors in customer advice, are ethical and reputational before they are legal. Principles with practices give teams guidance and give the enterprise a consistent position.

<a id="sec_22_3_6"></a>

### 22.3.6 AI Incidents and Monitoring

**Definition.** AI incident management is the detection, response and learning process for failures of AI systems, such as harmful output, data leakage, biased decisions or significant errors.

**Purpose.** It limits the harm from AI failures and improves systems after them.

**What it includes.** Monitoring of quality, drift, harmful output and user complaints. Clear definitions of AI incidents and severity. Response procedures, including switching off or degrading AI features. Reporting to regulators where required. Post-incident reviews feeding into evaluation sets and controls.

**Why it is needed.** AI systems fail in new ways that ordinary monitoring does not detect, such as confident wrong answers. Without specific monitoring and response, the enterprise learns about failures from customers or the press.

**Example.** The reference retailer established an AI governance board chaired by the chief risk officer with the chief architect, the head of data, legal and customer operations. It tiered all 47 inventoried systems: none prohibited, 2 high-risk (a candidate screening feature in the HR suite and a shift allocation and performance feature in the workforce management suite, both as deployer), 21 elevated and 24 minimal. For both high-risk features, HR had to inform workers’ representatives and the affected staff before use. It scoped an AI management system aligned with <span data-source="iso-iec-42001">ISO/IEC 42001</span> on its existing <span data-source="iso-iec-27001">ISO/IEC 27001</span> processes.

> [!WARNING]
>
> ### Common Pitfall
>
> Governance by prohibition. Worried by risks, the enterprise bans generative AI tools. Employees use them anyway on personal accounts, with company data and no controls. Provide approved tools and platforms with clear rules, govern by risk tier and make the safe path the easy one.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where AI governance sits.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Within existing risk and architecture governance | Few AI systems; strong existing governance | Low overhead; may miss AI-specific risks |
> | Dedicated AI governance board | Many AI systems; regulatory exposure | Focused expertise; must integrate with other forums |
> | Certified AI management system | Customers or regulators expect certification | Strong assurance; significant effort |

The *Solutions Architecture Handbook* describes AI security, privacy and governance for a solution in [Section 19.5](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch19-ai-and-machine-learning-architecture.md#sec_19_5).

<a id="sec-ai-platforms"></a>

## 22.4 Shared AI Platforms and Data Foundations

Each AI use case needs access to models, data, knowledge, evaluation and monitoring. When every team builds these alone, the enterprise pays many times for the same capabilities and cannot apply consistent controls. Shared platforms solve both problems. <a href="#fig-22-4">Figure 22.4</a> shows a shared AI platform on governed data foundations.



<a id="fig-22-4"></a>

![A shared AI platform on governed data foundations](../../assets/diagrams/rendered/ch22-platform.png)

*Figure 22.4: A shared AI platform on governed data foundations*



<a id="sec_22_4_1"></a>

### 22.4.1 The Enterprise AI Platform

**Definition.** An enterprise AI platform provides shared capabilities for building, running and governing AI systems: model access, retrieval, evaluation, monitoring, prompt and configuration management, and machine learning operations.

**Purpose.** It lets teams build AI use cases quickly while applying enterprise controls consistently.

**What it includes.** A model gateway. Retrieval services over governed knowledge. Evaluation and monitoring services. Feature and model registries for predictive models. Tooling for prompt and configuration management. Guardrails for content safety and data protection. Self-service onboarding through the developer platform (<a href="ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy">Chapter 14</a>).

**Why it is needed.** Duplicated AI platforms waste money, fragment skills and make governance impossible. A shared platform, run as a product, is the AI equivalent of the paved roads that govern other technology (<a href="ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a>).

<a id="sec_22_4_2"></a>

### 22.4.2 Model Gateways and Model Choice

**Definition.** A model gateway is a shared service through which applications access models, applying routing, authentication, policy, logging, cost tracking and fallback.

**Purpose.** It decouples applications from specific models and providers and centralizes control.

**What it includes.** Access to several models, external and hosted. Routing by task, cost or data sensitivity. Policies on which data may be sent to which models. Logging for audit and evaluation. Cost allocation per application. Fallback when a provider fails. A catalogue of approved models with their evaluations and terms.

**Why it is needed.** Models and providers change rapidly. Applications bound directly to one model’s interface are expensive to move. A gateway preserves portability, enforces data rules and gives the enterprise one place to manage model risk and cost.

<a id="sec_22_4_3"></a>

### 22.4.3 Knowledge and Retrieval Foundations

**Definition.** Knowledge foundations are the governed content sources, such as policies, product information and procedures, and the retrieval services that make them available to AI systems.

**Purpose.** They ground generative AI in accurate, current and authorized information.

**What it includes.** Named owners for each knowledge source. Currency rules and review cycles. A single authoritative version of each policy. Metadata and access controls carried into retrieval. Indexing pipelines with quality checks. Retrieval evaluation sets.

**Why it is needed.** Retrieval-augmented generation is only as good as the content it retrieves. Conflicting or outdated documents produce confident wrong answers. Knowledge management, often neglected, becomes an architecture priority once generative AI depends on it.

<a id="sec_22_4_4"></a>

### 22.4.4 Data Platforms for AI

**Definition.** Data platforms for AI provide the data products, storage, processing and governance that predictive and generative AI need, typically built on the enterprise data platform (<a href="ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">Chapter 10</a>).

**Purpose.** They supply AI with trustworthy data while preserving governance and lineage.

**What it includes.** Data products with quality measures and owners. A lakehouse or equivalent platform for training and analysis, as described by Marco Tranquillin, Valliappa Lakshmanan and Firat Tekiner in *Architecting Data and Machine Learning Platforms*. Feature stores where predictive models share features. Lineage from source to model. Controls for personal data and consent.

**Why it is needed.** AI teams that copy data into their own environments create ungoverned data stores and inconsistent results. Building AI on the shared data platform keeps data governed and lets AI benefit from the data products already invested in.

<a id="sec_22_4_5"></a>

### 22.4.5 Evaluation and Observability

**Definition.** AI evaluation measures the quality of AI systems against defined criteria before and after release, and AI observability monitors their behaviour in production.

**Purpose.** They provide evidence that AI systems are good enough and stay good enough.

**What it includes.** Evaluation datasets per use case, maintained by business owners. Automated evaluation in delivery pipelines. Measures such as accuracy, groundedness, harmful output and refusal rates. Production monitoring of quality, cost, latency and drift. Human review samples. Shared tooling on the platform.

**Why it is needed.** Without evaluation, AI quality is a matter of opinion. Shared evaluation services make evidence cheap to produce, which is a precondition for the risk tiering and governance in <a href="#sec-ai-governance">Section 22.3</a>.

<a id="sec_22_4_6"></a>

### 22.4.6 AI Economics

**Definition.** AI economics covers the costs of building and running AI systems, especially usage-based model costs, and their relation to the value delivered.

**Purpose.** It ensures that AI use cases remain viable at scale.

**What it includes.** Cost per transaction or per conversation. Model routing to cheaper models where quality permits. Caching and prompt optimization. Allocation of platform costs to use cases (<a href="ch17-investment-portfolio-and-value-management.md#sec-investment-value">Chapter 17</a>). FinOps practices extended to AI usage (<a href="ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy">Chapter 14</a>). Forecasts of cost at full adoption.

**Why it is needed.** AI experiments are cheap; AI at scale can be expensive. Use cases that look valuable in a pilot may be unviable at production volume. Unit economics, tracked from the start, prevent unpleasant surprises.

**Example.** The reference retailer built its AI platform as a fifth platform product, alongside developer, data, integration and store edge. It included a model gateway with three approved models, retrieval over a knowledge base of customer policies with named owners, and an evaluation service used by every customer-facing assistant before release.

> [!WARNING]
>
> ### Common Pitfall
>
> Retrieval over everything. A generative assistant is connected to every shared drive and intranet page in the hope that more content means better answers. It retrieves outdated policies, drafts and confidential documents. Curate knowledge sources, assign owners and currency rules and carry access controls into retrieval.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how teams access models.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Direct access per team | Few experiments; no shared platform yet | Fast to start; no consistent control or cost view |
> | Shared model gateway | Several teams and use cases | Portability, control and cost visibility; platform effort |
> | Single provider standard | Strong contract and integration benefits | Simple; concentration and lock-in risk |

The *Software Architecture Handbook* describes model-backed components inside a system in [Section 25.1](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch25-ai-in-software-architecture.md#sec-model-backed-components).

<a id="sec-ai-in-ea-practice"></a>

## 22.5 AI in the EA Practice

AI also changes how enterprise architects work. It can harvest and analyse the estate, draft models and documents, and answer questions about the architecture. Used well, it extends the reach of a small practice; used carelessly, it produces plausible but wrong architecture. <a href="#fig-22-5">Figure 22.5</a> shows where AI assists the architecture practice.



<a id="fig-22-5"></a>

![AI assistance in the architecture practice](../../assets/diagrams/rendered/ch22-practice.png)

*Figure 22.5: AI assistance in the architecture practice*



<a id="sec_22_5_1"></a>

### 22.5.1 AI for Repository Harvesting and Quality

**Definition.** AI-assisted harvesting uses AI to extract architecture information from sources such as code repositories, configuration, documents and contracts, and to detect quality problems in the repository.

**Purpose.** It reduces the manual effort of keeping the repository complete and current.

**What it includes.** Extraction of applications, interfaces and technologies from code and configuration. Classification of documents and contracts. Detection of duplicates, inconsistencies and stale entries. Suggestions for owners to confirm rather than automatic updates.

**Why it is needed.** Repository maintenance is the most labour-intensive part of many practices (<a href="ch05-modelling-and-architecture-repository.md#sec-modelling-repository">Chapter 5</a>). AI can propose updates at scale, while human confirmation keeps accountability with owners.

<a id="sec_22_5_2"></a>

### 22.5.2 AI for Analysis and Drafting

**Definition.** AI-assisted analysis and drafting uses AI to analyse repository data and to produce first drafts of artefacts such as architecture briefs, decision records, roadmaps and reports.

**Purpose.** It speeds up routine work and frees architects for judgement.

**What it includes.** Impact analysis queries in natural language. Drafts of briefs from templates and repository data. Summaries of long documents and standards. Option comparisons with cited sources. Architects reviewing, correcting and owning every output.

**Why it is needed.** Architects spend much time assembling information. AI can do that faster, but it can also invent facts. Treating AI output as a draft from a junior assistant, to be checked against the repository, captures the benefit without the risk.

<a id="sec_22_5_3"></a>

### 22.5.3 Architecture Question Answering

**Definition.** Architecture question answering provides teams with an assistant that answers questions about principles, standards, paved roads and the estate, grounded in the repository and the architecture portal.

**Purpose.** It makes architecture knowledge available on demand to many more people than architects can serve directly.

**What it includes.** Retrieval over principles, standards, decision records and repository data. Answers with links to sources. Escalation to an architect when confidence is low or the question requires a decision. Logging of questions to identify gaps in guidance.

**Why it is needed.** Many questions to architects are about what a standard says or which paved road to use. An assistant answers them instantly, and the questions it cannot answer reveal where guidance is missing.

<a id="sec_22_5_4"></a>

### 22.5.4 Architecture for AI-Assisted Development

**Definition.** AI-assisted development is the use of AI coding assistants and agents by delivery teams, and its enterprise architecture is the set of standards, platforms and guardrails that keep generated code within the architecture.

**Purpose.** It ensures that faster code generation does not erode architectural quality.

**What it includes.** Approved assistants and their data handling terms. Architecture context provided to assistants, such as standards, paved roads and decision records. Fitness functions and policy checks in pipelines (<a href="ch18-enterprise-architecture-governance.md#sec-ea-governance">Chapter 18</a>). Specifications and design records that guide generation. Measures of quality and rework.

<span data-source="nist-2024-secure-software-development">NIST SP 800-218A</span>, the community profile of the Secure Software Development Framework for generative AI and dual-use foundation models, can serve as the reference for the secure development practices required of teams that train, fine-tune or adapt models. The *Software Architecture Handbook* covers the team-level practices in [Section 25.5](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch25-ai-in-software-architecture.md#sec-guarding-architecture).

**Why it is needed.** AI assistants generate code quickly, and they reproduce whatever patterns they see. Without architectural guardrails, they amplify inconsistency across the estate. With them, they can make the paved road even easier to follow.

<a id="sec_22_5_5"></a>

### 22.5.5 Limits and Risks of AI in the Practice

**Definition.** The limits of AI in architecture practice are the tasks and conditions in which AI output cannot be trusted without significant verification, and the risks it introduces.

**Purpose.** It keeps the practice honest about what AI can and cannot do.

**What it includes.** Fabricated facts, sources and standards. Outdated knowledge of products and regulations. Overconfident recommendations that ignore context. Leakage of confidential architecture information to external services. Erosion of architects’ own understanding if they stop reading the sources.

**Why it is needed.** Architecture decisions carry long-term consequences. A plausible but wrong statement about a regulation or a dependency can mislead an investment decision. Rules for verification and data handling protect the quality and confidentiality of the practice’s work.

<a id="sec_22_5_6"></a>

### 22.5.6 Developing Architects for an AI-Enabled Enterprise

**Definition.** Architect development for AI covers the knowledge and skills architects need to design, govern and use AI responsibly.

**Purpose.** It prepares the practice to lead AI architecture decisions rather than react to them.

**What it includes.** Literacy in AI concepts, patterns, risks and economics. Knowledge of AI regulation and standards. Hands-on experience with the enterprise AI platform. Collaboration with data scientists, risk and legal. Updated role descriptions and training paths (<a href="ch02-enterprise-architecture-practice.md#sec-enterprise-architecture-practice">Chapter 2</a>).

**Why it is needed.** AI decisions involve data, platforms, risk and ethics, which are all within the enterprise architect’s scope. Architects who understand AI can connect these perspectives; those who do not leave AI decisions to vendors and enthusiasts.

**Example.** The reference retailer’s practice used the AI platform to propose repository updates from team repositories, which owners confirmed weekly, and launched an architecture assistant grounded in the principles catalogue, standards and decision records. In its first quarter, it answered about 600 questions and escalated 9 percent to architects; the most frequent unanswered topics led to two new paved road guides.

> [!WARNING]
>
> ### Common Pitfall
>
> Unverified AI artefacts. An architect uses a general-purpose assistant to draft a standard, and the draft cites a regulation clause that does not exist. The standard is published, and a team relies on it. Treat AI output as a draft, verify every fact and source against primary material and record who reviewed it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how architects use AI.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | No AI in the practice | Confidentiality rules forbid it; no approved tools | No AI risk; misses productivity gains |
> | AI drafts with human review | Approved platform; verification rules in place | Productivity with accountability; review effort remains |
> | Grounded architecture assistant for teams | Mature repository and guidance | Scales knowledge; answers only as good as the sources |

The *Software Architecture Handbook* describes AI-assisted development and spec-driven development inside a system in [Section 25.3](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch25-ai-in-software-architecture.md#sec-ai-assisted-development).

<a id="sec-ai-worked-example"></a>

## 22.6 Worked Example — Governing Generative AI in Customer Service

*In practice:* The reference retailer’s strategy included generative AI in customer service: an assistant that answers customers’ order questions and a copilot that helps call-centre agents. Several teams had already started experiments, vendors had enabled AI features in purchased suites, and the legal team asked how the AI Act applied. The chief architect and the chief risk officer were asked to design the enterprise approach, using customer service as the first domain.

**Context and constraints.** Customer order service handled contacts from online and store customers. The checkout’s assisted mode was used by the call centre (<a href="ch11-application-portfolio-management.md#sec-application-portfolio-management">Chapter 11</a>). Knowledge about returns, delivery and refunds was scattered across the intranet, the acquired business’s documents and team wikis. Customers were in the European Union. The enterprise had <span data-source="iso-iec-27001">ISO/IEC 27001</span> processes but no AI-specific governance.

**Step 1 — Inventory and tiering.** Discovery found 47 AI systems. Each was tiered. The customer assistant was elevated: customer-facing, with transparency obligations, but not high-risk because it did not decide on access to services.

**Step 2 — Use-case decisions.** The customer assistant and the agent copilot were funded; a proposal to let the assistant approve refunds autonomously was deferred until evaluation showed reliable accuracy.

**Step 3 — Platform.** Both assistants were built on the shared AI platform, using the model gateway, the evaluation service and retrieval over a curated customer policy knowledge base.

**Step 4 — Knowledge.** Customer policies were consolidated into one authoritative set with owners in customer operations and a monthly review, replacing 140 scattered documents.

**Step 5 — Controls.** Customers were told at the start of each conversation that they were talking to an AI assistant, as Article 50 of the AI Act requires from 2 August 2026. They could reach a person at any time. Answers cited the policy used. Agent copilot suggestions required agent confirmation. Quality was monitored daily from samples and complaints.

**Alternatives considered.** Buying the assistant embedded in the customer service SaaS product was considered, but it could not use the Orders API and the stock data product, which were the basis of most customer questions. Building separate assistants per channel was rejected because it would have duplicated knowledge and evaluation.

**Failure scenario.** Two weeks after launch, monitoring showed that the assistant gave the acquired business’s longer return period to some customers. Its retrieval index still contained the acquired business’s policy documents, which had not been retired with the acquired webshop. The documents were removed, the index pipeline was changed to accept only sources from the authoritative policy set, and affected customers were honoured the longer period.

**Outcome.** After six months, the customer assistant resolved 34 percent of order contacts without an agent, average handling time for agents using the copilot fell by 18 percent, and complaints about wrong answers fell below the threshold agreed by the AI governance board.

<a id="tbl-22-2"></a>



Table 22.2: Reference retailer enterprise AI facts

| Fact | Value |
|:---|:---|
| AI systems inventoried | 47 (19 embedded in purchased products, 9 unapproved employee tools) |
| Risk tiers | 0 prohibited, 2 high-risk (as deployer), 21 elevated, 24 minimal |
| Use cases proposed / funded / stopped after experiment | 31 / 12 / 6 |
| AI strategy focus | Customer order service, demand forecasting, product content |
| AI platform | Fifth platform product; model gateway with 3 approved models; evaluation service; curated retrieval |
| Customer policy knowledge | 140 scattered documents → 1 authoritative set with monthly review |
| Customer assistant | 34% of order contacts resolved without an agent after 6 months |
| Agent copilot | Handling time −18% |
| Architecture assistant | ~600 questions in first quarter; 9% escalated |
| AI governance | Board chaired by the chief risk officer; AI management system aligned with <span data-source="iso-iec-42001">ISO/IEC 42001</span> |



> [!NOTE]
>
> ### Review Checklist — Enterprise AI Strategy and Governance
>
> - The AI strategy is expressed through business capabilities and outcomes.
> - AI sourcing follows capability classification, with exit plans for model providers.
> - Data and knowledge readiness are assessed before use cases are funded.
> - AI skills are organized in a hub-and-spoke model with AI literacy for staff.
> - An AI inventory includes embedded AI in purchased products and employee tools.
> - Use cases pass through intake, assessment, experiment, scale or stop decisions.
> - AI costs, including model usage and human oversight, are in every business case.
> - AI risk management follows a recognized framework such as the <span data-source="nist-2023-artificial-intelligence-risk">NIST AI RMF</span>.
> - An AI management system is scoped and aligned with ISO/IEC 42001 where appropriate.
> - Every AI system is classified under applicable regulation, including deployer obligations.
> - Risk tiers determine controls, evaluation thresholds and human oversight.
> - AI incidents are defined, monitored and reviewed.
> - AI use cases are built on a shared platform with a model gateway and evaluation.
> - Knowledge sources for retrieval are curated, owned and kept current.
> - Architects use AI as an assistant whose output they verify against primary sources.
> - Guardrails keep AI-generated code within the enterprise architecture.

*Developed as a case:* [Governing generative AI in customer service](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/generative-ai/index.html).

<a id="sec_22_7"></a>

## 22.7 Chapter Review

<a id="sec_22_7_1"></a>

### 22.7.1 Key Takeaways

- An AI strategy states which capabilities AI serves and how each is sourced: embedded in products, foundation models through a shared platform, or custom models.
- The AI use-case portfolio is managed through one of several intake models; the retailer chose federated intake with central risk tiering, with self-service for low-risk uses.
- AI governance builds on existing risk and architecture governance and tracks regulation such as the <span data-source="eu-regulation-2024-1689">EU AI Act</span>; the retailer added a dedicated AI board because of its regulatory exposure.
- Shared AI platforms give teams governed access to models through a gateway and to trusted data foundations.
- AI can support the EA practice itself, with human review of what it drafts.

<a id="sec_22_7_2"></a>

### 22.7.2 Review Questions

1.  How should an AI capability be sourced, and what does each posture cost in control and dependence (<a href="#sec-ai-strategy">Section 22.1</a>)?
2.  How should AI use-case intake be managed, and why tier it by risk (<a href="#sec-ai-portfolio">Section 22.2</a>)?
3.  Where should AI governance sit, and when is a dedicated board or a certified management system justified (<a href="#sec-ai-governance">Section 22.3</a>)?
4.  Why give teams access to models through a shared gateway rather than directly (<a href="#sec-ai-platforms">Section 22.4</a>)?
5.  In the customer service example, why was the assistant embedded in the SaaS product rejected, and why did the assistant quote the wrong return period after launch (<a href="#sec-ai-worked-example">Section 22.6</a>)?

<a id="sec_22_8"></a>

## 22.8 Further Reading

<!-- library:further-reading ch22 -->

- National Institute of Standards and Technology. *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*. NIST AI 100-1, 2023. Govern, map, measure and manage AI risks.
- National Institute of Standards and Technology. *Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile*. NIST AI 600-1, 2024. Risks specific to generative AI and suggested actions.
- ISO/IEC 42001:2023. *Information Technology — Artificial Intelligence — Management System*.
- ISO/IEC 23894:2023. *Information Technology — Artificial Intelligence — Guidance on Risk Management*.
- ISO/IEC 42005:2025. *Information Technology — Artificial Intelligence — AI System Impact Assessment*.
- Regulation (EU) 2024/1689 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act), as amended by Regulation (EU) 2026/1744 (Digital Omnibus on AI). The AI Act, as amended by the Digital Omnibus on AI.
- OWASP GenAI Security Project. *OWASP Top 10 for LLM Applications 2026*. 2026. The main risks of applications built on large language models.
- OWASP GenAI Security Project. *OWASP Top 10 for Agentic Applications for 2026*. 2025. The main risks of agentic applications.
- ETSI EN 304 223 V2.1.1. *Securing Artificial Intelligence (SAI); Baseline Cyber Security Requirements for AI Models and Systems*. 2025. Baseline cyber security requirements for AI models and systems.
- National Institute of Standards and Technology. *Secure Software Development Practices for Generative AI and Dual-Use Foundation Models: An SSDF Community Profile*, SP 800-218A. 2024. Secure development practices for generative AI and dual-use foundation models.
- Tranquillin, M., Lakshmanan, V. and Tekiner, F. *Architecting Data and Machine Learning Platforms*. O’Reilly Media, 2023. Data and machine learning platforms on public clouds.
- Barrett, D. J. *Responsible Software Engineering*. O’Reilly Media, 2025. Case studies of responsible engineering practice.
- Huyen, C. *AI Engineering: Building Applications with Foundation Models*. O’Reilly Media, 2025. Building, evaluating and operating applications on foundation models.

<!-- /library -->

- *Solutions Architecture Handbook*, [Chapter 19](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch19-ai-and-machine-learning-architecture.md): AI and machine learning architecture for a solution.
- *Software Architecture Handbook*, [Chapter 25](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch25-ai-in-software-architecture.md): model-backed components and AI-assisted development inside a system.
- Section 22.3 in the security trilogy: *Security Architecture Handbook*, [Chapter 20, Security Architecture for AI Systems](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-systems-security); *Detection and Incident Response Handbook*, [Chapter 21, Detection and Response in the Age of AI](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch21-detection-response-ai.md#sec-detection-response-ai).
- Section 22.1 in the AI trilogy: *Enterprise AI Governance Handbook*, [Section 2.1, From Business Strategy to AI Strategy](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch02-ai-strategy-and-ambition.md#sec-business-strategy-to-ai-strategy) and [Section 3.1, The Enterprise AI Capability Map](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch03-ai-capability-model-and-maturity.md#sec-enterprise-ai-capability-map).
- Section 22.2 in the AI trilogy: *Enterprise AI Governance Handbook*, [Section 5.3, Intake Criteria and Triage](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch05-use-case-discovery-and-intake.md#sec-intake-criteria-triage) and [Section 6.1, Scoring Value, Feasibility and Risk](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch06-portfolio-prioritization-and-roadmap.md#sec-scoring-value-feasibility-risk) and [Section 6.3, Stage Gates from Experiment to Scale](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch06-portfolio-prioritization-and-roadmap.md#sec-stage-gates).
- Section 22.3 in the AI trilogy: *Enterprise AI Governance Handbook*, [Section 9.2, Bodies, Roles and Decision Rights](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch09-ai-governance-operating-model.md#sec-bodies-roles-decision-rights) and [Section 11.1, The EU AI Act and Its Timeline](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch11-ai-regulatory-landscape.md#sec-eu-ai-act-timeline) and [Section 12.4, Enterprise Risk Tiers](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch12-ai-inventory-and-risk-tiering.md#sec-enterprise-risk-tiers).
- Section 22.4 in the AI trilogy: *Enterprise AI Governance Handbook*, [Section 16.1, The AI Platform as a Product](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch16-shared-ai-platform-strategy.md#sec-platform-as-product) and [Section 16.2, Model Access and Gateways](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch16-shared-ai-platform-strategy.md#sec-model-access-gateways) and [Section 17.1, Data Governance for AI](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch17-data-and-knowledge-foundations.md#sec-data-governance-ai).
- Section 22.5 in the AI trilogy: *Enterprise AI Governance Handbook*, [Section 20.2, Architecture Reviews of AI Systems](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch20-architecture-governance-for-ai.md#sec-ai-architecture-reviews) and [Section 20.5, AI in the Architecture Practice](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch20-architecture-governance-for-ai.md#sec-ai-architecture-practice).
- Section 22.4 in the data trilogy: *Data Governance Handbook*, [Section 19.1, Rights to Use Data for Training and Grounding](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch19-governing-data-for-ai.md#sec-rights-to-use-data); *Data Architecture Handbook*, [Section 20.2, Training Data Architecture](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch20-data-architecture-for-ai.md#sec-training-data-architecture).

---

← [21. Measuring Enterprise Architecture](ch21-measuring-enterprise-architecture.md) · [Contents](../../README.md) · [23. Sustainable and Responsible Enterprise Architecture](ch23-sustainable-and-responsible-enterprise-architecture.md) →
