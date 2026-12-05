
# Lab 47 — Final CTF Assessment

## 1. Lab Overview

This laboratory is the final practical assessment of Part 09 — CTF and Hack The Box.

It combines the methodologies introduced throughout this section into one structured security assessment exercise.

The objective is to demonstrate that you can plan, organize, investigate, analyze, and document an authorized cybersecurity training challenge.

This laboratory evaluates more than tool usage.

A successful assessment requires:

- Understanding the challenge objective.
- Defining the authorized scope.
- Preparing the assessment environment.
- Performing structured information gathering.
- Identifying exposed services.
- Analyzing technical observations.
- Reviewing relevant Metasploit modules.
- Evaluating evidence.
- Documenting limitations.
- Producing a professional final report.

**Lab Type:** Final Practical Assessment  
**Difficulty:** Intermediate  
**Primary Focus:** End-to-End CTF Assessment  
**Platforms:** Hack The Box or TryHackMe  
**Tools:** Kali Linux, Nmap, Metasploit Framework, Markdown

> **Authorization requirement:** Use only an active HTB or TryHackMe training target explicitly assigned to your account. Follow the platform's current rules and the challenge-specific restrictions.

## 2. Assessment Objectives

By completing this laboratory, you should be able to:

1. Prepare an authorized assessment environment.
2. Understand the challenge requirements.
3. Define the target scope.
4. Verify network connectivity.
5. Collect host and service information.
6. Organize an asset and service inventory.
7. Interpret service identification results.
8. Identify potential security concerns.
9. Inspect relevant Metasploit modules.
10. Distinguish observations from confirmed findings.
11. Maintain an evidence register.
12. Evaluate assessment limitations.
13. Prepare a complete technical report.

## 3. Assessment Scenario

### Scenario — Small Enterprise Training Environment

You have been assigned a fictional enterprise training machine through an authorized cybersecurity platform.

Your responsibility is to conduct a structured assessment of the assigned environment.

The organization wants to understand:

- Which network services are exposed.
- Which software technologies are identifiable.
- Whether service configurations require further review.
- What security observations can be supported by evidence.
- Which areas need additional investigation.
- What defensive recommendations should be considered.

You must produce an assessment report that communicates the results clearly.

### Scenario Information

| Field | Value |
|---|---|
| Assessment Name | Enterprise Training Assessment |
| Platform | HTB / TryHackMe |
| Target | Assigned training machine |
| Assessment Type | Controlled security assessment |
| Difficulty | Intermediate |
| Primary Tool | Metasploit Framework |
| Supporting Tool | Nmap |
| Deliverable | Final Assessment Report |

The scenario is fictional. Use the actual machine information assigned by your selected platform.

## 4. Phase 1 — Assessment Planning

Before starting technical activities, establish the assessment boundaries.

### 4.1 Define the Scope

Record:

- Platform name.
- Challenge or machine name.
- Assigned target IP.
- Authorized activities.
- Restricted activities.
- Assessment start time.
- Assessment end time.
- Relevant platform rules.

### 4.2 Rules of Engagement

Your assessment must follow these principles:

- Interact only with the assigned target.
- Respect platform restrictions.
- Avoid unrelated network addresses.
- Do not perform prohibited denial-of-service activities.
- Do not access other users' environments.
- Do not collect unnecessary sensitive information.
- Stop if the activity exceeds the authorized scope.
- Keep assessment evidence private where required.

### 4.3 Scope Documentation

Create a file named:

`Assessment_Scope.md`

Use this template:

```markdown
# Assessment Scope

## Assessment Information

- Assessment:
- Platform:
- Challenge:
- Target IP:
- Start Date:
- End Date:

## Authorized Scope

Describe the explicitly assigned target.

## Permitted Activities

List the activities allowed by the challenge.

## Restrictions

Document prohibited or restricted activities.

## Assessment Limitations

Describe environmental or technical limitations.

## Authorization Confirmation

Confirm that the selected environment is an authorized
training environment.
```

### 4.4 Planning Checklist

- [ ] Platform selected.
- [ ] Challenge selected.
- [ ] Target identified.
- [ ] Rules reviewed.
- [ ] Scope documented.
- [ ] Restrictions understood.
- [ ] Evidence directory prepared.

## 5. Phase 2 — Environment Preparation

Verify that your assessment environment is functioning correctly.

### 5.1 Operating System

```bash
whoami
```

```bash
uname -a
```

### 5.2 Network Interfaces

```bash
ip addr
```

### 5.3 Routing Information

```bash
ip route
```

### 5.4 Nmap Verification

```bash
nmap --version
```

### 5.5 Metasploit Verification

```bash
msfconsole --version
```

### 5.6 Database Connectivity

Start Msfconsole:

```bash
msfconsole
```

Check the database:

```text
db_status
```

Review workspaces:

```text
workspace
```

### 5.7 Environment Record

| Component | Expected Result |
|---|---|
| Operating System | Identified |
| Network Interface | Available |
| Routing | Reviewed |
| Nmap | Available |
| Metasploit | Available |
| Database | Status recorded |
| Notes Directory | Prepared |

Document any problems before proceeding.

## 6. Phase 3 — Host Discovery

Determine whether the assigned target is reachable.

### 6.1 Verify the Target Address

Confirm the address displayed by the platform.

Do not reuse an address from a previous machine instance without verification.

### 6.2 Review Connectivity

For the assigned target:

```bash
ping -c 4 <TARGET_IP>
```

A successful response indicates that ICMP communication is available.

No response does not necessarily mean that the target is offline.

### 6.3 Review the Network Route

```bash
ip route get <TARGET_IP>
```

Record:

- Target IP.
- Selected network interface.
- Route information.
- Connectivity observations.

### 6.4 Host Discovery Record

| Field | Observation |
|---|---|
| Target | Assigned target |
| ICMP Response | Yes / No / Inconclusive |
| Network Route | Recorded |
| Assessment Scope | Confirmed |
| Evidence ID | EV-001 |

## 7. Phase 4 — Port and Service Enumeration

The purpose of this phase is to build a service inventory.

All scanning must remain within the assigned challenge scope.

### 7.1 TCP Port Inventory

```bash
nmap -sT <TARGET_IP>
```

Save the results:

```bash
nmap -sT -oN ports.txt <TARGET_IP>
```

### 7.2 Service Identification

Use the discovered ports:

```bash
nmap -sV -p <DISCOVERED_PORTS> <TARGET_IP>
```

Save the results:

```bash
nmap -sV -p <DISCOVERED_PORTS> -oN services.txt <TARGET_IP>
```

### 7.3 Interpret the Results

Record:

- Port number.
- Protocol.
- Port state.
- Service name.
- Advertised software version.
- Detection confidence.
- Additional observations.

### 7.4 Service Inventory

| Port | Protocol | Service | Version | Evidence |
|---:|---|---|---|---|
| Example | TCP | HTTP | Identified / Unknown | EV-002 |
| Example | TCP | SSH | Identified / Unknown | EV-003 |

The table contains placeholders. Replace them with actual observations.

### 7.5 Interpretation Rules

Remember:

- An open port does not automatically indicate a vulnerability.
- A service banner may be incomplete or misleading.
- A version number does not prove that a system is vulnerable.
- Network filtering can affect scan results.
- Additional evidence may be required.

## 8. Phase 5 — Service Analysis

Review the services identified during enumeration.

Choose only the sections relevant to the assigned target.

### 8.1 HTTP and HTTPS

Review:

- HTTP response status.
- Server identification.
- Response headers.
- HTTPS availability.
- TLS configuration.
- Redirect behavior.
- Security-related headers.

Example:

```bash
curl -I http://<TARGET_IP>
```

For HTTPS:

```bash
curl -I https://<TARGET_IP>
```

Record observations without assuming that a configuration issue automatically represents an exploitable vulnerability.

### 8.2 SSH

Review:

- Service implementation.
- Advertised version.
- Protocol information.
- Available cryptographic configuration information.
- Administrative exposure.

Example:

```bash
nmap -sV -p 22 <TARGET_IP>
```

Do not perform unauthorized authentication attempts.

### 8.3 SMB

Review:

- SMB availability.
- Protocol dialects.
- Signing configuration.
- Service version.
- Security configuration requirements.

Example:

```bash
nmap -sV -p 139,445 <TARGET_IP>
```

### 8.4 FTP

Review:

- Service implementation.
- Advertised version.
- Response information.
- TLS support.

Example:

```bash
nmap -sV -p 21 <TARGET_IP>
```

### 8.5 Database Services

Review relevant database exposure.

| Port | Common Database |
|---:|---|
| 1433 | Microsoft SQL Server |
| 1521 | Oracle Database |
| 3306 | MySQL |
| 5432 | PostgreSQL |
| 27017 | MongoDB |
| 6379 | Redis |

An exposed database port should be documented as an observation, not automatically classified as a vulnerability.

### 8.6 Service Analysis Checklist

- [ ] Identified services recorded.
- [ ] Relevant versions recorded.
- [ ] HTTP reviewed where applicable.
- [ ] SSH reviewed where applicable.
- [ ] SMB reviewed where applicable.
- [ ] FTP reviewed where applicable.
- [ ] Database services reviewed where applicable.
- [ ] Unknown information documented.
- [ ] Evidence references assigned.

## 9. Phase 6 — Metasploit Module Review

Metasploit is a major component of this academy.

This phase evaluates your ability to identify and inspect relevant modules.

### 9.1 Search for Relevant Modules

Inside Msfconsole:

```text
search type:auxiliary
```

Search by service:

```text
search type:auxiliary http
```

```text
search type:auxiliary ssh
```

```text
search type:auxiliary smb
```

### 9.2 Inspect a Candidate Module

```text
info <MODULE_PATH>
```

Review:

- Module description.
- Intended purpose.
- Supported platforms.
- Available options.
- Required configuration.
- References.
- Potential side effects.

### 9.3 Review Configuration

```text
use <MODULE_PATH>
```

```text
show options
```

```text
show advanced
```

```text
show missing
```

### 9.4 Module Evaluation Record

| Evaluation Field | Description |
|---|---|
| Module Name | Full module path |
| Category | Auxiliary / Exploit / Other |
| Purpose | Intended function |
| Compatibility | Supported target characteristics |
| Required Options | Configuration requirements |
| References | Documentation and advisories |
| Assessment Decision | Relevant / Not Relevant |
| Execution Status | Not Executed / Authorized / Not Applicable |

For this final assessment, module inspection and evaluation are sufficient.

No exploit execution, payload delivery, credential collection, or persistence activity is required.

### 9.5 Module Review Checklist

- [ ] Relevant keyword selected.
- [ ] Candidate module identified.
- [ ] Module documentation inspected.
- [ ] Configuration reviewed.
- [ ] Compatibility considered.
- [ ] Potential side effects considered.
- [ ] Decision documented.

## 10. Phase 7 — Vulnerability Assessment

The next objective is to evaluate whether observations indicate potential security weaknesses.

### 10.1 Observation Categories

| Category | Example |
|---|---|
| Service Exposure | Unnecessary network service |
| Outdated Software | Version potentially outside vendor support |
| Weak Configuration | Insecure protocol configuration |
| Access Control | Excessive permissions |
| Information Disclosure | Unnecessary technical information |
| Missing Protection | Incomplete security control |

These are assessment categories, not automatic vulnerability determinations.

### 10.2 Vulnerability Validation Principles

Before classifying an observation as a vulnerability:

1. Identify the affected asset.
2. Confirm the observed behavior.
3. Review relevant vendor documentation.
4. Check applicable security advisories.
5. Evaluate whether the issue applies to the observed version.
6. Consider configuration and environmental differences.
7. Record validation limitations.
8. Assign an appropriate confidence level.

### 10.3 External References

Use reliable sources:

- NIST National Vulnerability Database.
- MITRE CVE.
- CISA Known Exploited Vulnerabilities Catalog.
- Vendor security advisories.
- Official software documentation.

### 10.4 Finding Classification

| Status | Meaning |
|---|---|
| Observed | Directly identified |
| Suspected | Potential issue requiring validation |
| Corroborated | Supported by additional evidence |
| Validated | Confirmed using an appropriate method |
| Inconclusive | Evidence is insufficient |
| Not Applicable | The condition does not apply |

Do not report an unverified hypothesis as a confirmed vulnerability.

## 11. Phase 8 — Evidence Collection

Evidence must support the conclusions in your assessment report.

### 11.1 Evidence Register

| Evidence ID | Description | Source | Status |
|---|---|---|---|
| EV-001 | Network configuration | Linux terminal | Recorded |
| EV-002 | Port inventory | Nmap | Recorded |
| EV-003 | Service information | Nmap | Recorded |
| EV-004 | HTTP response | curl | Recorded |
| EV-005 | Module documentation | Metasploit | Recorded |

These are example entries.

### 11.2 Evidence Quality

Good evidence should be:

- Relevant.
- Accurate.
- Traceable.
- Clearly labeled.
- Reproducible where possible.
- Protected from unauthorized access.

### 11.3 Evidence Directory

Recommended structure:

```text
Final_Assessment/
│
├── Documentation/
│   ├── Assessment_Scope.md
│   ├── Environment.md
│   └── Final_Report.md
│
├── Evidence/
│   ├── EV-001_Network.txt
│   ├── EV-002_Ports.txt
│   ├── EV-003_Services.txt
│   └── EV-004_HTTP.txt
│
├── Screenshots/
│
└── References/
    └── Sources.md
```

Do not include credentials, private keys, VPN configuration files, or restricted challenge flags in public repositories.

## 12. Phase 9 — Risk Assessment

Not every observation has the same security impact.

Prioritize findings using a consistent risk assessment method.

### 12.1 Risk Factors

Consider:

- Likelihood.
- Potential impact.
- Asset importance.
- Exposure.
- Existing security controls.
- Exploitability evidence.
- Business context.

### 12.2 Example Risk Matrix

| Likelihood | Impact | General Risk |
|---|---|---|
| Low | Low | Low |
| Low | High | Medium |
| Medium | Medium | Medium |
| Medium | High | High |
| High | High | Critical |

This is an illustrative qualitative matrix, not a formal CVSS calculation.

### 12.3 Risk Register

| Finding ID | Observation | Likelihood | Impact | Priority |
|---|---|---|---|---|
| F-001 | Example service exposure | Low | Medium | Low |
| F-002 | Example configuration concern | Medium | High | High |

Use actual evidence when assigning ratings.

## 13. Phase 10 — Remediation Recommendations

Recommendations should address the underlying security issue.

Examples:

| Observation | Recommended Defensive Action |
|---|---|
| Unnecessary service exposure | Restrict access and disable unused services |
| Unsupported software | Upgrade to a supported release |
| Weak protocol configuration | Apply secure protocol settings |
| Excessive permissions | Enforce least privilege |
| Missing security logging | Enable and review relevant logs |
| Unnecessary information disclosure | Reduce exposed technical information |

Recommendations should be specific, practical, and proportionate to the risk.

## 14. Phase 11 — Final Assessment Report

Prepare a complete report using the following structure.

### Required Sections

1. Executive Summary.
2. Assessment Information.
3. Scope and Rules of Engagement.
4. Assessment Environment.
5. Methodology.
6. Host Discovery.
7. Port and Service Inventory.
8. Service Analysis.
9. Metasploit Module Review.
10. Vulnerability Assessment.
11. Evidence Register.
12. Risk Assessment.
13. Findings.
14. Remediation Recommendations.
15. Assessment Limitations.
16. Conclusion.
17. References.

### Executive Summary Requirements

The executive summary should communicate:

- What was assessed.
- Why it was assessed.
- Which major observations were identified.
- The overall assessment limitations.
- Which remediation areas deserve attention.

Avoid unnecessary tool output in the executive summary.

### Technical Finding Template

```markdown
## Finding F-001 — [Finding Title]

**Affected Asset:**

[Asset identifier]

**Severity:**

[Informational / Low / Medium / High / Critical]

**Status:**

[Observed / Suspected / Corroborated / Validated]

**Description:**

Explain the observation.

**Evidence:**

Reference relevant evidence identifiers.

**Security Impact:**

Explain the potential consequences.

**Validation:**

Describe how the observation was evaluated.

**Limitations:**

Document anything that could not be confirmed.

**Recommendation:**

Provide practical defensive guidance.

**References:**

List relevant official sources.
```

## 15. Practical Final Assessment

### Exercise — Complete an Authorized Training Assessment

**Objective:** Complete a structured assessment of one HTB or TryHackMe training machine.

**Environment:** One assigned training target.

**Execution requirements:** Follow the challenge's explicit authorization and restrictions.

### Task 1 — Select the Environment

Choose one active training machine.

Record:

- Platform.
- Challenge name.
- Assigned target.
- Difficulty.
- Assessment objective.

### Task 2 — Prepare the Environment

Verify:

```bash
whoami
```

```bash
ip addr
```

```bash
ip route
```

```bash
nmap --version
```

```bash
msfconsole --version
```

### Task 3 — Document the Scope

Create:

```text
Assessment_Scope.md
```

Include the authorized target and restrictions.

### Task 4 — Perform Information Gathering

Within the assigned target scope, collect the relevant host, port, and service information.

Save the results in the Evidence directory.

### Task 5 — Analyze Services

Review the services identified.

Document:

- Service name.
- Version information.
- Security relevance.
- Configuration questions.
- Evidence source.
- Limitations.

### Task 6 — Review Metasploit

Identify relevant modules and inspect their documentation.

Record why each selected module is relevant or irrelevant.

Do not perform exploitation or payload delivery as part of this final assessment.

### Task 7 — Evaluate Findings

Classify each observation appropriately.

Separate:

- Confirmed observations.
- Suspected weaknesses.
- Validated vulnerabilities.
- Inconclusive results.

### Task 8 — Assess Risk

Prioritize findings based on evidence, likelihood, and potential impact.

### Task 9 — Prepare Recommendations

Create practical defensive recommendations for the identified issues.

### Task 10 — Submit the Report

Create:

```text
Final_Assessment_Report.md
```

Include all required sections.

## 16. Final Submission Checklist

### Planning

- [ ] Challenge selected.
- [ ] Scope confirmed.
- [ ] Rules reviewed.
- [ ] Assessment environment prepared.

### Information Gathering

- [ ] Target information recorded.
- [ ] Network configuration reviewed.
- [ ] Port inventory prepared.
- [ ] Service inventory prepared.

### Analysis

- [ ] Services reviewed.
- [ ] Version information evaluated.
- [ ] Metasploit modules inspected.
- [ ] Observations classified.
- [ ] Evidence organized.

### Reporting

- [ ] Executive summary completed.
- [ ] Scope documented.
- [ ] Methodology documented.
- [ ] Findings written.
- [ ] Risk assessment completed.
- [ ] Recommendations prepared.
- [ ] Limitations documented.
- [ ] References included.
- [ ] Final report reviewed.

## 17. Evaluation Criteria

Use this scoring system to evaluate your work.

| Assessment Area | Points |
|---|---:|
| Scope and Authorization | 10 |
| Environment Preparation | 10 |
| Host and Network Information | 10 |
| Port and Service Enumeration | 15 |
| Service Analysis | 15 |
| Metasploit Module Review | 10 |
| Evidence Management | 10 |
| Risk Assessment | 10 |
| Reporting Quality | 10 |
| **Total** | **100** |

### Performance Levels

| Score | Result |
|---:|---|
| 90–100 | Excellent |
| 80–89 | Very Good |
| 70–79 | Good |
| 60–69 | Needs Improvement |
| Below 60 | Repeat the Assessment |

These are academy learning criteria, not official HTB or TryHackMe scoring rules.

## 18. Knowledge Check

Answer these questions after completing the assessment.

**Question 1:** Why is scope definition necessary before an assessment?

**Question 2:** What is the difference between host discovery and service enumeration?

**Question 3:** Why should service version information be corroborated?

**Question 4:** What should be reviewed before selecting a Metasploit module?

**Question 5:** What is the difference between an observation and a validated vulnerability?

**Question 6:** Why should evidence have unique identifiers?

**Question 7:** Which factors should influence risk prioritization?

**Question 8:** Why should assessment limitations be included in the final report?

**Question 9:** What makes a remediation recommendation actionable?

**Question 10:** Why is the executive summary different from the technical findings section?

## 19. Completion Criteria

This final laboratory is complete when:

- [ ] An authorized training environment has been selected.
- [ ] Assessment scope has been documented.
- [ ] Environment readiness has been verified.
- [ ] Information gathering has been completed.
- [ ] Relevant services have been reviewed.
- [ ] Metasploit module documentation has been inspected.
- [ ] Observations have been classified.
- [ ] Evidence has been organized.
- [ ] Risk has been assessed.
- [ ] Remediation recommendations have been prepared.
- [ ] A complete final report has been produced.
- [ ] The assessment has followed platform rules.

## 20. Part 09 Completion

Congratulations on completing the CTF and HTB laboratory sequence.

You have covered:

- Hack The Box fundamentals.
- HTB enumeration.
- TryHackMe learning environments.
- CTF problem-solving workflows.
- End-to-end CTF assessment methodology.

The next stage of the academy focuses on automation and repeatable workflows.

---

## References

- [Hack The Box — Official Website](https://www.hackthebox.com/)
- [TryHackMe — Official Website](https://tryhackme.com/)
- [CTFtime — CTF Events and Competitions](https://ctftime.org/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Metasploit Documentation](https://docs.metasploit.com/)
- [Rapid7 Metasploit Framework](https://github.com/rapid7/metasploit-framework)
- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final)
- [NVD — National Vulnerability Database](https://nvd.nist.gov/)
- [CISA — Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
