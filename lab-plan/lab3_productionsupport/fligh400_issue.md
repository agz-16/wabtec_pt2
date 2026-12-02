# Lab: Production support & impact analysis

### Target: FLGHT401/FLGHT400 | Program: FRS021 | Type: Free-Format ILE RPG

### Problem Statement & Incident Description
During modernization of the Flight Maintenance Schedule program (FRS021),
developers report two distinct critical defects:
  1. Compilation Failure: CRTBNDRPG fails during file declaration binding.
  2. Runtime Key Mismatch: Airline lookup validation fails to match records.

Note: In this lab, you will identify and analyze the defect without
modifying or applying the fix to the source code.

### Compilation Failure Analysis

- Connect to the i Server
- Open the IBM Bob chat
- Set the library List
![](image-5.png)
- Copy and paste the prompt:

> Create a detailed technical investigation report for the following IBM i compilation failure:
> Issue: CRTBNDRPG fails during file declaration binding.
> Start with the compilation symptom and trace the issue through the relevant source code, file declarations, external file descriptions, record formats, fields, dependencies, and referenced objects.
> Analyze the repository and available IBM i artifacts to:
	> Identify the source member and program associated with the compilation failure.
	> Locate the file declaration that is causing or most likely contributing to the failure.
	> Trace how the affected file, record format, and fields are referenced throughout the source code.
	> Identify the likely compilation and execution path involving the affected component.
	> Identify all programs, procedures, copy members, files, data structures, and other dependencies that could be affected.
	> Look for recent or potentially incompatible changes to file definitions, record formats, field names, field types, field lengths, key definitions, or externally described data structures.
	> Determine whether the source code and the current IBM i object definitions appear to be inconsistent.
	> Identify the most probable root causes and rank them based on the available evidence.
	> Recommend the specific source files, IBM i objects, definitions, and dependencies that should be investigated or validated next.
	> Suggest concrete validation steps and IBM i commands, where appropriate, to confirm or eliminate each likely cause.
> For every finding, provide the specific source member, program, file, field, procedure, or dependency involved when that information is available. Do not assume a root cause without evidence. Clearly separate:
	> • Confirmed findings
	> • Likely execution or dependency path
	> • Probable root causes
	> • Affected components
	> • Recommended investigation steps
	> • Suggested validation commands
> Conclude with a concise root-cause hypothesis and a prioritized investigation plan, starting with the checks most likely to identify the compilation failure quickly.

- Save the report
![](image.png)

- Choose the folder and save this.
- Open the report

![](image-1.png)


### Runtime Key Mismatch Analysis

- Open the IBM Bob chat
- Set the library List
![](image-5.png)
- Copy and paste the prompt:

> Create a detailed issue investigation report for the following IBM i runtime problem:
> Issue: Runtime Key Mismatch: Airline lookup validation fails to match records.
> Start with the production symptom and trace the airline lookup through the application to determine where and why the lookup key fails to match the expected record.
> Analyze the available source code, files, fields, programs, procedures, and dependencies to:
> 
> Identify the program, procedure, or source member responsible for the airline lookup and validation.
> Identify the file being searched and the key field or fields used for the lookup.
> Trace how the lookup key is created, populated, transformed, passed, and compared at runtime.
> Identify the likely execution path from the production symptom to the file access operation and validation result.
> Determine whether the runtime key definition matches the corresponding file field definition, including data type, length, format, case, leading or trailing spaces, padding, and other relevant attributes.
> Identify any data structures, parameters, copy members, externally described files, or intermediate fields that could alter the lookup value.
> Identify all programs, procedures, files, fields, and dependencies that participate in or could be affected by the lookup.
> Look for conditions that could cause a valid airline record to fail matching, including key construction errors, field-definition mismatches, data conversion, incorrect record formats, unexpected data, or validation logic.
> Rank the most probable root causes based on evidence found in the source code and available artifacts.
> Recommend specific validation steps to confirm or eliminate each probable cause.
> For each finding, identify the specific program, source member, procedure, file, field, or dependency involved whenever that information is available.
> Clearly separate:
> 
> Production Symptom
> Likely Execution Path
> Lookup Key Construction and Flow
> File and Field Definitions
> Affected Programs and Files
> Dependencies
> Confirmed Findings
> Probable Root Causes
> Recommended Investigation Steps
> Do not provide only a generic explanation of lookup failures. Trace the actual application logic and connect each conclusion to specific evidence found in the code, file definitions, or application artifacts.
> Conclude the report with:
> Most Likely Root Cause:
> Provide the strongest evidence-based explanation for why the airline lookup fails to match existing records.
> Potential Impact:
> Identify the programs, files, fields, and business functions that could be affected.
> Next Three Actions:
> List the three highest-priority technical actions an IBM i developer should perform to validate and resolve the issue.

- Save the report
![](image-3.png)

- Choose the folder and save this.
- Open the report
![](image-4.png)

