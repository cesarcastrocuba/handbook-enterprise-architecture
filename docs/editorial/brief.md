# Editorial brief — *Enterprise Architecture Handbook*

| Field | Value |
| --- | --- |
| Status | **Approved** — Gate 1, 2026-12-07 |
| Approval evidence | Owner approval of the merge of [PR #1](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/pull/1) |
| Version | 0.1 |
| Date | 2026-12-07 |
| Repository | `handbook-enterprise-architecture` |
| Catalog slug | `enterprise-architecture-handbook` |
| Decision owner | Project owner |
| Related documents | [Outline](outline.md) · [`AGENTS.md`](../../AGENTS.md) |

## 1. Approval status

Approved at Gate 1 on 2026-12-07, when the owner approved the merge of PR #1. The owner also agreed
the chapter structure (23 chapters in five parts, including a chapter on frameworks adjacent to
enterprise architecture), the reference scenario and the use of external sources beyond the owner's
library. This approval does not cover the pilot (Gate 3) or any chapter text.

## 2. Purpose

This is the third book of an architecture trilogy. The *Solutions Architecture Handbook* designs one
solution across several systems and teams; the *Software Architecture Handbook* gives one system its
internal structure. Both assume an enterprise context — principles, standards, a portfolio, a
roadmap — that neither explains. This book provides it: how an organization decides which
capabilities, information, applications and technologies it needs, in which order to change them,
and how those decisions are governed, funded and measured.

## 3. Reader and reader promise

**Primary readers:**

- enterprise architects, domain architects and chief architects;
- solutions architects moving into enterprise or domain roles;
- IT strategy, portfolio and transformation leads who work with architects;
- business architects and analysts responsible for capability and value-stream models.

Readers know the basics of software delivery and solution design. No specific framework, tool,
industry or cloud provider is assumed.

**After reading, the reader can:**

1. set up and run an enterprise architecture practice that fits the organization's operating model;
2. apply and tailor enterprise architecture frameworks, and relate them to adjacent governance,
   service-management and delivery frameworks;
3. translate strategy into capabilities, value streams and information models;
4. assess and rationalize application, integration, data and technology portfolios;
5. build roadmaps and transition architectures and connect them to investment decisions;
6. govern, measure and evolve the enterprise landscape, including AI adoption and sustainability.

**Reader promise.** *This book teaches how to turn an organization's strategy into a coherent,
funded and governed change of its business and technology landscape — and how to show that it is
working.*

## 4. Scope

**In scope:**

- the EA practice: mandate, operating models, roles, engagement and maturity;
- enterprise architecture frameworks (TOGAF Standard and ADM, Zachman, FEAF, DoDAF, NAF, UAF,
  ISO/IEC/IEEE 42010, 42020 and 42030) and adjacent frameworks (COBIT, ISO/IEC 38500, ITIL,
  ISO/IEC 20000, IT4IT, SAFe and lean portfolio management, PMBOK, PRINCE2, MSP, BIZBOK, BABOK,
  DAMA-DMBOK and industry reference models);
- modelling with ArchiMate, metamodels and the architecture repository;
- enterprise principles, policies, standards and dispensations;
- strategy, business motivation, capabilities, value streams, processes and organization;
- enterprise information and data architecture and data governance;
- application, integration, technology, cloud and platform portfolios;
- enterprise security architecture, risk, compliance and operational resilience;
- gap analysis, roadmaps, transition architectures, investment and value management;
- EA governance, transformation, mergers and acquisitions, operating model and organization design;
- measuring EA, enterprise AI strategy and governance, sustainability and responsible technology.

**Out of scope** (covered by the sibling books and cross-referenced after this book's own
treatment)

- design and documentation of one solution (HLD, ICD, solution ADRs, solution reviews) — *Solutions
  Architecture Handbook*;
- internal structure of one system (styles, modules, domain models, code) — *Software Architecture
  Handbook*;
- product-specific configuration and certification preparation for any framework.

## 5. Editorial stance

- **Vendor-neutral.** Products, tools and cloud providers appear only as labelled examples.
- **Framework-neutral.** Frameworks are presented as sources of practice to tailor, not as a single
  method to follow; no framework's certification syllabus is reproduced.
- **Decision-oriented.** Every section closes with an example, a common pitfall and a decision
  trade-off.
- **No duplication with the sibling books.** A shared topic is first explained from the enterprise
  perspective; only then does a linked note point to the section of the *Solutions Architecture
  Handbook* or *Software Architecture Handbook* that treats it in depth. A cross-reference never
  stands alone.
- **Evidence over assertion.** No invented sources, measurements or validation claims. Proprietary
  analyst models are described generically and not attributed to reports that cannot be verified.

## 6. Structure and length

Five parts and 23 chapters, plus front matter, appendices and references. The full outline is in
[`outline.md`](outline.md).

| Part | Chapters | Question |
| --- | --- | --- |
| I — Foundations and practice | 1–6 | What is EA, how is it practised, and which frameworks, models and rules does it use? |
| II — Strategy and business architecture | 7–10 | How does strategy become capabilities, value streams and information? |
| III — Application and technology portfolio | 11–15 | Which applications, integrations, technologies and controls does the enterprise need? |
| IV — Planning, investment and governance | 16–18 | In which order does the landscape change, who pays, and who decides? |
| V — Change, organization and emerging topics | 19–23 | How does the enterprise transform, organize, measure itself and adopt AI responsibly? |

Target: 6,500–9,000 words per chapter (about 7,500 on average), consistent with the sibling books.
Each chapter uses DOT-rendered figures and tables inside its units, as they do. Length comes from
additional units and fuller worked examples, not padding.

## 7. Reference scenario

The online checkout of the sibling books (Order, Inventory, Payments and Notification services;
500 order submissions per second at peak; acknowledgment within 2 seconds at p99; order states
ACCEPTED → PAYMENT\_PENDING → CONFIRMED or REJECTED) becomes one capability of a fictitious
**mid-size omnichannel retailer** that sells through stores, its web storefront and marketplaces.

- **Strategy:** double online sales in three years, unify the customer experience across channels
  and reduce IT cost per order.
- **Starting landscape:** an on-premises ERP (the one in *Solutions Architecture Handbook* A.6) as the
  system of record for inventory and invoices, an e-commerce platform, a store system, a SaaS CRM, a
  data warehouse and about 150 applications with overlaps.
- **Events used in examples:** the acquisition of a regional competitor with its own ERP, an
  operational-resilience regulation, the staged retirement of the ERP and the adoption of generative
  AI in customer service.

Canonical facts of the scenario are fixed in a table in Appendix A, so that worked examples remain
consistent and can be turned into DocForge cases.

## 8. Sources

Sources come from the owner's reference library and from external standards and books agreed by the
owner on 2026-12-07; they are recorded per chapter in [`outline.md`](outline.md). Only current
editions are cited, each edition is checked before citation, and every source requires a rights
check before any quotation or figure is reused.
