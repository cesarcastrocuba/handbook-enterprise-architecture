---
book: enterprise-architecture-handbook
book_commit: e119b60ea0f8f13aff027fc5dc280dfd61055dab
subject:
  kind: chapter
  source: manuscript/chapters/ch22-enterprise-ai-strategy-and-governance.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Enterprise Architecture Handbook: chapter 22, Enterprise AI Strategy and Governance

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. A `figure` scene draws the chapter's own
figure from `assets/diagrams/src/` and reveals its parts (`reveal`) as the narration names them.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and one line on what the chapter covers
- source: chapter opening and Key Takeaway
- caption: Use cases managed as a portfolio.

Tie artificial intelligence to business capabilities and outcomes, and manage its use cases as a
portfolio with explicit value and risk. Govern it with an inventory and risk tiers, and in the
architecture practice, verify everything it produces.

## 2. From intake to scale or stop

- layout: figure
- visual: Figure 22.2, the use case portfolio revealed step by step
- source: 22.2 AI Use-Case Portfolio
- figure: ch22-portfolio
- reveal: intake @intake | assess @value | port @prioritized | exp @experiment | scale @scale

Every use case starts at intake, and enters the inventory. It is assessed for value, feasibility and
risk tier. The ones that pass join a prioritized portfolio. Each runs as an experiment with
evaluation, and then the decision is to scale it, or to stop.

## 3. Worked example: customer service

- layout: list
- visual: how the retailer governed generative assistants in customer service
- source: 22.6 Worked Example — Governing Generative AI in Customer Service
- screen: Forty-seven systems found and tiered @tiered | Autonomous refunds deferred @refunds | One
  policy set for the assistants @policies | *A third of order contacts resolved @third

In the worked example, discovery found forty-seven systems using artificial intelligence, and each
was tiered. An assistant for customers and a helper for agents were funded, but autonomous refunds
were deferred. Customer policies became one authoritative set, replacing scattered documents. After
six months, the assistant resolved about a third of order contacts without an agent.

## 4. Review checklist

- layout: list
- visual: four of the chapter's review questions, one by one
- source: Review Checklist, Enterprise AI Strategy and Governance
- screen: Capabilities and outcomes @capabilities | Data readiness first @readiness | Embedded tools
  in the inventory @inventory | *Scale or stop decisions @stop

Before a review, ask four questions. Is the strategy expressed through business capabilities and
outcomes? Is data readiness assessed before use cases are funded? Does the inventory include tools
embedded in purchased products? And does every use case pass through intake, experiment, and a scale
or stop decision?

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Architecture Handbook.
