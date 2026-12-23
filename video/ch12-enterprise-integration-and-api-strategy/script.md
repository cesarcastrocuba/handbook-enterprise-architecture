---
book: enterprise-architecture-handbook
book_commit: e119b60ea0f8f13aff027fc5dc280dfd61055dab
subject:
  kind: chapter
  source: manuscript/chapters/ch12-enterprise-integration-and-api-strategy.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Enterprise Architecture Handbook: chapter 12, Enterprise Integration and API Strategy

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. A `figure` scene draws the chapter's own
figure from `assets/diagrams/src/` and reveals its parts (`reveal`) as the narration names them.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and one line on what the chapter covers
- source: chapter opening and Key Takeaway
- caption: Integration as an enterprise capability.

Treat integration as an enterprise capability. Standardize on a few styles and platforms, publish
APIs and events as owned products with contracts, and let domain teams build integrations themselves
on paved roads.

## 2. Choosing a style

- layout: figure
- visual: Figure 12.2, the integration styles revealed by need
- source: 12.2 Integration Styles at Enterprise Scale
- figure: ch12-styles
- reveal: need @need | api @answer | evt @many | msg @reliable | batch @bulk

Choose the style from the need. A synchronous API suits a query or a command that needs an immediate
answer. An event shares a state change with many consumers. Messaging carries a reliable
asynchronous command. And batch or file transfer suits bulk, periodic, legacy or partner exchanges.

## 3. Worked example: carriers and marketplaces

- layout: list
- visual: how the retailer opened fulfilment to carriers and marketplaces
- source: 12.7 Worked Example — Opening the Fulfilment Ecosystem to Carriers and Marketplaces
- screen: Twenty-three partner interfaces, five without an owner @interfaces | A shipments API with
  events @shipments | A partner portal with self-service @portal | *New carriers onboarded in three
  weeks @carriers

In the worked example, twenty-three partner interfaces were classified: fourteen were batch files,
and five had no owner. The supply chain domain now owns a shipments API, with events for status
updates. A partner portal offers documentation, a sandbox and self-service credentials. Two new
carriers were onboarded in three weeks each, and the marketplace connector was retired.

## 4. Review checklist

- layout: list
- visual: four of the chapter's review questions, one by one
- source: Review Checklist, Enterprise Integration and API Strategy
- screen: Interfaces linked in the repository @harvested | Style guidance by need @style | Logic in
  domains, not platforms @logic | *Legacy behind stable interfaces @legacy

Before a review, ask four questions. Is each interface harvested and linked to an application in the
repository? Does style guidance say which style suits which need? Does business logic stay in
domains, not in integration platforms? And are core legacy systems behind stable APIs and events?

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Architecture Handbook.
