---
book: enterprise-architecture-handbook
book_commit: d8664f80e91f1462f39f416ce9009cb98f3f2ef0
subject:
  kind: chapter
  source: manuscript/chapters/ch03-enterprise-architecture-frameworks.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# Enterprise Architecture Handbook: chapter 3, Enterprise Architecture Frameworks

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them; building it needs the edition's
site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Libraries of practice, not recipes.

Enterprise architecture frameworks. Treat frameworks as libraries of practice, not as recipes.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then When to use this chapter and the section chips
- source: the chapter's reference card (edition 1.9.0,
  `handbook-render/cards/web/ch3-landscape-light.svg`)
- card: ch3
- reveal: main @facts | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, the retailer's framework facts: one tailored method
on three levels, one modeling language, a yearly completeness check, four core viewpoints, and one
framework ten weeks after an acquisition. In short, a framework is a reusable structure for doing
architecture. The key ideas: tailor the most widely used method and iterate it, and use a
classification grid to check completeness. Eight sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 3); the answer in Appendix I
- screen: *What role for the Zachman grid? @role | Answer: a completeness checklist, not a work plan
  @checklist | More questions in the chapter review @more

A question from the chapter review: what role can the Zachman Framework play in a practice that uses
another method? Think about it. Its best role is a completeness checklist when a method and
metamodel already exist. It has no method or relationships, so use the grid to check and classify,
not as a work plan. The chapter review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: the acquisition @example | Practice: flashcards, quiz, mind map, guided
  tour @practice | *Study this book @study

To see it applied, the worked example brings two teams to one tailored method and one repository,
ten weeks after an acquisition. Then practice the chapter with its flashcards, quiz, mind map and
guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Architecture Handbook.
