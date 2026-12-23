---
book: enterprise-architecture-handbook
book_commit: e119b60ea0f8f13aff027fc5dc280dfd61055dab
subject:
  kind: chapter
  source: manuscript/chapters/ch13-technology-architecture-and-standards.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Enterprise Architecture Handbook: chapter 13, Technology Architecture and Standards

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. A `figure` scene draws the chapter's own
figure from `assets/diagrams/src/` and reveals its parts (`reveal`) as the narration names them.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and one line on what the chapter covers
- source: chapter opening and Key Takeaway
- caption: Few preferred technologies, each owned.

Keep a small set of preferred technologies per category, each with an owner, a lifecycle state and
support dates. Give teams a fast route to try something new, and manage obsolescence as funded
portfolio work, not as emergencies.

## 2. Managing obsolescence

- layout: figure
- visual: Figure 13.3, revealed from the catalogue to the funded plan
- source: 13.3 Technology Lifecycle and Obsolescence
- figure: ch13-obsolescence
- reveal: cat @catalog | inst @instances | fw @forward | plan @plans | fund @funding

The catalog holds support dates, and configuration data lists the instances. Together, they give a
forward view: what expires, where and when. That view becomes plans to upgrade, migrate or retire,
and those plans go on the roadmap, with funding.

## 3. Worked example: the database estate

- layout: list
- visual: how the retailer consolidated its databases
- source: 13.7 Worked Example — Consolidating the Database Estate
- screen: Every database instance classified @instance | Four target products @target | Versions
  nearing end of support first @nearing | *Six products, none unsupported @six

In the worked example, every database instance was linked to its application, version and support
date. The target catalog kept four products, available as managed services where possible. Instances
on versions nearing end of support were migrated first. After eighteen months, the estate used six
database products, none on an unsupported version, and incidents fell by about forty percent.

## 4. Review checklist

- layout: list
- visual: four of the chapter's review questions, one by one
- source: Review Checklist, Technology Architecture and Standards
- screen: A reference model @reference | Versions linked to applications @inventory | Few preferred
  choices per category @preferred | *Exit cost in every evaluation @evaluated

Before a review, ask four questions. Does a technology reference model classify the inventory and
the catalog? Does the inventory link products and versions to applications? Does each category have
a few preferred choices, with owners and support dates? And are new technologies evaluated against
recorded criteria, including exit cost?

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Architecture Handbook.
