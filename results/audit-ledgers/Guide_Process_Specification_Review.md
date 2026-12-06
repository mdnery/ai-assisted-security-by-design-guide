# Guide-level process specification review

Date: 2026-11-16. This is the rubric's separate review of the written guide, not a seventh scenario-output metric and not a measure of organizational adoption.

**Reviewed guide artifact:** `../../study-artifacts/guide/10_Guide_Workflow_and_Input_Schema.md`. The controlled IT/OT runs used the case-specific prompts `../../study-artifacts/evaluation/prompts/SBD-EVAL-IT.md` and `../../study-artifacts/evaluation/prompts/SBD-EVAL-OT.md`. This review evaluates the written guide workflow separately from those run prompts. It follows the seven elements and P2/P1/P0 anchors in `../../study-artifacts/evaluation/rubric-and-reference-sets/06_Evaluation_Rubric_and_Coding_Guide.md`.

| Element | Code | Evidence and reason |
|---|---|---|
| Trigger and lifecycle points | P2 — specified | `../../study-artifacts/guide/10_Guide_Workflow_and_Input_Schema.md` §Organizational and project-level SbD process, step 1 and step 5: initiate at proposed projects/requirements/architecture, before significant change or release/handoff, and revisit when assumptions/dependencies change. |
| Minimum inputs | P2 — specified | Same file, `Required scenario input fields` and `Scenario input record template`: purpose/boundary, capacity/roles, lifecycle, functions, assets, actors/access, architecture, flows, controls/status, constraints, uncertainties and packet ID are enumerated; unknowns are preserved. |
| Roles and decisions | P2 — specified | Same file, `Minimum responsibility model` and `Security decision and action record`: accountable system/project, technical and operational roles, decision role, action owner and verifier are identified as roles to designate; actual decisions remain human. |
| AI's role | P2 — specified | Same file, `Purpose and framework roles` and `AI-assisted design-review workflow`: AI organizes supplied facts, models context, considers STRIDE and derives candidate guidance; it does not decide, approve, close findings, establish compliance or infer maturity. |
| Records | P2 — specified | Same file, `Security decision and action record`: finding ID, stage, evidence/source rationale, disposition, decision role/rationale, owner, date/review point, verification evidence, unresolved dependency and escalation are recorded. |
| Verification | P2 — specified | Same file, AI workflow stage 5 and research workflow steps 4–5: each action names an observable artifact/configuration/review/test/approval; OT tests require authorization and safe conditions; preserved outputs are separately evaluated. |
| Escalation and follow-up | P2 — specified | Same file, organizational process step 5, responsibility model and AI workflow stage 6: material changes trigger review; outstanding evidence is tracked; expertise gaps and safety/operational/regulatory decisions are escalated to appropriate specialists/authority. |

**Result:** 7 P2, 0 P1, 0 P0. This rates process specification in the document only. It does not show that an organization adopted the workflow or that every model output followed it.
