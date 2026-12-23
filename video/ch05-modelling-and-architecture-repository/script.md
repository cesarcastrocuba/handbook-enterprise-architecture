---
book: enterprise-architecture-handbook
book_commit: e119b60ea0f8f13aff027fc5dc280dfd61055dab
subject:
  kind: chapter
  source: manuscript/chapters/ch05-modelling-and-architecture-repository.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Enterprise Architecture Handbook: chapter 5, Modelling and the Architecture Repository

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. A `figure` scene draws the chapter's own
figure from `assets/diagrams/src/` and reveals its parts (`reveal`) as the narration names them.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and one line on what the chapter covers
- source: chapter opening and Key Takeaway
- caption: Model only what supports a decision.

Model only what supports a decision, in one metamodel and one repository, with an owner for every
element type and a measured standard of data quality. A small model that people trust is worth more
than a large one nobody updates.

## 2. The data quality cycle

- layout: figure
- visual: Figure 5.5, the repository's data quality cycle revealed step by step
- source: 5.5 Repository Data Quality and Ownership
- figure: ch05-data-quality
- reveal: def @define | load @load | att @attest | meas @measure | use @use

Repository quality is a cycle. Define the mandatory attributes and their owners. Load data from
authoritative sources. Owners attest it periodically. Measure completeness, freshness and accuracy.
Use the data in decisions and reports, and feed what you learn back into the definitions.

## 3. Worked example: a trusted repository

- layout: list
- visual: how the retailer made its repository good enough for the regulator
- source: 5.7 Worked Example — Building a Trusted Repository at the Reference Retailer
- screen: Questions turned into the metamodel @metamodel | Interfaces harvested from catalogues
  @harvested | An owner for every application @owner | *Completeness from sixty-one to ninety-three
  percent @completeness

In the worked example, the risk committee's questions became changes to the metamodel, such as an
important business service element. Interfaces were harvested from the gateway and integration
catalogs, and every application got a business and a technical owner. Resilience views are generated
nightly. Completeness rose from sixty-one to ninety-three percent in nine months.

## 4. Review checklist

- layout: list
- visual: four of the chapter's review questions, one by one
- source: Review Checklist, Modelling and the Architecture Repository
- screen: Every element traces to a decision @element | Conventions for naming and granularity
  @conventions | Generated views @generated | *A source and an owner for every type @authoritative

Before a review, ask four questions. Does every element type in the metamodel trace to a question or
decision? Do conventions define naming, granularity and layout? Are views for recurring decisions
generated from the repository? And does every element type have an authoritative source and an
owner?

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Architecture Handbook.
