---
book: enterprise-architecture-handbook
book_commit: d8664f80e91f1462f39f416ce9009cb98f3f2ef0
subject:
  kind: chapter
  source: manuscript/chapters/ch05-modelling-and-architecture-repository.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# Enterprise Architecture Handbook: chapter 5, Modelling and the Architecture Repository

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them; building it needs the edition's
site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Model only what supports a decision.

Modeling and the architecture repository. Model only what supports a decision, in one metamodel and
one repository, with an owner for every element type.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then When to use this chapter and the section chips
- source: the chapter's reference card (edition 1.9.0,
  `handbook-render/cards/web/ch5-landscape-light.svg`)
- card: ch5
- reveal: main @repository | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, building a trusted repository at the reference
retailer: its context, the separate spreadsheet register it rejected, and the failure the first
generated view revealed. In short, enterprise architecture depends on models, not drawings. The key
ideas: a metamodel is the schema of the repository, stakeholders need many views of one model, and
content is harvested, not typed. Seven sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 4); the answer in Appendix I
- screen: *Who maintains the repository? @maintain | Answer: element owners, with published quality
  measures @owners | More questions in the chapter review @more

A question from the chapter review: who should maintain repository data, and which measures show how
far it can be trusted? Think about it. Element owners, with architects as stewards. Completeness,
freshness, accuracy, consistency and uniqueness, published alongside the views so readers know how
far to rely on them. The chapter review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: the resilience views @example | Practice: flashcards, quiz, mind map,
  guided tour @practice | *Study this book @study

To see it applied, the worked example turns the risk committee's questions into metamodel changes,
and generates resilience views every night. Then practice the chapter with its flashcards, quiz,
mind map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Architecture Handbook.
