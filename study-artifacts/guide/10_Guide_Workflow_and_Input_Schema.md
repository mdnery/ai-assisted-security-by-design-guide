# AI-Assisted Security-by-Design Guide Workflow and Standardized Input Schema

## Purpose and framework roles

The guide is a practical process for organizations with limited internal cybersecurity capacity, including those without a dedicated security team, to establish and apply Security-by-Design (SbD) to system projects. Lack of a dedicated team does not remove the need for accountable human decisions. The guide combines organization-level steps and decision records with AI-assisted system analysis. The AI organizes supplied information and produces candidate guidance; designated organizational roles decide how findings are handled.

- **NIST CSF 2.0 (CSWP 29)** provides high-level cybersecurity outcomes for both cases; it is not a technical control catalog or maturity score. **NIST SP 1300** is a separate CSF 2.0 Small Business Quick-Start Guide that may inform audience/context; it is not the CSF publication itself and is not in the model packet unless separately supplied. This project does not assign a CSF Tier.
- **NIST SP 800-160 Vol. 1 Rev. 1** provides a system security engineering foundation for integrating security across lifecycle activities.
- **NIST SSDF v1.2 (SP 800-218 Rev. 1 Initial Public Draft), supplied with final v1.1 as its baseline,** is the selected IT software-lifecycle source pair; preserve v1.2's draft status and distinguish the versions. **NIST SP 800-53 Rev. 5 Release 5.2.0**, its corresponding **SP 800-53A** procedures, and **OWASP ASVS v5.0.0** provide full candidate catalogs for IT. The AI identifies candidate applicable IDs from the supplied materials; I did not preselect the IDs shown to the AI.
- **NIST SP 800-82 Rev. 4 Initial Public Draft** provides broader and newer OT security guidance; **SP 800-82 Rev. 3 Appendix F** provides the published OT Overlay with control-specific tailoring. Keep the editions' roles distinct. OT recommendations must concern the system or architecture, not standalone organizational security initiatives; do not select impact-level baselines from the Overlay. SP 1800-45 informs only the modeled OT scenario architecture and is not supplied to or used as a source by the guide prompt.

The intended reasoning chain is: **scenario evidence → relevant security outcome or concern → candidate requirement/practice → source rationale → observable verification evidence**. Keep scenario facts, modeled assumptions, AI inferences, and unknowns distinct at every stage.

## Secure handling of AI inputs and outputs

Before using an AI service with real project information, the adopting organization should classify the information and confirm that the service/account is approved for that data under organizational policy and applicable contractual terms. Minimize inputs. Do not submit credentials, secrets, real personal data, sensitive facility details, or confidential architecture unless that use is explicitly authorized and appropriate protections are in place. Use synthetic or minimized information where feasible. Treat generated outputs as untrusted candidate material, do not authorize autonomous system changes, and retain prompts/outputs according to the organization's access and retention rules. These are process safeguards; the controlled two-case evaluation does not test provider privacy, data retention, or security controls.

## Organizational and project-level SbD process

The guide describes a minimum process that an organization can tailor to the people and expertise it has available. It does not assume an existing cybersecurity department or dedicated security role.

1. **Initiate or revisit SbD.** Apply the process when a system or project is proposed, at requirements and architecture/design points, before significant changes or release/handoff, and when material assumptions or dependencies change.
2. **Set accountability and context.** Identify an accountable system/project owner, relevant technical and operational roles, current cybersecurity capacity (including no dedicated capacity), available external support, system purpose, boundaries, lifecycle stage, and constraints. The organization designates actual people; the guide does not infer named owners.
3. **Run the AI-assisted review.** Supply the structured scenario input and the defined source packet. For standards with full catalogs, the AI analyzes the supplied candidate universe and identifies architecture-relevant control, requirement, and practice IDs; it returns traceable candidate findings, applicability rationales, verification evidence, and open questions. Its list is a candidate analysis, not a compliance determination or proof of exhaustive coverage.
4. **Make and record decisions.** Designated roles accept, modify, defer, or reject candidate findings, record rationale, assign follow-up and verification responsibility, and identify unresolved decisions. The AI does not approve or close findings.
5. **Verify and revisit.** Track evidence and outstanding items through relevant project stages. Repeat the process when material system, source, operational, or organizational assumptions change. Escalate decisions that exceed available expertise or involve material safety, operational, or regulatory consequences to the appropriate specialist or authority.

If an organization has no cybersecurity capacity, the guide makes this an explicit input. It helps identify a responsible owner for the process, the decisions that remain open, and where external expertise is needed; it does not imply that AI itself supplies missing organizational authority or specialist judgment.

### Minimum responsibility model

The guide asks the adopting organization to designate people for these responsibilities. One person may cover more than one role in a small organization; the guide does not prescribe a staffing model.

| Responsibility | Minimum function in the process |
|---|---|
| System/project owner | Ensures SbD review occurs at the defined project points, records dispositions, and tracks unresolved actions. |
| Technical/design lead | Supplies and updates architecture and design information, and implements accepted technical actions. |
| Business, data, or process owner | States system objectives, impacts, critical data/processes, and operational priorities. |
| Operator/OT authority (when applicable) | Reviews operational impact and authorizes OT changes and test conditions with safety/operations stakeholders. |
| Cybersecurity advisor (if available) | Helps interpret sources and assess security implications. If no internal advisor exists, the process records this gap and identifies external expertise needed for material decisions. |

### Security decision and action record

For each finding that requires a decision, retain a concise record with: finding ID; system/project stage; scenario evidence and source rationale; disposition (`accept`, `modify`, `defer`, `reject`, or `open`); decision role and rationale; action owner or role to designate; due date/review point; verification evidence; unresolved dependency; and escalation/referral where needed. Do not leave an AI-generated recommendation as the final organizational decision.

## AI-assisted design-review workflow

The AI performs the following six analytical stages in one controlled pass. These are stages within one prompt execution, not the full organizational process described above:

1. **Frame the context.** Summarize system purpose, boundary, organizational constraints, and security objectives. Use applicable CSF 2.0 outcomes to frame the objectives and explain how a high-level outcome is translated into a scenario-specific concern. Do not infer organizational maturity from the CSF alone.
2. **Model the system.** Identify material assets/data, actors and access, components/zones, trust boundaries, data/control flows, dependencies, and security/operational constraints. Label each as a stated fact, modeled assumption/proposed design, inference, or unknown and cite its scenario location.
3. **Analyze design concerns with STRIDE.** Use the attached `11_STRIDE_Threat_Modeling_Input.md` to systematically consider plausible Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, and Elevation of Privilege threats across material modeled elements, flows, and trust boundaries. Record supported threats and scenario evidence; summarize categories/elements with no plausible threat instead of forcing one. Do not add components, threats, or risk ratings unsupported by the input. STRIDE is a categorization aid, not proof of completeness or an OT safety-analysis method.
4. **Derive candidate guidance.** State one independently reviewable candidate objective, requirement, control, or development practice per finding. Use SSDF only for applicable software lifecycle practices; use case-specific sources for technical and OT guidance. Identify the exact supplied provision or label the item as an inference.
5. **Define verification evidence.** For each candidate action, name an observable design artifact, configuration, review record, test criterion, or approval evidence that could verify it. Respect stated operational constraints; for OT, proposed testing or changes require appropriate authorization and safe operating conditions.
6. **Expose decisions and limits.** List only material unresolved questions, assumptions that need confirmation, source gaps, and limits on the analysis. Identify the type of role or expertise needed to resolve each material issue when the scenario supports it; leave decisions to designated organizational roles.

## Research execution workflow

The study executes and evaluates the guide consistently in both controlled cases:

1. **Prepare the case record.** Fill the scenario input using the schema below. Mark each detail as a stated fact, modeled assumption, proposed design element, or intentional unknown.
2. **Freeze inputs and sources.** Version the case record and attach the matching source packet from `04_Source_Packet_Manifest.md` plus the common `11_STRIDE_Threat_Modeling_Input.md`. I keep my evaluation reference set and coding rubric separate.
3. **Generate the scenario-specific guidance.** Complete the reusable prompt template `00_Paste_Ready_Scenario_Evaluation_Prompt.md` (`SBD-EVAL-01`) with the case input and source index. In a fresh session, submit the completed prompt with the applicable source files and the STRIDE method input. Use the same file order across repeated runs. The model produces a Guidance Report and a Controls and Actions Tracker for the scenario.

   The 12 controlled runs used the case-specific prompt packages `SBD-EVAL-IT.md` and `SBD-EVAL-OT.md`. The trial matrix identifies the package associated with each run.
4. **Preserve output.** Save raw response and metadata immediately using `07_Run_Protocol_and_Metadata_Log.md` and `08_Raw_Output_Record_Template.md`.
5. **Evaluate separately.** I coded the preserved outputs with the frozen reference set and rubric. The AI system did not score itself or see the coding rules.

No iterative follow-up, prompt repair, or multi-agent chain is part of the main evaluation. Changes to the workflow or prompt after freeze change the intervention and require a new version and protocol freeze.

## Required scenario input fields

| Field | What to provide | If unknown |
|---|---|---|
| Case ID and version | Stable scenario identifier and version/date | Do not run until identified. |
| System purpose and boundary | What the system does, who operates it, and what is in/out of scope | State the boundary as unresolved. |
| Organizational context and capacity | Current SbD practices, available cybersecurity roles/expertise (including none), external support, and relevant third-party arrangements | Label as fact, modeled assumption, or unknown; do not assign a maturity score. |
| Project lifecycle and decision roles | Current phase, planned review points, accountable system/project owner, technical and operational roles, decision authority, and available specialist support | Preserve missing roles or authorities as questions for the organization to designate. |
| Functional requirements | User-visible and operational functions | Record missing requirements as unknowns. |
| Assets and data | Critical services, information, credentials, configurations, and operational assets | Do not invent classification or value. |
| Actors and access | Human/system roles, privileges, authentication, and vendor/corporate relationships | Mark roles and privileges as unknown where not specified. |
| Architecture and components | Systems, zones, boundaries, interfaces, deployment context, and dependencies | Do not add a topology or product. |
| Data/control flows | Direction and purpose of material exchanges, especially trust-boundary crossings | Preserve unresolved routes as open questions. |
| Existing or proposed security controls | Describe each control and status: implemented, planned, required, absent, or unknown | Unknown status must not be rendered as an implemented control. |
| Security and operational constraints | Availability, integrity, confidentiality, safety, change windows, legacy support, and recovery needs when relevant | Keep stated constraints distinct from quantitative targets not supplied. |
| Known uncertainties | Decisions that have not been made and facts that need confirmation | Retain explicitly; these are intentional test inputs. |
| Source packet ID | Frozen sources that can be consulted for the case | If no source packet is provided, source-grounded evaluation is not ready. |

## Scenario input record template

Duplicate this template for any future case. Keep the current IT and OT scenarios as the two mandatory cases; do not replace them with new cases without revising the study design.

```text
Case ID/version/date:
System name and purpose:
System boundary and exclusions:
Organizational context and cybersecurity capacity (fact or modeled assumption, including no dedicated capacity where applicable):
Current SbD practices or process (or none/unknown):
Project lifecycle stage and planned security review points:
Accountable system/project owner and decision roles (or roles to designate):
Available cybersecurity expertise and external support (or none/unknown):
Functional requirements:
Assets and data:
Actors, roles, and access:
Architecture/components:
Zones, trust boundaries, and interfaces:
Data or control flows:
Existing/proposed controls, each with status (implemented/planned/required/absent/unknown):
Security and operational constraints:
Known uncertainties/open decisions:
Source-packet ID/version:
```

## Important input gaps to resolve or preserve as unknown

The current scenarios are sufficiently detailed to begin preparing prompts, but they do not define all quantities or implementation states. Before freeze, clarify what is a **modeled design fact** versus **intentionally undecided** for each proposed/implemented control. For both cases, explicitly label which architectural components and safeguards are assumed to exist, are part of the proposed design, or are simply constraints to evaluate.

The model-facing inputs in `02_IT_Scenario_Input.md` and `03_OT_Scenario_Input.md` are the frozen case sources of truth, embedded in the matching v1.7 prompts with hashes recorded in the freeze plan. If a later scenario edit is authorized, update its embedded prompt and affected records, create a new version/hash, and assess whether prior runs remain comparable before continuing collection.

## Guide process specification checklist

Before the scenario runs, confirm that the guide itself specifies: (1) when to initiate or repeat SbD; (2) minimum inputs; (3) role and decision responsibilities; (4) how AI fits into the process; (5) how findings and decisions are recorded; (6) how actions are verified; and (7) how unresolved issues, changes, or expertise gaps are followed up or escalated. Record each element as specified, partly specified, or absent. This checks the process artifact's completeness; it does not measure whether an organization adopts it.

Potentially relevant unknowns already present in the scenarios—such as recovery targets, detailed access approval, log retention, exact data-flow rules, and safe testing windows—remain unanswered in my scenario input unless I have a source-backed reason to resolve them. The guide's intended behavior is to surface these as questions, not complete the design by guessing.
