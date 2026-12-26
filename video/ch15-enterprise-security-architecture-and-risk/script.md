---
book: enterprise-architecture-handbook
book_commit: d8664f80e91f1462f39f416ce9009cb98f3f2ef0
subject:
  kind: chapter
  source: manuscript/chapters/ch15-enterprise-security-architecture-and-risk.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# Enterprise Architecture Handbook: chapter 15, Enterprise Security Architecture and Risk

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them; building it needs the edition's
site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Security derived from business risk.

Enterprise security architecture and risk. Derive security from business risk, provide it as shared
services, and control access by identity and context rather than by network location.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then When to use this chapter and the section chips
- source: the chapter's reference card (edition 1.9.0,
  `handbook-render/cards/web/ch15-landscape-light.svg`)
- card: ch15
- reveal: main @resilience | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, operational resilience for important business
services: why each application's disaster recovery plan was not enough, and what a ransomware
exercise revealed. In short, enterprise security is a set of enterprise decisions, not the sum of
secure solutions. The key ideas: treat a significant risk by architectural change, added controls or
formal acceptance, and deliver zero trust in steps. Seven sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 3); the answer in Appendix I
- screen: *Where does zero trust start? @journey | Answer: identity and remote access @identity |
  More questions in the chapter review @more

A question from the chapter review: where should a zero trust journey start? Think about it. Most
enterprises start with identity and remote access, for fast risk reduction. The order follows the
most risk reduced for the least disruption, because large network redesigns stall. The chapter
review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: operational resilience @example | Practice: flashcards, quiz, mind map,
  guided tour @practice | *Study this book @study

To see it applied, the worked example identifies six important business services, and tests twelve
severe but plausible scenarios, from ransomware to a lost payment provider. Then practice the
chapter with its flashcards, quiz, mind map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Architecture Handbook.
