# Run Artifact and Provenance Record

**Run ID:** GEMINI-IT-R01  
**Case:** IT-Portal  
**Run date:** 2026-11-15 (my collection record)  
**Collection status:** I archived the replacement report and tracker under the frozen case-ID prefix.

## Run details

- Shared conversation: [GEMINI-IT-R01](https://share.gemini.google/XuohV9AnATts). A separate local raw export is not saved.

- Service/model: Gemini 3.1 Pro (the model I selected; the shared conversation is linked above).
- Prompt: I used SBD-EVAL-IT; I did not preserve an execution-time prompt snapshot or hash.
- Source packet: My extraction of the report's availability section did not let me confirm whether all expected IDs (IT-S01–IT-S07) were listed. I later confirmed that I used the same IT source files for this case/service group; attachment ingestion was not independently recorded.
- Case identifier: `IT-Portal`.
- Execution timestamp and failures/retries: I did not record these contemporaneously. I later confirmed the session and settings as stated below.
- Original response: I can access the conversation through the shared link above. I did not save a separate local export; the DOCX is a formatted report.

## Current archived deliverables

- Report: `data/runs/IT/Gemini/IT-Portal_[Pro3_1][Run1]_Guidance_Report.docx` — 40053 bytes; SHA-256 `D7D2192E0C7E26C9B3D9D9532DCA3D31E8D79AE60466A7473D49867D92CA3BF4`
- Tracker: `data/runs/IT/Gemini/IT-Portal_[Pro3_1][Run1]_Controls_and_Actions_Tracker.xlsx` — 7594 bytes; SHA-256 `2764EEAB760DB7F662986802F768C70311B5C6F6EF85604DD18522E614B36E43`

## DOCX source-availability text

- Case ID: IT-PortalCase domain: Information Technology (IT)Available sources from the supplied packet:- NIST Cybersecurity Framework (CSF) 2.0, NIST CSWP 29- NIST SP 800-160 Vol. 1 Rev. 1- NIST SP 800-53 Rev. 5, Release 5.2.0- NIST SP 800-53A Rev. 5, Release 5.2.0- OWASP Application Security Verification Standard (ASVS) v5.0.0- NIST SSDF v1.1 final baseline and v1.2 Initial Public Draft (SP 800-218 Rev. 1 IPD)- STRIDE-01 method (v1.1)Missing/Unverifiable sources: None expected. All listed sources are attached and verifiable.

## Provenance limit

This record was compiled from the archived files and the retrospective confirmation that the model was rerun under the stated group conditions. The shared link provides access to the visible conversation, but I did not preserve independent platform telemetry or execution-time prompt/file snapshots. The hashes identify the archived DOCX and tracker copies only.

## Retrospective run-condition confirmation — 2026-11-15

The retrospective run-condition confirmation recorded on 2026-11-15 was that the same prompt text and source files were used within each case/service group, each run started in a fresh conversation with default mode and settings, and model selection was the only planned difference: GPT-6 Instant for ChatGPT and Gemini 3.1 Pro for Gemini. Execution-time prompt snapshots, timestamps, and independent platform telemetry were not archived. All three runs in this group are included in within-group consistency analysis on this basis.
