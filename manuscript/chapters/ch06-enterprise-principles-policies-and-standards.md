← [5. Modelling and the Architecture Repository](ch05-modelling-and-architecture-repository.md) · [Contents](../../README.md) · [7. Strategy and Business Motivation](ch07-strategy-and-business-motivation.md) →

<a id="sec-principles-policies-standards"></a>

# 6. Enterprise Principles, Policies and Standards

Principles, policies and standards are how an enterprise architecture practice influences thousands of decisions it will never review. A principle states a general rule and its reasoning; a policy expresses mandatory intent with an owner; a standard specifies what must be used or done; guardrails and paved roads make the right choice the easy or automatic one. Together they let teams decide quickly and consistently. Poorly written, they become a body of rules nobody reads, enforced inconsistently and bypassed by exception. This chapter explains how to build the hierarchy from principles to standards, how to write and cascade enterprise principles, how to manage the lifecycle of policies and standards, how to turn standards into guardrails and paved roads, and how to handle exceptions so that they inform change rather than erode the rules.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The enterprise has principles on a poster that do not influence decisions.
> - Standards are many, old and contradictory, and teams do not know which apply.
> - Architecture reviews spend their time checking rules that could be checked automatically.
> - Exceptions to standards accumulate without expiry or review.
> - A regulation, a cloud move or a merger requires new or harmonized policies and standards.

> [!TIP]
>
> ### Key Takeaway
>
> Keep principles few and argued, standards specific and owned, and enforcement automatic wherever possible. Treat every exception as information: either the standard is wrong, or the case is genuinely special, and both should be decided explicitly and revisited.

<a id="sec-principles-hierarchy"></a>

## 6.1 From Principles to Standards: the Hierarchy

Normative architecture content comes in several forms that differ in generality, authority and enforceability. Confusing them produces principles that read like product lists and standards so vague that compliance cannot be checked. This section defines each level and how they relate. <a href="#fig-6-1">Figure 6.1</a> shows the hierarchy from strategy to guardrails.



<a id="fig-6-1"></a>

![The hierarchy from strategy to guardrails](../../assets/diagrams/rendered/ch06-hierarchy.png)

*Figure 6.1: The hierarchy from strategy to guardrails*



<a id="sec_6_1_1"></a>

### 6.1.1 Principles

**Definition.** An architecture principle is a general rule, derived from the enterprise’s strategy and values, that guides architecture decisions over a long period. The <span data-source="togaf-10-fundamental-content">TOGAF Standard</span> describes each principle with a name, a statement, a rationale and implications.

**Purpose.** Principles make the enterprise’s priorities explicit so that decisions taken by many people in many places point in the same direction, and so that trade-offs can be argued from a shared basis.

**What it includes.** A short, memorable name; a statement of the rule; a rationale linking the rule to business drivers; implications for business, information, applications and technology, including the costs the principle imposes. Optionally, the measures that show whether it is being followed.

**Why it is needed.** Most architecture decisions are taken by solution architects and teams without an enterprise architect present. Principles carry the enterprise’s intent into those decisions.

<a id="sec_6_1_2"></a>

### 6.1.2 Policies

**Definition.** A policy is a formal statement of mandatory intent, approved by an accountable authority, that applies across the enterprise or a defined scope — for example, an information security policy, a data retention policy or a cloud usage policy.

**Purpose.** Policies give principles and regulatory obligations binding force, with an owner who can be held accountable and an approval route recognized by governance and audit.

**What it includes.** Scope, policy statements, roles and responsibilities, compliance requirements, references to the standards that implement it, an owner, an approval authority, an effective date and a review date.

**Why it is needed.** Principles guide; they do not oblige. Where the enterprise must be able to show compliance — to a regulator, an auditor or a customer — the obligation must be expressed as policy.

<a id="sec_6_1_3"></a>

### 6.1.3 Standards

**Definition.** A standard is a specific, verifiable requirement about what must be used or how something must be done — a technology, a product version, a protocol, a configuration, a data format or a practice — with a lifecycle state and an owner.

**Purpose.** Standards turn principles and policies into choices that can be checked, and reduce variety where variety brings cost or risk without corresponding value.

**What it includes.** Technology standards, such as approved database engines and their versions. Interface and data standards, such as API styles, event formats and reference data codes. Practice standards, such as encryption of data at rest or logging formats. For each: a statement precise enough to test, its scope, the principle or policy it implements, the owner, the lifecycle state and the review date. Technology standards are developed in depth in <a href="ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards">Chapter 13</a>.

**Why it is needed.** “Prefer managed services” is a principle; “relational databases in production use one of the two approved managed services, at a supported version” is a standard. Only the second can be checked by a review or a pipeline.

<a id="sec_6_1_4"></a>

### 6.1.4 Guidelines, Patterns and Reference Architectures

**Definition.** Guidelines are recommended practices that teams should follow unless they have a good reason not to. Patterns and reference architectures are proven solutions to recurring problems, described so that teams can reuse them.

**Purpose.** They carry knowledge, not obligation: they shorten design by offering answers that already comply with the standards above them.

**What it includes.** Guidelines written as advice with rationale; patterns with context, problem, solution and consequences; reference architectures that combine standards and patterns for a type of solution, such as an event-driven integration or a customer-facing web application. A clear label on each document stating whether it is mandatory or advisory.

The forms of normative content differ in generality, authority and how compliance is shown, as the table summarizes.

<a id="tbl-6-1"></a>



Table 6.1: Forms of normative content compared

| Form | Generality | Authority | How compliance is shown |
|:---|:---|:---|:---|
| Principle | General, long-lived rule | Approved by the architecture board or executive | Decisions trace their rationale to it |
| Policy | Mandatory intent for a defined scope | Accountable authority, with effective and review dates | Through the standards and controls that implement it |
| Standard | Specific and testable | Owner within the standards process | Tested directly, often in pipelines |
| Guideline | Recommended practice | Advisory | Deviation explained, not approved |
| Pattern or reference architecture | Proven solution for a type of problem | Labelled mandatory or advisory | Design reviews compare against it |



**Why it is needed.** When guidance and obligation are mixed in one document, teams either treat everything as mandatory, which slows them down, or everything as optional, which removes control. Labelling the level of each statement avoids both.

<a id="sec_6_1_5"></a>

### 6.1.5 Traceability from Principles to Controls

**Definition.** Normative traceability is the chain of links from each business driver or regulation to the principles and policies that respond to it, to the standards that implement them and to the guardrails, paved roads and reviews that enforce them.

**Purpose.** Traceability lets the enterprise answer two questions that auditors, regulators and executives ask: why does this rule exist, and how do we know it is followed?

**What it includes.** Links in the repository between drivers, principles, policies, standards and controls, using the motivation concepts of the modelling language (<a href="ch05-modelling-and-architecture-repository.md#sec-modelling-repository">Chapter 5</a>). A coverage view showing policies without implementing standards and standards without any enforcement. A reverse view showing, for a given guardrail or review question, the policy and driver behind it.

**Why it is needed.** Without traceability, rules outlive their reasons and nobody dares remove them, while new obligations are announced without any mechanism to enforce them. A traceable hierarchy can be pruned and extended with confidence.

**Example.** The reference retailer’s hierarchy had ten enterprise principles, six architecture-relevant policies — information security, data protection, data retention, cloud usage, supplier risk and operational resilience — a standards catalogue organized by domain, and a library of reference architectures. Each document carried a header stating its level, owner and review date.

> [!WARNING]
>
> ### Common Pitfall
>
> Writing standards as principles. Statements such as “use cloud-native technologies where appropriate” are labelled standards, cannot be checked and are applied according to each team’s preference. If a statement cannot be verified, call it a principle or a guideline, and write the standard separately.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to structure normative content.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Full hierarchy: principles, policies, standards, guidelines | Most enterprises; regulated sectors | Clear authority and traceability; needs ownership at each level |
> | Principles and standards only | Small or unregulated enterprises | Simpler; obligations may lack formal authority |
> | Guardrails and paved roads with minimal documents | Highly automated platform organizations | Fast and enforced; rationale may be lost without principles |

<a id="sec-writing-principles"></a>

## 6.2 Writing and Cascading Enterprise Principles

Good principles are few, specific to the enterprise and argued; they change behaviour because they sometimes say no. Most published principle sets fail on these tests. This section explains how to write principles that work and how to cascade them to domains and solutions. <a href="#fig-6-2">Figure 6.2</a> shows enterprise principles cascading to domains and solutions.



<a id="fig-6-2"></a>

![Cascading enterprise principles to domains and solutions](../../assets/diagrams/rendered/ch06-cascade.png)

*Figure 6.2: Cascading enterprise principles to domains and solutions*



<a id="sec_6_2_1"></a>

### 6.2.1 Qualities of a Good Principle

**Definition.** A good principle is one that is understandable, robust, complete as a set, consistent with the others and stable over time — the criteria given in the <span data-source="togaf-10-fundamental-content">TOGAF Standard</span> — and, in practice, one whose opposite would be a reasonable choice for some other enterprise.

**Purpose.** The criteria filter out platitudes. “Systems should be secure” has no reasonable opposite and decides nothing; “we buy for parity and build for differentiation” has a reasonable opposite and decides many sourcing questions.

**What it includes.** A test for each candidate principle: could a sensible enterprise choose the opposite? Does it decide at least one real, recent question? Does its rationale cite the enterprise’s strategy or constraints? Are its implications, including costs, stated? Does it conflict with another principle, and if so, which takes precedence in which circumstances?

**Why it is needed.** Svyatoslav Kotusev’s study of enterprise architecture practice found that principles are among the most common artifacts and among the least effective when written as generic statements. Principles that pass these tests are the exception, and they are the ones that are used.

<a id="sec_6_2_2"></a>

### 6.2.2 Deriving Principles from Strategy

**Definition.** Deriving principles from strategy means starting from the enterprise’s goals, operating model and constraints and asking which recurring architecture choices they imply.

**Purpose.** Principles derived from strategy are specific to the enterprise and defensible in front of executives, because each one can be traced to a decision they have already taken.

**What it includes.** Inputs: strategic goals and differentiating capabilities (Chapters <a href="ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">7</a> and <a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">8</a>), the operating model (<a href="ch20-operating-model-and-organization-design.md#sec-operating-model-organization">Chapter 20</a>), regulatory obligations and the lessons of recent failures. A workshop that lists recurring choices — build or buy, central or local, shared or dedicated, consistent or autonomous — and records the enterprise’s preferred answer and its reasoning. Validation with executives and with the architects and teams who will apply the principles.

**Why it is needed.** Principles copied from a framework or another enterprise describe nobody’s strategy. Derived principles both guide decisions and remind decision makers of the strategy behind them.

<a id="sec_6_2_3"></a>

### 6.2.3 Cascading to Domains and Solutions

**Definition.** Cascading is the refinement of enterprise principles into domain principles — business, data, application, integration, technology, security — and their application in solution and software design.

**Purpose.** Enterprise principles are general by design; domain principles make them actionable for the people who design in each domain, while keeping traceability to the enterprise intent.

**What it includes.** For each domain, a short set of principles, each referencing the enterprise principle it refines. Examples: from “customer data is an enterprise asset” to the data principle “every customer data element has one system of record” and the integration principle “customer data is shared through published events, not by direct database access”. A rule that domain principles must not contradict enterprise principles, and a route for raising conflicts.

**Why it is needed.** Without a cascade, enterprise principles remain abstract and domain architects write their own rules that drift from the enterprise intent. The cascade connects intent to design.

<a id="sec_6_2_4"></a>

### 6.2.4 Making Principles Work in Decisions

**Definition.** Making principles work means using them explicitly in reviews, decision records and trade-off discussions, so that each significant decision states which principles it applies and which it trades off.

**Purpose.** Use keeps principles alive; recording their use shows which ones decide questions and which never do.

**What it includes.** A field in architecture decision records and briefs for the principles applied and the principles traded off. Review questions based on the principles. A yearly analysis of the decision log showing how often each principle was cited, and a revision of principles that were never used or were always overridden.

**Why it is needed.** Principles that never appear in decisions are decoration. The decision log of <a href="ch01-enterprise-architecture-foundations.md#sec-enterprise-architecture-foundations">Chapter 1</a> makes their use measurable.

<a id="sec_6_2_5"></a>

### 6.2.5 Handling Conflicts Between Principles

**Definition.** A principle conflict arises when applying one principle in a decision means weakening another — for example, consistency across channels against local autonomy, or reuse of a shared platform against speed of delivery for one team.

**Purpose.** Recognizing conflicts explicitly turns them from hidden disagreements into trade-offs that are decided by the right people with the right information.

**What it includes.** Known tensions recorded with the principle set, with guidance on which principle usually prevails and in which circumstances. A requirement that decision records name the principles traded off. Escalation of significant conflicts to the authority that owns the principles. Periodic review of recurring conflicts, which may show that a principle needs refinement.

**Why it is needed.** Every useful set of principles contains tensions, because the enterprise’s goals conflict. Sets that pretend otherwise lead to decisions that cite only the principle that supports the preferred answer.

<a id="sec_6_2_6"></a>

### 6.2.6 Communicating Principles

**Definition.** Communicating principles means making them known, understood and remembered by the people who take architecture decisions, through formats and channels that suit each audience.

**Purpose.** A principle that decision makers cannot recall at the moment of choice has no influence, however well it is written.

**What it includes.** A one-page summary with each principle’s name, statement and a one-line rationale. Short case stories of decisions where each principle applied, drawn from the decision log. Inclusion in onboarding for architects, product managers and team leads. References to principles in review templates, brief templates and paved road documentation, so that people meet them in their daily work.

**Why it is needed.** Principles are usually published once, with a launch message, and forgotten. Embedding them in the artifacts people already use keeps them present without campaigns.

**Example.** The reference retailer derived its ten principles in two workshops with the executive team. They included “buy for parity, build for differentiation”, “one system of record per business object”, “customer journeys are consistent across channels” and “important business services tolerate the loss of one site”. In the first year, the 41 logged decisions cited “one system of record” fourteen times and “buy for parity” eleven times; one principle was never cited. It was merged into another and a new one took its place, so the set stayed at ten.

> [!WARNING]
>
> ### Common Pitfall
>
> Too many principles. A set of thirty principles covers every topic, contradicts itself and cannot be remembered. Keep the enterprise set to about ten, push detail into domain principles and standards, and state which principle prevails when two conflict.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who owns the enterprise principles.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Executive committee, drafted by architecture | Principles must guide investment and sourcing | Authority and visibility; slower revision |
> | Architecture board | Principles mainly guide design choices | Fast revision; weaker authority over business choices |
> | Chief architect alone | Early practice | Quick start; risk of being seen as an IT document |

The anatomy and use of principles at solution level — and a library of solution principles such as integration by contract and security by design — are developed in the [*Solutions Architecture Handbook*, Chapter 2](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch02-architecture-principles.md).

<a id="sec-standard-lifecycle"></a>

## 6.3 Policy and Standard Lifecycle

Policies and standards age. Technologies reach end of support, regulations change and new options appear. Without a lifecycle, a standards catalogue fills with obsolete entries and teams stop consulting it. This section explains how to manage each policy and standard from proposal to retirement. <a href="#fig-6-3">Figure 6.3</a> shows the lifecycle states of a standard.



<a id="fig-6-3"></a>

![The lifecycle states of a standard](../../assets/diagrams/rendered/ch06-lifecycle.png)

*Figure 6.3: The lifecycle states of a standard*



<a id="sec_6_3_1"></a>

### 6.3.1 Lifecycle States

**Definition.** Lifecycle states classify each standard by what teams may do with it: proposed, trial, active, contained and retired, or an equivalent scheme such as adopt, trial, assess and hold.

**Purpose.** States tell teams at a glance whether a choice is preferred, permitted under conditions, tolerated for existing use only or forbidden, and they let the enterprise phase technologies in and out deliberately.

**What it includes.** Proposed: under evaluation, not for production. Trial: allowed for named initiatives with learning goals. Active: the preferred or permitted choice. Contained: existing use tolerated, no new use, with a plan to move away. Retired: no longer allowed, with remaining instances treated as exceptions. Dates for each transition and the criteria for moving between states.

**Why it is needed.** A list of approved standards with no states cannot express “we still run it, but do not start anything new on it”, which is the most important message during any migration.

<a id="sec_6_3_2"></a>

### 6.3.2 Proposing and Approving Standards

**Definition.** Standard approval is the process by which a proposed standard is evaluated, consulted on and approved by the authority appropriate to its scope and impact.

**Purpose.** A clear route lets teams propose new standards when the existing ones do not meet their needs, and keeps the enterprise from adopting standards that nobody will follow.

**What it includes.** A proposal with the need, options considered, the recommended standard, its cost and its implications for existing systems. Consultation with the teams affected. Approval by a technology or design authority for most standards, and by the architecture board for standards with enterprise-wide cost or risk. Publication in the catalogue with an owner and a review date.

**Why it is needed.** Standards imposed without consultation are bypassed; standards that cannot be proposed by teams become outdated. An open route keeps the catalogue current and accepted.

<a id="sec_6_3_3"></a>

### 6.3.3 Review, Renewal and Retirement

**Definition.** Standard review is the periodic or event-driven reassessment of a standard’s state, and retirement is its removal from use with a managed migration.

**Purpose.** Reviews keep the catalogue aligned with the market, the enterprise’s strategy and vendors’ support dates.

**What it includes.** A review date on every standard, typically yearly for technology standards and every two or three years for policies. Event triggers: end-of-support announcements, security incidents, regulatory changes, repeated exception requests. A retirement plan for each standard moved to contained, with the systems affected, the target alternative and the funding.

**Why it is needed.** Unreviewed standards keep teams on technologies the market has left, and retirements without plans leave contained technologies in use indefinitely.

<a id="sec_6_3_4"></a>

### 6.3.4 Publishing and Finding Standards

**Definition.** Publication is how standards are made available to the people who must apply them: format, location, search and notification of changes.

**Purpose.** A standard that cannot be found when a decision is taken has no effect.

**What it includes.** One catalogue, searchable by domain, technology and lifecycle state, linked from the architecture repository (<a href="ch05-modelling-and-architecture-repository.md#sec-modelling-repository">Chapter 5</a>) and from the paved roads that implement each standard. Short entries with the statement first and the detail after. Change notifications to subscribers. Machine-readable entries where pipelines and guardrails consume them.

**Why it is needed.** Standards scattered across documents, wikis and slide decks are consulted only when a reviewer insists. A single catalogue, especially one that pipelines read, is consulted every day.

<a id="sec_6_3_5"></a>

### 6.3.5 Responding to Regulatory Change

**Definition.** Regulatory response is the process of translating a new or changed regulation into changes to policies, standards, guardrails and the architecture itself, with a clear owner and timeline.

**Purpose.** It ensures that obligations are met by design rather than by last-minute projects, and that the architecture practice contributes its knowledge of where the obligations land in the landscape.

**What it includes.** A regulatory watch, shared with legal and compliance functions. An impact analysis that maps each obligation to policies, standards and repository elements, such as the applications that process personal data or support important business services. Changes to the normative hierarchy, with effective dates. Initiatives on the roadmap for changes the architecture needs. Evidence requirements agreed with compliance.

The EU AI Act shows why the watch must continue after a regulation is adopted. <span data-source="eu-regulation-2024-1689">Regulation (EU) 2024/1689</span> applies in phases, and Regulation (EU) 2026/1744, the Digital Omnibus on AI, moved the main obligations for high-risk systems to December 2027 for the areas listed in Annex III and to August 2028 for AI in regulated products. Enterprises that had written the original dates into standards and roadmap initiatives had to change them; those that kept the dates in one place with an owner changed one record (Section 22.3.3).

**Why it is needed.** Regulations such as those on operational resilience, data protection or artificial intelligence have architectural consequences. When the response is left to compliance alone, it produces documents; when architecture is involved, it produces changes to systems and controls.

**Example.** The reference retailer’s catalogue held 186 entries, each with a state, an owner and a review date. In the first yearly review, 23 entries were moved to contained and 9 retired, among them two database versions approaching end of support; the catalogue was published as code (<a href="ch05-modelling-and-architecture-repository.md#sec-modelling-repository">Chapter 5</a>) so that the deployment pipelines could read the lifecycle states.

> [!WARNING]
>
> ### Common Pitfall
>
> Standards without review dates. The catalogue grows by addition only, and teams find that half its entries describe products the market has moved on from. Put a review date on every entry and treat an expired date as a finding.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how standards are approved.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Tiered: design authority for most, board for enterprise-wide | Most enterprises | Proportionate speed; needs clear criteria for tiers |
> | Architecture board for all | Small catalogue; high-risk environment | Consistent; slow and a bottleneck |
> | Communities of practice propose, authority ratifies | Strong engineering culture | High acceptance; requires active communities |

<a id="sec-guardrails-paved-roads"></a>

## 6.4 Guardrails and Paved Roads

Reviews do not scale; automation and convenience do. A guardrail checks or enforces a standard automatically. A paved road — also called a golden path — provides a ready-made, supported way to build that complies by default. Together they move most compliance from review boards into platforms and pipelines. <a href="#fig-6-4">Figure 6.4</a> shows standards implemented as paved roads and guardrails.



<a id="fig-6-4"></a>

![Standards implemented as paved roads and guardrails](../../assets/diagrams/rendered/ch06-guardrails.png)

*Figure 6.4: Standards implemented as paved roads and guardrails*



A paved road becomes real when a platform enforces it and a pipeline checks it. At solution level, guardrails are built into the platform so that compliance is the default, as the *Solutions Architecture Handbook* explains in [Section 17.7](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch17-platform-architecture.md#sec_17_7). Inside each system, the same standards become static analysis rules and quality gates in the build, covered in the *Software Architecture Handbook* in [Section 17.4](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch17-code-quality.md#sec-static-analysis).

<a id="sec_6_4_1"></a>

### 6.4.1 Guardrails

**Definition.** A guardrail is an automated control that prevents, detects or reports deviation from a standard or policy — for example, a cloud policy that blocks unencrypted storage, a pipeline check that rejects a retired library version or a monitor that flags an unregistered interface.

**Purpose.** Guardrails enforce standards consistently at the moment of change, without the delay and inconsistency of manual review.

**What it includes.** Preventive guardrails, which block non-compliant actions. Detective guardrails, which find and report deviations after the fact. Advisory guardrails, which warn without blocking. Each guardrail linked to the standard or policy it implements, with an owner and a route for justified deviations. Policy as code, in which rules are written in a policy language and tested like other code.

**Why it is needed.** A standard checked only in reviews is enforced only when a reviewer notices. A guardrail is enforced every time, which both raises compliance and frees reviewers for judgement.

<a id="sec_6_4_2"></a>

### 6.4.2 Paved Roads

**Definition.** A paved road is a pre-built, supported path for a common kind of work — such as a service template, a pipeline, a data product template or a landing zone — that embeds the relevant standards so that teams following it comply without extra effort.

**Purpose.** Paved roads make the compliant choice the easiest one. Teams choose them because they are faster, not because they are mandated.

**What it includes.** Templates and scaffolding, shared pipelines, pre-approved infrastructure modules, documentation and support from a platform team. A clear statement of which standards the road satisfies, so that initiatives on the road need no review for those standards. A route for teams that need to leave the road, with the obligations that come with doing so.

**Why it is needed.** Teams under schedule pressure take the shortest route. If the shortest route is compliant, compliance follows; if it is not, no amount of review will keep up. Platform teams and internal developer platforms, discussed in <a href="ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy">Chapter 14</a>, are the usual owners of paved roads.

<a id="sec_6_4_3"></a>

### 6.4.3 Choosing What to Automate

**Definition.** Choosing what to automate means deciding, for each standard, whether it is best enforced by a guardrail, built into a paved road, checked in review or left to judgement.

**Purpose.** Automation has costs — building, maintaining and handling false positives — and not every standard is precise enough to automate. The choice puts each standard where it is enforced most effectively.

**What it includes.** Criteria: how precisely the standard can be expressed, how often it applies, the impact of a violation and the cost of a false positive. A typical result: configuration and technology standards automated; architectural choices such as integration style built into paved roads; trade-offs between principles left to reviews.

**Why it is needed.** Automating everything produces brittle checks that teams learn to bypass; automating nothing leaves reviewers checking versions and settings. A deliberate split puts human attention where it adds value.

<a id="sec_6_4_4"></a>

### 6.4.4 Measuring Guardrail and Paved Road Effectiveness

**Definition.** Effectiveness measures show whether guardrails and paved roads achieve their purpose: compliance, speed and adoption.

**Purpose.** The measures justify the investment in platforms and automation and show where the roads are not meeting teams’ needs.

**What it includes.** Share of new initiatives on a paved road. Guardrail violations by type and trend. False-positive rate. Time from idea to production on and off the road. Number of review findings that a guardrail could have caught. Feedback from teams that left the road and why.

**Why it is needed.** A paved road that few teams use is a sign that it does not meet their needs, not that teams are disobedient. Measures tell the platform and architecture teams what to improve.

<a id="sec_6_4_5"></a>

### 6.4.5 Policy as Code

**Definition.** Policy as code is the practice of expressing policies and standards as machine-readable rules, kept in version control, tested and evaluated automatically by policy engines in pipelines, platforms and runtime environments.

**Purpose.** It gives guardrails the same engineering discipline as software: review, testing, versioning and traceable deployment, and it lets one rule be applied consistently in many places.

**What it includes.** A policy language and engine, chosen as a platform standard. Rules organized by the policy or standard they implement, with identifiers that link back to the catalogue. Unit tests for rules, including cases that must pass and must fail. Staged rollout from advisory to detective to preventive. Reporting of evaluations to a central view used by governance and audit.

**Why it is needed.** Guardrails configured by hand in many consoles drift and cannot be audited. Policy as code makes the enforced rule set visible, reviewable and consistent, and lets the enterprise show auditors exactly which rules are applied where.

**Example.** The reference retailer implemented 14 of its standards as guardrails in its cloud landing zone and deployment pipelines, and offered three paved roads: a customer-facing web service, an event-driven integration and a data product. After a year, 70% of new services started on a paved road, and architecture reviews no longer checked technology versions or encryption settings.

> [!WARNING]
>
> ### Common Pitfall
>
> Guardrails without a deviation route. A preventive guardrail blocks a legitimate need, the team cannot proceed and someone disables the control. Every preventive guardrail needs a fast, recorded route for justified deviations.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how strongly to enforce a standard.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Preventive guardrail | Precise standard; high impact of violation | Strong compliance; needs deviation route and low false positives |
> | Paved road with detective guardrail | Common work; standards embedded in templates | High adoption and speed; deviations found after the fact |
> | Review only | Judgement-based standards; rare cases | Flexible; slow and inconsistent |

Guardrails and fitness functions at solution level are described in the [*Solutions Architecture Handbook*, Section 4.3](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch04-architecture-governance.md#sec_4_3).

<a id="sec-exceptions-dispensations"></a>

## 6.5 Exceptions and Dispensations

No set of standards fits every case. An exception, or dispensation, is a recorded, approved, time-bound permission to deviate. Handled well, exceptions protect delivery and reveal standards that need to change. Handled badly, they become a permanent second rulebook. <a href="#fig-6-5">Figure 6.5</a> shows the exception process.



<a id="fig-6-5"></a>

![The exception process](../../assets/diagrams/rendered/ch06-exceptions.png)

*Figure 6.5: The exception process*



<a id="sec_6_5_1"></a>

### 6.5.1 The Exception Request

**Definition.** An exception request is a structured application to deviate from a policy or standard for a defined scope and period, with the reasons and the risks stated.

**Purpose.** It makes the deviation a decision with an owner rather than a silent departure.

**What it includes.** The standard affected, the scope of the deviation, the reason — such as cost, time, technical constraint or business need — the risks introduced, the mitigations, the proposed duration and the plan to return to compliance or the case for changing the standard.

**Why it is needed.** Deviations happen whether or not they are requested. A request process brings them into view, where their risks and costs can be weighed.

<a id="sec_6_5_2"></a>

### 6.5.2 Risk-Based Decision Authority

**Definition.** Risk-based authority assigns the decision on each exception to a level matched to its risk: a domain architect for minor deviations, the design authority for significant ones and the architecture board or risk committee for deviations from policies with regulatory or enterprise-wide impact.

**Purpose.** It decides most exceptions quickly, close to the work, and escalates only those that need wider judgement.

**What it includes.** Criteria for each level, such as the criticality of the systems affected, the policy involved and the duration. Service levels for decisions. Involvement of risk or security functions where their policies are affected. Recording of the decision with its conditions.

**Why it is needed.** Sending all exceptions to one board makes the board a bottleneck and encourages teams to deviate without asking. Proportionate authority keeps the process fast enough to be used.

<a id="sec_6_5_3"></a>

### 6.5.3 The Exception Register and Expiry

**Definition.** The exception register records every approved exception with its scope, conditions, owner and expiry date, and is reviewed regularly.

**Purpose.** It turns exceptions from forgotten permissions into managed, temporary risks.

**What it includes.** One register, linked to the repository elements affected. An expiry date on every exception, with reminders before it. At expiry, one of three decisions: remediated, renewed with a new justification or the standard changed. Reports by domain, standard and age for the governance forums of <a href="ch18-enterprise-architecture-governance.md#sec-ea-governance">Chapter 18</a>.

**Why it is needed.** Exceptions without expiry accumulate until the real standard is the exception. Expiry forces the decision that should have been taken: comply, justify again or change the rule.

<a id="sec_6_5_4"></a>

### 6.5.4 Learning from Exceptions

**Definition.** Learning from exceptions means analysing the pattern of requests to find standards that no longer fit, missing paved roads and recurring constraints.

**Purpose.** Exceptions are the best evidence of where the normative framework is failing the people who must follow it.

**What it includes.** A periodic analysis of exception requests by standard and reason. A trigger for a standard review when a standard attracts repeated requests for the same reason. Feedback to platform teams when exceptions arise from gaps in paved roads. A record of standards changed as a result.

**Why it is needed.** If one standard draws a third of all exceptions, the standard is the problem. Treating each request in isolation hides that signal.

<a id="sec_6_5_5"></a>

### 6.5.5 Exceptions as Technical Debt

**Definition.** Treating exceptions as technical debt means recording the cost of each deviation — extra operating effort, risk, future migration — in the enterprise’s debt register and linking it to the roadmap.

**Purpose.** It makes the long-term cost of exceptions visible to the people who fund the roadmap, so that remediation competes for funding on equal terms with new features.

**What it includes.** An estimate of the remediation cost and the cost of carrying the deviation, entered when the exception is approved. Links from exceptions to the applications and capabilities affected. Aggregation by domain for the investment discussions of <a href="ch17-investment-portfolio-and-value-management.md#sec-investment-value">Chapter 17</a>. Remediation work packages placed on the roadmap of <a href="ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">Chapter 16</a>.

**Why it is needed.** Exceptions are approved one at a time, each looking cheap. Aggregated as debt, they often show that a domain carries a large hidden liability, which changes investment priorities.

**Example.** In its first year, the reference retailer approved 31 exceptions, with a median duration of nine months. Eleven concerned the same messaging standard, which did not allow the event streaming needed for the order orchestration work of <a href="ch08-business-capability-modelling.md#sec-business-capability-modelling">Chapter 8</a>; the standard was revised, and those exceptions were closed. Six expired exceptions were remediated on time, and four were renewed with new plans.

> [!WARNING]
>
> ### Common Pitfall
>
> Permanent exceptions. Exceptions are granted “until further notice” and never reviewed, and the register becomes a list of systems that ignore the standards. Put an expiry date on every exception and decide at expiry, every time.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how exceptions are decided.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Risk-based tiers with service levels | Most enterprises | Fast for most; escalation where it matters |
> | Single board for all exceptions | Few exceptions; high-risk sector | Consistent; slow and avoided |
> | Self-declared with detective review | Mature teams; strong guardrails | Very fast; relies on honest declaration and audits |

Exceptions and risk acceptance for an individual solution are covered in the [*Solutions Architecture Handbook*, Section 4.5](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch04-architecture-governance.md#sec_4_5).

<a id="sec-principles-worked-example"></a>

## 6.6 Worked Example — Harmonizing Principles and Standards After the Acquisition

*In practice:* After the acquisition of the regional competitor, the reference retailer had two sets of principles, two standards catalogues and two cloud environments with different rules. The integration programme needed one normative framework before the first transition architecture began, so that teams from both companies designed to the same rules.

**Context and constraints.** The retailer’s own framework had ten principles, six policies and the 186-entry catalogue. The acquired company had twenty-two principles, no formal policies beyond security and a catalogue of about 120 entries, many without owners. Both companies used the same public cloud provider but different landing zones. The first tranche of the integration programme (<a href="ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-adjacent-frameworks">Chapter 4</a>) was due to start in four months.

**Step 1 — Principles.** The architects compared the two sets against the qualities of <a href="#sec_6_2_1">Section 6.2.1</a>. Fourteen of the acquired company’s principles were platitudes or duplicates. Two expressed ideas missing from the retailer’s set — local assortment decisions and supplier collaboration — and one of them became an eleventh enterprise principle after executive validation.

**Step 2 — Standards mapping.** Each entry in the acquired catalogue was mapped to the retailer’s catalogue: equivalent, conflicting or additional. Conflicts were resolved by the design authority, using the retailer’s principles and the cost of migration as criteria. Conflicting technologies in use at the acquired company were placed in the contained state with retirement dates aligned with the integration tranches.

**Step 3 — Guardrails.** The retailer’s landing zone guardrails were applied to the acquired company’s cloud accounts in detective mode for two months, then in preventive mode once the findings had been addressed.

**Step 4 — Exceptions.** Systems of the acquired company that could not comply before their planned retirement received time-bound exceptions, linked to the tranche in which they would be retired.

**Step 5 — Communication and onboarding.** The architects ran six short sessions for the acquired company’s architects, team leads and platform engineers. Each session started from the principles and their rationale, then walked through the paved roads that implemented the standards most relevant to the audience. The combined catalogue was published as code, so that engineers from both companies could propose changes by pull request from the first week.

**Step 6 — Measuring adoption.** The architects agreed three measures with the integration programme: the share of new services in the acquired business started on a paved road, the number of open detective findings in its cloud accounts and the number of acquisition-related exceptions past their expiry date. The measures were reported at each tranche review, next to the programme’s own progress measures, so that the normative framework was seen as part of integration rather than as a separate compliance exercise.

**Principle conflict.** The new principle on local assortment decisions conflicted with “one system of record per business object” when the acquired stores wanted to keep their own assortment tool. The architecture board decided that local teams would make assortment decisions in the enterprise assortment application, using a local planning view, so that the decision rights stayed local while the system of record stayed single. The decision record named both principles and the reasoning.

**Alternatives considered.** The acquired team proposed merging both catalogues and allowing either company’s standards for three years. The architects showed that this would double the cost of the shared platform and leave teams without a basis for design choices in the integration. A “big bang” switch to the retailer’s standards was also rejected, because it would have stopped delivery in the acquired business.

**Failure scenario.** When the guardrails switched to preventive mode, a store replenishment job at the acquired company failed because it wrote to unencrypted storage that the detective phase had flagged but nobody had fixed. Stores received no replenishment for one night. The team restored the job under an emergency exception, encrypted the storage within a week and added a rule that detective findings on important business services block the switch to preventive mode until resolved.

**Outcome.** One normative framework was in force three weeks before the first tranche started. After a year, the combined catalogue had 204 entries, 41 exceptions related to the acquisition were open, each with an expiry linked to a tranche, and the share of new services on a paved road in the acquired business had reached 55%.

<a id="tbl-6-2"></a>



Table 6.2: Reference retailer principles and standards facts

| Fact | Value |
|:---|:---|
| Enterprise principles | 10, then 11 after the acquisition |
| Architecture-relevant policies | 6 |
| Standards catalogue | 186 entries; 204 after harmonization |
| First yearly review | 23 contained, 9 retired |
| Guardrails in landing zone and pipelines | 14 standards automated |
| Paved roads | 3 (web service, event-driven integration, data product) |
| New services on a paved road | 70% (retailer); 55% (acquired business, after a year) |
| Exceptions in the first year | 31; median duration 9 months |
| Acquisition-related open exceptions | 41, each linked to an integration tranche |



> [!NOTE]
>
> ### Review Checklist — Enterprise Principles, Policies and Standards
>
> - Each normative document states its level: principle, policy, standard, guideline or pattern.
> - Enterprise principles are about ten, derived from strategy and each with rationale and implications.
> - Each principle has a reasonable opposite and has decided at least one real question.
> - Domain principles reference the enterprise principles they refine.
> - Decision records state the principles applied and traded off, and their use is analysed yearly.
> - Policies have an owner, an approval authority and a review date.
> - Every standard is verifiable and has an owner, a lifecycle state and a review date.
> - Contained standards have retirement plans with affected systems, alternatives and funding.
> - The standards catalogue is searchable and machine-readable where pipelines consume it.
> - Precise, high-impact standards are enforced by guardrails, with a route for justified deviations.
> - Paved roads embed standards, and initiatives on them skip the corresponding reviews.
> - Adoption of paved roads and guardrail findings are measured.
> - Exceptions are decided by risk-based authority, registered and given an expiry date.
> - Repeated exceptions trigger a review of the standard concerned.

<a id="sec_6_7"></a>

## 6.7 Chapter Review

<a id="sec_6_7_1"></a>

### 6.7.1 Key Takeaways

- Normative content comes as principles, policies, standards and guidelines that differ in generality, authority and enforceability; confusing them makes compliance impossible to check.
- Good principles are few, specific to the enterprise and argued, and they change behaviour because they sometimes say no.
- Policies and standards age, so they need a lifecycle with owners, review dates and an approval route proportionate to their reach.
- Reviews do not scale; guardrails enforce a standard automatically and paved roads make the compliant way the easiest one.
- An exception is a recorded, approved and time-bound permission to deviate, decided by risk-based tiers.

<a id="sec_6_7_2"></a>

### 6.7.2 Review Questions

1.  How do principles, policies, standards and guidelines differ, and what goes wrong when they are confused (<a href="#sec-principles-hierarchy">Section 6.1</a>)?
2.  What makes a principle change behaviour, and who should own the enterprise principles (<a href="#sec-writing-principles">Section 6.2</a>)?
3.  When should a standard be enforced by a preventive guardrail, by a paved road with a detective guardrail, or by review only (<a href="#sec-guardrails-paved-roads">Section 6.4</a>)?
4.  How should exceptions be decided, and why must they be time-bound (<a href="#sec-exceptions-dispensations">Section 6.5</a>)?
5.  In the acquisition example, why were the guardrails applied in detective mode before preventive mode, and how was the conflict over the local assortment tool resolved (<a href="#sec-principles-worked-example">Section 6.6</a>)?

<a id="sec_6_8"></a>

## 6.8 Further Reading

<!-- library:further-reading ch06 -->

- The Open Group. *The TOGAF Standard, 10th Edition: Fundamental Content*. The Open Group, 2025. Architecture principles, their components and the qualities of a good set.
- Kotusev, S. *The Practice of Enterprise Architecture: A Modern Approach to Business and IT Alignment*. SK Publishing, 2nd edition, 2021. Principles, policies and standards as artifacts and their use in practice.
- Hohpe, G. *The Software Architect Elevator*. O’Reilly Media, 2020. Standards, decisions and the architect’s role in making the right thing easy.
- Ray, J. *Policy as Code: Improving Cloud Native Security*. O’Reilly, 2024. Writing and testing policies as code.

<!-- /library -->

- *Solutions Architecture Handbook*, [Chapter 2](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch02-architecture-principles.md) and [Chapter 4](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch04-architecture-governance.md): principles, standards, guardrails and exceptions for a solution.
- This chapter in the security trilogy: *Security Architecture Handbook*, [Chapter 22, Security Governance, Compliance and Regulation](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch22-security-governance-compliance-and-regulation.md#sec-governance-compliance-regulation).
- Section 6.4 in the security trilogy: *Security Architecture Handbook*, [Section 2.3, Engagement Models with Delivery Teams](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch02-security-architecture-practice.md#sec-security-practice-engagement); *Secure Software Delivery Handbook*, [Section 1.4, Secure by Design and by Default](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch01-secure-software-delivery-foundations.md#sec-secure-by-design-default), [Section 2.4, Building the Programme Roadmap](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch02-secure-development-programmes-and-maturity.md#sec-programme-roadmap) and [Section 23.3, Paved Roads and the Platform Team](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch23-measuring-and-scaling-secure-delivery.md#sec-paved-roads).

---

← [5. Modelling and the Architecture Repository](ch05-modelling-and-architecture-repository.md) · [Contents](../../README.md) · [7. Strategy and Business Motivation](ch07-strategy-and-business-motivation.md) →
