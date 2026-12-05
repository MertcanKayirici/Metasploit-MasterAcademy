
# Lab 09 — Network Information Gathering

## 1. Overview

Network information gathering is the process of collecting and analyzing information about network infrastructure, addressing, routing, name resolution, and exposed services.

Host discovery identifies active devices.

Service enumeration identifies services running on those devices.

Port scanning identifies accessible network ports.

Network information gathering brings these observations together to build a broader understanding of the target environment.

In this laboratory, you will examine network interfaces, routing information, DNS resolution, local network configuration, and Metasploit's network-related information capabilities.

**Lab Type:** Information Gathering  
**Difficulty:** Beginner–Intermediate  
**Estimated Time:** 60 minutes  
**Platform:** Kali Linux / Metasploit Framework

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

- Explain network information gathering.
- Identify network interfaces and IP addresses.
- Understand network prefixes and gateways.
- Inspect routing tables.
- Understand DNS resolution.
- Examine local network configuration.
- Inspect Metasploit DNS configuration.
- Review Metasploit database information.
- Correlate host, port, and service observations.
- Create a basic network assessment report.

---

## 3. Prerequisites

| Requirement | Description |
|---|---|
| Attack machine | Kali Linux VM |
| Metasploit Framework | Installed |
| Isolated network | Prepared in Lab 01 |
| Host discovery | Lab 06 completed |
| Service enumeration | Lab 07 completed |
| Port scanning | Lab 08 completed |

Keep your previous laboratory records available.

They will be used to build a combined network assessment.

---

## 4. Understanding Network Information Gathering

Network information gathering helps explain how systems communicate and how network resources are organized.

### 4.1 Important Information Categories

| Category | Information |
|---|---|
| Network Interfaces | Interface names, addresses, and status |
| IP Addressing | IPv4/IPv6 addresses and network prefixes |
| Routing | Gateways and routing decisions |
| DNS | Hostname resolution and DNS configuration |
| Network Services | Services exposed by network devices |
| Host Inventory | Identified network devices |
| Network Segmentation | Separation between network segments |

### 4.2 Information Gathering Workflow

```text
Identify Network Interfaces
          |
          v
Inspect IP Configuration
          |
          v
Review Routing Table
          |
          v
Examine DNS Configuration
          |
          v
Review Discovered Hosts
          |
          v
Correlate Services and Ports
          |
          v
Build Network Inventory
          |
          v
Document Findings
```

---

## 5. Exercise 1 — Identify Network Interfaces

### Objective

Identify the network interfaces available on your attack machine.

### Step 1 — Display Network Interfaces

```bash
ip link show
```

This command displays available network interfaces and their link-layer properties.

### Step 2 — Display IP Addresses

```bash
ip addr show
```

Review:

- Interface name.
- IPv4 address.
- IPv6 address.
- Network prefix.
- Interface state.

### Example Output

```text
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP>
    inet 192.168.56.10/24
```

### Step 3 — Interpret the Result

| Field | Example | Meaning |
|---|---|---|
| Interface | eth0 | Network interface |
| Address | 192.168.56.10 | IPv4 address |
| Prefix | /24 | Network prefix length |
| State | UP | Interface is administratively enabled |

### Step 4 — Record the Information

```text
Interface Name:
Interface State:
IPv4 Address:
IPv6 Address:
Network Prefix:
```

### Expected Result

You can identify the network interfaces and addresses configured on your attack machine.

---

## 6. Exercise 2 — Understand Network Addressing

### Objective

Understand how an IP address and network prefix describe a network.

Consider this illustrative configuration:

```text
IP Address: 192.168.56.10/24
```

### 6.1 IPv4 Address

An IPv4 address contains 32 bits.

It is commonly represented as four decimal octets.

Example:

```text
192.168.56.10
```

### 6.2 Network Prefix

The `/24` prefix indicates that the first 24 bits represent the network portion.

The corresponding subnet mask is:

```text
255.255.255.0
```

### 6.3 Example Network

| Property | Value |
|---|---|
| Host IP | 192.168.56.10 |
| Prefix | /24 |
| Subnet Mask | 255.255.255.0 |
| Network Address | 192.168.56.0 |
| Broadcast Address | 192.168.56.255 |

This is an illustrative example, not a requirement for your actual laboratory configuration.

### Step 1 — Inspect Your Address

```bash
ip -4 addr show
```

### Step 2 — Identify the Prefix

Find the address associated with your isolated laboratory interface.

### Step 3 — Calculate the Network Information

You can use Python's standard library:

```bash
python3 -c "import ipaddress; print(ipaddress.ip_interface('192.168.56.10/24').network)"
```

Replace the example with your own address and prefix.

### Expected Result

You understand the relationship between an IP address, subnet mask, and network address.

---

## 7. Exercise 3 — Inspect the Routing Table

### Objective

Understand how your attack machine determines where network traffic should be sent.

### Step 1 — Display the Routing Table

```bash
ip route
```

### Example Output

```text
default via 192.168.56.1 dev eth0
192.168.56.0/24 dev eth0 proto kernel scope link src 192.168.56.10
```

### Step 2 — Interpret the Entries

| Entry | Meaning |
|---|---|
| `default` | Default route |
| `via 192.168.56.1` | Gateway address |
| `dev eth0` | Interface used |
| `192.168.56.0/24` | Directly connected network |
| `src 192.168.56.10` | Preferred source address |

### Step 3 — Identify the Route to Your Target

```bash
ip route get <TARGET_LAB_IP>
```

Example:

```bash
ip route get 192.168.56.101
```

This command displays the route the operating system would use to reach the target.

### Step 4 — Record the Result

```text
Default Gateway:
Target IP:
Selected Interface:
Selected Source Address:
Route:
```

### Expected Result

You can inspect routing decisions and identify the interface used to reach a laboratory target.

---

## 8. Exercise 4 — Inspect DNS Configuration

### Objective

Understand how your attack machine resolves hostnames into IP addresses.

DNS translates domain names into information such as IPv4 and IPv6 addresses.

### Step 1 — Review Resolver Configuration

```bash
cat /etc/resolv.conf
```

Example:

```text
nameserver 192.168.56.1
search lab.local
```

The actual contents depend on your operating system and network configuration.

### Step 2 — Resolve a Hostname

Use a hostname assigned to your laboratory environment:

```bash
getent hosts <LAB_HOSTNAME>
```

For a public hostname, use it only when external DNS resolution is explicitly allowed by your laboratory rules.

### Step 3 — Inspect DNS with `dig`

If installed:

```bash
dig <LAB_HOSTNAME>
```

### Step 4 — Review the Result

Important fields include:

| Field | Meaning |
|---|---|
| QUESTION SECTION | Requested DNS information |
| ANSWER SECTION | Returned DNS records |
| SERVER | DNS server used |
| QUERY TIME | Query duration |
| TTL | Time to Live |

### Step 5 — Record DNS Information

```text
Hostname:
Resolved Address:
DNS Server:
Record Type:
TTL:
```

### Expected Result

You can inspect DNS configuration and understand basic hostname resolution.

---

## 9. Exercise 5 — Understand Common DNS Record Types

### Objective

Recognize common DNS record types encountered during network assessments.

| Record | Purpose |
|---|---|
| A | Maps a hostname to an IPv4 address |
| AAAA | Maps a hostname to an IPv6 address |
| CNAME | Defines an alias |
| MX | Identifies mail exchange servers |
| NS | Identifies authoritative name servers |
| TXT | Stores text-based DNS information |
| PTR | Supports reverse DNS lookups |
| SOA | Contains zone authority information |

### Example Queries

A record:

```bash
dig <LAB_HOSTNAME> A
```

AAAA record:

```bash
dig <LAB_HOSTNAME> AAAA
```

MX record:

```bash
dig <AUTHORIZED_DOMAIN> MX
```

NS record:

```bash
dig <AUTHORIZED_DOMAIN> NS
```

PTR record:

```bash
dig -x <AUTHORIZED_LAB_IP>
```

Only query domains and infrastructure within your authorized assessment scope.

### Expected Result

You can recognize common DNS records and understand what information they provide.

---

## 10. Exercise 6 — Inspect Metasploit DNS Configuration

### Objective

Explore Metasploit's internal DNS configuration.

Metasploit Framework includes DNS functionality for hostname resolution and resolver configuration.

### Step 1 — Start Msfconsole

```bash
msfconsole
```

### Step 2 — Display DNS Help

```text
dns help
```

### Step 3 — Display Current DNS Configuration

```text
dns print
```

Review:

- Default search domain.
- Default search list.
- Resolver rules.
- Static hostnames.
- DNS cache information.

### Step 4 — Inspect Hostname Resolution

```text
dns resolve <LAB_HOSTNAME>
```

Use a hostname configured in your laboratory.

### Step 5 — Review DNS Help

```text
help dns
```

Available subcommands and output may vary by Framework version.

### Important

Metasploit's internal DNS configuration is not identical to the operating system's resolver configuration.

Do not change resolver rules during this introductory exercise.

### Expected Result

You can inspect Metasploit DNS configuration and understand its purpose.

---

## 11. Exercise 7 — Review Local Network Information

### Objective

Collect basic network information from the attack machine.

### Step 1 — Display Neighbor Information

```bash
ip neigh
```

Review previously discovered local devices.

### Step 2 — Display Network Routes

```bash
ip route show
```

### Step 3 — Display Interface Statistics

```bash
ip -s link
```

Review:

- Received packets.
- Transmitted packets.
- Errors.
- Dropped packets.

### Step 4 — Review Listening Services Locally

```bash
ss -tuln
```

This command displays listening TCP and UDP sockets on your own attack machine.

It does not enumerate remote target services.

### Step 5 — Record the Findings

```text
Interfaces:
IPv4 Addresses:
Routes:
Default Gateway:
Neighbor Entries:
Local Listening Services:
Interface Errors:
```

### Expected Result

You can collect and interpret basic network information from your attack machine.

---

## 12. Exercise 8 — Review Metasploit Database Information

### Objective

Understand how Metasploit can organize discovered hosts and services.

Metasploit can store assessment information in its database when database support is configured.

### Step 1 — Check Database Status

```text
db_status
```

### Step 2 — Review Available Database Commands

```text
help
```

Look for commands related to:

- Hosts.
- Services.
- Notes.
- Workspaces.
- Database import.

### Step 3 — Inspect Recorded Hosts

```text
hosts
```

### Step 4 — Inspect Recorded Services

```text
services
```

### Step 5 — Inspect Workspace Information

```text
workspace
```

### Important

Database results depend on what has actually been imported or recorded.

An empty database does not mean that the target network contains no hosts or services.

### Expected Result

You understand how Metasploit organizes host and service information.

---

## 13. Exercise 9 — Correlate Network Information

### Objective

Combine information from previous laboratories into a single network inventory.

Use:

- Lab 06 — Host Discovery.
- Lab 07 — Service Enumeration.
- Lab 08 — Port Scanning.
- Current laboratory — Network Information Gathering.

### Step 1 — Review Host Discovery

Record the active laboratory devices.

### Step 2 — Review Port Scanning

Record observed open, closed, or filtered ports.

### Step 3 — Review Service Enumeration

Record identified services and advertised versions.

### Step 4 — Add Network Information

Record:

- IP addresses.
- Network prefixes.
- Relevant MAC addresses.
- DNS information.
- Gateway information.
- Network interfaces.

### Step 5 — Build a Combined Inventory

| IP Address | MAC Address | Host Role | Open Ports | Identified Services |
|---|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |

### Step 6 — Add Network Context

```text
Network Address:
Network Prefix:
Default Gateway:
DNS Server:
Attack Interface:
Target Interface:
```

### Expected Result

You have a combined inventory based on observations from multiple information-gathering exercises.

---

## 14. Exercise 10 — Create a Basic Network Map

### Objective

Represent the relationship between your laboratory machines and network infrastructure.

### Example Network Diagram

```text
                 Isolated Virtual Network
                    192.168.56.0/24
                            |
              +-------------+-------------+
              |                           |
        Attack Machine               Target Machine
        192.168.56.10                192.168.56.101
              |                           |
          Kali Linux                  Lab Target
              |                           |
        Metasploit VM                Test Services
```

This is an illustrative topology.

Your actual network may have a different gateway, interface, or number of virtual machines.

### Step 1 — Identify the Devices

Use your host discovery record.

### Step 2 — Identify Their Addresses

Use `ip addr`, `ip neigh`, and your previous discovery results.

### Step 3 — Identify Relevant Connections

Use the documented virtual network configuration.

Do not infer a physical connection merely because two devices have addresses in the same subnet.

### Step 4 — Draw Your Network

Include:

- Network name.
- Network prefix.
- Attack machine.
- Target machine.
- Gateway, if present.
- Relevant interfaces.
- Identified services, where useful.

### Expected Result

You have a basic network diagram supported by your collected evidence.

---

## 15. Exercise 11 — Analyze Network Segmentation

### Objective

Understand how network segmentation affects discovery and communication.

Network segmentation divides infrastructure into separate network segments.

Common reasons include:

- Limiting unnecessary access.
- Separating administrative systems.
- Isolating servers.
- Reducing the impact of security incidents.
- Enforcing access control policies.

### Example

```text
             Organization Network
                     |
          +----------+----------+
          |                     |
      User VLAN              Server VLAN
          |                     |
    Workstations             Servers
          |                     |
          +------ Firewall -----+
```

### Questions

1. Are the attack machine and target on the same subnet?
2. Is a gateway required to communicate between them?
3. Can ARP discovery identify devices across routed network boundaries?
4. Could firewall rules prevent ICMP communication?
5. How would network segmentation affect service visibility?
6. Does a missing discovery response prove that a device is offline?

### Expected Result

You can explain how routing, filtering, and segmentation influence network discovery.

---

## 16. Common Mistakes

| Mistake | Explanation | Recommended Action |
|---|---|---|
| Confusing an IP address with a network address | They represent different information | Review the network prefix |
| Ignoring routing information | Network reachability depends on routes | Inspect `ip route` |
| Treating DNS as a complete inventory | DNS only contains published records | Compare with other evidence |
| Assuming all hosts have PTR records | Reverse DNS is not guaranteed | Record missing records accurately |
| Confusing local listening services with remote services | `ss` inspects the local machine | Use authorized remote enumeration tools for targets |
| Treating database entries as complete | Only recorded information appears | Compare with discovery results |
| Assuming same subnet means direct physical connectivity | Virtual networks and infrastructure can differ | Review the actual topology |
| Changing DNS settings unnecessarily | Can disrupt resolution | Inspect before modifying |

---

## 17. Practical Assessment

### Scenario

You are conducting an authorized assessment of an isolated laboratory network.

The environment contains:

- One attack machine.
- One target server.
- One optional additional virtual machine.
- A dedicated virtual network.

Your objective is to create a basic network information report.

### Tasks

**Task 1 — Identify Interfaces**

```bash
ip link show
ip addr show
```

**Task 2 — Identify Network Routes**

```bash
ip route
ip route get <TARGET_LAB_IP>
```

**Task 3 — Review DNS Configuration**

```bash
cat /etc/resolv.conf
```

**Task 4 — Inspect DNS Resolution**

```bash
getent hosts <LAB_HOSTNAME>
```

**Task 5 — Inspect Neighbor Information**

```bash
ip neigh
```

**Task 6 — Inspect Local Network Statistics**

```bash
ip -s link
ss -tuln
```

**Task 7 — Inspect Metasploit DNS Configuration**

```text
dns print
dns resolve <LAB_HOSTNAME>
```

**Task 8 — Review Metasploit Database Information**

```text
db_status
hosts
services
workspace
```

**Task 9 — Combine Previous Results**

Use the records from Labs 06, 07, and 08.

**Task 10 — Create a Network Diagram**

Represent the laboratory network using the information you actually collected.

---

## 18. Knowledge Check

### Questions

**1. Which command displays network interfaces and IP addresses?**

A. `ip addr`  
B. `msfconsole`  
C. `whoami`  
D. `history`  

**2. Which command displays the routing table?**

A. `ip route`  
B. `ip neigh`  
C. `dig`  
D. `ss -tuln`  

**3. What is the purpose of a default gateway?**

A. Forward traffic to destinations outside directly connected networks  
B. Store passwords  
C. Identify HTTP versions  
D. Replace DNS records  

**4. Which DNS record maps a hostname to an IPv4 address?**

A. AAAA  
B. MX  
C. A  
D. PTR  

**5. Which command displays the local neighbor table?**

A. `ip neigh`  
B. `ip route`  
C. `db_status`  
D. `services`  

**6. Which Metasploit command displays internal DNS configuration?**

A. `dns print`  
B. `hosts`  
C. `show options`  
D. `sessions`  

**7. Which Metasploit command checks database connectivity?**

A. `db_status`  
B. `dns resolve`  
C. `search`  
D. `back`  

**8. Which command displays recorded services in Metasploit's database?**

A. `services`  
B. `interfaces`  
C. `ip neigh`  
D. `jobs`  

**9. Does an empty Metasploit database prove that no hosts exist?**

A. Yes  
B. No  

**10. What is the purpose of network segmentation?**

A. Separate network resources and control communication  
B. Increase every device's privileges  
C. Disable DNS permanently  
D. Automatically identify every vulnerability  

### Answer Key

| Question | Answer |
|---|---|
| 1 | A |
| 2 | A |
| 3 | A |
| 4 | C |
| 5 | A |
| 6 | A |
| 7 | A |
| 8 | A |
| 9 | B |
| 10 | A |

---

## 19. Lab Completion Criteria

This laboratory is complete when:

- Network interfaces have been identified.
- IP addresses and prefixes have been reviewed.
- The routing table has been inspected.
- DNS configuration has been examined.
- Common DNS records are understood.
- Metasploit DNS configuration has been inspected.
- Local neighbor information has been reviewed.
- Metasploit database commands have been explored.
- Previous host and service findings have been correlated.
- A basic network diagram has been created.
- A network information report has been completed.

### Deliverable

Create a file named:

`network-information-record.md`

Suggested contents:

```markdown
# Network Information Gathering — Lab Record

## Environment
Attack Machine:
Target Machine:
Operating System:
Metasploit Version:

## Network Interfaces
Interface:
IPv4 Address:
IPv6 Address:
Network Prefix:

## Network Addressing
Network Address:
Subnet Mask:
Broadcast Address:

## Routing
Default Gateway:
Target Route:
Selected Interface:
Selected Source Address:

## DNS
Resolver:
Search Domain:
Laboratory Hostname:
Resolved Address:
Record Type:

## Neighbor Information

| IP Address | MAC Address | Interface | State |
|---|---|---|---|
| | | | |

## Local Network Information
Listening TCP Services:
Listening UDP Services:
Interface Errors:
Interface Drops:

## Metasploit Database
Database Status:
Workspace:
Recorded Hosts:
Recorded Services:

## Combined Host Inventory

| IP Address | MAC Address | Role | Open Ports | Services |
|---|---|---|---|---|
| | | | | |

## Network Topology
Network Name:
Network Prefix:
Gateway:
Attack Machine:
Target Machine:
Additional Devices:

## Network Diagram
Add your network diagram here.

## Observations
Routing:
DNS:
Segmentation:
Unexpected Devices:
Information Gaps:

## Safety
Authorized Scope Verified: Yes / No
External Systems Scanned: No

## Notes
Problems:
Solutions:
Additional Observations:
```

---

## 20. Official References

- [Rapid7 — Running Metasploit Modules](https://docs.metasploit.com/docs/using-metasploit/basics/using-metasploit.html)
- [Rapid7 — Metasploit DNS Configuration](https://docs.metasploit.com/docs/using-metasploit/advanced/how-to-configure-dns.html)
- [Rapid7 — Metasploit Database Support](https://docs.metasploit.com/docs/using-metasploit/intermediate/metasploit-database-support.html)
- [Rapid7 — Module Documentation](https://docs.metasploit.com/docs/using-metasploit/basics/module-documentation.html)
- [Linux iproute2 Documentation](https://man7.org/linux/man-pages/man8/ip.8.html)
- [Linux ss Manual](https://man7.org/linux/man-pages/man8/ss.8.html)
- [RFC 1035 — Domain Names: Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035)
- [RFC 1918 — Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918)

---

## Related Labs

- [01 — Lab Environment](../Part_01_Fundamentals/01_Lab_Environment.md)
- [06 — Host Discovery](06_Host_Discovery.md)
- [07 — Service Enumeration](07_Service_Enumeration.md)
- [08 — Port Scanning with Auxiliary](08_Port_Scanning_with_Auxiliary.md)
- [10 — HTTP Enumeration](../Part_03_Auxiliary_Modules/10_HTTP_Enumeration.md)

## Related References

- [01 — Msfconsole Commands](../../04_Reference/01_Msfconsole_Commands.md)
- [03 — Auxiliary Modules](../../04_Reference/03_Auxiliary_Modules.md)
- [09 — Session Management](../../04_Reference/09_Session_Management.md)
- [10 — Database Commands](../../04_Reference/10_Database_Commands.md)
- [13 — Common Ports and Services](../../04_Reference/13_Common_Ports_and_Services.md)
- [15 — Metasploit Workflow](../../04_Reference/15_Metasploit_Workflow.md)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
