---
book: enterprise-architecture-handbook
book_commit: e119b60ea0f8f13aff027fc5dc280dfd61055dab
subject:
  kind: chapter
  source: manuscript/chapters/ch09-value-streams-processes-and-organization.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Enterprise Architecture Handbook: chapter 9, Value Streams, Processes and Organization

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. A `figure` scene draws the chapter's own
figure from `assets/diagrams/src/` and reveals its parts (`reveal`) as the narration names them.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and one line on what the chapter covers
- source: chapter opening and Key Takeaway
- caption: The customer's side first.

Look at the enterprise from the customer's side first: define value streams, measure their flow, and
only then descend into processes and organization. Map every stage to capabilities, processes and
owners.

## 2. A value stream

- layout: figure
- visual: Figure 9.1, the stages of the order value stream revealed in turn
- source: 9.1 Value Streams
- figure: ch09-value-stream
- reveal: trig @places | s1 @capture | s2 @promise | s3 @pick | s4 @deliver | s5 @confirm | val
  @goods

A customer places an order. The stages follow: capture the order, promise and source it, pick and
pack, deliver or hand over, then confirm and settle. The stream ends when the customer has the
goods. Each stage has entry and exit criteria, and is mapped to the capabilities that enable it.

## 3. Worked example: ship-from-store orders

- layout: list
- visual: what the value stream map found and what changed
- source: 9.6 Worked Example — Improving the "Fulfil Order" Value Stream
- screen: Fifty-two hours for twenty-one minutes of work @hours | Three root causes @causes | Orders
  routed through orchestration @orchestration | *Lead time down to twenty-four hours @fell

In the worked example, a ship-from-store order took about fifty-two hours, for twenty-one minutes of
work. Three causes accounted for most of the delay: a nightly batch, stock updated once a day, and
carrier pick-up booked after packing. Orders now go through the orchestration service, with fresh
stock data. Lead time fell to twenty-four hours.

## 4. Review checklist

- layout: list
- visual: four of the chapter's review questions, one by one
- source: Review Checklist, Value Streams, Processes and Organization
- screen: Defined from stakeholders' results @stakeholders | Entrance and exit criteria @entrance |
  Stages mapped to capabilities @capabilities | *Improvements on the roadmap @improvements

Before a review, ask four questions. Are value streams defined from stakeholders' results,
independent of departments? Does each stage have entrance and exit criteria? Is every stage mapped
to the capabilities that enable it? And are improvements grouped into capability increments on the
roadmap?

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Enterprise Architecture Handbook.
