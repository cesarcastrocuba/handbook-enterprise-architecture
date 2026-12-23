---
book: enterprise-architecture-handbook
book_commit: e119b60ea0f8f13aff027fc5dc280dfd61055dab
subject:
  kind: chapter
  source: manuscript/chapters/ch03-enterprise-architecture-frameworks.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Enterprise Architecture Handbook: chapter 3, Enterprise Architecture Frameworks

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. A `figure` scene draws the chapter's own
figure from `assets/diagrams/src/` and reveals its parts (`reveal`) as the narration names them.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and one line on what the chapter covers
- source: chapter opening and Key Takeaway
- caption: Frameworks as libraries, not recipes.

Treat frameworks as libraries of practice, not as recipes. Take a method from one and a description
standard from another, tailor each to your decisions, and write the tailoring down. The framework
the enterprise really uses is its own.

## 2. A tailored framework

- layout: figure
- visual: Figure 3.7, revealed from the enterprise's needs to its tailored framework
- source: 3.7 Selecting and Combining Enterprise Architecture Frameworks
- figure: ch03-selection
- reveal: need @needs | meth @method | lang @description | dom @domain | tail @tailored

Start from the enterprise's needs: mandates, sector, maturity and tools. Choose a method, either a
full development cycle or a lighter one. Choose a description standard and a modeling language.
Borrow domain frameworks where a sector requires them. Together, they make the tailored framework of
the enterprise.

## 3. Worked example: after an acquisition

- layout: list
- visual: how two architecture teams agreed on one framework
- source: 3.8 Worked Example — Tailoring a Framework for the Reference Retailer
- screen: A tailored method, three levels @method | One modelling language, one repository @language
  | Zachman as a completeness check @completeness | *One framework in ten weeks @weeks

In the worked example, two teams agreed on one tailored method after an acquisition. They kept one
modeling language and one repository. The acquired team's framework became a completeness check, and
a way to classify legacy documents. Within ten weeks, both teams worked in one framework.

## 4. Review checklist

- layout: list
- visual: four of the chapter's review questions, one by one
- source: Review Checklist, Enterprise Architecture Frameworks
- screen: A recorded, tailored framework @recorded | Explicit tailoring of the method @method |
  Levels with owners @iteration | *Viewpoints with stakeholders @viewpoint

Before a review, ask four questions. Does the enterprise have a recorded, tailored framework? Is the
method applied with explicit tailoring of phases and outputs? Are iteration cycles and levels
defined, each with an owner? And does every viewpoint have named stakeholders and concerns?

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Architecture Handbook.
