← [Introduction](introduction.md) · [Contents](../../README.md) · [1. Enterprise Architecture Foundations](../chapters/ch01-enterprise-architecture-foundations.md) →

<a id="sec_the_enterprise_architect_role"></a>

# The Enterprise Architect Role

The enterprise architect is accountable for the coherence of the enterprise’s landscape as it changes: that its capabilities, information, applications and technologies fit together, that change moves them towards an agreed target, and that the decisions which shape them are taken knowingly, by the right people, with the right information. The role works further from code and closer to strategy and investment than any other architecture role. It works mostly through other people’s decisions: executives who set direction, portfolio boards that fund change, domain and solutions architects who design it and teams who build it. Its results are visible over years, in an estate that becomes simpler, safer and easier to change. The rest of this handbook describes the knowledge the role applies; this section describes how the role works.

<a id="B_sec_responsibilities_manusc_47d8cda7b5"></a>

## Responsibilities

<div class="rc2-list-group">

1.  **Direction.** Translate strategy into architecture direction: drivers, goals and outcomes, a target expressed in capabilities and platforms, and principles that guide decisions (Chapters <a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">6</a> and <a href="../chapters/ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">7</a>).
2.  **Models of the enterprise.** Keep the shared models current and used: capabilities, value streams, information, applications, interfaces and technology, held in a repository that others trust (Chapters <a href="../chapters/ch05-modelling-and-architecture-repository.md#sec-modelling-repository">5</a> and <a href="../chapters/ch08-business-capability-modelling.md#sec-business-capability-modelling">8</a>–13).
3.  **Portfolios.** Assess the application, integration, data and technology portfolios and recommend what to invest in, tolerate, migrate or retire (Chapters <a href="../chapters/ch11-application-portfolio-management.md#sec-application-portfolio-management">11</a>–<a href="../chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy">14</a>).
4.  **Roadmaps.** Turn the target into gaps, work packages, transition architectures and roadmaps that the enterprise can fund and deliver (<a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">Chapter 16</a>).
5.  **Investment.** Bring architecture into business cases, prioritization and benefits tracking, so that money follows the target (<a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-investment-value">Chapter 17</a>).
6.  **Governance.** Design and run governance that is proportionate to risk, mostly automated and fast for routine change (Chapters <a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">6</a>, <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">15</a> and <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-ea-governance">18</a>).
7.  **Change and people.** Support transformation, organization design and the adoption of new ways of working, and grow architectural thinking across the enterprise (Chapters <a href="../chapters/ch19-enterprise-transformation-and-modernization.md#sec-transformation-modernization">19</a> and <a href="../chapters/ch20-operating-model-and-organization-design.md#sec-operating-model-organization">20</a>).
8.  **Evidence.** Measure the practice and the health of the estate, and report honestly on what architecture has changed (<a href="../chapters/ch21-measuring-enterprise-architecture.md#sec-measuring-ea">Chapter 21</a>).

</div>

<a id="B_sec_chief_enterprise_domain_3c23797bf6"></a>

## Chief, Enterprise, Domain and Solutions Architects

Enterprise architecture is a set of activities before it is a set of job titles. In a small enterprise, one person may hold the chief and enterprise architect roles and act as domain architect for several domains. In a large one, each role is held by several people. What matters is that the activities are performed and that everyone knows who performs them. The following table shows a typical allocation in a federated practice (R responsible, A accountable, C consulted, I informed).

<a id="tbl-0-7"></a>



Table 0.7: Typical allocation of enterprise architecture activities

| Activity | Chief architect | Enterprise architect | Domain architect | Solutions architect | Business and portfolio owners |
|:---|:---|:---|:---|:---|:---|
| Architecture principles and enterprise standards | A | R | C | C | C |
| Strategic target and long-range vision | A | R | C | I | C |
| Domain targets and roadmaps | C | C | A/R | C | C |
| Capability map and enterprise information model | C | A/R | R | I | C |
| Application dispositions within a domain | I | C | A/R | C | C |
| Architecture section of business cases | I | C | R | R | A |
| Cross-domain decisions and tier 1 reviews | A | R | R | C | I |
| Solution designs and their conformance | I | I | C | A/R | I |
| Exceptions with enterprise impact | A | R | C | R | C |
| EA scorecard and practice improvement | A | R | C | I | I |



The chief architect owns the practice and the enterprise target, and represents architecture to the executive. Enterprise architects own cross-cutting models, principles and standards, and the coherence of the target. Domain architects own the target and roadmap of a business domain and take most of its architecture decisions. Solutions architects design solutions within that context and bring evidence back from delivery. Business and portfolio owners decide what is funded and own the benefits; architects inform those decisions but do not take them.

<a id="B_sec_architecture_in_the_ent_fc32cb3960"></a>

## Architecture in the Enterprise’s Decision Cycles

The enterprise architect works mostly inside the enterprise’s existing decision cycles rather than in separate architecture activities. Architecture has most influence in the following places:

- **Strategy and planning.** Contributing the capability view, the state of the estate and the feasibility of strategic options when strategy is set or revised (<a href="../chapters/ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">Chapter 7</a>).
- **Portfolio and budget cycles.** Providing the architecture criteria, dependency map and architecture section of business cases when initiatives are selected and funded (<a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-investment-value">Chapter 17</a>).
- **Initiative start.** Issuing an architecture brief that states the context, constraints and decisions for each significant initiative (Chapters <a href="../chapters/ch02-enterprise-architecture-practice.md#sec-enterprise-architecture-practice">2</a> and <a href="../chapters/ch03-enterprise-architecture-frameworks.md#sec-enterprise-architecture-frameworks">3</a>).
- **Design authority and domain councils.** Taking cross-domain and domain decisions and reviewing high-risk designs (<a href="../chapters/ch18-enterprise-architecture-governance.md#sec-ea-governance">Chapter 18</a>).
- **Procurement.** Ensuring that supplier contracts include architecture clauses on standards, data, exit and resilience (Chapters <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-ea-governance">18</a> and <a href="../chapters/ch20-operating-model-and-organization-design.md#sec-operating-model-organization">20</a>).
- **Risk and resilience reviews.** Mapping important business services and their dependencies, and placing vulnerabilities on the roadmap (<a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">Chapter 15</a>).
- **Quarterly roadmap updates.** Revising transitions, dependencies and confidence as delivery and strategy change (<a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">Chapter 16</a>).

Outside these cycles, most of the architect’s time goes into conversations: with executives about direction, with domain leaders about trade-offs, with teams about guardrails and with suppliers about roadmaps. Models and documents are the record of those conversations, not a substitute for them.

<a id="B_sec_working_with_executives_65d0af2ca0"></a>

## Working with Executives

Executives fund architecture only if it helps them decide. The enterprise architect speaks their language: outcomes, risks, costs and options, expressed through capabilities and value streams rather than systems. The architect brings a small number of clear choices with their consequences, not a catalogue of models. The architect also says when a desired outcome is not feasible with the estate as it is, and what would make it feasible. A good test is whether an executive would notice if the architecture practice disappeared: if the answer is no, the practice is not yet in the decisions that matter.

<a id="B_sec_working_with_solutions__f6873cc026"></a>

## Working with Solutions and Software Architects

Enterprise architects depend on solutions and software architects to turn direction into working systems, and on their evidence to keep the target realistic. The relationship works when the enterprise level provides clear context — principles, standards, paved roads, target platforms and priorities — and does not design solutions itself. Solutions architects then make most decisions within that context and escalate only those with enterprise impact. Information flows upward as well: what was actually built, what it costs and where the estate constrains delivery. The companion books describe the same relationship from the other side: the *Solutions Architecture Handbook* in its chapter on governance and the *Software Architecture Handbook* in its section on the software architect role.

<a id="B_sec_competencies_and_anti_p_1d18b25a3c"></a>

## Competencies and Anti-Patterns

The enterprise architect combines breadth across business and technology with depth in at least one area, such as business architecture, data, integration or security. <a href="../chapters/ch02-enterprise-architecture-practice.md#sec-enterprise-architecture-practice">Chapter 2</a> describes competencies and development paths in detail. In practice, the following distinguish effective enterprise architects:

- **Business fluency.** Understanding how the enterprise makes money, serves customers and manages risk, well enough to speak with business leaders as a peer.
- **Systems thinking.** Seeing how a change in one capability, application or platform affects the rest of the enterprise.
- **Judgement about detail.** Knowing how much modelling a decision needs, and stopping there.
- **Influence without authority.** Persuading through evidence, options and relationships rather than through approval rights.
- **Honesty.** Reporting what is not working, including in the architecture practice itself.

Common anti-patterns are equally recognizable:

- **The ivory tower.** Producing models and standards in isolation and presenting them as finished.
- **The gatekeeper.** Measuring the role by the number of approvals and rejections rather than by better decisions.
- **The framework purist.** Applying every phase and artifact of a framework regardless of need.
- **The solution designer.** Designing individual solutions instead of the context in which solutions are designed.
- **The technology enthusiast.** Promoting new technologies without a business case or a plan for what they replace.
- **The historian.** Documenting the current estate in great detail without ever changing it.

The role is demanding because its results are indirect and slow. It is worthwhile because no other role is placed to keep an enterprise’s landscape coherent as it changes.

---

← [Introduction](introduction.md) · [Contents](../../README.md) · [1. Enterprise Architecture Foundations](../chapters/ch01-enterprise-architecture-foundations.md) →
