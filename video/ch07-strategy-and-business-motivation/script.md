---
book: enterprise-architecture-handbook
book_commit: d8664f80e91f1462f39f416ce9009cb98f3f2ef0
subject:
  kind: chapter
  source: manuscript/chapters/ch07-strategy-and-business-motivation.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# Enterprise Architecture Handbook: chapter 7, Strategy and Business Motivation

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them; building it needs the edition's
site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Strategy as explicit choices.

Strategy and business motivation. Treat strategy as a set of choices that must be made explicit, not
as a slogan to be decorated.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then When to use this chapter and the section chips
- source: the chapter's reference card (edition 1.9.0,
  `handbook-render/cards/web/ch7-landscape-light.svg`)
- card: ch7
- reveal: main @facts | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, the retailer's strategy facts: compete on delivery
reliability and stock availability, build only where it differentiates, three goals with nine
measurable outcomes, and five critical capabilities. In short, architecture must start from
strategy: what the enterprise wants to achieve, and why. The key ideas: link drivers and goals to
capabilities, and let the operating model decide what to standardize. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 3); the answer in Appendix I
- screen: *How does the operating model shape it? @unification | Answer: from maximum sharing to
  local autonomy @efficiency | More questions in the chapter review @more

A question from the chapter review: how does the choice between unification, coordination and
replication shape the architecture? Think about it. Unification gives maximum sharing and
efficiency. Coordination needs shared data platforms while local processes differ. Replication gives
local autonomy, with little shared architecture beyond standards. The chapter review has more
questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: the retailer's strategy @example | Practice: flashcards, quiz, mind map,
  guided tour @practice | *Study this book @study

To see it applied, the worked example draws two guiding choices from eight executive interviews, and
gets a six-page vision approved for the budget. Then practice the chapter with its flashcards, quiz,
mind map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Architecture Handbook.
