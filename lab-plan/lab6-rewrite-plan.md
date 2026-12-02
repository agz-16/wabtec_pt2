# Lab 6 Rewrite Plan — RPGUnit Test Planning & Implementation

## Top-Level Overview

**Goal:** Turn the lab author's [`README.md`](lab6_modernization_rpgunit-lab/README.md) into the guide's Lab 6 by replacing the content of [`docs/tracks/track-6.html`](../docs/tracks/track-6.html). The README is the finished lab. This is a formatting job, not a content rewrite. Do not add, remove or reinterpret steps.

**Approach:** Same as Labs 1 to 5. Pour the README into the existing card markup. Only text, steps, prompts and screenshots change. No CSS, `app.js` or build-script changes. Keep the README's wording as closely as possible. The README is longer than the old card (every step has a "Why" paragraph and a screenshot caption), so keep that extra text instead of trimming it back to the old short style.

**Non-goals:**
- No new hardcoding, duplicated-logic, modular-design or SME-comparison content. The master use-case table (use case 6) mentions these, but the README does not cover them. Do not invent them. See Note 1.
- No new CSS or card markup, no placeholder-autofill change, no edits to other tracks, no edit to `docs/_template/`.
- Overview-card wording and the track order belong to Sub-Tasks 1 and 2 of [`lab-guide-rewrite-plan.md`](lab-guide-rewrite-plan.md).

## Decisions

1. **Card:** Reuse `track-6`. Keep `id="card-6"` and class `track-6`. Label becomes "Lab 6". Title stays "RPGUnit Test Planning & Implementation" (README title).
2. **Follow the README as written.** Its steps, prompts-to-click, tables, code and callouts are the source of truth. Mirror its wording ("Why:" sentences, "What this code does", "How to read the output").
3. **Numbering:** README "Part 1–4" becomes guide sections 6.1–6.4. README "Step N" becomes the numbered `.mode-step` inside each section. Update in-text cross references accordingly ("Part 3" → "6.3", "Part 4" → "6.4", "Part 1" → "6.1").
4. **Mode and tags:** Keep the `mode-pill--developer` pill ("IBM i Developer mode") and the `~20 min` tag (both in the README header). Keep a tool tag ("RPGUnit workflows", from "Tools: Bob RPGUnit workflows").
5. **Card header text:** Use the Lab 1 and Lab 3 shape for `card-desc`: one intro sentence (README's opening paragraph), "What you'll do" with short numbered one-liners (one per README part), and "Why it matters" (README intro: no test boilerplate by hand). Take the wording from the README, not from the old card.
6. **`detail-intro`:** README's two-workflow list ("Two workflows work together in sequence") plus the `nn` note, reworded as the guide's usual autofill note only if the guide's other labs have one. Otherwise omit the `nn` note, because autofill already replaces `FLGHT4nn`.
7. **Code and tokens:** Use `FLGHT4nn` in `pre`, `code`, `.step-title`, `.step-desc`, `.info-box`, `.data-table td` and `.step-screenshot-caption` only. Never in `.uc-title` or `.card-desc`. The default IFS path in the README (`/home/ITZUSER/FLGHT4nn`) is kept as written.
8. **Source code block:** Copy the `CUSTCHK` source verbatim into a `.step-prompt` with `<pre>` (the copy button needs it). Escape nothing the old card does not already escape. Keep `CUSTOMRZ` / `CUSTNO` as they are.
9. **Tables:** The two "Prompt / Selection" tables in the README become `.data-table` (markup as in [`track-5.html`](../docs/tracks/track-5.html:104)).
10. **Callouts:** README `> 💡` blocks become `.info-box`. The final `> ✅` becomes the closing `.info-box mt-s` as in the old card.
11. **README TODO comment** ("add instructions for what to do if RPGUnit does not show up") is an author note and is not published. Hand it back to the lab owner (see Note 2).

## Source material (from the README)

| README section | Becomes | Content |
|---|---|---|
| Header + intro | `card-desc`, tags, `detail-intro` | ~20 min, IBM i Developer mode, Bob RPGUnit workflows; two workflows in sequence |
| Part 1, Steps 1–3 | 6.1 Prerequisites — Install RPGUnit | Verify IBM i Testing extension; install RPGUnit via connection status bar → Settings → Components → Install component → check RPGUnit → OK; add `RPGUNIT` and `QDEVTOOLS` to the user library list |
| Part 2, Steps 1–2 | 6.2 Create the CUSTCHK Source Member | New member `CUSTCHK.SQLRPGLE` in `QRPGLESRC`; paste source; "What this code does" bullets |
| Part 3, intro + Steps 1–5 | 6.3 Run the RPGUnit Test Plan Creation Workflow | Open workflow from icon; Get Started; selections table; goal, locate/select file, select procedure and Open Module Template, validate environment, generate documents; auto-approve tip; "No thanks" tip |
| Part 4, intro + Steps 1–5 | 6.4 Run the RPGUnit Test Suite Implementation Workflow | Selections table; locate plan docs (defaults `docs/testPlan`, `testSuites`); select `1_CUSTCHK.md`; validate environment (Install, then Cancel on delete popup); implement; review results ("How to read the output", five test cases); failure tip; ✅ callout |
| Wrap-Up | "Lab 6 Wrap-Up" | README paragraph as written |

## Sub-Tasks

### Sub-Task 1 — Bring in the screenshots

- **Intent:** The README ships 21 screenshots, several of which differ from or add to what the guide holds today (the README's component steps use a hover menu, **Settings**, **Install component** and an OK dialog, while the guide says "right-click" and "Add Component"). The old images may therefore show the wrong UI.
- **Expected Outcomes:** All README images are in `docs/img/` under unique `lab6-` names, and every `src` in `track-6.html` resolves. Old images used only by the old Lab 6 are deleted.
- **Todo List:**
  1. Copy every file from `lab-plan/lab6_modernization_rpgunit-lab/img/` to `docs/img/` with a `lab6-` prefix (for example `lab6-components-1.png`, `lab6-plan-01-define-goal.png`, `lab6-impl-13-final-output.png`). Prefixing avoids overwriting same-named files that other tracks might use.
  2. Compare each README image with the existing `docs/img/` file of the same name (`components-1…4`, `add-member`, `testing-libraries`, `workflows-icon`). If a README image is identical, the old file can be reused instead of duplicating it. Do not overwrite `workflows-icon.png` because [`track-4.html`](../docs/tracks/track-4.html:150) may still reference it. Re-grep before deleting.
  3. After the rewrite, grep `docs/` (all event folders too) for `components-1…4`, `add-member`, `testing-libraries`, `tests-pass`. Delete an image only if nothing else references it. Old `tests-pass.png` is replaced by `impl-13-final-output`.
- **Relevant Context:** [`build-offline.py`](../build-offline.py) fails on missing images and requires `src="img/<file>"` relative references. An earlier grep found these old images only in `track-6.html`, except `workflows-icon.png` (also `track-4.html`).
- **Status:** `[ ] pending`

### Sub-Task 2 — Rewrite `track-6.html` as the new Lab 6

- **Intent:** Replace the old content with the README, keeping card structure and look.
- **Expected Outcomes:** [`docs/tracks/track-6.html`](../docs/tracks/track-6.html) holds only the new Lab 6: label, title, `card-desc`, tags, `detail-intro`, sections 6.1–6.4, wrap-up. No "7.x" or "Lab 7" text remains. `id="card-6"` and class `track-6` unchanged.
- **Todo List:**
  1. Card header per Decisions 1, 4 and 5. Icon and `--c6` colour unchanged.
  2. `detail-intro` per Decision 6.
  3. 6.1: three `.mode-step`s. Each has a `.step-title` (README step title), a `.step-desc` that opens with the README's "Why" sentence, then the instructions. For Install RPGUnit, use the README's numbered sub-steps and its four screenshots with the README captions in `.step-screenshot-caption`. Include the "Do not right-click it" warning (`.warn-box` or bold text in the desc). TS-24 text (confirm Installed, otherwise click Install) is already part of README Step 1.
  4. 6.2: two `.mode-step`s. Step 2 has the file name, the code in a `.step-prompt` block, and the "What this code does" bullets.
  5. 6.3: opening paragraph in `.uc-desc` ("What this workflow does"), workflow icon screenshot, the selections table, then five `.mode-step`s from README Steps 1–5 with their screenshots and captions. The auto-approve tip and the "No thanks" tip become `.info-box`es (the latter is TS-25).
  6. 6.4: opening `.uc-desc`, selections table, then five `.mode-step`s. Step 5 contains "How to read the output" (list), the final-output screenshot, the "exact names differ" sentence, and the TS-26 tip as `.info-box`. End with the ✅ `.info-box`.
  7. "Lab 6 Wrap-Up": README paragraph as written.
  8. Use the README wording. Where the old card and README disagree, the README wins.
- **Relevant Context:**
  - Models: [`docs/tracks/track-5.html`](../docs/tracks/track-5.html) (Lab 1, tone, tables, info boxes) and [`docs/tracks/track-2.html`](../docs/tracks/track-2.html) (Lab 3, `.step-title` + `.step-desc` + `.step-screenshot` pattern).
  - Placeholder tokens are replaced only inside `pre`, `code`, `.step-title`, `.step-desc`, `.uc-desc`, `.info-box`, `.warn-box`, `.detail-intro`, `.data-table td`, `.step-screenshot-caption`.
  - Copy buttons only work inside `.step-prompt`, `.prompt-box` or `.code-block` containing a `<pre>`.
  - Check how `<ul>` inside a `.step-desc` renders (the old card only used `detail-list` in `detail-intro`). If it looks wrong, use `detail-list` there or inline text. Do not touch CSS.
- **Status:** `[ ] pending`

### Sub-Task 3 — Preview, rebuild offline, update the library

- **Intent:** Make sure the card works on the site and offline.
- **Expected Outcomes:** Lab 6 loads via a local server, the code copy button works, every screenshot loads, `FLGHT4nn` autofills in the tables, code, titles and captions after a library is picked in step 0.3, and the offline build passes with no `fail()`.
- **Todo List:**
  1. Run `python3 -m http.server --bind 127.0.0.1` inside `docs/`. Open the Lab 6 card, open every section, check images, captions and tables, test the copy button.
  2. Run `python3 build-offline.py` from the repo root. Commit `offline/` and `offline.zip`. Never hand-edit them.
  3. Update [`TROUBLESHOOTING-LIBRARY.md`](../TROUBLESHOOTING-LIBRARY.md): point TS-24, TS-25 and TS-26 "Current source" lines at their new places in `track-6.html`. In the quick-lookup row "6 RPGUnit / modernization" (line 317), list TS-24, TS-25, TS-26. TS-18 and TS-10 are not part of the README, so mark TS-18 as not used by Lab 6 and keep it in the library.
  4. Mark Sub-Task 8 in [`lab-guide-rewrite-plan.md`](lab-guide-rewrite-plan.md) as done and add a note: "README followed as written; hardcoding, duplication, modular design and SME comparison are not in the lab."
- **Relevant Context:** `AGENTS.md` "Offline-build constraints".
- **Status:** `[ ] pending`

### Sub-Task 4 — Check for stale references and hand off

- **Intent:** Nothing in the guide should still point at the old Lab 7 or old step numbers.
- **Expected Outcomes:** No remaining "Lab 7", "7.1"–"7.4" or old-RPGUnit wording outside the overview card, which belongs to the main plan.
- **Todo List:**
  1. Grep `docs/tracks/` and `docs/setup.html` for `Lab 7`, `7\.[1-4]`, `RPGUnit`, `CUSTCHK`. Fix any pointers other than the overview.
  2. Hand over a one-line blurb for the Overview card (Sub-Task 2 of the main plan): "Bob plans, writes and runs RPGUnit tests for an RPG procedure. You review the plan instead of writing test boilerplate."
  3. If `docs/tracks/setup.html` changed, run `python3 build-setup-md.py`, commit `docs/setup.md`, then rebuild offline again.
- **Relevant Context:** [`lab-guide-rewrite-plan.md`](lab-guide-rewrite-plan.md) Sub-Tasks 2 and 10.
- **Status:** `[ ] pending`

## Troubleshooting for this lab

Reused from [`TROUBLESHOOTING-LIBRARY.md`](../TROUBLESHOOTING-LIBRARY.md). All three are already inside the README text. No new items are added.

| ID | Where in the lab | Why |
|---|---|---|
| TS-24 | 6.1 Step 1 | IBM i Testing extension not installed: confirm **Installed**, otherwise click **Install** |
| TS-25 | 6.3 Step 5 | Bob offers to re-run Test Plan Creation: select **No thanks** |
| TS-26 | 6.4 Step 5 | Generated tests fail: ask Bob to explain the failure and help fix it |

## Notes

1. **Gap against the master use-case table.** Use case 6 says Bob should find hardcoding and duplicated logic, propose a modular design, and compare tests with SME expectations. The README covers RPGUnit planning and implementation only. The wrap-up therefore states only what the README says. If the lab owner (Livia) wants the extra pieces, she should add them to the README and this card can be updated afterwards.
2. **Open item for the lab owner:** the README has an unresolved author TODO ("what to do if RPGUnit does not show up under IBM i Testing"). It is left out of the guide.
3. The time tag (`~20 min`) comes from the README.
