
# Lab 44 — HTB Enumeration

## 1. Lab Overview

Enumeration is a fundamental phase of a structured security assessment.

After establishing access to an authorized Hack The Box laboratory environment, the next objective is to understand the target's exposed services, available information, and potential areas requiring further investigation.

Enumeration is not simply running scanning tools. It involves collecting, organizing, validating, and interpreting technical observations.

In this laboratory, you will learn how to:

- Confirm the authorized assessment scope.
- Identify the target's network presence.
- Discover exposed TCP services.
- Identify service versions and technologies.
- Review HTTP, SSH, SMB, FTP, and database services.
- Use Metasploit auxiliary modules for information gathering.
- Organize enumeration findings.
- Distinguish observations from verified vulnerabilities.
- Prepare an enumeration report.

**Lab Type:** Practical Enumeration  
**Difficulty:** Beginner to Intermediate  
**Primary Focus:** Network and Service Discovery  
**Tools:** Nmap, Metasploit Framework, Msfconsole, Linux networking utilities

> **Authorization requirement:** Perform practical activities only against the HTB machine currently assigned to you. Never use the target address as permission to scan unrelated systems.

## 2. What Is Enumeration?

Enumeration is the systematic process of collecting information about a target system and its exposed services.

It helps an assessor understand:

- Which services are available?
- Which ports are accessible?
- What software is running?
- Which service versions can be identified?
- What information is publicly exposed?
- Which configurations require further review?
- What should be investigated next?

### Discovery vs. Enumeration

These concepts are related but serve different purposes.

| Activity | Purpose | Example |
|---|---|---|
| Host Discovery | Identify active systems | Determine whether a target responds |
| Port Scanning | Identify accessible ports | Find TCP ports accepting connections |
| Service Detection | Identify services | Recognize SSH or HTTP |
| Version Detection | Identify software versions | Determine an advertised server version |
| Enumeration | Collect detailed service information | Review HTTP headers or SMB capabilities |
| Vulnerability Assessment | Evaluate potential weaknesses | Compare observed versions with known advisories |

### Enumeration Workflow

```text
Scope Verification
       |
       v
Target Confirmation
       |
       v
Host Discovery
       |
       v
Port Discovery
       |
       v
Service Identification
       |
       v
Version Detection
       |
       v
Service Enumeration
       |
       v
Evidence Collection
       |
       v
Findings Documentation
```

## 3. Confirm the Assessment Scope

Before collecting information, confirm the target and its authorization.

Record the following information:

| Field | Description |
|---|---|
| Platform | Hack The Box |
| Machine | Assigned laboratory machine |
| Target IP | Address displayed by HTB |
| Access Method | OpenVPN or Pwnbox |
| Assessment Scope | Explicitly assigned target |
| Start Time | Assessment start |
| Restrictions | Platform rules and exercise limitations |

### Scope Verification

Check your current network configuration:

```bash
ip addr
```

Inspect routing information:

```bash
ip route
```

Verify the target address against the HTB dashboard.

Do not assume that an address from an old machine session remains valid after a reset.

## 4. Host Discovery

Host discovery helps determine whether an authorized target is reachable.

### Basic Connectivity Check

```bash
ping -c 4 <TARGET_IP>
```

Example using a placeholder:

```bash
ping -c 4 10.10.10.10
```

Interpretation:

- Replies indicate that ICMP communication is working.
- Packet loss may indicate filtering, network problems, or an inactive target.
- No response does not necessarily mean the target is offline.

Some systems block ICMP traffic.

### Review the Network Path

```bash
ip route get <TARGET_IP>
```

This command helps identify the local route used to reach the target.

### Host Discovery with Nmap

For an authorized HTB target:

```bash
nmap -sn <TARGET_IP>
```

The `-sn` option performs host discovery without a port scan.

Record:

- Target address.
- Discovery result.
- Response behavior.
- Time of observation.
- Any relevant limitations.

## 5. Port Scanning

Port scanning identifies accessible network ports.

A port is a logical communication endpoint associated with a network service.

### Common TCP Port States

| State | Meaning |
|---|---|
| Open | A service is accepting connections |
| Closed | The port is reachable but no service is listening |
| Filtered | A filtering mechanism prevents a definitive result |
| Open\|Filtered | The scanner cannot distinguish between open and filtered |
| Closed\|Filtered | The scanner cannot distinguish between closed and filtered |

### Common TCP Ports

| Port | Common Service |
|---:|---|
| 21 | FTP |
| 22 | SSH |
| 25 | SMTP |
| 53 | DNS |
| 80 | HTTP |
| 110 | POP3 |
| 139 | NetBIOS |
| 143 | IMAP |
| 443 | HTTPS |
| 445 | SMB |
| 3306 | MySQL |
| 3389 | RDP |
| 5432 | PostgreSQL |
| 5900 | VNC |
| 8080 | Alternative HTTP |

These are conventional assignments. A service may use a nonstandard port.

### Basic TCP Scan

Against the assigned laboratory target:

```bash
nmap -sT <TARGET_IP>
```

The `-sT` option performs a TCP connect scan.

### Scan Selected Ports

```bash
nmap -sT -p 22,80,443 <TARGET_IP>
```

This limits the scan to the specified ports.

### Save Scan Results

```bash
nmap -sT -p 22,80,443 -oN initial-scan.txt <TARGET_IP>
```

The `-oN` option saves output in normal text format.

### Important Considerations

- Use only the assigned target.
- Keep scanning within platform and exercise limits.
- Avoid unnecessary traffic.
- Record the exact scan parameters.
- Do not interpret an open port as proof of a vulnerability.

## 6. Service and Version Detection

After identifying accessible ports, determine which services are operating.

### Nmap Service Detection

```bash
nmap -sV -p 22,80,443 <TARGET_IP>
```

The `-sV` option attempts to identify service software and version information.

Example output:

```text
PORT    STATE SERVICE VERSION
22/tcp  open  ssh     OpenSSH
80/tcp  open  http    Apache httpd
443/tcp open  https   HTTPS
```

This is illustrative output, not a real HTB machine result.

### Understanding Service Information

| Field | Meaning |
|---|---|
| PORT | Network port |
| STATE | Observed port state |
| SERVICE | Identified service |
| VERSION | Detected software information |

Version detection is not always definitive.

A service may:

- Hide its version.
- Return incomplete banners.
- Use a customized build.
- Run behind a proxy.
- Use a nonstandard service port.

Treat detected versions as observations that may require corroboration.

## 7. HTTP Enumeration

HTTP enumeration focuses on web server information and application behavior.

Common ports include:

- TCP 80 — HTTP.
- TCP 443 — HTTPS.
- TCP 8080 — Alternative HTTP.
- TCP 8443 — Alternative HTTPS.

### Inspect HTTP Response Headers

```bash
curl -I http://<TARGET_IP>
```

For HTTPS:

```bash
curl -I https://<TARGET_IP>
```

Review:

- HTTP response status.
- Server header.
- Content type.
- Redirect behavior.
- Security-related headers.
- Cookie-related headers.

### Retrieve the Page Title

```bash
curl -s http://<TARGET_IP>
```

Review the returned HTML in a controlled manner.

### Metasploit HTTP Version Module

Inside Msfconsole:

```text
search type:auxiliary http_version
```

Inspect the module:

```text
info auxiliary/scanner/http/http_version
```

Review its configuration:

```text
use auxiliary/scanner/http/http_version
show options
```

For an authorized laboratory exercise, configure the assigned target using the module's documented options.

Do not execute a module without reviewing its purpose, options, and scope.

### HTTP Enumeration Checklist

- [ ] HTTP service identified.
- [ ] HTTPS service identified where applicable.
- [ ] Response status recorded.
- [ ] Server information reviewed.
- [ ] Redirect behavior recorded.
- [ ] Relevant security headers reviewed.
- [ ] Observations documented.

## 8. SSH Enumeration

SSH provides encrypted remote administration.

The conventional TCP port is 22.

### Identify the SSH Service

```bash
nmap -sV -p 22 <TARGET_IP>
```

Example:

```text
22/tcp open ssh OpenSSH
```

### Review SSH Information

Depending on the information exposed by the service, review:

- SSH implementation.
- Advertised version.
- Supported protocol information.
- Cryptographic configuration.
- Host key information.

### Metasploit SSH Version Module

Search:

```text
search type:auxiliary ssh_version
```

Inspect:

```text
info auxiliary/scanner/ssh/ssh_version
```

Review the available configuration:

```text
use auxiliary/scanner/ssh/ssh_version
show options
```

This module is intended for SSH service identification.

Do not perform password guessing or unauthorized authentication attempts as part of this laboratory.

### SSH Enumeration Checklist

- [ ] SSH port identified.
- [ ] Service implementation recorded.
- [ ] Advertised version recorded.
- [ ] Available protocol information reviewed.
- [ ] Findings documented.

## 9. SMB Enumeration

Server Message Block (SMB) is commonly used for network file sharing and related Windows services.

Common ports:

| Port | Purpose |
|---:|---|
| 139 | SMB over NetBIOS |
| 445 | Direct-hosted SMB |

### Identify SMB

```bash
nmap -sV -p 139,445 <TARGET_IP>
```

### Review SMB Information with Nmap

```bash
nmap --script smb-protocols -p 445 <TARGET_IP>
```

This script helps identify supported SMB protocol dialects.

### Metasploit SMB Version Module

Search:

```text
search type:auxiliary smb_version
```

Inspect:

```text
info auxiliary/scanner/smb/smb_version
```

Review the options:

```text
use auxiliary/scanner/smb/smb_version
show options
```

### SMB Enumeration Checklist

- [ ] SMB ports identified.
- [ ] Service version reviewed.
- [ ] Supported protocol information reviewed.
- [ ] Signing configuration considered.
- [ ] Relevant observations recorded.

Avoid accessing, copying, or extracting data from shares unless the specific exercise explicitly authorizes that activity.

## 10. FTP Enumeration

FTP is a file transfer protocol.

Its conventional control port is TCP 21.

### Identify FTP

```bash
nmap -sV -p 21 <TARGET_IP>
```

### Review FTP Service Information

Possible observations include:

- Server implementation.
- Advertised version.
- FTP response codes.
- Supported protocol extensions.
- Whether the service indicates TLS support.

### Metasploit FTP Version Module

Search:

```text
search type:auxiliary ftp_version
```

Inspect:

```text
info auxiliary/scanner/ftp/ftp_version
```

Review:

```text
use auxiliary/scanner/ftp/ftp_version
show options
```

### FTP Enumeration Checklist

- [ ] FTP service identified.
- [ ] Service version recorded.
- [ ] Banner information reviewed.
- [ ] TLS support considered.
- [ ] Findings documented.

Do not perform brute-force attempts or unauthorized file transfers.

## 11. Database Service Enumeration

Database services may expose valuable information about an organization's infrastructure.

Common database ports include:

| Port | Database |
|---:|---|
| 1433 | Microsoft SQL Server |
| 1521 | Oracle Database |
| 3306 | MySQL |
| 5432 | PostgreSQL |
| 27017 | MongoDB |
| 6379 | Redis |

### Identify Database Ports

```bash
nmap -sV -p 1433,1521,3306,5432,27017,6379 <TARGET_IP>
```

### Review Metasploit Database Modules

Search for relevant auxiliary modules:

```text
search type:auxiliary mysql
```

```text
search type:auxiliary postgres
```

```text
search type:auxiliary mssql
```

Inspect a candidate module before considering its use:

```text
info <MODULE_PATH>
```

### Database Enumeration Checklist

- [ ] Database-related ports reviewed.
- [ ] Service identification recorded.
- [ ] Version information reviewed.
- [ ] Network exposure documented.
- [ ] Authentication and authorization requirements noted.
- [ ] No unauthorized database access attempted.

An exposed database port is not automatically evidence of a vulnerability.

## 12. Using Metasploit for Enumeration

Metasploit Framework includes auxiliary modules that can support information gathering.

The following workflow demonstrates module discovery and inspection.

### Step 1 — Search for a Module

```text
search type:auxiliary name:http_version
```

### Step 2 — Inspect the Module

```text
info auxiliary/scanner/http/http_version
```

Review:

- Module description.
- Purpose.
- Available options.
- Required configuration.
- References.
- Potential side effects.

### Step 3 — Select the Module

```text
use auxiliary/scanner/http/http_version
```

### Step 4 — Review Options

```text
show options
```

### Step 5 — Review Advanced Options

```text
show advanced
```

### Step 6 — Check Missing Configuration

```text
show missing
```

These steps demonstrate how to inspect and prepare an auxiliary module.

Module execution is not necessary to understand its configuration and purpose.

### Useful Msfconsole Commands

| Command | Purpose |
|---|---|
| `search` | Search available modules |
| `info` | Display module information |
| `use` | Select a module |
| `show options` | Display configuration options |
| `show advanced` | Display advanced settings |
| `show missing` | Identify missing required options |
| `back` | Leave the current module context |
| `version` | Display Framework version |
| `db_status` | Check database connectivity |

## 13. Organizing Enumeration Results

Raw scan output is not a professional assessment report.

Convert observations into structured records.

### Service Inventory Template

| Port | Protocol | Service | Version | Observation |
|---:|---|---|---|---|
| 22 | TCP | SSH | Detected version | Remote administration |
| 80 | TCP | HTTP | Detected version | Web service |
| 445 | TCP | SMB | Detected version | File sharing |

The values above are illustrative placeholders.

### Evidence Classification

Use clear categories when documenting results.

| Classification | Meaning |
|---|---|
| Observed | Directly seen during assessment |
| Corroborated | Supported by multiple sources |
| Validated | Confirmed through an appropriate validation method |
| Suspected | Requires further investigation |
| Not Confirmed | Insufficient evidence |

### Example Finding

```markdown
## Finding: Exposed Network Service

**Finding ID:** HTB-ENUM-001

**Asset:** Assigned HTB target

**Observation:**
A network service was identified on an accessible TCP port.

**Evidence:**
- Port scan output.
- Service identification output.
- Assessment timestamp.

**Security Impact:**
The exposure requires further review based on the
service's intended purpose and security configuration.

**Validation Status:** Observed

**Recommendation:**
Confirm whether the service is required and review
its configuration against the relevant security baseline.
```

## 14. Common Enumeration Mistakes

| Mistake | Why It Matters | Improvement |
|---|---|---|
| Scanning without confirming scope | May affect unauthorized systems | Verify target first |
| Treating ICMP failure as host failure | May miss filtered systems | Use multiple approved observations |
| Assuming port numbers identify services | Services can use nonstandard ports | Perform service identification |
| Trusting version banners completely | Banners can be misleading | Corroborate findings |
| Treating every open port as vulnerable | Exposure alone does not prove weakness | Perform evidence-based assessment |
| Ignoring timestamps | Makes findings harder to reproduce | Record collection time |
| Keeping unstructured notes | Important findings can be lost | Use a consistent template |
| Running modules without inspection | May create unintended effects | Review module documentation |

## 15. Practical Exercise

### Exercise — Build an HTB Service Inventory

**Objective:** Create a structured service inventory for one assigned HTB laboratory target.

**Environment:** Authorized HTB machine.

**Tools:** Nmap, Msfconsole, Linux networking utilities.

### Task 1 — Record the Target

Create a new Markdown file:

```text
HTB_Enumeration_Report.md
```

Record:

- Platform.
- Machine name.
- Assigned target IP.
- Access method.
- Assessment scope.
- Assessment timestamp.

### Task 2 — Verify Connectivity

Review your network configuration:

```bash
ip addr
```

```bash
ip route
```

Perform a basic connectivity check:

```bash
ping -c 4 <TARGET_IP>
```

Record the result and any limitations.

### Task 3 — Identify Accessible Ports

Within the assigned target scope:

```bash
nmap -sT <TARGET_IP>
```

Save the result:

```bash
nmap -sT -oN ports.txt <TARGET_IP>
```

Record the discovered ports.

### Task 4 — Identify Services

Use the previously discovered ports:

```bash
nmap -sV -p <DISCOVERED_PORTS> <TARGET_IP>
```

Save the output:

```bash
nmap -sV -p <DISCOVERED_PORTS> -oN services.txt <TARGET_IP>
```

Do not assume that every service version is definitive.

### Task 5 — Review Relevant Services

For each identified service:

1. Determine its purpose.
2. Review its advertised version.
3. Identify relevant security configuration questions.
4. Record observations.
5. Identify missing evidence.

### Task 6 — Inspect Metasploit Modules

Inside Msfconsole, search for relevant auxiliary modules.

For each candidate:

- Inspect its description.
- Review its options.
- Identify its intended purpose.
- Record whether it is suitable for the assessment.

Do not execute modules as part of this exercise.

### Task 7 — Prepare the Inventory

Create a table containing:

| Port | Protocol | Service | Version | Evidence ID |
|---:|---|---|---|---|
| Example | TCP | Example Service | Unknown | EV-001 |

Replace the example with your actual authorized laboratory observations.

### Task 8 — Write Your Conclusion

Answer:

- Which services were identified?
- Which versions were observable?
- Which services need additional investigation?
- Were any results inconclusive?
- What should be reviewed next?

## 16. Final Enumeration Report Template

Use this template as the final deliverable.

```markdown
# HTB Enumeration Report

## 1. Assessment Information

- Platform:
- Machine:
- Target IP:
- Assessment Date:
- Assessment Scope:

## 2. Environment

- Operating System:
- Assessment Tool:
- VPN Status:
- Metasploit Version:

## 3. Host Discovery

- Target Reachability:
- Discovery Method:
- Observations:

## 4. Port Inventory

| Port | Protocol | State | Service |
|---|---|---|---|

## 5. Service Identification

| Service | Version | Evidence | Confidence |
|---|---|---|---|

## 6. Enumeration Findings

### Finding 1

- Observation:
- Evidence:
- Security Relevance:
- Validation Status:

## 7. Limitations

- Incomplete responses:
- Unavailable information:
- Assessment restrictions:

## 8. Recommendations

- Further configuration review:
- Additional evidence required:
- Defensive recommendations:

## 9. Conclusion

Summarize the enumeration results.
```

## 17. Knowledge Check

Answer the following questions.

**Question 1:** What is the difference between host discovery and service enumeration?

**Question 2:** What does the Nmap `-sV` option attempt to identify?

**Question 3:** Why is an open port not sufficient evidence of a vulnerability?

**Question 4:** Which TCP ports are commonly associated with SMB?

**Question 5:** What is the purpose of the Metasploit `info` command?

**Question 6:** Why should service banners be treated as observations rather than definitive proof?

**Question 7:** What is the difference between an observed finding and a validated finding?

**Question 8:** Why should an assessment report include its scope and limitations?

**Question 9:** Why is it important to record the exact target IP assigned by HTB?

**Question 10:** What should you inspect before using a Metasploit auxiliary module?

## 18. Completion Criteria

This laboratory is complete when:

- [ ] HTB target scope has been verified.
- [ ] Network configuration has been reviewed.
- [ ] Host discovery concepts are understood.
- [ ] TCP port scanning concepts are understood.
- [ ] Service identification has been completed.
- [ ] Version detection limitations are understood.
- [ ] HTTP enumeration concepts are understood.
- [ ] SSH enumeration concepts are understood.
- [ ] SMB enumeration concepts are understood.
- [ ] FTP enumeration concepts are understood.
- [ ] Database service identification is understood.
- [ ] Metasploit auxiliary modules have been inspected.
- [ ] Service inventory has been prepared.
- [ ] Evidence has been organized.
- [ ] Enumeration report has been completed.

## 19. References

- [Hack The Box — Official Website](https://www.hackthebox.com/)
- [HTB Help Center](https://help.hackthebox.com/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Nmap Service and Version Detection](https://nmap.org/book/man-version-detection.html)
- [Metasploit Documentation](https://docs.metasploit.com/)
- [Rapid7 Metasploit Framework](https://github.com/rapid7/metasploit-framework)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
