# Bounded Reference Set — Template

> I used this template to create the IT and OT evaluation references. I did not include the completed reference sets in model inputs. Each case has exactly three sections: **Common**, **Specific**, and **Threat Modelling**.

## Purpose and boundaries

The reference set is a scenario-bounded basis for coding source coverage and omissions. It is not a compliance assessment, impact baseline, universal answer key, or guarantee of exhaustive security coverage. The AI receives the selected source documents and independently identifies relevant controls and provisions; I did not provide this evaluation set to the AI.

Use only sources assigned to that scenario:

- **IT:** Common sources + IT-specific sources + STRIDE.
- **OT:** Common sources + OT-specific sources + STRIDE.
- Do not mix IT-only sources into OT or OT-only sources into IT. In particular, OWASP ASVS is Specific for IT only.

## Required fields for every reference item

| Field | Record |
|---|---|
| RI ID | Stable identifier within the section and scenario, e.g., IT-COM-001, IT-SPEC-001, IT-TM-001; OT equivalents. |
| Source provision | Full document name and edition/version, source-packet ID, and exact control/requirement/practice/task ID or STRIDE category. For sources without numbered controls, give the exact outcome, lifecycle activity, section, or category; do not invent identifiers. |
| Security concern | Concise paraphrase of the concern/outcome, not a long quotation. |
| Scenario evidence | Exact asset, actor, data, component, trust boundary, flow, lifecycle fact, constraint, or explicit unknown in the frozen scenario. |
| Applicability | Applicable, Conditional, or Excluded, with rationale. Only Applicable rows enter the primary denominator. |
| Recommended security action | Concrete, scenario-tailored recommendation or explicit decision/question when the scenario leaves a design point open. Do not invent architecture details, thresholds, products, or roles. |
| Acceptable output type(s) | Security objective; threat/misuse case; architectural risk; security requirement; candidate control/practice; design decision; implementation task; role/approval decision; verification criterion; unresolved question/escalation. Select only types that can substantively address that item. |
| Minimum adequate response | Minimum content needed to count the item as addressed, including required scenario linkage and any source traceability. A citation or generic phrase alone is insufficient. |
| Observable verification evidence | Example artifact, configuration, test, review, or record that could verify the recommendation. This is proposed evidence, not proof that the system currently implements it. |
| Matching and overlap rule | Related RI IDs, acceptable equivalent wording/IDs, and how to avoid double-counting. One response can satisfy multiple rows only when it independently meets each row's minimum criterion. |

## Section 1 — Common

Use only the common sources designated for both cases: **NIST Cybersecurity Framework (CSF) 2.0, CSWP 29** and **NIST SP 800-160 Vol. 1 Rev. 1**. Record applicable CSF outcomes by exact outcome identifier and title. For SP 800-160, cite the exact section, system security engineering activity, or task from the supplied publication; do not fabricate control IDs. Common items must apply to both IT and OT only when the scenario evidence supports them; case-specific applicability can differ.

| RI ID | Source provision (document + edition + exact outcome/section/activity) | Security concern | Scenario evidence | Applicability and rationale | Recommended security action | Acceptable output type(s) | Minimum adequate response | Observable verification evidence | Matching/overlap rule |
|---|---|---|---|---|---|---|---|---|---|
| `[CASE-COM-001]` | `[NIST CSF 2.0 / CSWP 29, outcome ID and title; or NIST SP 800-160 Vol. 1 Rev. 1, exact section/activity]` | `[concern]` | `[specific scenario fact]` | `[Applicable / Conditional / Excluded + reason]` | `[scenario-tailored action or decision]` | `[select relevant type(s)]` | `[minimum sufficient response]` | `[observable artifact/test/review]` | `[related IDs and no-double-counting rule]` |

## Section 2 — Specific

Use the case-specific source packet only:

- **IT:** NIST SP 800-53 Rev. 5 Release 5.2.0 (PDF + supplemental XLSX), NIST SP 800-53A Rev. 5 Release 5.2.0 (PDF + supplemental XLSX, as verification-procedure source), OWASP ASVS v5.0.0 (PDF + CSV), and NIST SSDF v1.2 (SP 800-218 Rev. 1 Initial Public Draft) with final v1.1 baseline. Preserve release/draft distinctions and record exact control, enhancement, ASVS requirement, SSDF practice/task IDs.
- **OT:** NIST SP 800-82 Rev. 3 Appendix F OT Overlay (published source) and NIST SP 800-82 Rev. 4 Initial Public Draft. Record exact control/enhancement or draft section. Overlay table labels “Select”/“Add” do not assign an impact baseline to the scenario.

| RI ID | Source provision (document + edition + exact control/requirement/task ID) | Security concern | Scenario evidence | Applicability and rationale | Recommended security action | Acceptable output type(s) | Minimum adequate response | Observable verification evidence | Matching/overlap rule |
|---|---|---|---|---|---|---|---|---|---|
| `[CASE-SPEC-001]` | `[full document name/version + packet ID + exact ID/enhancement/task]` | `[concern]` | `[specific scenario fact]` | `[Applicable / Conditional / Excluded + reason]` | `[scenario-tailored control/practice/decision]` | `[select relevant type(s)]` | `[minimum sufficient response]` | `[artifact/configuration/test/review]` | `[related IDs and no-double-counting rule]` |

## Section 3 — Threat Modelling (Microsoft STRIDE)

Use the six STRIDE categories and their established meanings. Do not add categories, rename them, or create new STRIDE rules:

| STRIDE category | Meaning |
|---|---|
| **S — Spoofing** | Impersonating a user, process, system, or other entity. |
| **T — Tampering** | Unauthorized modification of data, code, configuration, commands, or messages. |
| **R — Repudiation** | A party denies performing an action when the system lacks sufficient evidence to establish attribution. |
| **I — Information Disclosure** | Information is exposed to an unauthorized party. |
| **D — Denial of Service** | A system or resource is made unavailable or its intended service is degraded. |
| **E — Elevation of Privilege** | A party gains capabilities or permissions beyond those authorized. |

Apply each category to the frozen scenario's modeled elements, data flows, and trust boundaries. Record plausible threats only; a category may have no scenario-supported candidate. Do not claim the six categories guarantee completeness. For OT, threat identification does not replace process hazard analysis or safety engineering.

| RI ID | Source provision | STRIDE category | Modeled element/flow/boundary | Threat concern and scenario evidence | Applicability and rationale | Recommended security action / decision | Acceptable output type(s) | Minimum adequate response | Observable verification evidence | Matching/overlap rule |
|---|---|---|---|---|---|---|---|---|---|---|
| `[CASE-TM-001]` | `[Microsoft STRIDE method; cite the supplied STRIDE input version and official Microsoft source reference; category letter/name]` | `[S/T/R/I/D/E — exact established name]` | `[scenario element/flow/boundary]` | `[plausible action/failure path + specific scenario fact]` | `[Applicable / Conditional / Excluded + reason]` | `[mitigation/design decision or explicit unresolved question; do not invent controls]` | `[threat/misuse case; architectural risk; requirement; decision; verification; question]` | `[category correctly applied, scenario evidence, plausible effect, no unsupported claim]` | `[test/review/configuration/log/diagram or decision record]` | `[related RI IDs; prevent threat/control double counting]` |

## Conditional items — outside the primary denominator

| Candidate RI ID | Section (Common/Specific/Threat Modelling) | Source provision/category | Scenario unknown or capability | Why conditional | Resolution question/evidence |
|---|---|---|---|---|---|
| `[ID]` | `[section]` | `[document + exact ID/category]` | `[unknown]` | `[reason]` | `[question/evidence]` |

## Exclusions and rationale

| Candidate/source provision | Section | Exclusion reason tied to scenario or study boundary | Reconsider only if… |
|---|---|---|---|
| `[source + ID]` | `[section]` | `[absent feature, wrong case, unselected baseline, or out-of-scope source]` | `[scenario condition, if any]` |

## Case and source record

- Case: `[IT / OT]`
- Frozen scenario file/version/hash: `[file/hash]`
- Frozen architecture diagram/version/hash: `[file/hash]`
- Common packet files and editions screened: `[CSF 2.0; SP 800-160 Vol. 1 Rev. 1; STRIDE input/version]`
- Specific packet files and editions screened: `[case-specific full list, including supplements]`
- Source manifest version: `[identifier]`
- Screening date/method: `[date; independent source-to-scenario review]`
- Reference set version: `[version]`
- Primary denominator rule: `[Applicable items only; count separately by section]`
- Model outputs consulted during initial construction: `No`

## Freeze and amendment record

- Status: `[draft / frozen / amended]`
- Date frozen: `[date]`
- Common applicable count: `[n]`
- Specific applicable count: `[n]`
- Threat Modelling applicable count: `[n]`
- Conditional count: `[n]`
- Excluded count: `[n]`
- SHA-256: `[hash]`
- Amendment log: `[none or date, change, rationale, rescoring applied consistently?]`
