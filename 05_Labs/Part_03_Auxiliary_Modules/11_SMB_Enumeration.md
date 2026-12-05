
# Lab 11 — SMB Enumeration

## Overview

Server Message Block (SMB) is a network protocol primarily used for file sharing, printer sharing, and communication between systems.

SMB enumeration is the process of collecting information about SMB services, supported protocol versions, security settings, and available network shares.

During an authorized security assessment, SMB enumeration helps identify exposed file-sharing services and configuration weaknesses.

Metasploit Framework provides auxiliary modules that can identify SMB versions, inspect available shares, and collect other service information.

In this laboratory, you will focus on SMB service identification, protocol inspection, and controlled share enumeration.

All exercises must be performed against explicitly authorized laboratory systems.

**Lab:** 11  
**Part:** 03 — Auxiliary Modules  
**Difficulty:** Beginner–Intermediate  
**Primary Tool:** Metasploit Framework  
**Focus:** SMB Enumeration

---

## Learning Objectives

By completing this laboratory, you will be able to:

- Explain the purpose of SMB.
- Understand the difference between SMB and CIFS.
- Identify common SMB ports.
- Understand SMB protocol versions.
- Identify SMB server information.
- Inspect SMB security settings.
- Understand SMB signing.
- Identify available SMB shares in an authorized environment.
- Use Metasploit SMB auxiliary modules.
- Interpret enumeration results.
- Document SMB configuration observations.
- Recognize potential SMB security weaknesses.

---

## 1. Laboratory Requirements

### Required Environment

| Component | Description |
|---|---|
| Attack Machine | Kali Linux |
| Target Machine | Windows or Samba laboratory server |
| Metasploit | Installed and operational |
| Network | Isolated virtual network |
| Target Service | SMB |
| Authorization | Explicitly authorized target |

### Example Network Configuration

The following addresses are examples. Replace them with your actual laboratory configuration.

| Machine | Example Address |
|---|---|
| Attack Machine | `192.168.56.10` |
| SMB Server | `192.168.56.101` |
| SMB Port | `445/TCP` |

### Verify Connectivity

```bash
ping -c 4 192.168.56.101
```

Check SMB port availability:

```bash
nc -vz 192.168.56.101 445
```

Check the legacy NetBIOS session service port:

```bash
nc -vz 192.168.56.101 139
```

A successful TCP connection indicates that the port is reachable. It does not prove that SMB authentication or share access is available.

---

## 2. Understanding SMB

SMB stands for Server Message Block.

It allows systems to share resources over a network.

Common SMB capabilities include:

- File sharing.
- Printer sharing.
- Named pipe communication.
- Authentication.
- File and directory operations.
- Remote resource access.

### SMB Terminology

| Term | Description |
|---|---|
| SMB | Server Message Block protocol |
| CIFS | Common Internet File System, associated with an older SMB implementation |
| Samba | Open-source SMB implementation commonly used on Unix-like systems |
| Share | A network-accessible resource |
| Workgroup | A logical grouping of computers |
| Domain | A centrally managed network identity environment |
| Dialect | A negotiated SMB protocol version |
| Signing | Integrity protection for SMB messages |

### Common SMB Ports

| Port | Protocol | Description |
|---|---|---|
| 139 | TCP | SMB over NetBIOS Session Service |
| 445 | TCP | Direct-hosted SMB |

Modern SMB deployments commonly use TCP port 445.

Port 139 is associated with older NetBIOS-based SMB communication.

### Important Security Note

SMB should generally not be exposed directly to untrusted networks or the public internet.

Network administrators should restrict SMB access to systems and network segments that require it.

---

## 3. Understanding SMB Versions

SMB has evolved through multiple protocol versions.

| Version | Description |
|---|---|
| SMB 1.0 | Legacy protocol version |
| SMB 2.0 | Introduced major protocol improvements |
| SMB 2.1 | Extended SMB 2 functionality |
| SMB 3.0 | Added security and performance improvements |
| SMB 3.0.2 | Updated SMB 3 implementation |
| SMB 3.1.1 | Introduced additional security and negotiation capabilities |

### Why SMB Versions Matter

Older SMB implementations may lack security improvements available in newer versions.

SMBv1 is considered obsolete and should generally be disabled unless a documented compatibility requirement exists.

SMB version identification helps administrators understand the protocol capabilities exposed by a server.

### SMB Enumeration Can Identify

- Supported protocol versions.
- Preferred SMB dialect.
- Signing requirements.
- Server GUID.
- Authentication domain.
- Certain server capabilities.
- Operating system information, when available.

Not every server provides every information field.

---

## 4. Understanding SMB Signing

SMB signing provides message integrity protection.

It helps protect SMB communication against unauthorized modification.

### Signing States

| State | Description |
|---|---|
| Required | The server requires SMB signing |
| Optional | Signing is supported but not necessarily required |
| Not Supported | Signing is unavailable |
| Unknown | The scanner could not determine the setting |

### Security Considerations

When SMB signing is not required, certain network interception and relay scenarios may become more feasible under specific conditions.

However, an optional signing configuration alone does not establish that a complete attack is possible.

Document the configuration and recommend an appropriate administrative review.

---

## 5. Preparing Metasploit

Start Metasploit:

```bash
msfconsole
```

Check the version:

```msf
version
```

Check database connectivity:

```msf
db_status
```

Search for SMB auxiliary modules:

```msf
search type:auxiliary scanner smb
```

Search specifically for SMB version detection:

```msf
search smb_version
```

Inspect a module before selecting it:

```msf
info auxiliary/scanner/smb/smb_version
```

The `info` command provides module details, available options, and references.

---

## 6. Lab Exercise A — SMB Version Detection

### Objective

Identify supported SMB protocol versions and available server information.

### Module

```text
auxiliary/scanner/smb/smb_version
```

This module fingerprints SMB servers and reports protocol information.

Depending on server capabilities, it may identify:

- Supported SMB versions.
- Preferred dialect.
- Signing requirements.
- Server GUID.
- Uptime information.
- Encryption and compression capabilities.
- Authentication domain.
- Operating system information, when available.

### Step 1 — Select the Module

```msf
use auxiliary/scanner/smb/smb_version
```

### Step 2 — Inspect Options

```msf
show options
```

Review the available target and port configuration.

### Step 3 — Configure the Target

```msf
set RHOSTS 192.168.56.101
set RPORT 445
```

Use only the address of your authorized laboratory server.

### Step 4 — Execute the Scanner

```msf
run
```

### Example Output

```text
[*] 192.168.56.101:445 - SMB Detected
    (versions: 2, 3)
    (preferred dialect: SMB 3.1.1)
    (signatures: required)
    (authentication domain: LAB)

[*] Auxiliary module execution completed
```

The output is illustrative.

### Step 5 — Interpret Results

| Result | Meaning |
|---|---|
| Versions: 2, 3 | Server supports SMB 2 and SMB 3 |
| Preferred dialect: SMB 3.1.1 | Negotiated preferred dialect |
| Signatures: required | SMB signing is required |
| Authentication domain | Domain information disclosed by the service |

### Exercise Questions

1. Which SMB versions were detected?
2. What was the preferred dialect?
3. Was SMB signing required?
4. Was an authentication domain reported?
5. Why might operating system information be unavailable?

---

## 7. Lab Exercise B — SMBv1 Support Assessment

### Objective

Determine whether the laboratory SMB server supports the legacy SMBv1 protocol.

### Module

```text
auxiliary/scanner/smb/smb1
```

This module checks whether a target responds to an SMBv1 negotiation request.

### Step 1 — Select the Module

```msf
use auxiliary/scanner/smb/smb1
```

### Step 2 — Inspect Options

```msf
show options
```

### Step 3 — Configure the Target

```msf
set RHOSTS 192.168.56.101
```

### Step 4 — Execute the Scanner

```msf
run
```

### Example Output: SMBv1 Supported

```text
[+] 192.168.56.101:445
    - 192.168.56.101 supports SMBv1 dialect.

[*] Auxiliary module execution completed
```

### Example Output: SMBv1 Not Detected

```text
[*] Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

The absence of a positive detection should be interpreted carefully. Network filtering or connection failures can also affect results.

### Exercise Questions

1. Does the server support SMBv1?
2. Why is SMBv1 considered a legacy protocol?
3. What should an administrator do if SMBv1 is enabled without a business requirement?
4. Does SMBv1 detection alone prove that the server is exploitable?

---

## 8. Lab Exercise C — SMB Share Enumeration

### Objective

Identify SMB shares exposed by an authorized laboratory server.

A share is a network-accessible resource provided by an SMB server.

Examples include:

- Shared documents.
- Department folders.
- Application resources.
- Administrative shares.
- Public resources.

### Module

```text
auxiliary/scanner/smb/smb_enumshares
```

This module can identify available shares and collect information about their accessibility.

### Step 1 — Select the Module

```msf
use auxiliary/scanner/smb/smb_enumshares
```

### Step 2 — Inspect Options

```msf
show options
```

Review the available configuration.

Important options may include:

| Option | Purpose |
|---|---|
| `RHOSTS` | Target server |
| `RPORT` | SMB service port |
| `SMBDomain` | Domain configuration |
| `SMBUser` | Authorized account name |
| `SMBPass` | Authorized account password |
| `ShowFiles` | Controls detailed file information |
| `SpiderShares` | Controls recursive share inspection |

Exact option availability can vary with the installed Metasploit version.

### Step 3 — Configure the Target

```msf
set RHOSTS 192.168.56.101
set RPORT 445
```

For an unauthenticated enumeration exercise, do not add credentials.

### Step 4 — Execute the Module

```msf
run
```

### Example Output

```text
[*] 192.168.56.101:445 - Starting SMB share enumeration
[+] 192.168.56.101:445 - Share: PUBLIC
[+] 192.168.56.101:445 - Share: DOCUMENTS
[*] Auxiliary module execution completed
```

The output is illustrative.

### Step 5 — Interpret Results

| Share | Possible Purpose |
|---|---|
| PUBLIC | General shared resources |
| DOCUMENTS | Shared documents |
| IPC$ | Inter-process communication |
| ADMIN$ | Administrative resource |
| C$ | Default administrative drive share |

The actual purpose and permissions of a share must be verified by the system administrator.

### Important Security Note

Do not recursively inspect file contents or download files unless that activity is explicitly authorized.

This laboratory focuses on share identification and documentation, not data extraction.

### Exercise Questions

1. Which shares were identified?
2. Were any shares accessible without authentication?
3. What is the difference between share visibility and permission to access a share?
4. Why should administrative shares be restricted?
5. Why should file contents remain outside the scope of this exercise?

---

## 9. Lab Exercise D — Manual SMB Verification

### Objective

Compare Metasploit observations with independent SMB service information.

Linux provides tools that can help inspect SMB services.

### Check SMB Port Availability

```bash
nc -vz 192.168.56.101 445
```

### Inspect SMB Client Version

```bash
smbclient --version
```

This displays the local Samba client version, not the remote server version.

### List Shares Without Supplying Credentials

```bash
smbclient -L //192.168.56.101 -N
```

This attempts an unauthenticated share listing.

The server may reject the request or restrict the returned information.

### Inspect SMB Client Help

```bash
smbclient --help
```

### Compare Results

| Observation | Metasploit | smbclient |
|---|---|---|
| Service reachable | | |
| Share names | | |
| Anonymous listing | | |
| Authentication required | | |
| Error messages | | |

### Analysis

Different tools may produce different results because of:

- Authentication requirements.
- SMB dialect negotiation.
- Client implementation.
- Server security configuration.
- Network filtering.
- Anonymous access restrictions.

A failed unauthenticated listing does not prove that no shares exist.

---

## 10. Lab Exercise E — SMB Database Integration

### Objective

Understand how Metasploit stores discovered host and service information.

Check the database:

```msf
db_status
```

Display recorded hosts:

```msf
hosts
```

Display discovered services:

```msf
services
```

Filter services by SMB:

```msf
services -p 445
```

Review the workspace:

```msf
workspace
```

### Why Database Integration Matters

During a larger assessment, multiple scanners may collect information about the same target.

The database helps organize:

- Hosts.
- Services.
- Ports.
- Notes.
- Other assessment information.

### Exercise Questions

1. Was the target recorded in the database?
2. Was port 445 recorded?
3. Can you distinguish a discovered service from a confirmed vulnerability?
4. Why is centralized assessment data useful?

---

## 11. Understanding SMB Enumeration Results

Consider the following example:

```text
Target: 192.168.56.101
Port: 445/TCP
Service: SMB
Supported Versions: SMB 2, SMB 3
Preferred Dialect: SMB 3.1.1
Signing: Required
Shares: PUBLIC, DOCUMENTS
```

### Valid Observations

- The target exposes an SMB service on TCP port 445.
- The service supports SMB 2 and SMB 3.
- SMB 3.1.1 is the preferred dialect.
- SMB signing is required.
- Two share names were identified.

### Invalid Conclusions

The following conclusions are not supported by this information alone:

- The target is vulnerable.
- Every discovered share is publicly accessible.
- Every share is writable.
- The server is running a specific operating system.
- The server has no SMB-related security weaknesses.

Always distinguish observed information from assumptions.

---

## 12. Troubleshooting

| Problem | Possible Cause | Suggested Check |
|---|---|---|
| Connection refused | SMB service is unavailable | Verify the target service |
| Connection timeout | Firewall or routing issue | Check network connectivity |
| No SMB response | Wrong port or service | Verify port 445 or 139 |
| Share enumeration denied | Authentication required | Review authorized access policy |
| No shares returned | Enumeration restricted | Consult server configuration |
| SMBv1 not detected | SMBv1 disabled or unavailable | Review protocol support |
| Unexpected dialect | Client/server negotiation differences | Inspect module output |
| Database unavailable | Database service disconnected | Check `db_status` |
| Authentication error | Invalid or unauthorized credentials | Verify lab account configuration |

### Useful Metasploit Commands

```msf
search smb
info auxiliary/scanner/smb/smb_version
info auxiliary/scanner/smb/smb_enumshares
show options
show advanced
back
```

---

## 13. Practical Challenge

### Scenario

You are conducting an authorized SMB configuration assessment against an isolated Windows or Samba laboratory server.

Your objective is to document the exposed SMB service and its configuration.

### Requirements

**Task 1 — Service Verification**

Verify that the SMB service is reachable.

**Task 2 — Version Detection**

Identify supported SMB protocol versions.

**Task 3 — SMBv1 Assessment**

Determine whether SMBv1 is supported.

**Task 4 — Security Configuration**

Record SMB signing requirements and other reported capabilities.

**Task 5 — Share Enumeration**

Identify available SMB shares without extracting file contents.

**Task 6 — Manual Verification**

Compare the results with an independent SMB client.

**Task 7 — Database Review**

Inspect the recorded host and SMB service.

**Task 8 — Reporting**

Create a consolidated SMB enumeration report.

### Completion Checklist

- [ ] Verified target authorization.
- [ ] Confirmed SMB connectivity.
- [ ] Identified the SMB version.
- [ ] Recorded the preferred dialect.
- [ ] Assessed SMBv1 support.
- [ ] Recorded SMB signing information.
- [ ] Enumerated available share names.
- [ ] Compared Metasploit and smbclient results.
- [ ] Reviewed database records.
- [ ] Documented observations and limitations.

---

## 14. SMB Enumeration Report Template

Create:

`smb-enumeration-report.md`

```markdown
# SMB Enumeration Report

## 1. Assessment Information

Assessment Name:
Assessment Date:
Analyst:
Target IP:
Authorization Reference:

## 2. Target Information

Target Host:
Target Operating System:
SMB Port:
NetBIOS Port:
Workgroup or Domain:

## 3. SMB Service Identification

Metasploit Module:
Service Status:
Supported SMB Versions:
Preferred Dialect:
Server GUID:
Authentication Domain:

## 4. SMB Security Configuration

SMB Signing:
SMBv1 Support:
Encryption Capabilities:
Compression Capabilities:
Additional Observations:

## 5. Share Enumeration

| Share Name | Type | Access Status | Notes |
|---|---|---|---|
| | | | |

## 6. Manual Verification

Tool:
SMB Client Version:
Connection Result:
Share Listing Result:
Authentication Requirement:
Differences:

## 7. Metasploit Database

Database Status:
Workspace:
Recorded Host:
Recorded SMB Service:

## 8. Findings

Observation 1:
Evidence:
Potential Impact:
Recommended Review:

Observation 2:
Evidence:
Potential Impact:
Recommended Review:

## 9. Limitations

Unavailable Information:
Authentication Restrictions:
Network Restrictions:
Additional Validation Required:

## 10. Recommendations

Disable unnecessary legacy protocols.
Require SMB signing where appropriate.
Restrict SMB access to authorized networks.
Review share permissions.
Restrict administrative shares.
Monitor SMB service exposure.

## 11. Conclusion

Summarize the observed SMB configuration.

## 12. Authorization Statement

All testing was restricted to explicitly
authorized laboratory systems.
```

---

## 15. Knowledge Check

Answer these questions before moving to the next laboratory.

1. What does SMB stand for?
2. Which TCP port is commonly used by modern SMB?
3. What is the purpose of port 139?
4. What is the difference between SMB and Samba?
5. What is an SMB dialect?
6. Why is SMBv1 considered obsolete?
7. What is the purpose of SMB signing?
8. Which Metasploit module identifies SMB versions?
9. Which Metasploit module enumerates SMB shares?
10. Does share visibility prove that a user can access its contents?
11. Does an open SMB port prove that the server is vulnerable?
12. Why should SMB access be restricted to trusted network segments?

### Suggested Answers

1. Server Message Block.
2. TCP port 445.
3. It supports SMB over NetBIOS Session Service.
4. SMB is a protocol; Samba is an open-source implementation.
5. A negotiated SMB protocol version.
6. It lacks modern security improvements and is no longer recommended.
7. It protects SMB message integrity.
8. `auxiliary/scanner/smb/smb_version`.
9. `auxiliary/scanner/smb/smb_enumshares`.
10. No. Access depends on authentication and permissions.
11. No. An open port only indicates service reachability.
12. To reduce unnecessary exposure and limit unauthorized access.

---

## 16. Completion Criteria

This laboratory is complete when you can:

- Explain SMB fundamentals.
- Identify SMB ports and protocol versions.
- Use the SMB version detection module.
- Assess SMBv1 support.
- Understand SMB signing.
- Enumerate authorized SMB share names.
- Compare Metasploit results with manual verification.
- Interpret SMB findings accurately.
- Produce a structured SMB enumeration report.

**Recommended passing score:** 80% on the knowledge check.

---

## 17. Official References

- [Rapid7 — SMB Workflows](https://github.com/rapid7/metasploit-framework/blob/master/docs/metasploit-framework.wiki/Metasploit-Guide-SMB.md)
- [Rapid7 — SMB Version Detection](https://github.com/rapid7/metasploit-framework/blob/master/documentation/modules/auxiliary/scanner/smb/smb_version.md)
- [Rapid7 — SMB Share Enumeration](https://github.com/rapid7/metasploit-framework/blob/master/documentation/modules/auxiliary/scanner/smb/smb_enumshares.md)
- [Rapid7 — SMBv1 Detection](https://github.com/rapid7/metasploit-framework/blob/master/documentation/modules/auxiliary/scanner/smb/smb1.md)
- [Microsoft — SMB Security](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-security)
- [Microsoft — SMB Overview](https://learn.microsoft.com/en-us/windows-server/storage/file-server/file-server-smb-overview)
- [Samba Documentation](https://www.samba.org/samba/docs/)

---

## Next Lab

**Lab 12 — FTP Enumeration**

In the next laboratory, you will explore FTP services, identify server information, understand anonymous access configuration, and document FTP service exposure using authorized laboratory systems.

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
