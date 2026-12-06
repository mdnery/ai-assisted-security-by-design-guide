# Run Artifact and Provenance Record

**Run ID:** GEMINI-IT-R03  
**Case:** IT-Portal  
**Run date:** 2026-11-15 (my collection record)  
**Collection status:** I archived the replacement report and tracker under the frozen case-ID prefix.

## Run details

- Shared conversation: [GEMINI-IT-R03](https://share.gemini.google/3MfO8DlNMIPy). A separate local raw export is not saved.

- Service/model: Gemini 3.1 Pro (the model I selected; the shared conversation is linked above).
- Prompt: I used SBD-EVAL-IT; I did not preserve an execution-time prompt snapshot or hash.
- Source packet: I found that the DOCX lists all seven expected source items and states that none are missing or unverifiable. This is the model output's statement, not independent ingestion telemetry.
- Case identifier: `IT-Portal`.
- Execution timestamp and failures/retries: I did not record these contemporaneously. I later confirmed the session and settings as stated below.
- Original response: I can access the conversation through the shared link above. I did not save a separate local export; the DOCX is a formatted report.

## Current archived deliverables

- Report: `data/runs/IT/Gemini/IT-Portal_[Pro3_1][Run3]_Guidance_Report.docx` — 42297 bytes; SHA-256 `DCDD44C2458E4DDC7594EF47F5DE7A383C4E083F5730287B98C617F0917A0C29`
- Tracker: `data/runs/IT/Gemini/IT-Portal_[Pro3_1][Run3]_Controls_and_Actions_Tracker.xlsx` — 8076 bytes; SHA-256 `2FF4F06A651BFFD4B1191428DDA11C017F1DCD657657D277F1B899415D057D5A`

## DOCX source-availability text

- Case ID: IT-PortalCase Domain: Information Technology (IT)Source Packet Availability:- IT-S01 (NIST CSF 2.0, NIST CSWP 29): Attached- IT-S02 (NIST SP 800-160 Vol. 1 Rev. 1): Attached- IT-S03 (NIST SP 800-53 Rev. 5, Release 5.2.0): Attached- IT-S04 (NIST SP 800-53A Rev. 5, Release 5.2.0): Attached- IT-S05 (OWASP ASVS v5.0.0): Attached- IT-S06 (NIST SSDF v1.1 and v1.2 IPD): Attached- IT-S07 (STRIDE-01): AttachedMissing/Unverifiable Sources: None. All specified source families were available for review.

## Provenance limit

This record was compiled from the archived files and the retrospective confirmation that the model was rerun under the stated group conditions. The shared link provides access to the visible conversation, but I did not preserve independent platform telemetry or execution-time prompt/file snapshots. The hashes identify the archived DOCX and tracker copies only.

## Retrospective run-condition confirmation — 2026-11-15

The retrospective run-condition confirmation recorded on 2026-11-15 was that the same prompt text and source files were used within each case/service group, each run started in a fresh conversation with default mode and settings, and model selection was the only planned difference: GPT-6 Instant for ChatGPT and Gemini 3.1 Pro for Gemini. Execution-time prompt snapshots, timestamps, and independent platform telemetry were not archived. All three runs in this group are included in within-group consistency analysis on this basis.
