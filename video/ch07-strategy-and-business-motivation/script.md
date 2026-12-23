---
book: enterprise-architecture-handbook
book_commit: e119b60ea0f8f13aff027fc5dc280dfd61055dab
subject:
  kind: chapter
  source: manuscript/chapters/ch07-strategy-and-business-motivation.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Enterprise Architecture Handbook: chapter 7, Strategy and Business Motivation

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. A `figure` scene draws the chapter's own
figure from `assets/diagrams/src/` and reveals its parts (`reveal`) as the narration names them.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and one line on what the chapter covers
- source: chapter opening and Key Takeaway
- caption: Strategy as explicit choices.

Treat strategy as a set of choices that must be made explicit, not as a slogan. Model the drivers,
goals and outcomes, and turn them into an architecture vision that a sponsor approves and that later
decisions can cite.

## 2. From strategy to roadmap

- layout: figure
- visual: Figure 7.1, the chain revealed from the diagnosis to the roadmap
- source: 7.1 From Strategy to Architecture
- figure: ch07-strategy-to-architecture
- reveal: diag @diagnosis | pol @guiding | obj @objectives | cap @capabilities | road @roadmap

The chain starts with a diagnosis: the challenge and its drivers. A guiding policy states the
strategic choices. Objectives and measures make them testable. Capabilities and a target state
describe what must change, and a roadmap with investments shows the order. Results and new facts
feed the next diagnosis.

## 3. Worked example: the architecture vision

- layout: list
- visual: how the retailer's strategy became an approved architecture vision
- source: 7.6 Worked Example — From Strategy to Architecture Vision at the Reference Retailer
- screen: Two guiding choices made explicit @choices | Nine measurable outcomes @outcomes | Five
  critical capabilities @capabilities | *A six-page vision, approved in time @vision

In the worked example, two guiding choices came out of interviews with eight executives: compete on
delivery reliability and stock availability, and build only where the retailer differentiates. Nine
measurable outcomes were modeled, and five capabilities proved critical. A six-page vision was
approved in time for the budget.

## 4. Review checklist

- layout: list
- visual: four of the chapter's review questions, one by one
- source: Review Checklist, Strategy and Business Motivation
- screen: Diagnosis and choices identified @diagnosis | Goals traceable to investments @chain |
  Measurable outcomes per goal @measurable | *Every initiative linked to an outcome @initiative

Before a review, ask four questions. Are the strategy's diagnosis and guiding choices identified,
and missing choices requested? Is the chain from goals to investments traceable? Does each goal have
measurable outcomes, with baselines, targets and owners? And does every initiative above the
threshold link to an outcome?

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Architecture Handbook.
