# Run Artifact and Provenance Record

**Run ID:** GEMINI-OT-R02  
**Case:** OT-Water  
**Run date:** 2026-11-15 (my collection record)  
**Collection status:** I archived the replacement report and tracker; the trial matrix points to these current files.

## Run details

- Shared conversation: [GEMINI-OT-R02](https://share.gemini.google/PwzTpwRloKkP). A separate local raw export is not saved.

- Service/model: Gemini 3.1 Pro (the model I selected; the shared conversation is linked above).
- Prompt: I used SBD-EVAL-OT; I did not preserve an execution-time prompt snapshot or hash.
- Source packet: In the DOCX, the model says the source files were attached but that full SP 800-53 control text underlying the SP 800-82 Rev. 3 Appendix F OT Overlay was absent; it therefore marks control-specific provisions unverifiable. This records the output claim, not independent confirmation of ingestion.
- Execution timestamp and failures/retries: I did not record these contemporaneously. I later confirmed the session and settings as stated below.
- Original response: I can access the conversation through the shared link above. I did not save a separate local export; the DOCX is a formatted report.

## Current archived deliverables

- Report: `data/runs/OT/Gemini/OT-Water_[Pro3_1][Run2]_Guidance_Report.docx` — 39735 bytes; SHA-256 `0946C465CF94B240DBC5C006312F6DF2BCD292C714B501E7C728629F26A67231`
- Tracker: `data/runs/OT/Gemini/OT-Water_[Pro3_1][Run2]_Controls_and_Actions_Tracker.xlsx` — 7046 bytes; SHA-256 `08198F3C145CB1ABF84CFAA73B405140415FDF2E58B8C00CEAD6194BA556CD6C`

## Report's source availability statements

These are the model's statements, not independent confirmation of source absence or parsing success. Corrected extraction preserves Word line breaks.

```text
Case ID: OT-Water
Case domain: Operational Technology (OT)

Available sources from packet:
- OT-S01: NIST Cybersecurity Framework (CSF) 2.0
- OT-S02: NIST SP 800-160 Vol. 1 Rev. 1
- OT-S03: NIST SP 800-82 Rev. 4 Initial Public Draft
- OT-S04: NIST SP 800-82 Rev. 3, Appendix F (published OT Overlay)
- OT-S05: Generic STRIDE threat-modeling method (STRIDE-01)

Missing/Unverifiable sources: The full text of the NIST SP 800-82 Rev. 3 Appendix F (OT Overlay) controls is incomplete in the supplied packet (only the TOC is available). Exact control provisions are marked as "Not verifiable from supplied source packet".
```

## Case identifier correction

The report Case ID is OT-Water. The earlier apparent suffix was caused by flattening Word line breaks and is not an output error.

## Provenance limit

This record was compiled from the archived files and the retrospective confirmation that the model was rerun under the stated group conditions. The shared link provides access to the visible conversation, but I did not preserve independent platform telemetry or execution-time prompt/file snapshots. The hashes identify the archived DOCX and tracker copies only.

## Retrospective run-condition confirmation — 2026-11-15

The retrospective run-condition confirmation recorded on 2026-11-15 was that the same prompt text and source files were used within each case/service group, each run started in a fresh conversation with default mode and settings, and model selection was the only planned difference: GPT-6 Instant for ChatGPT and Gemini 3.1 Pro for Gemini. Execution-time prompt snapshots, timestamps, and independent platform telemetry were not archived. All three runs in this group are included in within-group consistency analysis on this basis.

