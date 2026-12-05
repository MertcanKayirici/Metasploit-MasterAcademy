
# Part 03 — Auxiliary Modules

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Auxiliary Scanning • Service Enumeration • Vulnerability Assessment
</p>

---

## Overview

This part focuses on using Metasploit auxiliary modules for controlled information gathering, service enumeration, and vulnerability assessment.

Auxiliary modules provide functionality beyond exploitation. They can help security professionals identify services, inspect protocols, collect technical information, and assess specific security conditions.

Throughout this part, you will work with common network services and database technologies while learning how to interpret scanner results and document security observations.

All practical activities must be performed against explicitly authorized laboratory systems.

---

## Learning Objectives

By completing this part, you will be able to:

- Explain the purpose of auxiliary modules.
- Understand the difference between scanners and exploit modules.
- Identify common network services.
- Enumerate HTTP and HTTPS services.
- Inspect SMB protocol configurations.
- Identify FTP and SSH services.
- Understand DNS enumeration.
- Identify common database services.
- Perform controlled vulnerability assessments.
- Interpret scanner results.
- Correlate findings with external security references.
- Use Metasploit database integration.
- Produce structured technical reports.

---

## Laboratory Structure

| # | Laboratory | Main Focus |
|---:|---|---|
| 10 | HTTP Enumeration | HTTP services, headers, methods, and server identification |
| 11 | SMB Enumeration | SMB versions, dialects, and share discovery |
| 12 | FTP Enumeration | FTP banners, service versions, and anonymous access assessment |
| 13 | SSH Enumeration | SSH service identification and protocol security |
| 14 | DNS Enumeration | DNS records, resolution, and infrastructure information |
| 15 | Database Enumeration | MySQL, PostgreSQL, and Microsoft SQL Server |
| 16 | Vulnerability Scanning | Vulnerability detection, validation, and risk assessment |

---

## Prerequisites

Before starting this part, you should have completed:

- [Part 01 — Fundamentals](../Part_01_Fundamentals/README.md)
- [Part 02 — Information Gathering](../Part_02_Information_Gathering/README.md)

You should understand:

- Metasploit console navigation.
- Module searching and inspection.
- Module configuration.
- Basic TCP/IP networking.
- Common network ports.
- Service identification.
- Nmap fundamentals.
- Authorized laboratory setup.

---

## Recommended Learning Order

Complete the laboratories in numerical order.

```text
HTTP Enumeration
       |
       v
SMB Enumeration
       |
       v
FTP Enumeration
       |
       v
SSH Enumeration
       |
       v
DNS Enumeration
       |
       v
Database Enumeration
       |
       v
Vulnerability Scanning
       |
       v
Part 03 Assessment
```

Each laboratory builds on concepts introduced in the previous exercises.

---

## Laboratory Details

### Lab 10 — HTTP Enumeration

**File:** `10_HTTP_Enumeration.md`

Topics:

- HTTP and HTTPS fundamentals.
- HTTP response status codes.
- HTTP response headers.
- Web server identification.
- Page title discovery.
- HTTP method inspection.
- Metasploit HTTP auxiliary modules.
- Manual verification with curl.
- Enumeration reporting.

**Expected Outcome:**

You can identify web services and collect basic HTTP information using Metasploit and manual verification.

### Lab 11 — SMB Enumeration

**File:** `11_SMB_Enumeration.md`

Topics:

- SMB protocol fundamentals.
- SMB ports and dialects.
- SMB version identification.
- SMBv1 detection.
- SMB signing concepts.
- Share enumeration.
- Metasploit SMB auxiliary modules.
- SMB security considerations.

**Expected Outcome:**

You can identify SMB services, understand protocol versions, and document exposed SMB information.

### Lab 12 — FTP Enumeration

**File:** `12_FTP_Enumeration.md`

Topics:

- FTP, FTPS, and SFTP.
- Active and passive FTP.
- FTP response codes.
- FTP version identification.
- Banner inspection.
- FTP feature discovery.
- Controlled anonymous access assessment.
- FTP security recommendations.

**Expected Outcome:**

You can identify FTP services, interpret banners, and evaluate basic access configuration in a dedicated laboratory.

### Lab 13 — SSH Enumeration

**File:** `13_SSH_Enumeration.md`

Topics:

- SSH protocol fundamentals.
- SSH service identification.
- SSH banner interpretation.
- SSH protocol versions.
- Cryptographic algorithm concepts.
- SSH service exposure.
- SSH security considerations.
- Enumeration reporting.

**Expected Outcome:**

You can identify SSH services and interpret their exposed service information without attempting credential attacks.

### Lab 14 — DNS Enumeration

**File:** `14_DNS_Enumeration.md`

Topics:

- DNS fundamentals.
- DNS record types.
- DNS resolution.
- DNS server identification.
- DNS information gathering.
- DNS configuration review.
- Controlled DNS queries.
- DNS security considerations.

**Expected Outcome:**

You can collect and interpret DNS information within an authorized assessment scope.

### Lab 15 — Database Enumeration

**File:** `15_Database_Enumeration.md`

Topics:

- Database service fundamentals.
- Common database ports.
- MySQL and MariaDB.
- PostgreSQL.
- Microsoft SQL Server.
- SQL Server Browser.
- Database version identification.
- Metasploit database integration.
- Database exposure assessment.

**Expected Outcome:**

You can identify common database services and document their network exposure.

### Lab 16 — Vulnerability Scanning

**File:** `16_Vulnerability_Scanning.md`

Topics:

- Vulnerability scanning fundamentals.
- CVE and CVSS.
- Service version correlation.
- Metasploit vulnerability checks.
- SMBv1 assessment.
- MS17-010 detection concepts.
- False positives and false negatives.
- Vulnerability validation.
- Risk assessment and reporting.

**Expected Outcome:**

You can identify potential security weaknesses, evaluate scanner results, and distinguish suspected findings from validated vulnerabilities.

---

## Important Auxiliary Modules

The following modules are covered throughout this part.

| Module | Purpose |
|---|---|
| `auxiliary/scanner/http/http_version` | HTTP server identification |
| `auxiliary/scanner/http/title` | HTTP page title discovery |
| `auxiliary/scanner/http/options` | HTTP method inspection |
| `auxiliary/scanner/smb/smb_version` | SMB version identification |
| `auxiliary/scanner/smb/smb1` | SMBv1 protocol detection |
| `auxiliary/scanner/smb/smb_enumshares` | SMB share enumeration |
| `auxiliary/scanner/ftp/ftp_version` | FTP version identification |
| `auxiliary/scanner/ftp/ftp_login` | FTP authentication assessment |
| `auxiliary/scanner/mysql/mysql_version` | MySQL version identification |
| `auxiliary/scanner/mssql/mssql_ping` | SQL Server instance discovery |
| `auxiliary/scanner/smb/smb_ms17_010` | MS17-010 vulnerability assessment |

**Important:** Module capabilities, options, and side effects vary. Always inspect the module documentation before execution.

Some modules perform authentication checks or protocol interactions that may have operational consequences. Use them only within an explicitly approved scope.

---

## Core Concepts

### 1. Auxiliary Modules

Auxiliary modules perform supporting security assessment activities.

They can be used for:

- Scanning.
- Service enumeration.
- Information gathering.
- Protocol inspection.
- Vulnerability detection.
- Reporting.

### 2. Service Enumeration

Service enumeration collects information about applications exposed through network services.

Examples:

- HTTP server software.
- SMB protocol support.
- FTP service versions.
- SSH banners.
- DNS configuration.
- Database service versions.

### 3. Vulnerability Assessment

Vulnerability assessment evaluates whether identified systems may contain known security weaknesses.

It requires more than identifying an open port or an old-looking version string.

### 4. Evidence Correlation

Reliable findings should be supported by multiple observations where possible.

Examples:

- Scanner output.
- Service banners.
- Vendor security advisories.
- Installed patch information.
- Configuration evidence.
- Network exposure.

---

## Metasploit Commands Reference

### Searching for Auxiliary Modules

```text
search type:auxiliary
search type:auxiliary http
search type:auxiliary smb
search type:auxiliary ftp
search type:auxiliary ssh
search type:auxiliary dns
search type:auxiliary mysql
search type:auxiliary postgres
search type:auxiliary mssql
```

### Inspecting Modules

```text
info MODULE_PATH
show options
show advanced
show missing
```

### Configuring Modules

```text
set RHOSTS TARGET
set RPORT PORT
set THREADS 1
```

### Executing a Module

```text
run
```

### Returning to the Console

```text
back
```

### Reviewing Assessment Data

```text
db_status
hosts
services
notes
vulns
```

These commands are general references. Available options and supported commands depend on the selected module and Metasploit version.

---

## Part 03 — Completion Checklist

### Laboratory Completion

- [ ] Lab 10 — HTTP Enumeration
- [ ] Lab 11 — SMB Enumeration
- [ ] Lab 12 — FTP Enumeration
- [ ] Lab 13 — SSH Enumeration
- [ ] Lab 14 — DNS Enumeration
- [ ] Lab 15 — Database Enumeration
- [ ] Lab 16 — Vulnerability Scanning

### Knowledge and Practical Skills

- [ ] Understand auxiliary module categories.
- [ ] Search for relevant modules.
- [ ] Inspect module documentation.
- [ ] Configure scanner options.
- [ ] Identify common network services.
- [ ] Interpret service banners.
- [ ] Understand database service exposure.
- [ ] Understand DNS information.
- [ ] Interpret vulnerability scanner output.
- [ ] Recognize false positives and false negatives.
- [ ] Correlate findings with external references.
- [ ] Use Metasploit database integration.
- [ ] Prepare technical assessment reports.

---

## Final Practical Assessment

### Scenario

You are conducting an authorized security assessment against an isolated laboratory network.

Your objective is to identify exposed services, collect relevant information, and document potential security weaknesses.

### Assessment Tasks

**Task 1 — HTTP**

Identify HTTP services and collect basic server information.

**Task 2 — SMB**

Identify SMB services and review protocol support.

**Task 3 — FTP**

Identify FTP services and inspect their exposed banners.

**Task 4 — SSH**

Identify SSH services and document protocol information.

**Task 5 — DNS**

Collect DNS information from an authorized test domain.

**Task 6 — Database Services**

Identify MySQL, PostgreSQL, and Microsoft SQL Server services where present.

**Task 7 — Vulnerability Assessment**

Inspect selected security conditions and correlate findings with vendor information.

**Task 8 — Database Integration**

Organize discovered hosts and services in the Metasploit workspace.

**Task 9 — Reporting**

Prepare a consolidated assessment report.

### Expected Deliverables

Create the following files:

```text
Part_03_Assessment/
├── assessment-scope.md
├── http-enumeration.md
├── smb-enumeration.md
├── ftp-enumeration.md
├── ssh-enumeration.md
├── dns-enumeration.md
├── database-enumeration.md
├── vulnerability-assessment.md
└── final-report.md
```

### Assessment Evaluation

| Category | Weight |
|---|---:|
| Service Identification | 20% |
| Module Selection | 15% |
| Module Configuration | 15% |
| Result Interpretation | 20% |
| Evidence Collection | 15% |
| Technical Reporting | 15% |
| **Total** | **100%** |

**Recommended passing score:** 80%.

---

## Safety and Authorization

All activities must follow these principles:

1. Test only systems you own or have explicit permission to assess.
2. Use isolated laboratory environments for vulnerable targets.
3. Review module documentation before execution.
4. Avoid unnecessary authentication attempts.
5. Do not perform password guessing or brute-force activity.
6. Do not access or extract unauthorized data.
7. Do not execute exploits as part of enumeration exercises.
8. Record the scope and authorization of each assessment.
9. Preserve evidence responsibly.
10. Report findings accurately and distinguish confirmed weaknesses from potential risks.

---

## Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| Module not found | Incorrect module path | Search the module again |
| Target unreachable | Network configuration | Verify routes and connectivity |
| No scanner results | Service unavailable | Verify target service |
| Connection timeout | Firewall filtering | Review approved network rules |
| Version not identified | Limited service response | Compare with manual verification |
| Database disconnected | PostgreSQL unavailable | Review `db_status` |
| Unexpected module behavior | Unsupported option or side effect | Read module documentation |
| Inconsistent results | Network or service changes | Repeat controlled verification |

---

## Official References

- [Rapid7 Metasploit Documentation](https://docs.metasploit.com/)
- [Rapid7 Metasploit Framework](https://github.com/rapid7/metasploit-framework)
- [Rapid7 Auxiliary Modules](https://github.com/rapid7/metasploit-framework/tree/master/modules/auxiliary)
- [Nmap Documentation](https://nmap.org/book/man.html)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [NIST National Vulnerability Database](https://nvd.nist.gov/)
- [CVE Program](https://www.cve.org/)
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)

---

## Next Part

**Part 04 — Exploitation**

The next part introduces Metasploit exploit modules and controlled exploitation concepts.

You will study:

- Exploit module selection.
- Target compatibility.
- Module configuration.
- Exploit validation.
- Controlled exploitation.
- Exploit troubleshooting.

The focus remains on authorized, isolated laboratory systems and responsible security testing.

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
