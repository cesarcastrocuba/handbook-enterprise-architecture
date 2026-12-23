---
book: enterprise-architecture-handbook
book_commit: e119b60ea0f8f13aff027fc5dc280dfd61055dab
subject:
  kind: chapter
  source: manuscript/chapters/ch17-investment-portfolio-and-value-management.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Enterprise Architecture Handbook: chapter 17, Investment, Portfolio and Value Management

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. A `figure` scene draws the chapter's own
figure from `assets/diagrams/src/` and reveals its parts (`reveal`) as the narration names them.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and one line on what the chapter covers
- source: chapter opening and Key Takeaway
- caption: Options as business cases.

Express architecture options as business cases, with costs, benefits and risks over the full life.
Prioritize against strategy and capacity, not advocacy, and track benefits with named owners after
delivery.

## 2. From outcome gap to decision

- layout: figure
- visual: Figure 17.1, the business case revealed from the problem to the decision
- source: 17.1 Business Cases for Architecture
- figure: ch17-business-case
- reveal: prob @problem | opts @options | bc @weighs | dec @decision

A business case starts from a problem or an opportunity: an outcome gap. Real options follow, always
including doing the minimum. The business case weighs their costs, benefits, risks and architecture
fit, and leads to an investment decision.

## 3. Worked example: the single stock view

- layout: list
- visual: how the single stock view was compared, funded and tracked
- source: 17.6 Worked Example — Funding and Tracking the Single Stock View
- screen: Four options, including do minimum @four | Five-year total cost of ownership @cost | A
  minimum viable product first @viable | *Stock cancellations cut by two thirds @cancellations

In the worked example, four options for a single stock view were compared, including doing the
minimum. The five-year total cost included business-side costs, and the option that was cheapest to
buy cost the most over time. Funding started with a minimum viable product in thirty stores. After
the full rollout, stock cancellations fell by about two thirds.

## 4. Review checklist

- layout: list
- visual: four of the chapter's review questions, one by one
- source: Review Checklist, Investment, Portfolio and Value Management
- screen: Real options, including do minimum @options | An architecture section in every case
  @architecture | An explicit prioritization method @prioritized | *Run, grow and transform balanced
  @balanced

Before a review, ask four questions. Do business cases compare real options, including doing the
minimum? Does each case have an architecture section prepared with architects? Is the portfolio
prioritized with an explicit method? And is investment balanced across run, grow and transform?

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Architecture Handbook.
