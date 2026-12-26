---
book: enterprise-architecture-handbook
book_commit: d8664f80e91f1462f39f416ce9009cb98f3f2ef0
subject:
  kind: chapter
  source: manuscript/chapters/ch12-enterprise-integration-and-api-strategy.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# Enterprise Architecture Handbook: chapter 12, Enterprise Integration and API Strategy

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them; building it needs the edition's
site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Integration as an enterprise capability.

Enterprise integration and interface strategy. Treat integration as an enterprise capability: know
the landscape, standardize on a few styles, and publish interfaces and events as owned products.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then When to use this chapter and the section chips
- source: the chapter's reference card (edition 1.9.0,
  `handbook-render/cards/web/ch12-landscape-light.svg`)
- card: ch12
- reveal: main @takeaway | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the key takeaway: enable domain teams to build
integrations themselves on paved roads, because central control of every interface does not scale,
but shared products and standards do. In short, applications are only as useful as the connections
between them. The key ideas: start from an inventory of interfaces, and treat each interface as a
product with an owner. Seven sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 1); the answer in Appendix I
- screen: *How to keep the interface inventory? @inventory | Answer: harvest it from the platforms
  @harvest | More questions in the chapter review @more

A question from the chapter review: how should the interface inventory be maintained? Think about
it. Harvest it automatically from the integration platforms and reconcile it with the repository. A
periodic manual survey suits only a small landscape, because it is quickly out of date. The chapter
review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: carriers and marketplaces @example | Practice: flashcards, quiz, mind map,
  guided tour @practice | *Study this book @study

To see it applied, the worked example gives the supply chain domain a shipments interface with
status events, and onboards two new carriers in three weeks. Then practice the chapter with its
flashcards, quiz, mind map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Architecture Handbook.
