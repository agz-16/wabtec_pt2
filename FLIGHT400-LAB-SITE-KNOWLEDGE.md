# PREFACE

---

## Setup: Environment Setup

*Source file: `docs/tracks/setup.html`*

**Card summary on site:** Connect to your IBM i, install the required extensions, and confirm your assigned library number before starting the labs.

**Tags / modes shown on the card:** ~15 min · Required

Complete all steps below before starting any lab. Start by installing and logging in to Bob, then verify your extensions, find your library number, and finally connect to IBM i.

### 0.1 — Prerequisite Bob Setup

Check your inbox for the **"You've been invited to join your team"** email, then follow these steps to install Bob and sign in for the first time. If you did not receive an email, please reach out to your manager or IBM representative.

#### Step 1 — Create your IBM ID

Open the invitation email and click the link to create your IBM ID. This gives you an account to access IBM Bob.

#### Step 2 — Download & open Bob

Download Bob using the correct installer for your computer, then open it. If Bob asks whether to import settings from another editor, select your regular IDE or click **Skip for now**. If it asks about chat migration, click **Skip migration**.

#### Step 3 — Log in to Bob

In the Bob chat window, click **Log in to Bob**. When asked to allow Bob to sign in, click **Allow**. Bob will then ask if you want to open a link — click **Open**. This opens your browser to complete the sign-in.

#### Step 4 — Verify your account is active

Click the **gear icon** above the Bob chat window. If the chat window isn't open, click the Bob icon to the right of the center search bar to open it first.

[Screenshot: Bob settings panel showing the gear icon and General settings — caption: Open Bob settings with the gear icon above the chat window]

Under the **General** tab, confirm that coins are listed in your budget at **100% remaining** — this means your account is active and ready. You're all set even if you don't see a team name matching the screenshot below.

> 💡 **Team dropdown:** If you have used Bob before and belong to multiple teams, a team dropdown will appear — make sure it shows a team with **Bobathon** in the name. If you only belong to one team, the dropdown may not be visible at all, which is expected.

[Screenshot: Bob team selector showing Bobathon account option — caption: If a team dropdown appears, select the Bobathon team]

### 0.2 — Verify and Install Required Extensions

In this step, you will be installing two extensions required for the Bob for i Lab. The **IBM Bob Premium Package for i** is often pre-installed for your team, so verify it below. The **IBM i Development Pack** must be installed manually.

#### Step 1 — Open the Extensions view

Click the Extensions icon in the Activity Bar — the vertical strip of icons on the far left side of Bob — or press `Cmd+Shift+X` (macOS) or `Ctrl+Shift+X` (Windows/Linux) to open the Extensions panel.

[Screenshot: Extensions icon in the Bob Activity Bar — caption: Click the Extensions icon in the Activity Bar to open the Extensions panel]

#### Step 2 — Verify IBM Bob Premium Package for i

Search for **"IBM Bob Premium Package for i"**. If **IBM Bob Premium Package for i** (publisher: IBM) appears with an **Install** button on the right, click **Install** now. A prompt will ask whether you trust the publishers. Click **Trust Publishers & Install** to continue. If there is no **Install** button, you're all set — skip to step 3. This package includes Code for IBM i (source editing, object browser, IFS browser, Db2 for i, and more).

> 💡 **What is IBM Bob Premium Package for i?** IBM Bob is an AI coding assistant, a lot like having a smart helper sitting next to you while you code. By default, Bob only works on files on your PC. The Premium Package for i is the add-on that connects Bob directly to your IBM i. Bob can then read, explain, edit, and test your RPG, CL, and SQL right where it lives. You don’t export it, edit it, and copy it back. It also comes with the Code for IBM i tools you already know.

[Screenshot: Searching for IBM Bob Premium Package for i in the Extensions panel — caption: Search for "IBM Bob Premium Package for i" — an Install button on the right means it still needs to be installed]

[Screenshot: Trust publishers prompt with the Trust Publishers and Install button — caption: Click Trust Publishers & Install when prompted]

#### Step 3 — Install IBM i Development Pack

Now you are installing the second extension. Use the search bar again to find **"IBM i Development Pack"**. Click the blue **Install** button. Reload Bob if prompted.

> 💡 **What is the IBM i Development Pack?** The IBM i Development Pack adds all the IBM i tools to Bob in one install, so Bob can use them. That includes the connection to your system and the editing and database tools for RPG, CL, COBOL, and SQL. Think of it as the toolbox, and Bob is the AI helper that uses it.

#### Step 4 — Open Bob Settings

Next, in the bottom right corner of the screen, click **Open Bob Settings**.

[Screenshot: Bob Settings button in the bottom-right corner of the Bob IDE — caption: Click Bob Settings in the bottom-right corner of the Bob IDE]

#### Step 5 — Install Premium Package for i

Further down the panel, next to the **Add ons** setting, you should see "IBM Bob Premium Package for i" displayed. Click **Install**. This is a required activation within Settings to fully connect the Premium Package. After it's done downloading, Bob may ask you to restart. If so, accept and re-open the Bob app.

> ⚠️ If you do not see the add-on, please contact your manager or IBM representative. This means you likely do not have access to the environment. Also make sure you are in the right team.

[Screenshot: IBM Bob Premium Package for i shown next to the Add ons setting with an Install button — caption: Click Install next to IBM Bob Premium Package for i under Add ons]

#### Step 6 — Confirm it is activated in Bob

Finally, click the icon in the very top right corner (shown in the first screenshot below). This will open the Bob chat interface on the right-hand side. Using this interface is how you will interact with Bob. Then click **Agent** or the **+** sign, and you should see the **IBM i Developer** and **IBM i Database** modes listed as options. If they do not appear, your IBM Bob account likely has not been linked to your Premium Package for i entitlements yet. If you do not see both modes, reach out to your manager or IBM representative.

[Screenshot: Icon in the top-right corner of Bob to return to the chat — caption: Click the icon in the top-right corner to return to the Bob chat]

[Screenshot: IBM i Developer and IBM i Database modes in the mode selector — caption: IBM i Developer and IBM i Database appear in the mode list]

#### Step 7 — Understanding Bob Modes

> **Note:** This step is only to help you learn about Bob modes. Nothing on your end needs to be completed.

Bob comes with 3 modes, and the Premium Package for i adds 2 more. In total, you will have 5 modes that Bob can use.

A mode is like a job description for Bob. It tells Bob two things: how to act (its role and expertise), and what it is allowed to touch (its permissions). Switching modes is like giving the same assistant a different job.

**Bob comes with 3 default modes:**

**1) Agent Mode**

> **Role (the doer):** Turns an idea or plan into working code. Use it to write, change, or refactor code, implement features, and fix bugs. **Permissions:** Broadest. It can read, edit, and run commands.

**2) Plan Mode**

> **Role (the architect):** Analyzes requirements and designs the steps before any code is written. **Permissions:** It can read, but it can only edit Markdown and text files — **meaning it cannot edit any coding files**. It can write a plan, but it cannot change your code.

**3) Ask Mode**

> **Role (the explainer):** Answers questions and explains code without making changes. **Permissions:** Read only.

> 💡 **Tip:** Want to understand code? Use **Ask**. Want a plan first? Use **Plan**. Ready to build? Switch to **Agent**.

**IBM i specific modes:** The IBM Bob Premium Package for i adds two IBM i specialist modes. They already know IBM i terms and best practices, so you don't have to explain the platform to Bob. At the start of each task, Bob automatically receives your connection details, OS version, CCSID settings, and library lists.

**1) IBM i Developer Mode**

> **Role (the IBM i programmer):** Explains, generates, compiles, tests, and documents code on IBM i. It works with RPG (OPM and ILE), SQL on Db2 for i, CL, DDS, and COBOL. **Typical tasks:** Explain or document program logic, write or refactor source code, compile objects, generate and fix RPG unit tests, plan modernization, convert fixed-format RPG to free-format. **Permissions:** Read, edit, execute, MCP, todo, subtask, and skill.

**2) IBM i Database Mode**

> **Role (the Db2 for i specialist):** Generates, modernizes, tunes, and reviews SQL on Db2 for i. It checks for correctness, performance, security, and IBM i best practices. It also helps you understand complex database schemas and analyze query performance and indexes. **Permissions:** The same as IBM i Developer, except it does not include MCP.

> 💡 **Tip:** Use **IBM i Developer** for code work. Use **IBM i Database** for SQL and schema work.

### 0.3 — Choose Your Server, IP Address and Library Number

Now we will connect to the TechZone Application by choosing your server, IP address, and library number.

#### Step 1 — Locate your assigned IP address and library number

Your instructor will share the server IP address with you and display a spreadsheet assigning each participant a library number. Each participant has their own copy of the FLIGHT400 application in an isolated library named **FLGHT4nn** (e.g. FLGHT401, FLGHT402). Use only your assigned number throughout the lab so everyone can work independently without overwriting each other.

> 💡 **Spelling note:** The library name is `FLGHT4nn` — note there is **no "I"** in FLGHT. Your instructor may say "Flight 4-nn" verbally, but when typing always use `FLGHT4nn` (F‑L‑G‑H‑T).

#### Step 2 — Type in the IP address from your instructor

Type the IP address provided by your instructor into the box below. You only do this once — all connection settings and prompts across this guide will update to match.

#### Step 3 — Select your assigned library number

Find your assigned Student # in the table below and click the **Select** button. A quick confirmation pop-up will appear to verify your choice. Once confirmed, all commands, library names, dev ports, and prompts throughout the guide will automatically update to match your number.

| Student # | Library | Dev Port | React App URL |
|---|---|---|---|
| 1 | `FLGHT401` | 3001 | `http://localhost:3001` |
| 2 | `FLGHT402` | 3002 | `http://localhost:3002` |
| 3 | `FLGHT403` | 3003 | `http://localhost:3003` |
| 4 | `FLGHT404` | 3004 | `http://localhost:3004` |
| 5 | `FLGHT405` | 3005 | `http://localhost:3005` |
| 6 | `FLGHT406` | 3006 | `http://localhost:3006` |
| 7 | `FLGHT407` | 3007 | `http://localhost:3007` |
| 8 | `FLGHT408` | 3008 | `http://localhost:3008` |
| 9 | `FLGHT409` | 3009 | `http://localhost:3009` |
| 10 | `FLGHT410` | 3010 | `http://localhost:3010` |
| 11 | `FLGHT411` | 3011 | `http://localhost:3011` |
| 12 | `FLGHT412` | 3012 | `http://localhost:3012` |
| 13 | `FLGHT413` | 3013 | `http://localhost:3013` |
| 14 | `FLGHT414` | 3014 | `http://localhost:3014` |
| 15 | `FLGHT415` | 3015 | `http://localhost:3015` |
| 16 | `FLGHT416` | 3016 | `http://localhost:3016` |
| 17 | `FLGHT417` | 3017 | `http://localhost:3017` |
| 18 | `FLGHT418` | 3018 | `http://localhost:3018` |
| 19 | `FLGHT419` | 3019 | `http://localhost:3019` |
| 20 | `FLGHT420` | 3020 | `http://localhost:3020` |

> 💡 **Note:** The **Dev Port** (`30nn`) is only used later in **Lab 4** when launching the modernized web application.

#### Step 4 — Verify it is working

> ✅ **Verify your setup** When setup is complete, you should see a floating status banner in the bottom-right corner of this screen with a green check mark and no warning icon. For example: `✅ Student 8 · FLGHT408 :3008` Your numbers will match the library row you selected. If you see a warning icon or anything looks different, don't worry. See the **Debugging** step below, which explains the common errors and how to fix them.
>
> **[Expandable section: Need help debugging the status banner?]**
>
> - `⚠ Set your IP address and library (step 0.3)` — neither your IP nor library has been set up yet.
> - `⚠ Set your library (step 0.3)` — your IP is saved, but you haven't clicked **Select** on your library row.
> - `Student 1 · FLGHT401 :3001 · ⚠ Set your IP address (step 0.3)` — your library is selected, but your IP address is missing.
> - `✅ Student 1 · FLGHT401 :3001` — all set! The green check mark appears, warnings disappear, and your guide is ready.
>
> **[Expandable section: Want to switch or change your current library?]**
>
> This should only be done if you accidentally clicked the wrong library or if the instructor reassigned you to a different library number. To switch, click the **Switch Library** button located to the right of `✅ Active Library: FLGHT4nn (Student #nn) | Dev Port: 30nn`. This will expand all library rows while keeping your currently selected library highlighted. Simply click **Select** on your new library number and confirm the switch.

### 0.4 — Save and Prepare Your Private Key

In this step, we are linking the SSH key with the server to make a connection. Your instructor has sent you a zip file. Double-click it to open it. When it asks for a password, enter the password your instructor gives you. After you enter it, you will see a **.pem key file**. Save it somewhere you can find it, because you will use this private key to connect Bob to IBM i.

#### Step 1 — Extract the encrypted private key archive

Your instructor has provided a password-protected zip file containing your private key. Double-click the zip file, and you will be prompted to enter a password. Enter the password your instructor gives you. This should leave you with the `primary_key.pem` file, which is the private key you will use to connect to your IBM i server for today's lab.

> 💡 **Tip:** Keep `primary_key.pem` in a known folder on your computer (such as your **Downloads** folder) so you can easily browse to it when connecting.

> 💡 **Key permissions:** You don't need to change anything on the key file now. If you reach Lab 4 and SSH reports **UNPROTECTED PRIVATE KEY FILE**, follow the key-permissions fix (**T2**, mostly Windows) in the **Lab 4 Troubleshooting** section.

### 0.5 — Connect Bob IDE to IBM i

#### Step 1 — Add a new connection

Click the IBM i icon in the Activity Bar (indicated by the red arrow in the screenshot below), then click the blue **Connect to an IBM i** button. For the connection name, enter `FLGHT4nn`. Enter the host IP `<myIPaddress>` and the user profile `ITZUSER`. You don't need a password. You will use the private key instead. Click **Select File** to find the `primary_key.pem` private key you saved in step 0.4, then click **Connect**.

[Screenshot: IBM i icon in the Bob Activity Bar — caption: Click the IBM i icon in the Activity Bar]

[Screenshot: IBM i panel with the blue Connect to an IBM i button — caption: Click the blue Connect to an IBM i button]

[Screenshot: IBM i connection dialog in Bob IDE — caption: IBM i connection panel]

> 💡 **Connection tip:** If the connection times out or drops on your first attempt, wait 15–30 seconds and click connect again. When many participants authenticate at the same moment, the server queues incoming connections.

#### Step 2 — Add your assigned library to the User Library List

In the Code for IBM i extension (arrow in the picture below), navigate to the **User Library List** section and click the **+** icon. An input field will pop up at the top of the screen — type `FLGHT4nn` and press **Enter**. You'll then see your library added to the list. Remember: **no "I"** — it's `FLGHT`, not `FLIGHT`.

[Screenshot: User Library List section in the Code for IBM i extension — caption: Navigate to User Library List and click the + icon]

[Screenshot: Input field prompting for library name — caption: Type FLGHT4nn and press Enter to add your library]

#### Step 3 — Add your assigned library to the Object Browser

While still in the Code for IBM i extension, go to the **Object Browser** section and click the funnel icon or the **Create new filter** button.

[Screenshot: Object Browser section showing the funnel/Create new filter button — caption: Object Browser — click the funnel icon or Create new filter]

Name your filter (e.g. your assigned number). In **Libraries**, enter your assigned library `FLGHT4nn`. For **Object types**, change it to ***ALL** to see all object types: `*PGM` (RPG and CL programs), `*FILE` (display and database files), `*MENU` (application menus).

> ⚠️ **Use `*ALL`, not `*`** — the wildcard `*` does not work for filtering object types in the Object Browser. You must type `*ALL` exactly.

[Screenshot: Object Browser filter fields with Object types set to *ALL — caption: Enter FLGHT4nn as the library and choose your object types]

Scroll down and click **Save Settings**. Your named filter will now appear in the Object Browser, and you can navigate and expand the members inside your library.

#### Step 4 — Set the workspace to Library List

Throughout the labs you'll see references to setting the scope or workspace to **QSYS** or your **Library List**. This is because Bob can work on local files on your laptop *and* on the IBM i you just connected to — all the labs focus on the IBM i.

Click the **+** icon above the Bob chat window. When the options appear in the center of the screen, make sure your library is listed under **New Task in Library List** and select that option.

[Screenshot: Bob scope picker showing New Task in Library List option — caption: Select "New Task in Library List" — confirm your FLGHT4nn library is listed]

[Screenshot: Library List scope selected in the Bob chat — caption: Verify the chat scope shows Library List]

> 🎉 **Congratulations!** You have completed the environment setup and are now ready to move on to the labs!

---

## Overview: About the Labs

*Source file: `docs/tracks/overview.html`*

**Card summary on site:** There are four main labs below, each with a different purpose. Together they take you from understanding an application to modernizing it.

**Tags / modes shown on the card:** Read first

Here is what each main lab covers and why it matters. You will work through them in order, and each one builds on the one before it.

*[Video — Lab Overview Video: video/lab_overview.mp4]*

### Lab 1 — Ask Bob About Your System (~10 min)

You ask Bob three plain-English questions about your live IBM i. They cover which active jobs use the most CPU, what the top job is doing, and which programs in your library haven't been used recently. You don't need to know any system commands.

> 💡 **Why it matters:** Anyone on the team can get clear answers about the system without knowing the underlying commands.

### Lab 2 — Program-Level Explanation & Modernization (~15 min)

You open FRS409, a 30-year-old OPM RPG program, and ask Bob to explain what it does. Then you run Bob's RPG Modernization workflow to convert it to modern free-format ILE RPG. Bob compiles the result on your IBM i, and you review the modernization summary. The modernized source ends up in `FLGHT4nn/QRPGLESRC/FRS409.RPGLE`.

> 💡 **Why it matters:** Most IBM i shops have older programs that only a few people still understand. This lab shows how to make that code readable and maintainable.

### Lab 3 — Code Explanation & Architecture Documentation (~40 min)

You start by browsing the FLGHT4nn library and previewing the green-screen layouts in the Object Browser. Next you initialize Bob's context with `/init` and use the Understand dashboard to build a live dependency map of the programs, files, service programs, menus, and commands. Finally, you have Bob write an architecture explanation and an Entity Relationship Diagram (ERD). You finish with a documented application that Bob understands, and Bob keeps that context for the labs that follow.

> 💡 **Why it matters:** Before you change an application, you need to understand it. Bob does in minutes what normally takes days of reading source.

### Lab 4 — Generate a React Carbon App from a Green Screen (~30 min)

You open the 5250 green screen in Bob's built-in terminal and take a screenshot of it. You create a helper skill so Bob knows how to run React and Vite on IBM i PASE. Then Bob generates a modern React app styled with IBM Carbon from the screenshot. You forward a port and open the running app in your browser.

> 💡 **Why it matters:** It shows how to give an existing application a modern face without rewriting the business logic.

> Labs 5 to 7 are additional labs you can try if time allows. You will find them in the **Additional Labs** group below Lab 4.

---

## Lab 1: Ask Bob About Your System

*Source file: `docs/tracks/track-5.html`*

**Card summary on site:** Get instant answers about your IBM i system just by asking in plain English. You don’t need to know any system commands. **What you’ll do:** **1. Check CPU usage.** Ask Bob which active jobs are using the most CPU right now. **2. Check job health.** Ask Bob to find jobs that are stuck, in error, or waiting on a message. **3. Find stale programs.** Ask Bob which programs haven’t been used in a long time and may be candidates for cleanup. **Why it matters:** Getting answers like these usually means knowing the right system commands and working through screens of output. With Bob, anyone on the team can ask a simple question and get a clear answer in seconds.

**Tags / modes shown on the card:** ~10 min · IBM i Developer mode

*[Video — Lab 1 Overview & Step by Step: video/lab3_overview_steps.mp4]*

Switch back to **IBM i Developer** mode and try these natural language prompts against your live IBM i system.

### 1.1 — Prompt 1 — CPU Usage by Active Jobs

#### Step 1

Copy-paste text (use the site's Copy button):

```
Which active jobs have accumulated the most CPU time? For the top jobs, distinguish cumulative CPU time from their current elapsed CPU percentage.
```

> Bob will query the system services such as the `QSYS2.ACTIVE_JOB_INFO` table function and return a summary of active jobs with CPU utilization — giving you an instant health check on your LPAR, then use other tools to read the logs and other information, and create a first report.

### 1.2 — Prompt 2 — Inspect the Top Job

#### Step 1

Copy-paste text (use the site's Copy button):

```
Inspect the job ranked first and determine whether it is currently CPU-bound. Check its job log and take one fresh elapsed CPU measurement. If the log is empty and the job is a PASE process, inspect its IFS job information for its executable, working directory, and open application or log files. Stop after that investigation. Distinguish facts from inferences and provide no more than two recommendations.
```

> Bob will drill into the top job using tools like `QSYS2.JOBLOG_INFO` and `QSYS2.ACTIVE_JOB_INFO`, take a live CPU snapshot, and — if the job is a PASE process with no log entries — switch to IFS inspection to identify the executable and any open files. The response will clearly separate what Bob observed from what it inferred, and surface at most two actionable recommendations.

### 1.3 — Prompt 3 — Stale Programs in Your Library

#### Step 1

Copy-paste text (use the site's Copy button):

```
Which programs in the FLGHT4nn library have not been recompiled in the last 5 years?
```

> Bob will query `QSYS2.OBJECT_STATISTICS` filtering on object type `*PGM` in `FLGHT4nn`, compare the `LAST_USED_TIMESTAMP` or `OBJCREATED` attributes, and list the stale programs — perfect input for a modernization backlog.

### Lab 1 Wrap-Up

In this lab you queried your live IBM i system using natural language — checking CPU usage by active job, drilling into the top job, and identifying stale programs in your library. No system commands required.

---

## Lab 2: Program-Level Explanation & Modernization

*Source file: `docs/tracks/track-2.html`*

**Card summary on site:** Take a 30-year-old RPG program and bring it up to modern standards with Bob’s help. **What you’ll do:** **1. Understand the program.** Ask Bob to explain a legacy OPM RPG program in plain English: what it does, how it works, and which files and programs it depends on. **2. Modernize it.** Use Bob’s guided RPG Modernization workflow to convert the fixed-format OPM code to modern free-format ILE RPG. **3. Compile it.** Let Bob compile the new program and, if there are errors, help you find and fix them. **Why it matters:** Most IBM i shops have older programs that only a few people still understand. This lab shows how Bob can explain that code in minutes and modernize it into something today’s developers can easily read and maintain.

**Tags / modes shown on the card:** ~15 min · IBM i Developer mode · RPG Modernization workflow

*[Video — Lab 2 Overview: video/lab2_overview.mp4]*

Explain and modernize `FRS409` — the Order Modification Confirmation Window — from classic OPM RPG to modern free-format ILE RPG, then compile it directly on your IBM i.

### 2.1 — Understand FRS409

*[Video — Lab 2 Step by Step Video: video/lab2_exercise.mp4]*

#### Step 1 — Open FRS409 in the Object Browser

In the Object Browser, expand the `FLGHT4nn` filter → `qrpgsrc` source file, and click `frs409.rpg` to open the source in the editor.

[Screenshot: Expanding the FLGHT4nn filter and opening frs409.rpg in qrpgsrc]

> 💡 Notice the classic fixed-format OPM RPG style: F-specs at the top, indicator definitions, a workstation data structure (`WSDS`), `*ENTRY PLIST` with two parameters (`ORDER#` and `ENDYN`), and a `DOUEQ` / `CASEQ` dispatch loop handling F3, F12, and Enter keys.

#### Step 2 — Open Bob chat and verify IBM i Developer mode

With `FRS409.RPG` open in the editor, open the Bob chat panel, click the mode selector at the bottom, and choose **IBM i Developer**.

[Screenshot: Bob chat panel with IBM i Developer mode selected]

#### Step 3 — Ask Bob what the program does

With `FRS409` open in the editor, type in the Bob chat:

Copy-paste text (use the site's Copy button):

```
What does this program do?
```

[Screenshot: Sending the prompt to Bob]

> Bob will explain that `FRS409` is the **Order Modification Confirmation Window** — an OPM RPG program that displays a confirmation popup when a user modifies an order. It handles F3 (Exit), F12 (Cancel), and Enter key inputs via a DOUEQ loop with CASEQ dispatch subroutines.

#### Step 4 — Review the output Bob gives

Bob reads the open source member and returns a complete breakdown of what FRS409 does.

[Screenshot: Bob's breakdown of what FRS409 does]

### 2.2 — Modernize FRS409 Using the RPG Modernization Workflow

#### Step 1 — Ask Bob to modernize the program

With `FRS409` still open in the editor, type in the Bob chat:

Copy-paste text (use the site's Copy button):

```
Can you modernize this program using the RPG Modernization workflow?
```

> Bob recognizes the fixed-format OPM RPG code and launches the **RPG Modernization (Fixed to Free Format)** workflow. Choose **Start workflow**.

> 💡 **You can also launch the workflow manually:** click the **workflow icon** at the top of the Bob panel and select **RPG Modernization (Fixed to Free Format)**. Make sure your scope is set to **Library List (QSYS)** so Bob targets the IBM i source.
>
> [Screenshot: Workflow icon at the top of the Bob panel — caption: Click the workflow icon at the top of the Bob panel to launch workflows manually]

#### Step 2 — Fill in the workflow form

The workflow form opens. Fill in the details:

- **Source file:** `FLGHT4nn/QRPGSRC`
- **Source member:** `FRS409` (Bob pre-fills from the open editor)

Accept the other defaults and click **Analyze Member**. Bob will spin up a subagent to convert the fixed-format RPG to modern free-format ILE RPG, then run the Code for IBM i compile action for ILE RPG, triggering a `CRTBNDRPG` command on your LPAR. Watch the output in the terminal panel.

[Screenshot: RPG Modernization workflow detecting the active RPG member]

#### Step 3 — Confirm the output location

When Bob prompts **"Confirm Output Member Location"**, ensure the path contains your library number. Approve the requested tasks. Bob will place the modernized source at `FLGHT4nn/QRPGLESRC/FRS409.RPGLE`.

[Screenshot: Subagent compile output and Confirm Output Member Location prompt]

#### Step 4 — Review and Approve tasks

Bob analyzes the intermediate source file and generates a detailed conversion plan presented as a Todo List.

- Review the proposed plan carefully to ensure it aligns with your intended modernization approach.
- Once the plan has been reviewed, click **Approve todo tools for task**.
- Bob will begin executing the conversion workflow.

During implementation, Bob may request approval before performing certain actions such as writing files, running compile commands, or fixing errors. Review these requests and approve them as needed to allow Bob to continue the modernization process.

[Screenshot: Approving the todo tools for the task]

### 2.3 — Review the Modernization Summary

#### Step 1

Bob automatically generates a **Modernization Summary Report** in the chat, including: what was changed and why, lines of code before vs. after, opcode-by-opcode conversion notes, and the compilation result.

> 🔍 **Attention to detail:** At the bottom of the Bob chat panel, click the **File Changed** item to see the diff for `FRS409.RPGLE`. In the Object Browser, right-click `FRS409.PGM` → **Detail** to check the new compile timestamp.

#### Step 2 — (OPTIONAL) Save the report in your workspace

If you would like to keep a copy of the modernization summary on the IBM i IFS, ask Bob to save it:

Copy-paste text (use the site's Copy button):

```
Save this modernization summary report to /home/ITZUSER/FLGHT4nn_FRS409_REPORT.md on the IBM i.
```

### Lab 2 Wrap-Up

*[Video — Lab 2 Recap Video: video/lab2_recap.mp4]*

🎉 **Nice work!** In this exercise, you:

- **Understood** a 30-year-old OPM RPG program with Bob’s plain-English explanation
- **Modernized** it to free-format ILE RPG using Bob’s guided workflow
- **Compiled** it directly on your IBM i, with Bob helping fix any errors

Your modernized program is saved at `FLGHT4nn/QRPGLESRC/FRS409.RPGLE`. Open it next to the original to see the difference.

---

## Lab 3: Code Explanation & Architecture Documentation

*Source file: `docs/tracks/track-1.html`*

**Card summary on site:** Use Bob to browse the application, initialize context with `/init`, analyze dependencies with the Understand Dashboard, generate an architecture overview, and produce an Entity Relationship Diagram.

**Tags / modes shown on the card:** ~40 min · IBM i Developer mode · IBM i Database mode · PPi

*[Video — Lab 3 Overview: video/lab1_overview.mp4]*

**Lab goal:** Automatically generate a living architecture document and ERD from the legacy FLGHT4nn codebase, with no manual reverse-engineering.

> **📦 IBM Bob Premium Package for i (PPi)** Two features change how you work with large IBM i codebases:
>
> - **`/init`:** Scans your library once and creates a persistent AGENTS context file. Every future Bob session reads it automatically, so Bob already knows your source layout, compile conventions, and project-specific quirks without re-reading your code each time.
> - **Understand:** Builds a persistent dependency map of your entire application. Bob doesn't have to feed source members to the AI. It queries the pre-built scan, so it can answer instantly about object inventory, inbound and outbound dependencies, signals, and usage.
>
> **Why it matters:** Bob works from structured metadata instead of re-reading hundreds of source members for every question. That makes IBM i modernization work more accurate and far less costly in Bob Coins. You get lower token usage, reliable dependency data, and shared metadata your whole team can use.

### 3.1 — Browse the Application in the Object Browser

*[Video — 3.1 Walkthrough Video: video/lab1_1_browse.mp4]*

Explore the FLGHT4nn library structure before generating documentation. Before Bob documents the application, it helps to see what the application looks like to the people who use it. The screens are defined in display files, and their DDS source lives in the `QDDSSRCD` source file. Opening that folder and previewing a screen shows you the green-screen layouts of the app, so you understand what Bob will be explaining in the rest of this lab.

#### Step 1 — Expand your library in the Object Browser

In the IBM i sidebar, expand **User Library List** and **Object Browser**, then expand **Source Files**. From there, find the folder `QDDSSRCD`, which holds the source for the app’s green screens (the display files).

[Screenshot: Expanding the Object Browser filter and Source Files — caption: Expand your library filter and Source Files in the Object Browser]

[Screenshot: Searching for QDDSSRCD in the Object Browser — caption: Search for QDDSSRCD]

#### Step 2 — Browse source members and preview a display file

Then navigate to `QDDSSRCD`, expand the folder, and open `FRS001DF`. Click **Preview All** on the first line to see the green-screen layout rendered visually.

[Screenshot: Opening FRS001DF in QDDSSRCD and clicking Preview All — caption: Open FRS001DF and click Preview All]

[Screenshot: Rendered preview of the FRS001DF screen — caption: Rendered preview of FRS001DF]

> **Why this matters:** The preview draws the screen straight from the DDS source. You don’t have to compile the display file (CRTDSPF) or run the program to see it. Nothing on the system changes. You can see what a screen looks like before you touch it.

> 💡 Try `FRS021DF` as well — this is the **Flight Maintenance** screen used in Lab 5.

[Screenshot: Opening FRS021DF in QDDSSRCD and clicking Preview All — caption: Open FRS021DF and click Preview All]

[Screenshot: Rendered preview of the FRS021DF Flight Maintenance screen — caption: Rendered preview of FRS021DF]

### 3.2 — Initialize Bob's Context with `/init`

*[Video — 3.2 Walkthrough Video: video/lab1_2_init.mp4]*

> **New in IBM Bob Premium Package for i:** `/init` works with QSYS (library list), IFS, and local workspace projects. Running `/init` creates an **AGENTS.md** file that gives Bob lasting, project-specific knowledge of your codebase. That includes your source file layout, compile conventions, naming patterns, and key things to watch out for. Bob reads this file at the start of every session, so it doesn't have to rediscover your project each time. It already knows how your library is organized, what each source file contains, and where the pitfalls are.

#### Step 1 — Set your current library first

In the **Code for IBM i** sidebar, expand **User Library List**. Right-click `FLGHT4nn` and select **Set as Current Library**.

> ⚠️ Without a current library set, `/init` will prompt you to set one and stop. IBM-supplied system libraries (`QGPL`, `QTEMP`) cannot be used.

[Screenshot: FLGHT4nn set as the Current Library in the User Library List — caption: FLGHT4nn shows the Current Library badge in the User Library List]

#### Step 2 — Run `/init`

*[Mode: IBM i Developer mode]*

1. In the Bob chat panel on the right-hand side, check that the mode is set to **IBM i Developer** and the scope is set to **Library List (QSYS)**.
2. Type `/init` in the chat box and press **Enter**.

> 💡 If you don't see **IBM i Developer** mode, click the **+** button on the left side of the chat panel to add it.

[Screenshot: Add IBM i Developer mode using the + button on the left side of the chat panel]

> 💡 **Tip: Slash commands.** Anything that starts with `/` is a built-in Bob command. Typing `/` plus a command name tells Bob to run that action instead of treating it as a regular chat message.

[Screenshot: Running /init in the Bob chat in IBM i Developer mode with Library List scope — caption: Run /init in IBM i Developer mode with Library List scope]

**What happens next:** Bob scans your library and catalogs source files, member types, service programs, IWS web services, naming conventions, and database objects. It then:

- Creates a `QBOBSRC` source physical file in `FLGHT4nn` (if one doesn't already exist)
- Writes an `AGENTS` member in Markdown format at `FLGHT4nn/QBOBSRC/AGENTS`

> **Note:** Bob may pause and ask for your approval during the process. Click **Approve** each time to continue.

#### Step 3 — Explore the result

Open the **Object Browser**, expand `FLGHT4nn` → `QBOBSRC`, and click **agents.md** to view the generated member. It contains IBM i–specific facts discovered directly from your source — compile conventions, legacy logical files to avoid, function key constants, and non-default compile parameters.

[Screenshot: IBM i icon in the Activity Bar — caption: Click on the IBM i icon to see your Object Browser]

[Screenshot: Checking QBOBSRC in the Object Browser for the generated AGENTS member — caption: Find QBOBSRC in the Object Browser and open agents.md]

> From this point on, every new Bob session in this library automatically reads `FLGHT4nn/QBOBSRC/AGENTS` and starts with full context about your application — no repeated setup required.

### 3.3 — Understand: Application Map & Dependency Analysis

*[Video — 3.3 Walkthrough Video: video/lab1_3_understand.mp4]*

**New in IBM Bob Premium Package for i:** The **Understand Dashboard** scans your IBM i library and builds a live dependency map of every program, file, service program, menu, and command. You get a full picture of how your application fits together without reading a single line of source code.

> 💡 **No setup required:** Understand is already installed in the shared database library on your IBM i. You don't need to create or configure anything. Just use the existing installation to scan and view your assigned application (`FLGHT4nn`).

#### Step 1 — Open the Understand Dashboard

In the Activity Bar, click the **Understand** icon. Alternatively, open the command palette with `Cmd+Shift+P` (macOS) or `Ctrl+Shift+P` (Windows/Linux), type **"get started with understand"**, and select **IBM Bob Premium Package for i: Get Started with Understand**.

[Screenshot: Understand icon in the Bob Activity Bar — caption: Click the Understand icon in the Activity Bar]

[Screenshot: Command palette showing Get Started with Understand option — caption: Type "get started with understand" in the command palette and select the IBM Bob Premium Package for i option]

#### Step 2 — Verify Understand Component

Look at the **Understand component** card at the top of the dashboard:

• If it shows **● Installed**, the shared backend is ready — you can skip directly to Step 3. • If it shows **Not installed**, click **Install Understand** and click **Proceed** on the confirmation popup to use the default settings.

> 💡 **Note:** For this step if you cannot install, enter `UNDERLIB` inside the **Change Install Library** option.

[Screenshot: Understand overview showing the component status and Install Understand button — caption: Verify the component shows Installed, or click Install Understand if needed]

[Screenshot: Understand Installation confirmation pop up with Proceed button — caption: Click Proceed if prompted to confirm the installation]

#### Step 3 — Add and Scan Your Application

If your application is not already listed, click **+ Add application**. In the dialog, set the application name to `FLGHT4nn`, select your assigned library `FLGHT4nn`, click **+ Add**, and click **Add application**. Then click **Scan**. The scan takes about 30–60 seconds.

[Screenshot: Click Add application in the Understand Dashboard — caption: Click + Add application]

> 💡 If you do not see the **Add application** option, you will need to click on the **Applications** tab, then click **Add application** from there.

[Screenshot: Click Applications tab then Add Application in Understand Dashboard — caption: Click Applications tab then Add Application if not visible]

[Screenshot: Add application form with the FLGHT4nn library selected — caption: Select FLGHT4nn, click + Add, then click Add application]

[Screenshot: Scan button for the new application in Understand — caption: Click Scan on your application card]

> If an application named `FLGHT4nn` already exists and shows **SCANNED**, you can skip directly to Step 4.

#### Step 4 — Explore the application inventory

Once the scan completes, the dashboard shows a summary of every object in the application. Review the inventory and answer these questions — the numbers are shown directly on the dashboard:

| Question | Where to look |
|---|---|
| How many programs are there? | Objects panel — `PGM` row |
| How many are OPM (legacy RPG/CL) vs ILE? | Objects panel — OPM/ILE column |
| How many physical files (tables)? | Objects panel — `FILE / PF` row |
| Are there any service programs? | Objects panel — `SRVPGM` row |
| Is there any dynamic SQL? | Insight panel — Dynamic SQL risks |

> 💡 **What you should find for FLGHT4nn:** ~42 programs (39 OPM, 3 ILE), 15 physical files, 6 ILE service programs (the REST API layer), and 0 dynamic SQL objects. These numbers confirm this is a classic OPM RPG application with a modern REST layer added on top.

[Screenshot: Understand Dashboard application inventory]

#### Step 5 — Identify the most referenced objects

In the **Insights** tab, explore the **Most referenced objects** list. It shows which objects have the most inbound dependencies — these are your highest change-risk objects. Note which types of objects appear at the top and what that tells you about where the application's core data dependencies lie.

[Screenshot: Most referenced objects in Understand Insights tab]

#### Step 6 — Ask Bob more about the application

*[Mode: IBM i Developer mode]*

Verify that you are in **IBM i Developer** mode, set the scope to your library list, and ask:

Copy-paste text (use the site's Copy button):

```
What are the high-level functional areas of FLGHT4nn?
```

Bob activates the **understand-app-overview** skill and uses the Understand scan data to return an application overview — functional areas, key programs, and architecture diagrams — without reading individual source members.

[Screenshot: Bob answering the high-level functional areas question using Understand]

> 💡 **Tip:** The **Understand** component and **Documentation** (IBM i Documentation RAG-based tool) can be leveraged across all other steps and labs (such as Documentation, Refactoring, and Testing). Make sure to enable both **Documentation** and **Understand** in the **Permissions** menu for each Bob Task (chat) to fully leverage these capabilities.

[Screenshot: Enable Documentation and Understand permissions in Bob chat]

> ✅ **What Understand tells you in under 5 minutes:** Map programs, files and dependencies. Find the most referenced objects, reveal dependencies, and review dynamic SQL, triggers and foreign keys.

### 3.4 — Generate an Architecture Explanation with Bob

*[Video — 3.4 & 3.5 Walkthrough Video: video/lab1_4_5_architecture_erd.mp4]*

#### Step 1

Verify that you are in **IBM i Developer** mode. Click the **+ (Scope) button** and select **(QSYS) Library List** as the context scope. Make sure `FLGHT4nn` is in the library list.

Copy-paste text (use the site's Copy button):

```
Generate a comprehensive architecture overview of the FLGHT4nn application in QSYS in Markdown format. Include a high-level description, the main program flows, key programs and their roles, a Mermaid architecture diagram, and a summary of the database tables used.
```

Bob will analyze the programs, source members, and database files and return a structured Markdown document. Review the output — notice how it identifies the menu-driven architecture, the core transaction programs, and the underlying database schema.

#### Step 2 — Now have Bob save it

Copy-paste text (use the site's Copy button):

```
Save this output to /home/ITZUSER/FLGHT4nn_ARCHITECTURE.md on the IBM i.
```

### 3.5 — Generate an Entity Relationship Diagram

*[Video — 3.4 & 3.5 Walkthrough Video: video/lab1_4_5_architecture_erd.mp4]*

#### Step 1

Switch to **IBM i Database** mode using the mode selector. Type the slash command below so `/erd` is highlighted in the Bob chat.

Copy-paste text (use the site's Copy button):

```
/erd FLGHT4nn add this to FLGHT4nn_ARCHITECTURE.md
```

[Screenshot: IBM i Database mode with the /erd command]

[Screenshot: Generated Mermaid ERD added to the architecture document]

> Bob will introspect the physical files (FLIGHTS, ORDERS, CUSTOMERS, AGENTS, etc.) and generate a Mermaid ERD. Key relationships: ORDERS links to FLIGHTS, CUSTOMERS, and AGENTS; FLIGHTS references FRCITY and TOCITY. Copy the ERD to your architecture document.

#### Step 2 — Preview your FLGHT4nn_ARCHITECTURE.md

In the **IFS Browser**, locate `FLGHT4nn_ARCHITECTURE.md` at `/home/ITZUSER/FLGHT4nn_ARCHITECTURE.md` and open it. Use the **Preview** button in the editor toolbar to render the Markdown side-by-side with the source.

[Screenshot: Opening FLGHT4nn_ARCHITECTURE.md in the IFS Browser]

> 💡 Right-click on the `.md` file when it is open and click **Preview** to preview it.

### Lab 3 Wrap-Up

*[Video — Lab 3 Recap Video: video/lab1_recap.mp4]*

In this lab you explored the FLGHT4nn codebase, initialized Bob's persistent context with `/init`, mapped the full application dependency graph using Understand, and generated an architecture overview and ERD. Bob now has everything it needs to reason about your application in every subsequent lab — without re-reading source each time.

---

## Lab 4: Generate a React Carbon App from a Green Screen

*Source file: `docs/tracks/track-7.html`*

**Card summary on site:** Use Bob in IBM i Developer mode to analyze the FLIGHT400 5250 screen and generate a modern React web application styled with IBM Carbon, running directly on IBM i PASE.

**Tags / modes shown on the card:** ~30 min · IBM i Developer mode

*[Video — Lab 4 Overview & Step by Step: video/lab4_overview_steps.mp4]*

Use Bob to analyze the FLIGHT400 *Create Order* 5250 screen and generate a full React 18 + Vite app styled with IBM Carbon, running natively in IBM i PASE. It takes about 30 minutes.

### 4.1 — Open the 5250 Green Screen in Bob

Bob has a built-in 5250 terminal that uses your existing IBM i connection. There is nothing to install, no extra SSH command, and it works the same on Windows and macOS.

> 💡 If the 5250 emulator doesn't work for you, don't worry. Just keep going. You can complete the rest of the lab without it. It is only here to show you the existing green-screen application before we modernize it.

#### Step 1 — Open the 5250 terminal in Bob

Make sure Bob is still connected to your IBM i. In the bottom status bar, hover over **ibm i ae primary** and click **Terminals**. When you see the prompt **Select a terminal type** at the top of the window, choose **5250**. You should see the IBM i **Sign On** screen.

[Screenshot: Hovering over ibm i ae primary in the status bar and clicking Terminals — caption: Hover over ibm i ae primary in the status bar, then click Terminals]

[Screenshot: Select a terminal type prompt with PASE and 5250 options — caption: Choose 5250 (not PASE)]

[Screenshot: IBM i Sign On screen in the Bob 5250 terminal — caption: Confirm you see the Sign On screen]

#### Step 2 — Log in to the 5250 terminal

On the Sign On screen, type the same **username** you have been using. Press **Tab** to move to the next field, which is **Password**. Type the password your instructor gave you, then press **Enter**. You will land on the **main menu**.

[Screenshot: Sign On screen with the user name entered — caption: Enter your username, then press Tab]

> 💡 Your password is hidden as you type, so you won't see any characters on the screen. That's normal, but it makes typos easy to miss. We recommend copying the password and pasting it in once you press **Tab** after your username. Paste with **Command+V** on a Mac or **Ctrl+V** on Windows.

[Screenshot: IBM i Main Menu — caption: Press Enter after your password and you'll land on the main menu]

#### Step 3 — Add your library

At the IBM i Main Menu, type the following command on the command line and press **Enter** to add the **FLGHT4nn** library to your session's library list. You should then see the message **Library FLGHT4nn added to library list.**

Copy-paste text (use the site's Copy button):

```
ADDLIBLE FLGHT4nn
```

[Screenshot: ADDLIBLE command typed on the Main Menu command line — caption: Enter the command]

[Screenshot: Message: Library FLGHT4nn added to library list — caption: Confirm the library was added]

#### Step 4 — Launch the program

On the command line, type the following command and press **Enter** to launch the Flight Maintenance program directly.

Copy-paste text (use the site's Copy button):

```
CALL FLGHT4nn/FRS021
```

[Screenshot: CALL FLGHT4nn/FRS021 typed on the Main Menu command line — caption: Enter the command]

[Screenshot: Flight Maintenance System - Flight Schedule screen — caption: Confirm you see the Flight Maintenance screen]

> ⚠️ When finished, exit the 5250 screen by pressing **F3**.

### 4.2 — Create a Helper Skill (Sharpen Your Skill)

Before generating the React app, give Bob extra context about running React + Vite on IBM i PASE by creating a helper Skill.

> 💡 **What is a skill?** A skill is a reusable set of instructions, saved in a `SKILL.md` file, that teaches Bob a specialized, repeatable workflow. Instead of explaining the same steps in every prompt, you give Bob the skill once and it follows it whenever the skill applies. This skill teaches Bob how to build and run a React + Vite app on IBM i PASE, including the IBM i-specific fixes that would otherwise break the build.

#### Step 1 — Open a new task in Agent mode

In Agent mode, click the **+** button (top right) and select **Local Workspace** as the task context.

#### Step 2 — Copy the skill text and create the skill

Expand the box below to reveal the skill text and click **Copy**. Paste it into the Bob chat, then add this instruction and send:

Copy-paste text (use the site's Copy button):

```
Create a global skill from the pasted text.
```

**[Expandable section: Show skill text]**

Copy-paste text (use the site's Copy button):

````
---
name: ibmi-react-vite
description: >
  Use when the user wants to scaffold, build, or run a React + Vite application
  in the IBM i PASE IFS environment. Covers creating the project, installing
  Carbon Design System (@carbon/react), patching esbuild for os400 ppc64 BE,
  configuring SCSS themes, and producing a clean production build. Activate
  whenever the user mentions "React on IBM i", "Vite on IBM i", "PASE frontend",
  "Carbon React on IBM i", or hits esbuild platform errors on os400.
---

# React + Vite on IBM i PASE

This skill guides every step of building a React 18 + Vite 4 single-page application
inside PASE on IBM i (os400, ppc64 BE). Follow the steps in order; each section calls
out the exact command, the reason it is needed, and the gotchas that will otherwise
silently break the build or hang the PASE execution channel.

---

## 0 — Gather requirements first

Before writing any files use `ask_followup_question` to confirm:

1. **Screen / page name** — becomes the project directory and Vite `<screen-name>`.
   Must be lowercase-kebab (e.g. `create-order`, `flight-list`).
2. **Target IFS path** — default is `$HOME/flight400-frontend-apps/<screen-name>/`.
   Confirm the parent directory exists or create it with `mkdir -p`.
3. **Carbon version wanted** — default `@carbon/react ^1.x` (v1 = Carbon 11).
4. **Theme** — default `g100` (dark). Other options: `white`, `g10`, `g90`.
5. **Dev-server port** — default `3000`; choose one that is not already in use on the IBM i.

---

## 1 — Check the environment

IBM i PASE does **not** add `/QOpenSys/pkgs/bin` to PATH automatically. Always use
fully-qualified paths and never assume `node`, `npm`, or `npx` are on PATH.

```bash
# /QOpenSys/pkgs/bin/node and /QOpenSys/pkgs/bin/npm are version-agnostic symlinks
# created automatically when any versioned package is installed
# (nodejs18, nodejs20, nodejs22, nodejs24 …).
/QOpenSys/pkgs/bin/node --version   # must be >= 18
/QOpenSys/pkgs/bin/npm  --version   # must be >= 9
```

Run this with `execute_pase_command`. If `/QOpenSys/pkgs/bin/node` is missing, Node
is not installed. Ask the user to install a versioned package — `yum install` does
**not** have a generic `nodejs` meta-package on IBM i; they must pick a specific
version (e.g. `yum install nodejs22.ppc64`). Available versions can be listed with:

```bash
yum search nodejs
```

Choose the highest available version that is >= 18 (nodejs18, nodejs20, nodejs22,
nodejs24 …). Installing any of these creates the `/QOpenSys/pkgs/bin/node` and
`/QOpenSys/pkgs/bin/npm` symlinks automatically.

> **Symptom: `node: No such file or directory`** — This means PATH inheritance is
> broken, not that Node is missing. Fix PATH once in every wrapper script rather than
> modifying installed package files.

---

## 2 — Scaffold with Vite (Non-Interactive)

> **CRITICAL Gotcha — Interactive prompt hangs PASE execution:**
> If the target folder exists or contains files, `npm create vite@4` stops and asks
> `Target directory is not empty. Remove existing files and continue? (y/N)`. Because PASE
> tool execution has no TTY interactive input, this **freezes the agent indefinitely**.
> Always ensure the directory is clear or supply non-interactive arguments:

```bash
cd <parent-dir>
rm -rf <screen-name>
npm create vite@4 <screen-name> -- --template react
```

Accept the defaults — do **not** install yet.

---

## 3 — Write `package.json` (all deps in one shot)

Overwrite the generated `package.json` with the full dependency list before installing,
so a single `npm install` fetches everything:

```json
{
  "name": "<screen-name>",
  "private": true,
  "version": "1.0.0",
  "description": "<description>",
  "type": "module",
  "scripts": {
    "dev":     "ESBUILD_BINARY_PATH=$(node -e \"process.stdout.write(require.resolve('esbuild-wasm/bin/esbuild'))\") vite --host 0.0.0.0 --port <port>",
    "build":   "ESBUILD_BINARY_PATH=$(node -e \"process.stdout.write(require.resolve('esbuild-wasm/bin/esbuild'))\") vite build",
    "preview": "vite preview --host 0.0.0.0 --port 4173"
  },
  "dependencies": {
    "@carbon/icons-react": "^11.0.0",
    "@carbon/react": "^1.0.0",
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "sass": "^1.63.6"
  },
  "devDependencies": {
    "@types/react": "^18.2.15",
    "@types/react-dom": "^18.2.7",
    "@vitejs/plugin-react": "^4.0.3",
    "esbuild-wasm": "^0.18.20",
    "vite": "^4.4.5"
  }
}
```

Key points:
- `esbuild-wasm` **must** be a devDependency — it is the WASM-based fallback for
  the native esbuild binary that does not exist on os400 ppc64 BE.
- Use `process.stdout.write(...)` **without** `xargs` in scripts — `xargs` can
  introduce unexpected whitespace or cause the command substitution to freeze in PASE.
- `sass` is required for Carbon SCSS compilation.
- The `dev` and `build` scripts set `ESBUILD_BINARY_PATH` via command substitution.
  This covers the Vite *transform* pipeline, but **not** Vite's internal
  config-bundling step — see Step 5 for the patch that fixes the remaining gap.

---

## 4 — Install dependencies

```bash
cd <project-dir>
npm install --ignore-scripts
```

Always pass `--ignore-scripts`. Without it, esbuild's own `postinstall` tries to
download a native ppc64 BE binary, which either fails or hangs indefinitely on os400.

---

## 5 — Patch esbuild for os400 (CRITICAL — never skip)

This is the single most important step. Vite 4 uses esbuild internally to **bundle
its own `vite.config.js`** before the `ESBUILD_BINARY_PATH` env var is evaluated.
Without this patch every build fails with:

```
Error: Unsupported platform: os400 ppc64 BE
```

### Why the env var alone is not enough

`esbuild/lib/main.js` reads `ESBUILD_BINARY_PATH` at module-load time:

```js
var ESBUILD_BINARY_PATH = process.env.ESBUILD_BINARY_PATH || ESBUILD_BINARY_PATH;
```

The right-hand `ESBUILD_BINARY_PATH` is a **compile-time constant** that esbuild
injects into its own bundle. For the npm package it resolves to `undefined`. When
Vite loads esbuild to bundle the config file, the env var set in the shell does
not survive into the Node.js module scope, so `ESBUILD_BINARY_PATH` stays
`undefined`, esbuild falls through to the platform lookup, and throws for `os400`.

### The fix — write and run `patch-esbuild.cjs`

Write this file to the project root with `write_stream_file`, then run it once:

```js
// patch-esbuild.cjs  — re-run after every npm install
'use strict';
const fs = require('fs');
const wasmPath = require.resolve('esbuild-wasm/bin/esbuild');
const mainPath = require.resolve('esbuild/lib/main.js');
let src = fs.readFileSync(mainPath, 'utf8');
const OLD = 'var ESBUILD_BINARY_PATH = process.env.ESBUILD_BINARY_PATH || ESBUILD_BINARY_PATH;';
const NEW =
  `var ESBUILD_BINARY_PATH = process.env.ESBUILD_BINARY_PATH || ` +
  `(require('os').platform() === 'os400' ? '${wasmPath}' : ESBUILD_BINARY_PATH);`;
if (src.includes(OLD)) {
  fs.writeFileSync(mainPath, src.replace(OLD, NEW));
  console.log('esbuild patched for os400 ->', wasmPath);
} else {
  console.log('pattern not found — already patched or esbuild version changed');
}
```

Run it:

```bash
node patch-esbuild.cjs
```

Verify the patch applied cleanly:

```bash
node -e "require('./node_modules/esbuild/lib/main.js'); console.log('esbuild OK')"
```

> **Re-run `node patch-esbuild.cjs` after every `npm install` or `npm ci`**
> that regenerates `node_modules`, and after any esbuild version bump.
> Do NOT add it to `postinstall` in `package.json` — `--ignore-scripts` would
> prevent it from running and the failure would be silent.

---

## 6 — Write `vite.config.js`

```js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import path from 'path';
import { fileURLToPath } from 'url';

const __dirname = path.dirname(fileURLToPath(import.meta.url));

export default defineConfig({
  plugins: [react()],

  server:  { host: '0.0.0.0', port: <port> },
  preview: { host: '0.0.0.0', port: 4173 },

  css: {
    preprocessorOptions: {
      scss: {
        // Let Sass resolve bare @use '@carbon/*' paths from node_modules
        loadPaths: [path.resolve(__dirname, 'node_modules')],
        // Suppress Sass 1.x deprecation noise from Carbon internals
        quietDeps: true,
        silenceDeprecations: [
          'color-functions',
          'global-builtin',
          'import',
          'legacy-js-api',
        ],
      },
    },
  },

  build: {
    target: 'es2020',
    sourcemap: true,
    rollupOptions: {
      output: {
        // Split Carbon into its own chunks for better browser cache utilization
        manualChunks: {
          carbon: ['@carbon/react'],
          icons:  ['@carbon/icons-react'],
        },
      },
    },
  },
});
```

Key points:
- `host: '0.0.0.0'` is required so the dev server is reachable from outside the
  IBM i partition (e.g. a developer's browser on the LAN).
- `loadPaths` lets the SCSS compiler find `@carbon/*` without needing `~` tildes.
- Do **not** include `'mixed-decls'` in `silenceDeprecations` — it was removed from
  Sass and listing it produces its own warning.

---

## 7 — Carbon Theme Configuration & Dark Mode Gotchas

### A. SCSS Theme Entry (`src/styles/theme.scss`)

```scss
// ── 1. Set theme BEFORE importing component styles (order is mandatory) ──────
@use '@carbon/react/scss/themes' as themes;
@use '@carbon/react/scss/theme' with (
  $theme: themes.$g100   // swap for $white / $g10 / $g90 as needed
);

// ── 2. All Carbon component styles ───────────────────────────────────────────
@use '@carbon/react/scss/components';

// ── 3. Carbon grid / layout utilities ────────────────────────────────────────
@use '@carbon/react/scss/grid';

// ── App-level resets & Dark theme background enforcement ─────────────────────
*, *::before, *::after { box-sizing: border-box; }

:root {
  color-scheme: dark;
}

html, body, #root {
  height: 100%;
  min-height: 100vh;
  margin: 0;
  background-color: #161616 !important;
  color: #f4f4f4 !important;
  font-family: 'IBM Plex Sans', 'Helvetica Neue', Arial, sans-serif;
}

.cds--content {
  background-color: #161616 !important;
  color: #f4f4f4 !important;
}

.cds--header {
  background-color: #161616 !important;
  border-bottom: 1px solid #393939 !important;
}

.cds--tile {
  background-color: #262626 !important;
}
```

**Critical ordering rule:** `@use '@carbon/react/scss/theme' with ($theme: ...)` must
appear **before** `@use '@carbon/react/scss/components'`. Reversing the order silently
falls back to the white theme regardless of the `$theme` value.

> **Dark mode note:** For `g100` / `g90` themes, adding explicit hex overrides for
> `background-color` and `color` (with `!important`) prevents browser-default white
> backgrounds from bleeding through during initial paint or when Carbon's CSS variables
> are not yet resolved. `color-scheme: dark` also signals the browser to render native
> controls (scrollbars, form inputs) in dark style.

Then import this file as the **first** import in `src/main.jsx`:

```jsx
import './styles/theme.scss';  // MUST be first
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App.jsx';
// ...
```

### B. Wrap App in Carbon `<Theme>` (`src/App.jsx`)

SCSS compilation sets Carbon variable defaults, but UI components require React Context
to inherit tokens cleanly. Always wrap the root component in `<Theme>`:

```jsx
import React from 'react';
import { Theme } from '@carbon/react';
import ScreenName from './ScreenName.jsx';

export default function App() {
  return (
    <Theme theme="g100">
      <ScreenName />
    </Theme>
  );
}
```

This ensures Carbon components receive the correct design tokens via React context,
not just CSS variable inheritance.

---

## 8 — Carbon Component and Icon Gotchas

Carbon exports are case-sensitive. A wrong name causes a hard Rollup build error.

### Non-existent component exports

| What you might write | Correct alternative |
|---|---|
| `<Divider />` from `@carbon/react` | Does **not** exist in Carbon 11 — use `<hr className="cds--divider" />` or a CSS border utility |

### Non-existent icon exports

| What you might guess | Correct export name |
|---|---|
| `Airplane`  | `Plane`              |
| `Refresh`   | `Renew`              |
| `Users`     | `UserMultiple` or `UserAvatar` |
| `Check`     | `Checkmark` or `CheckmarkFilled` |
| `Airport`   | `AirlineManageGates` |

Run this snippet to discover correct icon names before writing any import:

```bash
node -e "
const icons = require('./node_modules/@carbon/icons-react/es/index.js');
const names = Object.keys(icons);
['plane','air','user','refresh','renew','check','location','flight'].forEach(term =>
  console.log(term + ':', names.filter(n => n.toLowerCase().includes(term)).slice(0,6).join(', '))
);
"
```

Always verify before writing the import statement.

---

## 9 — Clean up Vite boilerplate

Remove generated files that conflict with the Carbon-based layout:

```bash
rm -f src/index.css src/App.css src/assets/react.svg public/vite.svg
```

Update `index.html`: change `<title>` to match the screen name and remove the
`public/vite.svg` favicon reference.

---

## 10 — Run the build

```bash
npm run build
```

A successful build looks like:

```
✓ 937 modules transformed.
dist/index.html                   0.81 kB │ gzip:   0.44 kB
dist/assets/index-2a7de2f0.css  804.15 kB │ gzip:  86.66 kB
dist/assets/index-ec2d7c0d.js    13.33 kB │ gzip:   4.94 kB
dist/assets/icons-08a3885d.js    18.44 kB │ gzip:   4.08 kB
dist/assets/carbon-ccf7f292.js  413.64 kB │ gzip: 131.92 kB
✓ built in ~24s
```

---

## 11 — Start the dev server in the background (Non-Blocking)

> **CRITICAL — Do NOT use `nohup npm run dev < /dev/null &` on IBM i PASE.**
>
> Although this pattern works on Linux, it **silently fails or causes tool cancellation**
> on IBM i PASE. The root cause: `npm run dev` spawns a subshell to evaluate the
> `ESBUILD_BINARY_PATH=$(node -e "...")` command substitution inside `package.json`.
> That subshell is **not** a child of the `nohup` process and does not inherit the
> `< /dev/null` stdin redirect — its stdin stays tied to the PASE SSH pipe,
> keeping the execution channel open. Bob's tool runner detects the hanging pipe
> and cancels the call.

### The correct pattern: `start-dev.sh`

Always create a `start-dev.sh` launcher script in the project root. It resolves
`ESBUILD_BINARY_PATH` **before** forking, then calls `node_modules/.bin/vite`
directly — bypassing `npm run` and its subshell entirely.

Write these three files with `write_stream_file`.

**`build.sh`** — one-shot production build:

```sh
#!/bin/sh
# build.sh — Production build wrapper for IBM i PASE
export PATH=/QOpenSys/pkgs/bin:/QOpenSys/usr/bin:/usr/bin:/bin
cd /home/<USER>/flight400-frontend-apps/<screen-name>
export ESBUILD_BINARY_PATH=$(/QOpenSys/pkgs/bin/node \
  -e "process.stdout.write(require.resolve('esbuild-wasm/bin/esbuild'))")
/QOpenSys/pkgs/bin/node ./node_modules/.bin/vite build
```

**`dev.sh`** — foreground dev server (used with `nohup … &` by the caller):

```sh
#!/bin/sh
# dev.sh — Vite dev server for IBM i PASE (run via: nohup bash dev.sh > /tmp/vite-dev.log 2>&1 &)
export PATH=/QOpenSys/pkgs/bin:/QOpenSys/usr/bin:/usr/bin:/bin
cd /home/<USER>/flight400-frontend-apps/<screen-name>
export ESBUILD_BINARY_PATH=$(/QOpenSys/pkgs/bin/node \
  -e "process.stdout.write(require.resolve('esbuild-wasm/bin/esbuild'))")
exec ./node_modules/.bin/vite --host 0.0.0.0 --port <port>
```

**`start-dev.sh`** — non-blocking launcher (Bob uses this to start the server as an agent action):

```sh
#!/bin/sh
# start-dev.sh — Non-blocking Vite dev server launcher for IBM i PASE
# Re-run this script any time you need to restart the dev server.
export PATH=/QOpenSys/pkgs/bin:/QOpenSys/usr/bin:/usr/bin:/bin
cd /home/<USER>/flight400-frontend-apps/<screen-name>
export ESBUILD_BINARY_PATH=$(/QOpenSys/pkgs/bin/node \
  -e "process.stdout.write(require.resolve('esbuild-wasm/bin/esbuild'))")
nohup ./node_modules/.bin/vite --host 0.0.0.0 --port <port> \
  > /tmp/vite-<screen-name>.log 2>&1 &
echo $! > /tmp/vite-<screen-name>.pid
echo "Started PID=$(cat /tmp/vite-<screen-name>.pid)"
```

Make all scripts executable:

```bash
chmod +x build.sh dev.sh start-dev.sh
```

**To build:** run `build.sh` directly or via Bob:

```bash
/QOpenSys/pkgs/bin/bash build.sh
```

**To start dev server** (background, non-blocking):

```bash
nohup /QOpenSys/pkgs/bin/bash dev.sh > /tmp/vite-dev.log 2>&1 &
```

Or ask Bob to run `start-dev.sh` — it handles the `nohup` internally.

Check the server came up:

```bash
sleep 4 && cat /tmp/vite-<screen-name>.log
```

A successful start looks like:

```
  VITE v4.5.x  ready in 2999 ms

  ➜  Local:   http://localhost:3000/
  ➜  Network: http://10.3.4.2:3000/
```

> **Port conflict:** If ports 3000–3002 are already in use, Vite auto-increments
> (3001, 3002, 3003 …). Always check the log for the actual bound port and use
> that in the final URL you report to the user.

### Why this works where `npm run dev < /dev/null &` does not

| Approach | Stdin behavior | Safe? |
|---|---|---|
| `nohup npm run dev < /dev/null &` | `npm` gets `/dev/null`, but its **subshell** for `$(node -e ...)` inherits the original PASE pipe | ❌ Hangs / canceled |
| `start-dev.sh` with pre-resolved `ESBUILD_BINARY_PATH` + direct `./node_modules/.bin/vite` | No subshell at fork time; `nohup` fully detaches | ✅ Reliable |

### Managing the running server

```bash
# Check if still running
kill -0 $(cat /tmp/vite-<screen-name>.pid) 2>/dev/null && echo "running" || echo "stopped"

# Tail live logs
tail -f /tmp/vite-<screen-name>.log

# Stop the server
kill $(cat /tmp/vite-<screen-name>.pid)
```

---

## PASE Execution Best Practices Quick-Reference

| Problem / Trap | Root Cause | Solution |
|---|---|---|
| **PASE command hangs on `npm create`** | Interactive prompt when directory exists | Always run `rm -rf <dir>` before `npm create` |
| **`nohup npm run dev &` gets canceled** | `npm run` subshell keeps PASE pipe open | Use `start-dev.sh` — resolve env vars first, call `./node_modules/.bin/vite` directly |
| **Command substitution freeze** | `xargs` buffering in PASE subshells | Use `process.stdout.write(...)` without `xargs` |
| **Script parsing syntax errors** | Inlining multiline bash with JSX quotes via `node -e` | Use `write_stream_file` or `apply_diff` to create the script file first |
| **Port conflict on startup** | Previous Vite instance still listening | Check `/tmp/vite-<screen-name>.log` for the actual bound port |
| **`vite: not found` in shell script** | Shell scripts don't inherit npm PATH | Always use `./node_modules/.bin/vite`, never bare `vite` |

---

## Troubleshooting quick-reference

| Symptom | Root cause | Fix |
|---|---|---|
| `Error: Unsupported platform: os400 ppc64 BE` | esbuild native binary missing | Re-run `node patch-esbuild.cjs` (Step 5) |
| `Cannot find module 'esbuild-wasm/bin/esbuild'` | `esbuild-wasm` not installed | `npm install --ignore-scripts esbuild-wasm@0.18.20` then re-patch |
| `"<Icon>" is not exported by ...@carbon/icons-react` | Wrong icon name | Use Step 8 snippet to find the correct export |
| `Divider` is not exported by `@carbon/react` | `Divider` does not exist in Carbon | Replace with `<hr className="cds--divider" />` |
| SCSS `@use` resolution error for `@carbon/*` | `loadPaths` missing | Add `loadPaths: [path.resolve(__dirname, 'node_modules')]` |
| Carbon renders in **white** despite `$g100` | Theme `@use` is after components or `<Theme>` context is missing | Move theme `@use` **before** `@use components` in `theme.scss` AND wrap in `<Theme theme="g100">` in `App.jsx` |
| `DEPRECATION WARNING [mixed-decls] is obsolete` | Listed in `silenceDeprecations` but removed from Sass | Remove `'mixed-decls'` from the list |
| `DEPRECATION WARNING [legacy-js-api]` floods output | Vite 4 uses Sass legacy JS API | Add `'legacy-js-api'` to `silenceDeprecations` |
| Dev server unreachable from browser | `host` defaults to `localhost` | Set `server: { host: '0.0.0.0' }` in vite config |
| `npm install` hangs or download fails | esbuild/other postinstall scripts run | Always pass `--ignore-scripts` |
| `nohup npm run dev` tool call canceled by Bob | PASE pipe kept open by npm subshell | Use `start-dev.sh` pattern (Step 11) |
| `node: No such file or directory` in any script | PATH not inherited in PASE shell | Export full PATH at top of every wrapper script (see Step 1) |

---

## Project file checklist

```
<screen-name>/
├── index.html                  ← updated <title>, no vite.svg favicon
├── package.json                ← esbuild-wasm + @carbon/react + sass in deps
├── patch-esbuild.cjs           ← re-runnable os400 esbuild patch script
├── build.sh                    ← production build wrapper (chmod +x, exports PATH)
├── dev.sh                      ← foreground dev server wrapper (chmod +x, exports PATH)
├── start-dev.sh                ← NON-BLOCKING server launcher for Bob (chmod +x)
├── vite.config.js              ← loadPaths + silenceDeprecations + manualChunks
├── node_modules/               ← installed with --ignore-scripts
└── src/
    ├── main.jsx                ← theme.scss imported FIRST
    ├── App.jsx                 ← Wrapped in <Theme theme="g100">
    ├── <ScreenName>.jsx        ← page component using Carbon components
    └── styles/
        └── theme.scss          ← theme @use BEFORE components @use + dark resets
```

## IBM i Node.js Runtime Requirements

These rules apply before any `npm`, `node`, `npx`, or `vite` command:

| Rule | Detail |
|---|---|
| **Never assume PATH** | PASE shells do not inherit `/QOpenSys/pkgs/bin` automatically |
| **Version-agnostic Node binary** | `/QOpenSys/pkgs/bin/node` — symlink maintained by `yum`, works for nodejs18/20/22/… |
| **Version-agnostic npm** | `/QOpenSys/pkgs/bin/npm` |
| **Every wrapper script must export** | `PATH=/QOpenSys/pkgs/bin:/QOpenSys/usr/bin:/usr/bin:/bin` |
| **Diagnosis** | `node: No such file or directory` → PATH broken, not package missing — fix PATH first |
````

### 4.3 — Generate the React App

#### Step 1 — New task in Library List, then paste the screenshot

Confirm you are in **IBM i Developer** mode, then click the **+** button and start a new task in **Library List** with your **FLGHT4nn** library list as the context. Next, right-click the screenshot below, choose **Copy Image**, and paste it into the Bob chat prompt.

> 💡 **Node.js:** If Node.js is not yet installed on your IBM i, Bob will handle the installation as part of this lab.

[Screenshot: FLIGHT400 5250 Create Order screen — copy this screenshot and paste it into the Bob prompt — caption: Right-click this screenshot of the FLIGHT400 Create Order screen, copy it, and paste it into the Bob prompt]

#### Step 2 — Copy the prompt and paste it

With the screenshot in the chat prompt, copy the prompt below, paste it after the screenshot, and send.

Copy-paste text (use the site's Copy button):

```
Given this screenshot of the 5250 flight order screen from the Application Flight4nn in @FLGHT4nn, Build a single-page React 18 + Vite 4 app on IBM i (PASE) using @carbon/react ^1.x with the g100 dark theme that modernizes the IBM i 5250 screen shown in the attached screenshot. Create the app in the IFS at $HOME/flight4nn-frontend-apps/screen-name/. Use the g100 dark theme. All fields should have a list of values to select from. The dev server must run in the background using nohup … & and write output to /tmp/vite-30nn.log and save the process ID to /tmp/vite-30nn.pid. Pin the Vite dev server to port 30nn if available.
```

> 🛠️ **Problems?** Bob looks stuck starting Vite: see **T1**. Page is blank later on: see **T4**. Both are in **Lab 4 Troubleshooting** below.

[Screenshot: Example of the React Carbon app generated from a 5250 screen — caption: Example result — React Carbon app modernizing a 5250 screen]

### 4.4 — Start the App and Open It in Your Browser

#### Step 1

After Bob generates the files, ask Bob to start the dev server for you:

Copy-paste text (use the site's Copy button):

```
Start the dev server for the app you just created.
```

> 🛠️ **Bob keeps running without finishing?** See **T1** in **Lab 4 Troubleshooting** below.

#### Step 2 — Forward your port to your laptop

The app runs on the IBM i, so your laptop needs a tunnel to port `30nn`. In **PowerShell** / **Windows Terminal** (Windows) or **Terminal** (macOS) on your laptop, from the folder that contains `primary_key.pem` (for example `cd ~/Downloads`), run the command below and leave it running. No `sudo` or administrator rights are needed because port `30nn` is above 1024.

> ⚠️ Run this on your **laptop**, never in Bob's IBM i PASE terminal.

> 🛠️ **Problems?** SSH says **UNPROTECTED PRIVATE KEY FILE**: see **T2**. The command errors or the tunnel will not stay up: see **T3**. Both are in **Lab 4 Troubleshooting** below.

Copy-paste text (use the site's Copy button):

```
ssh -L 30nn:127.0.0.1:30nn -o ServerAliveInterval=15 -i primary_key.pem ITZUSER@<myIPaddress>
```

[Screenshot: Terminal showing the Welcome to IBM Technology Zone banner and a $ prompt after the port forward connected — caption: This screen means the port forwarding was successful]

> 💡 Leave this terminal window open while you use the app. To stop the port forwarding when you are done, click in the terminal window and press **Ctrl+C** (on both Mac and Windows), or just close the window.

#### Step 3 — Open the app

Open `http://localhost:30nn` in your browser.

> 💡 **Nothing showing in your browser?** Make sure your port forward from step 2 is still active and uses your port number. Note that the port number and the look & feel of the generated app may differ from any examples shown. For more help, see **T3** (connection refused or port already used; Windows checks) and **T4** (blank page; all systems) in **Lab 4 Troubleshooting** below.

#### Step 4 — Stop the app

Once you finish playing around with the React app, ask Bob to stop it:

Copy-paste text (use the site's Copy button):

```
Stop the web service for FLGHT4nn on port 30nn. Stop ONLY the process whose PID is in /tmp/vite-30nn.pid (or that listens on port 30nn). Never use pkill or killall – other people share this user.
```

> ⚠️ **This app runs with sample data only.** The natural next step is to add a REST / Web Services layer connecting the React front end to the real IBM i business logic and Db2 for i database.

### Lab 4 Troubleshooting

Only open this if something went wrong. Find the symptom that matches what you see. Everything here applies to your own library, project folder, and port only. Never change another attendee's files or shared server settings.

> 🪟 **Mostly for Windows.** These fixes came from a Windows session. **T2** and **T3** are mainly for Windows attendees (PowerShell commands). **T2** also has a short macOS / Linux fix, and the `ssh` commands in **T3** work on macOS / Linux too. **T1**, **T4** and **T5** apply to every attendee on any operating system.

#### Step 1 — T1 — Bob looks stuck starting Vite (all systems)

Do not recreate the project. If needed, stop only the stuck Bob task. Then open an **IBM i PASE** terminal in Bob (Terminals, then **PASE**) and check that the server is running on your port:

Copy-paste text (use the site's Copy button):

```
ps -ef | grep '[v]ite'
curl -I http://127.0.0.1:30nn
```

> 💡 `HTTP 200` means the server responds. It does not guarantee the React page renders. Continue with the tunnel in step 4.4.

#### Step 2 — T2 — SSH says "UNPROTECTED PRIVATE KEY FILE" (mainly Windows; macOS / Linux fix included)

SSH refuses a private key that other users on your laptop can read. Fix it from the folder that holds `primary_key.pem`.

**macOS / Linux** — in **Terminal**:

Copy-paste text (use the site's Copy button):

```
cd ~/Downloads
chmod 600 primary_key.pem
```

**Windows** — in **PowerShell**, first look at who has access:

Copy-paste text (use the site's Copy button):

```
cd $HOME\Downloads
icacls primary_key.pem
```

Your own account must keep access. Other users or groups must not be able to read the key. To remove inherited access and grant read access to only your account, run (as Administrator if it fails):

Copy-paste text (use the site's Copy button):

```
icacls primary_key.pem /inheritance:r /grant:r "$($env:USERNAME):R"
```

Run `icacls primary_key.pem` again to confirm, then retry the SSH command from 4.4.

> ⚠️ **Only if** `icacls` still lists an unusual `BUILTIN\BUILTIN` entry (SID `S-1-5-32`) after the command above, remove that one entry. Do not remove other entries, and ask your IT team if you cannot change permissions safely: `icacls primary_key.pem /remove:g "*S-1-5-32"`

#### Step 3 — T3 — The tunnel will not start, or the browser says "connection refused" (Windows checks)

Check, in order:

- The command runs in **PowerShell / Terminal on your laptop**, not in Bob's PASE terminal.
- The key file exists. **Windows:** in PowerShell run `Test-Path primary_key.pem` from the folder that holds it. **macOS / Linux:** run `ls primary_key.pem`.
- On the first connection SSH asks you to confirm the host fingerprint. Ask your instructor to confirm it before typing `yes`.
- The terminal window stays open. If you are back at a plain prompt, the tunnel stopped. Run the command again.

To make SSH fail loudly when the local port cannot be used, add `-N` and `-o ExitOnForwardFailure=yes`:

Copy-paste text (use the site's Copy button):

```
ssh -o ExitOnForwardFailure=yes -N -L 30nn:127.0.0.1:30nn -o ServerAliveInterval=15 -i primary_key.pem ITZUSER@<myIPaddress>
```

**Windows only:** in a **second** PowerShell window you can test whether the local port is listening. `TcpTestSucceeded : True` means the tunnel is up:

Copy-paste text (use the site's Copy button):

```
Test-NetConnection 127.0.0.1 -Port 30nn
```

**Port already used on your laptop?** Keep the remote port `30nn` and forward to a different local port, for example `8080`:

Copy-paste text (use the site's Copy button):

```
ssh -o ExitOnForwardFailure=yes -N -L 8080:127.0.0.1:30nn -o ServerAliveInterval=15 -i primary_key.pem ITZUSER@<myIPaddress>
```

Then open `http://127.0.0.1:8080` instead.

#### Step 4 — T4 — The browser page is blank (all systems)

In Chrome press **F12**, open the **Console** tab, then press **Ctrl+Shift+R** (hard refresh). Fix the specific red JavaScript error. Do not regenerate the project.

A common cause is an import Bob generated that does not exist in your installed Carbon version, in `src/CreateOrder.jsx`:

- `Airplane` from `@carbon/icons-react`: use `Plane` instead (in the import and every usage).
- `Divider` from `@carbon/react`: it does not exist. Use `<hr className="cds--divider" />` instead (in every usage).

Ask Bob to fix it, without starting another server:

Copy-paste text (use the site's Copy button):

```
The React app for FLGHT4nn shows a blank page. Check every named import from @carbon/react and @carbon/icons-react in my project against the versions installed in node_modules and fix any that do not exist. Edit only my project in $HOME/flight4nn-frontend-apps/. Do not start another Vite server.
```

Refresh Chrome and confirm the Create Order screen appears.

> 💡 IBM Plex font `404` messages in the console are harmless and do not stop the page from rendering.

#### Step 5 — T5 — Final check (all systems)

Click through a few dropdowns and buttons to confirm the screen behaves. The page uses sample data only, so a working screen does not verify real IBM i data or end-to-end order processing.

### Lab 4 Wrap-Up

In this lab you analyzed a 5250 green screen and generated a modern React 18 + Vite app styled with IBM Carbon, running natively on IBM i PASE — in about 30 minutes. The natural next step is connecting the React front end to the real IBM i business logic and Db2 for i database via a REST or Web Services layer.

---

## Lab 5: Field Expansion: Add Total Flight Hours

*Source file: `docs/tracks/track-3.html`*

**Card summary on site:** Use Bob's *IBM i Developer mode* to plan the change first, then implement it — adding a new business field, *Total Flight Hours*, from the physical file all the way to the 5250 screen.

**Tags / modes shown on the card:** ~30 min · IBM i Developer mode · DDS + RPG

Add the field **Total Flight Hours** end-to-end through the Flight Maintenance application. You'll first give Bob the **standing rules**, ask it to **plan the whole change** with you, review that plan once, then execute it. The field names are fixed:

| Layer | Field Name | Definition |
|---|---|---|
| Database (PF) | `FLHRS` | 4P 0 (packed, 4 digits, 0 decimals) |
| Logical / RPG | `FHRS` | RENAME(FLHRS) |
| Screen (DDS) | `SFLHRS` | 4/0, input/output, after Mileage |

> **Before you begin:** In the Bob chat panel, verify that you are in **IBM i Developer** mode, set scope to **Library List (QSYS)**, and confirm `FLGHT4nn` is on the library list. You stay in Developer mode for the whole lab.

### 5.1 — Create a Custom Rule for Bob

Custom rules allow you to add personalized or organization-specific instructions to Bob's context window. Rather than pasting standing rules into chat every session, you can bake them permanently into the **IBM i Developer** mode so Bob always follows them. Follow these steps to add the rules through the UI.

#### Step 1

Click the **settings icon** at the top right of the Bob panel.

[Screenshot: Settings icon at the top right of the Bob panel]

#### Step 2

Click **Modes** on the left sidebar, then select **IBM i Developer**.

[Screenshot: Modes settings panel with IBM i Developer selected]

#### Step 3

Click the **pencil (edit) icon** in the top right to open the mode editor.

[Screenshot: IBM i Developer mode detail page with pencil edit icon highlighted]

#### Step 4

Scroll down to the **Custom Instructions** section and add the following prompt beneath the Interaction Guidelines. Then click **Save**.

Copy-paste text (use the site's Copy button):

```
## When a user asks to plan or implement code changes
- Make insert-only changes using apply_diff with surrounding context; do not use insert_content.
- When inserting, anchor the diff on the line ABOVE the insertion point and do not include trailing structural lines (DDS key "K ..." or record-format "R ..." lines) in the replacement — leave those lines untouched.
- When adding a fixed-form entry that mirrors an existing one (RPG I-spec, O-spec, or DDS field), copy the model line's EXACT column positions and change only the field name and value. Re-pad so numbers stay right-justified in their original columns and the data-type letter stays in its column. If the new field name is a different length than the model, adjust the padding so every downstream column is unchanged. Never eyeball the spacing.
- Preserve exact DDS column positions for field-definition entries (name, length, type). Keyword continuation lines like COLHDG only need to start after position 44 — do not fixate on their exact alignment.
- Preserve the existing OPM RPG fixed-column style.
- Do not add ALWNULL, do not use SQL ALTER TABLE, do not change the field to 5P 1.
- COLHDG belongs only in the physical file, never in the display file.
- Always show the diff and wait for my approval before saving; never compile until I say so.
```

[Screenshot: Edit IBM i Developer mode dialog showing custom instructions and Save button]

> ✅ Bob will now apply these rules automatically whenever **IBM i Developer** mode is used — no need to paste them at the start of each session.

### 5.2 — Explore the Flight Maintenance Screen

#### Step 1

Copy-paste text (use the site's Copy button):

```
Preview the display file FRS021DF from FLGHT4nn/QDDSSRCD and list every field on the Flight Maintenance screen, noting the input/output type of each and the screen-field naming convention (e.g. SFLGHT, SMILES, SSEATS, SPRICE). Do not modify anything.
```

Bob should preview the screen and list fields such as Flight Number, From/To City, Departure/Arrival Time, Mileage, Seats Available, and Ticket Price — and identify the `S`-prefix naming pattern (`SFLGHT`, `SMILES`, `SSEATS`, `SPRICE`).

#### Step 2

**Optional — see it live in Bob's 5250 terminal:** Open and sign on to the 5250 terminal in Bob by following **Lab 4 → 4.1** (steps 1 and 2), then run:

Copy-paste text (use the site's Copy button):

```
ADDLIBLE FLGHT4nn
CALL FLGHT4nn/FRS021
```

[Screenshot: Flight Maintenance screen in the Bob 5250 terminal — caption: Flight Maintenance screen before adding the new field]

> ⚠️ Exit the 5250 screen with **F3** before continuing.

### 5.3 — Plan the Change

> **Stay in IBM i Developer mode.** Here you ask Bob to plan the change *with* you first — reasoning through a step-by-step plan *without* writing, editing, saving, or compiling anything. This single prompt carries the full spec, and the execution steps that follow just reference the approved plan.

| Attribute | Value |
|---|---|
| Business meaning | Total Flight Hours |
| Database field | `FLHRS` — 4P 0 |
| Logical / RPG field | `FHRS RENAME(FLHRS)` |
| Screen field | `SFLHRS` — 4/0, input/output |
| Screen placement | Immediately after Mileage |
| Valid range | 0–9999 |

#### Step 1

Copy-paste text (use the site's Copy button):

```
Let's plan this change together first — do not write, edit, save, or compile any code; just produce the plan with me. Produce a step-by-step implementation plan to add "Total Flight Hours" to the Flight Maintenance application in FLGHT4nn.

Spec: database field FLHRS (4P 0); expose to RPG as FHRS RENAME(FLHRS); screen field SFLHRS (4 digits, 0 decimals, input/output) placed immediately after Mileage with the visible label "Flight Hours".

Base the plan on how the existing Mileage field flows today: FLIGHTS.MILEAGE → FLIGHTSZ.MILES → FRS021 → FRS021DF.SMILES. Mirror that exact path for the new field.

The plan must cover and bake in these constraints:
- FLGHT4nn/QDDSSRCF(FLIGHTS): add FLHRS 4P 0 with a COLHDG consistent with the existing PF DDS.
- FLGHT4nn/QDDSSRCF(FLIGHTSZ): add FHRS RENAME(FLHRS).
- FLGHT4nn/QDDSSRCD(FRS021DF): add input/output field SFLHRS with visible label "Flight Hours", CHECK(RZ) to match nearby numeric fields, no COLHDG, no overlap with existing fields/message/function-key areas.
- FLGHT4nn/QRPGSRC(FRS021): increase the FLIGHTSZ record length from 233 to 236 for the 3-byte packed field; add FHRS to the input spec at positions 234-236 — note FHRS is packed (4P 0, 3 bytes), so use the P data-type in column 43 of the I-spec, unlike the neighboring FMILES which is binary (B); after every successful CHAIN that loads an existing flight, explicitly move FHRS to SFLHRS; move SFLHRS to FHRS on add/update; include FHRS in the ADDFLT and UPDFLT output specs — mirror the exact column alignment of the neighboring FMILES O-spec entry so the end position stays right-justified; validate consistently with existing numeric screen fields.
- Build order at the end: CHGPF FLIGHTS, CRTLF FLIGHTSZ, CRTDSPF FRS021DF, CRTRPGPGM FRS021.

Only these four objects may change: FLIGHTS, FLIGHTSZ, FRS021DF, FRS021. Any other affected program is follow-up work only. Flag any other programs that use FLIGHTS or FLIGHTSZ as follow-up work only — do not include them in the plan's changes.
```

Bob should return a numbered plan mapping the existing Mileage path to the new field:

| Existing Mileage path | New Total Flight Hours path |
|---|---|
| `FLIGHTS.MILEAGE` | `FLIGHTS.FLHRS` |
| `FLIGHTSZ.MILES` | `FLIGHTSZ.FHRS` |
| `FRS021.FMILES` | `FRS021.FHRS` |
| `FRS021DF.SMILES` | `FRS021DF.SFLHRS` |

> ✅ **This is the checkpoint that matters.** Everything after this is execution. Before approving, confirm the plan touches only the four demo objects (`FLIGHTS`, `FLIGHTSZ`, `FRS021DF`, `FRS021`), uses `FLHRS`/`FHRS`/`SFLHRS` correctly, includes the 233→236 bump and the post-CHAIN `FHRS→SFLHRS` move, and lists any other program as follow-up only. When it's right, approve it (*"I approve this plan — let's implement it."*) and move on. The plan stays in the chat, which Bob keeps in context. *Optional: if you want a saved copy, ask Bob to write the plan to the IFS at `/home/ITZUSER/FLGHT4nn/plans`.*

### 5.4 — Implement the DDS Files

> **Still in IBM i Developer mode.** Implement the three DDS members first — the two database files and the screen. Bob shows a diff for each and waits for your approval before saving. No compiling yet.

#### Step 1

Copy-paste text (use the site's Copy button):

```
Execute the approved plan for the DDS members only, one at a time: (1) FLIGHTS, (2) FLIGHTSZ, (3) FRS021DF. For each, show the diff, wait for my approval, then save the source member only — do not compile. Follow the standing rules exactly.
```

As Bob works through each member, quickly confirm:

- **FLIGHTS**: `FLHRS 4P 0` with `COLHDG`; the `K FLIGH00001` key line untouched; existing keys/fields unchanged.
- **FLIGHTSZ**: `FHRS RENAME(FLHRS)` after `MILES`; the `K FLGHTN` key line untouched.
- **FRS021DF**: `SFLHRS` 4/0 input/output after Mileage; label "Flight Hours"; `CHECK(RZ)` present; **no** `COLHDG`; no overlap with existing fields.

> ✅ Approve each diff as it's correct (*"Approved — save this member, don't compile."*). Proceed when all three DDS members are saved. No compilation yet.

### 5.5 — Implement the RPG Program

> **Now the RPG program.** `FRS021` is fixed-form OPM RPG and the most alignment-sensitive member, so implement it in **three smaller diffs** rather than one big one. Approve each before moving to the next. Still no compiling.

#### Step 1 — File & input specs

(record length + the packed input field):

Copy-paste text (use the site's Copy button):

```
Apply just the F-spec and I-spec changes to FLGHT4nn/QRPGSRC(FRS021): increase the FLIGHTSZ record length from 233 to 236, and add the FHRS input-spec entry at positions 234-236 using data-type P (packed) in column 43, mirroring the exact column alignment of the neighboring FMILES entry. Show the diff and wait for my approval; do not compile.
```

Confirm: F-spec now reads `236`; new I-spec line is `FHRS` at 234-236 with `P` in the data-type column (not `B`).

#### Step 2 — Calculation specs

(screen ⇄ database moves + validation):

Copy-paste text (use the site's Copy button):

```
Now apply just the C-spec changes to FRS021: after every successful CHAIN that loads an existing flight, move FHRS to SFLHRS; move SFLHRS to FHRS on both the add and update paths (mirroring the existing Z-ADD SMILES/FMILES lines); and add an SFLHRS validation consistent with the SMILES check using the next free indicator. Show the diff and wait for my approval; do not compile.
```

Confirm: `FHRS→SFLHRS` on retrieve; `SFLHRS→FHRS` on add and update; validation mirrors the Mileage check.

#### Step 3 — Output specs

(the alignment-sensitive part):

Copy-paste text (use the site's Copy button):

```
Finally apply just the O-spec changes to FRS021: add FHRS to both the ADDFLT and UPDFLT output records. Copy the exact column positions of the neighboring FMILES O-spec line and change only the field name and end position — the end position must stay right-justified in the same columns, with the packed data-type letter in the same column as FMILES's B. Do not eyeball the spacing. Show the diff and wait for my approval; do not compile.
```

> ⚠️ **Alignment matters here.** OPM RPG O-spec end positions are column-sensitive. If Bob mis-pads, the compiler reads the wrong end position (e.g. 238 instead of 236) and fails. Verify `FHRS`'s end position lines up in the same columns as `FMILES`'s `233` before approving.

> ✅ Approve each of the three diffs as it's correct. Proceed when all of `FRS021` is saved. No compilation yet.

### 5.6 — Build the Direct Demo Path

#### Step 1

Copy-paste text (use the site's Copy button):

```
Build only the four demo objects in order: (1) apply DDS for FLIGHTS, (2) rebuild FLIGHTSZ, (3) compile FRS021DF, (4) compile FRS021. Use the correct IBM i command for each source type. If one fails, stop, report the compile error briefly, and wait for my direction. Do not touch unrelated programs.
```

Expected commands:

Copy-paste text (use the site's Copy button):

```
CHGPF FILE(FLGHT4nn/FLIGHTS) SRCFILE(FLGHT4nn/QDDSSRCF) SRCMBR(FLIGHTS)
CRTLF FILE(FLGHT4nn/FLIGHTSZ) SRCFILE(FLGHT4nn/QDDSSRCF) SRCMBR(FLIGHTSZ)
CRTDSPF FILE(FLGHT4nn/FRS021DF) SRCFILE(FLGHT4nn/QDDSSRCD) SRCMBR(FRS021DF)
CRTRPGPGM PGM(FLGHT4nn/FRS021) SRCFILE(FLGHT4nn/QRPGSRC) SRCMBR(FRS021) REPLACE(*YES)
```

If a compile **fails**, keep Bob scoped to the four objects: *"Explain the direct cause and propose the smallest correction limited to the four demo objects. Do not modify anything yet."* If the fix is an OPM RPG column-alignment issue, remind Bob to copy the model line's exact columns rather than counting by eye.

> ⚠️ If a program like `FRS003`, `FRS413`, or `BFLGHT` is also affected, record it as follow-up work — do not update or compile it here.

### 5.7 — Validate the Result

#### Step 1

Copy-paste text (use the site's Copy button):

```
Validate the completed change: confirm FLHRS exists in FLGHT4nn/FLIGHTS, FHRS is available through FLIGHTSZ, SFLHRS appears immediately after Mileage in the FRS021DF Previewer, FRS021 compiled, and FRS021DF has no COLHDG. Finish with a one-line end-to-end field mapping and list any additional impacted programs as follow-up. Do not modify anything.
```

Bob should confirm the complete path end-to-end:

| Layer | Object |
|---|---|
| Database | `FLIGHTS.FLHRS` |
| Logical file | `FLIGHTSZ.FHRS` |
| RPG program | `FRS021` |
| Screen | `FRS021DF.SFLHRS` |

[Screenshot: New Flight Hours field visible on the Flight Maintenance screen — caption: The new Total Flight Hours field visible on the Flight Maintenance screen]

#### Step 2

Repeat step **5.2** (and optionally the 5250 view in Bob's 5250 terminal — see **Lab 4 → 4.1**) — you should now see the new **Flight Hours** field on the flight schedule screen! 🎉

### Lab 5 Wrap-Up

In this lab you added a new business field — Total Flight Hours — end-to-end through the Flight Maintenance application, from the physical file through the logical file, RPG program, and 5250 display file. Bob planned the change with you first, then implemented each layer with diff-level precision.

---

## Lab 6: Database Optimization

*Source file: `docs/tracks/track-4.html`*

**Card summary on site:** Review a complex SQL query written by a junior developer, validate and correct it with Bob, analyze performance bottlenecks, and apply the Index Advisor workflow to improve query efficiency.

**Tags / modes shown on the card:** ~15 min · IBM i Database mode · Index Advisor workflow

Use Bob's IBM i Database mode to review, correct, and optimize a Db2 for i SQL query — without needing deep expertise in query optimization, Visual Explain, or Index Advisor internals.

### 6.1 — Switch to IBM i Database Mode

#### Step 1

In the Bob chat panel, use the mode selector to switch to **IBM i Database** mode.

### 6.2 — Review the Query with Bob

#### Step 1

Type `/review_SQL` first so it is highlighted in the Bob chat, then paste the query below.

[Screenshot: /review_SQL command typed in Bob chat — caption: Type /review_SQL in the Bob chat to trigger the SQL review slash command]

Copy-paste text (use the site's Copy button):

```
SELECT
    f.FLIGH00001                                    AS FLIGHT_NUMBER,
    f.DEPARTURE                                     AS FROM_CITY,
    f.ARRIVAL                                       AS TO_CITY,
    f.AIRLINES                                      AS AIRLINE,
    f.DAY_O00001                                    AS DAY_OF_WEEK,
    f.DEPAR00002                                    AS DEPARTURE_TIME,
    f.ARRIV00002                                    AS ARRIVAL_TIME,
    f.MILEAGE,
    f.TICKE00001                                    AS TICKET_PRICE,
    f.SEATS00001                                    AS SEATS_AVAILABLE,
    ag.AGENT_NAME,
    COUNT(DISTINCT o.CUSTO00001)                    AS UNIQUE_CUSTOMERS,
    SUM(o.TICKE00001)                               AS TOTAL_TICKETS_SOLD,
    SUM(CASE WHEN o.CLASS = 'F' THEN o.TICKE00001 ELSE 0 END) AS FIRST_CLASS_TICKETS,
    SUM(CASE WHEN o.CLASS = 'B' THEN o.TICKE00001 ELSE 0 END) AS BUSINESS_TICKETS,
    SUM(CASE WHEN o.CLASS = 'E' THEN o.TICKE00001 ELSE 0 END) AS ECONOMY_TICKETS,
    MIN(o.DEPAR00001)                               AS EARLIEST_BOOKING_DATE,
    MAX(o.DEPAR00001)                               AS LATEST_BOOKING_DATE
FROM FLGHT4nn/FLIGHTS       f
JOIN FLGHT4nn/ORDERS        o  ON o.FLIGH00001  = f.FLIGH00001
JOIN FLGHT4nn/AGENTS        ag ON ag.AGENT_NO   = o.AGENT_NO
LEFT JOIN FLGHT4nn/CUSTOMERS c  ON c.CUSTO00001  = o.CUSTO00001
WHERE o.DEPAR00001 >= TIMESTAMP('2004-02-08-00.00.00')
  AND o.DEPAR00001 <  TIMESTAMP('2004-02-11-00.00.00')
GROUP BY
    f.FLIGH00001, f.DEPARTURE, f.ARRIVAL, f.AIRLINES,
    f.DAY_O00001, f.DEPAR00002, f.ARRIV00002,
    f.MILEAGE, f.TICKE00001, f.SEATS00001, ag.AGENT_NAME
ORDER BY
    o.DEPAR00001,
    f.FLIGH00001
FETCH FIRST 100 ROWS ONLY;
```

> 💡 **Intentional issue to spot:** `o.DEPAR00001` appears in the `ORDER BY` but not in the `GROUP BY` clause — logically incorrect on strict SQL engines. Bob's `/review_SQL` should flag this along with any other issues.

Bob may inspect the connected IBM i catalog to verify names and data types. Exact results may vary, but expect findings such as:

- ❌ `ORDER BY o.DEPAR00001` uses a non-grouped, non-aggregated column and may cause SQL0122. Bob may replace it with `MIN(o.DEPAR00001)`.
- ⚠️ The `LEFT JOIN` to `CUSTOMERS` is unused and can be removed.
- ⚠️ `o.DEPAR00001` is `DEPARTURE_DATE`, so the booking-date aliases are misleading.
- ⚠️ `TICKET_PRICE` is stored as `VARCHAR(22)`, which requires validation before numeric calculations.
- ✅ The `CASE`-based class breakdown is a clear, set-based approach.
- ✅ `FETCH FIRST 100 ROWS ONLY` is a useful testing safeguard.
- 💡 Bob may recommend using descriptive SQL column names instead of generated IBM i system names.

### 6.3 — (Optional) Explain the Performance Characteristics

#### Step 1

Copy-paste text (use the site's Copy button):

```
Is any table a performance bottleneck and why?
```

Bob should identify that:

- ✅ `ORDERS` is the largest table involved in the query.
- ✅ The query filters on `DEPARTURE_DATE`.
- ✅ Only a small fraction of rows qualify for the selected date range.
- 💡 The date-range predicate is highly selective and a strong candidate for index optimization.

> 💡 This step is informational and may vary slightly depending on the optimizer and statistics available in your environment.

### 6.4 — Run the Index Advisor Workflow

#### Step 1

Still in IBM i Database mode, click the **workflow icon** at the top of the Bob panel. When the workflow options appear, select **Library List** as the scope first, then choose **SQL Index Strategy Advisor**. When prompted, use these settings:

[Screenshot: Workflows icon in Bob IDE — caption: Click the workflows icon at the top of the Bob panel]

| Setting | Value |
|---|---|
| Data Source | Capture New Performance Data |
| Capture Method | `DUMP_PLAN_CACHE_TOPN` |
| Output Library | `FLGHT4nn` |
| Output Object Name | `FLGHT4nnP` (short, unique to your number) |
| Top N Queries | 20 |
| Top N Category | Runtime |

> ⚠️ **Only create indexes in your assigned schema.** Bob may discover similar recommendations across multiple FLGHT4nn schemas — only apply the index for your own. When Bob gives the suggested indexes, ask: *"Apply the highest-priority index only for FLGHT4nn"*

#### Step 2

The workflow may:

- ✅ Capture and analyze SQL performance data.
- ✅ Examine plan cache information.
- ✅ Review Index Advisor recommendations.
- ✅ Examine any temporary index activity (MTIs).
- ✅ Identify candidate permanent indexes.
- ✅ Generate `CREATE INDEX` statements.
- ✅ Explain the expected performance benefit of each index.

**Expected outcome** — recommendations may vary slightly depending on optimizer behavior, existing plan cache contents, and system state. Most attendees should receive recommendations similar to:

Copy-paste text (use the site's Copy button):

```
CREATE INDEX FLGHT4nn.ORDERS_IDX_DEPDT_FLT
    ON FLGHT4nn.ORDERS (
        DEPARTURE_DATE,
        FLIGHT_NUMBER
    );
```

or:

Copy-paste text (use the site's Copy button):

```
CREATE INDEX FLGHT4nn.ORDERS_IDX_AGT_DEP
    ON FLGHT4nn.ORDERS (
        AGENT_NO,
        DEPARTURE_DATE
    );
```

For this lab, review and create the highest-priority recommendation for your assigned schema — typically the index starting with `(DEPARTURE_DATE, FLIGHT_NUMBER)`. This index directly supports the query's selective date-range predicate and is generally the most impactful recommendation.

> ✅ **You've reviewed, corrected, analyzed, and optimized a Db2 for i SQL statement** using Bob's guided Index Advisor workflow — without needing deep expertise in query optimization, Visual Explain, or Index Advisor internals.

### Lab 6 Wrap-Up

In this lab you reviewed, corrected, and optimized a Db2 for i SQL query using Bob's IBM i Database mode and the guided Index Advisor workflow — identifying a grouping error, removing an unused join, and creating a targeted index to improve query performance.

---

## Lab 7: RPGUnit Test Planning & Implementation

*Source file: `docs/tracks/track-6.html`*

**Card summary on site:** Use Bob's guided RPGUnit workflows to build a structured test plan for an IBM i program, then implement and run the test suites — without writing test boilerplate by hand.

**Tags / modes shown on the card:** ~20 min · IBM i Developer mode · RPGUnit workflows

Two workflows work together in sequence:

- **RPGUnit Test Plan Creation** — analyzes exported procedures, generates Templates, Modules, Test Suites, and Test Utilities documents.
- **RPGUnit Test Suite Implementation** — reads those documents, writes RPGUnit source members, runs the suites, and iterates until tests pass.

### 7.1 — Prerequisites — Install RPGUnit

#### Step 1 — Verify the IBM i Testing extension

The **IBM i Testing** extension is included in the **IBM Bob Premium Package for i** installed during Setup. Open the Extensions panel (`Cmd+Shift+X` / `Ctrl+Shift+X`), search for **"IBM i Testing"**, and confirm it shows as *Installed*. If it is not installed, click **Install** now.

#### Step 2 — Install RPGUnit to IBM i

Ensure you are still connected to your IBM i. In the IBM i panel, right-click your connection (named whatever you chose during Environment Setup — e.g. **FA-Bobathon-2**) and open its settings. Navigate to the **Components** tab → **Add Component** → select **RPGUnit** → **Install**.

[Screenshot: Code for IBM i connection settings gear icon — caption: Open connection settings with the gear icon at the bottom of the screen]

[Screenshot: Components tab in Code for IBM i connection settings — caption: Navigate to the Components tab]

[Screenshot: Add Component option in the Components tab — caption: Click Add Component and select RPGUnit]

[Screenshot: RPGUnit installation confirmation — caption: Click Install to install RPGUnit to your IBM i]

#### Step 3 — Update your library list

Add `RPGUNIT` and `QDEVTOOLS` to your User Library List the same way you added your own library during Environment Setup — navigate to the **User Library List** section in the Code for IBM i extension, click the **+** icon, type the library name, and press **Enter**. Your list should include `FLGHT4nn`, `RPGUNIT`, and `QDEVTOOLS`.

[Screenshot: User Library List showing FLGHT4nn, RPGUNIT, and QDEVTOOLS — caption: User Library List with FLGHT4nn, RPGUNIT, and QDEVTOOLS added]

### 7.2 — Create the CUSTCHK Source Member

#### Step 1

Create a clean, standalone SQLRPGLE module — the ideal target for RPGUnit. In the Object Browser, find the `QRPGLESRC` folder in your `FLGHT4nn` library. Right-click → **New Member**.

[Screenshot: New member dialog in Code for IBM i — caption: Right-click QRPGLESRC → New Member]

#### Step 2

Enter the name **`CUSTCHK.SQLRPGLE`** and confirm. Paste the following source into the new member and save with **Ctrl/Cmd + S**:

Copy-paste text (use the site's Copy button):

```
**free
ctl-opt nomain;

dcl-proc checkCustomerExists export;
  dcl-pi *n ind;
    custId packed(9:0) const;
  end-pi;

  dcl-s rowCount int(10);

  exec sql
    select count(*)
      into :rowCount
      from CUSTOMRZ
      where CUSTNO = :custId;

  return (SQLCODE = 0 and rowCount > 0);
end-proc;
```

### 7.3 — Run the RPGUnit Test Plan Creation Workflow

Click the **workflow icon** at the top of the Bob panel and choose **RPGUnit Test Plan Creation** in your library list.

[Screenshot: Workflows icon — caption: Workflows icon at the top of the Bob panel]

#### Step 1

Click **Get Started** and select your library `FLGHT4nn`.

#### Step 2

When prompted for the IFS project directory, enter a path unique to your library number, e.g. `/home/<user>/flght4nn`.

#### Step 3

If this is your first time, tell Bob to **create a new test plan** when asked. Select the **default recommended path** for the goal. Let Bob locate testable files automatically — it should find `CUSTCHK.SQLRPGLE` as the only suitable candidate. Select the exported procedure and proceed. Choose to **validate the environment**.

#### Step 4

If prompted to install **RPGUnit**, click **Install** and add it to your library list when asked. Do the same for **QDEVTOOLS** if prompted.

> 💡 If Bob asks to run the RPGUnit Test Plan Creation workflow again at any point, select **No thanks**.

> Bob will write the test plan documents and store them in the IFS directory you specified. At the bottom of the chat panel, review the files it created — these Markdown documents will be used in 7.4.

### 7.4 — Run the RPGUnit Test Suite Implementation Workflow

#### Step 1

Click the **workflow icon** at the top of the Bob panel and choose **RPGUnit Test Suite Implementation** in your library list. Click **Proceed** (the test plan from 7.3 is already ready).

#### Step 2

Select your library `FLGHT4nn`.

#### Step 3

Enter the same IFS project directory used in 7.3. Confirm the path to the test suites — Bob should pre-fill the correct default.

#### Step 4

Choose to **validate the environment**. If Bob prompts to download RPGUnit again, click **Install**, then **Cancel** on the follow-up popup that asks to delete the existing version. Bob will generate the test source members, run the suites, and iterate until the new tests pass or Bob discovers an error in the source code.

[Screenshot: Tests passing in the IBM i Testing panel — caption: Test results appear in the Test Results tab at the bottom of the screen]

> 💡 If any tests fail, ask Bob to explain the failure and help fix it.

> ✅ **You've used Bob's guided workflows to go from untested legacy RPG to a structured, executed RPGUnit test suite** — without writing test boilerplate by hand.

### Lab 7 Wrap-Up

In this lab you used Bob's guided RPGUnit workflows to go from untested legacy RPG to a structured, executed test suite — creating a test plan, generating RPGUnit source members, running the suites, and iterating until tests passed. No test boilerplate written by hand.

---

### Appendix A: FLIGHT400 application quick reference (from FLIGHT400-GUIDE.md)

### 1 · How to Use the Application

#### Launch

From a 5250 session:

```
GO FLGHT400/FRSMAIN
```

---

#### Main Menu Options

| Option | Function |
|--------|----------|
| **1** | Create a New Reservation |
| **2** | Update an existing Reservation |
| **3** | Inquire on an existing Reservation |
| **4** | Delete an existing Reservation |
| **5** | Fax Reservation Information |
| **10** | Flight Reservation System Maintenance |
| **20** | Reservation System Reports |
| **90** | Signoff |

---

#### Step 1 — Logon Screen (all options call this first)

| Field | Value |
|-------|-------|
| **Agent Name** | `Julia` (or any name from the table below) |
| **Password** | `mercury` (same for all agents) |

Press **F10=LOGON** to continue. Use **F4** to pop up the agent selection list.

##### Valid Agents

| Agent # | Name |
|---------|------|
| 2 | Julia |
| 3 | Mary |
| 4 | Alex |
| 5 | Debby |
| 6 | Amanda |
| 7 | Sharon |
| 8 | Suzanne |
| 9 | Helen |
| 10 | Terry |
| 11 | Mark |
| 12 | Richard |
| 14 | Dan |
| 15 | Mike |
| 16 | Paula |
| 17 | Amy |

> Agent 1 has a blank name — skip it.
> All passwords are **`mercury`**.

---

#### Step 2 — Create Order Screen (Option 1)

The screen is split into two panels.

##### Left — Flight Information

| Field | What to enter | Prompt key |
|-------|--------------|------------|
| **From City** | `Albany` | **F4** — From City list |
| **To City** | `Albuquerque` | **F5** — To City list |
| **Date of Flight** | A Monday date, e.g. `07 14 2025` (MM DD YYYY) | — |

After entering From/To cities press **F6=Flights** to pick a flight from the list.

##### Sample Flights (Albany → Albuquerque, Mondays, Airline AMA)

| Flight # | Departs | Arrives | Price |
|----------|---------|---------|-------|
| **1100001** | 09:01 AM | 03:01 PM | $169 |
| 1200002 | 09:03 AM | 11:03 AM | $179 |
| 1500005 | 12:55 PM | 02:55 PM | $299 |

##### Right — Ticket Order Information

| Field | What to enter | Prompt key |
|-------|--------------|------------|
| **Customer** | `Brandle, Jimmy` | **F7** — Customer list |
| **Class of Service** | Enter `Y` in **one** field only: First / Business / Economy | — |
| **Number of Tickets** | `1` | — |

##### Sample Customers

| Customer # | Name |
|-----------|------|
| 1 | Brandle, Jimmy |
| 2 | Ethington, Jaclyn |
| 3 | Efflandt, Francisco |
| 4 | Elston, Maurice |
| 5 | Kling, Urbin |

Press **F10** to submit → a **confirmation window** appears → confirm to create the order.

---

#### Function Keys (Order Screen)

| Key | Action |
|-----|--------|
| F2 | Refresh / clear the screen |
| F4 | Prompt — From City list |
| F5 | Prompt — To City list |
| F6 | Prompt — Flights list |
| F7 | Prompt — Customer list |
| F10 | Submit the order |
| F3/F12 | Exit / Cancel |

---

### 2 · Error Handling — Missing Compiled Programs

#### Symptom

When navigating the app (pressing a prompt key or confirming an order) you get:

```
RPG0211 — Cannot resolve to object FRS402.
          Type and Subtype X'0201' Authority X'0000'.
```

`X'0201'` is the IBM i internal type code for `*PGM`. The message means the called program **object does not exist** in the library — the source is present but was never compiled.

---

#### How to Diagnose with Bob

1. **Copy the full error message** from the 5250 session (e.g. `RPG0211 — Cannot resolve to object FRS402`).
2. **Paste it into the Bob chat** and ask:

   > *"I'm getting `RPG0211 Cannot resolve to object FRS402` when running the Flight Reservation app. What is missing and how do I fix it?"*

3. Bob will:
   - Identify that `FRS402` (and any other `FRSxxx` programs) are missing `*PGM` objects in `FLGHT400`.
   - Locate the corresponding source member in `FLGHT400/QRPGSRC`.
   - Compile the missing program directly using `CRTRPGPGM`.

---

#### Programs Found Missing in This Deployment

Seven programs had source code but no compiled `*PGM` object. All were fixed in two rounds:

##### Round 1 — discovered when pressing F4/F6/F7 prompts on the Create Order screen

| Program | Description | Called by | Fixed |
|---------|-------------|-----------|-------|
| `FRS401` | Select Agent Name from List | `FRS000` (F4 on Logon) | ✅ |
| `FRS402` | Select From City from List | `FRS001` (F4 on Order screen) | ✅ |
| `FRS408` | Select Customer from List of Orders | `FRS009` (Update/Delete flow) | ✅ |

> **Why `FRS001` and `FRS009` appeared to fail:** they were compiled, but crashed immediately when calling a missing sub-program. Always trace the RPG0211 object name — *that* is the thing to compile, not the caller.

##### Round 2 — discovered when using menu options 2, 3, 4 and Maintenance

| Program | Description | Called by | Fixed |
|---------|-------------|-----------|-------|
| `FRS003` | Display (Inquire) an Order | `FRS009` (option 3 flow) | ✅ |
| `FRS004` | Delete an Order | `FRS009` (option 4 flow) | ✅ |
| `FRS021` | Flight Schedule Maintenance | `FRSMANT` menu (option 10) | ✅ |
| `FRS024` | Customers Table Maintenance | `FRSMANT` menu (option 10) | ✅ |

---

#### Quick Check — Full Program Inventory

Ask Bob to check what's missing.  Bob will use the appropriate tool and run this SQL query to see every `FRS*` program compiled in `FLGHT400`:

```sql
SELECT OBJNAME, OBJTEXT
FROM TABLE(QSYS2.OBJECT_STATISTICS('FLGHT400','*PGM','FRS*'))
ORDER BY OBJNAME
```

##### Expected output — 27 programs

```
FRS000    Flights Reservation System Logon
FRS001    Flight Reservation data entry - new order 2004
FRS001CL  Flight Reservation data entry - new order (CL wrapper)
FRS001T   Flight Reservation data entry - new order 2004
FRS001U   Flight Reservation data entry - new order 2004
FRS002    Flight Reservation data entry - update order
FRS003    Flight Reservation - display order
FRS004    Flight Reservation - delete order
FRS005    Flight Reservation - FAX order
FRS009    Flight Reservation - Select Order
FRS010    Flight Reservation - Select Order
FRS021    Flight Maintenance - Flight Schedule
FRS022    Flight Maintenance - Flight CITY Table
FRS023    Flight Maintenance - Agents Table
FRS024    Flight Maintenance - Customers Table
FRS401    Select Agent from List
FRS402    Select From City from List
FRS403    Select To City from List
FRS404    Select Flights from List
FRS405    Select Customer from List
FRS406    Order Confirmation Window
FRS407    Select by Order Date from List of Orders
FRS408    Select Customer from List of Orders
FRS409    Order Modification Confirmation Window
FRS410    Order Removed Confirmation Window
FRS411CL  FAX confirmation window
FRS413    Select Flights from List - all Flights
```

If any row is missing, find the source member in `FLGHT400/QRPGSRC` and ask Bob to compile it:

```
"FRS003 is missing from FLGHT400. Please compile it from FLGHT400/QRPGSRC."
```

Bob will run the `CRTRPGPGM` command and confirm the result.

---

#### Source Members in FLGHT400/QRPGSRC — What to Compile vs What to Skip

Some source members are **alternates or variants** not intended to be compiled as the active program:

| Member | Notes |
|--------|-------|
| `FRS001X` | Older variant of FRS001 — skip |
| `FRS001U2` | UDS variant of FRS001U — skip |
| `FRS401B` | Old version of FRS401 (no reposition) — skip |
| `FRS402B` | Old version of FRS402 (no reposition) — skip |
| `FRS404B` | Alternate version of FRS404 — skip |
| `FRS411` | OPM RPG stub example only — skip |

These are kept for reference/history. Do **not** compile them over the active programs.
