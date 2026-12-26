---
book: enterprise-architecture-handbook
book_commit: d8664f80e91f1462f39f416ce9009cb98f3f2ef0
subject:
  kind: chapter
  source: manuscript/chapters/ch21-measuring-enterprise-architecture.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# Enterprise Architecture Handbook: chapter 21, Measuring Enterprise Architecture

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them; building it needs the edition's
site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Plan the practice, measure its influence.

Measuring enterprise architecture. Use a maturity model to plan the practice's development, not to
grade it.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then When to use this chapter and the section chips
- source: the chapter's reference card (edition 1.9.0,
  `handbook-render/cards/web/ch21-landscape-light.svg`)
- card: ch21
- reveal: main @takeaway | panel-info @short | panel-takeaways @idea | panel-when sections @sections

Here is the chapter at a glance. At its center, the key takeaway in five parts: plan with maturity,
measure use and influence, connect architecture to delivery and flow, track portfolio health as
long-term evidence, and pair measures so they are not gamed. In short, the effects of architecture
are indirect, so its value is hard to prove. The key idea: only outcome measures show value. Six
sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 4); the answer in Appendix I
- screen: *How to avoid gamed measures? @gaming | Answer: pair each measure with its control @pair |
  More questions in the chapter review @more

A question from the chapter review: how can measures be used without gaming them? Think about it.
Pair them, so that gaming becomes visible: speed with stability, count with cost, coverage with
quality. Link measures to rewards only rarely, because the risk of distortion is high. The chapter
review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: the board scorecard @example | Practice: flashcards, quiz, mind map,
  guided tour @practice | *Study this book @study

To see it applied, the worked example reports only use and outcomes to the board, with sixteen
measures, and the scorecard takes a day. Then practice the chapter with its flashcards, quiz, mind
map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Architecture Handbook.
