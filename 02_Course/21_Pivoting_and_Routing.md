
# 21 - Pivoting and Routing

## 1. Introduction

Modern networks are rarely composed of a single network segment.

Organizations commonly separate systems into different network zones, such as:

- User networks.
- Server networks.
- Database networks.
- Management networks.
- Development environments.
- Restricted infrastructure.
- Security monitoring networks.

These segments communicate through routers, firewalls, and other network devices.

During an authorized security assessment, understanding how networks are connected is essential.

Two important concepts are:

- **Routing:** Determining how network traffic reaches another network.
- **Pivoting:** Using an authorized system or network position to reach another network segment during an assessment.

This lesson introduces these concepts and explains how they relate to the Metasploit Framework.

Topics include:

- Network segmentation.
- Routing fundamentals.
- Pivoting concepts.
- Metasploit routing architecture.
- Network interfaces and subnets.
- Network reachability.
- Security boundaries.
- Defensive monitoring.
- Safe laboratory exercises.
- Troubleshooting and best practices.

> **Authorization Notice:** Pivoting can extend access beyond an initial network segment. All practical work must remain within explicitly authorized systems and documented assessment scope.

---

## 2. Understanding Network Segmentation

Network segmentation divides a larger network into smaller logical or physical sections.

The purpose is to control communication and limit the impact of security incidents.

### 2.1 Example Network Architecture

Consider a fictional organization:

```text
                    INTERNET
                        |
                        |
                 +--------------+
                 |   Firewall   |
                 +--------------+
                        |
                        |
                 +--------------+
                 | Core Router  |
                 +--------------+
                        |
          +-------------+-------------+
          |             |             |
          v             v             v
    +-----------+ +-----------+ +-----------+
    | User VLAN | | Server    | | Management|
    |           | | VLAN      | | VLAN      |
    +-----------+ +-----------+ +-----------+
          |             |             |
          v             v             v
      Workstations  Application   Admin Systems
                    Servers
```

Each network segment has a different purpose.

For example:

| Segment | Purpose |
|---|---|
| User VLAN | Employee workstations |
| Server VLAN | Application and database servers |
| Management VLAN | Administrative infrastructure |
| Guest VLAN | Isolated visitor access |

### 2.2 Why Segmentation Matters

Network segmentation can:

- Reduce unnecessary communication.
- Limit lateral exposure.
- Protect sensitive systems.
- Separate administrative access.
- Improve monitoring.
- Reduce the potential impact of compromised devices.

### 2.3 VLANs and Subnets

These concepts are related but different.

**VLAN**

A Virtual Local Area Network creates a logical Layer 2 network boundary.

**Subnet**

A subnet defines an IP address range using a network prefix.

Example:

```text
Network: 192.168.10.0/24

Usable Host Range:
192.168.10.1 - 192.168.10.254
```

A VLAN commonly has an associated IP subnet, but VLANs and subnets are not interchangeable concepts.

---

## 3. Routing Fundamentals

Routing determines how packets travel between different IP networks.

A router examines destination IP information and uses its routing table to determine an appropriate next hop or outgoing interface.

### 3.1 What Is a Routing Table?

A routing table contains information about reachable networks.

A simplified example:

| Destination | Gateway | Interface |
|---|---|---|
| 192.168.10.0/24 | Direct | eth0 |
| 192.168.20.0/24 | 192.168.10.1 | eth0 |
| 10.10.0.0/16 | 192.168.10.254 | eth1 |
| 0.0.0.0/0 | 192.168.10.1 | eth0 |

The default route is represented by:

```text
0.0.0.0/0
```

It is used when no more specific route matches the destination.

### 3.2 Routing Decision

A simplified routing process:

```text
+---------------------------+
| Packet Created            |
+-------------+-------------+
              |
              v
+---------------------------+
| Read Destination IP      |
+-------------+-------------+
              |
              v
+---------------------------+
| Consult Routing Table     |
+-------------+-------------+
              |
              v
+---------------------------+
| Select Best Matching     |
| Route                     |
+-------------+-------------+
              |
              v
+---------------------------+
| Forward Packet            |
+---------------------------+
```

### 3.3 Longest Prefix Match

Routers generally select the most specific matching route.

For example:

```text
192.168.0.0/16
192.168.10.0/24
192.168.10.128/25
```

A destination inside `192.168.10.128/25` matches all three ranges.

The `/25` route is more specific and therefore takes precedence.

### 3.4 Routing vs. Switching

| Feature | Switching | Routing |
|---|---|---|
| Primary Layer | Layer 2 | Layer 3 |
| Main Address | MAC | IP |
| Primary Purpose | Forward frames within a network | Forward packets between networks |
| Typical Device | Switch | Router |

---

## 4. What Is Pivoting?

Pivoting is a technique in which an authorized assessment uses an intermediate system or network position to communicate with another reachable network.

The intermediate system is often called a pivot host.

### 4.1 Basic Concept

Consider this fictional network:

```text
+-------------------+
| Assessment System |
| 192.168.10.50     |
+---------+---------+
          |
          |
          v
+-------------------+
| Authorized Lab    |
| Pivot Host        |
| 192.168.10.100    |
| 10.10.20.10       |
+---------+---------+
          |
          |
          v
+-------------------+
| Isolated Lab      |
| 10.10.20.0/24     |
+-------------------+
```

The assessment system and the isolated lab network do not necessarily share a directly connected network.

The pivot host has network connectivity to both sides.

This makes it an important point in understanding the lab's network topology.

### 4.2 Why Pivoting Is Studied

Pivoting concepts help security professionals understand:

- Network reachability.
- Segmentation boundaries.
- Trust relationships.
- Firewall policies.
- Internal network exposure.
- Monitoring opportunities.
- Potential paths through complex infrastructure.

### 4.3 Pivot Host Requirements

A system may be considered a possible pivot point when it has:

- An authorized assessment context.
- Network interfaces connected to relevant segments.
- Appropriate routing or forwarding capabilities.
- Reachability to the systems under review.
- A documented and approved testing scope.

A host with multiple network interfaces is not automatically an authorized pivot point.

---

## 5. Pivoting and Metasploit Architecture

Metasploit provides features for managing sessions and network routes.

These concepts are related but serve different purposes.

### 5.1 Session

A session represents an established interaction with a target or controlled environment.

Metasploit sessions may include different session types.

Examples include:

- Shell sessions.
- Meterpreter sessions.

A session provides an interaction context, but it does not automatically grant access to every network connected to the host.

### 5.2 Route

A route describes how traffic associated with a destination network should be directed.

Metasploit has a routing subsystem that can associate a network route with an available session.

Conceptually:

```text
Metasploit
    |
    |
    v
Session
    |
    |
    v
Authorized Pivot Host
    |
    |
    v
Reachable Lab Network
```

### 5.3 Routing and Session Relationship

| Component | Responsibility |
|---|---|
| Session | Provides an interaction channel |
| Pivot Host | Represents an intermediate network position |
| Route | Describes a destination network path |
| Target Network | The network being assessed |
| Assessment Scope | Defines which destinations are authorized |

### 5.4 Important Distinction

A route in Metasploit does not automatically modify the operating system's routing table.

Metasploit maintains its own routing information for supported framework operations.

Operating-system routes and Metasploit routes are separate concepts.

---

## 6. Network Interfaces and Reachability

Understanding interfaces is essential when reviewing network topology.

A host may have multiple interfaces.

Example:

```text
Interface: eth0
Address: 192.168.10.100/24

Interface: eth1
Address: 10.10.20.10/24
```

This host is connected to two different IP networks.

### 6.1 Inspecting Local Network Information

On Linux:

```bash
ip address
```

Display routing information:

```bash
ip route
```

On Windows:

```powershell
ipconfig /all
```

Display routing information:

```powershell
route print
```

These commands inspect local network configuration.

### 6.2 Understanding Reachability

Reachability describes whether communication with a destination is possible.

A destination may be unreachable because of:

- Missing routes.
- Firewall restrictions.
- Network segmentation.
- Interface problems.
- Incorrect addressing.
- Service availability.
- Host-level security controls.

### 6.3 ICMP Is Not the Entire Story

A failed ping does not necessarily mean that a host is offline.

Possible explanations include:

- ICMP filtering.
- Firewall rules.
- Host configuration.
- Network device policies.

Similarly, a successful ping does not prove that a particular application service is available.

---

## 7. Metasploit Routing Concepts

Metasploit's routing capabilities help organize traffic paths within supported framework operations.

This section explains the relevant concepts without providing instructions for extending access through unauthorized systems.

### 7.1 Route Entries

A route entry associates a destination network with a routing context.

Conceptual example:

```text
Destination Network: 10.10.20.0/24
Associated Context: Authorized Lab Session
Purpose: Documented Lab Reachability
```

This is an illustrative record, not a command.

### 7.2 Route Information

When reviewing a route, consider:

- Destination network.
- Network prefix.
- Associated session.
- Assessment workspace.
- Authorization scope.
- Expected reachability.
- Route lifetime.

### 7.3 Route Overlap

Overlapping networks can create ambiguous or unexpected routing behavior.

Example:

```text
10.10.0.0/16
10.10.20.0/24
10.10.20.128/25
```

The most specific route generally takes precedence.

### 7.4 Route Management Considerations

Before making any routing changes in an authorized lab:

1. Document the existing topology.
2. Identify the correct assessment workspace.
3. Confirm the approved destination ranges.
4. Identify the relevant network interfaces.
5. Understand the intended routing context.
6. Record the change.
7. Verify that the change remains within scope.
8. Remove temporary lab configuration after the exercise.

---

## 8. Pivoting Risks and Security Boundaries

Pivoting can change which systems are reachable during an assessment.

This makes scope management especially important.

### 8.1 Scope Expansion Risk

Suppose an assessment authorizes:

```text
192.168.10.0/24
```

An intermediate system also has connectivity to:

```text
10.10.20.0/24
```

The existence of that connection does not mean the second network is authorized for testing.

Reachability is not permission.

### 8.2 Trust Boundaries

A trust boundary separates systems or environments with different security assumptions.

Examples:

- User network to server network.
- Corporate network to guest network.
- Production environment to development environment.
- Internal infrastructure to cloud services.

### 8.3 Common Pivoting Risks

| Risk | Description |
|---|---|
| Scope violation | Reaching an unauthorized network |
| Excessive access | Using more privileges than necessary |
| Service disruption | Unexpected impact on network systems |
| Data exposure | Accessing information outside the approved scope |
| Poor documentation | Losing track of the communication path |
| Persistence risk | Leaving temporary access or configuration behind |
| Monitoring gaps | Failing to identify unusual network paths |

### 8.4 Safe Assessment Principles

- Use explicitly approved network ranges.
- Avoid accessing unrelated systems.
- Do not bypass scope restrictions.
- Coordinate potentially disruptive testing.
- Keep a record of temporary configuration.
- Remove temporary changes after testing.
- Report unexpected network exposure.

---

## 9. Defensive Detection of Pivoting Activity

Defenders should understand how unauthorized network paths may appear in logs and network telemetry.

### 9.1 Potential Indicators

Security monitoring may identify:

- Unexpected connections between network zones.
- New communication paths.
- Unusual outbound connections.
- Unexpected use of remote administration services.
- Abnormal traffic volumes.
- Unexpected access to restricted subnets.
- Unusual host-to-host communication.

No single indicator proves malicious activity.

Events must be investigated in context.

### 9.2 Monitoring Sources

| Source | Useful Information |
|---|---|
| Firewall Logs | Allowed and denied network connections |
| Network Flow Records | Communication patterns |
| Endpoint Telemetry | Process and connection activity |
| Router Logs | Routing changes and network events |
| Authentication Logs | Account usage and access context |
| IDS/IPS | Suspicious network patterns |
| SIEM | Correlated security events |

### 9.3 Network Segmentation Validation

Defensive teams should periodically verify:

- Which network zones can communicate.
- Which services are permitted.
- Whether administrative access is restricted.
- Whether firewall rules match documented policies.
- Whether unexpected routes exist.
- Whether monitoring covers important boundaries.

### 9.4 Defensive Response

When unexpected cross-network communication is detected:

1. Identify the source system.
2. Identify the destination system.
3. Determine the associated network zones.
4. Review firewall and endpoint logs.
5. Verify whether the communication is approved.
6. Assess potential impact.
7. Escalate according to incident procedures.

---

## 10. Safe Practical Lab: Network Topology Analysis

### Lab Objective

Understand network segmentation, interfaces, routes, and pivot-host concepts using a fictional topology.

No exploitation, credential access, or unauthorized network traversal is required.

### Lab Topology

```text
+----------------------+
| Analyst Workstation  |
| 192.168.10.50/24     |
+----------+-----------+
           |
           |
           v
+----------------------+
| Lab Router            |
| 192.168.10.1          |
+----------+-----------+
           |
           |
           v
+----------------------+
| Lab Pivot Host        |
|                      |
| eth0: 192.168.10.100  |
| eth1: 10.10.20.10     |
+----------+-----------+
           |
           |
           v
+----------------------+
| Isolated Lab Network  |
| 10.10.20.0/24         |
+----------------------+
```

### Exercise 1: Identify Network Segments

Complete the table:

| Network | Purpose |
|---|---|
| 192.168.10.0/24 | Analyst network |
| 10.10.20.0/24 | Isolated lab network |

Questions:

- How many IP networks are represented?
- Which system has interfaces in both networks?
- Why is the pivot host important to the topology?

### Exercise 2: Calculate Network Information

For `192.168.10.0/24`, identify:

- Network address.
- Subnet mask.
- Broadcast address.
- Usable host range.

Repeat for `10.10.20.0/24`.

### Exercise 3: Inspect Local Configuration

On an isolated Linux training machine, inspect local network configuration:

```bash
ip address
```

Then inspect the local routing table:

```bash
ip route
```

On Windows:

```powershell
ipconfig /all
route print
```

Record the interfaces and routes visible on your own lab machine.

Do not add routes to networks outside the exercise.

### Exercise 4: Analyze the Pivot Host

Answer:

1. Which interfaces connect the pivot host to the two networks?
2. Does having two interfaces automatically authorize access to both networks?
3. What additional routing or forwarding conditions may be necessary?
4. Why should the assessment scope be checked before any testing?

### Exercise 5: Review Security Boundaries

Imagine the organization permits testing only on:

```text
192.168.10.0/24
```

The isolated network is:

```text
10.10.20.0/24
```

Answer:

- Is the isolated network automatically in scope?
- What should the analyst do before assessing it?
- Why is network reachability different from authorization?

### Exercise 6: Create a Network Assessment Note

Use this template:

```text
Assessment:
Network Segmentation Lab

Observation:
Two IP networks are represented in the
training topology.

Analyst Network:
192.168.10.0/24

Isolated Network:
10.10.20.0/24

Intermediate System:
LAB-PIVOT-01

Security Boundary:
The isolated network requires separate
authorization.

Evidence:
LAB-NET-2026-E01

Conclusion:
Network reachability and assessment
authorization must be evaluated separately.
```

---

## 11. Troubleshooting

### Problem 1: A Network Is Unreachable

Possible causes:

- Missing route.
- Incorrect subnet configuration.
- Interface is down.
- Firewall restrictions.
- Incorrect gateway.
- Network isolation.

Recommended approach:

1. Inspect interface configuration.
2. Review the local routing table.
3. Confirm the destination network.
4. Review approved firewall policies.
5. Check whether the destination is within scope.

### Problem 2: A Route Does Not Behave as Expected

Possible causes:

- Incorrect destination prefix.
- Overlapping routes.
- Wrong routing context.
- Missing or unavailable session.
- Network changes.

Recommended approach:

- Review the route definition.
- Check the associated session context.
- Compare the destination against the network prefix.
- Verify the expected path in the lab topology.
- Document any configuration changes.

### Problem 3: A Host Responds to Ping but Its Service Is Unavailable

Possible causes:

- The application service is stopped.
- The service uses a different port.
- A firewall blocks application traffic.
- The service is bound to another interface.

Recommended approach:

- Distinguish host reachability from service availability.
- Review authorized service information.
- Check local service status when permitted.
- Avoid assuming that ICMP availability proves application availability.

### Problem 4: Unexpected Network Communication Appears

Possible causes:

- Incorrect routing.
- Unintended forwarding.
- Misconfigured firewall policies.
- An unexpected network connection.

Recommended approach:

- Stop unnecessary testing.
- Identify the communication path.
- Compare it against the approved scope.
- Review network security controls.
- Escalate unexpected access.

### Problem 5: Metasploit Session Context Is Unavailable

Possible causes:

- Session ended.
- Target disconnected.
- Network interruption.
- Framework state changed.

Recommended approach:

- Review the session's documented status.
- Check the assessment logs.
- Confirm that the lab environment is running.
- Do not assume a previously available route remains usable.

---

## 12. Common Misconceptions

### Misconception 1: Pivoting and Routing Are Identical

**Reality:** Routing determines network paths. Pivoting describes using an intermediate system or network position to reach another network.

### Misconception 2: Every Multi-Homed Host Is a Pivot Host

**Reality:** Multiple interfaces alone do not establish the required forwarding, routing, or authorization conditions.

### Misconception 3: A Metasploit Route Changes the Operating System Routing Table

**Reality:** Metasploit maintains its own routing information for supported framework operations.

### Misconception 4: A Successful Ping Proves Service Availability

**Reality:** ICMP reachability and application availability are different.

### Misconception 5: Reachable Networks Are Automatically in Scope

**Reality:** Authorization is defined by the assessment agreement, not by network connectivity.

### Misconception 6: Pivoting Always Requires Exploitation

**Reality:** Pivoting is a broader networking concept. Understanding topology and routing does not require exploitation.

### Misconception 7: Network Segmentation Guarantees Security

**Reality:** Segmentation is a security control, but incorrect rules and configurations may weaken it.

---

## 13. Knowledge Check

### Question 1

What is network segmentation?

A. Combining every network into one  
B. Dividing a network into smaller logical or physical sections  
C. Disabling all routers  
D. Removing IP addresses

### Question 2

What is the primary responsibility of a router?

A. Store passwords  
B. Forward packets between networks  
C. Manage user accounts  
D. Encrypt every application

### Question 3

What does a routing table contain?

A. Information about reachable networks and paths  
B. Application passwords  
C. User interface settings  
D. Database records

### Question 4

What is a pivot host?

A. A system or network position used as an intermediate point for authorized communication  
B. A firewall rule  
C. A DNS record  
D. A database server

### Question 5

What is a Metasploit session?

A. An established interaction context  
B. A subnet mask  
C. A routing protocol  
D. A VLAN identifier

### Question 6

Does a Metasploit route automatically change the operating system routing table?

A. Yes  
B. No  
C. Only on Windows  
D. Only on Linux

### Question 7

What does `/24` represent in an IPv4 network prefix?

A. 24 hosts  
B. 24 bits used for the network prefix  
C. 24 routers  
D. 24 VLANs

### Question 8

Does network reachability imply authorization?

A. Yes  
B. No  
C. Only in internal networks  
D. Only when a router permits traffic

### Question 9

Which source can help defenders investigate unexpected cross-network communication?

A. Firewall logs  
B. Desktop wallpaper  
C. Keyboard layout  
D. Browser bookmarks

### Question 10

What should an analyst do when a reachable network is outside the approved scope?

A. Assess it immediately  
B. Expand access without notification  
C. Obtain the necessary authorization before testing  
D. Ignore the scope document

---

## 14. Answer Key

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | B | Segmentation divides networks into smaller sections. |
| 2 | B | Routers forward packets between networks. |
| 3 | A | Routing tables describe available network paths. |
| 4 | A | A pivot host is an intermediate network position. |
| 5 | A | A session represents an established interaction context. |
| 6 | B | Metasploit routing and operating-system routing are separate. |
| 7 | B | `/24` represents a 24-bit network prefix. |
| 8 | B | Connectivity does not grant permission. |
| 9 | A | Firewall logs provide information about network communication. |
| 10 | C | Testing requires explicit authorization. |

### Score Guide

| Score | Assessment |
|---|---|
| 9–10 | Excellent understanding |
| 7–8 | Good understanding |
| 5–6 | Review important concepts |
| 0–4 | Revisit the lesson |

---

## 15. Best Practices

1. Understand the network topology before assessment activities.
2. Document all authorized network ranges.
3. Distinguish VLANs from IP subnets.
4. Understand the difference between routing and switching.
5. Review interfaces and routing information carefully.
6. Keep Metasploit routes separate from operating-system routes in your mental model.
7. Associate network observations with the correct assessment workspace.
8. Treat every network boundary as a security control.
9. Never assume that reachable systems are authorized targets.
10. Monitor unexpected cross-network communication.
11. Document temporary lab configuration.
12. Remove temporary changes after the exercise.
13. Avoid unnecessary service disruption.
14. Preserve evidence and assessment notes.
15. Escalate unexpected network exposure.

---

## 16. Key Takeaways

- Network segmentation separates systems into distinct network zones.
- Routing determines how packets reach destination networks.
- VLANs and subnets are related but different concepts.
- Pivoting uses an intermediate network position to reach another network.
- A pivot host may have connectivity to multiple networks.
- Metasploit supports session-associated routing concepts.
- Metasploit routes are distinct from operating-system routing tables.
- Network reachability does not imply authorization.
- Firewall rules and trust boundaries are important security controls.
- Defensive teams should monitor unexpected cross-network communication.
- Network topology documentation improves assessment accuracy.
- Safe pivoting education begins with routing fundamentals and scope awareness.

---

## 17. What's Next?

In the next lesson, we will study **Resource Scripts**.

We will cover:

- What Metasploit resource scripts are.
- How automation fits into security assessments.
- Script structure and organization.
- Reproducible workflows.
- Safe automation principles.
- Lab organization.
- Error handling.
- Logging and documentation.
- Defensive and operational considerations.

**Next Lesson:** `22 - Resource Scripts`

---

## 18. References

### Official Metasploit Documentation

- Metasploit Documentation: https://docs.metasploit.com/
- Metasploit Framework GitHub: https://github.com/rapid7/metasploit-framework

### Networking Fundamentals

- RFC 1918 - Address Allocation for Private Internets: https://www.rfc-editor.org/rfc/rfc1918
- RFC 4632 - Classless Inter-domain Routing (CIDR): https://www.rfc-editor.org/rfc/rfc4632
- Cisco Networking Documentation: https://www.cisco.com/

### Defensive Security

- NIST Cybersecurity Framework: https://www.nist.gov/cyberframework
- MITRE ATT&CK: https://attack.mitre.org/
- CISA: https://www.cisa.gov/

### Learning Recommendations

To strengthen your understanding:

1. Practice IPv4 subnetting.
2. Learn how routing tables work.
3. Understand VLANs and network segmentation.
4. Study firewall policies.
5. Learn the difference between host reachability and service availability.
6. Draw network topology diagrams.
7. Practice with isolated virtual networks.
8. Keep assessment scope and authorization documentation current.

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
