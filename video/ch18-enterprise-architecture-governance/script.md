---
book: enterprise-architecture-handbook
book_commit: e119b60ea0f8f13aff027fc5dc280dfd61055dab
subject:
  kind: chapter
  source: manuscript/chapters/ch18-enterprise-architecture-governance.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Enterprise Architecture Handbook: chapter 18, Enterprise Architecture Governance

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. A `figure` scene draws the chapter's own
figure from `assets/diagrams/src/` and reveals its parts (`reveal`) as the narration names them.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and one line on what the chapter covers
- source: chapter opening and Key Takeaway
- caption: Review in proportion to risk.

Give each decision a clear owner and forum, and review in proportion to risk. Automate guardrails as
policy as code, so most compliance is checked without a meeting, and measure governance by the speed
and quality of its decisions.

## 2. Tiered reviews

- layout: figure
- visual: Figure 18.2, the review tiers revealed from triage to the conformance statement
- source: 18.2 Architecture Compliance Reviews
- figure: ch18-reviews
- reveal: triage @triage | t1 @full | t2 @domain | t3 @self | out @conformance

Every initiative is triaged by risk and scope. The riskiest get a full review by the design
authority. Others get a domain review. The rest use self-assessment and automated checks. Every path
ends in a conformance statement and an entry in the decision log.

## 3. Worked example: from gate to guardrails

- layout: list
- visual: how the retailer redesigned its architecture governance
- source: 18.7 Worked Example — Redesigning Governance from Gate to Guardrails
- screen: Fourteen decision types, each with a forum @fourteen | A weekly design authority @weekly |
  Eighteen standards as policy as code @eighteen | *Reviews in six days, not four weeks @days

In the worked example, a decision rights matrix gave each of fourteen decision types a forum. A
monthly board became a quarterly board, a weekly design authority and four domain councils. Eighteen
standards became automated policies, first warning, then enforcing. Reviews now take six working
days instead of four weeks, and most initiatives need no meeting at all.

## 4. Review checklist

- layout: list
- visual: four of the chapter's review questions, one by one
- source: Review Checklist, Enterprise Architecture Governance
- screen: A decision rights matrix @rights | Review tiers by risk @tiers | Conditions with owners
  and dates @conditions | *Checkable standards automated @checkable

Before a review, ask four questions. Does a decision rights matrix say who decides each type of
decision? Are initiatives triaged into review tiers by risk? Do review conditions have owners and
dates? And are checkable standards automated in pipelines and platforms?

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Architecture Handbook.
