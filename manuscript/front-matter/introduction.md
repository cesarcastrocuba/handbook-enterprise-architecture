← [Document Control](document-control.md) · [Contents](../../README.md) · [The Enterprise Architect Role](enterprise-architect-role.md) →

<a id="sec_introduction"></a>

# Introduction

<a id="B_sec_purpose_manuscript_fron_1248837e54"></a>

## Purpose

This handbook is a practitioner reference for turning an organization’s strategy into a coherent, funded and governed change of its business and technology landscape, and for showing that the change is working. It explains what each enterprise architecture concept means, why it matters, which options and trade-offs exist, and how to recognize whether an enterprise architecture practice is creating value. It is written to be consulted while setting up a practice, preparing an investment decision, planning a transformation or reviewing the health of a portfolio, rather than read once from cover to cover.

It is the third book of an architecture trilogy. The *Solutions Architecture Handbook* designs one solution across several systems and teams. The *Software Architecture Handbook* gives one system its internal structure. Both assume an enterprise context — principles, standards, a portfolio, a target and a roadmap — that neither explains. This handbook provides that context: how an enterprise decides which capabilities, information, applications and technologies it needs, in which order to change them, and how those decisions are governed, funded and measured.

<a id="B_sec_objectives_manuscript_f_303ac823e6"></a>

## Objectives

The handbook aims to help an enterprise architect, domain architect or chief architect:

<div class="rc2-list-group">

1.  Set up and run an enterprise architecture practice that fits the organization’s operating model.
2.  Apply and tailor enterprise architecture frameworks, and relate them to adjacent governance, service management and delivery frameworks.
3.  Translate strategy into capabilities, value streams and information models.
4.  Assess and rationalize the application, integration, data and technology portfolios.
5.  Build roadmaps and transition architectures and connect them to investment decisions.
6.  Govern, measure and evolve the enterprise landscape, including AI adoption, sustainability and accessibility.

</div>

<a id="B_sec_scope_manuscript_front__4f6f16a613"></a>

## Scope

**In scope.** The enterprise architecture practice: mandate, operating models, roles and engagement. Enterprise architecture frameworks, including <span data-source="togaf-10-fundamental-content">TOGAF</span>, Zachman, government and defence frameworks and the ISO/IEC/IEEE architecture standards, and the adjacent frameworks and bodies of knowledge that EA must work with: COBIT, <span data-source="iso-iec-38500">ISO/IEC 38500</span>, ITIL, <span data-source="it4it-3-0-1">IT4IT</span>, SAFe, <span data-source="pmi-2025-pmbok-guide-8">PMBOK</span>, PRINCE2, MSP, BIZBOK, BABOK, DMBOK and industry reference models. Modelling and the repository, principles and standards. Strategy, business motivation, capabilities, value streams, processes and enterprise information. Application portfolio management, integration and API strategy, technology standards, cloud and platform strategy, and enterprise security, risk and resilience. Gap analysis, roadmaps, transition architectures, investment and value management, and EA governance. Transformation, mergers and acquisitions, operating model and organization design, measurement of EA, enterprise AI strategy and governance, and sustainable and responsible architecture.

**Out of scope.** The design of individual solutions, such as requirements, high-level designs, interface contracts and solution reviews, which the *Solutions Architecture Handbook* covers. The internal structure of individual systems, such as modules, domain models, APIs and code-level quality, which the *Software Architecture Handbook* covers. Tutorials for specific modelling tools, cloud providers or products. Legal, regulatory, accounting or audit advice: regulations are described so that architects can recognize their consequences, not interpret them.

<a id="B_sec_enterprise_solutions_an_2d42717426"></a>

## Enterprise, Solutions and Software Architecture

Three architecture disciplines overlap but differ in scope, time horizon and audience. This handbook covers enterprise architecture and the interfaces with the other two. <a href="../chapters/ch01-enterprise-architecture-foundations.md#sec-enterprise-architecture-foundations">Chapter 1</a> discusses the boundaries in more depth.

<a id="tbl-0-3"></a>



Table 0.3: Architecture discipline comparison

|  | Enterprise architecture | Solutions architecture | Software architecture |
|:---|:---|:---|:---|
| Scope | The whole organization or a major segment | One solution or programme, often spanning several systems and teams | The internal structure of one system |
| Time horizon | Years | Months to a few years | Releases and iterations |
| Typical concerns | Capabilities, information, portfolios, target state, roadmaps, investment, governance | Cross-system integration, quality attributes, delivery feasibility | Module structure, domain models, interfaces, code quality, evolution |
| Typical artifacts | Capability maps, principles, standards, roadmaps, business cases, architecture contracts | Requirements, high-level designs, interface contracts, review records | Component designs, decision records, fitness functions, code |
| Coverage here | Full coverage | Interfaces: links to the *Solutions Architecture Handbook* | Interfaces: links to the *Software Architecture Handbook* |



The levels exchange decisions in both directions. Enterprise architecture gives solutions and systems their context: principles, standards, paved roads, target platforms and priorities. Solutions and systems give enterprise architecture its evidence: what was actually built, what it costs, where it is constrained. Where a topic appears in more than one book, this handbook treats it at enterprise level first and then points to the companion book that covers the solution or system level, so that readers can move between levels without reading the same material twice.

<a id="B_sec_audience_and_prerequisi_3d2fd5ef43"></a>

## Audience and Prerequisites

The primary readers are enterprise architects, domain architects and chief architects, and solutions architects moving into enterprise or domain roles. IT strategy, portfolio and transformation leads use the handbook to work with architects, and business architects and analysts use it for capability and value stream models. Executives and governance professionals use its checklists to ask informed questions about the enterprise’s landscape.

<a id="tbl-0-4"></a>



Table 0.4: The handbook as a reference for each role and reader

| Profile | What they use the handbook for | Start with |
|:---|:---|:---|
| Chief architect | Setting up, positioning and measuring the practice | The Enterprise Architect Role; Chapters <a href="../chapters/ch01-enterprise-architecture-foundations.md#sec-enterprise-architecture-foundations">1</a>, <a href="../chapters/ch02-enterprise-architecture-practice.md#sec-enterprise-architecture-practice">2</a>, <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-ea-governance">18</a> and <a href="../chapters/ch21-measuring-enterprise-architecture.md#sec-measuring-ea">21</a> |
| Enterprise architect | Frameworks, models, portfolios and roadmaps | Chapters <a href="../chapters/ch01-enterprise-architecture-foundations.md#sec-enterprise-architecture-foundations">1</a>–<a href="../chapters/ch08-business-capability-modelling.md#sec-business-capability-modelling">8</a>, then Parts III and IV |
| Domain architect | Targets and decisions within one domain | Chapters <a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">6</a>, <a href="../chapters/ch08-business-capability-modelling.md#sec-business-capability-modelling">8</a>, <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">10</a>–<a href="../chapters/ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards">13</a> and <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">16</a> |
| Solutions architect moving into EA | The enterprise context of solution decisions | Chapters <a href="../chapters/ch01-enterprise-architecture-foundations.md#sec-enterprise-architecture-foundations">1</a>, <a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">6</a>, <a href="../chapters/ch11-application-portfolio-management.md#sec-application-portfolio-management">11</a>, <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">16</a> and <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-ea-governance">18</a> |
| Business architect or analyst | Strategy, capabilities, value streams and processes | Chapters <a href="../chapters/ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">7</a>–<a href="../chapters/ch09-value-streams-processes-and-organization.md#sec-value-streams-processes-organization">9</a> |
| Data and information architect | Enterprise information, data domains and AI foundations | Chapters <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">10</a> and <a href="../chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-enterprise-ai">22</a> |
| Security and risk architect | Security architecture, risk and resilience | Chapters <a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">6</a> and <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">15</a> |
| Portfolio and transformation lead | Roadmaps, investment, transformation and organization | Chapters <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">16</a>, <a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-investment-value">17</a>, <a href="../chapters/ch19-enterprise-transformation-and-modernization.md#sec-transformation-modernization">19</a> and <a href="../chapters/ch20-operating-model-and-organization-design.md#sec-operating-model-organization">20</a> |
| IT governance or audit professional | Frameworks, governance and controls | Chapters <a href="../chapters/ch03-enterprise-architecture-frameworks.md#sec-enterprise-architecture-frameworks">3</a>, <a href="../chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-adjacent-frameworks">4</a>, <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">15</a> and <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-ea-governance">18</a> |
| Executive sponsor | Value, governance and measures of EA | Chapters <a href="../chapters/ch01-enterprise-architecture-foundations.md#sec-enterprise-architecture-foundations">1</a>, <a href="../chapters/ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">7</a>, <a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-investment-value">17</a> and <a href="../chapters/ch21-measuring-enterprise-architecture.md#sec-measuring-ea">21</a> |



Readers are assumed to know the basics of software delivery and solution design. No specific framework, modelling tool, industry or cloud provider is assumed; where a framework or product is named, it is a labelled example. Specialized concepts are explained where they first appear and listed in the glossary (<a href="../appendices/appendix-h-glossary.md#sec_app_h">Appendix H</a>).

<a id="B_sec_structure_of_the_handbo_09372fb5d4"></a>

## Structure of the Handbook

The chapters are grouped in five parts, each answering one question.

<a id="tbl-0-5"></a>



Table 0.5: Parts of the handbook

| Part | Chapters | Question |
|:---|:---|:---|
| I — The practice and its foundations | <a href="../chapters/ch01-enterprise-architecture-foundations.md#sec-enterprise-architecture-foundations">1</a>–<a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">6</a> | What is enterprise architecture, and how is it practised, framed, modelled and guided? |
| II — Strategy and business architecture | <a href="../chapters/ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">7</a>–<a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">10</a> | How does strategy become capabilities, value streams, processes and information? |
| III — The application and technology landscape | <a href="../chapters/ch11-application-portfolio-management.md#sec-application-portfolio-management">11</a>–<a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">15</a> | How are applications, integration, technology, cloud and security managed as portfolios? |
| IV — Planning, investment and governance | <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">16</a>–<a href="../chapters/ch18-enterprise-architecture-governance.md#sec-ea-governance">18</a> | How does the enterprise move from baseline to target, fund it and govern it? |
| V — Change, organization and emerging topics | <a href="../chapters/ch19-enterprise-transformation-and-modernization.md#sec-transformation-modernization">19</a>–<a href="../chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-sustainable-responsible-ea">23</a> | How does the enterprise transform, organize, measure itself and adopt new concerns? |



- **The Enterprise Architect Role** describes how the role works and how it relates to executives, domain architects, solutions architects and delivery teams.
- **Part I (Chapters <a href="../chapters/ch01-enterprise-architecture-foundations.md#sec-enterprise-architecture-foundations">1</a>–<a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">6</a>)** covers enterprise architecture foundations, the EA practice, EA frameworks, adjacent frameworks and bodies of knowledge, modelling and the architecture repository, and principles, policies and standards.
- **Part II (Chapters <a href="../chapters/ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">7</a>–<a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">10</a>)** covers strategy and business motivation, business capability modelling, value streams, processes and organization, and enterprise information and data architecture.
- **Part III (Chapters <a href="../chapters/ch11-application-portfolio-management.md#sec-application-portfolio-management">11</a>–<a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">15</a>)** covers application portfolio management, enterprise integration and API strategy, technology architecture and standards, cloud and platform strategy, and enterprise security architecture and risk.
- **Part IV (Chapters <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">16</a>–<a href="../chapters/ch18-enterprise-architecture-governance.md#sec-ea-governance">18</a>)** covers gap analysis, roadmaps and transition architectures, investment, portfolio and value management, and EA governance.
- **Part V (Chapters <a href="../chapters/ch19-enterprise-transformation-and-modernization.md#sec-transformation-modernization">19</a>–<a href="../chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-sustainable-responsible-ea">23</a>)** covers enterprise transformation and modernization, operating model and organization design, measuring EA, enterprise AI strategy and governance, and sustainable and responsible EA.
- **Conclusions** draw the cross-cutting principles together. **Appendices** provide worked cases on the reference scenario, reusable artifact schemas, reference models and viewpoints, a governance and assurance checklist, a catalog of patterns and anti-patterns, a decision catalog, the glossary and the answers to the review questions. **References** list the sources cited and recommended for further reading.

Every chapter follows the same anatomy: when to use it, a key takeaway, sections made of units that answer what a concept is, what it is for, what it includes and why it is needed, an example from the reference scenario for each section, a common pitfall, a decision and trade-off table, a worked example, a review checklist, a chapter review and further reading. The chapter review lists the key takeaways and asks five review questions; each question names the section that answers it. Each concept is explained in one primary location and referenced elsewhere.

<a id="B_sec_how_to_use_this_handboo_f1e279ff61"></a>

## How to Use This Handbook

Rows are ordered by the handbook’s reading sequence.

<a id="tbl-0-6"></a>



Table 0.6: Reading routes by need

| If you need to… | Start with |
|:---|:---|
| Explain what enterprise architecture is for | <a href="../chapters/ch01-enterprise-architecture-foundations.md#sec-enterprise-architecture-foundations">Chapter 1</a> |
| Set up or reshape an architecture practice | <a href="../chapters/ch02-enterprise-architecture-practice.md#sec-enterprise-architecture-practice">Chapter 2</a> |
| Choose and tailor a framework | <a href="../chapters/ch03-enterprise-architecture-frameworks.md#sec-enterprise-architecture-frameworks">Chapter 3</a> |
| Connect EA to COBIT, ITIL, SAFe or programme management | <a href="../chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.md#sec-adjacent-frameworks">Chapter 4</a> |
| Build a repository that people actually use | <a href="../chapters/ch05-modelling-and-architecture-repository.md#sec-modelling-repository">Chapter 5</a> |
| Write principles and standards that teams follow | <a href="../chapters/ch06-enterprise-principles-policies-and-standards.md#sec-principles-policies-standards">Chapter 6</a> |
| Turn strategy into architecture direction | <a href="../chapters/ch07-strategy-and-business-motivation.md#sec-strategy-business-motivation">Chapter 7</a> |
| Build a capability map | <a href="../chapters/ch08-business-capability-modelling.md#sec-business-capability-modelling">Chapter 8</a> |
| Analyse a value stream or a cross-unit process | <a href="../chapters/ch09-value-streams-processes-and-organization.md#sec-value-streams-processes-organization">Chapter 9</a> |
| Define data domains, master data or data products | <a href="../chapters/ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data">Chapter 10</a> |
| Rationalize the application portfolio | <a href="../chapters/ch11-application-portfolio-management.md#sec-application-portfolio-management">Chapter 11</a> |
| Set an integration and API strategy | <a href="../chapters/ch12-enterprise-integration-and-api-strategy.md#sec-enterprise-integration-api">Chapter 12</a> |
| Manage technology standards, lifecycle and debt | <a href="../chapters/ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards">Chapter 13</a> |
| Set a cloud and platform strategy | <a href="../chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy">Chapter 14</a> |
| Connect security, risk and operational resilience to architecture | <a href="../chapters/ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-security-risk">Chapter 15</a> |
| Build a roadmap and transition architectures | <a href="../chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-roadmaps-transitions">Chapter 16</a> |
| Prepare a business case or balance the portfolio | <a href="../chapters/ch17-investment-portfolio-and-value-management.md#sec-investment-value">Chapter 17</a> |
| Redesign architecture governance | <a href="../chapters/ch18-enterprise-architecture-governance.md#sec-ea-governance">Chapter 18</a> |
| Plan a transformation, a core replacement or an acquisition | <a href="../chapters/ch19-enterprise-transformation-and-modernization.md#sec-transformation-modernization">Chapter 19</a> |
| Align the organization and teams with the architecture | <a href="../chapters/ch20-operating-model-and-organization-design.md#sec-operating-model-organization">Chapter 20</a> |
| Measure the value of EA and the health of the estate | <a href="../chapters/ch21-measuring-enterprise-architecture.md#sec-measuring-ea">Chapter 21</a> |
| Set an AI strategy and govern AI use | <a href="../chapters/ch22-enterprise-ai-strategy-and-governance.md#sec-enterprise-ai">Chapter 22</a> |
| Address sustainability, ethics and accessibility | <a href="../chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-sustainable-responsible-ea">Chapter 23</a> |
| Assure an architecture or a practice | <a href="../appendices/appendix-d-governance-and-assurance-checklist.md#sec_app_d">Appendix D</a> |



<a id="B_sec_conventions_manuscript__75c5338a5e"></a>

## Conventions

**Normative language.** *Must* marks a condition without which the stated claim does not hold. *Should* marks a recommended default that may be overridden with a recorded reason. *May* marks an option.

**Numbers, frameworks and products.** All numeric targets are illustrative and must be calibrated to each enterprise’s size, sector and constraints. Frameworks, standards and products are named as labelled examples; the handbook does not endorse any vendor.

**Regulation.** Regulations are cited to show their architectural consequences, with the version in force when the text was written. Readers should confirm current requirements with their legal and compliance functions.

**Cross-references.** References such as “<a href="../chapters/ch08-business-capability-modelling.md#sec-building-a-capability-map">Section 8.2</a>”, “<a href="../chapters/ch08-business-capability-modelling.md#fig-8-1">Figure 8.1</a>” or “<a href="../chapters/ch08-business-capability-modelling.md#tbl-8-2">Table 8.2</a>” point within this handbook and, in the digital editions, are links to that place. References to the companion books name them explicitly, as in “the *Solutions Architecture Handbook*, [Section 4.4](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch04-architecture-governance.md#sec_4_4)”; in the digital editions they link to the published companion books. Each reference to a companion book follows the enterprise-level content it complements.

**Sources.** Each chapter’s further reading lists the sources it draws on, including standards and public frameworks beyond the author’s own library.

<a id="B_sec_reference_scenario_manu_7393a6c2e6"></a>

## Reference Scenario

The three handbooks work at different levels of the same kind of organization. This handbook uses a fictitious, mid-size omnichannel retailer. Its assumptions are fixed:

- The retailer sells through about 180 own stores, a web shop and a mobile app, with a call centre and a marketplace channel. The acquired stores later raise the count to about 220. It has about 150 applications, a legacy ERP reaching end of support, an owned primary data centre and a growing cloud estate.
- Its three-year strategy competes on delivery reliability and stock availability: online sales doubled, 80 percent of online orders promised from a single view of stock, and technology cost per order reduced by 20 percent.
- During the strategy, it acquires a regional competitor and introduces generative AI in customer service. It also becomes subject to <span data-source="eu-directive-2022-2555">NIS2</span> continuity duties (Article 21), for which the board sets an impact tolerance per important business service.
- Its enterprise architecture practice is federated: a small core team with domain architects for commerce, merchandising and supply chain.

The companion books design and build an online checkout, which their case sites place in a separate online retailer. It is not one of this retailer’s applications. Where this book cites it, it shows a solution shaped by an enterprise brief. Its Order service, Inventory, Payments and Notification services realize capabilities like Order Capture and Order Payment Handling (<a href="../chapters/ch08-business-capability-modelling.md#sec-business-capability-modelling">Chapter 8</a>). Numbers in examples, such as application counts, lead times and cost reductions, illustrate the reasoning and are not benchmarks. <a href="../appendices/appendix-a-worked-cases.md#sec_app_a">Appendix A</a> assembles the worked examples into one consistent case and lists the canonical facts of the scenario.

---

← [Document Control](document-control.md) · [Contents](../../README.md) · [The Enterprise Architect Role](enterprise-architect-role.md) →
