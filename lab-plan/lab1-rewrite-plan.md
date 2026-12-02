# Lab 1 Rewrite Plan — Legacy Knowledge Ingestion and Organization

## Top-Level Overview

**Goal:** Replace the current Lab 1 ("Ask Bob About Your System", CPU/job/stale-program prompts) with the new Lab 1 from [`usecase1.md`](lab1_Legacy%20Knowledge%20Ingestion%20and%20Organization/usecase1.md). Attendees turn an AAR circular (OT-18, End-of-Train device accounting) into a cited quick reference, then into testable acceptance criteria, and check Bob's answers against the PDF.

**What it must prove (from [`lab-guide-rewrite-plan.md`](lab-guide-rewrite-plan.md)):** Bob can turn an unstructured document into a searchable, cited technical knowledge base.

**Approach:** Pour the new lab into the existing card [`docs/tracks/track-5.html`](../docs/tracks/track-5.html). Keep the markup, CSS classes and look identical to the current card. Only the text, prompts and steps change. No CSS, `app.js` or build-script changes are needed.

**Non-goals:** No new CSS or card markup. No change to placeholder autofill. No download or file hosting inside the repo. No edits to other tracks. Overview-card wording and the track order are handled by Sub-Tasks 1–2 in [`lab-guide-rewrite-plan.md`](lab-guide-rewrite-plan.md). `track-5` is already first in the display order.

## Decisions (confirmed with the user)

1. **PDF delivery:** The PDF is not downloaded from the site and is not stored in `docs/`. The instructor shares the Box link live on the call. **The Box link is NOT put in the GitHub repo or the published guide**, so there is no link and no URL in `track-5.html`. Step 1.1 only tells attendees that the instructor will share the PDF on the call and to save it locally.
2. **Keep the Box URL out of the repo.** The existing rule in [`AGENTS.md`](../AGENTS.md) (no Box link in the guide) stays in force for this lab, so no `AGENTS.md` change is needed for it. The rule about not committing private keys and server IPs also still stands.
3. **Attach flow:** A live presenter demos how to attach the PDF to a Bob task. The lab text only says what to do, and there is no screenshot unless the user adds one.
4. **Offline build:** There is no link in the guide, so no change to `build-offline.py` is needed.
5. **Look and feel:** The card must look the same as today. Mirror the existing `track-5.html` markup exactly.

## Source material facts (verified in the PDF)

File: [`wabtecsample.pdf`](lab1_Legacy%20Knowledge%20Ingestion%20and%20Organization/wabtecsample.pdf). It is AAR Circular OT-18, revised January 2024, effective January 1, 2024. Name mismatch: `usecase1.md` calls it "Wabtec Sample Document 12-1-26.pdf" and the main plan calls it "Railinc OT-18.pdf". Use the name the Box file actually has.

Answer key for the verify step:

| Question | What the circular says | Where |
|---|---|---|
| General Umler submission deadline | Last working day of the month | Rule 1.A |
| Deadline when AAR staff must enter the data | The 25th of the month | Rule 1.A |
| When a timely submission takes effect | The first day of the subsequent month | Rule 1.A |
| Data fails completeness or accuracy edits | The device is not eligible for the daily usage rate. It is registered but zero-rated until the first day of the month after the data is corrected. | Rule 1.A and Rule 1.B.3 |

Useful extra detail if a third question is wanted (optional): normal rates are $15.00/day for the first 15 consecutive days, then $50.00/day (Rule 1.B.2). The report and exception deadlines are in Rule 8.

The PDF's header has no printed page numbers. Tell attendees that "PDF page" means the page number shown in their PDF viewer.

## Sub-Tasks

### Sub-Task 1 — Rewrite `track-5.html` as the new Lab 1

- **Intent:** Replace the old Lab 1 content with the new use case while keeping the card's structure and appearance.
- **Expected Outcomes:** [`docs/tracks/track-5.html`](../docs/tracks/track-5.html) contains only the new Lab 1: card label, title, `card-desc`, tags, `detail-intro`, steps and wrap-up. No CPU, job-log or stale-program text remains. Card id `card-5` and class `track-5` are unchanged.
- **Todo List:**
  1. Card header: keep `card-label` "Lab 1". Title: "Legacy Knowledge Ingestion and Organization". Rewrite `card-desc` in the same shape as today (one intro sentence, "What you'll do" with numbered one-line items, "Why it matters" line). Keep the `card-tag` time tag (value to confirm with the user, since the old `~10 min` may not fit).
  2. `detail-intro`: one or two sentences. Say that the instructor will share the sample PDF and demo the attach step, and that this lab uses a document rather than the live system.
  3. Step 1.1 — Get the document: text only, no hyperlink. Say the instructor will share the sample PDF on the call, and to save it locally and keep it handy. Do not add a Box URL, `href`, or placeholder link.
  4. Step 1.2 — Attach the PDF to a new Bob task (follow the instructor's demo) and paste prompt 1 in a `.step-prompt` block with a copy button. The prompt text is the first prompt in `usecase1.md`, verbatim. Add an `.info-box` saying what Bob should produce (purpose, systems involved, key business rules with rule number and page, and unclear details flagged).
  5. Step 1.3 — Follow-up prompt in a `.step-prompt` block, the second prompt in `usecase1.md`, verbatim. `.info-box`: Bob should give both Umler deadlines, the effective date, and Given/When/Then criteria, one per submission path plus one for failed edits.
  6. Step 1.4 — Verify against the PDF. Tell attendees to open the cited pages and check both deadlines, the effective date and the effect of failed validation. Add a `.data-table` with the four rows from the answer key above, so they can score Bob.
  7. Wrap-up block "Lab 1 Wrap-Up": state what was proved (an unstructured circular became a cited quick reference and testable acceptance criteria, and the answers were checked against the source).
  8. Troubleshooting boxes (see list below) as inline `.info-box` / `.warn-box`.
  9. Mode pill: keep the existing pill class unless the user says otherwise (open question 1).
- **Relevant Context:**
  - Model file: [`docs/tracks/track-5.html`](../docs/tracks/track-5.html). Copy its card, `use-case`, `mode-steps`, `step-prompt` and wrap-up markup. A table example is in [`docs/tracks/track-1.html`](../docs/tracks/track-1.html:230) (`<table class="data-table">`).
  - Copy buttons only work inside `.step-prompt`, `.prompt-box` or `.code-block` containing a `<pre>` ([`AGENTS.md`](../AGENTS.md)).
  - Placeholder tokens are replaced only inside `pre`, `code`, `.step-title`, `.step-desc`, `.uc-desc`, `.info-box`, `.warn-box`, `.detail-intro`, `.data-table td`, `.step-screenshot-caption`. This lab has no library or IP tokens, so none are needed.
  - Prompts contain curly quotes in `usecase1.md`. Keep the text as written.
  - ES5 and no-`url()` constraints do not apply here because no JS or CSS changes.
- **Status:** `[x] done` (used defaults for open questions: `~15 min` tag, IBM i Developer pill kept, no scope instruction, two prompts only. Confirm or change.)

### Troubleshooting for this lab

Reused from [`TROUBLESHOOTING-LIBRARY.md`](../TROUBLESHOOTING-LIBRARY.md):

| ID | Where in the lab | Why |
|---|---|---|
| TS-04 | Step 1.2 | IBM i modes missing, if the lab says to use an IBM i mode |
| TS-10 | Step 1.2 | Chat scope must be Library List (only if the lab keeps that instruction) |
| TS-11 | Steps 1.2 and 1.3 | Bob pauses and needs **Approve**. Bob reads PDFs in chunks, so it may continue reading. |

New items to add to the lab and, after a dry run, to the library as TS-36 onward:

| Proposed ID | Symptom | Fix text |
|---|---|---|
| TS-36 | The shared PDF opens in the browser instead of saving | Use the **Download** button or right-click and save, then attach the saved file. Ask the instructor if you did not get the link on the call. |
| TS-37 | Bob does not seem to see the PDF | Confirm the PDF appears as attached in the chat input before sending. Re-attach it and resend the prompt. |
| TS-38 | Bob answers from general knowledge, not the circular | Re-ask with "Using only the attached circular". Check that every rule number and page cited exists in the PDF. |
| TS-39 | Page numbers Bob cites differ from what you see | Use the page number shown in your PDF viewer. The document does not print page numbers in its header. |

These four are proposed from the nature of the lab. They are not verified against a real run. Validate them in a dry run before publishing.

### Sub-Task 2 — Preview, rebuild offline, update the library

- **Intent:** Make sure the new card works in the site and in the offline copy, and keep the troubleshooting library current.
- **Expected Outcomes:** Lab 1 loads correctly via a local server, copy buttons work, the offline build passes with no `fail()`, and `TROUBLESHOOTING-LIBRARY.md` lists the new entries.
- **Todo List:**
  1. Run `python3 -m http.server --bind 127.0.0.1` inside `docs/`, open the Lab 1 card, open every step, and test both copy buttons.
  2. Run `python3 build-offline.py` from the repo root. Commit `offline/` and `offline.zip`. Never hand-edit them.
  3. Add TS-36 to TS-39 (after dry-run validation) to [`TROUBLESHOOTING-LIBRARY.md`](../TROUBLESHOOTING-LIBRARY.md) and update its quick-lookup row for use case 1.
  4. Mark Sub-Task 3 in [`lab-guide-rewrite-plan.md`](lab-guide-rewrite-plan.md) as done and add a note that the PDF is shared on the call, not linked in the guide.
  5. If any text in Lab 1 changed the one-line summary of Lab 1, tell the user so the Overview card (Sub-Task 2 of the main plan) can be updated.
- **Relevant Context:** [`build-offline.py`](../build-offline.py) fails on missing images or track files; Lab 1 adds no images unless the user supplies a screenshot.
- **Status:** `[ ] pending`

## Open questions for the user

1. **Mode pill / mode instruction:** This lab no longer uses live IBM i data. Keep the current IBM i Developer pill, switch to Agent, or remove it? Default if not answered: keep it unchanged, because the old lab used it and the look must stay the same.
2. **Time tag:** What duration should the card show?
3. ~~Box URL~~ Not needed. The Box link is shared on the call only and never goes in the repo.
4. **Scope instruction:** Should attendees still start in "New Task in Library List", or is any Bob chat fine for this lab? This determines whether TS-10 stays in the lab.
5. **Third question:** The scope says "2–3 questions". `usecase1.md` has two prompts. Add an optional third (for example, the rates in Rule 1.B.2) or keep two?
