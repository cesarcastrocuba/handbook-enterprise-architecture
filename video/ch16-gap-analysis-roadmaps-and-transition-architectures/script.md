---
book: enterprise-architecture-handbook
book_commit: d8664f80e91f1462f39f416ce9009cb98f3f2ef0
subject:
  kind: chapter
  source: manuscript/chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# Enterprise Architecture Handbook: chapter 16, Gap Analysis, Roadmaps and Transition Architectures

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them; building it needs the edition's
site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: From explicit gaps to stable transitions.

Gap analysis, roadmaps and transition architectures. Derive change from explicit gaps, plan a few
stable transition architectures that each deliver value, and publish one roadmap with several views.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then When to use this chapter and the section chips
- source: the chapter's reference card (edition 1.9.0,
  `handbook-render/cards/web/ch16-landscape-light.svg`)
- card: ch16
- reveal: main @target | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, how much target architecture to design: a detailed
target for large, hard-to-reverse change, a strategic target with segment detail for most domains,
or an outcome-led direction. In short, a target is only useful if the enterprise can get there. The
key ideas: compare baseline and target on capabilities, and group gaps into work packages with
visible dependencies. Seven sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 3); the answer in Appendix I
- screen: *Why transition architectures? @transition | Answer: plateaus that each deliver value
  @plateaus | More questions in the chapter review @more

A question from the chapter review: why plan a few transition architectures rather than a single
cutover? Think about it. A single cutover carries high risk at go-live. Three or four planned
plateaus deliver value along the way, and the test of each is whether the enterprise would be
content to stay there. The chapter review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: the acquisition roadmap @example | Practice: flashcards, quiz, mind map,
  guided tour @practice | *Study this book @study

To see it applied, the worked example groups seventy-four gaps into nineteen work packages, and
completes three transition architectures within two years. Then practice the chapter with its
flashcards, quiz, mind map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Architecture Handbook.
