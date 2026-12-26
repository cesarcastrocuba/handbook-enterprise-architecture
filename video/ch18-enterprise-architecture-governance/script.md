---
book: enterprise-architecture-handbook
book_commit: d8664f80e91f1462f39f416ce9009cb98f3f2ef0
subject:
  kind: chapter
  source: manuscript/chapters/ch18-enterprise-architecture-governance.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# Enterprise Architecture Handbook: chapter 18, Enterprise Architecture Governance

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them; building it needs the edition's
site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Clear owners, reviews in proportion to risk.

Enterprise architecture governance. Give each decision a clear owner and forum, review in proportion
to risk, and automate guardrails so that most compliance is checked without a meeting.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then When to use this chapter
- source: the chapter's reference card (edition 1.9.0,
  `handbook-render/cards/web/ch18-landscape-light.svg`)
- card: ch18
- reveal: main @parts | panel-info @short | panel-takeaways @ideas panel-when

Here is the chapter at a glance. At its center, the parts of the chapter: governance structures from
a board to domain councils, compliance reviews, architecture contracts, policy as code, links to
other governance, and measures. In short, principles and roadmaps change nothing unless decisions
follow them. The key ideas: tier reviews by risk, and measure governance by the speed and quality of
its decisions.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 4); the answer in Appendix I
- screen: *Why warn before enforce? @warn | Answer: visible first, blocking once stable @visible |
  More questions in the chapter review @more

A question from the chapter review: why does policy as code usually start in warn mode before
enforce mode? Think about it. Warn mode makes a new or contested standard visible without blocking.
Enforce mode suits a clear, stable, high-impact rule, and needs a fast exception path. The chapter
review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: the governance redesign @example | Practice: flashcards, quiz, mind map,
  guided tour @practice | *Study this book @study

To see it applied, the worked example gives fourteen decision types a forum, and reviews now take
six working days instead of four weeks. Then practice the chapter with its flashcards, quiz, mind
map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Architecture Handbook.
