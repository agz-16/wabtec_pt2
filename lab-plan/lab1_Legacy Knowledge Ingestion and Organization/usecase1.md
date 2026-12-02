# Lab Guide

## Use Case 1 — Legacy Knowledge Ingestion and Organization

In this guided demo, we’ll use IBM Bob to turn **Wabtec Sample Document 12-1-26.pdf**, an AAR circular on End-of-Train device accounting, into a quick reference for a developer who is new to the process. Open the PDF, attach it to a new Bob task, and paste the first prompt below. Then paste the follow-up prompt to turn the Umler submission rules into testable acceptance criteria. Open the cited pages and verify both deadlines, the effective date, and how failed validation affects billing.

### Copy and paste into Bob

```text
Read the attached AAR Circular OT-18 and create a quick reference for a
developer new to End-of-Train device accounting. Summarize the document’s
purpose, identify the systems involved, and list the key business rules.
Cite the rule number and PDF page for each rule. Flag any details the
document leaves unclear.
```

### Copy and paste as a follow-up

```text
Using only the attached circular, explain the Umler submission deadline
for general submissions and for submissions that require AAR staff to
enter the data. State when a timely submission takes effect. Write one
Given/When/Then acceptance criterion for each submission path and a
separate criterion for data that fails completeness or accuracy edits.
Cite the rule number and PDF page for each criterion.
```
