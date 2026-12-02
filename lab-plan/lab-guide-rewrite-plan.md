# Lab Guide Rewrite Plan — 6 New Use-Case Labs

## Top-Level Overview

**Goal:** Replace the current lab content published from `docs/` (GitHub Pages) with six new labs, one per use case below. Each new lab is authored from its own `.md` (the steps/outcomes), in its own chat, one lab at a time.

**Approach:** Reuse the existing track "cards" so the site keeps working throughout. Each new lab is poured into the existing track file it most resembles. Old content is overwritten as each lab is rewritten. Any track file left unused at the end is deleted. Until then, all seven old track files stay loaded so the site never breaks mid-rewrite.

**Non-goals:** No redesign of card markup/CSS, no changes to the placeholder autofill, no new events/templates. Setup (`docs/tracks/setup.html`) is only touched where it points at old labs.

**Companion file:** [`TROUBLESHOOTING-LIBRARY.md`](TROUBLESHOOTING-LIBRARY.md) lists every existing troubleshooting item (IDs `TS-01`…`TS-35`), what it troubleshoots, which kind of step it applies to, and the fix text. When a new lab has a matching step, copy the fix inline from there.

### Source use-case table (from the user, verbatim; this is the source of truth for what each lab must prove)

| # | Use case | What Bob should prove | Scope | Owner |
|---|---|---|---|---|
| 1 | Legacy knowledge ingestion | Turn unstructured Car Hire docs into a searchable technical knowledge base | Ingest one document (Railinc OT-18.pdf) and ask 2–3 questions | Prachi |
| 2 | End-to-end process discovery | Rebuild the execution path, call tree, business rules, and files/tables touched for a process like EDI or the Car Hire payables run | Flight400 code explanation and architecture docs, adding one artifact | Prachi |
| 3 | Production support and impact analysis | Start from a symptom or error and trace the likely path, affected programs, and dependencies | Flight400 "server not connected" issue: force an error and produce an error analysis report | Frank |
| 4 | Change-impact analysis against a known answer | Analyze the GWI expansion for two new holding companies and compare Bob's list with Tim Ledford's known list to measure accuracy | Flight400 field expansion (add Total Flight Hours), with impact analysis steps 5.1–5.3 and a report | Livia |
| 5 | Large cross-application change analysis | Find everything that would change for the Car Hire owner-number expansion, to test whether Bob can judge the blast radius | Believed to be a continuation of 4 | Livia |
| 6 | Modernization, refactoring and testing | Find hardcoding and duplicated logic, propose a modular design, and generate tests to compare with SME expectations | Flight400 RPGUnit test planning and implementation | Livia |

Each lab's `.md` supplies the actual steps. This table supplies the goal ("prove") that the lab's wrap-up should confirm. Each lab's wrap-up should state what was proved.

### Lab sequence and how the labs relate

Labs run in this order after Setup: 1, 2, 3, 4, 5, 6. The labs are mostly independent. Only these links are known:
- Lab 5 is believed to be a continuation of Lab 4 (same expansion theme, wider scope). Its opening should name what carries over from Lab 4.
- Labs 1 and 2 are both owned by Prachi, so keep their tone and prompt style consistent.
- Labs 4 to 6 are all owned by Livia; Labs 4 and 5 use impact analysis.
- Lab 2 builds the architecture docs and `/init` context. Later labs can rely on them only if the lab's `.md` says so, since each attendee runs their own library.

Confirm or correct these when each lab's `.md` arrives.


### Use case → card mapping (proposed; please confirm)

| New lab | Use case | Reuses card (file) | Why it is the closest match | Owner |
|---|---|---|---|---|
| 1 | Legacy knowledge ingestion (Railinc OT-18.pdf, ask 2–3 questions) | `track-5` (current Lab 1, "Ask Bob About Your System") | Short, prompt-and-answer lab: copy a prompt, read Bob's answer | Prachi |
| 2 | End-to-end process discovery (call tree, business rules, files touched; add one artifact) | `track-1` (current Lab 3, "Code Explanation & Architecture Documentation") | Already does `/init`, Understand, architecture doc, ERD | Prachi |
| 3 | Production support / impact analysis ("server not connected" error report) | `track-2` (current Lab 2, "Program-Level Explanation") | Explains a program's flow from the code; closest to symptom-to-program tracing. TS-27…TS-29 are the matching troubleshooting material. | Frank |
| 4 | Change-impact vs Tim Ledford's known list (add Total Flight Hours, impact steps 5.1–5.3, report) | `track-3` (current Lab 5, "Field Expansion") | Same application change and same step numbering | Livia |
| 5 | Large cross-application change (Car Hire owner-number expansion), continuation of 4 | `track-4` (current Lab 6, "Database Optimization") | No close match exists; this is the card whose content is least related to the new labs | Livia |
| 6 | Modernization, refactoring, RPGUnit tests | `track-6` (current Lab 7, "RPGUnit") | Same RPGUnit planning/implementation workflows | Livia |
| — | (leftover) React Carbon app from green screen | `track-7` | No new use case maps here. Its troubleshooting is already preserved as TS-30…TS-35. **Delete after all six labs are done** | — |

> **The mapping is provisional.** It is based only on the use-case descriptions. When a lab's `.md` arrives, the best-fit card might change. That is unlikely. If it does, only that lab's sub-task changes (swap the file it targets and the slug order in Sub-Task 1). Nothing else in the plan depends on it.

Display order must follow the use-case numbers: `setup, overview, track-5, track-1, track-2, track-3, track-4, track-6` (and `track-7` kept at the end only while it still exists).

### Findings from research that shape the plan

- Track order list exists in two places that must stay identical: `DEFAULT_TRACK_SLUGS` in [`docs/js/app.js`](docs/js/app.js:135) and `SLUGS` in [`build-offline.py`](build-offline.py:32). Both currently read `setup, overview, track-5, track-2, track-1, track-7, track-3, track-4, track-6`. `overview` is a card the old AGENTS.md notes did not list.
- [`AGENTS.md`](AGENTS.md) mentions `ADDITIONAL_SLUGS` / an "Additional Exercises" group, but neither exists in `app.js` or `build-offline.py` (grep found no match). Only the `setup` group is collapsed. AGENTS.md should be corrected as part of cleanup.
- Card label text ("Lab 1" … "Lab 7") and wrap-up titles are hardcoded in each track file. Card color is tied to the `track-N` CSS class in [`docs/css/styles.css`](docs/css/styles.css:381), not to display position. After reordering, card colors will no longer run in rainbow order (cosmetic only; left as is, see Decisions).
- Cross references to old labs that will break or become wrong:
  - [`docs/tracks/overview.html`](docs/tracks/overview.html) describes exactly four labs.
  - [`docs/tracks/setup.html`](docs/tracks/setup.html:272) (Dev Port is "used later in Lab 4") and line 326 (key permissions "Lab 4 … T2 … Lab 4 Troubleshooting").
  - [`docs/tracks/track-3.html`](docs/tracks/track-3.html:117) and line 309 ("Lab 4 → 4.1" for the 5250 terminal).
  - [`docs/tracks/track-1.html`](docs/tracks/track-1.html:78) ("Flight Maintenance screen used in Lab 5").
- [`docs/_template/js/config.js`](docs/_template/js/config.js:32) documents valid slugs `track-1`…`track-7`. Events can pin their own `tracks:` list, so removing a slug file would silently drop that track for any event config still naming it. The template is not edited (see Decisions).
- Existing troubleshooting is almost entirely in the old Lab 4 (React) card plus scattered boxes in Setup, Lab 3, Lab 5, Lab 6, Lab 7. That is why the troubleshooting library is kept separately.
- Offline build constraints still apply to every new lab: images as `src="img/<file>"` in `docs/img/`, no `url(...)` in CSS, no `img/` string in `app.js`.

---

## Sub-Tasks

Sub-tasks 1–2 are one-time prep. Sub-tasks 3–8 are the six lab rewrites, done independently, each in its own chat with that lab's `.md`. Sub-tasks 9–10 are final cleanup.

### Sub-Task 1 — Lock the structure and ordering

- **Intent:** Make the site list the labs in the new order before any content changes, so each rewrite can be previewed in its final position.
- **Expected Outcomes:** Site loads cards in the order Setup, Overview, Lab 1 … Lab 6 (+ leftover `track-7` at the end). Offline build still succeeds.
- **Todo List:**
  1. Change `DEFAULT_TRACK_SLUGS` in [`docs/js/app.js`](docs/js/app.js:135) to `setup, overview, track-5, track-1, track-2, track-3, track-4, track-6, track-7`.
  2. Make the identical change to `SLUGS` in [`build-offline.py`](build-offline.py:32).
  3. Update the `card-label` text in each reused track so it shows its new number (`track-5`→Lab 1, `track-1`→Lab 2, `track-2`→Lab 3, `track-3`→Lab 4, `track-4`→Lab 5, `track-6`→Lab 6, `track-7`→a neutral label such as "Legacy (to be removed)").
  4. Run `python3 -m http.server` in `docs/` and confirm order and that nothing 404s.
  5. Run `python3 build-offline.py`; commit `offline/` and `offline.zip` (never hand-edit).
- **Relevant Context:** [`AGENTS.md`](AGENTS.md) "Structure gotchas"; slug duplication in `app.js` and `build-offline.py`.
- **Status:** `[ ] pending`

### Sub-Task 2 — Rewrite the Overview card for six labs

- **Intent:** The "About the Labs" card currently documents four labs and says "four main labs". It should describe the six use cases.
- **Expected Outcomes:** [`docs/tracks/overview.html`](docs/tracks/overview.html) has six `.use-case` entries with title, what you do, and a "Why it matters" `.info-box`; the `card-desc` no longer says "four".
- **Todo List:**
  1. Draft six short blurbs from the use-case table (what Bob should prove + scope), plain language, no hardcoded library/IP.
  2. Replace the four existing entries, keep the existing markup.
  3. Fix the `card-desc` / `detail-intro` count and wording ("each builds on the one before it" only if still true; labs 4–5 are, the others are not necessarily).
  4. Do this last among prep work, or revisit after each lab if titles change.
- **Relevant Context:** `overview.html` markup is the model for `.use-case` / `.uc-body`; tokens in `.uc-title`/`.card-desc` are NOT autofilled.
- **Status:** `[ ] pending`

### Sub-Task 3 — Lab 1: Legacy knowledge ingestion (`track-5`)

- **Intent:** Turn Car Hire documents into a searchable knowledge base; ingest `Railinc OT-18.pdf` and ask 2–3 questions.
- **Expected Outcomes:** `track-5.html` contains the new Lab 1 only (card label, title, `card-desc`, `card-tag`s, `detail-intro`, steps, wrap-up). Nothing from the old CPU/job prompts remains.
- **Todo List:**
  1. Read Lab 1's `.md`; map its sections to `.use-case` blocks (numbered 1.1, 1.2 …).
  2. Rewrite using the existing `.mode-step` / `.step-prompt` / `.info-box` markup (mirror the current `track-5.html`).
  3. Add new screenshots as `docs/img/<file>` referenced `src="img/<file>"`; remove images that become unreferenced only if no other track uses them.
  4. Pull matching troubleshooting from the library (likely TS-04, TS-10, TS-11).
  5. Update the Overview blurb for Lab 1 if wording changed.
  6. Preview locally, then `python3 build-offline.py`.
- **Relevant Context:** [`docs/tracks/track-5.html`](docs/tracks/track-5.html); [`TROUBLESHOOTING-LIBRARY.md`](TROUBLESHOOTING-LIBRARY.md); copy buttons work only inside `.step-prompt`/`.prompt-box`/`.code-block` containing a `<pre>`.
- **Status:** `[ ] pending`

### Sub-Task 4 — Lab 2: End-to-end process discovery (`track-1`)

- **Intent:** Rebuild execution path, call tree, business rules and files touched for a process (EDI / Car Hire payables), using the FLIGHT400 code explanation and architecture docs, and add one artifact.
- **Expected Outcomes:** `track-1.html` holds the new Lab 2; the `/init`, Understand and architecture/ERD steps are kept, edited, or dropped as the `.md` dictates.
- **Todo List:**
  1. Compare Lab 2's `.md` against current steps 3.1–3.5; keep steps that still match, rewrite others.
  2. Preserve `/init` and Understand troubleshooting (TS-15, TS-16, TS-17) at the matching steps.
  3. Fix the stale reference to "Lab 5" in the `FRS021DF` tip if still present.
  4. Preview and rebuild offline.
- **Relevant Context:** [`docs/tracks/track-1.html`](docs/tracks/track-1.html) (steps 3.1–3.5, Understand section lines ~162–272).
- **Status:** `[ ] pending`

### Sub-Task 5 — Lab 3: Production support and impact analysis (`track-2`)

- **Intent:** Starting from a symptom ("server not connected"), force an error and produce an error analysis report tracing the path, affected programs and dependencies.
- **Expected Outcomes:** `track-2.html` holds the new Lab 3; FRS409 modernization steps are gone unless the `.md` reuses them.
- **Todo List:**
  1. Read Lab 3's `.md` and build sub-steps; keep the "FRS409 explain" step pattern only if useful.
  2. Add RPG0211 diagnosis material (TS-27, TS-28, TS-29) where the error is forced and analyzed.
  3. Remove the modernization workflow steps and TS-18 note if the new lab no longer runs it.
  4. Preview and rebuild offline.
- **Relevant Context:** [`docs/tracks/track-2.html`](docs/tracks/track-2.html); [`FLIGHT400-LAB-SITE-KNOWLEDGE.md`](FLIGHT400-LAB-SITE-KNOWLEDGE.md:2271) Appendix A error-handling section.
- **Status:** `[x] done` — see [`lab3-rewrite-plan.md`](lab3-rewrite-plan.md). Lab 3 uses the `.md` as written (compile failure + runtime key mismatch in `FRS021`), not the "server not connected" wording, and does not use TS-27 to TS-29.

### Sub-Task 6 — Lab 4: Change-impact analysis with known answer (`track-3`)

- **Intent:** Add Total Flight Hours, perform impact analysis (steps 5.1–5.3), compare Bob's list with Tim Ledford's known list, and produce a report.
- **Expected Outcomes:** `track-3.html` holds Lab 4; the DDS/RPG implementation steps (5.4–5.7) are kept or cut per the `.md`; accuracy comparison is explicit.
- **Todo List:**
  1. Keep 5.1–5.3 (rule, explore, plan) and re-label to the new numbering.
  2. Add the report and known-list comparison step.
  3. Keep TS-19, TS-20, TS-21 notes where the implementation steps remain.
  4. Replace "Lab 4 → 4.1" 5250 references (lines ~117, ~309) with the correct new reference or inline the 5250 instructions (they live in `track-7` which will be deleted).
  5. Preview and rebuild offline.
- **Relevant Context:** [`docs/tracks/track-3.html`](docs/tracks/track-3.html). The 5250 terminal instructions currently live in [`track-7.html`](docs/tracks/track-7.html:29) 4.1 and must be moved before `track-7` is deleted if still needed.
- **Status:** `[ ] pending`

### Sub-Task 7 — Lab 5: Large cross-application change (`track-4`)

- **Intent:** Find everything that changes for the Car Hire owner-number expansion and judge the blast radius; a continuation of Lab 4.
- **Expected Outcomes:** `track-4.html` holds Lab 5 with a start that states what is carried over from Lab 4; DB-optimization content is gone.
- **Todo List:**
  1. Read Lab 5's `.md`; open with a prerequisite note linking back to Lab 4.
  2. Add TS-21 (follow-up work) and TS-22 only if database objects are created.
  3. Preview and rebuild offline.
- **Relevant Context:** [`docs/tracks/track-4.html`](docs/tracks/track-4.html). If the user prefers a different spare card, swap in Open Question 1.
- **Status:** `[ ] pending`

### Sub-Task 8 — Lab 6: Modernization, refactoring and testing (`track-6`)

- **Intent:** Find hardcoding and duplicated logic, propose a modular design, generate tests, compare with SME expectations (RPGUnit planning and implementation).
- **Expected Outcomes:** `track-6.html` holds Lab 6, keeping the RPGUnit install/plan/implement flow and adding the refactoring/SME-comparison pieces.
- **Todo List:**
  1. Read Lab 6's `.md`; keep 7.1–7.4 structure where it matches.
  2. Keep TS-24, TS-25, TS-26 at the matching steps; add TS-18 if a workflow launches.
  3. Preview and rebuild offline.
- **Relevant Context:** [`docs/tracks/track-6.html`](docs/tracks/track-6.html).
- **Status:** `[x] done` — README followed as written; hardcoding, duplication, modular design and SME comparison are not in the lab.

### Sub-Task 9 — Remove the leftover card and fix stale cross-references

- **Intent:** After all six labs exist, delete what is no longer used and fix every pointer to old labs.
- **Expected Outcomes:** No reference to "Lab 7", the React lab, or old numbering remains; unused track files are gone; the site and offline build run clean.
- **Todo List:**
  1. Confirm `TROUBLESHOOTING-LIBRARY.md` TS-30…TS-35 still holds everything from `track-7` before deleting it (and any 5250 steps are moved).
  2. Remove `track-7` from `DEFAULT_TRACK_SLUGS` and `SLUGS`; delete `docs/tracks/track-7.html`. Optionally delete images used only by it (check by grepping `docs/tracks`).
  3. **Keep** the SSH key and Dev Port text in [`docs/tracks/setup.html`](docs/tracks/setup.html:272) (decided). Only fix the dangling "Lab 4" / "Lab 4 Troubleshooting" wording at lines 272 and 326, because that lab and its troubleshooting card will be gone. Reword to "any lab that uses an SSH tunnel". Put the TS-31 key-permissions fix inline there (e.g. a `<details class="skill-details">`) so it still has a home. Then run `python3 build-setup-md.py` and commit `docs/setup.md`.
  4. Do NOT edit `docs/_template/` (decided, per `AGENTS.md`). Mention in the final summary that its slug comment ([`config.js`](docs/_template/js/config.js:32)) still lists `track-7`.
  5. Update [`AGENTS.md`](AGENTS.md): the current slug order, the stale `ADDITIONAL_SLUGS` sentence, and the "Exercise" naming.
  6. Run `python3 build-offline.py`; commit `offline/` and `offline.zip`.
- **Relevant Context:** `AGENTS.md` "Structure gotchas"; grep for `Lab [0-9]`, `track-7`, `Exercise`.
- **Status:** `[ ] pending`

### Sub-Task 10 — Final verification

- **Intent:** Confirm the whole guide is consistent.
- **Expected Outcomes:** All cards load locally via `http.server`, copy buttons work, autofill replaces tokens (`FLGHT4nn`, `30nn`, `<myIPaddress>`) in the six labs, offline build passes with no `fail()`, no secrets/IPs/key paths in the repo.
- **Todo List:**
  1. Serve `docs/` on `127.0.0.1`, open every card and step.
  2. Pick a library row in 0.3 and confirm tokens autofill inside each lab.
  3. Run `python3 build-offline.py` and `python3 build-setup-md.py` with no errors.
  4. Search for dead links to deleted labs and removed images.
- **Relevant Context:** Placeholder rules in `AGENTS.md`.
- **Status:** `[ ] pending`

---

## Decisions

1. **Mapping:** Accepted as the starting point (Lab 5 = `track-4`, `track-7` deleted last). It may change when each lab's `.md` is provided.
2. **Card colors:** Left as they are. They follow the track file, not the display order.
3. **Setup SSH key and Dev Port text:** Kept. Only the references to the deleted "Lab 4" are reworded (Sub-Task 9). TS-31 to TS-34 stay in the library.
4. **`docs/_template/`:** Not edited, per `AGENTS.md`.

## How to run each lab sub-task (Sub-Tasks 3–8)

Start a new chat per lab, attach that lab's `.md`, and point it at this plan and [`TROUBLESHOOTING-LIBRARY.md`](TROUBLESHOOTING-LIBRARY.md). Suggested opening prompt: "Read `lab-guide-rewrite-plan.md` and do Sub-Task N, using the attached lab `.md`." At the end of each sub-task: preview locally, run `python3 build-offline.py`, mark the sub-task `[x] done`, and add a note under it for anything the next lab needs to know (for example, a 5250 step moved from `track-7`).
