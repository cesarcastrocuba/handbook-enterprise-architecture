---
book: enterprise-architecture-handbook
book_commit: e119b60ea0f8f13aff027fc5dc280dfd61055dab
subject:
  kind: chapter
  source: manuscript/chapters/ch21-measuring-enterprise-architecture.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Enterprise Architecture Handbook: chapter 21, Measuring Enterprise Architecture

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. A `figure` scene draws the chapter's own
figure from `assets/diagrams/src/` and reveals its parts (`reveal`) as the narration names them.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and one line on what the chapter covers
- source: chapter opening and Key Takeaway
- caption: Measure use and influence, not activity.

Use maturity models to plan the practice, not to grade it. Measure the use and influence of
architecture, not its activity, track the health of the portfolio, and change measures when they
start to be gamed.

## 2. Where to measure

- layout: figure
- visual: Figure 21.2, revealed from inputs to outcomes
- source: 21.2 EA Performance Indicators
- figure: ch21-kpis
- reveal: inp @inputs | act @activities | outp @outputs | use @use | res @outcomes

Measures can sit at five points. Inputs are funding and architects. Activities are briefs, reviews
and models. Outputs are decisions and roadmaps. Use and influence show which decisions were actually
followed. And outcomes are the enterprise's results, where value shows.

## 3. Worked example: a scorecard for the board

- layout: list
- visual: how the practice built an architecture scorecard for the board
- source: 21.6 Worked Example — An Architecture Scorecard for the Board
- screen: Only use and outcomes for the board @board | Sixteen measures, four perspectives @sixteen
  | Measures paired against gaming @paired | *Produced automatically in a day @automatically

In the worked example, the practice reported only use and outcomes to the board. Sixteen measures
were grouped into four perspectives. Each measure likely to be gamed was paired, such as
applications retired with run cost. Almost everything is extracted automatically, so the scorecard
takes a day. The committee adopted it as its standing technology report.

## 4. Review checklist

- layout: list
- visual: four of the chapter's review questions, one by one
- source: Review Checklist, Measuring Enterprise Architecture
- screen: Maturity targets set by need @maturity | Service, use and outcomes @service | Outcomes
  traced to decisions @traced | *Repository quality measured @repository

Before a review, ask four questions. Is maturity assessed with a recognized model, with targets set
by need? Do measures cover service, use and outcomes, not only activity? Are outcomes traced to the
decisions that enabled them? And is repository quality measured, since other measures depend on it?

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Architecture Handbook.
