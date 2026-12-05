
# Lab 37 — Internal Network Assessment

## Overview

An internal network assessment evaluates the security posture of systems, services, and network segments within an organization's internal infrastructure.

Unlike an external assessment, an internal assessment considers the environment from an authorized position inside the organization's network.

This laboratory introduces a structured assessment methodology using Metasploit concepts, network inventory practices, service identification, and defensive validation.

**Safety boundary:** All activities must remain within an explicitly authorized lab environment. This laboratory focuses on assessment planning, metadata collection, configuration review, and reporting. It does not provide instructions for unauthorized access, exploitation, credential attacks, or persistence.

## Learning Objectives

By the end of this laboratory, you should be able to:

- Explain the purpose of an internal network assessment.
- Define an assessment scope and Rules of Engagement.
- Identify network assets and services.
- Organize host and service inventory information.
- Understand network segmentation and exposure.
- Interpret assessment findings.
- Document security risks and remediation recommendations.
- Produce a structured internal network assessment report.

## 1. Understanding Internal Network Assessments

An internal network assessment examines the security of an organization's internal network from an approved assessment position.

Typical assessment areas include:

- Network architecture.
- Host inventory.
- Operating-system identification.
- Exposed services.
- Network segmentation.
- Firewall policies.
- Service configuration.
- Vulnerability management.
- Monitoring and logging.
- Asset management.

The goal is to identify security weaknesses and provide actionable recommendations.

### 1.1 Internal vs. External Assessment

| Characteristic | Internal assessment | External assessment |
|---|---|---|
| Assessment position | Inside an authorized network | Outside the organization's network |
| Main focus | Internal assets and segmentation | Internet-facing assets |
| Typical concerns | Internal exposure and access boundaries | Publicly accessible services |
| Network context | Internal routes and segments | Public addressing and perimeter controls |
| Common evidence | Internal inventory and network telemetry | Public service and perimeter observations |

Both assessment types require written authorization and a clearly defined scope.

### 1.2 Assessment Objectives

An internal network assessment may aim to:

1. Identify managed and unmanaged assets.
2. Review exposed network services.
3. Identify outdated or unsupported software.
4. Evaluate network segmentation.
5. Review security configuration.
6. Identify unnecessary service exposure.
7. Assess monitoring and logging coverage.
8. Recommend security improvements.

## 2. Scope and Authorization

Before collecting information, define the assessment boundaries.

### 2.1 Scope Definition

A scope document should identify:

| Field | Description |
|---|---|
| Assessment ID | Unique assessment identifier |
| Organization | Organization requesting the assessment |
| Assessment owner | Responsible contact |
| Authorized networks | Approved network ranges |
| Authorized systems | Approved hosts and devices |
| Excluded systems | Systems that must not be assessed |
| Assessment window | Approved testing period |
| Assessment position | Approved internal network location |
| Permitted activities | Explicitly approved assessment activities |
| Prohibited activities | Activities outside the authorization |
| Emergency contact | Person responsible for escalation |

### 2.2 Rules of Engagement

Rules of Engagement (RoE) define how the assessment must be conducted.

They should address:

- Written authorization.
- Approved source systems.
- Approved destination systems.
- Testing schedule.
- Rate and traffic restrictions.
- Data-handling requirements.
- Evidence retention.
- Incident escalation.
- Stop conditions.
- Reporting responsibilities.

An assessment must stop if an activity exceeds the approved scope or creates an unexpected operational risk.

### 2.3 Scope Verification Checklist

- [ ] Written authorization obtained.
- [ ] Authorized network ranges documented.
- [ ] Excluded systems identified.
- [ ] Assessment window confirmed.
- [ ] Permitted activities documented.
- [ ] Prohibited activities documented.
- [ ] Emergency contact identified.
- [ ] Evidence-handling requirements reviewed.

## 3. Understanding the Internal Network

An internal network may contain multiple logical and physical segments.

Examples include:

| Network segment | Typical purpose |
|---|---|
| User network | Employee workstations |
| Server network | Business applications and infrastructure |
| Management network | Administrative interfaces |
| Database network | Database infrastructure |
| Guest network | Guest or temporary devices |
| Development network | Development and testing systems |
| DMZ | Services exposed through controlled network boundaries |

### 3.1 Network Segmentation

Network segmentation separates systems into different network zones.

Its objectives may include:

- Limiting unnecessary communication.
- Reducing attack surface.
- Restricting access between departments.
- Protecting sensitive infrastructure.
- Containing security incidents.

### 3.2 Segmentation Review

An assessment should examine whether communication between network zones follows documented security policy.

Example review:

| Source zone | Destination zone | Expected policy | Observation |
|---|---|---|---|
| User network | Server network | Restricted application access | |
| User network | Database network | No direct access unless approved | |
| Guest network | Internal network | Denied | |
| Management network | Infrastructure | Administrative access only | |
| Development network | Production network | Restricted | |

Do not attempt to bypass segmentation controls. Review approved network documentation, firewall policies, and monitoring records.

## 4. Asset Discovery and Inventory

Asset inventory is the foundation of an internal network assessment.

An organization should know which systems exist, who owns them, and what services they provide.

### 4.1 Asset Categories

Common asset categories include:

- Workstations.
- Servers.
- Network devices.
- Virtual machines.
- Containers.
- Database systems.
- Storage systems.
- Printers and IoT devices.
- Security infrastructure.

### 4.2 Asset Inventory Fields

| Field | Description |
|---|---|
| Asset ID | Unique inventory identifier |
| Hostname | Recorded system name |
| IP address | Assigned network address |
| Network segment | Associated network zone |
| Operating system | Known operating system |
| Asset type | Server, workstation, network device, etc. |
| Owner | Responsible team |
| Criticality | Business importance |
| Status | Active, inactive, unknown |
| Evidence source | Source of the recorded information |

### 4.3 Metasploit Database Integration

Metasploit can organize host and service information through its database integration.

Relevant Msfconsole commands include:

```text
db_status
workspace
hosts
services
```

These commands support assessment data organization and review.

Their output should be treated as assessment evidence, not as a complete or automatically verified inventory.

### 4.4 Inventory Quality

An asset inventory should distinguish:

- Confirmed assets.
- Previously known assets.
- Unverified assets.
- Unknown systems.
- Retired assets.

Do not classify an asset as inactive merely because it did not appear in one observation.

## 5. Service Enumeration

Service enumeration identifies the network services associated with approved systems.

A service inventory helps determine which applications and infrastructure components are exposed.

### 5.1 Common Internal Services

| Service | Common port | Assessment considerations |
|---|---:|---|
| SSH | 22 | Access policy and version information |
| DNS | 53 | Resolution architecture and configuration |
| HTTP | 80 | Application and server configuration |
| HTTPS | 443 | TLS and web-server configuration |
| SMB | 445 | Protocol configuration and signing |
| RDP | 3389 | Remote access restrictions |
| MySQL | 3306 | Database exposure |
| PostgreSQL | 5432 | Database exposure |
| MSSQL | 1433 | Database access boundaries |
| WinRM | 5985/5986 | Remote management policy |

Port numbers are conventional defaults. Actual service assignments may differ.

### 5.2 Service Inventory

Use the following structure:

| Hostname | IP address | Port | Service | Version | Assessment status |
|---|---|---:|---|---|---|
| SERVER-01 | 10.10.10.10 | 443 | HTTPS | Unknown | Reviewed |
| SERVER-02 | 10.10.10.20 | 445 | SMB | Unknown | Pending |
| DB-01 | 10.10.20.10 | 5432 | PostgreSQL | Unknown | Pending |

The values above are fictional.

### 5.3 Metasploit Auxiliary Modules

Metasploit provides auxiliary modules that support service discovery and information gathering.

Examples include:

| Module | General purpose |
|---|---|
| `auxiliary/scanner/http/http_version` | HTTP service identification |
| `auxiliary/scanner/ssh/ssh_version` | SSH service identification |
| `auxiliary/scanner/smb/smb_version` | SMB service identification |
| `auxiliary/scanner/ftp/ftp_version` | FTP service identification |
| `auxiliary/scanner/discovery/arp_sweep` | ARP-based host discovery |

Module names and availability may vary between Framework versions.

Before considering any assessment activity, verify that the module and target are within the written authorization.

## 6. Network Service Risk Review

An exposed service is not automatically a vulnerability.

Its risk depends on configuration, business purpose, access restrictions, and the environment in which it operates.

### 6.1 Questions to Ask

For each identified service, review:

1. Is the service required?
2. Is it owned by a responsible team?
3. Is the installed version supported?
4. Is the service exposed to the correct network zones?
5. Is access restricted appropriately?
6. Is encryption configured where required?
7. Is authentication managed securely?
8. Are logs collected and reviewed?
9. Are security updates applied?
10. Is the service included in vulnerability management?

### 6.2 Example Risk Observations

| Observation | Potential concern | Recommended review |
|---|---|---|
| Unsupported service version | Missing security updates | Upgrade planning |
| Database reachable from user network | Excessive exposure | Network access policy |
| SMBv1 enabled | Legacy protocol exposure | Compatibility and deprecation review |
| Unencrypted management traffic | Information exposure | Secure management configuration |
| Unused service enabled | Unnecessary attack surface | Service ownership review |
| Missing asset owner | Weak accountability | Asset management process |

These are assessment observations, not proof of a confirmed vulnerability.

## 7. Vulnerability Assessment

A vulnerability assessment evaluates whether identified systems may contain known security weaknesses.

### 7.1 Vulnerability Information

Useful vulnerability information sources include:

- CVE identifiers.
- National Vulnerability Database (NVD).
- Vendor security advisories.
- CISA Known Exploited Vulnerabilities catalog.
- Official product lifecycle documentation.

### 7.2 Vulnerability Validation

A responsible validation process should consider:

- Product and version identification.
- Vendor advisory information.
- Configuration requirements.
- Patch status.
- Exposure conditions.
- Compensating controls.
- Evidence quality.

A version match alone does not prove that a system is vulnerable.

### 7.3 Finding Classification

| Classification | Meaning |
|---|---|
| Confirmed | Sufficient evidence supports the finding |
| Potential | Evidence suggests a possible issue |
| Informational | Relevant observation without a demonstrated vulnerability |
| False positive | Initial indication is not supported by further evidence |
| Not assessed | Insufficient evidence or authorization |

Do not perform intrusive validation unless explicitly authorized and operationally approved.

## 8. Network Segmentation Assessment

Segmentation is a major component of internal network security.

The objective is to determine whether network boundaries enforce the intended access policy.

### 8.1 Review Areas

- VLAN architecture.
- Subnet allocation.
- Routing boundaries.
- Firewall rules.
- Access control lists.
- Management interfaces.
- Inter-zone communication.
- Logging and alerting.

### 8.2 Segmentation Evidence

Acceptable evidence may include:

- Approved network diagrams.
- Firewall configuration exports.
- Router and switch configuration records.
- Network access control documentation.
- Change-management records.
- Approved network monitoring reports.

### 8.3 Segmentation Finding Example

**Observation:** A database network is documented as restricted to application servers, but the firewall policy review shows an additional broad access rule.

**Potential impact:** The additional rule may permit more systems to reach the database network than intended.

**Recommendation:** Review the rule owner, business justification, source ranges, and destination requirements. Remove or narrow unnecessary access through the organization's approved change-management process.

## 9. Risk Assessment and Prioritization

Findings should be prioritized according to technical severity and business impact.

### 9.1 Risk Factors

Consider:

- Asset criticality.
- Exposure level.
- Exploitability evidence.
- Data sensitivity.
- Business impact.
- Existing security controls.
- Availability requirements.
- Remediation complexity.

### 9.2 Risk Matrix

| Likelihood | Impact | General risk |
|---|---|---|
| Low | Low | Low |
| Low | High | Medium |
| Medium | Medium | Medium |
| High | Medium | High |
| High | High | Critical |

This is an illustrative qualitative model. Organizations should use their approved risk methodology.

### 9.3 Prioritization Example

| Finding | Asset | Risk | Suggested priority |
|---|---|---|---|
| Unsupported server software | SERVER-01 | High | High |
| Missing asset owner | SERVER-02 | Medium | Medium |
| Unnecessary internal service | SERVER-03 | Low | Low |
| Broad database access rule | DB-01 | Critical | Immediate review |

All entries are fictional examples.

## 10. Practical Exercise — Internal Network Assessment

This exercise uses a fictional internal environment.

No real network discovery or exploitation is required.

### Scenario

An organization has provided written authorization for an internal security assessment.

The approved assessment environment contains three network segments:

| Segment | Network | Purpose |
|---|---|---|
| User | 10.10.10.0/24 | Employee workstations |
| Server | 10.10.20.0/24 | Application servers |
| Database | 10.10.30.0/24 | Database infrastructure |

The assessment team has received the following fictional inventory:

| Asset ID | Hostname | IP address | Segment | Known service |
|---|---|---|---|---|
| AST-001 | WS-01 | 10.10.10.15 | User | SMB |
| AST-002 | APP-01 | 10.10.20.10 | Server | HTTPS |
| AST-003 | APP-02 | 10.10.20.11 | Server | SSH |
| AST-004 | DB-01 | 10.10.30.10 | Database | PostgreSQL |
| AST-005 | DB-02 | 10.10.30.11 | Database | MSSQL |

These values are fictional and reserved for documentation exercises.

### Exercise A: Scope Review

Document:

- Approved network segments.
- Assessment position.
- Included assets.
- Excluded assets.
- Permitted activities.
- Prohibited activities.

### Exercise B: Asset Inventory

Review the supplied inventory.

Identify:

1. Which assets belong to the server segment?
2. Which assets belong to the database segment?
3. Which asset information is missing?
4. Which teams should own the assets?
5. Which systems should receive higher business-criticality ratings?

Do not assume that a service is vulnerable simply because it is present.

### Exercise C: Segmentation Review

The organization's documented policy states:

- User systems should not directly access database systems.
- Application servers may access approved database services.
- Management access should be restricted to authorized administrators.

Complete the following table:

| Source | Destination | Expected access | Evidence required |
|---|---|---|---|
| User | Database | Restricted | |
| Server | Database | Approved application access | |
| User | Server | Application-specific access | |
| Management | Infrastructure | Authorized administration | |

Identify which configuration records would be needed to evaluate these policies.

### Exercise D: Findings Preparation

Create three fictional findings based on the scenario.

At least one should concern:

- Asset management.
- Network segmentation.
- Service configuration.

Use the reporting template below.

## 11. Internal Network Assessment Report

### 11.1 Executive Summary

Describe:

- Assessment objective.
- Assessment scope.
- General security posture.
- Main findings.
- Highest-priority recommendations.

### 11.2 Assessment Scope

| Field | Description |
|---|---|
| Assessment ID | |
| Organization | |
| Assessment owner | |
| Assessment period | |
| Authorized networks | |
| Included systems | |
| Excluded systems | |
| Assessment limitations | |

### 11.3 Asset Summary

| Asset category | Count | Notes |
|---|---:|---|
| Workstations | | |
| Application servers | | |
| Database servers | | |
| Network devices | | |
| Other assets | | |

### 11.4 Service Summary

| Service | Number of identified systems | Notes |
|---|---:|---|
| HTTP/HTTPS | | |
| SSH | | |
| SMB | | |
| Database services | | |
| Other services | | |

### 11.5 Findings

For each finding, use this structure:

**Finding ID:**

**Title:**

**Severity:**

**Affected assets:**

**Observation:**

Describe the observed condition.

**Evidence:**

List the records and observations supporting the finding.

**Impact:**

Explain the potential business and technical consequences.

**Recommendation:**

Provide a clear remediation action.

**Limitations:**

Document any missing evidence or assessment restrictions.

### 11.6 Remediation Plan

| Finding ID | Recommendation | Responsible team | Priority | Target date | Status |
|---|---|---|---|---|---|
| | | | | | |

## 12. Common Mistakes

| Mistake | Why it matters |
|---|---|
| Assessing outside the approved scope | Violates authorization boundaries |
| Treating every discovered service as vulnerable | Service presence is not proof of a weakness |
| Ignoring asset ownership | Makes remediation difficult |
| Confusing network reachability with authorization | Connectivity does not establish permission |
| Ignoring segmentation | Can hide unnecessary internal exposure |
| Relying only on version numbers | Configuration and patch state also matter |
| Collecting excessive sensitive data | Creates unnecessary evidence-handling risk |
| Failing to record limitations | Can make findings misleading |
| Skipping remediation ownership | Findings may remain unresolved |

## 13. Knowledge Check

1. What is the primary objective of an internal network assessment?
2. How does an internal assessment differ from an external assessment?
3. Why is written authorization necessary?
4. What information should a scope document contain?
5. What is network segmentation?
6. Why is asset inventory important?
7. What is the difference between a host and a service?
8. Which Metasploit database commands can display host and service records?
9. Why does an exposed service not automatically represent a vulnerability?
10. What information should be reviewed before classifying a vulnerability?
11. Why should segmentation findings be supported by evidence?
12. What is the purpose of risk prioritization?
13. Why should assessment limitations be documented?
14. What makes a remediation recommendation actionable?

## 14. Completion Checklist

- [ ] Understood internal network assessment objectives.
- [ ] Distinguished internal and external assessments.
- [ ] Reviewed scope and authorization requirements.
- [ ] Understood Rules of Engagement.
- [ ] Reviewed network segmentation concepts.
- [ ] Understood asset inventory requirements.
- [ ] Reviewed Metasploit database integration.
- [ ] Understood service enumeration concepts.
- [ ] Reviewed common internal services.
- [ ] Understood vulnerability assessment principles.
- [ ] Reviewed risk classification.
- [ ] Completed the fictional network assessment.
- [ ] Prepared an assessment report.
- [ ] Answered the knowledge check.

## 15. References

- [Rapid7 — Metasploit Documentation](https://docs.metasploit.com/)
- [Rapid7 — Metasploit Database](https://docs.metasploit.com/docs/using-metasploit/intermediate/metasploit-database.html)
- [NIST — Guide to Enterprise Network Security Monitoring](https://csrc.nist.gov/pubs/sp/800/137/final)
- [NIST — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final)
- [CISA — Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
- [NIST — National Vulnerability Database](https://nvd.nist.gov/)
- [MITRE ATT&CK — Network Service Discovery](https://attack.mitre.org/techniques/T1046/)

---

## Next Laboratory

**Lab 38 — Web Server Assessment**

The next laboratory focuses on assessing web server exposure, service configuration, HTTP security headers, TLS configuration, and evidence-based reporting.

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
