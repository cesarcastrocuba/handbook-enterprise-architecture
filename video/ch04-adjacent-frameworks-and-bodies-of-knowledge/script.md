---
book: enterprise-architecture-handbook
book_commit: d8664f80e91f1462f39f416ce9009cb98f3f2ef0
subject:
  kind: chapter
  source: manuscript/chapters/ch04-adjacent-frameworks-and-bodies-of-knowledge.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# Enterprise Architecture Handbook: chapter 4, Adjacent Frameworks and Bodies of Knowledge

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them; building it needs the edition's
site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Map frameworks by interface, not by territory.

Adjacent frameworks and bodies of knowledge. Map every adjacent framework to the practice by
interface, not by territory: what each side provides, and which artifact both use.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then When to use this chapter
- source: the chapter's reference card (edition 1.9.0,
  `handbook-render/cards/web/ch4-landscape-light.svg`)
- card: ch4
- reveal: main @governance | panel-info @short | panel-takeaways @ideas panel-when

Here is the chapter at a glance. At its center, the adjacent frameworks: information technology
governance, service management, the technology value chain, portfolio and program management, and
data management. In short, enterprise architecture is never the only management framework in an
enterprise. The key ideas: each framework owns part of the lifecycle, and architecture connects to
change enablement above a risk threshold.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 2); the answer in Appendix I
- screen: *Architecture and change enablement? @enablement | Answer: review once at design time,
  above a risk threshold @threshold | More questions in the chapter review @more

A question from the chapter review: how should architecture connect to change enablement in service
management? Think about it. In most enterprises, architecture reviews normal changes above a risk
threshold at design time. Conformance is checked once, and the change authority checks readiness.
The chapter review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: the audit walk-through @example | Practice: flashcards, quiz, mind map,
  guided tour @practice | *Study this book @study

To see it applied, the worked example finds fourteen framework touchpoints in one initiative, and
keeps only two conformance checks. Then practice the chapter with its flashcards, quiz, mind map and
guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Architecture Handbook.
