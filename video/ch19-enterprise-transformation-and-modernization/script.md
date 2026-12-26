---
book: enterprise-architecture-handbook
book_commit: d8664f80e91f1462f39f416ce9009cb98f3f2ef0
subject:
  kind: chapter
  source: manuscript/chapters/ch19-enterprise-transformation-and-modernization.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# Enterprise Architecture Handbook: chapter 19, Enterprise Transformation and Modernization

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them; building it needs the edition's
site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Measurable outcomes, modernized in slices.

Enterprise transformation and modernization. Anchor transformation in a few measurable outcomes,
modernize in slices behind stable interfaces, and plan the switch-off of the old as carefully as the
new.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then When to use this chapter and the section chips
- source: the chapter's reference card (edition 1.9.0,
  `handbook-render/cards/web/ch19-landscape-light.svg`)
- card: ch19
- reveal: main @workstreams | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, how to organize transformation workstreams: by
capability or value stream when the business leads, by system for a core technology replacement, or
by organizational unit for restructuring. In short, some changes alter how the whole enterprise
works. The key ideas: each workstream delivers an outcome, not a system, and mergers need an
integration strategy per capability. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 2); the answer in Appendix I
- screen: *Why not one big replacement? @replacement | Answer: it concentrates risk and delays
  benefits @concentrates | More questions in the chapter review @more

A question from the chapter review: why is a single replacement program the riskiest way to
modernize a core platform? Think about it. Because it concentrates the risk and delays the benefits.
Decomposition behind stable interfaces lets the legacy platform shrink gradually, until it can be
switched off. The chapter review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: retiring the core system @example | Practice: flashcards, quiz, mind map,
  guided tour @practice | *Study this book @study

To see it applied, the worked example splits the old core system into three slices, and cuts its
direct interfaces from ninety-six to eleven. Then practice the chapter with its flashcards, quiz,
mind map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Architecture Handbook.
