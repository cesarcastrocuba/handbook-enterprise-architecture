---
book: enterprise-architecture-handbook
book_commit: e119b60ea0f8f13aff027fc5dc280dfd61055dab
subject:
  kind: chapter
  source: manuscript/chapters/ch08-business-capability-modelling.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Enterprise Architecture Handbook: chapter 8, Business Capability Modelling

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. A `figure` scene draws the chapter's own
figure from `assets/diagrams/src/` and reveals its parts (`reveal`) as the narration names them.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and one line on what the chapter covers
- source: chapter opening and Key Takeaway
- caption: What the enterprise does, not how.

Model what the enterprise does, not how it does it today or who does it. A capability map with clear
naming rules and named owners becomes the shared key that links strategy, applications, information,
cost and teams.

## 2. Capability levels

- layout: figure
- visual: Figure 8.2, order management revealed level by level, then what it links to
- source: 8.2 Building a Capability Map
- figure: ch08-capability-levels
- reveal: l1 @level | l2a l2b l2c @capture | l3a l3b l3c @validation | vs @stage | app @applications
  | info @information

At level one, order management is what the enterprise must be able to do. Level two splits it into
order capture, order orchestration and returns management. Orchestration splits again into order
validation, sourcing decisions and status tracking. A value stage is enabled by it, applications
realize it, and it uses the order information concept.

## 3. Worked example: the retailer's capability map

- layout: list
- visual: how the capability map was drafted, checked and used
- source: 8.6 Worked Example — Building the Retailer's Capability Map
- screen: A draft from a generic model @draft | Four workshops in the retailer's language @workshops
  | Fifty applications classified @classifying | *Order capture on four separate applications
  @separate

In the worked example, a draft from a generic model gave the team its starting point. Four workshops
renamed capabilities into the retailer's own language. Classifying fifty applications found gaps and
overlaps. The final map had twelve capabilities at level one and sixty-four at level two, and showed
that order capture ran on four separate applications.

## 4. Review checklist

- layout: list
- visual: four of the chapter's review questions, one by one
- source: Review Checklist, Business Capability Modelling
- screen: Scope, levels and naming rules @scope | Identifier, definition, owner @identifier | No
  departments or systems as names @department | *Validated by classification @sample

Before a review, ask four questions. Does the map have a written scope, level definitions and naming
rules? Does every capability have an identifier, a definition and a business owner? Is no capability
named after a department, channel or system? And has a sample of real applications been classified
without gaps?

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Architecture Handbook.
