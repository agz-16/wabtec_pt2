# FLIGHT400 Lab Guide — Troubleshooting Library

Working note (not published; only `docs/` is served by GitHub Pages).

Purpose: one place that lists every troubleshooting / "if this goes wrong" item that exists in the current guide, what it troubleshoots, and where it lives today. When a new lab (see [`lab-guide-rewrite-plan.md`](lab-guide-rewrite-plan.md)) contains a step that matches an entry's **Applies to**, copy that entry's fix into the new lab as an inline `.info-box` / `.warn-box` (or a small `<details class="skill-details">`).

How to use an entry:
- **ID** is stable. Reference it in the plan / lab `.md` as `[TS-07]` so we can find it again.
- **Applies to** = the kind of step that should carry the fix.
- **Current source** = where the text lives today. These links go stale as old tracks are deleted, so the **Fix** text below is copied here in full and is the canonical copy once a track is removed.
- Keep literal placeholder tokens (`FLGHT4nn`, `30nn`, `<myIPaddress>`, `4nn`). They are autofilled only inside `pre`, `code`, `.step-title`, `.step-desc`, `.uc-desc`, `.info-box`, `.warn-box`, `.detail-intro`, `.data-table td`, `.step-screenshot-caption` (see [`AGENTS.md`](AGENTS.md)).
- Do not add links to where the private key is stored, and do not commit keys or IPs.

Contents: [A. Setup](#a-setup--accounts-modes-connection) · [B. Bob usage](#b-bob-usage-across-labs) · [C. Understand / `/init`](#c-init-and-understand) · [D. Modernization and change workflows](#d-modernization-and-change-workflows) · [E. Database](#e-database-mode) · [F. RPGUnit](#f-rpgunit) · [G. Running app errors (RPG0211)](#g-running-the-flight400-app--missing-compiled-programs) · [H. SSH tunnel and React](#h-ssh-key-tunnel-and-react-app-from-old-lab-4) · [I. Guide-only entries](#i-guide-only-entries-added-with-the-troubleshooting-accordions)

---

## Where each entry lives on the published guide

The guide now shows each troubleshooting item twice: as an inline note at the step (tagged with its `TS-nn`) and in a **Troubleshooting** accordion at the end of each lab (the Setup accordion is **0.6**). The `docs/tracks/` files are the live copy; the **Fix** text below stays the reference copy. Line numbers in the older "Current source" links below are out of date.

| Lab / section | File | Inline notes and accordion entries |
|---|---|---|
| Setup (0.6) | `docs/tracks/setup.html` | TS-01 to TS-10, TS-31 |
| Lab 1 | `docs/tracks/track-5.html` | TS-11, TS-39, TS-40, TS-41, TS-42 |
| Lab 2 | `docs/tracks/track-1.html` | TS-10, TS-11, TS-42 |
| Lab 3 | `docs/tracks/track-2.html` | TS-07, TS-10, TS-42 |
| Lab 4 | `docs/tracks/track-3.html` | TS-08, TS-10, TS-14, TS-42, TS-44 |
| Lab 5 | `docs/tracks/track-4.html` | TS-10, TS-11, TS-16, TS-17, TS-21, TS-36, TS-37, TS-38, TS-43, TS-46 |
| Lab 6 | `docs/tracks/track-6.html` | TS-11, TS-18, TS-24, TS-25, TS-26, TS-45 |

Not on the published guide (no lab uses them): TS-12, TS-13, TS-15, TS-19, TS-20, TS-22, TS-23, TS-27 to TS-30, TS-32 to TS-35.

When you change a fix, update the inline note, the accordion entry in the same track file, and the text below. The `TS-nn` accordion text lives in each track file; there is no shared include.

## A. Setup — accounts, modes, connection

### TS-01 — No Bob invitation email
- **Troubleshoots:** attendee never received the "You've been invited to join your team" email.
- **Applies to:** the first step of any lab that tells people to install/sign in to Bob.
- **Current source:** [`docs/tracks/setup.html`](docs/tracks/setup.html:37)
- **Fix:** Contact your manager or IBM representative.

### TS-02 — Wrong Bob team / team dropdown
- **Troubleshoots:** attendee is in the wrong team, so the lab entitlements don't appear.
- **Applies to:** sign-in steps; any "mode is missing" symptom (see TS-04, TS-05).
- **Current source:** [`docs/tracks/setup.html`](docs/tracks/setup.html:70)
- **Fix:** If you belong to multiple teams a team dropdown appears. Make sure it shows a team with **Bobathon** in the name. If you belong to only one team the dropdown may not be visible, which is expected.

### TS-03 — Premium Package for i add-on not visible
- **Troubleshoots:** the IBM Bob Premium Package for i add-on does not appear in Extensions/Settings.
- **Applies to:** extension install steps.
- **Current source:** [`docs/tracks/setup.html`](docs/tracks/setup.html:141)
- **Fix:** Contact your manager or IBM representative. It likely means you do not have access to the environment. Also make sure you are in the right team (TS-02).

### TS-04 — IBM i Developer / IBM i Database modes missing
- **Troubleshoots:** the IBM i modes do not show in the Bob mode list.
- **Applies to:** any step that says "switch to IBM i Developer / IBM i Database mode".
- **Current source:** [`docs/tracks/setup.html`](docs/tracks/setup.html:152) and [`docs/tracks/track-1.html`](docs/tracks/track-1.html:124)
- **Fix (two layers):**
  1. Click **Agent** or the **+** button on the left of the chat panel; the IBM i modes should be listed there.
  2. If they still do not appear, the IBM Bob account has likely not been linked to the Premium Package for i entitlements. Reach out to your manager or IBM representative.

### TS-05 — Status banner shows a warning (setup autofill)
- **Troubleshoots:** the floating banner at bottom-right shows `⚠` instead of `✅ Student n · FLGHT4nn :30nn`, so prompts are not autofilled.
- **Applies to:** the "choose library / paste IP" step, and any lab step that depends on autofilled prompts (the copy-button toast also warns about this).
- **Current source:** [`docs/tracks/setup.html`](docs/tracks/setup.html:287) (`<details>` "Need help debugging the status banner?")
- **Fix:**
  - `⚠ Set your IP address and library (step 0.3)` — neither IP nor library is set.
  - `⚠ Set your library (step 0.3)` — IP is saved, but you have not clicked **Select** on your library row.
  - `Student n · FLGHT4nn :30nn · ⚠ Set your IP address (step 0.3)` — library selected, IP missing.
  - `✅ Student n · FLGHT4nn :30nn` — all set.

### TS-06 — Selected the wrong library / reassigned
- **Troubleshoots:** attendee clicked the wrong library row or the instructor reassigned them.
- **Applies to:** library selection step.
- **Current source:** [`docs/tracks/setup.html`](docs/tracks/setup.html:297)
- **Fix:** Click **Switch Library** to the right of `✅ Active Library: FLGHT4nn (Student #nn) | Dev Port: 30nn`. All rows expand with the current one highlighted. Click **Select** on the new number and confirm.

### TS-07 — IBM i connection times out / drops on first attempt
- **Troubleshoots:** Bob/Code for IBM i connection fails when many attendees connect at once.
- **Applies to:** the "Connect Bob to IBM i" step in any lab.
- **Current source:** [`docs/tracks/setup.html`](docs/tracks/setup.html:358)
- **Fix:** Wait 15–30 seconds and click **Connect** again. The server queues incoming connections when many participants authenticate at the same time.

### TS-08 — Library typed as FLIGHT instead of FLGHT
- **Troubleshoots:** library not found when adding to the library list.
- **Applies to:** any step where the attendee types a library name manually.
- **Current source:** [`docs/tracks/setup.html`](docs/tracks/setup.html:365)
- **Fix:** No "I": it is `FLGHT4nn`, not `FLIGHT4nn`. (The `FLIGHT4nn` token exists for display text only; commands and library names use `FLGHT4nn`.)

### TS-09 — Object Browser filter shows nothing (`*` vs `*ALL`)
- **Troubleshoots:** Object Browser filter returns no objects.
- **Applies to:** any step that creates an Object Browser filter or browses members.
- **Current source:** [`docs/tracks/setup.html`](docs/tracks/setup.html:387)
- **Fix:** Use `*ALL`, not `*`. The wildcard `*` does not work for filtering object types in the Object Browser; type `*ALL` exactly.

### TS-10 — Chat scope is not Library List
- **Troubleshoots:** Bob works on local laptop files instead of the IBM i source (scope/workspace mismatch).
- **Applies to:** every lab step that starts "New Task in Library List" or says "scope set to Library List (QSYS)".
- **Current source:** [`docs/tracks/setup.html`](docs/tracks/setup.html:400) and [`docs/tracks/track-2.html`](docs/tracks/track-2.html:98)
- **Fix:** Click **+** above the Bob chat. Confirm your library is listed under **New Task in Library List** and select that option. Verify the chat scope shows Library List. Bob can work on laptop files and IBM i, and all labs target IBM i.

---

## B. Bob usage across labs

### TS-11 — Bob pauses and waits
- **Troubleshoots:** Bob appears stalled during a long process.
- **Applies to:** any multi-step Bob task (`/init`, workflows, builds).
- **Current source:** [`docs/tracks/track-1.html`](docs/tracks/track-1.html:139)
- **Fix:** Bob may pause for approval. Click **Approve** each time to continue.

### TS-12 — Bob keeps running without finishing
- **Troubleshoots:** a Bob task never completes (seen with starting a Vite server).
- **Applies to:** any step where Bob launches a long-running process.
- **Current source:** [`docs/tracks/track-7.html`](docs/tracks/track-7.html:802) (T1)
- **Fix:** See TS-30 (T1): do not recreate the work, stop only the stuck task, then check state from a PASE terminal.

### TS-13 — Job log is empty for the top CPU job
- **Troubleshoots:** "inspect the top job" returns no log entries.
- **Applies to:** system-investigation prompts on live jobs.
- **Current source:** [`docs/tracks/track-5.html`](docs/tracks/track-5.html:64) (built into the prompt text)
- **Fix:** If the job is a PASE process with an empty log, have Bob inspect IFS job information (executable, working directory, open application/log files) instead, distinguish facts from inferences, and give at most two recommendations.

### TS-14 — 5250 emulator doesn't work
- **Troubleshoots:** the in-Bob 5250 terminal fails to open or sign on.
- **Applies to:** any optional "see the green screen" step.
- **Current source:** [`docs/tracks/track-7.html`](docs/tracks/track-7.html:36)
- **Fix:** Not blocking. Keep going; the rest of the lab does not need it. Exit a 5250 session with **F3** before continuing ([`track-7.html`](docs/tracks/track-7.html:103), [`track-3.html`](docs/tracks/track-3.html:124)).

---

## C. `/init` and Understand

### TS-15 — `/init` stops asking for a library
- **Troubleshoots:** `/init` prompts for a library and stops.
- **Applies to:** any step that runs `/init`.
- **Current source:** [`docs/tracks/track-1.html`](docs/tracks/track-1.html:106)
- **Fix:** Set your current library first. IBM-supplied system libraries (`QGPL`, `QTEMP`) cannot be used.

### TS-16 — Understand install fails
- **Troubleshoots:** installing the Understand component fails.
- **Applies to:** the "Verify Understand component" step.
- **Current source:** [`docs/tracks/track-1.html`](docs/tracks/track-1.html:189)
- **Fix:** If you cannot install, enter `UNDERLIB` inside the **Change Install Library** option.

### TS-17 — "Add application" option not visible in Understand
- **Troubleshoots:** cannot find where to add the application.
- **Applies to:** the "Add and scan your application" step.
- **Current source:** [`docs/tracks/track-1.html`](docs/tracks/track-1.html:209)
- **Fix:** Click the **Applications** tab, then **Add application** from there. If an application named `FLGHT4nn` already exists and shows **SCANNED**, skip the add/scan ([`track-1.html`](docs/tracks/track-1.html:222)).

---

## D. Modernization and change workflows

### TS-18 — RPG Modernization workflow does not launch automatically
- **Troubleshoots:** Bob does not offer the workflow after asking to modernize.
- **Applies to:** any step that expects a Bob workflow to start (modernization, index advisor). Not used by Lab 6.
- **Current source:** [`docs/tracks/track-2.html`](docs/tracks/track-2.html:98)
- **Fix:** Click the **workflow icon** at the top of the Bob panel and select the workflow (e.g. **RPG Modernization (Fixed to Free Format)**). Make sure scope is **Library List (QSYS)** (TS-10).

### TS-19 — Compile fails because of O-spec column misalignment
- **Troubleshoots:** OPM RPG compile fails after Bob edits output specs (e.g. end position 238 instead of 236).
- **Applies to:** any step where Bob edits fixed-format RPG (field expansion, owner-number expansion).
- **Current source:** [`docs/tracks/track-3.html`](docs/tracks/track-3.html:245)
- **Fix:** OPM RPG O-spec end positions are column-sensitive. Verify the new field's end position lines up in the same columns as the neighbouring field before approving (example: `FHRS` vs `FMILES` `233`).

### TS-20 — A build/compile step fails mid-sequence
- **Troubleshoots:** one of several ordered compiles fails.
- **Applies to:** any ordered build (DDS → rebuild file → compile display file → compile program).
- **Current source:** [`docs/tracks/track-3.html`](docs/tracks/track-3.html:264)
- **Fix:** Tell Bob to stop at the first failure, report the compile error briefly, and wait for direction. Do not touch unrelated programs.

### TS-21 — Other programs are also affected by a change
- **Troubleshoots:** impact analysis finds more programs (e.g. `FRS003`, `FRS413`, `BFLGHT`) than the demo changes.
- **Applies to:** impact-analysis steps (use cases 4 and 5).
- **Current source:** [`docs/tracks/track-3.html`](docs/tracks/track-3.html:271)
- **Fix:** Record them as follow-up work. Do not update or compile them in the lab.

---

## E. Database mode

### TS-22 — Index Advisor recommends indexes across several schemas
- **Troubleshoots:** Bob suggests indexes in other attendees' `FLGHT4nn` schemas.
- **Applies to:** any step that lets Bob create indexes or other database objects.
- **Current source:** [`docs/tracks/track-4.html`](docs/tracks/track-4.html:164)
- **Fix:** Only create objects in your assigned schema. Ask Bob: *"Apply the highest-priority index only for FLGHT4nn"*.

### TS-23 — Performance explanation differs from the guide
- **Troubleshoots:** Bob's optimizer/statistics output doesn't match the screenshot or text.
- **Applies to:** performance-analysis steps.
- **Current source:** [`docs/tracks/track-4.html`](docs/tracks/track-4.html:130)
- **Fix:** That step is informational and varies with the optimizer and statistics in the environment.

---

## F. RPGUnit

### TS-24 — IBM i Testing extension not installed
- **Troubleshoots:** RPGUnit steps fail because the extension is missing.
- **Applies to:** RPGUnit prerequisite step (use case 6).
- **Current source:** [`docs/tracks/track-6.html`](docs/tracks/track-6.html:54)
- **Fix:** Open Extensions (`Cmd+Shift+X` / `Ctrl+Shift+X`), search **IBM i Testing**, confirm **Installed** (it ships with the Premium Package for i), otherwise click **Install**.

### TS-25 — Bob offers to re-run the Test Plan Creation workflow
- **Troubleshoots:** Bob prompts to start the plan workflow again during implementation.
- **Applies to:** RPGUnit plan → implementation hand-off.
- **Current source:** [`docs/tracks/track-6.html`](docs/tracks/track-6.html:244)
- **Fix:** Select **No thanks**.

### TS-26 — Generated tests fail
- **Troubleshoots:** RPGUnit suite shows failing tests.
- **Applies to:** RPGUnit run/validate step.
- **Current source:** [`docs/tracks/track-6.html`](docs/tracks/track-6.html:335)
- **Fix:** Ask Bob to explain the failure and help fix it.

---

## G. Running the FLIGHT400 app — missing compiled programs

Source: [`FLIGHT400-LAB-SITE-KNOWLEDGE.md`](FLIGHT400-LAB-SITE-KNOWLEDGE.md:2271) (Appendix A, section 2). **Not currently in any `docs/tracks` file.** The new Lab 3 (`FRS021` compile failure and key mismatch) does not use TS-27 to TS-29, so they are not used by any lab.

### TS-27 — `RPG0211 Cannot resolve to object FRSnnn`
- **Troubleshoots:** pressing a prompt key or confirming an order fails with `RPG0211 — Cannot resolve to object FRS402. Type and Subtype X'0201' Authority X'0000'.`
- **Applies to:** use case 3 (symptom-to-cause tracing), and any lab step that runs the 5250 app.
- **Meaning:** `X'0201'` is `*PGM`; the called program object does not exist in the library. The source exists but was never compiled.
- **Fix:**
  1. Copy the full error from the 5250 session.
  2. Ask Bob: *"I'm getting `RPG0211 Cannot resolve to object FRS402` when running the Flight Reservation app. What is missing and how do I fix it?"*
  3. Bob finds the source in `FLGHT400/QRPGSRC` and compiles it with `CRTRPGPGM`.
  4. Trace the object name in the RPG0211 message, not the caller. Callers such as `FRS001`/`FRS009` look broken only because they call a missing sub-program.

### TS-28 — Program inventory check
- **Troubleshoots:** which `FRS*` programs are missing from a library.
- **Applies to:** companion to TS-27.
- **Fix:** Ask Bob to run:
  ```sql
  SELECT OBJNAME, OBJTEXT
  FROM TABLE(QSYS2.OBJECT_STATISTICS('FLGHT400','*PGM','FRS*'))
  ORDER BY OBJNAME
  ```
  Expected: 27 programs (list in [`FLIGHT400-LAB-SITE-KNOWLEDGE.md`](FLIGHT400-LAB-SITE-KNOWLEDGE.md:2335)). If one is missing: *"FRS003 is missing from FLGHT400. Please compile it from FLGHT400/QRPGSRC."*

### TS-29 — Which source members NOT to compile
- **Troubleshoots:** compiling an alternate/variant member over the active program.
- **Applies to:** companion to TS-27.
- **Fix:** Skip `FRS001X`, `FRS001U2`, `FRS401B`, `FRS402B`, `FRS404B`, `FRS411`. They are kept for history; do not compile them over active programs.

Known historically missing programs (for reference): `FRS401`, `FRS402`, `FRS408` (found via F4/F6/F7 prompts on Create Order); `FRS003`, `FRS004`, `FRS021`, `FRS024` (found via menu options 2/3/4 and Maintenance).

---

## H. SSH key, tunnel and React app (from old Lab 4)

Only needed if a new lab still opens a port-forward to an IBM i web app or uses the SSH key. **If the React lab (`track-7`) is removed, keep these entries here** so they are not lost. Source: [`docs/tracks/track-7.html`](docs/tracks/track-7.html:843) "Lab 4 Troubleshooting". These are mostly Windows; T1, T4, T5 apply to all systems.

### TS-30 — (T1) Bob looks stuck starting Vite
- **Troubleshoots:** Bob never finishes starting a dev server.
- **Fix:** Do not recreate the project. Stop only the stuck Bob task. Open an **IBM i PASE** terminal in Bob (Terminals → **PASE**) and check the server on your port:
  ```
  ps -ef | grep '[v]ite'
  curl -I http://127.0.0.1:30nn
  ```
  `HTTP 200` means the server responds, not that the React page renders. Continue with the tunnel step.

### TS-31 — (T2) SSH says `UNPROTECTED PRIVATE KEY FILE`
- **Troubleshoots:** SSH refuses `primary_key.pem` because other users can read it.
- **Applies to:** any step that uses `ssh -i primary_key.pem`; also referenced from the "save your private key" step ([`setup.html`](docs/tracks/setup.html:326)). The setup note says nothing needs changing until this error appears.
- **Fix:** From the folder holding the key.
  - macOS / Linux:
    ```
    cd ~/Downloads
    chmod 600 primary_key.pem
    ```
  - Windows PowerShell — inspect, then restrict to your own account (run as Administrator if it fails), then re-run `icacls primary_key.pem` to confirm and retry SSH:
    ```
    cd $HOME\Downloads
    icacls primary_key.pem
    icacls primary_key.pem /inheritance:r /grant:r "$($env:USERNAME):R"
    ```
  - Only if `icacls` still lists an unusual `BUILTIN\BUILTIN` entry (SID `S-1-5-32`), remove just that entry: `icacls primary_key.pem /remove:g "*S-1-5-32"`. Do not remove other entries; ask IT if unsure.

### TS-32 — (T3) Tunnel will not start / browser says "connection refused"
- **Troubleshoots:** SSH port-forward fails or drops.
- **Fix:** Check, in order:
  - The command runs in PowerShell/Terminal on the **laptop**, not Bob's PASE terminal.
  - The key file exists (Windows `Test-Path primary_key.pem`; macOS/Linux `ls primary_key.pem`).
  - On first connection SSH asks to confirm the host fingerprint; ask the instructor before typing `yes`.
  - The terminal window stays open; a plain prompt means the tunnel stopped, so re-run.
  - To fail loudly: `ssh -o ExitOnForwardFailure=yes -N -L 30nn:127.0.0.1:30nn -o ServerAliveInterval=15 -i primary_key.pem ITZUSER@<myIPaddress>`
  - Windows port test in a second window: `Test-NetConnection 127.0.0.1 -Port 30nn` (`TcpTestSucceeded : True` = up).
  - Local port already used: forward to another local port, e.g. `-L 8080:127.0.0.1:30nn`, then browse `http://127.0.0.1:8080`.

### TS-33 — (T4) Browser page is blank
- **Troubleshoots:** React page renders blank.
- **Fix:** In Chrome press **F12** → **Console**, then **Ctrl+Shift+R**. Fix the specific red error; do not regenerate the project. Common causes in `src/CreateOrder.jsx`: `Airplane` from `@carbon/icons-react` → use `Plane`; `Divider` from `@carbon/react` does not exist → use `<hr className="cds--divider" />`. Ask Bob to check named imports against `node_modules` and fix only the project in `$HOME/flight4nn-frontend-apps/` without starting another Vite server. IBM Plex font `404` console messages are harmless.

### TS-34 — (T5) Final check
- Click through dropdowns/buttons. The page uses sample data only, so it does not verify real IBM i data or end-to-end ordering.

### TS-35 — Vite / Carbon / PASE build errors (embedded in the helper skill text)
Inside the long skill text in [`docs/tracks/track-7.html`](docs/tracks/track-7.html:696) ("Troubleshooting quick-reference" table). Only relevant if the helper skill survives into a new lab. Symptom → fix:

| Symptom | Fix |
|---|---|
| `Error: Unsupported platform: os400 ppc64 BE` | Re-run `node patch-esbuild.cjs` |
| `Cannot find module 'esbuild-wasm/bin/esbuild'` | `npm install --ignore-scripts esbuild-wasm@0.18.20`, then re-patch |
| `"<Icon>" is not exported by ...@carbon/icons-react` | Find the correct export name |
| `Divider` is not exported by `@carbon/react` | Replace with `<hr className="cds--divider" />` |
| SCSS `@use` error for `@carbon/*` | Add `loadPaths: [path.resolve(__dirname, 'node_modules')]` |
| Carbon renders white despite `$g100` | Theme `@use` before components `@use`, and wrap in `<Theme theme="g100">` |
| `[mixed-decls]` obsolete warning | Remove `'mixed-decls'` from `silenceDeprecations` |
| `[legacy-js-api]` floods output | Add `'legacy-js-api'` to `silenceDeprecations` |
| Dev server unreachable from browser | Set `server: { host: '0.0.0.0' }` in vite config (note: conflicts with the repo's 127.0.0.1 binding rule; revisit if this lab survives) |
| `npm install` hangs | Always pass `--ignore-scripts` |
| `nohup npm run dev` tool call canceled | Use the `start-dev.sh` pattern |
| `node: No such file or directory` | PATH is not inherited in PASE; export `PATH=/QOpenSys/pkgs/bin:/QOpenSys/usr/bin:/usr/bin:/bin` at the top of every wrapper script |

---

## I. Guide-only entries added with the troubleshooting accordions

These came from the published tracks, not the old library.

### TS-36 — Understand icon is not in the Activity Bar
- **Applies to:** Lab 5, step 5.1.
- **Fix:** Open the command palette (**Cmd+Shift+P** / **Ctrl+Shift+P**), type **get started with understand**, and select **IBM Bob Premium Package for i: Get Started with Understand**.

### TS-37 — Bob asks what the report should contain or shows a menu
- **Applies to:** Lab 5, step 5.3.
- **Fix:** Choose **A different task, which I will describe next** and paste the prompt again. Always send the task in the same message as the file path.

### TS-38 — A search fails with a connection error
- **Applies to:** Lab 5, step 5.3.
- **Fix:** Ask Bob to search one source file at a time. This is usually server load, not a failed analysis.

### TS-39 — Bob does not seem to see the PDF
- **Applies to:** Lab 1, step 1.2.
- **Fix:** Re-attach the PDF, confirm it shows as attached in the chat input, and resend the prompt.

### TS-40 — The PDF opens in the browser instead of saving
- **Applies to:** Lab 1, step 1.1.
- **Fix:** Use the **Download** button or right-click and save. Attach the saved file. If you missed the link, ask the instructor.

### TS-41 — Page or rule numbers differ from the PDF
- **Applies to:** Lab 1, step 1.4.
- **Fix:** Use the page number shown in your PDF viewer. If a rule number does not match, ask Bob to correct the citation.

### TS-42 — Bob's output does not match the guide word for word
- **Applies to:** Labs 1 to 4 (all prompt-driven labs).
- **Fix:** Wording, order and detail will differ. Check the output covers the points the guide lists. If something is missing, ask a follow-up in the same chat.

### TS-43 — Understand results look out of date or the scan is missing
- **Applies to:** Lab 5, step 5.1.
- **Fix:** Understand shows the library as of the last scan. Rescan after any change. If no application for `FLGHT4nn` shows **SCANNED**, scan it. Never use another library's scan.

### TS-44 — Sign-on fails because the password was mistyped
- **Applies to:** Lab 4, step 4.1 (5250 sign-on).
- **Fix:** The password is hidden as you type. Copy it from the instructor and paste it after pressing **Tab** (**Command+V** on Mac, **Ctrl+V** on Windows).

### TS-45 — RPGUnit environment validation fails
- **Applies to:** Lab 6, steps 6.1 and 6.3.
- **Fix:** Add `RPGUNIT` and `QDEVTOOLS` to the User Library List alongside `FLGHT4nn`. Confirm RPGUnit shows as installed under **Components** in the connection settings.

### TS-46 — The Lab 4 plan file is missing
- **Applies to:** Lab 5 (continues Lab 4).
- **Fix:** Use the same library and ideally the same chat. The plan is at `/home/ITZUSER/FLGHT4nn/plans/FLHRS-plan.md`. If it is missing, ask Bob to save the Lab 4 plan to that path.

---

## Quick lookup — which new use case likely needs which entries

These are suggestions based on the use-case descriptions; confirm when each lab's `.md` arrives.

| Use case | Likely entries |
|---|---|
| 1 Legacy knowledge ingestion | TS-04, TS-10, TS-11, TS-13 (pattern: prompt-driven) |
| 2 Process discovery / architecture docs | TS-10, TS-11, TS-15, TS-16, TS-17 |
| 3 Production support (FRS021 compile failure and key mismatch) | TS-10 (TS-27 to TS-29 are not used by this lab) |
| 4 Field expansion impact analysis | TS-10, TS-19, TS-20, TS-21 |
| 5 Owner-number expansion (blast radius) | TS-19, TS-21, TS-22 only if DB objects are touched |
| 6 RPGUnit / modernization | TS-24, TS-25, TS-26 |
| Setup (always) | TS-01 to TS-10, TS-31 |
