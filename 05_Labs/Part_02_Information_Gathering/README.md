
# Part 02 — Information Gathering

## Overview

Information Gathering is the process of collecting, analyzing, and documenting information about systems and network infrastructure within an authorized assessment scope.

Before performing vulnerability assessment or controlled exploitation, security professionals need to understand the target environment.

This part focuses on identifying active hosts, discovering exposed services, examining network ports, and collecting network configuration information using Metasploit Framework and supporting tools.

All practical exercises must be performed inside an isolated laboratory environment or against explicitly authorized systems.

**Part:** 02  
**Category:** Information Gathering  
**Difficulty:** Beginner–Intermediate  
**Labs:** 4  
**Primary Tool:** Metasploit Framework

---

## Learning Objectives

By completing this part, you will be able to:

- Identify active hosts within an authorized network.
- Understand ARP and ICMP discovery.
- Inspect network interfaces and addressing.
- Identify open, closed, and filtered ports.
- Understand TCP and UDP scanning.
- Identify exposed network services.
- Collect service banner and version information.
- Use Metasploit auxiliary scanner modules.
- Understand basic DNS resolution.
- Inspect routing and network configuration.
- Compare results from different information-gathering tools.
- Build host, port, and service inventories.
- Document assessment findings.

---

## Part Structure

| Lab | Title | Main Focus |
|---|---|---|
| 06 | Host Discovery | Identify active network devices |
| 07 | Service Enumeration | Identify services and versions |
| 08 | Port Scanning with Auxiliary | Discover accessible TCP ports |
| 09 | Network Information Gathering | Collect and correlate network information |

---

## Lab 06 — Host Discovery

**File:** `06_Host_Discovery.md`

### Topics

- Host discovery fundamentals.
- ICMP discovery.
- ARP discovery.
- Passive discovery.
- Network interfaces and addressing.
- ARP table inspection.
- Metasploit ARP Sweep.
- Nmap host discovery.
- False negatives and discovery limitations.

### Practical Skills

- Identify the laboratory subnet.
- Verify target connectivity.
- Inspect local neighbor information.
- Search for discovery modules.
- Configure and execute a controlled ARP discovery exercise.
- Compare discovery results.

### Expected Deliverable

`host-discovery-record.md`

---

## Lab 07 — Service Enumeration

**File:** `07_Service_Enumeration.md`

### Topics

- Service enumeration fundamentals.
- Common network services.
- TCP ports and service identification.
- Service banners.
- HTTP server identification.
- SSH server identification.
- Version detection.
- Metasploit HTTP version scanner.
- Metasploit SSH version scanner.
- Nmap service detection.

### Practical Skills

- Identify open services.
- Collect HTTP server information.
- Identify SSH server banners.
- Compare service version information.
- Build a service inventory.

### Expected Deliverable

`service-enumeration-record.md`

---

## Lab 08 — Port Scanning with Auxiliary

**File:** `08_Port_Scanning_with_Auxiliary.md`

### Topics

- Port scanning fundamentals.
- TCP port states.
- TCP three-way handshake.
- TCP and UDP differences.
- Metasploit TCP Port Scanner.
- Scanner configuration.
- Port exposure analysis.
- Nmap verification.

### Practical Skills

- Search for port scanning modules.
- Inspect scanner options.
- Configure an authorized target.
- Select a limited port list.
- Perform a controlled TCP scan.
- Compare Metasploit and Nmap results.
- Document port exposure.

### Expected Deliverable

`port-scanning-record.md`

---

## Lab 09 — Network Information Gathering

**File:** `09_Network_Information_Gathering.md`

### Topics

- Network interfaces.
- IPv4 addressing and subnet prefixes.
- Routing tables.
- Default gateways.
- DNS configuration.
- DNS record types.
- Metasploit DNS configuration.
- Local network information.
- Metasploit database commands.
- Network segmentation.
- Network topology documentation.

### Practical Skills

- Inspect network interfaces.
- Identify network prefixes.
- Review routing decisions.
- Examine DNS resolution.
- Inspect local network information.
- Review Metasploit host and service records.
- Correlate information from previous laboratories.
- Create a basic network diagram.

### Expected Deliverable

`network-information-record.md`

---

## Recommended Learning Sequence

Complete the laboratories in the following order:

```text
06 — Host Discovery
        |
        v
07 — Service Enumeration
        |
        v
08 — Port Scanning with Auxiliary
        |
        v
09 — Network Information Gathering
        |
        v
Part 02 Final Assessment
```

Each laboratory builds upon information collected in the previous one.

---

## Required Tools and Commands

### Linux Network Commands

| Command | Purpose |
|---|---|
| `ip addr` | Display network interfaces and addresses |
| `ip link` | Display interface information |
| `ip route` | Display routing information |
| `ip neigh` | Display neighbor information |
| `ip -s link` | Display interface statistics |
| `ss -tuln` | Display local listening sockets |
| `ping` | Test ICMP connectivity |
| `dig` | Perform DNS queries |
| `getent hosts` | Resolve hostnames |

### Metasploit Modules

| Module | Purpose |
|---|---|
| `auxiliary/scanner/discovery/arp_sweep` | Local ARP discovery |
| `auxiliary/scanner/http/http_version` | HTTP server identification |
| `auxiliary/scanner/ssh/ssh_version` | SSH server identification |
| `auxiliary/scanner/portscan/tcp` | TCP port scanning |

### Metasploit Commands

| Command | Purpose |
|---|---|
| `search` | Search for modules |
| `info` | Inspect module information |
| `use` | Select a module |
| `show options` | Display module options |
| `show advanced` | Display advanced options |
| `set` | Configure an option |
| `run` | Execute a selected module |
| `back` | Return to the previous context |
| `db_status` | Check database connectivity |
| `hosts` | Display recorded hosts |
| `services` | Display recorded services |
| `workspace` | Manage or display workspaces |
| `dns print` | Display Metasploit DNS configuration |

---

## Part Completion Checklist

### Lab 06 — Host Discovery

- [ ] Understand host discovery fundamentals.
- [ ] Identify the laboratory network.
- [ ] Test target connectivity.
- [ ] Inspect the neighbor table.
- [ ] Find the ARP Sweep module.
- [ ] Perform controlled ARP discovery.
- [ ] Compare results with Nmap.
- [ ] Create the host discovery record.

### Lab 07 — Service Enumeration

- [ ] Understand service enumeration.
- [ ] Identify open ports and services.
- [ ] Understand service banners.
- [ ] Inspect the HTTP version module.
- [ ] Inspect the SSH version module.
- [ ] Collect service information.
- [ ] Compare results with Nmap.
- [ ] Create the service inventory.

### Lab 08 — Port Scanning with Auxiliary

- [ ] Understand TCP port states.
- [ ] Understand TCP and UDP differences.
- [ ] Find the TCP Port Scanner module.
- [ ] Inspect scanner configuration.
- [ ] Configure a limited target and port list.
- [ ] Perform controlled TCP scanning.
- [ ] Compare results with Nmap.
- [ ] Create the port scanning record.

### Lab 09 — Network Information Gathering

- [ ] Identify network interfaces.
- [ ] Understand network addressing.
- [ ] Inspect routing information.
- [ ] Examine DNS configuration.
- [ ] Understand common DNS records.
- [ ] Inspect Metasploit DNS configuration.
- [ ] Review local network information.
- [ ] Inspect Metasploit database records.
- [ ] Correlate previous findings.
- [ ] Create a basic network diagram.
- [ ] Complete the network information record.

---

## Final Assessment

### Scenario

You are conducting an authorized information-gathering assessment against an isolated laboratory network.

The environment contains:

- One attack machine.
- One intentionally vulnerable target.
- An optional additional laboratory machine.
- A dedicated virtual network.

Your task is to create a basic network assessment report.

### Assessment Tasks

**Task 1 — Host Discovery**

Identify active devices within the authorized laboratory subnet.

**Task 2 — Port Discovery**

Identify accessible TCP ports on the target.

**Task 3 — Service Enumeration**

Collect available service names and banner information.

**Task 4 — Network Information**

Inspect interfaces, addressing, routes, and DNS configuration.

**Task 5 — Metasploit Database**

Review recorded hosts and services, where database support is available.

**Task 6 — Result Correlation**

Compare results from Metasploit, Nmap, and local network observations.

**Task 7 — Network Documentation**

Create a network diagram and a combined inventory.

---

## Final Report Template

Create:

`information-gathering-report.md`

Suggested structure:

```markdown
# Information Gathering — Final Report

## 1. Assessment Overview

Assessment Name:
Assessment Date:
Attack Machine:
Target Environment:
Metasploit Version:
Nmap Version:

## 2. Authorized Scope

Network Address:
Network Prefix:
Authorized Target IPs:
Excluded Systems:
Authorization Verified:

## 3. Host Discovery

Discovery Method:
Metasploit Module:
Discovered Hosts:

| IP Address | MAC Address | Device Role | Evidence |
|---|---|---|---|
| | | | |

## 4. Port Scanning

Scanning Method:
Target:
Ports Examined:

| Port | Protocol | State |
|---|---|---|
| | | |

## 5. Service Enumeration

| IP Address | Port | Service | Version | Evidence |
|---|---|---|---|---|
| | | | | |

## 6. Network Information

Attack Interface:
Attack IP:
Network Prefix:
Default Gateway:
DNS Resolver:
Relevant Routes:

## 7. Metasploit Database

Database Status:
Workspace:
Recorded Hosts:
Recorded Services:

## 8. Combined Network Inventory

| IP | MAC | Role | Ports | Services |
|---|---|---|---|---|
| | | | | |

## 9. Network Topology

Insert network diagram.

## 10. Observations

Unexpected Hosts:
Unexpected Services:
Filtered Ports:
Unknown Services:
Network Segmentation:
Information Gaps:

## 11. Defensive Recommendations

Service Exposure:
Firewall Review:
Network Segmentation:
Asset Inventory:
Additional Validation:

## 12. Conclusion

Summarize the observed network environment.

## 13. Safety Statement

Only explicitly authorized laboratory systems were assessed.

No unrelated external systems were scanned.
```

---

## Assessment Criteria

| Category | Weight |
|---|---:|
| Host Discovery | 20% |
| Port Scanning | 20% |
| Service Enumeration | 20% |
| Network Information | 20% |
| Documentation and Analysis | 20% |
| **Total** | **100%** |

### Completion Standard

Recommended passing score: **80%**

The learner should be able to explain the collected information, reproduce the authorized exercises, and document findings accurately.

---

## Safety and Authorization Guidelines

All activities in this part must follow these principles:

1. Perform scans only against explicitly authorized systems.
2. Use an isolated laboratory network for practical exercises.
3. Verify the target scope before executing scanner modules.
4. Avoid broad network ranges.
5. Use conservative scanning settings.
6. Do not interpret missing responses as proof that a host is offline.
7. Do not treat an open port or advertised version as proof of a vulnerability.
8. Do not attempt authentication or exploitation as part of these exercises.
9. Document observations separately from assumptions.
10. Preserve the security of systems outside the laboratory.

---

## Official References

- [Rapid7 — Metasploit Documentation](https://docs.metasploit.com/)
- [Rapid7 — Metasploit Framework](https://github.com/rapid7/metasploit-framework)
- [Rapid7 — Module Documentation](https://docs.metasploit.com/docs/using-metasploit/basics/module-documentation.html)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Nmap Host Discovery](https://nmap.org/book/man-host-discovery.html)
- [Nmap Service Detection](https://nmap.org/book/man-version-detection.html)
- [RFC 826 — Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826)
- [RFC 792 — Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792)
- [RFC 1035 — Domain Names](https://www.rfc-editor.org/rfc/rfc1035)
- [RFC 1918 — Private IPv4 Address Allocation](https://www.rfc-editor.org/rfc/rfc1918)

---

## Next Part

After completing Part 02, continue with:

**Part 03 — Auxiliary Modules**

The next part focuses on service-specific enumeration using Metasploit auxiliary modules.

Upcoming laboratories:

- Lab 10 — HTTP Enumeration
- Lab 11 — SMB Enumeration
- Lab 12 — FTP Enumeration
- Lab 13 — SSH Enumeration
- Lab 14 — DNS Enumeration
- Lab 15 — Database Enumeration
- Lab 16 — Vulnerability Scanning

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
