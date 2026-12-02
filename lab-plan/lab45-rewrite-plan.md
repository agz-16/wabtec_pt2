# Lab 4 and Lab 5 Rewrite Plan — Field Expansion: Plan, then Impact Analysis

## Top-Level Overview

**Goal:** Replace the current content of [`docs/tracks/track-3.html`](../docs/tracks/track-3.html) (old "Field Expansion", plan **and implement**) and [`docs/tracks/track-4.html`](../docs/tracks/track-4.html) (old Database Optimization) with two new labs. Both come from one source file: [`lab4-field-expansion-lab/README.md`](lab4-field-expansion-lab/README.md). The README is split in two:

| New lab | Card file | README parts | What the attendee does |
|---|---|---|---|
| Lab 4 — Plan a Field Expansion | `track-3` | Part 1 (explore the screen, including the 5250 terminal) + Part 2 (plan the change) | Previews `FRS021DF`, views the screen in Bob's 5250 terminal, has Bob write `FLHRS-plan.md`, accepts the plan |
| Lab 5 — Impact Analysis of the Field Expansion | `track-4` | Part 3 (Understand scan, permissions, impact analysis prompt, review report, "what the analysis cannot see") | Scans `FLGHT4nn` in Understand, runs the impact analysis, reviews `FLHRS-impact-analysis.md` |

**Nothing is implemented in either lab.** The README is planning and analysis only. Bob writes two Markdown files and changes no source or object. The old Lab 5 implementation steps (DDS, RPG, build, validate) and the "custom rule" step are removed.

**What each lab must prove** (from [`lab-guide-rewrite-plan.md`](lab-guide-rewrite-plan.md) and the seller's note: "show them a plan for adding a new feature and which modules are affected"):
- Lab 4: Bob can turn a business request (Total Flight Hours) into a concrete, step-by-step plan that follows an existing field's path (Mileage), without changing anything.
- Lab 5: Bob can find which modules the planned change touches, give each a verdict with evidence, and state what the scan cannot see.

**Approach:** Same as Labs 1 to 3. Pour the content into the existing card markup. No CSS, `app.js` or build-script changes in this plan. Prompts are copied verbatim from the README (join wrapped lines only).

**Non-goals:**
- No Tim Ledford "known list" comparison. The README has no such step and the lab owner has said it was never built. The master plan's Sub-Task 6 wording should be corrected (see Sub-Task 4).
- No separate Car Hire owner-number lab. The seller's note says it is "probably" Db2 field expansion and "sounds like" the same kind of demo. Lab 5 here covers the blast-radius idea for the Total Flight Hours change. Say so in the Overview blurb; do not claim it analyzes the Car Hire owner number.
- No change to track order, other tracks, `docs/_template/`, or setup text beyond what Sub-Task 4 lists.

## Decisions

1. **Split confirmed by the user:** Part 1+2 → Lab 4 (`track-3`); Part 3 → Lab 5 (`track-4`). Six labs total are kept.
2. **Keep `id`, class and slug:** `track-3` stays `card-3`/`track-3`; `track-4` stays `card-4`/`track-4`. Labels become "Lab 4" and "Lab 5". Card colors follow the track class (cosmetic, left as is).
3. **Mode:** IBM i Developer mode, **Library List (QSYS)** scope, for both labs. Use the existing `mode-pill--developer` pill (as `track-3` has today).
4. **5250 steps are inlined in Lab 4** (README Part 1 has them in full). They do not point to `track-7`. This removes the dependency on `track-7`; the old "Lab 4 → 4.1" references in `track-3` disappear with the rewrite. The master plan's Sub-Task 6 step 4 (moving 5250 instructions out of `track-7`) is therefore not needed. The 5250 images already exist in `docs/img/`.
5. **Lab 5 opening carries over from Lab 4:** An opening `.info-box` in `detail-intro` states Lab 5 continues Lab 4: use the same library `FLGHT4nn`, ideally the same chat, and the plan accepted at the end of Lab 4 (`/home/ITZUSER/FLGHT4nn/plans/FLHRS-plan.md`). The README's Part 3 prompt already depends on that plan.
6. **Plan-file fallback (confirmed):** The sample transcript shows the plan was never saved to a file once, and Bob fell back to the chat plan. Add one short `.info-box` in Lab 5 telling attendees that if `FLHRS-plan.md` is missing, they should ask Bob to save the Lab 4 plan to that path first. No change to the prompt text.
7. **Time tags:** The README says `~45 min` total. Suggested split: Lab 4 `~20 min`, Lab 5 `~25 min`. These are placeholders until a dry run.
8. **Report content is not copied into the guide.** [`FLHRS-impact-analysis.md`](lab4-field-expansion-lab/FLHRS-impact-analysis.md) is a sample output from a real run on `FLGHT419`. Use it only to check that the Lab 5 "good report" bullets match reality. It contains a real library name (`FLGHT419`) and row counts, so it must not be published or inlined.
9. **Accuracy note for Lab 5:** The sample run found `FRS003` as Recompile only and `BFLGHT` as high risk, and found that the menus call `FLGHT400`. The README already names `FRS003`, `FRS413` and `BFLGHT` as expected candidates. Keep that wording. Do not add the sample's specific counts.

## Source material (from the README)

| Item | Detail |
|---|---|
| Field names | `FLHRS` (PF, 4P 0), `FHRS` (LF/RPG, RENAME), `SFLHRS` (DDS screen, 4/0, I/O, after Mileage). Shown as a table; carry it into Lab 4's `detail-intro` |
| Prerequisite box | Developer mode, scope Library List (QSYS), `FLGHT4nn` on the library list. `nn` explanation. Both labs need it |
| Lab 4 prompts | (1) Preview `FRS021DF`; (2) Planning prompt that writes `/home/ITZUSER/FLGHT4nn/plans/FLHRS-plan.md` |
| Lab 4 tables | Mileage path → new Flight Hours path (4 rows); spec attribute table (6 rows) |
| Lab 4 checkpoint | Confirm the plan touches only four objects, the 233→236 bump, post-CHAIN `FHRS→SFLHRS` move, other programs as follow-up, an Assumptions section. Then reply "I accept this plan as the basis for the impact analysis. Do not implement it." |
| Lab 5 steps | 1 Scan in Understand (icon or command palette, Applications tab, Add application, Scan); 2 Enable Documentation and Understand permissions; 3 impact analysis prompt writing `/home/ITZUSER/FLGHT4nn/docs/impact-analysis/FLHRS-impact-analysis.md`; 4 review the report |
| Lab 5 tips | `UNDERLIB` install tip; rescan tip; "approve each time"; "choose A different task…"; "one source file at a time" tip |
| Lab 5 limits | "What the analysis cannot see" list (6 bullets) |
| Images — already in `docs/img/` | `hover-click-terminals`, `choose5250`, `5250login`, `5250user`, `menuscreen`, `5250-com1`, `flghtadded`, `entercom2`, `flightmatscreen` |
| Images — new | `understand_icon`, `understand_command_palette`, `add-application`, `scan`, `enable-permissions` |

## Sub-Tasks

Run each in its own chat. Each starts by reading this file and [`lab-guide-rewrite-plan.md`](lab-guide-rewrite-plan.md). Order: 1, 2, 3, 4.

### Sub-Task 1 — Lab 4: rewrite `track-3.html` (explore + plan)

- **Intent:** Replace the old plan-and-implement lab with the new Lab 4, planning only.
- **Expected Outcomes:** `track-3.html` holds only the new Lab 4. Label "Lab 4". Title along the lines of "Field Expansion: Plan Total Flight Hours". `card-desc` in the Lab 1 shape (intro, "What you'll do", "Why it matters"), Developer-mode pill and a time tag. `detail-intro` has the field-name table, the planning-only warning (nothing is implemented, Bob writes only the plan file), and the prerequisite box with the `nn` note. Steps numbered 4.1 and 4.2. Wrap-up states what was proved.
- **Todo List:**
  1. Step 4.1 — Explore the Flight Maintenance Screen: prompt 1 in a `.step-prompt`; expected-result `.info-box`; then the 5250 sub-steps (open terminal, sign on, `ADDLIBLE FLGHT4nn`, `CALL FLGHT4nn/FRS021`, press F3) mirroring the `.mode-step` markup used in [`docs/tracks/track-7.html`](../docs/tracks/track-7.html) section 4.1. Keep the password-paste tip. Reuse the existing images.
  2. Step 4.2 — Plan the Change: spec table, planning prompt in a `.step-prompt`, expected result with the Mileage → Flight Hours path table, and the checkpoint `.info-box` ending with the accept-the-plan reply. Say the plan stays in chat context for Lab 5.
  3. Add TS-19/TS-20 only if the lab still compiles anything. It does not, so skip them. Add TS-10 (chat scope must be Library List) at the prerequisite box.
  4. Remove old content: custom-rule step (5.1), the DDS/RPG/build/validate steps (5.4 to 5.7), and the "Lab 4 → 4.1" references. Check that `FLHRS`, `FHRS`, `SFLHRS` appear as literal text, and that `FLGHT4nn` appears only in replaced elements (`pre`, `code`, `.step-title`, `.step-desc`, `.info-box`, `.detail-intro`, `.step-screenshot-caption`), never in `.uc-title` or `.card-desc`.
  5. Remove images only `track-3` used (`custom-mode-1` to `-4`, `newfield`): grep `docs/` including event folders first and delete only if nothing else references them.
- **Relevant Context:** [`docs/tracks/track-3.html`](../docs/tracks/track-3.html); markup models [`track-1.html`](../docs/tracks/track-1.html), [`track-2.html`](../docs/tracks/track-2.html), [`track-5.html`](../docs/tracks/track-5.html); [`lab3-rewrite-plan.md`](lab3-rewrite-plan.md) for the pattern. Copy buttons work only inside `.step-prompt`, `.prompt-box`, `.code-block` with a `<pre>`. The `ADDLIBLE` and `CALL` commands go inside `<pre>` or `<code>` so autofill applies.
- **Status:** `[x] done` — `track-3.html` rewritten as Lab 4. Removed `custom-mode-1` to `-4` and `newfield` from `docs/img/` (no other references). TS-10 text is inlined in the prerequisite box. `build-offline.py` passes and the offline copy was rebuilt. Browser preview and the troubleshooting-library update remain for Sub-Task 3. Deviation from "verbatim": both README prompts open with a "FLGHT4nn is a placeholder for my own library… Never write the literal text 4nn" paragraph. It is left out of the guide because autofill would turn it into nonsense (for example "FLGHT405 is a placeholder…"). The rest of each prompt is verbatim. Lab 5's impact-analysis prompt needs the same treatment.

### Sub-Task 2 — Lab 5: rewrite `track-4.html` (Understand scan + impact analysis)

- **Intent:** Replace the old Database Optimization lab with the new Lab 5, the impact analysis report.
- **Expected Outcomes:** `track-4.html` holds only the new Lab 5. Label "Lab 5". Title along the lines of "Impact Analysis: What Else Does the Change Touch?". `detail-intro` opens with the carry-over note from Lab 4 (Decision 5) and the read-only warning. Steps 5.1 to 5.4 below. Wrap-up states what was proved and that the report is the deliverable.
- **Todo List:**
  1. Step 5.1 — Scan your library in Understand: the four numbered actions with the two icon/palette images, `add-application`, `scan`. Carry the `UNDERLIB` and rescan tips as `.info-box`.
  2. Step 5.2 — Enable permissions: one `.mode-step` with `enable-permissions` image.
  3. Step 5.3 — Run the impact analysis: prompt verbatim in a `.step-prompt`. Keep the "Approve each time" note and the two tips (menu choice, one source file at a time).
  4. Step 5.4 — Review the report: bullets for what a good report contains (including `FRS003`/`FRS413`/`BFLGHT` as expected candidate kinds, and the build order), the follow-up prompt tip, and the "What the analysis cannot see" list.
  5. Add TS-21 (other programs are also affected) at 5.4. TS-22 does not apply (no database objects are created).
  6. Remove old content and any images only `track-4` used (`review-sql.png`, `workflows-icon.png` and others). Grep `docs/` for other users first.
  7. Decide the plan-file fallback box (Decision 6) with the user.
- **Relevant Context:** [`docs/tracks/track-4.html`](../docs/tracks/track-4.html); README Part 3; the sample [`FLHRS-impact-analysis.md`](lab4-field-expansion-lab/FLHRS-impact-analysis.md) (read-only reference, never published). New images from `lab4-field-expansion-lab/img/` go to `docs/img/` referenced as `src="img/<file>"`; use descriptive file names consistent with the Lab 3 copies (for example `lab5-understand-icon.png`).
- **Status:** `[x] done` — `track-4.html` rewritten as Lab 5 (title "Impact Analysis: What Else Does the Change Touch?", `~25 min`, Developer pill, Read-only tag). Plan-file fallback and carry-over boxes are in `detail-intro`. New images copied to `docs/img/` as `lab5-understand-icon`, `lab5-understand-command-palette`, `lab5-add-application`, `lab5-scan`, `lab5-enable-permissions`. Removed `review-sql.png` (only `track-4` used it); kept `workflows-icon.png` (`track-6` uses it). Prompt is verbatim minus the "placeholder" preamble. TS-21 is covered by a "follow-up work" box at 5.4. The `build-offline.py` run passes.

### Sub-Task 3 — Preview, rebuild offline, update the library

- **Intent:** Confirm both cards work on the site and offline.
- **Expected Outcomes:** Both labs load via a local server, all copy buttons work, `FLGHT4nn` autofills after a library is picked, all images load, and `python3 build-offline.py` passes with no `fail()`.
- **Todo List:**
  1. Run `python3 -m http.server --bind 127.0.0.1` in `docs/`. Open Lab 4 and Lab 5, expand each step, test every copy button, check every screenshot.
  2. Run `python3 build-offline.py` from the repo root. Commit `offline/` and `offline.zip`. Never hand-edit them.
  3. Update [`TROUBLESHOOTING-LIBRARY.md`](../TROUBLESHOOTING-LIBRARY.md) quick-lookup table: Lab 4 lists TS-10 only; Lab 5 lists TS-10 and TS-21. Mark TS-19 and TS-20 as no longer used by a lab (keep them). Row "5 Owner-number expansion" is replaced.
- **Relevant Context:** `AGENTS.md` offline-build constraints; the library table at lines 314 to 316.
- **Status:** `[ ] pending`

### Sub-Task 4 — Update the master plan and fix cross references

- **Intent:** Keep [`lab-guide-rewrite-plan.md`](lab-guide-rewrite-plan.md) and the guide consistent with what Labs 4 and 5 now are.
- **Expected Outcomes:** No stale text about a known list, a Car Hire owner-number lab or `track-7` hosting the 5250 steps for Lab 4.
- **Todo List:**
  1. In the master plan: correct the Lab 4 and Lab 5 rows of both tables and Sub-Tasks 6 and 7 to match this plan; mark them done when complete. Remove the "Tim Ledford known list" and "continuation of 4" assumptions and the owner-number wording. Note that Lab 5 is the second half of one `.md`.
  2. Leave a one-line note for the Overview card (master Sub-Task 2): Lab 4 "Plan a new field from the PF to the 5250 screen without changing anything." Lab 5 "Bob scans the application, finds every program the change touches, and writes an impact analysis report."
  3. Grep `docs/tracks/` and `docs/setup.html` for `Lab 4`, `Lab 5`, `Field Expansion`, `FLHRS`, `custom-mode`. Fix pointers owned by these labs. `track-7` and `setup.html` lines about the React lab belong to master Sub-Task 9.
  4. If `docs/tracks/setup.html` changes, run `python3 build-setup-md.py`, commit `docs/setup.md`, and rebuild offline again.
- **Relevant Context:** Lines 20, 44 to 46, 136 to 158 of the master plan. `docs/tracks/overview.html` line 64 still describes the old React lab.
- **Status:** `[ ] pending`

## Troubleshooting for these labs

| ID | Where | Why |
|---|---|---|
| TS-10 | Lab 4 prerequisite box; Lab 5 step 5.3 | Chat scope must be Library List (QSYS) |
| TS-21 | Lab 5 step 5.4 | Other programs are also affected by a change |
| TS-19, TS-20 | Not used | They cover compile failures; neither lab compiles |

The README's own tips (password paste, UNDERLIB, rescan, approve prompts, one-file-at-a-time search) are carried inline at the matching steps.

## Open Questions

1. **Plan-file fallback box (Decision 6):** Add a short Lab 5 note for attendees whose Lab 4 plan was only in chat, not saved? Recommended yes.
2. **Lab 5 title:** Okay with "Impact Analysis: What Else Does the Change Touch?" Or prefer a name that matches the use case wording ("Change-Impact Analysis")?
3. **Time tags:** `~20 min` and `~25 min` are guesses. Confirm or change.
4. **Card icon:** `track-3` and `track-4` have their own icons. Keep them, or change `track-4`'s (currently a database icon) to fit impact analysis?
