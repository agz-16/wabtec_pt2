# FLHRS (Total Flight Hours) - Impact Analysis

- Target library: FLGHT419 (confirmed by the user; the only FLGHT4nn library on the job library list). FLGHT400 is not changed.
- Analysis date: 2026-12-02
- Mode: read-only. Nothing was modified, saved or compiled. This report is the only file written.
- Plan basis: the plan approved in chat. The file /home/ITZUSER/FLGHT4nn/plans/FLHRS-plan.md does not exist, so the chat plan was used. Plan decisions D1 to D4 were closed with the assumptions listed under Assumptions and Decisions.
- Understand data source: application "FLGHT419" (ID 1), stored in schema FLGHT400 (table FLGHT400.APPS), status SCANNED, last updated 2026-12-02 04:03:23, scanned library FLGHT419. The other scans (FLGHT406 in UNDERLIB, FLGHT410) were not used.

Evidence labels used in this report:
- [U] = Understand dependency data for the FLGHT419 application (FLGHT400.OBJ_DEPENDENCIES and OBJ_OBJECTS)
- [S] = a source line in FLGHT419 (library/file/member:line)
- [O] = QSYS2.OBJECT_STATISTICS or a catalog view for FLGHT419

## Summary

- 29 items were classified: 4 Must change, 1 Recompile only, 13 Review, 11 Unaffected.
- The four planned objects (FLIGHTS, FLIGHTSZ, FRS021DF, FRS021) are the only objects that need a change to deliver the feature.
- **FRS003 will fail at open after CRTLF FLIGHTSZ unless it is recompiled.** FRS003 is an ILE RPG program with an externally described FLIGHTSZ, so the new record format level triggers a level check. It is outside the four-object limit, so it needs your approval to be recompiled in the same window.
- Ten FLGHT419 members read FLIGHTSZ as a program-described file with a hard-coded record length of 233. Program-described files carry no level check, and the plan appends FHRS at positions 234-236, so positions 1-233 do not move. Runtime behaviour of a 233-byte program reading a 236-byte file was not confirmed in IBM documentation and must be tested.
- **BFLGHT writes 228-byte records into FLIGHTS.** After CHGPF the physical record becomes 231 bytes, so FLHRS in rows it writes may be invalid packed data. Do not run BFLGHT until it is reviewed.
- All 482,331 existing FLIGHTS rows will get FLHRS = 0 (numeric default, no ALWNULL). The planned FRS021 validation rejects 0, so existing flights cannot be updated through FRS021 until hours are entered.
- Source/object mismatches: FRS001 was compiled from member FRS001U. FRS001T was compiled from older source than the current member. FRS003 and FRS004 are RPGLE objects with no source recorded, and FRS004 has no RPGLE source member in FLGHT419. FLIGHTS was compiled from QDDSSRC, which no longer exists in FLGHT400 or FLGHT419.
- No other logical files, SQL views, embedded SQL, triggers, constraints or journaling were found over FLIGHTS, FLIGHTSZ or FLIGHTSL. Only FLIGHTSL and FLIGHTSZ are built over FLIGHTS.
- The menu members call FLGHT400/FRS021 and FLGHT400/FRS000, not the FLGHT419 copies. FRSMSGF is also hard-coded to FLGHT400.
- The names FLHRS, FHRS and SFLHRS do not appear in any FLGHT419 source file searched (QRPGSRC, QRPGLESRC, QDDSSRCD, QDDSSRCF), so there is no naming collision.

## Assumptions and Decisions

The user asked for reasonable assumptions. These close the open decisions. Each one can be reversed before implementation starts.

| # | Topic | Assumption | Why |
|---|---|---|---|
| D1 | How stored hours reach the screen | FRS021 gets a new no-lock CHAIN to FLIGHTSZ in `@F04SR`, after the F4 call to FRS413 returns, and moves FHRS to SFLHRS there. FRS413 and FRS413DF stay unchanged. | The CHAINs at lines 471 and 571 only test that the flight exists, and moving FHRS right after them would overwrite what the user typed. Keeps the change inside the four objects. |
| D2 | Missing-hours message | Highlight only: indicator 61 sets reverse image and cursor on SFLHRS, and the existing alarm indicator 50 is set. No new message and no change to FRSMSGF. | FRSMSGF is hard-coded to FLGHT400, which is out of scope, and no "Flight Hours missing" message exists. |
| D3 | COLHDG | `TOTAL_FLIGHT_HOURS`, only in the physical file FLIGHTS. | Proposed in the plan. COLHDG is not used in the display file. |
| D4 | Target library | FLGHT419 only (confirmed by the user). FLGHT400 is not changed. | User instruction. |
| A5 | FRS003 recompile | Not part of the four-object change. It is the first follow-up item and needs the user's approval. Do not run `CRTLF FLIGHTSZ` in a window where FRS003 is needed. | The four-object limit still applies. FRS003 fails at open after the rebuild unless it is recompiled. |
| A6 | Existing rows | No backfill. All 482,331 rows keep FLHRS = 0 and hours are entered on the next update through FRS021. | There is no source data for a backfill, and it is outside the four objects. |
| A7 | Zero hours | FRS021 treats 0 as missing on add and update, the same as SMILES and SSEATS. | Mirrors the planned SMILES validation. |
| A8 | BFLGHT | Treated as not in use. It must not be run until it is reviewed. No change is made. | It writes 228-byte records and is outside the four objects. |
| A9 | Hard-coded 233 readers | No change. They stay as Review and must be tested after the build. | FHRS is appended last, so positions 1-233 do not move. |
| A10 | Testing entry point | Tests call FLGHT419/FRS021 directly. | The menus call FLGHT400/FRS021, which is unchanged. |

## Change Scope

```mermaid
flowchart LR
  A["FLIGHTS (PF)<br/>add FLHRS 4P 0"] --> B["FLIGHTSZ (LF)<br/>add FHRS RENAME(FLHRS)"]
  A --> L["FLIGHTSL (LF)<br/>no FLHRS in format"]
  B --> P["FRS021 (OPM RPG)<br/>233 -> 236, FHRS P 234-236"]
  D["FRS021DF (DSPF)<br/>add SFLHRS"] --> P
  B -.-> R["10 program-described readers<br/>hard-coded 233"]
  A -.-> W["BFLGHT writer<br/>hard-coded 228"]
  B -.-> E["FRS003 (RPGLE)<br/>external description, level check"]
```

In scope (plan):
- FLGHT419/QDDSSRCF(FLIGHTS): add FLHRS 4P 0 after MILEAGE, with a COLHDG.
- FLGHT419/QDDSSRCF(FLIGHTSZ): add FHRS RENAME(FLHRS) after MILES (record 233 -> 236 bytes).
- FLGHT419/QDDSSRCD(FRS021DF): add SFLHRS 4D 0 B at row 16, column 35, label "Flight Hours" at column 2, CHECK(RZ), indicator 61 on DSPATR(RI) and DSPATR(PC).
- FLGHT419/QRPGSRC(FRS021): record length 233 -> 236, I-spec FHRS P 234-236, move FHRS/SFLHRS, O-specs ADDFLT and UPDFLT, validation, indicator 61.

Record layout facts that bound the change:
- FLIGHTS record = 228 bytes; FLIGHTSZ = 233 bytes; FLIGHTSL = 220 bytes (sum of storage in QSYS2.SYSCOLUMNS2 [O]). These equal the program-described lengths coded in BFLGHT (228), FRS021 and the other FLIGHTSZ readers (233), and FRS404/FRS404B (220).
- After the change: FLIGHTS 231, FLIGHTSZ 236, FLIGHTSL unchanged (220).
- FHRS is appended last, so no existing field position moves and the key (FLGHTN, positions 1-9) is unchanged.

Out of scope (follow-up only): everything in the Review and Recompile only rows below, FRSMSGF, the FLGHT400 copies, and the menus.

## Affected Objects

All objects are in FLGHT419 unless noted. "Source-only" means a member exists but no compiled object was found in the scan or in QSYS2.OBJECT_STATISTICS.

| Object | Type | Library | Verdict | Reason | Evidence |
|---|---|---|---|---|---|
| FLIGHTS | PF | FLGHT419 | Must change | Add field FLHRS 4P 0. Source member QDDSSRCF(FLIGHTS); compiled object records source QDDSSRC(FLIGHTS) in FLGHT400. | [S] FLIGHTS.PF lines 51-53 (MILEAGE, then key line); [O] SOURCE_FILE=QDDSSRC; [U] FLIGHTS -> FLIGHTSL, FLIGHTSZ (LF_BASE_PF), FLIGHTS -> BFLGHT (FILE_OPEN) |
| FLIGHTSZ | LF | FLGHT419 | Must change | Add FHRS RENAME(FLHRS); record 233 -> 236. Source member QDDSSRCF(FLIGHTSZ). | [S] FLIGHTSZ.LF lines 1-14; [O] 12 columns, 233 bytes; [U] FLIGHTSZ has 8 FILE_OPEN readers |
| FRS021DF | DSPF | FLGHT419 | Must change | Add SFLHRS plus label. Externally described, so FRS021 needs a recompile after CRTDSPF. Source member QDDSSRCD(FRS021DF). | [S] FRS021DF.DSPF line 101 (SMILES at row 15) and line 105 (Airline label at row 17), row 16 is free; [U] FRS021DF -> FRS021 (FILE_OPEN) |
| FRS021 | PGM (OPM RPG) | FLGHT419 | Must change | Program-described FLIGHTSZ (UF, 233); I-spec, O-specs, validation, moves. Source member QRPGSRC(FRS021). | [S] FRS021.RPG line 4, I-spec lines 10-22, O-specs lines 586-611, CHAIN lines 471 and 571; [U] FLIGHTSZ -> FRS021 and FRS021DF -> FRS021 (FILE_OPEN), FRS413 -> FRS021 (PGM_CALL) |
| FRS003 | PGM (RPGLE) | FLGHT419 | Recompile only | Externally described FLIGHTSZ (input). The new record format level causes a level check at open. Source is probably QRPGLESRC(FRS003) but the object records no source. | [S] QRPGLESRC/FRS003.RPGLE line 3 (`FFLIGHTSZ IF E DISK`) and line 178 (CHAIN); [O] OBJATTRIBUTE=RPGLE, SOURCE_MEMBER null; [U] FLIGHTSZ -> FRS003 (FILE_OPEN, no source path) |
| FRS001 | PGM (OPM RPG) | FLGHT419 | Review | Program-described FLIGHTSZ, input, hard-coded length 233. Built from member FRS001U, not FRS001. | [S] QRPGSRC/FRS001U line 8, CHAIN line 344; [O] SOURCE_MEMBER=FRS001U; [U] FLIGHTSZ -> FRS001 (FILE_OPEN), FRS000 -> FRS001 and FRS001CL -> FRS001 (PGM_CALL) |
| FRS001T | PGM (OPM RPG) | FLGHT419 | Review | Program-described FLIGHTSZ, input, length 233. Compiled from older source than the current member. | [S] QRPGSRC/FRS001T line 8, CHAIN line 344; [O] source timestamp 2003-12-12 17:07:52 vs FLGHT400 member 2003-12-16 18:19:05; [U] FLIGHTSZ -> FRS001T (FILE_OPEN) |
| FRS001U | PGM (OPM RPG) | FLGHT419 | Review | Program-described FLIGHTSZ, input, length 233. | [S] QRPGSRC/FRS001U line 8, CHAIN line 344; [U] FLIGHTSZ -> FRS001U (FILE_OPEN) |
| FRS002 | PGM (OPM RPG) | FLGHT419 | Review | Program-described FLIGHTSZ, input, length 233; three CHAINs. | [S] QRPGSRC/FRS002 line 8, CHAINs lines 295, 434, 617; [U] FLIGHTSZ -> FRS002 (FILE_OPEN), FRS009 and FRS010 -> FRS002 (PGM_CALL) |
| FRS004 | PGM (RPGLE) | FLGHT419 | Review | Compiled object is RPGLE with no source recorded. The only member found is OPM RPG with program-described length 233. Cannot tell whether the object is externally described (then Recompile only). | [S] QRPGSRC/FRS004 line 4, CHAIN line 181; no FRS004 in QRPGLESRC; [O] OBJATTRIBUTE=RPGLE, SOURCE_MEMBER null; [U] FLIGHTSZ -> FRS004 (FILE_OPEN, no source path) |
| FRS005 | PGM (OPM RPG) | FLGHT419 | Review | Program-described FLIGHTSZ, input, length 233. | [S] QRPGSRC/FRS005 line 3, CHAIN line 204; [U] FLIGHTSZ -> FRS005 (FILE_OPEN) |
| FRS413 | PGM (OPM RPG) | FLGHT419 | Review | Program-described FLIGHTSZ (SETLL/READ/SETGT), length 233. Called by FRS021 with 14 PARMs. Unchanged under decision D1. | [S] QRPGSRC/FRS413 line 1, lines 197-289; FRS021 lines 402-417; [U] FLIGHTSZ -> FRS413 (FILE_OPEN), FRS413 -> FRS021 (PGM_CALL) |
| BFLGHT | PGM (OPM RPG) | FLGHT419 | Review (high risk) | Writes FLIGHTS program-described at 228 bytes. The PF record becomes 231, so FLHRS in new rows may be invalid. | [S] QRPGSRC/BFLGHT line 3 (`FFLIGHTS O F 228 ... A`), O-spec line 204; [O] FLIGHTS = 228 bytes today; [U] FLIGHTS -> BFLGHT (FILE_OPEN) |
| FRS001U2 | Source-only (RPG) | FLGHT419 | Review | Program-described FLIGHTSZ, length 233. No compiled object found. | [S] QRPGSRC/FRS001U2 line 8; [O] no *PGM FRS001U2 |
| FRS001X | Source-only (RPG) | FLGHT419 | Review | Program-described FLIGHTSZ, length 233. No compiled object found. | [S] QRPGSRC/FRS001X line 6; [O] no *PGM FRS001X |
| FRS003 (OPM source) | Source-only (RPG) | FLGHT419 | Review | Stale OPM source with length 233. The compiled FRS003 is RPGLE, so this member did not build it. | [S] QRPGSRC/FRS003 line 3, CHAIN line 183; [O] FRS003 is RPGLE |
| FRS021 (modernized) | Source-only (free-form) | FLGHT419 | Review | Modernized copy, externally described FLIGHTSL/FLIGHTSZ. Would need the same feature change and a recompile if it replaces the OPM program. | [S] QRPGLESRC/FRS021 line 21 (`DCL-F FLIGHTSZ DISK(*EXT) ... *UPDATE:*OUTPUT:*DELETE`); [O] built FRS021 is OPM RPG |
| FRS413 (modernized) | Source-only (RPGLE) | FLGHT419 | Review | Externally described FLIGHTSZ (input). Would level-check if compiled. | [S] QRPGLESRC/FRS413.RPGLE line 13 (`DCL-F FLIGHTSZ DISK(*EXT) KEYED USAGE(*INPUT)`); [O] built FRS413 is OPM RPG |
| FLIGHTSL | LF | FLGHT419 | Unaffected | Lists its own 10 fields and has no FLHRS, so its format level should not change. The CHGPF dependent access path is maintained. | [S] FLIGHTSL.LF lines 1-15; [U] FLIGHTS -> FLIGHTSL (LF_BASE_PF, INDEX_BASE); [O] 10 columns, 220 bytes |
| FRS404 | PGM (OPM RPG) | FLGHT419 | Unaffected | Reads FLIGHTSL program-described at 220; FLIGHTSL does not change. | [S] QRPGSRC/FRS404 line 1; [U] FLIGHTSL -> FRS404 (FILE_OPEN); FRS001, FRS001T, FRS001U, FRS002 -> FRS404 (PGM_CALL) |
| FRS404B | Source-only (RPG) | FLGHT419 | Unaffected | Same as FRS404; no compiled object found. | [S] QRPGSRC/FRS404B line 1 |
| FRS404DF | DSPF | FLGHT419 | Unaffected | REF points at FLGHT400/FLIGHTSL, resolved at create time only. | [S] QDDSSRCD/FRS404DF line 4; [U] FRS404DF -> FRS404 (FILE_OPEN) |
| FRS413DF | DSPF | FLGHT419 | Unaffected | REF points at FLGHT400/FLIGHTSZ, resolved at create time only. Unchanged under decision D1. | [S] QDDSSRCD/FRS413DF line 4; [U] FRS413DF -> FRS413 (FILE_OPEN) |
| FRS001CL | PGM (CLP) | FLGHT419 | Unaffected | CL program that calls FRS001 only; no file reference. Needs a regression test. | [S] QCLPSRC/FRS001CL line 6 (`CALL FRS001 PARM(&AGENT)`); [U] FRS001CL -> FRS001 (PGM_CALL) |
| FRS000 | PGM (OPM RPG) | FLGHT419 | Unaffected | Calls FRS001; no file reference to the changed files. | [U] FRS000 -> FRS001 (PGM_CALL); no FLIGHT reference in source |
| FRS009 | PGM (OPM RPG) | FLGHT419 | Unaffected | Calls FRS002 to FRS005; no file reference. | [U] FRS009 -> FRS002, FRS003, FRS004, FRS005 (PGM_CALL) |
| FRS010 | PGM (OPM RPG) | FLGHT419 | Unaffected | Calls FRS002 to FRS005; no file reference. | [U] FRS010 -> FRS002, FRS003, FRS004, FRS005 (PGM_CALL) |
| FRSMANTQQ | Menu source (MNUCMD) | FLGHT419 | Unaffected | Option 2 calls FLGHT400/FRS021, not the FLGHT419 copy. | [S] QMNUSRC/FRSMANTQQ line 3 |
| FRSMAINQQ | Menu source (MNUCMD) | FLGHT419 | Unaffected | Calls FLGHT400/FRS000, not the FLGHT419 copy. | [S] QMNUSRC/FRSMAINQQ lines 2-8 |

### Compiled object to source check

Source used for each compiled program, from QSYS2.OBJECT_STATISTICS [O]. FLGHT419 members have copy-time timestamps (2026-11-16 23:17), so the check compares the compiled source timestamp with the FLGHT400 member timestamp and the line count of the FLGHT419 member with the FLGHT400 member.

| Program or file | Compiled from | Member read in FLGHT419 | Result |
|---|---|---|---|
| FRS021 | FLGHT400/QRPGSRC(FRS021), 1997-08-12 16:23:19 | QRPGSRC(FRS021), 622 lines (FLGHT400: 622) | Match |
| FRS021DF | FLGHT400/QDDSSRCD(FRS021DF), 1997-08-12 12:49:03 | QDDSSRCD(FRS021DF), 146 lines | Match |
| FLIGHTSZ | FLGHT400/QDDSSRCF(FLIGHTSZ), 1997-08-07 17:04:33 | QDDSSRCF(FLIGHTSZ) | Match |
| FLIGHTSL | FLGHT400/QDDSSRCF(FLIGHTSL), 1997-08-04 10:18:24 | QDDSSRCF(FLIGHTSL) | Match |
| FLIGHTS | FLGHT400/**QDDSSRC**(FLIGHTS), 1997-05-22 01:11:38 | QDDSSRCF(FLIGHTS), same timestamp in FLGHT400 | **Mismatch in source file**: QDDSSRC does not exist in FLGHT400 or FLGHT419 |
| FRS001 | FLGHT400/QRPGSRC(**FRS001U**), 2004-01-07 09:54:48 | QRPGSRC(FRS001) 701 lines; FRS001U 715 lines | **Mismatch**: built from a different member |
| FRS001T | FLGHT400/QRPGSRC(FRS001T), 2003-12-12 17:07:52 | QRPGSRC(FRS001T), FLGHT400 member 2003-12-16 18:19:05, 711 lines | **Mismatch**: member changed after compile |
| FRS001U | FLGHT400/QRPGSRC(FRS001U), 2004-01-07 09:54:48 | QRPGSRC(FRS001U), 715 lines | Match |
| FRS002 | FLGHT400/QRPGSRC(FRS002), 1997-08-15 11:08:14 | QRPGSRC(FRS002), 843 lines | Match |
| FRS005 | FLGHT400/QRPGSRC(FRS005), 1997-08-12 13:55:45 | QRPGSRC(FRS005), 317 lines | Match |
| FRS404 | FLGHT400/QRPGSRC(FRS404), 1997-08-12 13:24:18 | QRPGSRC(FRS404), 364 lines | Match |
| FRS413 | FLGHT400/QRPGSRC(FRS413), 1997-08-12 13:01:03 | QRPGSRC(FRS413), 395 lines | Match |
| BFLGHT | FLGHT400/QRPGSRC(BFLGHT), 1997-08-15 11:25:13 | QRPGSRC(BFLGHT), 414 lines | Match |
| FRS003 | RPGLE, no source recorded | QRPGLESRC(FRS003) 259 lines (RPGLE) and QRPGSRC(FRS003) 250 lines (OPM RPG) | **Unknown source** |
| FRS004 | RPGLE, no source recorded | QRPGSRC(FRS004) only (OPM RPG); none in QRPGLESRC | **Mismatch**: no RPGLE source |
| FRS024 | RPGLE, no source recorded | QRPGSRC(FRS024) is OPM RPG; QRPGLESRC(X2FRS024) exists | **Unknown source** (not an affected program) |

## Counts per Verdict

| Verdict | Count | Items |
|---|---|---|
| Must change | 4 | FLIGHTS, FLIGHTSZ, FRS021DF, FRS021 |
| Recompile only | 1 | FRS003 |
| Review | 13 | FRS001, FRS001T, FRS001U, FRS002, FRS004, FRS005, FRS413, BFLGHT, FRS001U2, FRS001X, FRS003 (OPM source), FRS021 (modernized), FRS413 (modernized) |
| Unaffected | 11 | FLIGHTSL, FRS404, FRS404B, FRS404DF, FRS413DF, FRS001CL, FRS000, FRS009, FRS010, FRSMANTQQ, FRSMAINQQ |
| Total | 29 | |

Searched and cleared (no reference to FLIGHTS, FLIGHTSZ or FLIGHTSL):
- Embedded SQL: QRPGSRC/FRS022 selects only from FRCITYL, TOCITYL, AIRLINEL, FRCITY and TOCITY; QRPGLESRC/X2FRS024 selects only from CUSTOMRZ and CUSTNAME.
- CL: no QCLPSRC member references FLIGHTS; QCMDSRC has no FRS members.
- SQL views: QSYS2.SYSVIEWDEP returned no rows for FLIGHTS, FLIGHTSZ or FLIGHTSL.
- Constraints: QSYS2.SYSCST returned no rows; triggers: QSYS2.SYSTRIGGERS returned no rows.
- Journaling: the Understand journal table has no rows for these files.
- Other logical files: only FLIGHTSL and FLIGHTSZ use PFILE(FLIGHTS).

## Data Risks

1. **Existing rows get FLHRS = 0.** The plan adds FLHRS without ALWNULL or DFT. Per the DDS documentation, numeric fields without DFT default to zero, so all 482,331 existing rows (1 deleted) become 0. Zero is a placeholder, not real data.
2. **Validation conflict.** The plan makes FRS021 treat SFLHRS = 0 as missing (same as SMILES and SSEATS). Existing flights loaded through F4 will show 0 hours, so F10 will be rejected until the user types a value. Assumptions A6 and A7 accept this.
3. **CHGPF locks and rebuilds.** CHGPF needs an exclusive lock (no one using the file) and converts 482,331 rows. Plan an outage window and a backup first. The command doc recommends saving the file before the change.
4. **BFLGHT record length (228).** BFLGHT writes program-described records of 228 bytes to FLIGHTS (`FFLIGHTS O F 228`). The PF becomes 231 bytes, so the last 3 bytes (FLHRS) are not set by BFLGHT. IBM documentation was not found for this exact RPG case, and invalid packed data would cause decimal-data errors for later readers. Do not run BFLGHT until it is reviewed and tested.
5. **Hard-coded 233 in readers.** FRS001, FRS001T, FRS001U, FRS001U2, FRS001X, FRS002, FRS003 (OPM source), FRS004, FRS005 and FRS413 all code `233 09AI 1`. FHRS is appended last so positions 1-233 are unchanged, but behaviour of a 233-byte program on a 236-byte file was not confirmed in the IBM documentation search and must be tested.
6. **Field positions.** FHRS must be the last field in both FLIGHTS (after MILEAGE) and FLIGHTSZ (after MILES). Any other order shifts the positions that the program-described programs rely on. The key FLGHTN stays at positions 1-9.
7. **Packed versus binary.** FHRS is packed (4P 0, 3 bytes, P in I-spec column 43). FSEATS and FMILES are binary (B). A wrong data type in the I-spec or O-spec would cause a decimal-data error when FRS021 reads or writes the record.
8. **Level check.** Externally described users of FLIGHTSZ (FRS003 object, any compiled RPGLE source members, FRS021DF consumers) fail at open until recompiled. FLIGHTSL should keep its format level; confirm after CHGPF.
9. **Hard-coded libraries.** The menus and all message-file references use FLGHT400. A change made only in FLGHT419 is not seen by users who start from the menus.
10. **Null handling.** The existing FLIGHTS fields are all ALWNULL (nullable). FLHRS is not nullable per the plan, so the field is NOT NULL while its neighbours allow nulls. This is only a risk if later SQL or load code inserts NULL into FLHRS.

## Recommended Build Order

Pre-steps (not compile steps, need your approval):
1. Save FLIGHTS, FLIGHTSL, FLIGHTSZ, FRS021, FRS021DF and the four source members.
2. End jobs using FLIGHTS and FLIGHTSZ (FRS001, FRS002, FRS003, FRS004, FRS005, FRS021, FRS413, BFLGHT) so CHGPF gets its exclusive lock.
3. Confirm with DSPDBR (or QSYS2 catalog) that FLIGHTSL and FLIGHTSZ are the only dependents.

Plan build order (as approved; use the compile actions from get_compile_actions, never GENLVL):
1. `CHGPF FLIGHTS` from QDDSSRCF(FLIGHTS). Check FLIGHTS is now 13 columns and 231 bytes and that all rows have FLHRS = 0.
2. `CRTLF FLIGHTSZ` (replace). Check FLIGHTSZ is now 13 columns, 236 bytes, with FHRS at position 234, length 3.
3. `CRTDSPF FRS021DF`.
4. `CRTRPGPGM FRS021`.

Follow-up after the four objects, in this order (needs approval, outside the four-object limit):
5. Recompile FRS003 (RPGLE, level check). Without this, FRS003 fails at open as soon as step 2 completes.
6. Identify the real source of FRS004 (and confirm FRS003's source), then recompile only if it is externally described.
7. Review BFLGHT, then FRS001/001T/001U/002/005/413 after the 233 versus 236 behaviour is tested.
8. Optional later: FRSMSGF if a "Flight Hours missing" message is wanted (decision D2 chose highlight only), and the same change in FLGHT400.

FLIGHTSL, FRS404 and FRS404DF do not need a rebuild.

## Test Checklist

Run in a test copy of the library first. Call FLGHT419/FRS021 directly, not through the menus.

Data and objects:
- [ ] Row count unchanged (482,331 rows, 1 deleted) after CHGPF.
- [ ] `SELECT COUNT(*) FROM FLIGHTS WHERE FLHRS = 0` equals the row count; no NULLs.
- [ ] DSPFFD FLIGHTSZ: FHRS packed 4,0, length 3, position 234; record length 236.
- [ ] FLIGHTSL format level identifier before and after CHGPF is the same; FLIGHTSL opens.
- [ ] FRS021 and FRS021DF are recreated after FLIGHTSZ (no level check at open).

FRS021 (Flight Maintenance):
- [ ] Add a new flight with hours: screen shows "Flight Hours" directly under Mileage, row 16, and nothing overlaps the Airline row (17) or the function-key line (row 23) and message area (row 24).
- [ ] The record is written with a valid FHRS (SQL `SELECT FLHRS` returns the typed value, no decimal-data error).
- [ ] Update an existing flight (F4 select, F10): hours are loaded without overwriting what the user typed, and are saved.
- [ ] Hours = 0 on add and on update shows indicator 61 (reverse image, cursor) and sounds the alarm.
- [ ] Delete (F11), F2 refresh (clears indicator 61), F3 exit and F12 cancel still work.
- [ ] F4 flight list (FRS413) still returns all 14 parameters; F6, F7, F8 prompts still work.

Other programs on the changed files:
- [ ] FRS003 (display flight): opens and shows flights (level check cleared after recompile).
- [ ] FRS004 (delete flight) and FRS005 (fax): open and read flights.
- [ ] FRS001, FRS001T, FRS001U (create reservation) and FRS002 (modify): flight lookup through FRS404/FRS413 works; no record-length error at open.
- [ ] FRS001CL calls FRS001 and passes its parameter correctly.
- [ ] FRS000, FRS009, FRS010 menu paths reach all of the above.
- [ ] BFLGHT: do not run in production; in a test library, run it and confirm FLHRS in the new rows is valid.
- [ ] Menu FRSMANTQQ option 2 and FRSMAINQQ options (they call FLGHT400 copies) are tested against the intended library.

## Blind Spots

What the Understand scan cannot see:
- **Record length and description type.** The scan shows FILE_OPEN for FLIGHTSZ but not whether a program is externally or program-described, nor its coded record length. The 233-byte dependency is visible only in source.
- **Objects with no source recorded.** FRS003, FRS004 and FRS024 are RPGLE objects with null SOURCE_FILE, SOURCE_LIBRARY and SOURCE_MEMBER; the scan shows no source path for FRS003 or FRS004.
- **Dynamic and external use.** Dynamic CALLs with variable names, OVRDBF, Query/400, QMQRY, DFU, SQL run from a client, reports, data areas, job schedule entries and third-party tools are not scanned. No source in the searched files showed any of them, but they cannot be ruled out.
- **Other libraries.** Only FLGHT419 was scanned and searched. FLGHT400 holds its own copies of every object, and the menus call those. The FLGHT400 objects were not analyzed.
- **Scan messages.** The scan message table returned no rows when joined to objects; messages without an object were not checked.
- **Documentation gap.** No IBM document found by search describes what happens when a program-described RPG file's coded record length (233 or 228) differs from the actual file record length. Both cases must be tested.

Source/object mismatches (details in the cross-check table above):
- FRS001 was compiled from FRS001U.
- FRS001T was compiled from older source than the current member.
- FRS003 and FRS004: no source recorded; FRS004 has no RPGLE source member.
- FLIGHTS was compiled from QDDSSRC (missing); the PF source member now lives in QDDSSRCF with the same timestamp.
- FLGHT419 member timestamps are copy times, so timestamp comparison relies on the FLGHT400 members and equal line counts.
- Modernized free-form sources (QRPGLESRC FRS021, FRS413, FRS003) differ from the built OPM objects, except FRS003 which is probably the RPGLE source of the built object.

Search limits:
- Source was searched one file at a time (QRPGSRC, QRPGLESRC, QDDSSRCF, QDDSSRCD, QCLPSRC, QCMDSRC, QMNUSRC, EVFTEMPF01). The first QSYS2.OBJECT_STATISTICS listing returned only 100 rows, so related objects were checked with targeted queries instead.

## Open Questions

Closed by assumption (see Assumptions and Decisions): D1, D2, D3, D4, backfill, zero hours, BFLGHT, FLGHT400.

Still open and not answerable from source:
1. Approval to recompile FRS003 (outside the four-object limit), and when.
2. Which source built FRS003 and FRS004? DSPPGMREF style checks need output objects or spool files, so they were not run.
3. Which FRS001T source is authoritative: the compiled one (2003-12-12) or the current member (2003-12-16)?
4. Is BFLGHT still used, and who owns the fix for its 228-byte record before FLIGHTS grows to 231?
5. Does anything outside these source files (queries, DFU, reports, other libraries) read FLIGHTS or FLIGHTSZ?
6. Should FLGHT400 get the same change later, since the menus call FLGHT400/FRS021? Out of scope for now.
