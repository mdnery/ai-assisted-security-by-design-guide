# Threat Modeling Method Input: STRIDE

**Input ID:** STRIDE-01  
**Version:** 1.1 — generic method input  
**Purpose:** Provide a reusable explanation of threat modeling and the STRIDE threat-categorization method. This file contains methodology only. It contains no system, organization, architecture, or scenario-specific facts.

## 1. What threat modeling is

Threat modeling is a structured way to examine a system's design, identify plausible ways security objectives could be violated, and inform decisions about risk treatment. It makes design assumptions and security questions explicit early enough to influence requirements and architecture. A threat model is an analytical model of a stated system scope; it is not proof that every threat has been found, that controls are effective, or that a system is secure or compliant. A **threat** is a potential cause or action that could adversely affect an asset or security objective. A **vulnerability** is a weakness that could be exploited or triggered. A **threat scenario** describes a plausible path by which a threat could affect the system. **Risk** is assessed using the relevant organization or project criteria; this method input defines no risk scale or scoring formula.

STRIDE is a method for categorizing potential threats. It helps analysts ask consistent questions about system elements and interactions. The categories guide analysis; they are not a list of controls, a risk-rating scale, or a requirement to report a threat in every category.

## 2. Information used in a threat model

Use the supplied system description and other authoritative inputs to establish:

- the system purpose, scope, security objectives, and relevant lifecycle point;
- assets, data, users, other actors, and external dependencies;
- processes, components, interfaces, data stores, and interactions;
- data flows and trust boundaries, preferably represented in a system or data-flow diagram;
- stated safeguards, assumptions, constraints, and unresolved questions; and
- any source material that will later support requirements, mitigations, or verification.

This file defines none of those system facts. Take them only from the other inputs supplied for the analysis. Keep stated facts, proposed or modeled design, inference, and unknown information distinct. If an input is ambiguous or unavailable, record the limitation instead of filling it in from guesswork.

## 3. STRIDE categories

Consider the six categories below against relevant system elements, interactions, and trust boundaries. The questions are prompts for analysis, not findings by themselves.

| Category | General question | Commonly affected security property |
|---|---|---|
| **Spoofing** | Could an entity falsely claim the identity of another entity? | Authentication |
| **Tampering** | Could information, code, configuration, or other system state be changed without authorization? | Integrity |
| **Repudiation** | Could an entity deny an action because reliable evidence is absent or insufficient? | Non-repudiation |
| **Information Disclosure** | Could information be exposed to an entity not authorized to receive it? | Confidentiality |
| **Denial of Service** | Could an action or failure prevent authorized use of a system function or resource? | Availability |
| **Elevation of Privilege** | Could an entity gain authority beyond that intended by its permissions? | Authorization |

The property associations are commonly used mappings in Microsoft's STRIDE guidance. A threat can involve more than one category. Do not rename, add, merge, or force categories; record only plausible threats supported by the supplied system model.

## 4. A repeatable threat-modeling workflow

1. **Set scope and objectives.** State what system or change is being analyzed, the design boundary, the questions the analysis should answer, and the security objectives supplied by the project.
2. **Build or inspect the system model.** Identify important elements, actors, interactions, data flows, interfaces, and trust boundaries from the supplied description or diagram. Note what is missing. Do not add components or flows without evidence.
3. **Identify threat sources and exposed points.** Examine the actors and dependencies established by the inputs, and the interfaces, interactions, and boundaries through which they affect the system. Consider capabilities or intent only when supported; otherwise record them as unknown. Note where identities, privileges, data, commands, configuration, or resources are exposed to a potential threat path.
4. **Apply STRIDE systematically.** Ask the six category questions for relevant elements and interactions. Consider plausible malicious actions and relevant failure paths. A category that produces no supported threat for an element may be recorded as screened with none identified.
5. **Describe each plausible threat.** State the affected element or flow, the threat action or failure path, the evidence and its status, the potential effect, and any uncertainty. Keep the threat description separate from its proposed mitigation.
6. **Assess and decide treatment.** Use project-defined criteria and relevant supplied standards or other approved sources to assess significance and select candidate mitigations, requirements, owners, and verification evidence. This method input does not define a scoring system or make decisions for accountable people. Record unresolved or accepted risk through the project's governance process.
7. **Review and maintain the model.** Revisit the analysis when system scope, design, dependencies, assumptions, or security objectives materially change. Record the version and reason for each update.

## 5. Recording results

A useful threat register normally records:

- a response-local identifier;
- STRIDE category;
- affected system element, actor, interface, flow, or boundary;
- concise threat action or failure path;
- supporting input evidence and whether it is a fact, modeled design, or inference;
- potential security or operational effect, stated without unsupported precision;
- safeguards only when the inputs establish them, including their status;
- applicability or uncertainty and the reason; and
- any open question that could change the analysis.

Summarize what was examined and what could not be assessed. Do not claim exhaustive discovery. Keep mitigation selection and control mapping in the later analysis step, where the applicable source inputs and organizational decision roles are available.

## 6. Using this method with other source inputs

- Treat this document as a methodology aid. It does not provide facts about the system under review or control requirements.
- Use the supplied system description, diagrams, and other evidence to ground each threat. Use the separately supplied standards and references to support source-based requirements, mitigations, and verification proposals.
- Identify sources by their supplied title, edition, and exact provision. If a needed source or provision is missing or unreadable, state that limitation; do not cite from memory or invent identifiers.
- Separate source-backed recommendations from scenario-derived analysis. A STRIDE category alone does not justify a particular control.
- Adapt the analysis to the system domain and its constraints. STRIDE threat categorization does not replace domain-specific risk, safety, privacy, or engineering analyses that may be required.
- The Microsoft pages cited below contain Microsoft-specific examples. Use them to explain the method and category definitions; do not assume their product examples or mitigations apply to another system.

## References

1. Microsoft, “Threats - Microsoft Threat Modeling Tool,” *Microsoft Learn*. [Online]. Available: https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats. [Accessed: Nov. 1, 2026].
2. Microsoft, “Getting Started - Microsoft Threat Modeling Tool,” *Microsoft Learn*. [Online]. Available: https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-getting-started. [Accessed: Nov. 1, 2026].
3. Microsoft, “Design secure applications on Microsoft Azure,” *Microsoft Learn*. [Online]. Available: https://learn.microsoft.com/en-us/azure/security/develop/secure-design. [Accessed: Nov. 1, 2026].
