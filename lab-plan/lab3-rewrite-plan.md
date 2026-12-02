# Lab 3 Rewrite Plan — Production Support and Impact Analysis

## Top-Level Overview

**Goal:** Replace the current content of [`docs/tracks/track-2.html`](../docs/tracks/track-2.html) (FRS409 explain + RPG Modernization workflow) with the new Lab 3 from [`fligh400_issue.md`](lab3_productionsupport/fligh400_issue.md). Attendees play a developer handed two defects in `FRS021` (Flight Schedule Maintenance). For each defect they paste one prompt into Bob and get an investigation report, then save and open it.

**What it must prove (from [`lab-guide-rewrite-plan.md`](lab-guide-rewrite-plan.md)):** Starting from a symptom or error, Bob can trace the likely path, the affected programs and the dependencies, and produce an analysis report.

**Approach:** Same as Labs 1 and 2. Pour the new lab into the existing card and mirror its markup. Only text, prompts, steps and screenshots change. No CSS, `app.js` or build-script changes. Follow the `.md` as written.

**Non-goals:** No new CSS or card markup. No change to placeholder autofill. No edits to other tracks. Overview-card wording and track order belong to Sub-Tasks 1–2 of [`lab-guide-rewrite-plan.md`](lab-guide-rewrite-plan.md).

## Decisions

1. **Card:** Reuse `track-2`. Keep `id="card-2"` and class `track-2`. Label becomes "Lab 3". Icon, title, `card-desc`, tags, steps and wrap-up are rewritten.
2. **Follow the `.md` as written.** The defects are planted on purpose (confirmed by the lab owner), so the lab does not need to explain where the broken code comes from.
3. **Read-only.** The `.md` says to identify and analyze the defects without applying a fix. State this once in `detail-intro`. Do not add any fix, compile or edit steps.
4. **Old content removed:** FRS409 explain, RPG Modernization workflow, modernization summary and the optional IFS save.
5. **Prompts verbatim.** Join the wrapped lines into normal text, keep the list items and the "Clearly separate" headings as lines inside the `<pre>`. Remove the leading `>` markers.
6. **Mode and scope:** Agent mode with **Library List** scope, as shown in the `.md`'s screenshot ([`image-5.png`](lab3_productionsupport/image-5.png)). Use the Agent mode pill like Lab 1.
7. **Library name:** The `.md` header says `FLGHT401/FLGHT400`. In the guide text use `FLGHT4nn` so autofill fills each attendee's library. The prompts themselves name no library.
8. **Use-case wording:** The master use-case table says "server not connected". The lab `.md` describes a compile failure and a runtime key mismatch. Follow the `.md`. The wrap-up states what was proved (symptom → path → affected programs → dependencies → report).

## Source material (from the `.md`)

| Item | What the guide says |
|---|---|
| Target | `FLGHT401/FLGHT400`, program `FRS021`, free-format ILE RPG |
| Defect 1 | `CRTBNDRPG` fails during file declaration binding |
| Defect 2 | Runtime key mismatch: airline lookup validation fails to match records |
| Steps per defect | Connect to the i server, open Bob chat, set the library list, paste the prompt, save the report, choose the folder, open the report |
| Screenshots | `image-5` (Agent mode, Library List), `image-3` (Save to workspace card, runtime section), `image-4` (Open card, runtime section), `image-1` (the compile report shown after Open). The `.md` references `image.png` for the compile "Save the report" step, but that file does not exist. `image-2` is the same Save/Open card and is unreferenced, so use it there. |

## Sub-Tasks

### Sub-Task 1 — Rewrite `track-2.html` as the new Lab 3

- **Intent:** Replace the old Lab 2 (current numbering) content with the new use case, keeping the card structure and look.
- **Expected Outcomes:** [`docs/tracks/track-2.html`](../docs/tracks/track-2.html) contains only the new Lab 3: card label, title, `card-desc`, tags, `detail-intro`, two analysis steps and wrap-up. No FRS409, modernization workflow or `FLGHT4nn_FRS409_REPORT.md` text remains. `id="card-2"` and class `track-2` unchanged.
- **Todo List:**
  1. Card header. Label "Lab 3". Title "Production Support and Impact Analysis". `card-desc` in the Lab 1 shape: one intro sentence, "What you'll do" with two numbered one-liners (investigate the compile failure; investigate the runtime key mismatch), and "Why it matters". Tags: Agent mode pill and one time tag (default `~15 min`; adjust after the dry run). Drop the old `RPG Modernization workflow` tag.
  2. `detail-intro`: say attendees are investigating two defects in `FRS021` in library `FLGHT4nn`, that the lab is read-only, and that they will not change or fix any source.
  3. Step 3.1 — Compilation Failure Analysis. Sub-steps: connect to the IBM i server and open the Bob chat; confirm Agent mode and the **Library List** scope (show `image-5`); paste prompt 1 in a `.step-prompt` block; save the report (show `image-2`) and pick a folder; open the report (show `image-1`). Add an `.info-box` saying what the report should contain, taken from the prompt's own "clearly separate" list: confirmed findings, likely execution or dependency path, probable root causes, affected components, recommended investigation steps, suggested validation commands, and a root-cause hypothesis with a prioritized plan.
  4. Step 3.2 — Runtime Key Mismatch Analysis. Same sub-steps with prompt 2 and `image-3` (save) and `image-4` (open). `.info-box` listing the sections from the prompt: production symptom, likely execution path, lookup key construction and flow, file and field definitions, affected programs and files, dependencies, confirmed findings, probable root causes, recommended investigation steps, and the closing Most Likely Root Cause, Potential Impact and Next Three Actions.
  5. In each step, say the report card has a **Save to workspace** button and an **Open** button (both visible in the screenshots).
  6. "Lab 3 Wrap-Up": say what was proved. Starting from two symptoms, Bob traced the likely path, the affected programs and the dependencies, and wrote an evidence-based report without changing any code.
- **Relevant Context:**
  - Models: [`docs/tracks/track-2.html`](../docs/tracks/track-2.html) for markup; [`docs/tracks/track-5.html`](../docs/tracks/track-5.html) (Lab 1) for tone, prompt blocks and info boxes.
  - Placeholder tokens are replaced only inside `pre`, `code`, `.step-title`, `.step-desc`, `.uc-desc`, `.info-box`, `.warn-box`, `.detail-intro`, `.data-table td`, `.step-screenshot-caption`. Use `FLGHT4nn` there, never in `.uc-title` or `.card-desc`.
  - Copy buttons only work inside `.step-prompt`, `.prompt-box` or `.code-block` containing a `<pre>`.
  - Images go in `docs/img/` and are referenced as `src="img/<file>"`.
- **Status:** `[x] done`

### Sub-Task 2 — Add screenshots and remove the old ones

- **Intent:** Bring in the four lab screenshots and tidy up what the old lab left behind.
- **Expected Outcomes:** New images are in `docs/img/` with descriptive names and every `src` in `track-2.html` resolves. Old FRS409 images that nothing else uses are deleted.
- **Todo List:**
  1. Copy `image-5`, `image-2`, `image-1`, `image-3`, `image-4` from `lab-plan/lab3_productionsupport/` to `docs/img/` with descriptive names (for example `lab3-scope-library-list.png`, `lab3-save-report.png`, `lab3-compile-report.png`, `lab3-save-runtime-report.png`, `lab3-runtime-report.png`). Reference them as `src="img/<file>"`.
  2. For each old image used by `track-2` (`expand-2.png`, `409-chat.jpeg`, `sendbob.jpeg`, `409-output.jpeg`, `workflow_icon.png`, `start-workflow.jpeg`, `output-workflow.jpeg`, `approve-task.jpeg`), grep `docs/` (including `docs/<event>/` folders) for other users. Delete an image only if nothing else references it.
- **Relevant Context:** [`build-offline.py`](../build-offline.py) fails on missing images. A grep of `docs/tracks/` found these old images only in `track-2.html`.
- **Status:** `[x] done`

### Sub-Task 3 — Preview, rebuild offline, update the library

- **Intent:** Make sure the card works on the site and offline.
- **Expected Outcomes:** Lab 3 loads via a local server, both copy buttons work, `FLGHT4nn` autofills after a library is picked in step 0.3, and the offline build passes with no `fail()`.
- **Todo List:**
  1. Run `python3 -m http.server --bind 127.0.0.1` inside `docs/`. Open the Lab 3 card, open every step, test both copy buttons, and check that every screenshot loads.
  2. Run `python3 build-offline.py` from the repo root. Commit `offline/` and `offline.zip`. Never hand-edit them.
  3. Update [`TROUBLESHOOTING-LIBRARY.md`](../TROUBLESHOOTING-LIBRARY.md): in the quick-lookup row "3 Production support", list TS-10 (the only item the doc's steps touch, the Library List scope). Mark TS-27, TS-28 and TS-29 (`RPG0211`) as no longer used by any lab. Keep them in the library.
  4. Mark Sub-Task 5 in [`lab-guide-rewrite-plan.md`](lab-guide-rewrite-plan.md) as done.
- **Relevant Context:** `AGENTS.md` "Offline-build constraints".
- **Status:** `[x] done`

### Sub-Task 4 — Fix what the rewrite breaks elsewhere

- **Intent:** Nothing in the guide should still point at the removed FRS409 / modernization content.
- **Expected Outcomes:** No remaining text refers to modernizing FRS409 or to the old Lab 3 steps.
- **Todo List:**
  1. Grep `docs/tracks/` (and [`docs/setup.html`](../docs/setup.html)) for `FRS409`, `RPG Modernization` and `modernization`. Fix any pointers. Lab 6 (`track-6`) may legitimately mention modernization.
  2. [`docs/tracks/overview.html`](../docs/tracks/overview.html) still describes the old Lab 2 (current numbering). That is Sub-Task 2 of the main plan. Hand over a one-line summary: "Two defects in `FRS021`. Bob traces each one and writes an investigation report."
  3. If `docs/tracks/setup.html` changed, run `python3 build-setup-md.py` and commit `docs/setup.md`, then rebuild offline again.
- **Relevant Context:** [`lab-guide-rewrite-plan.md`](lab-guide-rewrite-plan.md) Sub-Tasks 2 and 10.
- **Status:** `[x] done`

## Troubleshooting for this lab

Reused from [`TROUBLESHOOTING-LIBRARY.md`](../TROUBLESHOOTING-LIBRARY.md):

| ID | Where in the lab | Why |
|---|---|---|
| TS-10 | Steps 3.1 and 3.2 | The doc tells attendees to set the library list. Chat scope must be Library List |

TS-27 to TS-29 are about `RPG0211` and do not apply here. No new troubleshooting items are added. The doc has none.

## Notes

- **Implementation notes:** `docs/img/lab3-save-compile-report.png` was copied from `image-2.png` but is not referenced. That image shows the runtime report card, so it would mislead in the compile section. It is left in `docs/img/` (kept at the user's request). The compile section's save step has no screenshot.
- **Hand-off for the main plan (Sub-Task 2, Overview card):** `docs/tracks/overview.html` line 57 still describes the old FRS409 modernization lab. Suggested one-liner: "Two defects in `FRS021`. Bob traces each one and writes an investigation report." Sub-Task 4 here only checks for stale references; it does not edit the overview.

- The time tag (`~15 min`) is a placeholder. The doc gives no duration. Change it if you know better.
