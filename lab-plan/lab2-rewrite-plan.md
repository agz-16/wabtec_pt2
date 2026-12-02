# Lab 2 Rewrite Plan — End-to-End Application and Process Discovery

## Top-Level Overview

**Goal:** Replace the current content of [`docs/tracks/track-1.html`](../docs/tracks/track-1.html) (browse screens, `/init`, Understand dashboard, architecture doc, ERD) with the new Lab 2 from [`Lab_guide_2.md`](lab2_End-to-End%20Application%20and%20Process%20Discovery/Lab_guide_2.md). Attendees trace how an agent picked on the Flight400 logon screen ends up on a new reservation. They start from one program (`FRS401`), find its caller and execution path, and produce one reusable Markdown artifact (`FRS401_Process_Trace.md`). Then they refine it.

**What it must prove (from [`lab-guide-rewrite-plan.md`](lab-guide-rewrite-plan.md)):** Bob can rebuild the execution path, call tree, business rules and files touched for a process, and add one artifact.

**Approach:** Same as Lab 1. Pour the new lab into the existing card and mirror its markup exactly. Only text, prompts and steps change. No CSS, `app.js` or build-script changes.

**Non-goals:** No new CSS or card markup. No change to placeholder autofill. No edits to other tracks. Overview-card wording and the track order belong to Sub-Tasks 1–2 of [`lab-guide-rewrite-plan.md`](lab-guide-rewrite-plan.md).

## What is different from Lab 1

| Topic | Lab 1 | Lab 2 |
|---|---|---|
| Input | A PDF shared on the call | Live source on the attendee's IBM i library (`FLGHT4nn/QRPGSRC(FRS401)`) |
| Autofill | None needed | The `.md` uses `<YOUR_LIBRARY>`. Write `FLGHT4nn` instead so autofill fills the attendee's library |
| Prompts | 2, independent | 4, run in order in one conversation. Each builds on the one before |
| Answer key | Four known answers from the PDF | None supplied. See "Verify step" below |
| Size | Four short steps | Five short steps. Much smaller than the old `track-1` (about 40 min, 5 blocks, 20+ screenshots) |

## Decisions

1. **Card:** Reuse `track-1` as the main plan says. Keep `id="card-1"` and class `track-1` unchanged. The card label becomes "Lab 2". The icon, title, `card-desc`, tags, steps and wrap-up are all rewritten.
2. **Old content is removed**, not kept as an optional section: object-browser tour, `/init`, Understand setup and scan, architecture doc, ERD and the Permissions tip. See Impact on other files for what this breaks.
3. **Prompts verbatim.** Join each prompt's wrapped lines into normal text. Keep the blank lines inside prompts 2 and 3 (they are paragraph breaks). Replace `<YOUR_LIBRARY>` with `FLGHT4nn`. Keep curly quotes and apostrophes as written.
4. **Read-only lab.** The guide's intro stresses that no source or business records are modified. Say this once in `detail-intro` and do not add any save-to-IFS step (the old lab saved `FLGHT4nn_ARCHITECTURE.md`). Prompt 3 already says "Return the Markdown in chat".
5. **No screenshots** unless the user supplies them. None exist for FRS401. Do not reuse `expand-2.png` (it shows FRS409).

## Source material facts (from the `.md`; not verified against the source, which lives on the IBM i)

| Item | What the guide says |
|---|---|
| Program | `FRS401`, member in `QRPGSRC` of the attendee's Flight400 library. Selects an agent from a list |
| Files and objects | `AGENTSL` (agent file read), `FRS401DF` (display file with subfile) |
| Parameter | `PAGENT`, 10 characters (verified). `AGNTNM` length and truncation are unverified |
| Caller | `FRS000` (Logon). Function-key dispatch to `@F04SR`. F10 handling comes before `@ERRCK` |
| Target | `FRS001`, the CREATE branch. Receives the agent number as `AGENT#`. Has an `ADDORD` output spec |
| Do-not-conclude | Prompt 4 removes "total dispatch-path count" and the "dead code" conclusion about `FRS401B` |
| Cross-check | [`FLIGHT400-LAB-SITE-KNOWLEDGE.md`](../FLIGHT400-LAB-SITE-KNOWLEDGE.md:2308) confirms `FRS401` is called by `FRS000` on F4 and that `FRS401B` is an old version. This matches the guide |

## Sub-Tasks

### Sub-Task 1 — Rewrite `track-1.html` as the new Lab 2

- **Intent:** Replace the old Lab 3 content with the new use case, keeping the card's structure and look.
- **Expected Outcomes:** [`docs/tracks/track-1.html`](../docs/tracks/track-1.html) contains only the new Lab 2: card label, title, `card-desc`, tags, `detail-intro`, steps and wrap-up. No `/init`, Understand, ERD, architecture-doc or `FLGHT4nn_ARCHITECTURE.md` text remains. Card id `card-1` and class `track-1` are unchanged.
- **Todo List:**
  1. Card header. Label "Lab 2". Title "End-to-End Application and Process Discovery". Rewrite `card-desc` in the Lab 1 shape: one intro sentence, "What you'll do" with three numbered one-liners (understand the program; trace the path and business rules; generate and refine the trace document), and "Why it matters". Replace the `card-tag` values and mode pills (see Open questions 1 and 2). Drop the old `PPi` tag.
  2. `detail-intro`: say the lab is a read-only walk through the source of one program. Name the member to open (`FRS401` in `QRPGSRC`, library `FLGHT4nn`). Say to run all four prompts in order in the same Bob task.
  3. Step 2.1 — Open `FRS401`: in the IBM i sidebar, expand your library, then `QRPGSRC`, then open the `FRS401` member. Text only. Then start a new Bob task. Add a `.info-box` saying not to open `FRS401B`, which is an older copy.
  4. Step 2.2 — Prompt 1 in a `.step-prompt` block (understand the program). `.info-box`: Bob should name the exact member, give a one-sentence purpose, and quote one RPG statement.
  5. Step 2.3 — Prompt 2 (trace the execution path). `.info-box`: Bob should walk through reading `AGENTSL`, filling and showing the `FRS401DF` subfile, handling option 1, and returning `PAGENT`. It should find the real call to `FRS401` and flag any step it cannot verify.
  6. Step 2.4 — Prompt 3 (generate `FRS401_Process_Trace.md`). `.info-box`: expect a short summary, a Mermaid sequence diagram, and a table of steps with source members and lines. The agent returns via `PAGENT`/`AGNTNM` and flows to `FRS001` as `AGENT#`, labelled as the CREATE branch.
  7. Step 2.5 — Prompt 4 (refine and validate). `.info-box`: expect the same document with citations kept, the diagram aligned with the F10-then-`@ERRCK` order, `PAGENT` at 10 characters, `AGNTNM` flagged as unverified, and the dispatch-path count and `FRS401B` dead-code claim removed.
  8. Review checklist. Choose between putting it inside 2.5 or as a separate "Review the result" block (Open question 4). It must tell attendees to open the cited source lines and check them.
  9. Wrap-up "Lab 2 Wrap-Up": say what was proved. Bob rebuilt the execution path, the parameters passed, the business rules and the files touched for one process. It produced a reusable, cited trace document. Attendees then refined it by checking it against the source.
  10. Add troubleshooting (see below) as inline `.info-box` / `.warn-box`.
- **Relevant Context:**
  - Model files: [`docs/tracks/track-1.html`](../docs/tracks/track-1.html) for the markup, and [`docs/tracks/track-5.html`](../docs/tracks/track-5.html), which was just rewritten as Lab 1, for tone and prompt blocks.
  - Placeholder tokens are replaced only inside `pre`, `code`, `.step-title`, `.step-desc`, `.uc-desc`, `.info-box`, `.warn-box`, `.detail-intro`, `.data-table td`, `.step-screenshot-caption`. Use `FLGHT4nn` there. Do not put it in `.uc-title` or `.card-desc`. It is not replaced there.
  - Copy buttons only work inside `.step-prompt`, `.prompt-box` or `.code-block` containing a `<pre>`.
- **Status:** `[ ] pending`

### Sub-Task 2 — Preview, rebuild offline, clean up images, update the library

- **Intent:** Make sure the new card works on the site and in the offline copy, and tidy up what the old lab left behind.
- **Expected Outcomes:** Lab 2 loads correctly via a local server, all four copy buttons work, and `FLGHT4nn` autofills in the prompts after a library is picked in step 0.3. The offline build passes with no `fail()`.
- **Todo List:**
  1. Run `python3 -m http.server --bind 127.0.0.1` inside `docs/`. Open the Lab 2 card, open every step and test all four copy buttons. Pick a library row in step 0.3 and confirm `FLGHT4nn` becomes the attendee's library inside the prompts.
  2. For each image the old `track-1` used (for example `expand.png`, `search1.png`, `currlib.png`, `initc.png`, `understand3.png`, `ibmdb.png`, `open-arch.png`), grep `docs/` for other users. Delete an image only if nothing else references it. Otherwise leave it.
  3. Run `python3 build-offline.py` from the repo root. Commit `offline/` and `offline.zip`. Never hand-edit them.
  4. Add the new troubleshooting items to [`TROUBLESHOOTING-LIBRARY.md`](../TROUBLESHOOTING-LIBRARY.md) (after the dry run) and update the "2 Process discovery" row in its quick-lookup table. TS-15, TS-16 and TS-17 (`/init` and Understand) stay in the library but are no longer used by any lab. Mark them that way.
  5. Mark Sub-Task 4 in [`lab-guide-rewrite-plan.md`](lab-guide-rewrite-plan.md) as done.
- **Relevant Context:** [`build-offline.py`](../build-offline.py) fails on missing images or track files. Removing an image reference is fine. Referencing a missing image is not.
- **Status:** `[ ] pending`

### Sub-Task 3 — Fix what the rewrite breaks elsewhere

- **Intent:** The old Lab 2 content was referred to from other places. Update them so nothing points at deleted material.
- **Expected Outcomes:** No text in the guide says "Bob keeps that context for the labs that follow" or points at the removed steps.
- **Todo List:**
  1. [`docs/tracks/overview.html`](../docs/tracks/overview.html:53) still describes the old Lab 3 (`/init`, Understand, architecture and ERD). This is handled by Sub-Task 2 of the main plan. Hand over a one-line summary of the new Lab 2 for it.
  2. The Permissions tip (enable **Documentation** and **Understand** for each Bob task) lives in the old `track-1` and says it applies "across all other steps and labs". Grep `docs/tracks/` for other uses of Understand, `/init` and `AGENTS.md`. If a later lab still depends on them, keep the tip or move it to that lab. If not, drop it.
  3. Check the Setup page ([`docs/tracks/setup.html`](../docs/tracks/setup.html)) for pointers to the old Lab 3 and fix any that exist.
- **Relevant Context:** A grep for `Lab 3`, `/init`, `Understand` and `AGENTS` in `docs/tracks/` found only the overview card and a "Understanding Bob Modes" title in `setup.html`. No other track depends on Understand today.
- **Status:** `[ ] pending`

## Troubleshooting for this lab

Reused from [`TROUBLESHOOTING-LIBRARY.md`](../TROUBLESHOOTING-LIBRARY.md):

| ID | Where in the lab | Why |
|---|---|---|
| TS-04 | Step 2.1 | IBM i modes missing (only if the lab uses an IBM i mode) |
| TS-10 | Step 2.1 | Chat scope must be Library List (only if the lab keeps that instruction) |
| TS-11 | Steps 2.3 to 2.5 | Bob pauses for **Approve**. Tracing across several members can take many reads |

Proposed new items (TS-40 onward; Lab 1 used TS-36 to TS-39). These come from the nature of the lab and are **not verified**. Validate them in a dry run before publishing.

| Proposed ID | Symptom | Fix text |
|---|---|---|
| TS-40 | Bob reads `FRS401B` or the wrong library instead of `FRS401` | Prompt 1 asks Bob to confirm the exact member it read. If it names anything other than `FLGHT4nn/QRPGSRC(FRS401)`, re-send prompt 1 with the full library path. |
| TS-41 | Bob offers to edit, compile or save a file | Decline. This lab is read-only. Re-state "Keep this read-only" and continue. |
| TS-42 | The Mermaid sequence diagram shows as plain text | Ask Bob to return only the Mermaid block in a fenced `mermaid` code block, or paste it into a Mermaid viewer. |
| TS-43 | Line numbers or statements Bob cites do not match the source | Open the cited member and check. Ask Bob to re-cite from the source, or to mark the item as unverified. |

## Open questions for the user

1. **Mode pill:** The old lab used IBM i Developer plus IBM i Database. This lab reads library source on the IBM i, which needs IBM i tools. Lab 1 was just set to Agent. For this lab I recommend **IBM i Developer** (Library List scope), because Agent mode may not have the IBM i tools to read `QRPGSRC` members. Confirm, or say which pill to show.
2. **Time tag:** Four prompts plus review. I suggest `~20 min`. The old lab was `~40 min`.
3. **Scope instruction:** Should attendees set chat scope to Library List (keeps TS-10 and the IBM i modes instruction in step 2.1)? Recommended yes if IBM i Developer mode is used.
4. **Verify step:** The `.md` gives no answer key. Choose one:
   a. No table. Only a note to open the cited lines and check them.
   b. A "What the trace should contain" `.data-table`, built only from facts already in the prompts (caller `FRS000`, file `AGENTSL`, subfile `FRS401DF`, parameter `PAGENT` at 10 characters, flow into `FRS001` as `AGENT#`, CREATE branch). Needs an SME to confirm each row against the source.
5. **Prompt 4 depends on one specific run.** It says "Remove the total dispatch-path count and the dead-code conclusion about `FRS401B`", and "for the Wabtec walkthrough". Bob will only have produced those items if prompt 3's answer included them. Keep prompt 4 verbatim and add a note, or reword prompt 4 so it works for every attendee? I recommend verbatim plus a note: "If your document has no dispatch-path count or `FRS401B` conclusion, there is nothing to remove." Please confirm.
6. **Save the document?** The guide says return the Markdown in chat. Should there also be an optional step to save `FRS401_Process_Trace.md` to the IFS? Default: no, because the lab is read-only.
7. **Screenshots:** Will you supply any (for example, `FRS401` open in the editor)? Default: none.
