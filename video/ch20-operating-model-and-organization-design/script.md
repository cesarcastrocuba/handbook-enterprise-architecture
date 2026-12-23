---
book: enterprise-architecture-handbook
book_commit: e119b60ea0f8f13aff027fc5dc280dfd61055dab
subject:
  kind: chapter
  source: manuscript/chapters/ch20-operating-model-and-organization-design.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Enterprise Architecture Handbook: chapter 20, Operating Model and Organization Design

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. A `figure` scene draws the chapter's own
figure from `assets/diagrams/src/` and reveals its parts (`reveal`) as the narration names them.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and one line on what the chapter covers
- source: chapter opening and Key Takeaway
- caption: Teams around value streams.

Choose an operating model that states which processes and data are shared, and design platforms to
match it. Organize persistent teams around value streams, and keep the skills that differentiate the
enterprise.

## 2. Four operating models

- layout: figure
- visual: Figure 20.1, the four operating models revealed in turn
- source: 20.1 Operating Models: Integration and Standardization
- figure: ch20-operating-models
- reveal: coord @coordination | uni @unification | div @diversification | rep @replication

Four operating models differ in what is shared. Coordination shares data but keeps processes local.
Unification shares both data and processes. Diversification runs independent units. And replication
shares processes but keeps data local.

## 3. Worked example: technology around value streams

- layout: list
- visual: how the retailer reorganized its technology teams
- source: 20.6 Worked Example — Organizing Technology Around Value Streams
- screen: Four domains, thirty-one products @domains | Twenty-six stream-aligned teams @teams |
  Differentiating products built in-house @differentiating | *Ten weeks down to two @weeks

In the worked example, the capability map defined four technology domains and thirty-one products.
Twenty-six stream-aligned teams were supported by platform, enabling and specialist teams.
Differentiating products were staffed with internal engineers, and parity products used managed
services. After two years, changes across storefront and orders took two weeks instead of ten.

## 4. Review checklist

- layout: list
- visual: four of the chapter's review questions, one by one
- source: Review Checklist, Operating Model and Organization Design
- screen: What is shared, stated @shared | One capability model @capability | Products follow
  capabilities @product | *Teams match the target architecture @team

Before a review, ask four questions. Does the operating model say what is shared? Do organization
and architecture use the same capability model? Do product boundaries follow capabilities and
journeys, not existing applications? And do team boundaries match the target architecture?

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Architecture Handbook.
