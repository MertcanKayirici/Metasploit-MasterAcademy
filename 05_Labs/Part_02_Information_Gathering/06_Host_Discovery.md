
# Lab 06 — Host Discovery

## 1. Overview

Host discovery is the process of identifying active devices within an authorized network.

Before examining services or assessing vulnerabilities, security professionals need to understand which systems are reachable and belong to the assessment scope.

Metasploit provides auxiliary modules that can support network discovery. Different discovery techniques use different protocols and have different visibility limitations.

In this laboratory, you will learn the fundamentals of host discovery, inspect discovery-related modules, and perform controlled discovery inside an isolated laboratory network.

**Lab Type:** Information Gathering  
**Difficulty:** Beginner  
**Estimated Time:** 45–60 minutes  
**Platform:** Kali Linux / Metasploit Framework

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

- Explain the purpose of host discovery.
- Understand active and passive discovery.
- Understand ICMP and ARP discovery.
- Identify the limitations of discovery techniques.
- Find Metasploit discovery modules.
- Inspect the ARP Sweep auxiliary module.
- Configure a laboratory target range.
- Perform a controlled host discovery exercise.
- Record discovered hosts.
- Verify discovery results independently.

---

## 3. Prerequisites

| Requirement | Description |
|---|---|
| Linux attack machine | Prepared in Part 01 |
| Metasploit Framework | Installed and verified |
| Isolated virtual network | Configured in Lab 01 |
| Target VM | An authorized laboratory target |
| Msfconsole knowledge | Labs 03–05 completed |

Complete Part 01 before starting this laboratory.

---

## 4. Understanding Host Discovery

Host discovery identifies devices that appear to be reachable on a network.

It is an early information-gathering activity used to build an inventory of systems for an authorized assessment.

A discovered host may represent:

- A workstation.
- A server.
- A virtual machine.
- A network appliance.
- A printer.
- Another network-connected device.

### 4.1 Why Host Discovery Matters

Host discovery helps answer fundamental questions:

- Which IP addresses appear active?
- Which devices belong to the authorized scope?
- Which systems should be examined further?
- Are there unexpected devices on the laboratory network?
- Does the discovery result match the documented environment?

### 4.2 Host Discovery Workflow

```text
Define Authorized Scope
          |
          v
Identify Network Range
          |
          v
Choose Discovery Method
          |
          v
Perform Discovery
          |
          v
Record Responsive Hosts
          |
          v
Verify Results
          |
          v
Prepare Service Enumeration
```

---

## 5. Understanding Discovery Techniques

Different protocols can provide information about host availability.

### 5.1 ICMP Discovery

Internet Control Message Protocol (ICMP) is used for network diagnostics and error reporting.

An ICMP Echo Request is commonly associated with the `ping` utility.

Example:

```bash
ping -c 4 192.168.56.101
```

Possible response:

```text
64 bytes from 192.168.56.101: icmp_seq=1 ttl=64 time=0.42 ms
```

This indicates that an ICMP Echo Reply was received.

However, an absent response does not prove that the host is offline.

Possible reasons include:

- ICMP filtering.
- Host firewall rules.
- Network filtering.
- Routing problems.
- Host shutdown.

### 5.2 ARP Discovery

Address Resolution Protocol (ARP) resolves IPv4 addresses into link-layer addresses on a local network.

ARP discovery can identify devices that respond to ARP requests within the same broadcast domain.

Important characteristics:

- Primarily applies to IPv4 local networks.
- Operates at the local network segment level.
- Can reveal responding devices and their MAC addresses.
- Does not normally discover hosts across routed network boundaries.

### 5.3 Passive Discovery

Passive discovery observes existing network traffic rather than actively sending discovery probes.

Possible information sources include:

- Network traffic captures.
- DHCP logs.
- Router information.
- Switch forwarding tables.
- Existing asset inventories.

Passive discovery depends on the traffic and infrastructure information available to the observer.

### 5.4 Technique Comparison

| Technique | Information | Main Limitation |
|---|---|---|
| ICMP | Host responsiveness | ICMP may be filtered |
| ARP | Local IPv4 device responses and MAC addresses | Limited to the local broadcast domain |
| Passive observation | Devices visible in observed traffic | Only sees available traffic |
| Infrastructure records | Previously recorded device information | Records may be outdated |

---

## 6. Exercise 1 — Identify Your Laboratory Network

### Objective

Determine the IP address and network interface of your attack machine.

### Step 1 — Display Network Interfaces

```bash
ip addr
```

Identify the interface connected to your isolated laboratory network.

Common interface names include:

- `eth0`
- `ens33`
- `enp0s3`
- `wlan0`

Interface names vary by operating system and virtual machine configuration.

### Step 2 — Display Routing Information

```bash
ip route
```

Review the configured routes.

### Step 3 — Identify Your IPv4 Address

Example:

```text
inet 192.168.56.10/24
```

This indicates:

| Property | Value |
|---|---|
| IP Address | 192.168.56.10 |
| Prefix | /24 |
| Network | 192.168.56.0/24 |

This is an illustrative example. Use your actual laboratory configuration.

### Step 4 — Record the Network Details

```text
Attack Machine IP:
Network Interface:
Network Prefix:
Network Address:
Virtual Network Type:
```

### Expected Result

You know the address and network range assigned to your attack machine.

---

## 7. Exercise 2 — Verify Connectivity to the Target

### Objective

Check whether your authorized target is reachable.

For this exercise, assume the target has the following illustrative address:

```text
192.168.56.101
```

Replace it with the address of your own laboratory target.

### Step 1 — Test ICMP Connectivity

```bash
ping -c 4 192.168.56.101
```

### Step 2 — Interpret the Output

A successful response may look like:

```text
64 bytes from 192.168.56.101: icmp_seq=1 ttl=64 time=0.42 ms
```

Review:

| Field | Meaning |
|---|---|
| `64 bytes` | Response packet size |
| `icmp_seq` | Sequence number |
| `ttl` | Time To Live |
| `time` | Measured round-trip time |

### Step 3 — Record the Result

```text
Target IP:
ICMP Response: Yes / No
Packet Loss:
Average Latency:
```

### Important

A failed ping is not sufficient evidence that a host is offline.

ICMP may be blocked while other network services remain accessible.

### Expected Result

You can test and interpret basic network connectivity.

---

## 8. Exercise 3 — Inspect the ARP Table

### Objective

Review local IP-to-MAC address mappings.

### Step 1 — Display the Neighbor Table

```bash
ip neigh
```

Example output:

```text
192.168.56.101 dev eth0 lladdr 08:00:27:12:34:56 REACHABLE
```

### Step 2 — Interpret the Result

| Field | Meaning |
|---|---|
| IP Address | Neighbor IPv4 address |
| `dev` | Local network interface |
| `lladdr` | Link-layer address |
| State | Neighbor reachability state |

Common neighbor states include:

- `REACHABLE`
- `STALE`
- `DELAY`
- `PROBE`
- `FAILED`
- `INCOMPLETE`

### Step 3 — Record Relevant Entries

Document the IP and MAC addresses associated with your laboratory devices.

### Important

The neighbor table is not a complete inventory of every device on a network. It contains information learned by the local system.

### Expected Result

You can inspect the local ARP/neighbor table and understand its limitations.

---

## 9. Exercise 4 — Search for Metasploit Discovery Modules

### Objective

Locate modules that support host discovery.

### Step 1 — Start Msfconsole

```bash
msfconsole
```

### Step 2 — Search for Discovery Modules

```text
search type:auxiliary discovery
```

### Step 3 — Search for ARP Sweep

```text
search arp_sweep
```

### Step 4 — Review the Search Results

Look for:

```text
auxiliary/scanner/discovery/arp_sweep
```

This module performs ARP-based discovery on a local network.

### Step 5 — Inspect the Module

```text
info auxiliary/scanner/discovery/arp_sweep
```

Review:

- Module description.
- Module type.
- References.
- Required options.
- Supported behavior.
- Limitations.

### Expected Result

You can locate and inspect a discovery-related auxiliary module.

---

## 10. Exercise 5 — Understand ARP Sweep

### Objective

Understand how the ARP Sweep module works before configuring it.

Module path:

```text
auxiliary/scanner/discovery/arp_sweep
```

### General Characteristics

| Property | Description |
|---|---|
| Module Type | Auxiliary |
| Category | Scanner |
| Protocol | ARP |
| Address Family | IPv4 |
| Scope | Local broadcast domain |
| Main Purpose | Identify responding devices |

### How It Works

At a high level:

1. The module receives an authorized target range.
2. It sends ARP discovery requests.
3. Devices that respond can be identified.
4. The module reports discovered addresses.
5. The results can be documented for further analysis.

### Important Limitation

ARP discovery is not a general-purpose internet scanner.

It is designed for local network discovery and cannot normally identify devices across routed network boundaries.

### Expected Result

You understand the purpose and limitations of ARP Sweep.

---

## 11. Exercise 6 — Inspect ARP Sweep Options

### Objective

Review the configuration requirements without executing the module.

### Step 1 — Select the Module

```text
use auxiliary/scanner/discovery/arp_sweep
```

### Step 2 — Display Options

```text
show options
```

### Step 3 — Review Required Settings

The module commonly exposes:

| Option | Description |
|---|---|
| RHOSTS | Target IPv4 address or range |
| THREADS | Number of concurrent workers |

The exact options depend on the installed module version.

### Step 4 — Inspect Module Information

```text
info
```

### Step 5 — Return to the Default Context

```text
back
```

### Expected Result

You understand the module configuration interface before performing discovery.

---

## 12. Exercise 7 — Perform Controlled ARP Discovery

### Objective

Discover responding devices inside your isolated laboratory network.

**Safety requirement:** Only use the dedicated virtual network and addresses explicitly assigned to your laboratory.

Do not use your home, university, workplace, public, or unrelated network ranges.

### Step 1 — Confirm the Authorized Network Range

Review the network information collected in Exercise 1.

Example laboratory range:

```text
192.168.56.0/24
```

This is an example only. Use your actual isolated laboratory subnet.

### Step 2 — Select ARP Sweep

```text
use auxiliary/scanner/discovery/arp_sweep
```

### Step 3 — Configure the Laboratory Range

```text
set RHOSTS 192.168.56.0/24
```

Replace the example with the exact range assigned to your isolated lab.

### Step 4 — Review the Configuration

```text
show options
```

Verify:

- RHOSTS matches the laboratory subnet.
- The target range is authorized.
- No unrelated network is included.

### Step 5 — Execute the Discovery

```text
run
```

### Step 6 — Review the Results

Example output:

```text
[*] 192.168.56.101 appears to be up
[*] 192.168.56.102 appears to be up
[*] Auxiliary module execution completed
```

Actual output depends on the devices and network configuration.

### Step 7 — Record the Results

| Discovered IP | MAC Address | Device | Confirmed |
|---|---|---|---|
| 192.168.56.101 | | Target VM | |
| 192.168.56.102 | | Other lab VM | |

Only record information actually observed.

### Expected Result

You identify responding devices within the isolated laboratory network.

---

## 13. Exercise 8 — Compare ARP and ICMP Results

### Objective

Understand why different discovery methods may produce different results.

Compare:

- ICMP responses from Exercise 2.
- ARP information from Exercise 3.
- ARP Sweep results from Exercise 7.

### Comparison Table

| Target | ICMP Response | ARP Entry | ARP Sweep Result |
|---|---|---|---|
| Attack VM | | | |
| Target VM | | | |
| Additional Lab VM | | | |

### Questions

1. Did every ARP-discovered device respond to ICMP?
2. Did the ARP table contain every discovered device?
3. Were there any differences between the results?
4. Could a firewall explain an absent ICMP response?
5. Does an absent ARP response prove that a device is offline?

### Interpretation

Discovery techniques observe different network behaviors.

A device may:

- Respond to ARP but not ICMP.
- Appear in the neighbor table because of earlier communication.
- Be unreachable because of network isolation.
- Remain undiscovered because it is not in the local broadcast domain.

Do not interpret a single discovery result as a complete network inventory.

### Expected Result

You can explain why discovery results differ between protocols.

---

## 14. Exercise 9 — Verify Discovery Results with Nmap

### Objective

Independently compare the discovered laboratory hosts with another discovery tool.

Nmap provides host discovery capabilities.

### Step 1 — Verify Nmap Availability

```bash
nmap --version
```

### Step 2 — Perform a Host Discovery Scan

Use the same explicitly authorized isolated laboratory range:

```bash
nmap -sn 192.168.56.0/24
```

Replace the example with your actual laboratory subnet.

The `-sn` option performs host discovery without a port scan.

### Step 3 — Review the Output

Example:

```text
Nmap scan report for 192.168.56.101
Host is up
```

### Step 4 — Compare the Results

| Source | Discovered Hosts |
|---|---|
| Metasploit ARP Sweep | |
| Nmap | |
| Local Neighbor Table | |

### Important

Nmap's discovery behavior depends on the local network, privileges, operating system, and available discovery methods.

Different tools may report different results.

### Expected Result

You can compare Metasploit discovery results with an independent tool.

---

## 15. Understanding False Negatives

A false negative occurs when a discovery method fails to identify a host that is actually available.

Possible causes include:

- ICMP filtering.
- ARP isolation or network segmentation.
- Incorrect network range.
- Incorrect virtual network configuration.
- Routing problems.
- Host shutdown.
- Wireless client isolation.
- Firewall behavior.

### Troubleshooting Checklist

If a known laboratory target is not discovered:

1. Verify that the target VM is powered on.
2. Check its IP address.
3. Confirm both VMs use the intended virtual network.
4. Check the network prefix.
5. Inspect the attack machine's routes.
6. Review the target's firewall settings.
7. Compare ICMP and ARP observations.
8. Repeat only within the authorized laboratory scope.

Do not disable security controls indiscriminately to force a discovery result.

---

## 16. Common Mistakes

| Mistake | Explanation | Recommended Action |
|---|---|---|
| Scanning the wrong subnet | Incorrect network information | Verify `ip addr` and `ip route` |
| Using ARP across routed networks | ARP is local-link discovery | Use an appropriate authorized discovery method |
| Assuming failed ping means offline | ICMP may be filtered | Compare multiple observations |
| Using a public or unrelated IP range | Scope is incorrect | Use only the isolated laboratory range |
| Ignoring MAC addresses | Device identity information is overlooked | Record available MAC addresses |
| Treating discovery as vulnerability assessment | Host discovery has a different purpose | Continue with service enumeration |
| Forgetting network isolation | Vulnerable targets may be exposed | Verify the VM network configuration |

---

## 17. Practical Assessment

### Scenario

You have an isolated laboratory network containing:

- One attack machine.
- One intentionally vulnerable target.
- One optional additional laboratory VM.

Your task is to identify active devices and produce a basic host inventory.

### Tasks

**Task 1 — Identify the Network**

```bash
ip addr
ip route
```

Record the attack machine address and network prefix.

**Task 2 — Verify the Target**

```bash
ping -c 4 <TARGET_LAB_IP>
```

Record the result.

**Task 3 — Inspect the Neighbor Table**

```bash
ip neigh
```

Record relevant entries.

**Task 4 — Locate the Metasploit Module**

```text
search arp_sweep
```

Inspect the module:

```text
info auxiliary/scanner/discovery/arp_sweep
```

**Task 5 — Perform ARP Discovery**

Configure only your isolated laboratory range and execute the module.

**Task 6 — Compare with Nmap**

```bash
nmap -sn <AUTHORIZED_LAB_SUBNET>
```

**Task 7 — Produce a Host Inventory**

Record each discovered device and the evidence supporting its discovery.

### Submission Table

| IP Address | MAC Address | Discovery Method | Device Role | Notes |
|---|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |

---

## 18. Knowledge Check

### Questions

**1. What is the primary purpose of host discovery?**

A. Install software  
B. Identify reachable network devices  
C. Modify network routes  
D. Exploit vulnerabilities  

**2. Which protocol is commonly used by the `ping` utility?**

A. ARP  
B. ICMP  
C. FTP  
D. DNS  

**3. What does ARP resolve in an IPv4 local network?**

A. Domain names into IP addresses  
B. IPv4 addresses into link-layer addresses  
C. TCP ports into services  
D. Passwords into hashes  

**4. What is the primary limitation of ARP discovery?**

A. It requires DNS  
B. It is limited to the local broadcast domain  
C. It only works over the internet  
D. It requires an HTTP server  

**5. Which Metasploit module is used in this laboratory?**

A. `auxiliary/scanner/discovery/arp_sweep`  
B. `exploit/multi/handler`  
C. `post/linux/gather/enum_configs`  
D. `auxiliary/scanner/http/title`  

**6. Does an absent ICMP response prove that a host is offline?**

A. Yes  
B. No  

**7. What does the `RHOSTS` option represent in the ARP Sweep example?**

A. The target host or range  
B. The attacker's password  
C. The network interface name  
D. The Framework version  

**8. Which Nmap option performs host discovery without a port scan?**

A. `-sV`  
B. `-sn`  
C. `-O`  
D. `-p`  

**9. Why should multiple discovery methods be compared?**

A. They observe different network behaviors  
B. They always produce identical results  
C. They automatically identify every vulnerability  
D. They eliminate the need for documentation  

**10. What should be done before scanning a network range?**

A. Verify that the range is explicitly authorized  
B. Disable all firewalls  
C. Scan the largest possible subnet  
D. Ignore network boundaries  

### Answer Key

| Question | Answer |
|---|---|
| 1 | B |
| 2 | B |
| 3 | B |
| 4 | B |
| 5 | A |
| 6 | B |
| 7 | A |
| 8 | B |
| 9 | A |
| 10 | A |

---

## 19. Lab Completion Criteria

This laboratory is complete when:

- The laboratory network has been identified.
- The target's connectivity has been checked.
- The local neighbor table has been inspected.
- The ARP Sweep module has been located.
- Module documentation has been reviewed.
- Module options have been inspected.
- Discovery has been performed within the isolated lab.
- Discovered hosts have been documented.
- Results have been compared with Nmap.
- Discovery limitations are understood.
- A host inventory has been created.

### Deliverable

Create a file named:

`host-discovery-record.md`

Suggested contents:

```markdown
# Host Discovery — Lab Record

## Environment
Attack Machine:
Operating System:
Metasploit Version:
Virtual Network Type:

## Network Information
Attack Machine IP:
Network Prefix:
Network Address:

## Target
Target IP:
Target Role:
ICMP Response:

## Metasploit Discovery
Module:
Discovery Range:
Discovered Hosts:

## Nmap Verification
Nmap Version:
Command:
Discovered Hosts:

## Host Inventory

| IP Address | MAC Address | Discovery Method | Device Role |
|---|---|---|---|
| | | | |

## Observations
Differences Between Methods:
Possible False Negatives:
Network Issues:

## Safety
Authorized Scope Verified: Yes / No
External Networks Scanned: No

## Notes
Problems:
Solutions:
Additional Observations:
```

---

## 20. Official References

- [Rapid7 — ARP Sweep Module Documentation](https://github.com/rapid7/metasploit-framework/blob/master/documentation/modules/auxiliary/scanner/discovery/arp_sweep.md)
- [Rapid7 — Metasploit Framework: Using Metasploit](https://docs.metasploit.com/docs/using-metasploit/basics/using-metasploit.html)
- [Rapid7 — Discovery Scan](https://docs.rapid7.com/metasploit/discovery-scan/)
- [Nmap — Host Discovery](https://nmap.org/book/man-host-discovery.html)
- [RFC 826 — An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826)
- [RFC 792 — Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792)

---

## Related Labs

- [01 — Lab Environment](../Part_01_Fundamentals/01_Lab_Environment.md)
- [03 — Msfconsole Basics](../Part_01_Fundamentals/03_Msfconsole_Basics.md)
- [04 — Searching Modules](../Part_01_Fundamentals/04_Searching_Modules.md)
- [07 — Service Enumeration](07_Service_Enumeration.md)
- [08 — Port Scanning with Auxiliary](08_Port_Scanning_with_Auxiliary.md)
- [09 — Network Information Gathering](09_Network_Information_Gathering.md)

## Related References

- [01 — Msfconsole Commands](../../04_Reference/01_Msfconsole_Commands.md)
- [02 — Module Categories](../../04_Reference/02_Module_Categories.md)
- [03 — Auxiliary Modules](../../04_Reference/03_Auxiliary_Modules.md)
- [13 — Common Ports and Services](../../04_Reference/13_Common_Ports_and_Services.md)
- [15 — Metasploit Workflow](../../04_Reference/15_Metasploit_Workflow.md)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
