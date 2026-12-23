---
book: enterprise-architecture-handbook
book_commit: e119b60ea0f8f13aff027fc5dc280dfd61055dab
subject:
  kind: chapter
  source: manuscript/chapters/ch06-enterprise-principles-policies-and-standards.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Enterprise Architecture Handbook: chapter 6, Enterprise Principles, Policies and Standards

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. A `figure` scene draws the chapter's own
figure from `assets/diagrams/src/` and reveals its parts (`reveal`) as the narration names them.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and one line on what the chapter covers
- source: chapter opening and Key Takeaway
- caption: Few principles, owned standards.

Keep principles few and argued, standards specific and owned, and enforcement automatic wherever
possible. Treat every exception as information: either the standard is wrong, or the case is really
special.

## 2. From strategy to guardrails

- layout: figure
- visual: Figure 6.1, the normative hierarchy revealed level by level
- source: 6.1 From Principles to Standards: the Hierarchy
- figure: ch06-hierarchy
- reveal: strat @strategy | pr @principles | pol @policies | std @standards | gd @guidelines | gr
  @guardrails

Strategy and business drivers come first. Enterprise principles say why, and what in general.
Policies state mandatory intent, each with an owner. Standards are specific, measurable
requirements. Guidelines and patterns recommend practice, and guardrails and paved roads build the
standards in, often automatically.

## 3. Worked example: after the acquisition

- layout: list
- visual: how two sets of principles and standards became one
- source: 6.6 Worked Example — Harmonizing Principles and Standards After the Acquisition
- screen: Fourteen platitudes or duplicates dropped @fourteen | Catalogues mapped, conflicts decided
  @mapped | Guardrails: detective, then preventive @guardrails | *Exceptions that expire with
  retirement @exceptions

In the worked example, fourteen of the acquired company's twenty-two principles were platitudes or
duplicates, and were dropped. The two standards catalogs were mapped, and the design authority
decided each conflict. Cloud guardrails ran in detective mode for two months, then in preventive
mode. Systems due for retirement got exceptions that expire with their retirement.

## 4. Review checklist

- layout: list
- visual: four of the chapter's review questions, one by one
- source: Review Checklist, Enterprise Principles, Policies and Standards
- screen: Each document states its level @level | About ten principles, argued @ten | Each principle
  decided a real question @decided | *Verifiable, owned standards @verifiable

Before a review, ask four questions. Does each normative document state its level? Are there about
ten enterprise principles, each with rationale and implications? Has each principle decided at least
one real question? And is every standard verifiable, with an owner, a lifecycle state and a review
date?

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Architecture Handbook.
