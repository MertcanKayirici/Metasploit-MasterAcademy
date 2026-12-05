
# Metasploit Workflow Reference

A structured workflow is essential for using the Metasploit Framework effectively, safely, and consistently.

Metasploit is more than a collection of modules. It provides an environment for organizing security assessments, discovering services, researching vulnerabilities, validating security findings, managing sessions, and documenting results.

This reference presents an end-to-end workflow for authorized security assessments and controlled laboratory environments.

The emphasis is on methodology, preparation, evidence collection, controlled validation, and responsible cleanup.

---

## Table of Contents

1. [Understanding the Metasploit Workflow](#1-understanding-the-metasploit-workflow)
2. [Phase 1 — Authorization and Scope](#2-phase-1--authorization-and-scope)
3. [Phase 2 — Environment Preparation](#3-phase-2--environment-preparation)
4. [Phase 3 — Project and Workspace Organization](#4-phase-3--project-and-workspace-organization)
5. [Phase 4 — Reconnaissance and Discovery](#5-phase-4--reconnaissance-and-discovery)
6. [Phase 5 — Service Identification](#6-phase-5--service-identification)
7. [Phase 6 — Vulnerability Research](#7-phase-6--vulnerability-research)
8. [Phase 7 — Module Analysis](#8-phase-7--module-analysis)
9. [Phase 8 — Controlled Vulnerability Validation](#9-phase-8--controlled-vulnerability-validation)
10. [Phase 9 — Session Management](#10-phase-9--session-management)
11. [Phase 10 — Evidence Collection](#11-phase-10--evidence-collection)
12. [Phase 11 — Cleanup](#12-phase-11--cleanup)
13. [Phase 12 — Reporting](#13-phase-12--reporting)
14. [End-to-End Workflow Example](#14-end-to-end-workflow-example)
15. [Workflow Checklists](#15-workflow-checklists)
16. [Common Workflow Mistakes](#16-common-workflow-mistakes)
17. [Knowledge Check](#17-knowledge-check)
18. [Official References](#18-official-references)

---

## 1. Understanding the Metasploit Workflow

A penetration testing workflow is a sequence of organized activities used to assess the security of a system or network.

The exact process depends on the engagement, authorization, objectives, and environment.

### General Workflow

```text
Authorization and Scope
          |
          v
Environment Preparation
          |
          v
Project Organization
          |
          v
Reconnaissance
          |
          v
Service Identification
          |
          v
Vulnerability Research
          |
          v
Module Analysis
          |
          v
Controlled Validation
          |
          v
Evidence Collection
          |
          v
Cleanup
          |
          v
Reporting
```

### Workflow Objectives

A structured workflow helps you:

- Keep activities within the authorized scope.
- Maintain consistent assessment records.
- Identify exposed services.
- Research potential vulnerabilities.
- Select appropriate validation methods.
- Reduce unnecessary system impact.
- Preserve evidence.
- Produce reproducible findings.
- Document remediation recommendations.

### Important Distinction

Metasploit Framework and Metasploit Pro share many underlying concepts, but their interfaces and capabilities differ.

This document focuses primarily on the command-line Metasploit Framework and `msfconsole`.

Some official Rapid7 workflow documentation describes Pro-specific projects, scanning interfaces, task chains, and reporting features. Those features should not automatically be assumed to exist in the standalone Framework.

---

## 2. Phase 1 — Authorization and Scope

Before using any security assessment tool, establish what is authorized.

Authorization defines the boundaries of the assessment.

### 2.1 Define the Objective

Examples of assessment objectives:

- Identify exposed network services.
- Review service configurations.
- Validate a known vulnerability in a lab.
- Assess a web application.
- Review database exposure.
- Evaluate patch effectiveness.

### 2.2 Define the Scope

Document:

| Scope Element | Description |
|---|---|
| Target systems | Authorized hosts and applications |
| Network ranges | Approved IP ranges |
| Exclusions | Systems that must not be tested |
| Assessment period | Approved testing window |
| Permitted techniques | Explicitly authorized activities |
| Restrictions | Prohibited actions |
| Contacts | Responsible technical contacts |
| Stop conditions | Conditions requiring immediate suspension |

### 2.3 Establish Safety Boundaries

An assessment should have clear restrictions.

For example:

- No testing outside approved addresses.
- No destructive testing.
- No disruption of production services.
- No unauthorized credential access.
- No persistence mechanisms.
- No unnecessary collection of personal data.
- No activity after authorization expires.

### Scope Checklist

- [ ] Written authorization obtained.
- [ ] Targets identified.
- [ ] Excluded systems documented.
- [ ] Permitted activities defined.
- [ ] Testing window confirmed.
- [ ] Stop conditions established.

**Rule:** If authorization or scope is unclear, stop and clarify before proceeding.

---

## 3. Phase 2 — Environment Preparation

A reliable environment reduces unexpected errors during an assessment.

### 3.1 Verify the Framework Installation

Start by checking the installed Framework version.

```bash
msfconsole --version
```

Launch the console:

```bash
msfconsole
```

Inside the console:

```text
version
help
```

### 3.2 Check Database Availability

Inside `msfconsole`:

```text
db_status
```

If database functionality is required, verify that the database service and connection are configured correctly.

From a terminal:

```bash
msfdb status
```

A database is optional for many basic Framework operations.

### 3.3 Verify the Working Environment

Record:

- Operating system.
- Framework version.
- Installation method.
- Database status.
- Network interface.
- Lab configuration.
- Relevant dependencies.

### 3.4 Review Configuration

Inspect:

- User configuration.
- Custom module paths.
- Installed plugins.
- Startup resource scripts.
- Database settings.
- Logging configuration.

Avoid changing a working environment unnecessarily.

### Preparation Checklist

- [ ] Metasploit installed.
- [ ] Console starts correctly.
- [ ] Framework version recorded.
- [ ] Dependencies available.
- [ ] Database checked if required.
- [ ] Lab connectivity verified.
- [ ] Configuration reviewed.
- [ ] Sensitive information protected.

Related references:

- [12 — Metasploit File System](12_Metasploit_File_System.md)
- [14 — Common Troubleshooting](14_Common_Troubleshooting.md)

---

## 4. Phase 3 — Project and Workspace Organization

Assessment data should be organized so that findings from different environments do not become mixed.

### 4.1 Understand Workspaces

Metasploit Framework supports workspaces through its database integration.

A workspace helps organize hosts, services, vulnerabilities, and other assessment information.

### 4.2 Check Database Status

```text
db_status
```

### 4.3 Inspect Available Workspaces

```text
workspace
```

### 4.4 Create a Workspace

```text
workspace -a <WORKSPACE_NAME>
```

### 4.5 Switch Workspaces

```text
workspace <WORKSPACE_NAME>
```

### 4.6 Review Workspace Information

```text
workspace
```

### Example Naming Convention

| Assessment Type | Example Workspace |
|---|---|
| Local lab | `local_lab` |
| Web application lab | `web_lab` |
| Network assessment | `network_lab` |
| Training environment | `training_01` |

Use descriptive names that do not expose confidential client or organization information.

### Why Workspace Organization Matters

It helps:

- Separate assessment records.
- Avoid mixing unrelated hosts.
- Maintain historical information.
- Organize service inventories.
- Review findings consistently.

### Workspace Checklist

- [ ] Correct workspace selected.
- [ ] Assessment data separated.
- [ ] Workspace naming documented.
- [ ] Database availability verified.

Related reference: [10 — Database Commands](10_Database_Commands.md).

---

## 5. Phase 4 — Reconnaissance and Discovery

Reconnaissance is the process of gathering information about authorized systems.

Its purpose is to understand the environment before making technical assumptions.

### 5.1 Identify Authorized Hosts

Start with the approved target list.

Document:

- IP addresses.
- Hostnames.
- Network ranges.
- System owners.
- Environment type.

### 5.2 Identify Network Services

Service discovery helps determine which applications are exposed.

Common services include:

| Service | Common Port |
|---|---:|
| SSH | 22 |
| HTTP | 80 |
| HTTPS | 443 |
| DNS | 53 |
| SMB | 445 |
| RDP | 3389 |
| MSSQL | 1433 |
| MySQL | 3306 |
| PostgreSQL | 5432 |

See [13 — Common Ports and Services](13_Common_Ports_and_Services.md).

### 5.3 Review Discovery Information

For each authorized host, record:

- IP address.
- Hostname.
- Operating system, if identified.
- Open ports.
- Service names.
- Service versions.
- Discovery timestamp.

### 5.4 Store Results

When database integration is available, Metasploit can store host and service information.

Useful commands:

```text
hosts
services
```

These commands help review information already present in the active workspace.

### Discovery Checklist

- [ ] Authorized hosts identified.
- [ ] Excluded hosts respected.
- [ ] Services documented.
- [ ] Port states recorded.
- [ ] Service identification reviewed.
- [ ] Findings stored in the correct workspace.

**Important:** An open port is an observation, not proof of a vulnerability.

---

## 6. Phase 5 — Service Identification

After discovery, identify what is actually running on each exposed port.

### 6.1 Verify Service Identity

Do not rely exclusively on conventional port assignments.

For example:

```text
8080/tcp open http
```

An HTTP service may run on port 8080 instead of port 80.

### 6.2 Review Version Information

Where available, document:

- Product name.
- Product version.
- Operating system.
- Protocol.
- TLS configuration.
- Relevant service banners.

### 6.3 Identify Configuration Risks

Examples include:

- Unencrypted remote administration.
- Publicly accessible database interfaces.
- Unsupported software versions.
- Excessive service permissions.
- Weak authentication configuration.
- Unnecessary network exposure.

### 6.4 Distinguish Observation from Conclusion

| Observation | Conclusion |
|---|---|
| TCP port 22 is open | SSH appears accessible |
| HTTP service identified | A web service is available |
| Product version is old | Further patch research is required |
| Database port is open | Database exposure should be reviewed |
| Service banner is present | Additional identification evidence is available |

Do not declare a vulnerability solely because a service is exposed or appears outdated.

### Service Analysis Checklist

- [ ] Service identity verified.
- [ ] Version information recorded.
- [ ] Configuration reviewed.
- [ ] Exposure evaluated.
- [ ] Potential security issues documented.
- [ ] Uncertain findings marked as unconfirmed.

---

## 7. Phase 6 — Vulnerability Research

Vulnerability research connects service information with known security issues.

### 7.1 Gather Evidence

Potential evidence includes:

- Product version.
- Operating system.
- Configuration.
- Security advisories.
- Vendor documentation.
- CVE references.
- Scanner results.

### 7.2 Understand CVE and CVSS

A CVE identifies a publicly disclosed vulnerability.

CVSS provides a standardized way to communicate vulnerability severity.

However:

- A CVE match does not prove exploitability.
- CVSS is not a complete risk assessment.
- Environmental conditions can change actual risk.
- Configuration and exposure matter.

### 7.3 Research Vulnerability Requirements

Before considering a validation method, determine:

- Affected product.
- Affected versions.
- Required configuration.
- Authentication requirements.
- Network exposure requirements.
- Known limitations.
- Potential impact.

### 7.4 Record Research Findings

| Field | Example |
|---|---|
| Host | Authorized lab host |
| Service | Example web service |
| Version | Identified version |
| Vulnerability | Candidate CVE |
| Evidence | Vendor advisory |
| Confidence | Unconfirmed |
| Next step | Review validation requirements |

### Research Checklist

- [ ] Product identified.
- [ ] Version verified.
- [ ] Advisory reviewed.
- [ ] Vulnerability conditions understood.
- [ ] Potential impact assessed.
- [ ] Confidence level recorded.

---

## 8. Phase 7 — Module Analysis

Metasploit modules provide reusable functionality for security assessment and vulnerability validation.

Selecting a module requires understanding its purpose and requirements.

### 8.1 Search for Modules

Use the console search functionality.

```text
search <KEYWORD>
```

Examples:

```text
search http
search smb
search ssh
search type:auxiliary
search type:exploit
```

These are module discovery examples, not recommendations to execute the returned modules.

### 8.2 Inspect a Module

Use:

```text
info <MODULE_PATH>
```

Review:

- Module description.
- Module type.
- References.
- Required options.
- Supported targets.
- Check functionality.
- Platform compatibility.
- Architecture requirements.
- Potential side effects.

### 8.3 Understand Module Types

| Module Type | Main Purpose |
|---|---|
| Auxiliary | Supporting assessment and information gathering |
| Exploit | Validating or exploiting a vulnerability |
| Payload | Defining post-exploitation communication or execution behavior |
| Post | Operations involving established sessions |
| Encoder | Encoding-related functionality |
| NOP | NOP generation |
| Evasion | Evasion-related functionality |

### 8.4 Evaluate Module Suitability

A module should not be selected merely because its name resembles a discovered service.

Verify:

- Vulnerability applicability.
- Product and version requirements.
- Target platform.
- Architecture.
- Required options.
- Potential impact.
- Authorization.

### Module Analysis Checklist

- [ ] Module purpose understood.
- [ ] Module documentation reviewed.
- [ ] References verified.
- [ ] Required options identified.
- [ ] Compatibility evaluated.
- [ ] Side effects understood.
- [ ] Scope confirmed.

Related references:

- [02 — Module Categories](02_Module_Categories.md)
- [03 — Auxiliary Modules](03_Auxiliary_Modules.md)
- [04 — Exploit Modules](04_Exploit_Modules.md)
- [08 — Msfconsole Options](08_Msfconsole_Options.md)

---

## 9. Phase 8 — Controlled Vulnerability Validation

Vulnerability validation determines whether a suspected security issue is actually present and relevant.

Validation should use the least intrusive method capable of producing sufficient evidence.

### 9.1 Understand the Difference

| Activity | Purpose |
|---|---|
| Vulnerability research | Identify a possible security issue |
| Configuration review | Inspect security-relevant settings |
| Non-invasive validation | Gather evidence without exploitation |
| Controlled exploitation | Confirm a vulnerability under approved conditions |
| Remediation verification | Determine whether a fix resolved the issue |

### 9.2 Review Check Functionality

Some Metasploit exploit modules implement a `check` method.

The purpose of `check` is to evaluate whether the target appears to meet conditions associated with the vulnerability.

Possible results include:

- Appears vulnerable.
- Appears safe.
- Detected.
- Unknown.
- Unsupported.

The exact result types depend on the module.

A check result is not always definitive proof.

### 9.3 Prefer Low-Impact Validation

Before considering intrusive testing:

1. Review vendor advisories.
2. Compare identified versions.
3. Review configuration.
4. Check available non-invasive validation methods.
5. Determine whether the finding can be confirmed without exploitation.

### 9.4 Establish Stop Conditions

Stop validation if:

- The target is outside scope.
- The system becomes unstable.
- Unexpected service disruption occurs.
- Sensitive data is encountered.
- The approved testing window ends.
- Authorization is withdrawn.

### Validation Checklist

- [ ] Vulnerability requirements reviewed.
- [ ] Target is in scope.
- [ ] Least intrusive validation considered.
- [ ] Potential side effects assessed.
- [ ] Stop conditions established.
- [ ] Results documented accurately.

**Important:** This academy does not treat successful exploitation as the default measure of assessment quality. Reliable evidence and controlled validation are more important.

---

## 10. Phase 9 — Session Management

A session represents an active communication context managed by Metasploit.

Sessions may be associated with different payload and module types.

### 10.1 Inspect Available Sessions

```text
sessions
```

Or:

```text
sessions -l
```

### 10.2 Understand Session Types

Common examples include:

- Shell sessions.
- Meterpreter sessions.
- Other module-specific session types.

### 10.3 Backgrounding and Termination

Backgrounding and terminating are different operations.

| Action | Meaning |
|---|---|
| Background | Return to the main console while retaining an active session |
| Terminate | Close the session |
| Disconnect | Communication is no longer available |

### 10.4 Session Documentation

Record:

- Session identifier.
- Session type.
- Associated authorized host.
- Creation time.
- Assessment purpose.
- Cleanup status.

### 10.5 Session Safety

Do not keep sessions open unnecessarily.

Avoid using sessions to access unrelated systems, collect unnecessary personal information, or establish persistence.

Related references:

- [05 — Payload Types](05_Payload_Types.md)
- [06 — Meterpreter Commands](06_Meterpreter_Commands.md)
- [09 — Session Management](09_Session_Management.md)

---

## 11. Phase 10 — Evidence Collection

Evidence supports assessment findings and makes them reproducible.

Evidence should be relevant, minimal, and securely stored.

### 11.1 Evidence Types

Examples include:

- Service identification results.
- Version information.
- Relevant configuration output.
- Error messages.
- Module check results.
- Authorized screenshots.
- Relevant application responses.
- Vendor advisory references.

### 11.2 Evidence Quality

Good evidence should be:

| Attribute | Description |
|---|---|
| Relevant | Directly supports the finding |
| Accurate | Reflects observed behavior |
| Reproducible | Can be independently verified |
| Timestamped | Includes when it was collected |
| Traceable | Identifies the source |
| Protected | Stored securely |
| Minimal | Avoids unnecessary sensitive data |

### 11.3 Evidence Structure

A practical directory structure:

```text
assessment/
│
├── scope/
│   └── authorization.md
│
├── discovery/
│   └── service-inventory.md
│
├── findings/
│   ├── finding-001.md
│   └── finding-002.md
│
├── evidence/
│   ├── finding-001/
│   └── finding-002/
│
└── reports/
    └── final-report.md
```

### 11.4 Evidence Metadata

For each item, record:

- Evidence identifier.
- Related finding.
- Collection date.
- Source system.
- Collection method.
- Integrity information, when appropriate.
- Sensitivity classification.

### 11.5 Protect Assessment Data

Evidence may contain:

- Internal IP addresses.
- Hostnames.
- User information.
- Configuration details.
- Credentials.
- Session-related data.

Use access controls and retention policies.

Do not publish confidential evidence in public repositories.

---

## 12. Phase 11 — Cleanup

Cleanup ensures that assessment activity does not leave unnecessary resources behind.

### 12.1 Review Active Sessions

```text
sessions -l
```

Determine which sessions belong to the assessment.

### 12.2 Review Background Jobs

```text
jobs
```

Identify jobs associated with the assessment and determine whether they should remain active.

### 12.3 Close Unnecessary Sessions

Terminate sessions that are no longer required and are within the authorized cleanup scope.

### 12.4 Review Temporary Resources

Check for:

- Unnecessary background jobs.
- Temporary files.
- Unused test accounts created for the lab.
- Temporary configuration changes.
- Test services.
- Resource scripts that should not run again.

### 12.5 Verify System State

Where appropriate, confirm that:

- Temporary changes have been reverted.
- Test resources have been removed.
- No unexpected services remain.
- Assessment sessions are closed.
- Required logs and evidence are preserved.

### Cleanup Checklist

- [ ] Active sessions reviewed.
- [ ] Background jobs reviewed.
- [ ] Unnecessary sessions closed.
- [ ] Temporary changes reverted.
- [ ] Test artifacts reviewed.
- [ ] Evidence preserved.
- [ ] Cleanup completion documented.

---

## 13. Phase 12 — Reporting

Reporting communicates what was assessed, what was discovered, and what should be improved.

A good report distinguishes confirmed findings from assumptions.

### 13.1 Recommended Report Structure

```text
Security Assessment Report
│
├── Executive Summary
├── Assessment Objectives
├── Scope and Limitations
├── Methodology
├── Environment Overview
├── Findings Summary
├── Detailed Findings
├── Evidence
├── Risk Assessment
├── Remediation Recommendations
├── Cleanup Confirmation
└── Appendix
```

### 13.2 Finding Structure

Each finding should include:

| Field | Description |
|---|---|
| Finding ID | Unique identifier |
| Title | Short finding name |
| Affected asset | Host or application |
| Severity | Risk classification |
| Description | What was discovered |
| Evidence | Supporting observations |
| Impact | Potential consequence |
| Likelihood | Probability of occurrence |
| Recommendation | Suggested remediation |
| References | Supporting advisories or documentation |
| Status | Open, fixed, accepted, or unconfirmed |

### 13.3 Distinguish Finding Confidence

Use clear status labels.

| Status | Meaning |
|---|---|
| Confirmed | Sufficient evidence supports the finding |
| Likely | Strong evidence exists but confirmation is incomplete |
| Unconfirmed | Additional validation is required |
| False Positive | Evidence does not support the reported issue |
| Remediated | The issue has been corrected and verified |

### 13.4 Risk Assessment

Severity should consider more than a CVSS score.

Consider:

- Technical impact.
- Exposure.
- Exploitability.
- Required privileges.
- Business impact.
- Existing security controls.
- Asset importance.

### 13.5 Remediation Recommendations

Recommendations should be specific and practical.

Examples:

- Apply vendor security updates.
- Restrict unnecessary network exposure.
- Enforce strong authentication.
- Disable obsolete protocols.
- Correct excessive permissions.
- Enable appropriate monitoring.
- Review firewall policies.

### Reporting Checklist

- [ ] Scope documented.
- [ ] Methodology explained.
- [ ] Findings supported by evidence.
- [ ] Confidence levels included.
- [ ] Risks prioritized.
- [ ] Remediation recommendations provided.
- [ ] Sensitive data removed.
- [ ] Cleanup confirmed.

---

## 14. End-to-End Workflow Example

This example demonstrates how to organize a controlled local lab assessment.

It uses inspection and documentation commands rather than an exploit execution sequence.

### Scenario

An authorized training environment contains a local test host.

The objective is to identify its exposed services, organize the results, and research potential configuration issues.

### Step 1 — Start Metasploit

```bash
msfconsole
```

### Step 2 — Verify the Framework

```text
version
help
```

### Step 3 — Check Database Availability

```text
db_status
```

### Step 4 — Create a Lab Workspace

```text
workspace -a training_lab
```

### Step 5 — Verify the Active Workspace

```text
workspace
```

### Step 6 — Review Existing Host Data

```text
hosts
services
```

These commands inspect information already stored in the database.

### Step 7 — Research a Service

For example, if the inventory contains an HTTP service:

```text
search http
```

Review relevant module documentation:

```text
info <MODULE_PATH>
```

### Step 8 — Record the Finding

Document:

- Host identifier.
- Service.
- Port.
- Version, if available.
- Supporting evidence.
- Potential configuration issue.
- Confidence level.
- Recommended next step.

### Step 9 — Review Sessions and Jobs

```text
sessions -l
jobs
```

### Step 10 — Preserve Results and Clean Up

Ensure that the required assessment records are preserved and that unnecessary sessions or jobs are closed.

### Step 11 — Prepare the Report

Summarize:

- Scope.
- Discovery results.
- Service inventory.
- Research findings.
- Validation status.
- Recommendations.
- Cleanup status.

### Example Workflow Summary

| Phase | Result |
|---|---|
| Authorization | Scope confirmed |
| Preparation | Framework verified |
| Organization | Workspace created |
| Discovery | Existing host data reviewed |
| Identification | Services reviewed |
| Research | Relevant documentation examined |
| Validation | Evidence assessed |
| Cleanup | Sessions and jobs reviewed |
| Reporting | Findings documented |

---

## 15. Workflow Checklists

### Before Assessment

- [ ] Obtain written authorization.
- [ ] Define scope and exclusions.
- [ ] Confirm assessment objectives.
- [ ] Identify permitted techniques.
- [ ] Prepare the test environment.
- [ ] Verify Metasploit installation.
- [ ] Check database status if needed.
- [ ] Establish evidence storage.

### During Assessment

- [ ] Stay within scope.
- [ ] Record discovered hosts.
- [ ] Identify services accurately.
- [ ] Research vulnerabilities.
- [ ] Review module documentation.
- [ ] Evaluate compatibility.
- [ ] Prefer low-impact validation.
- [ ] Record supporting evidence.
- [ ] Monitor system behavior.
- [ ] Stop when required by the engagement rules.

### After Assessment

- [ ] Review active sessions.
- [ ] Review background jobs.
- [ ] Close unnecessary sessions.
- [ ] Revert temporary changes.
- [ ] Preserve required evidence.
- [ ] Protect sensitive data.
- [ ] Prepare findings.
- [ ] Document remediation.
- [ ] Verify cleanup.
- [ ] Deliver the report.

---

## 16. Common Workflow Mistakes

| Mistake | Why It Is a Problem | Better Approach |
|---|---|---|
| Testing without authorization | Creates legal and operational risk | Confirm written scope first |
| Assuming an open port is vulnerable | Port exposure does not prove a vulnerability | Perform evidence-based research |
| Selecting modules by name alone | Similar names do not guarantee compatibility | Read module documentation |
| Ignoring required options | Leads to invalid configuration | Review module options |
| Ignoring architecture | Can cause compatibility problems | Verify platform and architecture |
| Treating scanner results as proof | Automated results can contain false positives | Validate findings |
| Keeping sessions open | Creates unnecessary operational risk | Perform cleanup |
| Ignoring database context | Can mix assessment data | Use separate workspaces |
| Collecting excessive data | Creates privacy and storage risks | Collect minimum necessary evidence |
| Failing to document findings | Makes results difficult to reproduce | Maintain evidence and records |
| Using destructive troubleshooting | Can cause data loss | Diagnose before changing state |
| Confusing Framework and Pro features | Leads to incorrect workflow assumptions | Verify product edition and capabilities |

---

## 17. Knowledge Check

### Questions

**1. What should happen before any security assessment begins?**

A. Select an exploit module  
B. Obtain authorization and define scope  
C. Start a session  
D. Generate a payload  

**2. What is the main purpose of a Metasploit workspace?**

A. Change the operating system  
B. Organize assessment data  
C. Generate payloads  
D. Modify network interfaces  

**3. Does an open port prove that a vulnerability exists?**

A. Always  
B. Only for TCP  
C. No  
D. Only for database services  

**4. What should you review before selecting a module?**

A. Only its name  
B. Its documentation, requirements, and compatibility  
C. Only its file size  
D. Only its directory  

**5. What is the purpose of vulnerability validation?**

A. Collect unrelated data  
B. Determine whether a suspected issue is real and relevant  
C. Keep sessions open  
D. Modify every target  

**6. What should happen to unnecessary sessions after an assessment?**

A. Leave them active indefinitely  
B. Close them during cleanup  
C. Transfer them to another target  
D. Ignore them  

**7. What makes evidence useful?**

A. It is unrelated to the finding  
B. It is accurate, relevant, and traceable  
C. It contains as much personal information as possible  
D. It has no timestamp  

**8. What should a professional report contain?**

A. Only a list of open ports  
B. Findings, evidence, impact, and recommendations  
C. Only module names  
D. Only command history  

**9. What is the preferred approach when a non-invasive validation method is sufficient?**

A. Use a destructive test  
B. Prefer the lower-impact method  
C. Ignore the vulnerability  
D. Execute unrelated modules  

**10. Why is cleanup important?**

A. It removes the need for reporting  
B. It ensures unnecessary assessment resources are not left behind  
C. It changes the Framework version  
D. It deletes all evidence  

### Answer Key

| Question | Answer |
|---|---|
| 1 | B |
| 2 | B |
| 3 | C |
| 4 | B |
| 5 | B |
| 6 | B |
| 7 | B |
| 8 | B |
| 9 | B |
| 10 | B |

---

## 18. Official References

- [Rapid7 — Metasploit Quick Start Guide](https://docs.rapid7.com/metasploit/quick-start-guide/)
- [Rapid7 — Metasploit Framework](https://help.metasploit.com/Content/framework/about-msf.html)
- [Rapid7 — Discovery Scan](https://docs.rapid7.com/metasploit/discovery-scan/)
- [Rapid7 — Managing the Database](https://docs.rapid7.com/metasploit/managing-the-database/)
- [Rapid7 — Validating a Vulnerability](https://docs.rapid7.com/metasploit/validating-a-vulnerability/)
- [Rapid7 — Scanning and Managing Hosts](https://docs.rapid7.com/metasploit/scanning-and-managing-hosts/)
- [Metasploit — Using Metasploit](https://docs.metasploit.com/docs/using-metasploit/basics/using-metasploit.html)
- [Metasploit — Module Documentation](https://docs.metasploit.com/docs/using-metasploit/basics/module-documentation.html)
- [Metasploit — Database Support](https://docs.metasploit.com/docs/using-metasploit/intermediate/metasploit-database-support.html)

---

## Related References

- [01 — Msfconsole Commands](01_Msfconsole_Commands.md)
- [02 — Module Categories](02_Module_Categories.md)
- [03 — Auxiliary Modules](03_Auxiliary_Modules.md)
- [04 — Exploit Modules](04_Exploit_Modules.md)
- [05 — Payload Types](05_Payload_Types.md)
- [06 — Meterpreter Commands](06_Meterpreter_Commands.md)
- [07 — MSFVenom Reference](07_MSFVenom_Reference.md)
- [08 — Msfconsole Options](08_Msfconsole_Options.md)
- [09 — Session Management](09_Session_Management.md)
- [10 — Database Commands](10_Database_Commands.md)
- [11 — Resource Scripts](11_Resource_Scripts.md)
- [12 — Metasploit File System](12_Metasploit_File_System.md)
- [13 — Common Ports and Services](13_Common_Ports_and_Services.md)
- [14 — Common Troubleshooting](14_Common_Troubleshooting.md)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
