# Lab: Field Expansion — Plan and Assess Adding Total Flight Hours

**Time:** ~45 min  **Mode:** IBM i Developer mode  **Tools:** Bob planning, Understand, impact analysis

Use Bob's **IBM i Developer mode** to plan a new business field, *Total Flight Hours*, from the physical file all the way to the 5250 screen, then produce an impact analysis report that shows what else in the application the change would touch. **Nothing is implemented in this lab, and nothing in your library is modified.** You ask Bob to plan the change with you, review the plan once, and finish with a written impact analysis report, which is the final output of the lab.

The planned change adds the field **Total Flight Hours** end-to-end through the Flight Maintenance application. The field names are fixed:

| Layer | Field Name | Definition |
|---|---|---|
| Database (PF) | `FLHRS` | 4P 0 (packed, 4 digits, 0 decimals) |
| Logical / RPG | `FHRS` | RENAME(FLHRS) |
| Screen (DDS) | `SFLHRS` | 4/0, input/output, after Mileage |

> ⚠️ **This lab is planning and analysis only.** Bob does not edit source, compile, or change any object in your library. The only files Bob creates are two Markdown documents: the plan and the impact analysis report. The report is the deliverable.

> **Before you begin:** In the Bob chat panel, verify that you are in **IBM i Developer** mode, set scope to **Library List (QSYS)**, and confirm `FLGHT4nn` is on the library list. You stay in Developer mode for the whole lab.

> **Note on `nn`:** Throughout this lab, `nn` stands for your two-digit attendee number. For example, if your library is `FLGHT405`, then `FLGHT4nn` means `FLGHT405`, and `CALL FLGHT4nn/FRS021` means `CALL FLGHT405/FRS021`. Replace `FLGHT4nn` with your own library name in the commands you type yourself. The prompts you paste into Bob tell Bob to fill in your real library name, so you do not need to edit them, and the files it writes should contain your real library name, not `4nn`.

---

## Part 1 — Explore the Flight Maintenance Screen

Before changing anything, see what the screen looks like today and how its fields are named. In **IBM i Developer** mode, paste the following prompt into the Bob chat:

```text
In this prompt, FLGHT4nn is a placeholder for my own library, which is the FLGHT4xx library on my library list (FLGHT400 is the master copy and is never mine). Work out the real library name, and use it everywhere, including in every file path and file name and inside the files you write. Never write the literal text 4nn.

Preview the display file FRS021DF from FLGHT4nn/QDDSSRCD and list every field on the Flight Maintenance screen, noting the input/output type of each and the screen-field naming convention (e.g. SFLGHT, SMILES, SSEATS, SPRICE). Do not modify anything.
```

Bob should preview the screen and list fields such as Flight Number, From/To City, Departure/Arrival Time, Mileage, Seats Available, and Ticket Price — and identify the `S`-prefix naming pattern (`SFLGHT`, `SMILES`, `SSEATS`, `SPRICE`).

### See the screen live in Bob's 5250 terminal

Bob has a built-in 5250 terminal that uses your existing IBM i connection. There is nothing to install and no extra SSH command.

**1. Open the 5250 terminal.** Make sure Bob is still connected to your IBM i. In the bottom status bar, hover over your IBM i connection name and click **Terminals**. When you see the prompt **Select a terminal type** at the top of the window, choose **5250** (not PASE). You should see the IBM i **Sign On** screen.

![Hovering over the connection name in the status bar and clicking Terminals](img/hover-click-terminals.png)
*Hover over your connection name in the status bar, then click Terminals.*

![Select a terminal type prompt with PASE and 5250 options](img/choose5250.png)
*Choose 5250 (not PASE).*

![IBM i Sign On screen in the Bob 5250 terminal](img/5250login.png)
*Confirm you see the Sign On screen.*

**2. Sign on.** Type the same **username** you have been using for your IBM i connection. Press **Tab** to move to **Password**, then type the password your instructor provided, and press **Enter**. If you have not received a password, ask your instructor before continuing. You will land on the main menu.

![Sign On screen with the user name entered](img/5250user.png)
*Enter your username, then press Tab.*

> 💡 Your password is hidden as you type, so typos are easy to miss. We recommend copying the password your instructor provided and pasting it in once you press **Tab** after your username (**Command+V** on a Mac, **Ctrl+V** on Windows).

![IBM i Main Menu](img/menuscreen.png)
*After you press Enter you land on the main menu.*

**3. Add your library.** On the command line, type the command below and press **Enter**. You should see the message *Library FLGHT4nn added to library list.*

```text
ADDLIBLE FLGHT4nn
```

![ADDLIBLE command typed on the Main Menu command line](img/5250-com1.png)
*Enter the command.*

![Message: Library FLGHT4nn added to library list](img/flghtadded.png)
*Confirm the library was added.*

**4. Launch the program.** On the command line, type the command below and press **Enter** to launch the Flight Maintenance program directly from your own library. Do not use the application's menu for this lab; run the command so the screen you see comes from `FLGHT4nn`, not the master `FLGHT400` copy.

```text
CALL FLGHT4nn/FRS021
```

![CALL FLGHT4nn/FRS021 typed on the Main Menu command line](img/entercom2.png)
*Enter the command.*

![Flight Maintenance System - Flight Schedule screen](img/flightmatscreen.png)
*Flight Maintenance screen before adding the new field.*

> ⚠️ Exit the 5250 screen with **F3** before continuing.

---

## Part 2 — Plan the Change

**Stay in IBM i Developer mode.** Nothing is implemented in this part. Here you ask Bob to plan the change *with* you first — reasoning through a step-by-step plan *without* changing any source or compiling anything, and saving the plan as a Markdown file. This single prompt carries the full spec.

| Attribute | Value |
|---|---|
| Business meaning | Total Flight Hours |
| Database field | `FLHRS` — 4P 0 |
| Logical / RPG field | `FHRS RENAME(FLHRS)` |
| Screen field | `SFLHRS` — 4/0, input/output |
| Screen placement | Immediately after Mileage |
| Valid range | 0–9999 |

Paste the following prompt into the Bob chat:

```text
In this prompt, FLGHT4nn is a placeholder for my own library, which is the FLGHT4xx library on my library list (FLGHT400 is the master copy and is never mine). Work out the real library name, and use it everywhere, including in every file path and file name and inside the files you write. Never write the literal text 4nn.

Let's plan this change together first. We are NOT implementing anything: do not write, edit, save, or compile any source code or objects, and do not change anything in any library. The only file you may create is the plan itself. Produce a step-by-step plan, for a later implementation by someone else, to add "Total Flight Hours" to the Flight Maintenance application in FLGHT4nn.

Spec: database field FLHRS (4P 0); expose to RPG as FHRS RENAME(FLHRS); screen field SFLHRS (4 digits, 0 decimals, input/output) placed immediately after Mileage with the visible label "Flight Hours".

Base the plan on how the existing Mileage field flows today: FLIGHTS.MILEAGE → FLIGHTSZ.MILES → FRS021 → FRS021DF.SMILES. Mirror that exact path for the new field.

The plan must cover and bake in these constraints:
- FLGHT4nn/QDDSSRCF(FLIGHTS): add FLHRS 4P 0 with a COLHDG consistent with the existing PF DDS.
- FLGHT4nn/QDDSSRCF(FLIGHTSZ): add FHRS RENAME(FLHRS).
- FLGHT4nn/QDDSSRCD(FRS021DF): add input/output field SFLHRS with visible label "Flight Hours", CHECK(RZ) to match nearby numeric fields, no COLHDG, no overlap with existing fields/message/function-key areas.
- FLGHT4nn/QRPGSRC(FRS021): increase the FLIGHTSZ record length from 233 to 236 for the 3-byte packed field; add FHRS to the input spec at positions 234-236 — note FHRS is packed (4P 0, 3 bytes), so use the P data-type in column 43 of the I-spec, unlike the neighboring FMILES which is binary (B); after every successful CHAIN that loads an existing flight, explicitly move FHRS to SFLHRS; move SFLHRS to FHRS on add/update; include FHRS in the ADDFLT and UPDFLT output specs — mirror the exact column alignment of the neighboring FMILES O-spec entry so the end position stays right-justified; validate consistently with existing numeric screen fields.
- Build order at the end: CHGPF FLIGHTS, CRTLF FLIGHTSZ, CRTDSPF FRS021DF, CRTRPGPGM FRS021.

Only these four objects may change: FLIGHTS, FLIGHTSZ, FRS021DF, FRS021. Any other affected program is follow-up work only. Flag any other programs that use FLIGHTS or FLIGHTSZ as follow-up work only — do not include them in the plan's changes.

Do not ask me questions or wait for decisions. Where something is not specified, use these defaults and record each one in an "Assumptions" section of the plan:
- Target library: FLGHT4nn only. Never plan changes to FLGHT400 or any other library; if menus or screens call another copy, note that as a follow-up observation only.
- Loading the stored hours onto the screen: mirror how the neighboring Mileage field is loaded today. If the program needs a separate read to get the value, use a no-lock CHAIN, following the pattern already in the program.
- Missing or invalid hours: reuse an existing validation message already in the message file for the neighboring numeric fields. Do not add new message IDs.
- COLHDG: the text "TOTAL FLIGHT HOURS", in the same form as the other COLHDG entries in the physical file.
- Existing records: no backfill. They take the default value of 0 when the field is added, and 0 is a valid entry within the range 0-9999.
- Other programs that use FLIGHTS or FLIGHTSZ (for example FRS003 or BFLGHT): list each as follow-up work, to be recompiled or reviewed in the same change window. Do not ask whether they are still in use; mark that as "to be confirmed" in the Assumptions section.

Write the plan as a Markdown file to /home/ITZUSER/FLGHT4nn/plans/FLHRS-plan.md. Create the directory if it does not exist, and use a shell command if the edit tools cannot write to the IFS path. Then show me the plan in the chat.
```

Bob should write a numbered plan to `/home/ITZUSER/FLGHT4nn/plans/FLHRS-plan.md`, show it in the chat, and map the existing Mileage path to the new field:

| Existing Mileage path | New Total Flight Hours path |
|---|---|
| `FLIGHTS.MILEAGE` | `FLIGHTS.FLHRS` |
| `FLIGHTSZ.MILES` | `FLIGHTSZ.FHRS` |
| `FRS021.FMILES` | `FRS021.FHRS` |
| `FRS021DF.SMILES` | `FRS021DF.SFLHRS` |

> ✅ **This is the checkpoint that matters.** Before approving, confirm the plan touches only the four objects (`FLIGHTS`, `FLIGHTSZ`, `FRS021DF`, `FRS021`), uses `FLHRS`/`FHRS`/`SFLHRS` correctly, includes the 233→236 record-length bump and the post-CHAIN `FHRS→SFLHRS` move, lists any other program as follow-up only, and records the defaults you gave it in an **Assumptions** section instead of asking you to choose. When it's right, accept it as the basis for the report (*"I accept this plan as the basis for the impact analysis. Do not implement it."*). This is not approval to make the change. Open `FLHRS-plan.md` to review the saved copy. The plan also stays in the chat, which Bob keeps in context for the next part.

---

## Part 3 — Produce the Impact Analysis Report

The plan names the four objects that will change. Before anyone changes them, you need to know what *else* depends on them. This report is the final output of the lab; the change itself is left for a later implementation. In this part Bob finds every program, file, and screen that references the objects in the plan, assigns each a verdict, and writes the findings to a report with the evidence for each one. Bob only reads and searches; it does not modify or compile anything.

### Step 1: Scan your library in Understand

Bob uses the **Understand** component to see which objects depend on each other. Understand reads a *scan* of your library, so the scan must be of `FLGHT4nn` itself. A scan of a different library, such as the master copy, gives results for the wrong objects.

1. Open the **Understand Dashboard**. In Bob, look at the **Activity Bar**, the vertical strip of icons at the far left edge of the window, and click the **Understand** icon. If you do not see the icon, open the command palette with `Cmd+Shift+P` (Mac) or `Ctrl+Shift+P` (Windows), type **get started with understand**, and select **IBM Bob Premium Package for i: Get Started with Understand**. The dashboard opens in the main editor area.

   ![Understand icon in the Bob Activity Bar](img/understand_icon.png)
   *Click the Understand icon in the Activity Bar.*

   ![Command palette showing the Get Started with Understand option](img/understand_command_palette.png)
   *Or type "get started with understand" in the command palette and select the IBM Bob Premium Package for i option.*

2. In the dashboard, click the **Applications** tab.
3. If an application named `FLGHT4nn` is already listed and shows **SCANNED**, go to Step 2. Otherwise, click **+ Add application**, set the application name to `FLGHT4nn`, select the library `FLGHT4nn`, click **+ Add**, and then click **Add application**.

   ![Click the Applications tab, then Add application, in the Understand Dashboard](img/add-application.png)
   *Click the Applications tab, then Add application, if you do not see it.*

4. Click **Scan** on your application card. The scan takes about 30–60 seconds. Wait until the status shows **SCANNED** and the last scan time is current.

   ![Scan button for the new application in Understand](img/scan.png)
   *Click Scan on your application card.*

> 💡 If you cannot install the Understand component, enter `UNDERLIB` in the **Change Install Library** option.
>
> 💡 Understand shows the library as it was at the last scan. If you change anything in `FLGHT4nn`, scan it again before you rely on the results.

### Step 2: Enable permissions for this task

In the Bob chat, click **Permissions** at the bottom of the panel and enable both **Documentation** and **Understand** for this task.

![Enable Documentation and Understand permissions in the Bob chat](img/enable-permissions.png)
*Enable Documentation and Understand in the Permissions menu.*

### Step 3: Run the impact analysis

Stay in **IBM i Developer** mode, in the same chat as Part 2 so Bob has the accepted plan in context, and paste:

```text
In this prompt, FLGHT4nn is a placeholder for my own library, which is the FLGHT4xx library on my library list (FLGHT400 is the master copy and is never mine). Work out the real library name, and use it everywhere, including in every file path and file name and inside the files you write. Never write the literal text 4nn.

Using the plan we just accepted (saved in /home/ITZUSER/FLGHT4nn/plans/FLHRS-plan.md), perform an impact analysis for adding FLHRS to FLIGHTS, FHRS to FLIGHTSZ, and SFLHRS to FRS021DF in FLGHT4nn. We are NOT implementing anything. This is read-only: do not modify, save, or compile anything in any library. The only file you may create is the report.

Before you start, check that an Understand application contains FLGHT4nn and shows SCANNED. If it does not, stop and tell me instead of using another library's scan.

1. Use the Understand dependency data for FLGHT4nn to find every object that depends on FLIGHTS, FLIGHTSZ, or FRS021DF. Then search the source in FLGHT4nn (QRPGSRC, QDDSSRCF, QDDSSRCD, QCLSRC and any other source file) for references that the scan cannot show. Search one source file at a time rather than all source files in one call. Include other logical files and views built over FLIGHTS, SQL that selects from them, and CL programs that call the affected programs.
2. For each compiled program, check which source file and member built it (QSYS2.OBJECT_STATISTICS), and list any program whose compiled object does not match the source you read.
3. For each affected object, record: object name, type, library, source member, how it references the file (externally described, program-described, SQL, CL), and which of these verdicts applies:
   - Must change: the plan already covers it (FLIGHTS, FLIGHTSZ, FRS021DF, FRS021).
   - Recompile only: no source change, but it must be recompiled because the file's record format level changes (level check).
   - Review: a source change may be needed, for example a program-described read of FLIGHTSZ that hardcodes the 233-byte record length, or an output that lists every column.
   - Unaffected: references the file but is not affected.
   Give the evidence for each verdict, and say whether it came from Understand dependency data for FLGHT4nn or from a source line in FLGHT4nn.
4. Call out data risks: how existing FLIGHTS records will be populated for the new FLHRS field, and any dependency on record length or field position.
5. Recommend a build and recompile order, and a test checklist for the screens and programs that are affected.

Write the report as Markdown to /home/ITZUSER/FLGHT4nn/docs/impact-analysis/FLHRS-impact-analysis.md with these sections: Summary, Change Scope, Affected Objects (table with columns Object | Type | Library | Verdict | Reason | Evidence), Counts per Verdict, Data Risks, Recommended Build Order, Test Checklist, Blind Spots (what an object scan cannot see, and any source/object mismatches), and Open Questions. Create the directory and file with a shell command if the edit tools cannot write to the IFS path. Do not ask me questions; if something is unclear, make a reasonable assumption and list it under Open Questions. Then show me the Summary and the Affected Objects table in the chat.
```

Bob may pause and ask for approval to read files or write the report. Click **Approve** each time to continue.

> 💡 If Bob asks what the report should contain, or shows you a menu of options, choose **A different task, which I will describe next** and paste the prompt again. Always send the task in the same message as the file path.
>
> 💡 If a search fails with a connection error, ask Bob to search one source file at a time. This is usually caused by server load and does not mean the analysis has failed.

### Step 4: Review the report

When Bob finishes, open the report from the IFS path above. A good report will:

- Confirm the four planned objects as **Must change**.
- List every other program that opens `FLIGHTS` or `FLIGHTSZ` as **Recompile only** or **Review** follow-up work. In the FLIGHT400 sample application, programs such as `FRS003`, `FRS413`, and `BFLGHT` are the kind of candidates to expect.
- Give the evidence for each verdict, and say whether it came from Understand or from source.
- Explain what happens to existing flight records when the new field is added.
- End with a build order (`CHGPF FLIGHTS`, `CRTLF FLIGHTSZ`, `CRTDSPF FRS021DF`, `CRTRPGPGM FRS021`, followed by the follow-up recompiles), a test checklist, and a **Blind Spots** section.

> 💡 If the report misses something you expect, ask Bob a follow-up in the same chat, for example: *"Which programs read FLIGHTSZ with a program-described record length? Show the file specs."* Then ask Bob to update the report.

### What the analysis cannot see

Use the report as a starting point and have someone who knows the application review it. Keep these limits in mind:

- Understand reads compiled objects, not source, so what it reports may differ from the source Bob reads. The source/object check in the prompt flags the programs where this happens.
- Understand does not see dynamic calls or dynamic SQL table references.
- Understand records objects and their relationships, not individual fields. To find who uses one field, Bob has to read source.
- Callers outside the IBM i, such as external feeds, are not visible to either method.
- What happens when a program-described file's hand-coded record length differs from the file is not covered by the documentation. Treat those programs as **Review** and test them.
- Scan data is kept in a private library. Restrict access to it, especially on a customer system, because it can expose information about objects other users have no direct authority to.

> ✅ **You've gone from a business request to a plan and a written impact analysis** — without changing a single line of source. Nothing was implemented. The report is your final output, ready to hand to the team that will implement and test the change.

---

## Wrap-Up

In this lab you explored the Flight Maintenance screen, planned a new business field — Total Flight Hours — across the physical file, logical file, RPG program, and 5250 display file, and then produced an impact analysis report that lists everything the change would touch. Nothing was implemented: no source was edited and no object was compiled. The impact analysis report is the final output of the lab, and it gives your team the scope, risk, build order, and test checklist before any code is changed.
