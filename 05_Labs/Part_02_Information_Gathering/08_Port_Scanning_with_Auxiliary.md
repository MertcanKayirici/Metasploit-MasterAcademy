
# Lab 08 — Port Scanning with Auxiliary

## 1. Overview

Port scanning is the process of checking network ports to determine their accessibility and identify potential services exposed by a target system.

A port scan helps answer questions such as:

- Which TCP ports are open?
- Which ports are closed?
- Which ports cannot be reached?
- Which services may be exposed?
- Does the observed network exposure match the expected configuration?

Metasploit includes auxiliary scanner modules that can perform TCP and UDP-related network assessments.

In this laboratory, you will inspect Metasploit port scanning modules and perform a limited TCP port scan against an explicitly authorized laboratory target.

**Lab Type:** Information Gathering  
**Difficulty:** Beginner–Intermediate  
**Estimated Time:** 45–60 minutes  
**Platform:** Kali Linux / Metasploit Framework

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

- Explain the purpose of port scanning.
- Understand TCP port states.
- Distinguish TCP and UDP scanning.
- Explain TCP connection behavior.
- Search for Metasploit port scanning modules.
- Inspect the TCP Port Scanner auxiliary module.
- Configure a limited target and port range.
- Perform controlled port scanning.
- Compare Metasploit and Nmap results.
- Document exposed ports.

---

## 3. Prerequisites

| Requirement | Description |
|---|---|
| Attack machine | Kali Linux VM |
| Metasploit Framework | Installed |
| Authorized target | Isolated laboratory VM |
| Host discovery | Lab 06 completed |
| Service enumeration | Lab 07 completed |

You should know the IP address of your authorized laboratory target.

---

## 4. Understanding Network Ports

A port is a logical communication endpoint used by network applications.

TCP and UDP use port numbers to distinguish communication endpoints.

Port numbers range from:

```text
0–65535
```

### 4.1 Port Number Categories

| Range | Category |
|---|---|
| 0–1023 | Well-known ports |
| 1024–49151 | Registered ports |
| 49152–65535 | Dynamic/private ports |

### 4.2 Common TCP Ports

| Port | Service | Description |
|---:|---|---|
| 21 | FTP | File Transfer Protocol |
| 22 | SSH | Secure Shell |
| 23 | Telnet | Remote terminal protocol |
| 25 | SMTP | Email transfer |
| 53 | DNS | Domain Name System |
| 80 | HTTP | Web traffic |
| 110 | POP3 | Email retrieval |
| 139 | NetBIOS | Legacy network services |
| 143 | IMAP | Email retrieval |
| 443 | HTTPS | Encrypted web traffic |
| 445 | SMB | Windows file sharing |
| 3306 | MySQL | Database service |
| 3389 | RDP | Remote Desktop Protocol |
| 5432 | PostgreSQL | Database service |
| 8080 | HTTP Alternate | Common alternative web port |

These are common service associations. Actual applications may use different ports.

---

## 5. Understanding TCP Port States

A port scan attempts to determine the state of a network port.

### 5.1 Open

A port is open when an application is accepting connections or responding in a way that indicates an available service.

Example:

```text
22/tcp open ssh
```

### 5.2 Closed

A closed port is reachable, but no application is accepting connections on that port.

Example:

```text
23/tcp closed telnet
```

### 5.3 Filtered

A filtered port cannot be reliably classified because network filtering prevents the scanner from determining whether it is open or closed.

Possible causes:

- Firewall rules.
- Network access control.
- Packet filtering.
- Routing restrictions.

### 5.4 State Comparison

| State | Meaning |
|---|---|
| Open | A service appears to accept connections |
| Closed | The port is reachable but no service is listening |
| Filtered | Filtering prevents reliable classification |
| Open\|Filtered | Available scanning evidence cannot distinguish the two |
| Closed\|Filtered | Available scanning evidence cannot distinguish the two |

Not every scanning technique or tool reports all states.

---

## 6. Understanding TCP Connections

TCP uses a connection establishment process commonly called the three-way handshake.

```text
Client                         Server
  |                               |
  | -------- SYN ---------------> |
  |                               |
  | <------ SYN-ACK ------------- |
  |                               |
  | -------- ACK ---------------> |
  |                               |
  |       Connection Ready        |
```

### Main Flags

| Flag | Meaning |
|---|---|
| SYN | Initiates a connection |
| ACK | Acknowledges received data |
| FIN | Initiates an orderly connection termination |
| RST | Resets a connection |
| PSH | Requests immediate delivery to the application |
| URG | Indicates urgent data |

### Why This Matters

A TCP connect scan attempts to establish a complete TCP connection.

The response helps identify whether a service is accepting connections.

The exact interpretation depends on the network path and filtering behavior.

---

## 7. TCP vs. UDP Scanning

### TCP Scanning

TCP is connection-oriented.

A TCP scanner can attempt to establish connections and observe the results.

Common TCP services include:

- SSH.
- HTTP.
- HTTPS.
- SMB.
- Database services.

### UDP Scanning

UDP is connectionless.

A UDP service does not establish a TCP-style connection.

UDP scanning can be more difficult to interpret because:

- Services may not respond to every request.
- Firewalls may filter UDP traffic.
- ICMP error messages may provide indirect information.
- Silence does not prove that a port is closed.

### Comparison

| Property | TCP | UDP |
|---|---|---|
| Connection-oriented | Yes | No |
| Three-way handshake | Yes | No |
| Connection establishment | Required | Not required |
| Response behavior | Often easier to interpret | Often ambiguous |
| Common examples | SSH, HTTP, SMB | DNS, DHCP, NTP |

---

## 8. Exercise 1 — Review Existing Port Information

### Objective

Review the port information collected during Lab 07.

### Step 1 — Review Your Previous Results

Locate your service enumeration record.

Review:

- Target IP.
- Open ports.
- Identified services.
- Advertised versions.

### Step 2 — Prepare a Port Inventory

| Port | Protocol | Previous State | Service |
|---:|---|---|---|
| 22 | TCP | | |
| 80 | TCP | | |
| 443 | TCP | | |
| 3306 | TCP | | |

Only populate the table with observed results.

### Step 3 — Identify Unknown Ports

Record ports that were not previously examined.

### Expected Result

You have a baseline port inventory for the target.

---

## 9. Exercise 2 — Search for Metasploit Port Scanning Modules

### Objective

Locate auxiliary modules that perform port scanning.

### Step 1 — Start Msfconsole

```bash
msfconsole
```

### Step 2 — Search for TCP Port Scanning Modules

```text
search type:auxiliary portscan
```

### Step 3 — Search for the TCP Scanner

```text
search auxiliary/scanner/portscan/tcp
```

### Step 4 — Review Available Results

Look for:

```text
auxiliary/scanner/portscan/tcp
```

### Step 5 — Inspect the Module

```text
info auxiliary/scanner/portscan/tcp
```

Review:

- Module description.
- Module category.
- Required options.
- Default settings.
- Supported protocol.
- References.

### Expected Result

You can locate and inspect a Metasploit TCP port scanning module.

---

## 10. Exercise 3 — Understand the TCP Port Scanner

### Objective

Understand the purpose and configuration of the TCP Port Scanner module.

Module:

```text
auxiliary/scanner/portscan/tcp
```

### General Characteristics

| Property | Description |
|---|---|
| Module Type | Auxiliary |
| Category | Scanner |
| Protocol | TCP |
| Main Purpose | Identify accessible TCP ports |
| Target Configuration | RHOSTS |
| Port Configuration | PORTS |

### Important Options

The module may expose options such as:

| Option | Description |
|---|---|
| RHOSTS | Target host or range |
| PORTS | TCP ports to examine |
| THREADS | Number of concurrent workers |
| CONCURRENCY | Connection concurrency setting |
| TIMEOUT | Connection timeout |
| INTERFACE | Network interface, if supported |

The exact options and defaults depend on the installed Framework version.

Always use `show options` and `info` to verify the current module configuration.

### Expected Result

You understand the module's purpose and configuration options.

---

## 11. Exercise 4 — Inspect Module Configuration

### Objective

Inspect the TCP Port Scanner without executing it.

### Step 1 — Select the Module

```text
use auxiliary/scanner/portscan/tcp
```

### Step 2 — Display Options

```text
show options
```

### Step 3 — Display Advanced Options

```text
show advanced
```

### Step 4 — Review the Configuration

Pay particular attention to:

- RHOSTS.
- PORTS.
- THREADS.
- CONCURRENCY.
- TIMEOUT.

### Step 5 — Inspect the Module Documentation

```text
info
```

If supported by your Framework version:

```text
info -d
```

### Expected Result

You can inspect the scanner configuration before running it.

---

## 12. Exercise 5 — Configure a Controlled TCP Port Scan

### Objective

Configure a limited TCP port scan against one authorized laboratory target.

**Scope restriction:** Use one target IP address assigned to your isolated laboratory. Do not use public networks, unrelated machines, or broad address ranges.

### Step 1 — Select the Module

```text
use auxiliary/scanner/portscan/tcp
```

### Step 2 — Set the Target

Example:

```text
set RHOSTS 192.168.56.101
```

Replace the example with your actual laboratory target.

### Step 3 — Select a Small Port List

```text
set PORTS 22,80,443,8080
```

These are example ports. Adjust the list to match the services you are authorized to assess.

### Step 4 — Set Conservative Concurrency

If the option is available:

```text
set THREADS 1
```

If the module exposes a separate concurrency setting, inspect its documentation before changing it.

### Step 5 — Review Configuration

```text
show options
```

Verify:

- RHOSTS contains exactly one authorized target.
- PORTS contains only the intended ports.
- Concurrency is conservative.
- Timeout settings are appropriate.

### Expected Result

The scanner is configured for a small, controlled assessment.

---

## 13. Exercise 6 — Execute the TCP Port Scan

### Objective

Identify accessible TCP ports on your laboratory target.

### Step 1 — Confirm Authorization

Before execution, verify:

```text
Target IP:
Target Owner:
Authorized Network:
Selected Ports:
```

### Step 2 — Execute the Scanner

```text
run
```

### Step 3 — Review the Output

Illustrative output:

```text
[*] 192.168.56.101:22 - TCP OPEN
[*] 192.168.56.101:80 - TCP OPEN
[*] 192.168.56.101:443 - TCP CLOSED
[*] Auxiliary module execution completed
```

Actual output depends on the target and network conditions.

### Step 4 — Record the Results

| Target | Port | Observed State |
|---|---:|---|
| 192.168.56.101 | 22 | Open |
| 192.168.56.101 | 80 | Open |
| 192.168.56.101 | 443 | Closed |

Do not copy illustrative results into your actual report.

### Step 5 — Exit the Module Context

```text
back
```

### Expected Result

You have a list of observed TCP port states for your target.

---

## 14. Exercise 7 — Verify Results with Nmap

### Objective

Compare Metasploit results with an independent port scanning tool.

### Step 1 — Run a Limited Nmap Scan

Use the same authorized target and ports:

```bash
nmap -sT -p 22,80,443,8080 <TARGET_LAB_IP>
```

### Step 2 — Review the Results

Illustrative output:

```text
PORT     STATE  SERVICE
22/tcp   open   ssh
80/tcp   open   http
443/tcp  closed https
8080/tcp closed http-proxy
```

### Step 3 — Compare Results

| Port | Metasploit | Nmap | Match |
|---:|---|---|---|
| 22 | | | |
| 80 | | | |
| 443 | | | |
| 8080 | | | |

### Step 4 — Investigate Differences

Consider:

- Did both tools observe the same port state?
- Was a firewall involved?
- Did a connection timeout occur?
- Was the service temporarily unavailable?
- Were both tools using the same target and port list?

### Important

Different scanning techniques may produce different results.

A discrepancy should be investigated rather than automatically attributed to a tool error.

### Expected Result

You can independently verify and compare port scanning results.

---

## 15. Exercise 8 — Understand UDP Port Scanning

### Objective

Understand the differences between TCP and UDP port scanning.

UDP scanning is not identical to TCP scanning.

A UDP service may respond with application data, while a closed UDP port may cause an ICMP error response.

A filtered UDP port may produce no response.

### Common UDP Services

| Port | Service |
|---:|---|
| 53 | DNS |
| 67 | DHCP Server |
| 68 | DHCP Client |
| 69 | TFTP |
| 123 | NTP |
| 161 | SNMP |

### Inspect Metasploit UDP Scanner Modules

```text
search type:auxiliary udp scanner
```

Review the available modules and inspect their documentation.

Do not assume that a TCP scanner supports UDP.

### Optional Controlled Verification

If your isolated target intentionally provides a UDP service, you can verify one explicitly authorized port using Nmap:

```bash
nmap -sU -p 53 <TARGET_LAB_IP>
```

Only use this example if UDP port 53 is an intended laboratory service.

### UDP State Interpretation

| State | Meaning |
|---|---|
| Open | Application response indicates an open service |
| Closed | A response indicates that the port is closed |
| Open\|Filtered | Available evidence cannot distinguish an open port from a filtered one |
| Filtered | Filtering prevents reliable classification |

### Expected Result

You understand why UDP scanning requires different interpretation.

---

## 16. Exercise 9 — Analyze Port Exposure

### Objective

Interpret port scanning results from a defensive perspective.

Consider this fictional result:

| Port | State | Service |
|---:|---|---|
| 22 | Open | SSH |
| 80 | Open | HTTP |
| 443 | Open | HTTPS |
| 3306 | Open | MySQL |

### Questions

1. Which services are accessible?
2. Which services should be publicly reachable, if any?
3. Should a database service be exposed to every network segment?
4. Does an open port automatically indicate a vulnerability?
5. What firewall rules could reduce unnecessary exposure?
6. Which services require additional configuration review?
7. How would you verify whether each service is required?

### Defensive Recommendations

- Maintain an approved service inventory.
- Restrict access to administrative services.
- Avoid unnecessary database exposure.
- Apply network segmentation.
- Review firewall rules.
- Remove unused services.
- Monitor unexpected changes in exposed ports.
- Validate findings against the system owner's requirements.

An open port is an observation, not automatically a security vulnerability.

---

## 17. Common Mistakes

| Mistake | Explanation | Recommended Action |
|---|---|---|
| Scanning an unauthorized network | Target is outside the approved scope | Verify authorization first |
| Selecting too many ports | Makes the exercise unnecessarily broad | Start with a limited port list |
| Using excessive concurrency | May increase network and system load | Use conservative settings |
| Confusing TCP and UDP | They have different connection behavior | Select the correct protocol |
| Treating filtered as closed | Filtering prevents a definitive conclusion | Record the observed state accurately |
| Assuming an open port is vulnerable | Port accessibility does not prove a vulnerability | Perform separate validation |
| Ignoring service identification | Port states alone do not identify all applications | Continue with service enumeration |
| Comparing different target scopes | Results are not directly comparable | Use the same target and port list |

---

## 18. Practical Assessment

### Scenario

You are conducting an authorized assessment of one isolated laboratory server.

Your goal is to identify accessible TCP ports and produce a port inventory.

### Tasks

**Task 1 — Review the Target**

Use your host discovery and service enumeration records.

**Task 2 — Search for the Metasploit Module**

```text
search type:auxiliary portscan
```

**Task 3 — Inspect the TCP Scanner**

```text
info auxiliary/scanner/portscan/tcp
```

**Task 4 — Configure a Limited Scan**

```text
use auxiliary/scanner/portscan/tcp
set RHOSTS <TARGET_LAB_IP>
set PORTS 22,80,443,8080
show options
```

**Task 5 — Execute the Scan**

```text
run
```

**Task 6 — Verify with Nmap**

```bash
nmap -sT -p 22,80,443,8080 <TARGET_LAB_IP>
```

**Task 7 — Compare Results**

Document differences between Metasploit and Nmap.

**Task 8 — Create a Port Inventory**

Record each port, protocol, state, and evidence.

### Submission Table

| IP Address | Port | Protocol | State | Service | Evidence |
|---|---:|---|---|---|---|
| | | | | | |
| | | | | | |
| | | | | | |

---

## 19. Knowledge Check

### Questions

**1. What is port scanning primarily used for?**

A. Identifying accessible network ports  
B. Installing network services  
C. Changing user permissions  
D. Encrypting files  

**2. Which protocol uses a three-way handshake?**

A. UDP  
B. TCP  
C. ARP  
D. DNS  

**3. What does an open TCP port generally indicate?**

A. A service appears to accept connections  
B. The system is offline  
C. The port is filtered  
D. The network interface is disabled  

**4. What does a filtered port indicate?**

A. A service is definitely running  
B. A service is definitely stopped  
C. Filtering prevents reliable classification  
D. The port is always vulnerable  

**5. Which Metasploit module is used in this laboratory?**

A. `auxiliary/scanner/portscan/tcp`  
B. `auxiliary/scanner/discovery/arp_sweep`  
C. `auxiliary/scanner/http/http_version`  
D. `exploit/multi/handler`  

**6. Which Metasploit option identifies the target?**

A. RPORT  
B. RHOSTS  
C. LPORT  
D. SSL  

**7. Which option identifies the ports to examine in the TCP scanner?**

A. PORTS  
B. TARGETURI  
C. VHOST  
D. SSL  

**8. Why can UDP scanning be difficult to interpret?**

A. UDP always requires a handshake  
B. UDP services may not respond to every request  
C. UDP cannot use ports  
D. UDP is identical to TCP  

**9. Does an open port automatically indicate a vulnerability?**

A. Yes  
B. No  

**10. What should be done before running a port scan?**

A. Verify the authorized target and scope  
B. Scan every reachable system  
C. Disable all firewalls  
D. Ignore the target owner  

### Answer Key

| Question | Answer |
|---|---|
| 1 | A |
| 2 | B |
| 3 | A |
| 4 | C |
| 5 | A |
| 6 | B |
| 7 | A |
| 8 | B |
| 9 | B |
| 10 | A |

---

## 20. Lab Completion Criteria

This laboratory is complete when:

- TCP and UDP differences are understood.
- TCP port states can be interpreted.
- Metasploit port scanning modules have been located.
- The TCP Port Scanner has been inspected.
- Module options have been reviewed.
- A limited scan has been configured.
- Scanning has been performed against an authorized target.
- Results have been compared with Nmap.
- Port exposure has been analyzed.
- A port inventory has been created.

### Deliverable

Create a file named:

`port-scanning-record.md`

Suggested contents:

```markdown
# Port Scanning — Lab Record

## Environment
Attack Machine:
Target Machine:
Metasploit Version:
Nmap Version:

## Authorized Scope
Target IP:
Network:
Authorized Port Range:
Authorization Verified: Yes / No

## Metasploit
Module:
Configured RHOSTS:
Configured PORTS:
THREADS:
Other Relevant Options:

## Metasploit Results

| Port | Protocol | State |
|---|---|---|
| | | |
| | | |

## Nmap Verification
Command:
Results:

## Comparison

| Port | Metasploit | Nmap | Match |
|---|---|---|---|
| | | | |
| | | | |

## Port Inventory

| Port | Protocol | State | Service | Evidence |
|---|---|---|---|---|
| | | | | |

## Observations
Unexpected Ports:
Filtered Ports:
Differences:
Potentially Unnecessary Exposure:

## Defensive Recommendations
Firewall Review:
Service Review:
Network Segmentation:
Additional Validation:

## Safety
External Systems Scanned: No
Unauthorized Targets Scanned: No

## Notes
Problems:
Solutions:
Additional Observations:
```

---

## 21. Official References

- [Rapid7 — Running Metasploit Modules](https://docs.metasploit.com/docs/using-metasploit/basics/using-metasploit.html)
- [Rapid7 — Module Documentation](https://docs.metasploit.com/docs/using-metasploit/basics/module-documentation.html)
- [Rapid7 — Auxiliary Scanner API](https://docs.metasploit.com/api/Msf/Auxiliary/Scanner.html)
- [Rapid7 — Metasploit Modules](https://docs.metasploit.com/docs/modules.html)
- [Nmap — Port Scanning Techniques](https://nmap.org/book/man-port-scanning-techniques.html)
- [Nmap — UDP Scan](https://nmap.org/book/scan-methods-udp-scan.html)
- [RFC 793 — Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793)
- [RFC 768 — User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768)

---

## Related Labs

- [06 — Host Discovery](06_Host_Discovery.md)
- [07 — Service Enumeration](07_Service_Enumeration.md)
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
