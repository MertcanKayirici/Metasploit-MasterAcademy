
# Lab 07 — Service Enumeration

## 1. Overview

Service enumeration is the process of identifying network services running on a target system and collecting information about their configuration and implementation.

After identifying active hosts, the next step is to understand what those systems expose over the network.

A host may provide services such as:

- HTTP and HTTPS
- SSH
- FTP
- SMB
- DNS
- Database services
- Remote administration services

Metasploit provides auxiliary scanner modules that can collect service information without exploiting the target.

In this laboratory, you will inspect service enumeration modules, identify service banners, examine version information, and compare the results with Nmap.

**Lab Type:** Information Gathering  
**Difficulty:** Beginner  
**Estimated Time:** 45–60 minutes  
**Platform:** Kali Linux / Metasploit Framework

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

- Explain service enumeration.
- Understand the difference between a port and a service.
- Identify common network services.
- Understand service banners.
- Explain service version detection.
- Search for Metasploit service enumeration modules.
- Inspect HTTP and SSH version scanner modules.
- Perform controlled enumeration against an authorized target.
- Compare Metasploit results with Nmap.
- Create a service inventory.

---

## 3. Prerequisites

| Requirement | Description |
|---|---|
| Attack machine | Prepared Kali Linux VM |
| Metasploit Framework | Installed and verified |
| Authorized target | Isolated laboratory VM |
| Host discovery | Lab 06 completed |
| Msfconsole basics | Part 01 completed |

You should have at least one reachable target with one or more enabled network services.

---

## 4. Understanding Service Enumeration

Service enumeration collects information about applications and services exposed by a target system.

It typically follows host discovery and basic port identification.

### 4.1 Port vs. Service

A port is a logical communication endpoint.

A service is an application or process that communicates through a network protocol.

For example:

| Port | Common Service | Protocol |
|---|---|---|
| 21 | FTP | TCP |
| 22 | SSH | TCP |
| 25 | SMTP | TCP |
| 53 | DNS | TCP/UDP |
| 80 | HTTP | TCP |
| 443 | HTTPS | TCP |
| 445 | SMB | TCP |
| 3306 | MySQL | TCP |
| 5432 | PostgreSQL | TCP |
| 1433 | Microsoft SQL Server | TCP |

These are common associations, not guarantees. Services can run on non-standard ports.

### 4.2 What Information Can Be Collected?

Service enumeration may reveal:

- Service name.
- Service version.
- Server banner.
- Protocol information.
- Supported features.
- TLS configuration details.
- Software identification.
- Additional service metadata.

### 4.3 Enumeration Workflow

```text
Identify Active Host
        |
        v
Identify Open Ports
        |
        v
Identify Services
        |
        v
Collect Banner Information
        |
        v
Determine Service Versions
        |
        v
Compare with Known Inventory
        |
        v
Document Findings
```

---

## 5. Understanding Service Banners

A service banner is information returned by a network service during an initial connection or protocol exchange.

Example:

```text
SSH-2.0-OpenSSH_9.2p1 Debian-2
```

Possible interpretation:

| Field | Meaning |
|---|---|
| SSH-2.0 | SSH protocol identification |
| OpenSSH | Software implementation |
| 9.2p1 | Advertised software version |
| Debian-2 | Distribution-specific package information |

### 5.1 HTTP Server Information

An HTTP response may include a `Server` header.

Example:

```http
HTTP/1.1 200 OK
Server: Apache/2.4.57
Content-Type: text/html
```

The header may disclose the server software and version.

However, server headers can be:

- Removed.
- Modified.
- Generic.
- Inaccurate.
- Deliberately obscured.

### 5.2 Why Banners Matter

Banner information helps security professionals:

- Build an application inventory.
- Identify outdated software.
- Compare observed versions with approved versions.
- Identify unexpected services.
- Prepare further defensive validation.

### Important

A banner is an observation, not proof that a particular vulnerability exists.

Version information should be validated against reliable vendor documentation and the target's actual software inventory.

---

## 6. Exercise 1 — Identify Open Services with Nmap

### Objective

Identify open TCP ports and service information on your authorized laboratory target.

### Step 1 — Verify Nmap

```bash
nmap --version
```

### Step 2 — Select Your Target

Use the target IP recorded in Lab 06.

Example:

```text
192.168.56.101
```

This is an illustrative address. Replace it with your actual target.

### Step 3 — Perform a Limited TCP Port Scan

```bash
nmap -sT --top-ports 100 --reason <TARGET_LAB_IP>
```

This command:

- Uses a TCP connect scan.
- Checks a limited set of common TCP ports.
- Displays reasons for port-state decisions.

### Step 4 — Review the Results

Example:

```text
PORT   STATE SERVICE
22/tcp open  ssh
80/tcp open  http
```

### Step 5 — Record Open Ports

| Port | State | Identified Service |
|---|---|---|
| 22/TCP | Open | SSH |
| 80/TCP | Open | HTTP |

Only record services actually observed.

### Expected Result

You have a basic list of open ports and their commonly associated services.

---

## 7. Exercise 2 — Understand Version Detection

### Objective

Learn how service version detection works.

Nmap provides version detection through the `-sV` option.

### Step 1 — Run a Version Detection Scan

Against your single authorized laboratory target:

```bash
nmap -sV --top-ports 100 <TARGET_LAB_IP>
```

### Step 2 — Review the Results

Example:

```text
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 9.2p1 Debian 2
80/tcp open  http    Apache httpd 2.4.57
```

### Step 3 — Interpret the Output

| Field | Meaning |
|---|---|
| PORT | Network port |
| STATE | Observed port state |
| SERVICE | Identified service |
| VERSION | Detected implementation/version |

### Step 4 — Record the Information

```text
Target IP:
Open Ports:
Detected Services:
Detected Versions:
Unidentified Services:
```

### Important

Version detection is based on network responses and protocol probes. Results may be incomplete or inaccurate.

### Expected Result

You can distinguish basic port discovery from service version detection.

---

## 8. Exercise 3 — Search for Metasploit Enumeration Modules

### Objective

Find auxiliary modules designed to identify service information.

### Step 1 — Start Msfconsole

```bash
msfconsole
```

### Step 2 — Search for HTTP Version Modules

```text
search type:auxiliary http_version
```

### Step 3 — Search for SSH Version Modules

```text
search type:auxiliary ssh_version
```

### Step 4 — Inspect the HTTP Version Module

```text
info auxiliary/scanner/http/http_version
```

### Step 5 — Inspect the SSH Version Module

```text
info auxiliary/scanner/ssh/ssh_version
```

### Step 6 — Review the Module Information

For each module, identify:

- Module name.
- Module category.
- Description.
- Required options.
- Default port.
- Supported protocol.
- References.

### Expected Result

You can locate and inspect service enumeration modules in Metasploit.

---

## 9. Exercise 4 — HTTP Version Enumeration

### Objective

Identify HTTP server information using a Metasploit auxiliary module.

Module:

```text
auxiliary/scanner/http/http_version
```

### Step 1 — Select the Module

```text
use auxiliary/scanner/http/http_version
```

### Step 2 — Inspect Options

```text
show options
```

Review the important options:

| Option | Description |
|---|---|
| RHOSTS | Authorized target address |
| RPORT | HTTP service port |
| SSL | Whether SSL/TLS should be used |
| THREADS | Number of concurrent workers |
| VHOST | Optional HTTP virtual host |

The available options and defaults may vary between Framework versions.

### Step 3 — Configure the Target

For an illustrative target:

```text
set RHOSTS 192.168.56.101
set RPORT 80
```

Use your own authorized target address.

### Step 4 — Verify Configuration

```text
show options
```

Confirm that:

- RHOSTS contains only the intended target.
- RPORT matches the HTTP service.
- SSL is configured appropriately.
- The target is within the authorized scope.

### Step 5 — Execute the Module

```text
run
```

### Example Result

```text
[+] 192.168.56.101:80 Apache/2.4.57
[*] Auxiliary module execution completed
```

This output is illustrative.

### Step 6 — Record the Result

```text
Target:
Port:
HTTP Server:
Advertised Version:
Additional Information:
```

### Expected Result

You can identify HTTP server information using a Metasploit auxiliary scanner.

---

## 10. Exercise 5 — SSH Version Enumeration

### Objective

Collect SSH server identification information.

Module:

```text
auxiliary/scanner/ssh/ssh_version
```

### Step 1 — Select the Module

```text
use auxiliary/scanner/ssh/ssh_version
```

### Step 2 — Inspect Module Options

```text
show options
```

Review:

- RHOSTS.
- RPORT.
- THREADS.
- VERBOSE, if available.

### Step 3 — Configure the Target

For an illustrative target:

```text
set RHOSTS 192.168.56.101
set RPORT 22
```

Use the actual SSH service port identified during your laboratory scan.

### Step 4 — Verify Configuration

```text
show options
```

### Step 5 — Execute the Scanner

```text
run
```

### Example Result

```text
[*] 192.168.56.101 - SSH server version:
SSH-2.0-OpenSSH_9.2p1 Debian-2
[*] Auxiliary module execution completed
```

The actual output depends on the target.

### Step 6 — Record the Information

```text
Target:
SSH Port:
SSH Protocol:
Advertised Server:
Advertised Version:
```

### Important

This exercise is limited to service identification. Do not attempt authentication, password guessing, or credential testing.

### Expected Result

You can identify SSH server banner information using Metasploit.

---

## 11. Exercise 6 — Compare Metasploit and Nmap Results

### Objective

Compare the results collected by two different tools.

### Step 1 — Review Nmap Results

Use the results from Exercise 2.

### Step 2 — Review Metasploit Results

Use the HTTP and SSH enumeration results from Exercises 4 and 5.

### Step 3 — Build a Comparison Table

| Target | Port | Nmap Result | Metasploit Result |
|---|---|---|---|
| Target VM | 22 | | |
| Target VM | 80 | | |

### Step 4 — Investigate Differences

Ask yourself:

- Did both tools identify the same service?
- Did both tools report the same version?
- Did one tool provide additional information?
- Was any service information unavailable?
- Could a proxy or virtual host affect the result?
- Could the service hide or modify its banner?

### Interpretation

Different tools may use different protocol probes and identification methods.

A difference does not automatically mean one tool is incorrect.

Record the observation and verify it against the service's actual configuration when possible.

### Expected Result

You can compare service enumeration results and identify discrepancies.

---

## 12. Exercise 7 — Build a Service Inventory

### Objective

Create a structured inventory of the services exposed by your laboratory target.

### Service Inventory Template

| IP Address | Port | Protocol | Service | Version | Evidence |
|---|---:|---|---|---|---|
| | | | | | |
| | | | | | |
| | | | | | |

### Evidence Examples

- Nmap service detection output.
- Metasploit HTTP version output.
- Metasploit SSH version output.
- Manually observed service banner.
- Authorized system configuration records.

### Inventory Quality Rules

1. Do not guess missing versions.
2. Separate observed information from assumptions.
3. Record the tool used to collect each result.
4. Record the scan date.
5. Identify services that could not be classified.
6. Validate important findings independently.

### Expected Result

You have a documented service inventory for your laboratory target.

---

## 13. Exercise 8 — Analyze Enumeration Findings

### Objective

Interpret service information from a defensive perspective.

Consider the following fictional inventory:

| Port | Service | Advertised Version |
|---|---|---|
| 22 | SSH | OpenSSH 9.2 |
| 80 | HTTP | Apache 2.4.57 |
| 3306 | MySQL | MySQL 8.0 |

### Questions

1. Which services are exposed?
2. Which services require additional configuration review?
3. Are all exposed services necessary?
4. Is the advertised version sufficient to confirm patch status?
5. Should database services be reachable from every network segment?
6. What evidence would you collect to verify the installed software version?
7. Which services should be included in the asset inventory?

### Defensive Interpretation

A service inventory helps administrators:

- Identify unnecessary network exposure.
- Review firewall policies.
- Validate approved software versions.
- Identify unsupported applications.
- Prioritize patch management.
- Improve network segmentation.

A version string alone is not a vulnerability finding.

---

## 14. Common Mistakes

| Mistake | Explanation | Recommended Action |
|---|---|---|
| Assuming every port identifies a service | Ports can host non-standard applications | Validate the protocol |
| Treating banner information as definitive | Banners may be hidden or modified | Cross-check with system inventory |
| Ignoring non-standard ports | Services can use custom ports | Review observed open ports |
| Scanning outside scope | Creates unauthorized network activity | Verify the target before execution |
| Confusing service detection with vulnerability scanning | They have different objectives | Document each activity separately |
| Ignoring TLS | HTTPS services may require SSL/TLS configuration | Inspect the relevant module options |
| Recording guessed versions | Produces unreliable inventory data | Mark unknown versions as unknown |

---

## 15. Practical Assessment

### Scenario

You are conducting an authorized assessment of one isolated laboratory target.

Host discovery is complete.

Your objective is to identify the services exposed by that target and produce a service inventory.

### Tasks

**Task 1 — Identify Open Ports**

```bash
nmap -sT --top-ports 100 --reason <TARGET_LAB_IP>
```

**Task 2 — Identify Service Versions**

```bash
nmap -sV --top-ports 100 <TARGET_LAB_IP>
```

**Task 3 — Inspect the HTTP Module**

```text
use auxiliary/scanner/http/http_version
show options
info
```

**Task 4 — Enumerate HTTP Information**

Configure the authorized target and execute the module.

**Task 5 — Inspect the SSH Module**

```text
use auxiliary/scanner/ssh/ssh_version
show options
info
```

**Task 6 — Enumerate SSH Information**

Configure the authorized target and execute the module.

**Task 7 — Compare Results**

Compare Nmap and Metasploit findings.

**Task 8 — Prepare Your Inventory**

Document the discovered services, versions, and evidence.

### Submission Table

| IP | Port | Protocol | Service | Version | Tool |
|---|---:|---|---|---|---|
| | | | | | |
| | | | | | |
| | | | | | |

---

## 16. Knowledge Check

### Questions

**1. What is service enumeration?**

A. Identifying running network services and collecting information about them  
B. Installing services  
C. Deleting network ports  
D. Changing user passwords  

**2. What does a service banner commonly provide?**

A. Network routing tables  
B. Service identification information  
C. User passwords  
D. Disk encryption keys  

**3. Which Metasploit module is used for HTTP version identification?**

A. `auxiliary/scanner/http/http_version`  
B. `auxiliary/scanner/discovery/arp_sweep`  
C. `exploit/multi/handler`  
D. `post/multi/gather/env`  

**4. Which Metasploit module is used for SSH version identification?**

A. `auxiliary/scanner/ssh/ssh_version`  
B. `auxiliary/scanner/http/title`  
C. `auxiliary/scanner/ftp/ftp_login`  
D. `exploit/multi/handler`  

**5. What does Nmap's `-sV` option perform?**

A. Service/version detection  
B. Operating system installation  
C. DNS configuration  
D. Packet encryption  

**6. Does an advertised software version prove that a vulnerability exists?**

A. Yes  
B. No  

**7. Can services operate on non-standard ports?**

A. Yes  
B. No  

**8. What is the purpose of a service inventory?**

A. Document exposed services and observed information  
B. Automatically exploit every service  
C. Remove all network applications  
D. Replace firewall policies  

**9. Why should enumeration results be independently verified?**

A. Different tools may report different information  
B. All tools always produce identical results  
C. Banners are always accurate  
D. Verification is unnecessary  

**10. What is the correct target scope for this laboratory?**

A. Any publicly reachable IP  
B. The isolated, explicitly authorized laboratory target  
C. An unrelated university network  
D. Every device on the local internet connection  

### Answer Key

| Question | Answer |
|---|---|
| 1 | A |
| 2 | B |
| 3 | A |
| 4 | A |
| 5 | A |
| 6 | B |
| 7 | A |
| 8 | A |
| 9 | A |
| 10 | B |

---

## 17. Lab Completion Criteria

This laboratory is complete when:

- Open ports have been identified.
- Service detection has been performed.
- Service banners have been explained.
- HTTP version enumeration has been completed.
- SSH version enumeration has been completed.
- Metasploit module options have been inspected.
- Nmap and Metasploit results have been compared.
- Service information has been documented.
- Unknown versions have not been guessed.
- A service inventory has been created.

### Deliverable

Create a file named:

`service-enumeration-record.md`

Suggested contents:

```markdown
# Service Enumeration — Lab Record

## Environment
Attack Machine:
Target Machine:
Metasploit Version:
Nmap Version:

## Target Information
Target IP:
Authorized Scope:

## Port Discovery
Command:
Open Ports:

## Nmap Version Detection
Command:
Detected Services:

## HTTP Enumeration
Module:
Target:
Port:
Advertised Server:
Version:

## SSH Enumeration
Module:
Target:
Port:
Advertised Server:
Version:

## Service Inventory

| IP | Port | Protocol | Service | Version | Evidence |
|---|---|---|---|---|---|
| | | | | | |

## Tool Comparison
Nmap Findings:
Metasploit Findings:
Differences:

## Observations
Unknown Services:
Potentially Unnecessary Services:
Additional Validation Required:

## Safety
Authorized Scope Verified: Yes / No
External Systems Scanned: No

## Notes
Problems:
Solutions:
Additional Observations:
```

---

## 18. Official References

- [Rapid7 — Running Modules](https://docs.metasploit.com/docs/using-metasploit/basics/using-metasploit.html)
- [Rapid7 — HTTP Version Scanner Module](https://github.com/rapid7/metasploit-framework/blob/master/documentation/modules/auxiliary/scanner/http/http_version.md)
- [Rapid7 — SSH Version Scanner Module](https://github.com/rapid7/metasploit-framework/blob/master/documentation/modules/auxiliary/scanner/ssh/ssh_version.md)
- [Rapid7 — Module Documentation](https://docs.metasploit.com/docs/using-metasploit/basics/module-documentation.html)
- [Nmap — Service and Version Detection](https://nmap.org/book/man-version-detection.html)
- [Nmap — Port Scanning Techniques](https://nmap.org/book/man-port-scanning-techniques.html)

---

## Related Labs

- [06 — Host Discovery](06_Host_Discovery.md)
- [08 — Port Scanning with Auxiliary](08_Port_Scanning_with_Auxiliary.md)
- [09 — Network Information Gathering](09_Network_Information_Gathering.md)
- [10 — HTTP Enumeration](../Part_03_Auxiliary_Modules/10_HTTP_Enumeration.md)
- [11 — SMB Enumeration](../Part_03_Auxiliary_Modules/11_SMB_Enumeration.md)

## Related References

- [01 — Msfconsole Commands](../../04_Reference/01_Msfconsole_Commands.md)
- [02 — Module Categories](../../04_Reference/02_Module_Categories.md)
- [03 — Auxiliary Modules](../../04_Reference/03_Auxiliary_Modules.md)
- [13 — Common Ports and Services](../../04_Reference/13_Common_Ports_and_Services.md)
- [14 — Common Troubleshooting](../../04_Reference/14_Common_Troubleshooting.md)
- [15 — Metasploit Workflow](../../04_Reference/15_Metasploit_Workflow.md)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
