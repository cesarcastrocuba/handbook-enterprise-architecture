---
book: enterprise-architecture-handbook
book_commit: e119b60ea0f8f13aff027fc5dc280dfd61055dab
subject:
  kind: chapter
  source: manuscript/chapters/ch15-enterprise-security-architecture-and-risk.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Enterprise Architecture Handbook: chapter 15, Enterprise Security Architecture and Risk

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. A `figure` scene draws the chapter's own
figure from `assets/diagrams/src/` and reveals its parts (`reveal`) as the narration names them.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and one line on what the chapter covers
- source: chapter opening and Key Takeaway
- caption: Security derived from business risk.

Derive security from business risk and provide it as shared services and platforms. Control access
by identity and context, not by network location, and design important business services to stay
within their impact tolerances.

## 2. The resilience cycle

- layout: figure
- visual: Figure 15.6, the operational resilience cycle revealed step by step
- source: 15.6 Operational Resilience and Continuity
- figure: ch15-resilience
- reveal: ibs @important | map @mapping | test @scenario | fix @remediation

Operational resilience is a cycle. It starts with the important business services and their impact
tolerances. Mapping traces each one through people, processes, technology and suppliers. Scenario
testing tries severe but plausible failures. Remediation and investment close the gaps, and the
mapping is updated.

## 3. Worked example: important business services

- layout: list
- visual: how the retailer tested and improved its operational resilience
- source: 15.7 Worked Example — Operational Resilience for Important Business Services
- screen: Six important business services @six | Four hours for online ordering @hours | Twelve
  severe scenarios @twelve | *Seven of nine weaknesses fixed @seven

In the worked example, workshops identified six important business services, with tolerances set
from customer harm, such as four hours for online ordering. Twelve severe but plausible scenarios
were tested, from ransomware to the loss of a payment provider. Nine weaknesses were found, and
within eighteen months, seven were fixed. A repeated test recovered online ordering within four
hours.

## 4. Review checklist

- layout: list
- visual: four of the chapter's review questions, one by one
- source: Review Checklist, Enterprise Security Architecture and Risk
- screen: Measurable business attributes @requirements | Board-approved risk appetite @appetite |
  Tiered third parties @third | *A measured zero trust roadmap @zero

Before a review, ask four questions. Are security requirements business attributes with measurable
targets? Are risk appetite and tolerances approved by the board and used in decisions? Are
third-party dependencies tiered and linked to business services? And does a zero trust roadmap
measure its progress?

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Architecture Handbook.
