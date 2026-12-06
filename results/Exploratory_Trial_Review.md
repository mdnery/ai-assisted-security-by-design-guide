# Exploratory Trial Review

**Prepared:** November 14, 2026  
**Purpose:** Record a structured review of the preserved Gemini exploratory reports and the available contemporaneous notes for the ChatGPT exploratory runs. This is a process and traceability review, not source validation, rubric scoring, or evidence of solution efficacy.

## Materials and review boundary

- The two preserved Gemini exploratory outputs were reviewed from the available PDF-derived text: one IT report and one OT report.
- The [exploratory run index](../data/exploratory/README.md) links to the shared ChatGPT conversations for the IT and OT scenarios. The four exploratory trials were separate from the 12 runs in the Stage 3 evaluation.
- The report/tracker pairs currently in the IT and OT run archive are tracked separately in the status reconciliation. Their presence does not establish that they are the four exploratory runs, and unresolved provenance means they are not silently merged into this review.
- Exact run metadata, input/attachment evidence, and original response exports remain incomplete. The PDFs contain extensive prompt text as well as generated report content, so the preserved rendering is not treated as an unchanged raw conversation export.

## Review observations

### IT exploratory report

- The task embedded in the report requests systematic screening of the supplied SP 800-53 and ASVS catalogs and asks for source IDs, scenario evidence, and rationale. The report is therefore an attempt under that instruction; its structure or catalog-sized tables do not independently establish that every item was screened correctly.
- The report separates scenario facts, modeled design, and inference in several sections and includes conditional applicability and open evidence needs. These are useful traceability features to preserve in later controlled outputs.
- Exact standards mappings and candidate coverage remain unverified. No independent source-by-source audit or frozen-rubric coding was completed as part of this review, and no completeness or quality rate is assigned.

### OT exploratory report

- The report explicitly states that the supplied SP 800-82 Rev. 3 Appendix F material is truncated and labels unavailable control text as not verifiable from the supplied packet. This is an important limitation on any control-level mapping claim.
- It distinguishes some modeled choices and open decisions and lists unresolved questions, including the operational workflow for vendor sessions, whether and how file transfer is permitted, SCADA-to-PLC protocol enforcement, session recording, historian-proxy rules, clock synchronization, and incident authority.
- The report also develops detailed candidate architectures and verification ideas. Those remain hypotheses or recommendations for human review; this review did not validate their source citations, safety fit, or implementation feasibility.

### ChatGPT exploratory reports

- The November 1 summary records that the IT output explicitly left full-catalog screening and exact mapping incomplete.
- The same record says the OT output limited its Overlay mapping to family-level screening. It also summarizes candidate discussion areas, including remote vendor access, OT DMZ boundaries, engineering workstation/PLC integrity, historian flow, recovery, monitoring, and safe operations.
- These points are retained as prior documented observations only. The shared ChatGPT conversation links opened during this review, but the page view did not expose the complete responses for line-by-line reassessment. The November 1 summary therefore remains the basis for the observations above.

## Implications for the next evaluation phase

1. Preserve exploratory runs as development evidence only; do not include them in repeated-run metrics unless a documented protocol review establishes comparability.
2. Keep source availability and access limitations visible in the run record. A prompt instruction to screen a full catalog does not prove that the source was accessible or that screening was complete.
3. For controlled collection, capture original responses and run metadata at generation time; separately retain formatted reports and trackers as derived artifacts.
4. Before scoring, reconcile the IT archive conflict and OT run records, freeze the analyzable set, and then apply the frozen rubric item by item with exact text, denominator, and rationale.
5. Independently verify standards IDs and source passages before reporting mapping accuracy or coverage. Human decisions about applicability, conditional status, operational safety, and acceptance remain part of the evaluation.

## Status

The preserved Gemini PDFs received a structured exploratory review. ChatGPT review remains limited to the dated summary because the page view did not expose the complete shared responses for direct, line-by-line inspection. No output rubric coding, metric calculation, catalog completeness audit, citation validation, or efficacy evaluation was completed.

