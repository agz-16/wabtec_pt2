# Lab: RPGUnit Test Planning & Implementation

**Time:** ~20 min  **Mode:** IBM i Developer mode  **Tools:** Bob RPGUnit workflows

Use Bob's guided RPGUnit workflows to build a structured test plan for an IBM i program, then implement and run the test suites — without writing test boilerplate by hand.

Two workflows work together in sequence:

- **RPGUnit Test Plan Creation** — analyzes exported procedures, generates Templates, Modules, Test Suites, and Test Utilities documents.
- **RPGUnit Test Suite Implementation** — reads those documents, writes RPGUnit source members, runs the suites, and iterates until tests pass.

> **Note on `nn`:** Throughout this lab, `nn` stands for your two-digit attendee number. For example, if your library is `FLGHT405`, then `FLGHT4nn` means `FLGHT405`.

---

## Part 1 — Prerequisites: Install RPGUnit

### Step 1: Verify the IBM i Testing extension

**Why:** RPGUnit is the IBM i unit-testing framework. The **IBM i Testing** extension is what lets VS Code/Bob discover, run, and display RPGUnit tests, so it must be present before anything else in this lab will work.

The extension is included in the **IBM Bob Premium Package for i** installed during Setup. Open the Extensions panel (`Cmd+Shift+X` / `Ctrl+Shift+X`), search for **"IBM i Testing"**, and confirm it shows as *Installed*. If it is not installed, click **Install** now.

### Step 2: Install RPGUnit to IBM i

**Why:** The extension only provides the VS Code side. The RPGUnit framework itself (the `RPGUNIT` library of programs and commands) has to be installed on your IBM i so that test suites can be compiled and run there. Installing it from the connection settings does this for you.

Make sure you are still connected to your IBM i.

1. **Hover** over your IBM i connection name in the status bar at the bottom of the screen (named whatever you chose during Environment Setup — e.g. **FA-Bobathon-2**). A menu will appear. **Do not right-click it.**
2. From that menu, choose **Settings**.

   ![Hover over the connection name in the bottom status bar](img/components-1.png)
   *Hover over your connection name at the bottom of the screen to open its menu, then choose Settings.*

3. In the settings page that opens, click the **Components** tab.

   ![Connection settings page with the Components tab indicated](img/components-2.png)
   *Select the Components tab at the top of the settings page.*

4. Under **IBM i Testing**, look for **RPGUnit** — it will show as *NotInstalled*. Click **Install component**.

   ![Components tab showing RPGUnit as NotInstalled and the Install component button](img/components-3.png)
   *RPGUnit is listed under IBM i Testing. Click Install component.*

5. Check **RPGUnit** in the list and click **OK**.

   ![Install component dialog with RPGUnit selected](img/components-4.png)
   *Select RPGUnit and click OK to install it to your IBM i.*

<!-- TODO (author): add instructions for what to do if RPGUnit does not show up under IBM i Testing. -->

### Step 3: Update your library list

**Why:** IBM i finds programs and commands through the library list. `RPGUNIT` must be on it so test suites can be compiled and run, and `QDEVTOOLS` is needed for code coverage reporting. Without them, the workflows' environment validation will fail later.

Add `RPGUNIT` and `QDEVTOOLS` to your User Library List the same way you added your own library during Environment Setup — navigate to the **User Library List** section in the Code for IBM i extension, click the **+** icon, type the library name, and press **Enter**. Your list should include `FLGHT4nn`, `RPGUNIT`, and `QDEVTOOLS`.

![User Library List showing FLGHT4nn, RPGUNIT, and QDEVTOOLS](img/testing-libraries.png)
*User Library List with FLGHT4nn, RPGUNIT, and QDEVTOOLS added.*

---

## Part 2 — Create the CUSTCHK Source Member

### Step 1: Create a new member

Create a clean, standalone SQLRPGLE module — the ideal target for RPGUnit. In the Object Browser, find the `QRPGLESRC` folder in your `FLGHT4nn` library. To find it quickly, click the **magnifying glass** in the Object Browser and search for `QRPGLESRC`. Right-click the folder → **New Member**.

![New member dialog in Code for IBM i](img/add-member.png)
*Right-click QRPGLESRC → New Member.*

### Step 2: Add the source

Enter the name **`CUSTCHK.SQLRPGLE`** and confirm. Paste the following source into the new member and save with **Ctrl/Cmd + S**.

**What this code does:**

- `ctl-opt nomain` — the module has no main program logic; it only supplies procedures that other programs (or test suites) can call.
- `checkCustomerExists ... export` — the procedure is exported, which makes it callable from outside the module. Bob's test plan workflow looks for exported procedures, so this is what makes the module testable.
- It takes a customer number (`custId`) and runs a `select count(*)` against the `CUSTOMRZ` table.
- It returns `*ON` only if the SQL succeeded (`SQLCODE = 0`) **and** at least one matching row exists; otherwise it returns `*OFF`.

```rpgle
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

---

## Part 3 — Run the RPGUnit Test Plan Creation Workflow

**What this workflow does:** Before any test code is written, Bob analyzes your source and produces a *test plan* — a set of Markdown documents describing the module, the procedures to test, and the test cases to write. You review and approve each decision through the prompts below, so nothing is generated blindly. Part 4 turns this plan into real RPGUnit code.

Click the **workflow icon** at the top of the Bob panel and choose **RPGUnit Test Plan Creation**.

![Workflows icon](img/workflows-icon.png)
*Workflows icon at the top of the Bob panel.*

Click **Get Started**, then make the following selections as Bob prompts you:

| Prompt | Selection |
|---|---|
| Library | `FLGHT4nn` |
| IFS Project Directory | Leave as default (`/home/ITZUSER/FLGHT4nn`) |
| Test Plan Setup | **No, create a new one** |
| Create Test Plan | Leave as default |

### Step 1: Define the goal

Leave the recommended goal, **Document New Module and Test Suite**, selected and click **Proceed**. This option combines the two actions below it — documenting the module (what procedures it exposes) and documenting a test suite (what tests to run against them) — and is the best choice when starting from scratch. The other options are for updating documents you already have.

![Define Goal prompt with the recommended option selected](img/plan-01-define-goal.png)
*Define Goal — keep the recommended option.*

### Step 2: Locate and select the testable file

Keep **Locate (Recommended)** so Bob searches your library for testable `RPGLE`/`SQLRPGLE` members automatically, and click **Proceed**. (**Manual** is only needed if you want to pick files yourself.)

![Locate Testable Files prompt with Locate selected](img/plan-02-locate-testable-files.png)
*Locate Testable Files — keep Locate (Recommended).*

Bob should find `CUSTCHK.SQLRPGLE` as the only suitable candidate — it is the only member in your library with an exported procedure, which is why the count reads "1 procedure(s)". Leave it checked and click **Proceed**.

![Select Testable Files showing CUSTCHK.SQLRPGLE](img/plan-03-select-testable-files.png)
*Select Testable Files — CUSTCHK.SQLRPGLE (1 procedure).*

### Step 3: Select the exported procedure

A single module can export many procedures. This step lets you choose which ones the test plan should cover. Leave `checkCustomerExists` checked and click **Proceed**.

![Procedure selection showing checkCustomerExists](img/plan-04-select-procedure.png)
*Select the exported procedure checkCustomerExists.*

Then choose **Open Module Template**, review the file, and click **Proceed**. The module template is Bob's draft description of the module and its procedures (parameters, return value, behavior). Reviewing it lets you confirm Bob understood the code correctly before it plans tests based on it.

### Step 4: Validate the environment

Bob checks that the libraries exist and are on your library list. `RPGUNIT` is required to compile and run RPGUnit test suites, and `QDEVTOOLS` is required for code coverage reporting. This is recommended even at the planning stage because existing test suites may be run if they exist. Leave both libraries checked and click **Proceed**.

![Validate Environment prompt with RPGUNIT and QDEVTOOLS checked](img/plan-05-validate-environment.png)
*Validate RPGUNIT and QDEVTOOLS.*

If prompted to install **RPGUnit**, click **Install** and add it to your library list when asked. Do the same for **QDEVTOOLS** if prompted.

### Step 5: Generate the test plan documents

Click **Proceed** to launch the subtask that generates the test plan documents. Bob runs this as a separate subtask, so you will see it inspect your source, list the existing test suites, and write the Markdown plan files into the IFS project directory. This can take a few minutes and may ask for approvals along the way.

![Ready to Generate Test Plan Documents prompt](img/plan-06-generate-test-plan.png)
*Ready to Generate Test Plan Documents — click Proceed.*

> 💡 **Speed things up:** You can reduce the number of approvals Bob asks for. Click **Permissions** at the bottom of the chat panel and enable **Auto-approve** (with the Read, Edit, Execute, and other permissions checked). Permissions granted here apply only to this task.
>
> ![Auto-approve Permissions menu](img/plan-07-auto-approve-permissions.png)
> *Auto-approve Permissions menu at the bottom of the Bob panel.*

> 💡 If Bob asks to run the RPGUnit Test Plan Creation workflow again at any point, select **No thanks**.

When Bob finishes, open the test plan documents it created. They are stored in the IFS directory you specified, and you will use them in Part 4. It is worth skimming them now: they describe the tests Bob intends to write in Part 4.

---

## Part 4 — Run the RPGUnit Test Suite Implementation Workflow

**What this workflow does:** It reads the test plan documents from Part 3 and turns them into actual RPGUnit test source members. It then compiles them, runs them on your IBM i, and fixes problems until the tests pass or it finds a bug in the original source.

Click the **workflow icon** at the top of the Bob panel and choose **RPGUnit Test Suite Implementation**. Click **Proceed** (the test plan from Part 3 is already ready). The screen's **Go To "Create RPGUnit Test Plan" Workflow** button is only needed if you have not completed Part 3.

![Implement RPGUnit Test Plan prompt](img/impl-08-implement-test-plan.png)
*Implement RPGUnit Test Plan — click Proceed.*

Make the following selections as Bob prompts you:

| Prompt | Selection |
|---|---|
| Library | `FLGHT4nn` |
| IFS Project Directory | Default path |
| Locate Test Plan Documents | Leave as default |

### Step 1: Locate the test plan documents

Bob needs to know where Part 3 saved the plan. The defaults (`docs/testPlan` for the test plan root and `testSuites` for the sub-directory, both relative to your IFS project directory) match where the first workflow wrote its files, so leave them and click **Locate**.

![Locate Test Plan Documents prompt with default paths](img/impl-09-locate-test-plan-documents.png)
*Locate Test Plan Documents — keep the defaults.*

### Step 2: Select the test plan document

Bob lists every test suite plan it found. There is one, `1_CUSTCHK.md`, which describes the tests for the `CUSTCHK` module. Leave it checked and click **Proceed**. If you had planned several modules, you could choose which ones to implement here.

![Select Test Plan Documents showing 1_CUSTCHK.md](img/impl-10-select-test-plan-documents.png)
*Select Test Plan Documents — 1_CUSTCHK.md.*

### Step 3: Validate the environment

This check is repeated because it is more important now: the test suites must actually compile and run, which needs `RPGUNIT` (and `QDEVTOOLS` for code coverage). Leave both libraries checked and click **Proceed**. If Bob prompts to download RPGUnit again, click **Install**, then **Cancel** on the follow-up popup that asks to delete the existing version (you do not want to remove the copy you installed in Part 1).

![Validate Environment prompt before implementing test suites](img/impl-11-validate-environment.png)
*Validate RPGUNIT and QDEVTOOLS.*

### Step 4: Implement the test plan

Click **Proceed** to launch the subtask that implements the RPGUnit test suite source files. Bob will generate the test source members, compile them, run the suites, and iterate until the new tests pass or Bob discovers an error in the source code. If a test fails, Bob decides whether the test or the source is wrong, so you may see it edit and re-run the tests more than once.

![Ready to Implement Test Plan prompt](img/impl-12-ready-to-implement.png)
*Ready to Implement Test Plan — click Proceed.*

### Step 5: Review the results

Test results appear in the **Test Results** tab at the bottom of the screen and in the **IBM i Testing** panel. All five test cases for `checkCustomerExists` should pass.

How to read the output:

- **Compilation Successful** — the generated test source compiled into a service program on your IBM i.
- Each ✔ line is one test case: `found`, `notFound`, `zeroCustId`, `maxCustId`, and `sqlError`, each with its run time.
- The **RESULTS** summary shows test files, test cases, and assertions passed/failed/errored/skipped; **PASS** at the bottom means everything succeeded.

Your exact test names, timings, and library name will differ slightly from the screenshot.

![Test Results tab showing 5 passing test cases](img/impl-13-final-output.png)
*Test Results — the compilation succeeds and all test cases pass.*

> 💡 If any tests fail, ask Bob to explain the failure and help fix it.

> ✅ **You've used Bob's guided workflows to go from untested legacy RPG to a structured, executed RPGUnit test suite** — without writing test boilerplate by hand.

---

## Wrap-Up

In this lab you used Bob's guided RPGUnit workflows to go from untested legacy RPG to a structured, executed test suite — creating a test plan, generating RPGUnit source members, running the suites, and iterating until tests passed. No test boilerplate written by hand.
