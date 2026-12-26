---
book: enterprise-architecture-handbook
book_commit: d8664f80e91f1462f39f416ce9009cb98f3f2ef0
subject:
  kind: chapter
  source: manuscript/chapters/ch13-technology-architecture-and-standards.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# Enterprise Architecture Handbook: chapter 13, Technology Architecture and Standards

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them; building it needs the edition's
site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Few preferred technologies, each owned.

Technology architecture and standards. Keep a small set of preferred technologies per category, each
with an owner, a lifecycle state and support dates, and manage obsolescence as funded work.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then When to use this chapter and the section chips
- source: the chapter's reference card (edition 1.9.0,
  `handbook-render/cards/web/ch13-landscape-light.svg`)
- card: ch13
- reveal: main @facts | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, the retailer's technology facts: eight top-level
categories, about nineteen hundred technology instances, and a database estate cut from nine
products to six in eighteen months. In short, technology at enterprise level is managed as a
portfolio. The key ideas: one reference model gives a shared vocabulary, and a standards catalog and
a radar limit the preferred choices. Seven sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 3); the answer in Appendix I
- screen: *Who upgrades shared technology? @upgrades | Answer: platform teams, application teams, or
  vendors @platform | More questions in the chapter review @more

A question from the chapter review: who should perform upgrades of shared technology? Think about
it. Platform teams, through managed services, where shared platforms exist. Application teams with
central tracking where technologies are diverse. And vendors, for commodity categories. The chapter
review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: the database consolidation @example | Practice: flashcards, quiz, mind
  map, guided tour @practice | *Study this book @study

To see it applied, the worked example links every database instance to its application and support
date, and migrates those nearing end of support first. Then practice the chapter with its
flashcards, quiz, mind map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Architecture Handbook.
