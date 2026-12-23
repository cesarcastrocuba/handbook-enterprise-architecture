---
book: enterprise-architecture-handbook
book_commit: e119b60ea0f8f13aff027fc5dc280dfd61055dab
subject:
  kind: chapter
  source: manuscript/chapters/ch14-cloud-and-platform-strategy.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Enterprise Architecture Handbook: chapter 14, Cloud and Platform Strategy

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. A `figure` scene draws the chapter's own
figure from `assets/diagrams/src/` and reveals its parts (`reveal`) as the narration names them.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and one line on what the chapter covers
- source: chapter opening and Key Takeaway
- caption: Cloud for business reasons.

State why the enterprise uses cloud in business terms. Give every team a governed landing zone and a
few internal platforms run as products, choose the degree of multi-cloud deliberately, and let the
teams that spend on cloud own its cost.

## 2. The landing zone

- layout: figure
- visual: Figure 14.2, revealed from the organization structure to the workloads
- source: 14.2 Adoption Frameworks and Landing Zones
- figure: ch14-landing-zone
- reveal: org @organization | lz @landing | plat @platform | wl @workloads

The organization structure comes first: accounts or subscriptions in a hierarchy. On it, the landing
zone provides identity, networking, security, logging and guardrails. Shared platform services
follow: runtimes, data and integration. Teams' workloads run on top, and inherit the guardrails.

## 3. Worked example: the first migration wave

- layout: list
- visual: how the first applications left the data centre
- source: 14.6 Worked Example — The First Migration Wave of the Data Centre Exit
- screen: Approach set by each disposition @disposition | Multi-zone and multi-region tiers @tiers |
  Exit plans for critical services @exit | *Six moved, one retired before peak season @peak

In the worked example, each application's disposition set its approach: replatform, rehost, replace
or retire. The services were placed in resilience tiers, and failover was tested before go-live. The
order management system and the stock services got exit plans and daily exports. Six applications
moved, and one was retired, before the peak season freeze.

## 4. Review checklist

- layout: list
- visual: four of the chapter's review questions, one by one
- source: Review Checklist, Cloud and Platform Strategy
- screen: Business outcomes, not only savings @outcomes | Placement follows dispositions @placement
  | A landing zone first @landing | *A deliberate multi-cloud posture @posture

Before a review, ask four questions. Does the cloud strategy state business outcomes, not only
savings? Do placement and migration follow application dispositions? Does a landing zone with
guardrails exist before production workloads? And is the multi-cloud posture chosen deliberately?

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Architecture Handbook.
