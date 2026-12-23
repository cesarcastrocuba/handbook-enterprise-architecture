---
book: enterprise-architecture-handbook
book_commit: e119b60ea0f8f13aff027fc5dc280dfd61055dab
subject:
  kind: chapter
  source: manuscript/chapters/ch19-enterprise-transformation-and-modernization.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Enterprise Architecture Handbook: chapter 19, Enterprise Transformation and Modernization

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. A `figure` scene draws the chapter's own
figure from `assets/diagrams/src/` and reveals its parts (`reveal`) as the narration names them.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and one line on what the chapter covers
- source: chapter opening and Key Takeaway
- caption: Modernize in slices.

Anchor transformation in a few measurable outcomes, and modernize the estate in slices behind stable
interfaces, not in one replacement. Invest as much in adoption as in technology, and plan the
switch-off as carefully as the launch.

## 2. Modernizing in slices

- layout: figure
- visual: Figure 19.2, revealed from the assessment to the switch-off
- source: 19.2 Portfolio-Level Modernization
- figure: ch19-modernization
- reveal: assess @assess | disp @disposition | dec @decouple | move @move | off @switch

Assess the legacy estate by business value, technical health and risk. Choose a disposition for each
slice. Decouple consumers behind stable interfaces. Move the slices one at a time. And finally,
switch the legacy system off.

## 3. Worked example: retiring the legacy core system

- layout: list
- visual: how the retailer retired its old core system in slices
- source: 19.6 Worked Example — Retiring the Legacy ERP
- screen: Three slices, each with its own disposition @slices | Direct interfaces from ninety-six to
  eleven @interfaces | Order and stock first @first | *Switched off within its support date
  @switched

In the worked example, three slices of the old core system each got their own disposition: order and
stock were built, finance and procurement were bought, and merchandise planning came last. Before
any migration, direct interfaces fell from ninety-six to eleven. Order and stock went first. The
system was switched off after thirty-four months, within its support date.

## 4. Review checklist

- layout: list
- visual: four of the chapter's review questions, one by one
- source: Review Checklist, Enterprise Transformation and Modernization
- screen: Measurable outcomes @outcomes | Slices with their own disposition @slices | Consumers
  behind stable interfaces @consumers | *Enablers and quick wins first @enablers

Before a review, ask four questions. Does the transformation have measurable outcomes? Are core
platforms decomposed into slices, each with its own disposition? Are consumers moved behind stable
interfaces before slices migrate? And does modernization start with enablers and quick wins, not the
largest system?

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Architecture Handbook.
