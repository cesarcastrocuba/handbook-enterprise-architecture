---
book: enterprise-architecture-handbook
book_commit: e119b60ea0f8f13aff027fc5dc280dfd61055dab
subject:
  kind: chapter
  source: manuscript/chapters/ch02-enterprise-architecture-practice.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Enterprise Architecture Handbook: chapter 2, The Enterprise Architecture Practice

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. A `figure` scene draws the chapter's own
figure from `assets/diagrams/src/` and reveals its parts (`reveal`) as the narration names them.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and one line on what the chapter covers
- source: chapter opening and Key Takeaway
- caption: A practice designed around decisions.

Design the practice around the decisions it must influence. Write a charter with mandate and
decision rights, choose an operating model that fits the enterprise, and publish a small catalog of
services. A practice that is easy to use early is consulted early.

## 2. Engaging the practice

- layout: figure
- visual: Figure 2.4, the engagement flow revealed from demand to the repository update
- source: 2.4 Engagement Model and Architecture Services
- figure: ch02-engagement
- reveal: idea @idea | brief @brief | sol @solution | rev @review | upd @repository

Engagement starts with an idea or a demand. Triage leads to an architecture brief: the capabilities,
principles, target state and constraints. A solutions architect designs the solution from it. A
light alignment review follows, and then the repository and roadmap are updated, ready for the next
initiative.

## 3. Worked example: a federated practice

- layout: list
- visual: how the retailer's practice grew into a federated model
- source: 2.6 Worked Example — Standing Up a Federated Practice at the Reference Retailer
- screen: A federated model, core of three @federated | Domain architects for three divisions
  @domain | Nine services, briefs in eight days @catalog | *A council every two weeks @council

In the worked example, the retailer moved to a federated practice, with a core of three architects.
Domain architects joined for commerce, merchandising and supply chain. The catalog kept nine
services, and briefs now take eight days. A council meets every two weeks to keep the domains
consistent. After eighteen months, ninety-two percent of significant initiatives had a brief.

## 4. Review checklist

- layout: list
- visual: four of the chapter's review questions, one by one
- source: Review Checklist, The Enterprise Architecture Practice
- screen: A charter with a named sponsor @charter | Portfolio and procurement hooks @hooks | An
  operating model that fits @operating | *Shared models and a decision forum @shared

Before a review, ask four questions. Does a charter, approved by a named sponsor, state scope and
decision rights? Do portfolio and procurement hooks engage the practice when they should? Does the
operating model match the enterprise's? And do shared models and a decision forum keep a federated
practice coherent?

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Architecture Handbook.
