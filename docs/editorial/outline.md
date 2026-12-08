# Outline — *Enterprise Architecture Handbook*

| Field | Value |
| --- | --- |
| Status | **Approved** — Gate 2, 2026-12-07 |
| Approval evidence | Owner approval of the merge of [PR #1](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/pull/1) |
| Version | 0.1 |
| Date | 2026-12-07 |
| Depends on | [Editorial brief](brief.md) approval (Gate 1) |
| Profile | `standard` `1.1.0` |
| Pilot | Section 8.2 Building a Capability Map — Gate 3 approved 2026-12-07 ([PR #2](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/pull/2)) |

Every chapter opens with *When to Use This Chapter* and *Key Takeaway* and ends with a *Worked
Example* (with its *Review Checklist*) and *Further Reading*; those elements are not repeated below.
"SA" refers to the *Solutions Architecture Handbook* and "SwA" to the *Software Architecture
Handbook*. A ⚠ marks a topic with a counterpart there: this book treats it from the enterprise
perspective first and then links to the sibling section.

The toolkit groups the reading order into front matter, chapters, appendices and references; the
five parts below are an editorial grouping, presented in the introduction.

## Front matter

- **Document Control**
- **Introduction** — Purpose · Scope · Enterprise, Solutions and Software Architecture: the Trilogy ·
  Audience and Prerequisites · How to Use This Handbook · Conventions · Reference Scenario
- **The Enterprise Architect Role** — Responsibilities and Accountabilities · Working with the
  Executive Team, Business and Portfolio Management · Working with Solutions and Software Architects
  (RACI consistent with SA) · Competencies and Career Paths · Anti-Patterns

## Part I — Foundations and practice

### Chapter 1 — Enterprise Architecture Foundations

1.1 What Enterprise Architecture Is and Is Not · 1.2 The Enterprise as a System: Business, Data,
Application and Technology · 1.3 Value and Outcomes of Enterprise Architecture · 1.4 Enterprise,
Solutions and Software Architecture ⚠ SA role, SwA 1 · 1.5 Schools and Approaches to Enterprise
Architecture

*Sources:* TOGAF Standard 10th ed.; Enterprise Architecture as Strategy; The Practice of Enterprise
Architecture 2nd ed.; The Software Architect Elevator; Software Architecture in Practice 4th ed.

### Chapter 2 — The Enterprise Architecture Practice

2.1 Mandate and Charter · 2.2 Operating Models of the EA Function: Central, Federated and Embedded ·
2.3 Roles and Competencies · 2.4 Engagement Model and Architecture Services ⚠ SA role · 2.5
Enterprise Architecture in Agile and Product Organizations

*Sources:* The Practice of Enterprise Architecture; The Software Architect Elevator; Team Topologies;
TOGAF Standard (Architecture Capability).

### Chapter 3 — Enterprise Architecture Frameworks ⚠ SA 8

3.1 The TOGAF Standard and the ADM in Practice · 3.2 Tailoring and Iterating the ADM · 3.3 The
Zachman Framework · 3.4 Government and Defense Frameworks: FEAF, DoDAF, NAF and UAF · 3.5
ISO/IEC/IEEE 42010, 42020 and 42030 · 3.6 Lightweight and Agile Enterprise Architecture · 3.7
Selecting and Combining Enterprise Architecture Frameworks

*Sources:* TOGAF Standard 10th ed. (Fundamental Content, Series Guides); Zachman (1987); FEAF v2;
DoDAF 2.02; NAF v4; OMG UAF; ISO/IEC/IEEE 42010:2022, 42020:2019, 42030:2019; The Practice of
Enterprise Architecture.

### Chapter 4 — Adjacent Frameworks and Bodies of Knowledge ⚠ SA 8.2.5, 8.2.6

4.1 IT Governance: ISO/IEC 38500 and COBIT · 4.2 Service Management: ITIL and ISO/IEC 20000 · 4.3
The IT Value Chain: IT4IT · 4.4 Scaled Agile and Lean Portfolio Management: SAFe and Alternatives ·
4.5 Programme and Project Management: PMBOK, PRINCE2 and MSP · 4.6 Bodies of Knowledge: BIZBOK,
BABOK and DAMA-DMBOK · 4.7 Industry Reference Models: APQC PCF, ARTS, BIAN and TM Forum · 4.8
Mapping Frameworks to the EA Practice

*Sources:* ISO/IEC 38500; COBIT 2019; ITIL 4 and ITIL Version 5; ISO/IEC 20000-1:2018; IT4IT Standard
3.0.1; SAFe 6.0; PMBOK Guide 7th ed.; PRINCE2; MSP; BIZBOK Guide; BABOK Guide v3; DAMA-DMBOK 2nd ed.;
APQC PCF; ARTS; BIAN; TM Forum ODA; Succeeding with Agile.

### Chapter 5 — Modelling and the Architecture Repository ⚠ SA 5, SwA 22

5.1 Metamodels and the Content Framework · 5.2 ArchiMate Modelling · 5.3 Viewpoints and Stakeholder
Communication · 5.4 Repository, Inventories and Configuration Data · 5.5 Repository Data Quality and
Ownership · 5.6 Enterprise Models as Code

*Sources:* ArchiMate 3.2 Specification; Enterprise Architecture at Work 4th ed.; TOGAF Standard
(Architecture Content); Documenting Software Architectures; Living Documentation.

### Chapter 6 — Enterprise Principles, Policies and Standards ⚠ SA 2, SA 4.5

6.1 From Principles to Standards: the Hierarchy · 6.2 Writing and Cascading Enterprise Principles ·
6.3 Policy and Standard Lifecycle · 6.4 Guardrails and Paved Roads · 6.5 Exceptions and Dispensations

*Sources:* TOGAF Standard (Architecture Principles); The Software Architect Elevator; Policy as Code;
The Practice of Enterprise Architecture.

## Part II — Strategy and business architecture

### Chapter 7 — Strategy and Business Motivation ⚠ SA 1

7.1 From Strategy to Architecture · 7.2 Motivation Modelling: Drivers, Goals and Outcomes · 7.3
Business Model and Ecosystem Analysis · 7.4 Strategic Analysis Techniques, including Wardley Maps ·
7.5 Architecture Vision and Stakeholder Management

*Sources:* Good Strategy/Bad Strategy; Business Model Generation; Wardley Maps; ArchiMate
(Motivation and Strategy elements); TOGAF Standard (Phase A); Software Architecture in Practice.

### Chapter 8 — Business Capability Modelling ⚠ SwA 8

8.1 Capabilities, Processes and Functions · 8.2 Building a Capability Map · 8.3 Capability
Assessment and Heat Maps · 8.4 Capability-Based Planning · 8.5 Capabilities, Domains and Bounded
Contexts

*Sources:* BIZBOK Guide; TOGAF Series Guide (Business Capabilities); Business Architecture (Ulrich
and McWhorter); Learning Domain-Driven Design; Domain-Driven Design.

### Chapter 9 — Value Streams, Processes and Organization

9.1 Value Streams · 9.2 Value Stream Mapping and Flow · 9.3 Business Process Architecture and Process
Reference Frameworks · 9.4 Organization Mapping · 9.5 Customer Journeys and Omnichannel

*Sources:* BIZBOK Guide; TOGAF Series Guide (Value Streams); Value Stream Mapping (Martin and
Osterling); APQC PCF; ArchiMate.

### Chapter 10 — Enterprise Information and Data Architecture ⚠ SA 9, SwA 10

10.1 Enterprise Information Model · 10.2 Data Domains and Ownership · 10.3 Data Strategy and Data
Products · 10.4 Master and Reference Data Strategy · 10.5 Data Governance Organization · 10.6 Privacy
and Data Ethics Governance · 10.7 Analytics and Data Platform Portfolio

*Sources:* DAMA-DMBOK 2nd ed.; Data Management at Scale; Data Mesh; Building an Event-Driven Data
Mesh; Fundamentals of Data Engineering; Architecting Data and Machine Learning Platforms.

## Part III — Application and technology portfolio

### Chapter 11 — Application Portfolio Management ⚠ SA 11

11.1 Application Inventory · 11.2 Business and Technical Fit · 11.3 Portfolio Rationalization · 11.4
Lifecycle and Obsolescence · 11.5 SaaS, Shadow IT and End-User Computing · 11.6 Application Landscape
Views

*Sources:* The Practice of Enterprise Architecture; Solution Architecture Patterns for Enterprise;
TOGAF Standard (Application Architecture).

### Chapter 12 — Enterprise Integration and API Strategy ⚠ SA 10, SwA 12, SwA 14

12.1 Integration Landscape Assessment · 12.2 Integration Styles at Enterprise Scale · 12.3 API
Strategy and API Products · 12.4 Event and Streaming Backbone · 12.5 Integration Governance and
Enablement · 12.6 Partner and Ecosystem Integration

*Sources:* APIs: A Strategy Guide; Enterprise Integration Patterns; Building Event-Driven
Microservices; Data Management at Scale; Solution Architecture Patterns for Enterprise.

### Chapter 13 — Technology Architecture and Standards ⚠ SA 12, SA 18.2.1

13.1 Technology Reference Model · 13.2 Standards Catalogue and Technology Radar · 13.3 Technology
Lifecycle and Obsolescence · 13.4 Innovation and Emerging Technology Management · 13.5 Hosting and
Infrastructure Portfolio · 13.6 Technical Debt at Portfolio Level

*Sources:* TOGAF Standard (Technology Architecture); Software Engineering at Google; Refactoring at
Scale; Solution Architecture Patterns for Enterprise.

### Chapter 14 — Cloud and Platform Strategy ⚠ SA 12, SA 17, SA 18.2.2

14.1 Enterprise Cloud Strategy · 14.2 Adoption Frameworks and Landing Zones · 14.3 Multi-Cloud,
Sovereignty and Exit · 14.4 Platform Portfolio · 14.5 Cloud Financial Management at Enterprise Scale

*Sources:* Enterprise Cloud Strategy 2nd ed.; Platform Strategy; Cloud FinOps; Platform Engineering
on Kubernetes; Wardley Maps; provider adoption frameworks as labelled examples.

### Chapter 15 — Enterprise Security Architecture and Risk ⚠ SA 13, SA 8.4, SwA 18

15.1 Security Architecture Frameworks: SABSA · 15.2 Enterprise Risk Management and Architecture ·
15.3 Zero Trust as an Enterprise Strategy · 15.4 Identity as an Enterprise Capability · 15.5 Control
Frameworks and Compliance Mapping · 15.6 Operational Resilience and Continuity

*Sources:* Enterprise Security Architecture (SABSA); NIST CSF 2.0; ISO/IEC 27001:2022; ISO
31000:2018; ISO 22301:2019; Regulation (EU) 2022/2554 (DORA); Zero Trust Networks 2nd ed.; Threat
Modeling: A Practical Guide for Development Teams; TOGAF Series Guide (Security Architecture).

## Part IV — Planning, investment and governance

### Chapter 16 — Gap Analysis, Roadmaps and Transition Architectures ⚠ SA 18.3.2

16.1 Baseline and Target Architectures · 16.2 Gap Analysis · 16.3 Work Packages and Dependencies ·
16.4 Transition Architectures · 16.5 Roadmap Formats and Communication · 16.6 Migration Planning

*Sources:* TOGAF Standard (Phases E and F); The Practice of Enterprise Architecture; PMBOK Guide;
MSP.

### Chapter 17 — Investment, Portfolio and Value Management ⚠ SA 18.2

17.1 Business Cases for Architecture · 17.2 Prioritization and Portfolio Balancing · 17.3 Value
Realization and Benefits Tracking · 17.4 Total Cost of Ownership at Enterprise Scale · 17.5 Funding
Models: Project, Product and Lean Portfolio

*Sources:* Project to Product; Cloud FinOps; Integrating ATAM with CBAM; SAFe (Lean Portfolio
Management).

### Chapter 18 — Enterprise Architecture Governance ⚠ SA 4

18.1 Governance Structures: Board, Design Authority and Domain Councils · 18.2 Architecture
Compliance Reviews · 18.3 Architecture Contracts · 18.4 Governance in Federated and Agile Settings ·
18.5 Integrating EA with IT Governance, Service Management and Portfolio Processes · 18.6
Governance Effectiveness

*Sources:* TOGAF Standard (Architecture Governance); COBIT 2019; ISO/IEC 38500; ITIL; IT4IT; Policy
as Code; ISO/IEC/IEEE 42020.

## Part V — Change, organization and emerging topics

### Chapter 19 — Enterprise Transformation and Modernization ⚠ SA 18.1, SwA 23

19.1 Transformation Programmes · 19.2 Portfolio-Level Modernization · 19.3 Mergers, Acquisitions and
Divestitures · 19.4 Change Management and Adoption · 19.5 Why Transformations Fail

*Sources:* Business Architecture (Ulrich and McWhorter); Monolith to Microservices; Refactoring at
Scale; The Mythical Man-Month; Enterprise Cloud Strategy.

### Chapter 20 — Operating Model and Organization Design ⚠ SA 4.10, SwA 24

20.1 Operating Models: Integration and Standardization · 20.2 Product and Project Orientation · 20.3
Team Structures at Enterprise Scale · 20.4 Sourcing, Suppliers and Ecosystems · 20.5 Architecture and
Culture

*Sources:* Enterprise Architecture as Strategy; Team Topologies; Project to Product; Accelerate;
Software Engineering at Google; Succeeding with Agile.

### Chapter 21 — Measuring Enterprise Architecture ⚠ SA 17.9

21.1 EA Maturity Models · 21.2 EA Performance Indicators · 21.3 Delivery and Flow Measures at
Enterprise Level · 21.4 Portfolio Health Measures · 21.5 Using Measures Without Gaming Them

*Sources:* Accelerate; Project to Product; TOGAF Standard (Architecture Maturity); The Practice of
Enterprise Architecture.

### Chapter 22 — Enterprise AI Strategy and Governance ⚠ SA 19, SwA 25

22.1 AI Strategy and Capabilities · 22.2 AI Use-Case Portfolio · 22.3 AI Governance and Regulation ·
22.4 Shared AI Platforms and Data Foundations · 22.5 AI in the EA Practice

*Sources:* NIST AI RMF 1.0; ISO/IEC 42001:2023; Regulation (EU) 2024/1689 (AI Act); Architecting Data
and Machine Learning Platforms; Responsible Software Engineering.

### Chapter 23 — Sustainable and Responsible Enterprise Architecture ⚠ SA 18.3.1

23.1 Sustainability Goals and Reporting · 23.2 Green IT and Software Carbon · 23.3 Responsible
Technology and Ethics · 23.4 Accessibility and Inclusion as Enterprise Standards

*Sources:* ISO/IEC 21031:2024; GHG Protocol; Green Software Foundation guidance; W3C WCAG 2.2;
Responsible Software Engineering.

## Back matter and appendices

- Conclusions
- Appendix A — Worked Enterprise Cases on the Reference Scenario (including the canonical scenario
  facts and the case index)
- Appendix B — Reusable EA Artifact Schemas: Architecture Vision, Statement of Architecture Work,
  Principle, Standard, Dispensation, Application Fact Sheet, Capability Map, Roadmap, Business Case,
  Architecture Contract, Compliance Review Record
- Appendix C — Reference Models and Viewpoints
- Appendix D — EA Governance and Assurance Checklist
- Appendix E — Pattern and Anti-Pattern Catalog
- Appendix F — Decision Catalog
- Appendix G — Standards, Frameworks and Good Practices
- Appendix H — Glossary of Terms and Acronyms
- References

## Source gaps

The owner's library covers platforms, data, integration and organization well but has little on
business architecture, portfolio management and the EA practice. The external sources listed per
chapter fill that gap; their editions are confirmed before each chapter cites them. The owner's
library edition of Software Architecture in Practice (4th ed.) and the TOGAF Standard 10th Edition
are current.
