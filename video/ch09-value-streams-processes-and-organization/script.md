---
book: enterprise-architecture-handbook
book_commit: d8664f80e91f1462f39f416ce9009cb98f3f2ef0
subject:
  kind: chapter
  source: manuscript/chapters/ch09-value-streams-processes-and-organization.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# Enterprise Architecture Handbook: chapter 9, Value Streams, Processes and Organization

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them; building it needs the edition's
site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: From the customer's side first.

Value streams, processes and organization. Look at the enterprise from the customer's side first:
define value streams, measure their flow, and only then descend into processes.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then When to use this chapter
- source: the chapter's reference card (edition 1.9.0,
  `handbook-render/cards/web/ch9-landscape-light.svg`)
- card: ch9
- reveal: main @parts | panel-info @short | panel-takeaways @ideas panel-when

Here is the chapter at a glance. At its center, the parts of the chapter: value streams, value
stream mapping and flow, process architecture and reference frameworks, shared ownership across
units, consistency across channels, and a worked example. In short, value streams show the stages
through which value reaches a customer. The key ideas: map in detail only the streams on a strategic
path, and measure their flow.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 3); the answer in Appendix I
- screen: *Who owns a shared capability? @own | Answer: one cross-unit owner, or a council @single |
  More questions in the chapter review @more

A question from the chapter review: who should own a capability that several business units use?
Think about it. A single cross-unit owner when units share customers and data, with authority across
units. An owner per unit with a council when units differ. Leaving projects to decide leads to
duplication. The chapter review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: fulfilling an order @example | Practice: flashcards, quiz, mind map,
  guided tour @practice | *Study this book @study

To see it applied, the worked example finds that a ship-from-store order took fifty-two hours for
twenty-one minutes of work, and removes three causes of delay. Then practice the chapter with its
flashcards, quiz, mind map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Architecture Handbook.
