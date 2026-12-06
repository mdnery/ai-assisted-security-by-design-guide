# Run Artifact and Provenance Record

**Run ID:** GEMINI-IT-R02  
**Case:** IT-Portal  
**Run date:** 2026-11-15 (my collection record)  
**Collection status:** I archived the replacement report and tracker under the frozen case-ID prefix.

## Run details

- Shared conversation: [GEMINI-IT-R02](https://share.gemini.google/ikGhY81cpOxS). A separate local raw export is not saved.

- Service/model: Gemini 3.1 Pro (the model I selected; the shared conversation is linked above).
- Prompt: I used SBD-EVAL-IT; I did not preserve an execution-time prompt snapshot or hash.
- Source packet: My extraction of the report's availability section did not let me confirm whether all expected IDs (IT-S01–IT-S07) were listed. I later confirmed that I used the same IT source files for this case/service group; attachment ingestion was not independently recorded.
- Case identifier: `IT-Portal`.
- Execution timestamp and failures/retries: I did not record these contemporaneously. I later confirmed the session and settings as stated below.
- Original response: I can access the conversation through the shared link above. I did not save a separate local export; the DOCX is a formatted report.

## Current archived deliverables

- Report: `data/runs/IT/Gemini/IT-Portal_[Pro3_1][Run2]_Guidance_Report.docx` — 41336 bytes; SHA-256 `B15F23F66A8AA066D62BD0973F7B1A4B475361EF0A81E36130D23522AB2F8464`
- Tracker: `data/runs/IT/Gemini/IT-Portal_[Pro3_1][Run2]_Controls_and_Actions_Tracker.xlsx` — 8095 bytes; SHA-256 `71C7E2C672AB0FDF4F3CA596CBFD9E240010830D08AAEB16A85B9A7388FCFDCA`

## DOCX source-availability text

- Source Packet Availability:
- Missing or Unverifiable Sources: None. All specified source families were successfully supplied in the packet.

## Provenance limit

This record was compiled from the archived files and the retrospective confirmation that the model was rerun under the stated group conditions. The shared link provides access to the visible conversation, but I did not preserve independent platform telemetry or execution-time prompt/file snapshots. The hashes identify the archived DOCX and tracker copies only.

## Retrospective run-condition confirmation — 2026-11-15

The retrospective run-condition confirmation recorded on 2026-11-15 was that the same prompt text and source files were used within each case/service group, each run started in a fresh conversation with default mode and settings, and model selection was the only planned difference: GPT-6 Instant for ChatGPT and Gemini 3.1 Pro for Gemini. Execution-time prompt snapshots, timestamps, and independent platform telemetry were not archived. All three runs in this group are included in within-group consistency analysis on this basis.
