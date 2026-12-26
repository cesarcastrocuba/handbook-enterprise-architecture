---
book: enterprise-architecture-handbook
book_commit: d8664f80e91f1462f39f416ce9009cb98f3f2ef0
subject:
  kind: chapter
  source: manuscript/chapters/ch02-enterprise-architecture-practice.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# Enterprise Architecture Handbook: chapter 2, The Enterprise Architecture Practice

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them; building it needs the edition's
site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Designed around the decisions it must influence.

The enterprise architecture practice. Design the practice around the decisions it must influence.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then When to use this chapter and the section chips
- source: the chapter's reference card (edition 1.9.0,
  `handbook-render/cards/web/ch2-landscape-light.svg`)
- card: ch2
- reveal: main @mandate | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, the strength of the mandate: advisory only, decision
rights on standards and core models with advice elsewhere, which suits most enterprises, or approval
authority on investments. In short, a practice is the function, people and routines that do the
work. The key ideas: a charter records what the practice may decide, and the operating model decides
where architects sit. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 3); the answer in Appendix I
- screen: *Why an early brief? @brief | Answer: alignment before design, not late findings
  @capabilities | More questions in the chapter review @more

A question from the chapter review: what does an early brief give an initiative that a review gate
does not? Think about it. It names the capabilities affected, the principles, the target state and
the constraints before design starts, so alignment comes first. A review gate alone finds problems
late, and causes rework. The chapter review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: the retailer's practice @example | Practice: flashcards, quiz, mind map,
  guided tour @practice | *Study this book @study

To see it applied, the worked example moves to a federated practice with domain architects, and
briefs now take eight days. Then practice the chapter with its flashcards, quiz, mind map and guided
tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Architecture Handbook.
