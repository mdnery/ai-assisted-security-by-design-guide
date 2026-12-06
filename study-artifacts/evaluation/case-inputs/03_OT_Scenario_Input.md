# OT Scenario Input

Insert only the scenario text below into the `<scenario>` placeholder in `00_Paste_Ready_Scenario_Evaluation_Prompt.md`. Supply the applicable source files and the STRIDE method input separately, as directed by the prompt template.

## Case: Municipal Water Treatment Monitoring and Control

### Modeled remote-maintenance path

The modeled path uses a protected remote-user endpoint, encrypted communications over the external network, MFA, a first firewall into the OT DMZ, a remote-access server in the DMZ, a second firewall separating the DMZ from OT, separately controlled connections initiated from the remote-access server, and logging of remote-access activity. The vendor's default authorized target is the engineering workstation. Access to an HMI or other OT asset requires explicit operational need and a separately constrained rule. Direct vendor connections to PLCs/RTUs are not part of the default path. These are modeled scenario details, not claims about an actual utility deployment. Details not stated below are unknown.

If vendor maintenance requires file transfer, the modeled design expectation is to use an authorized staging workflow that scans files before entry into OT. Whether transfer is needed and how staging, scanning, and approval are implemented remain open design questions.

### 1. Purpose

A municipal water utility is modernizing a small treatment facility by connecting supervisory control and data acquisition (SCADA) systems, programmable logic controllers (PLCs), an historian, and remote maintenance access. The system monitors and controls pumps, valves, and treatment processes.

### 2. Organizational and security-capacity assumptions

- 30–60 employees at the utility/facility.
- OT staff are experienced operators/engineers but have limited formal cybersecurity training.
- There is no dedicated OT security team.
- Maintenance and engineering are partly outsourced.
- The organization uses basic firewalls, antivirus where supported, and periodic backups.
- The operational environment prioritizes availability, process safety, and predictable operation over frequent software changes.

### 3. Functional requirements

- Operators monitor process values through SCADA/HMI.
- PLCs/RTUs control pumps and valves according to programmed logic.
- Historian stores process data for trends and reporting.
- Engineering workstation is used to modify PLC configurations.
- Corporate/engineering personnel need limited access to selected OT information.
- A remote vendor requires maintenance access through a controlled path. The vendor uses a protected endpoint and encrypted connection with MFA; the session terminates at a remote-access server in the OT DMZ between two firewalls. The default target is the engineering workstation. Vendor access to other OT assets requires explicit operational justification and a constrained rule.
- An OT monitoring/SIEM platform passively collects security-relevant telemetry.

### 4. Critical assets

- SCADA server and operator HMI.
- PLC/RTU controllers and their logic/configuration.
- Engineering workstation.
- Process sensors and actuators.
- Historian and process data.
- Network infrastructure and firewall rules.
- Safety/manual fallback procedures and operator controls.

### 5. Architecture

- The remote vendor connects over an externally managed network using encrypted communications and MFA. Firewall A controls entry to the OT DMZ, where a remote-access server authenticates the user, applies access restrictions, and records activity.
- Firewall B separates the OT DMZ from the OT environment and restricts the networks, ports, and protocols permitted across that boundary. The remote-access server initiates a separately controlled connection to the engineering workstation; direct vendor access to PLCs/RTUs is not in the default design.
- Corporate/engineering access and historian data transfer are separate from vendor maintenance. Historian data may be exposed through a read-only transfer path; the corporate access route and approval workflow remain to be specified.
- A historian proxy in the OT DMZ is a modeled design element for the separate read-only transfer path. Its allow-list rules, data direction details, and approval workflow remain to be specified.
- SCADA communicates with PLCs/RTUs.
- PLCs interact with field sensors and actuators controlling pumps and valves.
- Engineering workstation can modify controller configuration.
- Passive monitoring/SIEM collects telemetry without being in the control path.
- Operators retain local/manual fallback controls.

### 6. Important security constraints

- Loss of control availability may interrupt water-treatment operations.
- Unauthorized changes to PLC logic or setpoints could affect the physical process.
- Safety and fail-safe operation must not depend solely on cybersecurity controls.
- Patching and configuration changes must be planned to avoid disrupting operations.
- Remote vendor access is operationally necessary but must be constrained.
- Vendor access should be approved for a defined purpose and period, coordinated with operators, limited to required assets, and revoked when no longer needed. The exact workflow and technical enforcement remain to be defined.
- Some legacy OT components may not support modern authentication agents or endpoint security tooling.

### 7. Known design uncertainties (intentionally included)

- The approval, scheduling, and revocation workflow for vendor sessions is not defined.
- The scope and retention of remote-access logs, and whether full session recording is needed, are not decided.
- The corporate/engineering route to selected OT information and the allowed historian data flow are not fully specified.
- Allow-listing between SCADA and PLC networks is incomplete.
- Backup/restore testing frequency for PLC configurations is not established.
- Time synchronization requirements have not been formalized.
- Incident-response responsibilities between IT, OT operators, and the vendor are unclear.
- The extent of permissible active scanning is not defined.
- Whether maintenance requires file transfer into or out of OT, and any approved staging/inspection method, is not defined.
- If file transfer is required, where scanning occurs and which role approves/releases files are not defined.
