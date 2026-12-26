---
book: enterprise-architecture-handbook
book_commit: d8664f80e91f1462f39f416ce9009cb98f3f2ef0
subject:
  kind: chapter
  source: manuscript/chapters/ch20-operating-model-and-organization-design.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# Enterprise Architecture Handbook: chapter 20, Operating Model and Organization Design

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them; building it needs the edition's
site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Teams around value streams, shared culture.

Operating model and organization design. Choose an operating model that states which processes and
data are shared, and organize persistent teams around value streams, with platforms that reduce
their load.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then When to use this chapter and the section chips
- source: the chapter's reference card (edition 1.9.0,
  `handbook-render/cards/web/ch20-landscape-light.svg`)
- card: ch20
- reveal: main @organizing | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, organizing technology around value streams: about
three hundred and eighty staff, four domains, and the channel structure the team rejected because it
duplicated shared capabilities. In short, architecture and organization shape each other. The key
ideas: the operating model sets how much business areas share, and long-lived product teams own
outcomes. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 2); the answer in Appendix I
- screen: *How to draw product boundaries? @boundaries | Answer: by capability, not by application
  @capability | More questions in the chapter review @more

A question from the chapter review: how should product boundaries be defined, and why not by
existing application? Think about it. By business capability when capabilities are reused across
journeys, or by customer journey when experience differentiates. Boundaries by existing application
reproduce existing dependencies. The chapter review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: value stream teams @example | Practice: flashcards, quiz, mind map, guided
  tour @practice | *Study this book @study

To see it applied, the worked example defines four technology domains and thirty-one products,
served by twenty-six stream-aligned teams. Then practice the chapter with its flashcards, quiz, mind
map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Architecture Handbook.
