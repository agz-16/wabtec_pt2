## Use Case 2 — End-to-End Application and Process Discovery

In this hands-on exercise, use IBM Bob to trace how an agent selected on the Flight400 logon screen is associated with a new reservation. In Code for IBM i, open the `FRS401` member in `QRPGSRC` under your assigned Flight400 library. Start a new Bob task and run the four prompts below in sequence within the same conversation, replacing `<YOUR_LIBRARY>` with your assigned library. Progressively understand the individual program, discover its caller and execution path, identify business rules and file interactions, and generate a reusable Markdown document (`FRS401_Process_Trace.md`). Review the generated sequence diagram, parameter flow, and source references, and refine any assumptions or unverified details using the final prompt. This is a read-only source walkthrough; no application source or business records should be modified.

### Prompt 1 — Understand the individual program

Copy and paste into Bob:

```text
Read the RPG source member <YOUR_LIBRARY>/QRPGSRC(FRS401). Confirm the exact member you read, explain what it does in one sentence, and quote one RPG statement that supports your explanation. Keep this read-only.
```

### Prompt 2 — Discover the execution path and program relationships

Copy and paste as a follow-up:

```text
Using <YOUR_LIBRARY>/QRPGSRC(FRS401), trace one successful agent selection from the caller through FRS401 and back to the caller.

Explain how FRS401 reads agents from AGENTSL, populates and displays the FRS401DF subfile, handles option 1, and returns the selected agent through PAGENT. Cite the source member and relevant statement or line for each step.

Verify a caller by finding its actual call to FRS401. If you can read that caller's source, show where it receives and uses the returned value. Flag any step you cannot verify. Keep this read-only.
```

### Prompt 3 — Generate reusable technical documentation

Copy and paste as a follow-up:

```text
Review the source for two details in the trace: the function-key dispatch to @F04SR and the order of F10 handling and @ERRCK in FRS000, and the ADDORD output specification in FRS001.

Then generate one Markdown document named FRS401_Process_Trace.md for a developer new to Flight400. Include a short process summary, a Mermaid sequence diagram, and a table of key steps with source member and line references.

Show the agent name returning through PAGENT/AGNTNM and the agent number flowing into FRS001 through AGENT#. Label FRS001 as the CREATE branch. Flag anything you could not confirm from source.

Return the Markdown in chat. Keep the IBM i source read-only.
```

### Prompt 4 — Refine and validate the documentation

Copy and paste as a follow-up:

```text
Revise FRS401_Process_Trace.md for the Wabtec walkthrough. Preserve the source citations and the verified CREATE path. Align the sequence diagram with the F10 validation and dispatch order.

Keep PAGENT's verified 10-character length and mark AGNTNM's length and truncation behavior as unverified. Remove the total dispatch-path count and the dead-code conclusion about FRS401B.

Return the revised Markdown in chat.
```
