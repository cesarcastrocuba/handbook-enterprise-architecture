---
book: enterprise-architecture-handbook
book_commit: e119b60ea0f8f13aff027fc5dc280dfd61055dab
subject:
  kind: chapter
  source: manuscript/chapters/ch10-enterprise-information-and-data-architecture.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Enterprise Architecture Handbook: chapter 10, Enterprise Information and Data Architecture

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. A `figure` scene draws the chapter's own
figure from `assets/diagrams/src/` and reveals its parts (`reveal`) as the narration names them.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and one line on what the chapter covers
- source: chapter opening and Key Takeaway
- caption: Ownership and agreements first.

Define the enterprise's information concepts once, give every data domain an accountable business
owner, and publish shared data as products with contracts. At enterprise level, data architecture is
mostly about ownership and agreements.

## 2. A data product

- layout: figure
- visual: Figure 10.3, revealed from the source systems to the consumers
- source: 10.3 Data Strategy and Data Products
- figure: ch10-data-products
- reveal: src @source | dp @product | c1 @orchestration | c2 @storefront | c3 @analytics

Source systems, such as the store, warehouse and planning systems, feed a data product. A data
product has an owner, a contract and quality objectives, and anyone who needs it can find it. Its
consumers include order orchestration, the storefront and app, and analytics and forecasting.

## 3. Worked example: a single view of stock

- layout: list
- visual: how the first enterprise data product was designed and adopted
- source: 10.8 Worked Example — A Single View of Stock
- screen: Supply chain owns available stock @owner | A contract: sixty seconds of freshness
  @contract | Store events and change data capture @events | *Eighty-four percent of orders promised
  from it @percent

In the worked example, the supply chain owner took on a single view of stock as the first enterprise
data product. Its contract promises data no more than sixty seconds old after a store sale. Store
systems publish events, and changes in the central system are captured as they happen. Within six
months, eighty-four percent of online orders were promised from it.

## 4. Review checklist

- layout: list
- visual: four of the chapter's review questions, one by one
- source: Review Checklist, Enterprise Information and Data Architecture
- screen: A conceptual information model @conceptual | An owner and stewards per domain @domain |
  One system of record per concept @record | *A data strategy tied to outcomes @strategy

Before a review, ask four questions. Does a conceptual information model define the shared concepts,
with owners? Does each data domain have an accountable business owner and stewards? Does every
shared concept have one system of record? And does a data strategy link business outcomes to data
products and governance?

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Architecture Handbook.
