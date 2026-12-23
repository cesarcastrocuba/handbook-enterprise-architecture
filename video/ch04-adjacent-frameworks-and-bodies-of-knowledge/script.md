---
book: enterprise-architecture-handbook
book_commit: e119b60ea0f8f13aff027fc5dc280dfd61055dab
subject:
  kind: chapter
  source: manuscript/chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Enterprise Architecture Handbook: chapter 4, Adjacent Frameworks and Bodies of Knowledge

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. A `figure` scene draws the chapter's own
figure from `assets/diagrams/src/` and reveals its parts (`reveal`) as the narration names them.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and one line on what the chapter covers
- source: chapter opening and Key Takeaway
- caption: Connected by interface, not by territory.

Map every adjacent framework to the architecture practice by interface, not by territory. For each
one, name what architecture gives it, what it gives architecture, and the one artifact or decision
point both use.

## 2. The interfaces

- layout: figure
- visual: Figure 4.8, revealed from the practice to each adjacent framework
- source: 4.8 Mapping Frameworks to the Enterprise Architecture Practice
- figure: ch04-mapping
- reveal: ea @practice | gov @governance | svc @service | del @portfolio | know @bodies

At the center is the architecture practice, with its tailored framework. Governance gives it a
mandate and objectives. It gives service management standards and lifecycles, and it gives portfolio
and delivery a roadmap and guardrails. Bodies of knowledge and reference models give it content and
vocabulary.

## 3. Worked example: before the audit

- layout: list
- visual: how the retailer removed duplicate checks across frameworks
- source: 4.9 Worked Example — Aligning Architecture with the Management Frameworks of the Reference
  Retailer
- screen: Fourteen touchpoints in one initiative @fourteen | Two conformance checks kept of five
  @two | One shared application inventory @inventory | *Nine weeks to start, now six @weeks

In the worked example, one initiative met fourteen framework touchpoints, and five of them checked
architecture conformance. Only two checks were kept: the brief review in the portfolio flow, and the
design authority above a risk threshold. The repository and the configuration database now share one
application inventory. The time from approval to delivery fell from nine weeks to six.

## 4. Review checklist

- layout: list
- visual: four of the chapter's review questions, one by one
- source: Review Checklist, Adjacent Frameworks and Bodies of Knowledge
- screen: Direction from the governing body @governing | Objectives mapped, with evidence @mapped |
  A shared application identifier @identifier | *Review and change approval split by risk @risk

Before a review, ask four questions. Does the governing body give direction on the target state? Is
the practice mapped to governance objectives, with working records as evidence? Do the repository
and the configuration database share an application identifier? And is the boundary between
architecture review and change approval defined by risk?

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Architecture Handbook.
