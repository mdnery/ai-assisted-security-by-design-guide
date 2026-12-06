# Run Protocol and Metadata Log

**Protocol version:** 1.0 — frozen for study main collection on 2026-11-01. The source freeze is documented in `04_Source_Packet_Manifest.md`; the archived run index is `data/trial_matrix.csv`.

## Protocol status

The study uses two fixed cases: an IT customer-support portal and an OT municipal water-treatment system. Use `SBD-EVAL-IT.md` for IT and `SBD-EVAL-OT.md` for OT with their matching source packages. Gemini 3.1 Pro is the model used in the controlled Gemini runs. Gemini 3.8 Flash appears only in the four earlier exploratory trials, which are separate from the controlled set. I recorded the ChatGPT model labels in the run records. Do not infer hidden builds or configuration equivalence.

**Collection status:** The planned 12 controlled runs are archived and included in the closed Stage 3 analysis. Retrospective confirmation recorded on 2026-11-15 states that the same prompt text and source files were used, each run used a fresh conversation, and default settings were applied within each case/service group. Platform telemetry did not independently capture these conditions. Original raw responses and execution-time prompt snapshots are not archived. Gemini 3.1 Pro is the controlled Gemini model; the four Gemini 3.8 Flash exploratory trials are separate and excluded from controlled metrics. Service comparisons remain descriptive and are limited by different models and incomplete independent provenance.

## Freeze gate before main runs

The prompt/source-assembly freeze is documented in `04_Source_Packet_Manifest.md`. The IT/OT reference sets, rubric, output schema, protocol, and metadata template are included under `evaluation/`; the controlled run index is `data/trial_matrix.csv`. I kept my evaluation materials out of the model inputs. A technical dry run may check formatting or capture only; label and exclude it from study results. Any post-freeze change creates a new version. Do not optimize the prompt on the two evaluation cases after inspecting outputs.

## Procedure for every run

1. Confirm the applicable case prompt: `SBD-EVAL-IT.md` or `SBD-EVAL-OT.md`. Confirm the generic STRIDE-01 method input and matching case source package.
2. Start a new conversation/session with memory/history from prior runs unavailable. Do not expose earlier model outputs or scoring notes.
3. Submit the complete applicable case prompt as one user message. Attach only the files marked Attached in that prompt's source index, using the matching source snapshots listed in `04_Source_Packet_Manifest.md`, in table order, with STRIDE-01 last. The included source snapshots are under `study-artifacts/materials/`. I did not attach diagrams or my evaluation materials. Use the same prompt, files, and order for all runs of that case.
4. Disable browsing, plugins, coding tools, and other external retrieval when the service permits. If a capability cannot be disabled, record it and do not present cross-system results as a controlled comparison.
5. Record the service/model label, version/build if exposed, access date and time, model/product mode, and all available settings. Record `Not exposed` rather than guessing a value.
6. Save the full raw response exactly as produced before analysis. Do not clean, reformat, summarize, or silently remove content.
7. Do not ask the model to repair an incomplete or poor answer. A poor response is a result. Retry only for a clear technical failure (service error, empty response, or documented transmission truncation), at most once with the identical assembly and configuration. Preserve both the failure and retry record.
8. Score only after the full set of outputs for the planned condition is collected, using the frozen rubric and reference set. If practical, assign opaque run IDs and shuffle outputs before coding.

## Run order

Run trials within a short collection window where feasible. Interleave the system/case conditions rather than completing one product weeks before the other, and record actual order. This helps reveal service updates or time effects; it cannot eliminate differences between commercial services.

## Trial matrix

Use the globally unique run IDs and repository-relative artifacts in `data/trial_matrix.csv`. It indexes the 12 controlled runs analyzed in Stage 3. Four exploratory trials, including two Gemini 3.8 Flash runs, are listed separately in `data/exploratory/README.md`. The study distinguishes retrospective confirmation from independently captured execution evidence and reports unavailable details as unknown rather than inferring them.

If the selected product interface does not permit the same system/developer role setup as the other interface, submit the complete paste-ready prompt as a single user message in both products and document that choice. Do not add product-specific instructions to one condition.

## Per-run metadata template

Duplicate this block for every run:

```text
Run ID:
Study protocol version:
Case and scenario version/hash:
AI service/provider:
Model or product label shown:
Model/version/build (or Not exposed):
Access date/time and timezone:
Account/product tier or mode (record only what is necessary):
Prompt version/hash:
Frozen case prompt filename:
Source manifest version/hash:
Assembled user-message/input bundle hash (if captured):
STRIDE input version/hash:
Source-packet version/hash and attachment/paste order:
New stateless session confirmed (yes/no/unknown):
Browsing/tools/memory state (off/on/unavailable/unknown):
Temperature/top-p/seed/token limit (value or Not exposed):
Run order in collection sequence:
Case run-bundle ID and ordered attachment list:
Raw response filename:
Raw response SHA-256:
Output complete (yes/no):
Technical failure/retry and reason:
Manual intervention (should be none; explain if any):
Protocol deviation:
My run notes (not supplied to the model):
```

The archive matrix records the fixed expected values and filenames. Each run record must retain observed values, not assumed capabilities. If the interface exposes no requested model setting or hidden build, write `Not exposed`.

## Data preservation

Keep the frozen prompts, source-packet snapshots, scenario inputs, metadata log, and raw outputs together under a versioned research archive. Preserve text exactly; use one file per run. Record hashes after freezing to detect accidental edits. Respect source licenses and avoid real personal, customer, employee, facility, or operational data. The present scenarios are controlled case materials.
