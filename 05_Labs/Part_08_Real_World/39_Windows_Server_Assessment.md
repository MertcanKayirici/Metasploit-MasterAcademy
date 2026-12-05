
# Lab 39 — Windows Server Assessment

## Overview

Windows Server systems commonly provide essential enterprise services, including identity management, file sharing, application hosting, database services, and remote administration.

A Windows Server assessment evaluates the security configuration, exposure, and operational posture of these systems.

This laboratory introduces a structured methodology for reviewing Windows Server security through asset inventory, service identification, authentication policy review, patch management, logging, and defensive validation.

**Safety boundary:** All activities must remain within explicitly authorized systems. This laboratory focuses on configuration review, approved information gathering, and defensive assessment. It does not include credential attacks, unauthorized access, privilege escalation, persistence, or security-control bypasses.

## Learning Objectives

By the end of this laboratory, you should be able to:

- Explain the purpose of a Windows Server security assessment.
- Identify important Windows Server roles and services.
- Review remote management exposure.
- Understand Windows authentication and account policies.
- Evaluate patch and update management.
- Review Windows firewall and security configuration.
- Understand relevant Metasploit auxiliary module categories.
- Interpret Windows security assessment findings.
- Prepare a structured Windows Server assessment report.

## 1. Understanding Windows Server Assessments

A Windows Server assessment evaluates the security posture of a Windows-based server environment.

Common assessment areas include:

- Operating-system version and support status.
- Installed server roles and features.
- Network service exposure.
- Windows Firewall configuration.
- Authentication and account policies.
- Remote administration settings.
- Security updates.
- Local security policies.
- Event logging.
- Endpoint protection.
- Backup and recovery controls.

### 1.1 Common Windows Server Roles

| Role | General purpose |
|---|---|
| Active Directory Domain Services | Centralized identity and directory management |
| DNS Server | Name resolution |
| DHCP Server | Dynamic IP address assignment |
| File and Storage Services | File and storage management |
| Web Server (IIS) | Hosting websites and web applications |
| Hyper-V | Virtualization |
| Remote Desktop Services | Remote desktop infrastructure |
| Windows Deployment Services | Network-based operating-system deployment |
| Print and Document Services | Printer and document infrastructure |

A server's role influences its security requirements and business criticality.

### 1.2 Assessment Objectives

A Windows Server assessment may aim to:

1. Identify installed server roles.
2. Review exposed network services.
3. Evaluate account and authentication policies.
4. Review remote administration restrictions.
5. Identify missing security updates.
6. Review firewall configuration.
7. Evaluate logging and monitoring.
8. Identify unnecessary services.
9. Document security weaknesses.
10. Recommend corrective actions.

## 2. Scope and Authorization

Before beginning an assessment, establish exactly which systems may be reviewed.

### 2.1 Scope Definition

| Field | Description |
|---|---|
| Assessment ID | Unique assessment identifier |
| Organization | Organization requesting the assessment |
| Server hostname | Approved Windows Server hostname |
| IP address | Approved server address |
| Operating-system version | Known Windows Server release |
| Server role | Primary business function |
| System owner | Responsible team |
| Assessment window | Approved testing period |
| Permitted activities | Explicitly approved assessment activities |
| Excluded systems | Systems outside the assessment |
| Emergency contact | Responsible escalation contact |

### 2.2 Rules of Engagement

The Rules of Engagement should define:

- Written authorization.
- Approved source and destination systems.
- Assessment schedule.
- Permitted information-gathering activities.
- Prohibited activities.
- Data-handling requirements.
- Evidence retention.
- Change-management restrictions.
- Incident escalation.
- Stop conditions.

Do not expand the assessment to other domain systems or infrastructure without explicit authorization.

### 2.3 Authorization Checklist

- [ ] Written authorization obtained.
- [ ] Approved Windows Server systems identified.
- [ ] Excluded systems documented.
- [ ] Assessment window confirmed.
- [ ] Permitted activities documented.
- [ ] Prohibited activities documented.
- [ ] System owner identified.
- [ ] Emergency contact recorded.
- [ ] Evidence-handling requirements reviewed.

## 3. Windows Server Information Gathering

A basic server inventory helps establish the system's identity and operational context.

### 3.1 Important System Information

| Information | Assessment purpose |
|---|---|
| Hostname | Identifies the server |
| Operating-system version | Establishes product and support context |
| Build number | Helps identify the installed release |
| Architecture | Identifies processor architecture |
| Installed roles | Describes server responsibilities |
| Domain membership | Identifies directory environment |
| Installed updates | Supports patch assessment |
| Running services | Identifies active components |
| Network interfaces | Documents network connectivity |
| System owner | Establishes accountability |

### 3.2 Approved Local Information Commands

On an authorized assessment workstation or server, the following commands can display basic system information:

```powershell
hostname
```

```powershell
Get-ComputerInfo
```

```powershell
Get-CimInstance Win32_OperatingSystem
```

```powershell
Get-CimInstance Win32_ComputerSystem
```

These commands provide system information and do not require exploitation.

### 3.3 System Inventory Template

| Field | Recorded value |
|---|---|
| Hostname | |
| IP address | |
| Operating-system edition | |
| Version | |
| Build number | |
| Architecture | |
| Domain membership | |
| Installed roles | |
| System owner | |
| Business criticality | |

Use `Not assessed` where information is unavailable.

## 4. Windows Server Services

Windows Server uses services to provide operating-system and application functionality.

A service may run under a dedicated service account or a built-in security identity.

### 4.1 Service Inventory

An approved configuration review may use:

```powershell
Get-Service
```

For service metadata:

```powershell
Get-CimInstance Win32_Service
```

These commands can help identify:

- Service name.
- Display name.
- Current state.
- Startup type.
- Service account information.
- Executable path, where available.

Do not change service configuration during this assessment unless separately approved.

### 4.2 Common Windows Services and Ports

| Service | Common port | Assessment consideration |
|---|---:|---|
| DNS | 53 | Name-resolution policy |
| Kerberos | 88 | Domain authentication |
| LDAP | 389 | Directory communication |
| LDAPS | 636 | LDAP over TLS |
| SMB | 445 | File-sharing configuration |
| RDP | 3389 | Remote desktop restrictions |
| WinRM HTTP | 5985 | Remote management |
| WinRM HTTPS | 5986 | Remote management over TLS |
| MSSQL | 1433 | Database exposure |
| Global Catalog | 3268 | Directory query services |
| Global Catalog over TLS | 3269 | Secure directory query services |

These are conventional port assignments. Actual configurations may differ.

### 4.3 Service Review Questions

For each service, review:

1. Is the service required?
2. Is the service owner documented?
3. Is the service supported?
4. Is its network exposure appropriate?
5. Is authentication configured securely?
6. Is encryption required and enabled?
7. Is logging available?
8. Is the service included in patch management?

## 5. Remote Administration Security

Remote administration is necessary for many Windows Server environments, but it should be restricted and monitored.

Common remote management technologies include:

- Remote Desktop Protocol (RDP).
- Windows Remote Management (WinRM).
- PowerShell Remoting.
- Remote Server Administration Tools.

### 5.1 RDP Assessment

RDP is commonly used for remote graphical administration.

Assessment considerations include:

- Is RDP required?
- Which network segments can reach it?
- Is access restricted to approved administrators?
- Is Network Level Authentication enabled where appropriate?
- Is multi-factor authentication available through the organization's access architecture?
- Are connection events logged?
- Is remote access reviewed periodically?

### 5.2 WinRM Assessment

WinRM supports remote management of Windows systems.

Review:

- Whether remote management is required.
- Which interfaces and networks are permitted.
- Whether secure transport is used where required.
- Which accounts are authorized.
- Whether access is logged.
- Whether management endpoints are restricted.

### 5.3 Remote Administration Inventory

| Technology | Enabled | Authorized source | Authentication policy | Assessment |
|---|---|---|---|---|
| RDP | | | | |
| WinRM | | | | |
| PowerShell Remoting | | | | |
| Remote administration tools | | | | |

Do not attempt to bypass authentication or access restrictions.

## 6. Authentication and Account Policies

Windows Server environments use accounts, groups, security policies, and authentication protocols to control access.

### 6.1 Account Categories

| Account category | Purpose |
|---|---|
| Standard user | Performs ordinary business tasks |
| Administrator | Performs approved administrative tasks |
| Service account | Runs a service or application |
| Guest account | Provides limited guest access where enabled |
| Managed service account | Supports managed service identity requirements |
| Built-in system identity | Supports operating-system functions |

### 6.2 Account Policy Review

Review the organization's configuration for:

- Password length requirements.
- Password history.
- Account lockout policy.
- Authentication requirements.
- MFA coverage.
- Inactive account handling.
- Administrative account separation.
- Service account ownership.
- Account lifecycle management.

### 6.3 Local Account Policy Review

An approved local configuration review may use:

```powershell
secedit /export /cfg C:\Assessment\local-security-policy.cfg
```

This exports local security policy information.

The output may contain sensitive configuration details and must be stored according to evidence-handling requirements.

### 6.4 Authentication Review Questions

1. Are administrative accounts separate from everyday user accounts?
2. Are inactive accounts reviewed?
3. Are service accounts documented?
4. Is MFA required for sensitive access?
5. Are password and lockout policies documented?
6. Are account changes logged?
7. Is access reviewed periodically?

This laboratory does not include password guessing, credential extraction, or authentication bypass testing.

## 7. Windows Firewall Assessment

Windows Defender Firewall helps control network communication to and from Windows systems.

### 7.1 Firewall Profile Types

| Profile | Typical context |
|---|---|
| Domain | Systems connected to a recognized domain network |
| Private | Trusted private network |
| Public | Untrusted public network |

### 7.2 Firewall Configuration Review

An approved local configuration review may use:

```powershell
Get-NetFirewallProfile
```

To inspect existing rules:

```powershell
Get-NetFirewallRule
```

These commands display configuration information.

### 7.3 Review Areas

- Firewall enabled status.
- Default inbound policy.
- Default outbound policy.
- Enabled rules.
- Rule ownership.
- Remote address restrictions.
- Port and protocol restrictions.
- Logging configuration.
- Change-management records.

### 7.4 Firewall Assessment Table

| Profile | Firewall enabled | Default inbound policy | Logging reviewed |
|---|---|---|---|
| Domain | | | |
| Private | | | |
| Public | | | |

Do not disable the firewall or create new access rules during this assessment.

## 8. Patch Management and System Updates

Unpatched operating systems and server applications may expose organizations to known security vulnerabilities.

### 8.1 Patch Assessment Areas

Review:

- Windows Server support lifecycle.
- Installed cumulative updates.
- Security update status.
- Pending reboot requirements.
- Update deployment policy.
- Update approval process.
- Maintenance windows.
- Rollback procedures.

### 8.2 Installed Update Review

An approved local inventory command is:

```powershell
Get-HotFix
```

This can display installed update information.

The command's output is not a complete vulnerability assessment. It should be correlated with product-specific security advisories and the organization's patch-management records.

### 8.3 Patch Review Table

| Field | Value |
|---|---|
| Operating-system version | |
| Latest approved update | |
| Most recent installed update | |
| Pending updates | |
| Pending reboot | |
| Update policy | |
| Support status | |
| Assessment conclusion | |

### 8.4 Unsupported Systems

An unsupported operating system may no longer receive ordinary security updates.

Review:

- Vendor support status.
- Migration plans.
- Isolation requirements.
- Compensating controls.
- Business owner approval.
- Replacement timelines.

## 9. Event Logging and Monitoring

Windows Event Logs provide records of system and security activity.

### 9.1 Important Event Log Categories

| Log | General purpose |
|---|---|
| System | Operating-system and service events |
| Application | Application-related events |
| Security | Security auditing events |
| Setup | Installation and setup events |
| Forwarded Events | Events collected from other systems |

### 9.2 Event Log Review

An approved local review may use:

```powershell
Get-WinEvent -ListLog *
```

To inspect a specific log's metadata:

```powershell
Get-WinEvent -ListLog Security
```

Access to particular event records may require appropriate permissions.

### 9.3 Monitoring Areas

Review whether the organization monitors:

- Successful and failed logons.
- Account changes.
- Group membership changes.
- Administrative activity.
- Service installation and modification.
- Security policy changes.
- Firewall configuration changes.
- System startup and shutdown.
- Endpoint security alerts.

### 9.4 Logging Quality

Assess:

- Whether auditing is enabled.
- Whether timestamps are synchronized.
- Whether logs are centrally collected.
- Whether retention requirements are met.
- Whether access to logs is restricted.
- Whether alerts are investigated.

## 10. Metasploit and Windows Server Assessment

Metasploit includes auxiliary modules that can support authorized Windows service identification and information gathering.

Examples include:

| Module | General purpose |
|---|---|
| `auxiliary/scanner/smb/smb_version` | SMB service identification |
| `auxiliary/scanner/smb/smb2` | SMB2-related service assessment |
| `auxiliary/scanner/rdp/rdp_scanner` | RDP service information |
| `auxiliary/scanner/winrm/winrm_auth_methods` | WinRM authentication-method information |
| `auxiliary/scanner/mssql/mssql_ping` | MSSQL service discovery |

Module names, availability, and supported options may vary by Framework version.

### 10.1 Safe Module Inspection

The following Msfconsole commands can be used to review module metadata:

```text
search type:auxiliary platform:windows
```

```text
info auxiliary/scanner/smb/smb_version
```

```text
show options
```

The purpose is to understand module descriptions and configuration requirements.

No scanner needs to be executed for this laboratory.

### 10.2 Module Review Checklist

- [ ] Module purpose understood.
- [ ] Supported platform identified.
- [ ] Required options reviewed.
- [ ] Potential operational impact considered.
- [ ] Assessment scope verified.
- [ ] Authorization confirmed.

## 11. Common Windows Server Security Weaknesses

| Observation | Potential risk | Recommended review |
|---|---|---|
| Unsupported operating system | Missing security updates | Migration planning |
| Unrestricted RDP exposure | Excessive remote access | Restrict access by network and identity |
| Weak account policy | Increased account compromise risk | Review identity policy |
| Excessive administrator membership | Excessive privileges | Review group membership |
| Unnecessary services | Increased attack surface | Service ownership review |
| Inadequate firewall restrictions | Unnecessary network exposure | Review firewall policy |
| Missing security logging | Reduced investigation capability | Improve auditing and collection |
| Outdated server roles | Known security weaknesses may remain | Review vendor updates |
| Poor service account governance | Excessive or unmanaged access | Review ownership and permissions |
| Missing backup validation | Reduced recovery capability | Review backup and restoration tests |

These observations require evidence and contextual validation before being classified as vulnerabilities.

## 12. Practical Exercise — Windows Server Assessment

This exercise uses a fictional Windows Server environment.

No credential attacks, exploitation, privilege escalation, or unauthorized remote access is required.

### Scenario

An organization has authorized a configuration review of a Windows Server system.

The fictional inventory is:

| Field | Recorded value |
|---|---|
| Asset ID | WIN-001 |
| Hostname | DC-LAB-01 |
| Operating system | Windows Server |
| Role | Domain Controller |
| Architecture | x64 |
| RDP | Enabled |
| WinRM | Enabled |
| Windows Firewall | Enabled |
| Security logging | Enabled |
| Patch status | Requires review |
| System owner | Not recorded |

These values are fictional.

### Exercise A: Asset Review

Identify:

1. Which information is incomplete?
2. Why is the system role important?
3. Why does a domain controller require careful assessment planning?
4. Which team should be responsible for confirming ownership?
5. What evidence should be collected before final classification?

### Exercise B: Remote Administration Review

Review the fictional RDP and WinRM status.

Document:

- Whether each service is required.
- Approved source networks.
- Authorized administrator groups.
- Authentication requirements.
- Logging requirements.
- Relevant firewall policy.

Do not attempt to establish a remote session.

### Exercise C: Authentication Policy Review

Prepare a checklist for:

- Password policy.
- Account lockout.
- MFA coverage.
- Administrator account separation.
- Inactive account handling.
- Service account ownership.
- Periodic access reviews.

Do not inspect or collect passwords or secret material.

### Exercise D: Patch Management Review

Create a patch assessment record.

| Field | Value |
|---|---|
| Operating-system edition | |
| Version and build | |
| Support status | |
| Installed updates | |
| Latest approved update | |
| Pending updates | |
| Reboot status | |
| Evidence source | |
| Assessment result | |

### Exercise E: Security Findings

Create at least three findings from the fictional scenario.

Possible areas:

- Missing system ownership.
- Remote administration policy.
- Patch status.
- Logging coverage.
- Account policy.

Each finding must include evidence, impact, and a practical remediation recommendation.

## 13. Windows Server Assessment Report

### 13.1 Executive Summary

Describe:

- Assessment objective.
- Assessed Windows Server systems.
- Main security observations.
- Highest-priority findings.
- Recommended improvements.

### 13.2 Assessment Scope

| Field | Description |
|---|---|
| Assessment ID | |
| Organization | |
| Assessment owner | |
| Assessment period | |
| Authorized systems | |
| Excluded systems | |
| Permitted activities | |
| Assessment limitations | |

### 13.3 System Inventory

| Hostname | Operating system | Role | Architecture | Owner |
|---|---|---|---|---|
| | | | | |

### 13.4 Service and Remote Access Review

| Service | Status | Authorized access | Assessment result |
|---|---|---|---|
| RDP | | | |
| WinRM | | | |
| SMB | | | |
| DNS | | | |
| LDAP/LDAPS | | | |
| Other | | | |

### 13.5 Security Configuration Summary

| Control area | Assessment result | Evidence |
|---|---|---|
| Authentication policy | | |
| Account management | | |
| Windows Firewall | | |
| Patch management | | |
| Event logging | | |
| Endpoint protection | | |
| Backup and recovery | | |

### 13.6 Findings

For each finding, use this structure:

**Finding ID:**

**Title:**

**Severity:**

**Affected system:**

**Observation:**

Describe the observed condition.

**Evidence:**

List the supporting configuration records and observations.

**Impact:**

Explain the potential technical or business consequences.

**Recommendation:**

Provide an actionable remediation recommendation.

**Limitations:**

Document missing information or assessment restrictions.

### 13.7 Remediation Plan

| Finding ID | Recommendation | Responsible team | Priority | Target date | Status |
|---|---|---|---|---|---|
| | | | | | |

## 14. Common Mistakes

| Mistake | Why it matters |
|---|---|
| Assessing domain infrastructure without authorization | Can affect critical enterprise services |
| Treating RDP being enabled as a confirmed vulnerability | Exposure and access policy determine risk |
| Ignoring server roles | Security requirements differ by role |
| Collecting credentials | Creates unnecessary security and privacy risks |
| Disabling Windows Firewall | Removes protective controls |
| Ignoring service accounts | Can leave unmanaged identities |
| Assuming installed updates prove complete patch compliance | Update state must be correlated with policy and advisories |
| Ignoring event logs | Reduces investigation capability |
| Changing system configuration during assessment | Can affect production availability |
| Failing to document limitations | Can produce misleading conclusions |

## 15. Knowledge Check

1. What is the purpose of a Windows Server assessment?
2. Why does a server's role affect its security requirements?
3. What information should be included in a Windows Server inventory?
4. What is the difference between RDP and WinRM?
5. Why should remote administration be restricted?
6. What is the purpose of Windows Defender Firewall?
7. Which PowerShell command can display installed updates?
8. Why is patch status not established by a single command alone?
9. What is the purpose of Windows Event Logs?
10. Why should service account ownership be documented?
11. What is the difference between an enabled service and an exposed vulnerability?
12. Why should domain controllers receive careful assessment planning?
13. What is the purpose of Metasploit auxiliary modules in service identification?
14. Why must all assessment activities remain within the approved scope?

## 16. Completion Checklist

- [ ] Understood Windows Server assessment objectives.
- [ ] Reviewed common Windows Server roles.
- [ ] Defined assessment scope and authorization.
- [ ] Reviewed system inventory requirements.
- [ ] Understood Windows service concepts.
- [ ] Reviewed common Windows service ports.
- [ ] Understood RDP and WinRM security considerations.
- [ ] Reviewed authentication and account policies.
- [ ] Reviewed Windows Firewall configuration.
- [ ] Reviewed patch management concepts.
- [ ] Reviewed Windows Event Logs.
- [ ] Inspected Metasploit auxiliary module metadata.
- [ ] Completed the fictional Windows Server assessment.
- [ ] Prepared an assessment report.
- [ ] Answered the knowledge check.

## 17. References

- [Microsoft Learn — Windows Server Documentation](https://learn.microsoft.com/en-us/windows-server/)
- [Microsoft Learn — Windows Security Documentation](https://learn.microsoft.com/en-us/windows/security/)
- [Microsoft Learn — Windows Firewall](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/)
- [Microsoft Learn — Windows Event Log](https://learn.microsoft.com/en-us/windows/win32/wes/windows-event-log)
- [Rapid7 — Metasploit Documentation](https://docs.metasploit.com/)
- [NIST — Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
- [CISA — Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)

---

## Next Laboratory

**Lab 40 — Linux Server Assessment**

The next laboratory focuses on Linux server configuration, service exposure, user and group management, SSH security, firewall policy, patch management, and defensive reporting.

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
