---
book: enterprise-architecture-handbook
book_commit: e119b60ea0f8f13aff027fc5dc280dfd61055dab
subject:
  kind: chapter
  source: manuscript/chapters/ch11-application-portfolio-management.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Enterprise Architecture Handbook: chapter 11, Application Portfolio Management

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. A `figure` scene draws the chapter's own
figure from `assets/diagrams/src/` and reveals its parts (`reveal`) as the narration names them.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and one line on what the chapter covers
- source: chapter opening and Key Takeaway
- caption: A portfolio that only grows is not managed.

Manage applications as a portfolio of investments. Assess each on business fit, technical fit, cost
and risk, decide what happens to it explicitly, and treat retirement as real work, with funding and
an owner.

## 2. Four dispositions

- layout: figure
- visual: Figure 11.2, the four dispositions revealed from business and technical fit
- source: 11.2 Business and Technical Fit
- figure: ch11-time
- reveal: inv @invest | mig @migrate | tol @tolerate | eli @eliminate

Invest in an application with high business fit and high technical fit. Migrate one with high
business fit but low technical fit. Tolerate one with low business fit but high technical fit. And
eliminate one where both are low. Each disposition is tied to funding rules, so the portfolio
changes as decided.

## 3. Worked example: rationalizing the portfolio

- layout: list
- visual: how the retailer assessed and reduced its application portfolio
- source: 11.7 Worked Example — Rationalizing the Reference Retailer's Portfolio
- screen: All 150 applications assessed @assessed | Twenty-eight to eliminate @eliminate | Three
  waves, each with a decommissioning owner @waves | *Fourteen retired, run cost down nine percent
  @fourteen

In the worked example, all one hundred and fifty applications were assessed for fit and full cost.
Twenty-eight were marked to eliminate, and receive no new features. Retirements were grouped into
three waves, each change with a case and a decommissioning owner. In the first year, fourteen
applications were retired, and run cost fell by nine percent.

## 4. Review checklist

- layout: list
- visual: four of the chapter's review questions, one by one
- source: Review Checklist, Application Portfolio Management
- screen: Owners and full run cost @owner | Fit assessed with evidence @fit | An explicit
  disposition @disposition | *A case and an owner per retirement @retirement

Before a review, ask four questions. Does every application have a business owner, a technical owner
and a full run cost? Are business and technical fit assessed with evidence? Does every application
have an explicit disposition tied to funding? And does each retirement have a case and an owner?

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Architecture Handbook.
