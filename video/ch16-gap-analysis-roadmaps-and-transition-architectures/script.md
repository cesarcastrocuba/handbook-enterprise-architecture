---
book: enterprise-architecture-handbook
book_commit: e119b60ea0f8f13aff027fc5dc280dfd61055dab
subject:
  kind: chapter
  source: manuscript/chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Enterprise Architecture Handbook: chapter 16, Gap Analysis, Roadmaps and Transition Architectures

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. A `figure` scene draws the chapter's own
figure from `assets/diagrams/src/` and reveals its parts (`reveal`) as the narration names them.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and one line on what the chapter covers
- source: chapter opening and Key Takeaway
- caption: Change derived from explicit gaps.

Describe the baseline and the target only as deeply as decisions need, and derive change from
explicit gaps. Plan a few stable transition architectures that each deliver value, and plan every
migration through to decommissioning.

## 2. From baseline and target to gaps

- layout: figure
- visual: Figure 16.2, revealed from the building blocks to the consolidated gap list
- source: 16.2 Gap Analysis
- figure: ch16-gap
- reveal: base target @baseline | matrix @matrix | gaps @layer | cons @consolidated

Baseline and target building blocks meet in a gap matrix, where each block is kept, added, changed
or removed. The result is a set of gaps for each layer: business, data, application and technology.
They are merged into one consolidated gap list, with owners and priorities.

## 3. Worked example: integrating the acquired retailer

- layout: list
- visual: the gaps, work packages and transitions of the integration roadmap
- source: 16.7 Worked Example — Roadmap for Integrating the Acquired Retailer
- screen: Seventy-four consolidated gaps @gaps | Nineteen work packages @packages | Three
  transitions, one per tranche @transition | *Done in twenty-four months @months

In the worked example, seventy-four consolidated gaps came out of the acquisition. They were grouped
into nineteen work packages, with identity and finance on the critical path. Three transition
architectures matched the program's three tranches, starting with a stable first day. All three were
completed within twenty-four months, and the acquired webshop and core system were retired.

## 4. Review checklist

- layout: list
- visual: four of the chapter's review questions, one by one
- source: Review Checklist, Gap Analysis, Roadmaps and Transition Architectures
- screen: A dated baseline from the repository @baseline | The same views for the target @target |
  Eliminations in the gap matrix @eliminations | *Owned, prioritized gaps @consolidated

Before a review, ask four questions. Are baseline views drawn from a current repository, with their
date? Does the target use the same views as the baseline? Do gap matrices include eliminations, not
only additions? And do consolidated gaps have owners, priorities and explicit deferrals?

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Architecture Handbook.
