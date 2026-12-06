# AI-Assisted Security-by-Design Process Guide for Organizations with Limited Cybersecurity Capacity Study Artifacts

This repository contains the study materials and evidence for a human-governed, AI-assisted Security-by-Design process guide for organizations with limited cybersecurity capacity. Manuscript drafts and private working notes are excluded.

## Contents

- `study-artifacts/guide/` — reusable process guide, input schema, and STRIDE method.
- `study-artifacts/evaluation/` — frozen scenarios, prompts, protocol, rubric/reference sets, and editable diagrams.
- `study-artifacts/materials/` — the source files in the frozen IT/OT model packets, with searchable line-reference extracts in `text-extracts/`. Optional and explicitly excluded source materials are omitted. See the source manifest for scope, editions, hashes, and attribution/licensing notes.
- `data/runs/` — report and tracker deliverables for the 12-run evaluation. These are formatted artifacts, not unmodified model conversation exports.
- `data/run-records/` and `data/trial_matrix.csv` — per-run provenance records and a path-resolved matrix of controlled runs, including model labels and evidence limits.
- `data/exploratory/` — four earlier exploratory trials, kept separate from the controlled evaluation. Two Gemini PDF-derived reports are included; shared links to the two ChatGPT outputs are recorded separately.
- `results/` — final descriptive results, exploratory review, audit ledgers, and searchable run-text extractions used for item locators.
- `CHECKSUMS.csv` — repository-relative SHA-256 checksums and file sizes for package files (the checksum file itself is excluded).

## Reading order

1. `results/Stage_3_Evaluation_Results.md` — results and interpretation boundaries.
2. `study-artifacts/evaluation/protocol/04_Source_Packet_Manifest.md` — source scope and study packet.
3. `study-artifacts/evaluation/` — case inputs, prompts, protocol, and my evaluation method.
4. `data/trial_matrix.csv`, `data/run-records/`, and `data/runs/` — model/run mapping, provenance, and archived deliverables.
5. `results/audit-ledgers/` — detailed coding and integrity records.

## Scope and limitations

The controlled analysis covers 12 report-and-tracker pairs across two modeled cases and two services, with three runs per service and case. Run conditions were confirmed retrospectively. Shared conversation links for all runs are listed in `data/trial_matrix.csv`; separate local raw exports and independent platform telemetry are not archived. Output coding was AI-assisted, with no independent second evaluator. The results are descriptive and do not establish adoption, compliance, security improvement, operational safety, or real-world effectiveness.

The exploratory trials are development evidence only and are excluded from controlled repeated-run metrics. The controlled runs used GPT-6 Instant and Gemini 3.1 Pro; the separate exploratory runs used GPT-6 Instant and Gemini 3.8 Flash. See `data/exploratory/README.md` and `results/Exploratory_Trial_Review.md`.

## Status

The 12-run Stage 3 analysis is closed. Historical drafts, withdrawn analyses, and superseded evaluation outputs are excluded. `results/audit-ledgers/Artifact_Integrity.json` provides SHA-256 checks for all 24 report/tracker deliverables.
