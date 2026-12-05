
# 13 - Target Configuration

## 1. Introduction

Target configuration is an important part of a structured penetration testing workflow.

Before selecting or evaluating a Metasploit module, a security professional must understand the target environment.

Incorrect target information can lead to:

- Incompatible module selection.
- Incorrect platform assumptions.
- Failed security assessments.
- Misleading test results.
- Unnecessary system disruption.
- Inaccurate vulnerability conclusions.

Metasploit provides several mechanisms for configuring target-related information. These mechanisms vary depending on the selected module.

This lesson explains how to identify target characteristics, understand module compatibility, inspect target-related options, and organize target information safely.

All practical exercises in this lesson use controlled lab systems and information inspection. Do not perform exploitation against systems without explicit authorization.

### Learning Objectives

By the end of this lesson, you will be able to:

- Explain the purpose of target configuration.
- Identify important target characteristics.
- Understand the difference between an IP address, hostname, and service endpoint.
- Distinguish operating system and architecture information.
- Understand service discovery and version identification.
- Inspect target-related Metasploit options.
- Understand the relationship between module compatibility and target configuration.
- Avoid common target configuration mistakes.
- Document target information in a structured format.

---

## 2. Understanding a Target

### 2.1 What Is a Target?

In penetration testing, a target is an authorized system, application, service, or network component included in the assessment scope.

Examples include:

- A web application.
- A Linux server.
- A Windows workstation.
- A database server.
- A network service.
- A virtual machine in a training lab.

A target is not necessarily a single IP address.

A web application, for example, may use:

- A hostname.
- A web server.
- A reverse proxy.
- An application server.
- A database server.
- Multiple backend services.

Understanding the target's structure is important before configuring a security assessment.

### 2.2 Target Information Categories

Target information can be divided into several categories.

| Category | Examples |
|---|---|
| Network | IP address, subnet, hostname |
| Operating System | Windows, Linux, macOS |
| Architecture | x86, x64, ARM |
| Services | HTTP, SSH, SMB, FTP |
| Service Versions | Software name and version |
| Application | Framework, application type |
| Authentication | Authentication mechanism |
| Scope | Authorized hosts and services |

Not every assessment requires every category.

The information collected should match the assessment objective.

---

## 3. IP Addresses and Hostnames

### 3.1 IP Address

An IP address identifies a network interface or endpoint within an IP network.

Two major IP versions are:

- IPv4.
- IPv6.

Example IPv4 address:

```text
192.168.56.101
```

Example IPv6 address:

```text
2001:db8::101
```

The IPv4 address above is an example from a private lab network.

### 3.2 Hostname

A hostname is a human-readable name associated with a system.

Example:

```text
lab-web01.local
```

Hostnames may be resolved through DNS or other name-resolution mechanisms.

A hostname and an IP address are related, but they are not interchangeable in every context.

A single hostname may resolve to multiple addresses. Multiple hostnames may also point to the same address.

### 3.3 Why Hostnames Matter

Some applications rely on hostnames to identify the requested service.

For example, virtual hosting allows multiple websites to operate on the same server.

In these environments, connecting to an IP address alone may not identify the intended application.

### 3.4 Target Identification Checklist

Before configuring a target, record:

- Target IP address.
- Target hostname.
- IP version.
- Network location.
- Authorized scope.
- Relevant service endpoint.

---

## 4. Operating System Identification

Operating system identification helps determine which modules and assessment methods are compatible with a target.

### 4.1 Common Operating System Families

| Operating System Family | Examples |
|---|---|
| Windows | Windows 10, Windows 11, Windows Server |
| Linux | Ubuntu, Debian, Fedora, RHEL |
| macOS | macOS desktop systems |
| BSD | FreeBSD, OpenBSD |

### 4.2 Why OS Identification Matters

A module designed for a specific operating system may depend on:

- Operating system APIs.
- System libraries.
- File system behavior.
- Process architecture.
- Service implementation.
- Version-specific behavior.

Selecting an incompatible platform can lead to incorrect results.

### 4.3 OS Identification Is Not Always Exact

Network observations do not always provide definitive operating system information.

Possible reasons include:

- Firewalls modifying network behavior.
- Proxies hiding the original system.
- Virtualization.
- Customized operating systems.
- Similar network-stack characteristics.

Treat operating system identification as an evidence-based assessment rather than an unquestionable fact.

### 4.4 Confidence Levels

A useful documentation approach is to assign confidence levels.

| Confidence | Meaning |
|---|---|
| High | Confirmed through reliable system information |
| Medium | Supported by multiple observations |
| Low | Based on limited indirect evidence |
| Unknown | Insufficient information |

---

## 5. Architecture Identification

Architecture is another important compatibility property.

### 5.1 Common Architectures

| Architecture | Description |
|---|---|
| x86 | 32-bit Intel-compatible architecture |
| x64 | 64-bit x86 architecture |
| ARM | ARM instruction-set family |
| ARM64 | 64-bit ARM architecture |

### 5.2 Operating System vs. Architecture

Operating system and architecture are separate properties.

For example:

```text
Operating System: Windows
Architecture: x64
```

Another example:

```text
Operating System: Linux
Architecture: ARM64
```

Knowing the operating system does not automatically identify the architecture.

### 5.3 Why Architecture Matters

Architecture may affect:

- Binary compatibility.
- Instruction sets.
- Memory layout.
- Calling conventions.
- Available system libraries.
- Module and payload compatibility.

Always verify architecture when it is relevant to the selected module.

---

## 6. Service Identification

A target may expose multiple network services.

Service identification helps determine which applications or protocols are available.

### 6.1 Common Services

| Service | Common Port | Purpose |
|---|---:|---|
| HTTP | 80 | Web communication |
| HTTPS | 443 | Encrypted web communication |
| SSH | 22 | Secure remote administration |
| FTP | 21 | File transfer |
| SMTP | 25 | Email transfer |
| DNS | 53 | Name resolution |
| SMB | 445 | Network file and resource sharing |
| RDP | 3389 | Remote desktop access |
| MySQL | 3306 | Database service |
| PostgreSQL | 5432 | Database service |

These are conventional port assignments, not guarantees.

Services can be configured to use non-standard ports.

### 6.2 Port vs. Service

A port is a transport-layer endpoint identifier.

A service is the application or protocol operating through that endpoint.

For example:

```text
Target: 192.168.56.101
Port: 443
Protocol: TCP
Service: HTTPS
```

A port number alone does not conclusively identify the service.

### 6.3 Service Version Identification

Service version information may help determine:

- Which software is running.
- Whether the software is outdated.
- Whether a known vulnerability may be relevant.
- Which module documentation should be reviewed.

Version identification should be treated carefully.

A reported version may be hidden, modified, incomplete, or misleading.

### 6.4 Service Identification Record

A useful record looks like this:

| Field | Example |
|---|---|
| Host | 192.168.56.101 |
| Port | 443 |
| Protocol | TCP |
| Service | HTTPS |
| Software | Example Web Server |
| Version | 2.x |
| Confidence | Medium |
| Evidence | Authorized service scan |

The values above are illustrative only.

---

## 7. Target Information Collection

Target information should be collected using methods appropriate to the authorized scope.

### 7.1 Passive Information Collection

Passive collection uses information already available without directly probing the target.

Examples:

- Existing documentation.
- Asset inventory.
- Configuration records.
- Approved network diagrams.
- Previously collected logs.
- Authorized system information.

### 7.2 Active Information Collection

Active collection involves interacting with the target.

Examples include:

- Host availability checks.
- Authorized port discovery.
- Service identification.
- Approved version detection.

Active testing should follow the engagement scope and rules of engagement.

### 7.3 Nmap and Target Discovery

Nmap is commonly used for authorized network discovery and service identification.

Example command for a controlled lab:

```bash
nmap -sV 192.168.56.101
```

This requests service and version detection for the specified lab host.

A basic host discovery example:

```bash
nmap -sn 192.168.56.0/24
```

This performs host discovery for the specified private lab subnet.

Only scan networks and systems that are explicitly included in your authorization.

### 7.4 Why Information Quality Matters

Poor target information can produce misleading conclusions.

For example:

- An incorrect hostname may identify the wrong virtual host.
- An outdated version record may lead to an incorrect vulnerability assumption.
- An incorrect architecture may cause compatibility problems.
- An out-of-scope IP address may result in unauthorized testing.

---

## 8. Target Configuration in Metasploit

Metasploit modules use options to define their configuration.

Target-related options vary by module type.

### 8.1 RHOSTS

`RHOSTS` identifies remote target hosts for modules that support this option.

Example format:

```text
RHOSTS = 192.168.56.101
```

Some modules support multiple hosts or ranges.

The accepted syntax depends on the module and Metasploit Framework.

### 8.2 RHOST

`RHOST` is used by some modules to identify a remote host.

Do not assume every module uses the same option naming convention.

### 8.3 RPORT

`RPORT` identifies the remote service port.

Example:

```text
RPORT = 443
```

The correct value depends on the service being assessed.

### 8.4 LHOST

`LHOST` generally identifies a local address used by modules that require a local communication endpoint.

Its exact meaning depends on the selected module and workflow.

A system may have multiple network interfaces, so selecting an address requires understanding the lab network topology.

### 8.5 LPORT

`LPORT` is commonly used to identify a local port associated with a communication endpoint.

It should not be confused with the target's service port.

### 8.6 Important Option Comparison

| Option | General Meaning |
|---|---|
| RHOST | Remote target host |
| RHOSTS | Remote target host or hosts |
| RPORT | Remote target service port |
| LHOST | Local communication address |
| LPORT | Local communication port |

Not every module supports all these options.

Always inspect the selected module.

---

## 9. Inspecting Target Options

Metasploit provides commands for reviewing module configuration.

### 9.1 Start Metasploit

```bash
msfconsole
```

### 9.2 Search for a Module

For example:

```text
search type:auxiliary
```

This searches the auxiliary module category.

The purpose here is to identify a module for safe configuration inspection.

### 9.3 Select a Module

```text
use <module_path>
```

Replace the placeholder with a real module path from the search results.

### 9.4 Display Module Information

```text
info
```

Review the module description, platform information, references, and requirements.

### 9.5 Display Standard Options

```text
show options
```

Identify any target-related fields.

### 9.6 Display Advanced Options

```text
show advanced
```

Review additional settings if available.

### 9.7 Review Missing Options

```text
show missing
```

When supported, this can identify required settings that have not been configured.

### 9.8 Inspecting Configuration Without Execution

For this lesson, the goal is to understand the configuration interface.

Do not execute the selected module.

The inspection process is sufficient to learn how Metasploit presents target-related settings.

---

## 10. Target Selection and Compatibility

Metasploit modules may expose target information in different ways.

### 10.1 Automatic Target Selection

Some modules use automatic target selection.

The module may attempt to determine the appropriate target behavior based on available information.

Automatic selection does not guarantee correctness.

### 10.2 Manual Target Selection

Some modules expose selectable target profiles.

These profiles may represent different:

- Operating system versions.
- Application versions.
- Architectures.
- Software configurations.

The available profiles are module-specific.

### 10.3 Viewing Target Information

Where supported, use:

```text
show targets
```

This displays the target profiles exposed by the selected module.

Not every module has multiple target profiles.

Some modules may not provide this command with meaningful output.

### 10.4 Why Incorrect Target Selection Is Dangerous

Incorrect target selection may cause:

- Incompatible behavior.
- Failed tests.
- Incorrect conclusions.
- Unexpected system impact.

Target selection must be based on reliable information.

---

## 11. Target Configuration Workflow

A structured workflow reduces configuration mistakes.

```text
        Define Assessment Scope
                  |
                  v
         Identify Target Host
                  |
                  v
       Collect Host Information
                  |
                  v
       Identify Operating System
                  |
                  v
       Identify Architecture
                  |
                  v
        Identify Open Services
                  |
                  v
      Review Software Versions
                  |
                  v
       Select Compatible Module
                  |
                  v
        Inspect Module Options
                  |
                  v
        Validate Configuration
                  |
                  v
         Document the Findings
```

### 11.1 Scope Validation

Before any testing, confirm:

- The target is authorized.
- The IP address is in scope.
- The service is included in scope.
- The testing window is valid.
- The permitted testing methods are understood.

### 11.2 Information Validation

Confirm that the collected information is:

- Current.
- Relevant.
- Supported by evidence.
- Appropriate for the assessment objective.

### 11.3 Module Validation

Confirm that:

- The module supports the target platform.
- The module requirements are understood.
- The module options are documented.
- The module is compatible with the installed Framework version.

---

## 12. Practical Lab: Target Information and Metasploit Option Inspection

### Lab Objective

Practice organizing target information and inspecting target-related Metasploit options without executing an exploit or payload.

### Lab Environment

Requirements:

- Metasploit Framework.
- Nmap.
- A private virtual lab network.
- An authorized lab target.

Example lab target:

```text
IP Address: 192.168.56.101
Hostname: lab-target.local
Network: 192.168.56.0/24
```

These values are examples. Replace them with the information from your own isolated lab.

### Step 1: Record the Target

Create a target record:

```text
Target Name: lab-target
IP Address: 192.168.56.101
Hostname: lab-target.local
Scope: Authorized lab
```

### Step 2: Perform Authorized Host Discovery

For a host inside your lab:

```bash
nmap -sn 192.168.56.101
```

Record whether the host appears reachable.

### Step 3: Identify Services

Run:

```bash
nmap -sV 192.168.56.101
```

Record the discovered services and reported versions.

Do not assume that every reported version is definitive.

### Step 4: Document the Results

Create a table:

| Property | Observation |
|---|---|
| IP address | |
| Hostname | |
| Operating system | |
| Architecture | |
| Open ports | |
| Services | |
| Software versions | |
| Confidence | |
| Evidence | |

### Step 5: Start Metasploit

```bash
msfconsole
```

### Step 6: Search for an Auxiliary Module

```text
search type:auxiliary
```

Choose a module suitable for metadata inspection.

### Step 7: Select the Module

```text
use <module_path>
```

Use the exact module path returned by your search.

### Step 8: Inspect Its Information

```text
info
```

Review the module's purpose and compatibility information.

### Step 9: Inspect Its Options

```text
show options
```

Identify whether the module uses:

- RHOST.
- RHOSTS.
- RPORT.
- Other target-related options.

### Step 10: Inspect Target Profiles

Where supported:

```text
show targets
```

Review the available target profiles.

### Step 11: Return to the Main Console

```text
back
```

### Step 12: Compare the Information

Compare the target information collected during the lab with the module's documented requirements.

Answer these questions:

1. Does the module support the identified platform?
2. Does the module require a specific service port?
3. Does the module expose architecture-related information?
4. Are the target details sufficiently reliable?
5. Is there enough evidence to determine compatibility?

### Lab Completion Criteria

You have completed this lab when you can:

- Record target information.
- Identify services and reported versions.
- Distinguish an IP address from a hostname.
- Explain operating system and architecture differences.
- Inspect module target-related options.
- Identify compatibility requirements.
- Document uncertainty and evidence.

**Safety boundary:** This exercise is limited to authorized discovery and configuration inspection. Do not execute exploits, payloads, or modules against systems outside your approved lab scope.

---

## 13. Common Target Configuration Mistakes

### Mistake 1: Using the Wrong IP Address

A tester may configure a target address belonging to a different machine.

Prevention:

Verify the target address against the approved scope and lab inventory.

### Mistake 2: Confusing LHOST and RHOST

These options represent different endpoints.

Prevention:

Understand which system is local and which system is remote in the selected module's context.

### Mistake 3: Assuming Every Module Uses RHOSTS

Different modules may use different option names.

Prevention:

Always inspect the module's standard options.

### Mistake 4: Assuming the Port Identifies the Service

A port may host a non-standard service.

Prevention:

Use appropriate service identification methods and document the evidence.

### Mistake 5: Assuming the Operating System from One Observation

A single network observation may be insufficient.

Prevention:

Use multiple reliable sources and record confidence.

### Mistake 6: Ignoring Architecture

A module may depend on a particular architecture.

Prevention:

Verify architecture whenever it affects compatibility.

### Mistake 7: Using Outdated Version Information

Software may have been updated since the information was collected.

Prevention:

Collect current information within the authorized assessment window.

### Mistake 8: Ignoring Assessment Scope

A technically reachable host is not automatically an authorized target.

Prevention:

Validate scope before interacting with any system.

---

## 14. Troubleshooting

### Problem 1: Target Is Not Reachable

Possible causes:

- Incorrect IP address.
- Virtual machine network misconfiguration.
- Host firewall.
- Network isolation.
- Target system is powered off.

Recommended checks:

- Verify the lab IP address.
- Check the virtual network configuration.
- Confirm the target is running.
- Review firewall settings within the authorized lab.

### Problem 2: Service Is Not Identified

Possible causes:

- Non-standard port.
- Filtered service.
- Incomplete service response.
- Service identification limitations.

Recommended action:

Record the port and protocol without assuming the service identity.

### Problem 3: Module Does Not Show RHOSTS

Possible causes:

- The module uses a different option.
- The module does not require a remote target.
- The module uses a specialized configuration interface.

Recommended action:

Inspect `info` and `show options`.

### Problem 4: Target Profiles Are Not Available

Some modules do not expose selectable target profiles.

Recommended action:

Review the module documentation and its supported configuration options.

### Problem 5: Module Compatibility Is Unclear

Possible causes:

- Incomplete target information.
- Outdated documentation.
- Unsupported platform.
- Unknown architecture.

Recommended action:

Collect additional evidence and avoid making unsupported compatibility assumptions.

---

## 15. Knowledge Check

### Question 1

What is a target in penetration testing?

A. Only an IP address  
B. An authorized system, application, service, or network component  
C. A Metasploit payload  
D. A local terminal  

### Question 2

What is the main difference between an IP address and a hostname?

A. They are always identical  
B. An IP address identifies a network endpoint, while a hostname is a human-readable name  
C. A hostname is always a port number  
D. An IP address identifies an application version  

### Question 3

Which of the following is an operating system?

A. x64  
B. ARM64  
C. Ubuntu  
D. TCP  

### Question 4

Which of the following is an architecture?

A. Windows  
B. Linux  
C. x64  
D. HTTPS  

### Question 5

What does RPORT generally represent?

A. Local IP address  
B. Remote service port  
C. Operating system  
D. Module category  

### Question 6

What does RHOSTS generally identify?

A. Remote target hosts  
B. Local ports  
C. Payload architecture  
D. Session identifiers  

### Question 7

Which command displays standard module options?

A. `info`  
B. `show options`  
C. `sessions -l`  
D. `back`  

### Question 8

Which command displays target profiles when supported?

A. `show targets`  
B. `show payloads`  
C. `jobs`  
D. `route`  

### Question 9

Does an open port conclusively identify the service running on it?

A. Yes  
B. No  

### Question 10

What should be verified before testing a target?

A. Only its operating system  
B. Only its IP address  
C. Authorization and assessment scope  
D. Only its hostname  

---

## 16. Answer Key

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | B | A target can be a system, application, service, or network component. |
| 2 | B | IP addresses and hostnames serve different identification purposes. |
| 3 | C | Ubuntu is a Linux distribution. |
| 4 | C | x64 is an architecture. |
| 5 | B | RPORT generally identifies a remote service port. |
| 6 | A | RHOSTS identifies remote target hosts. |
| 7 | B | `show options` displays standard module options. |
| 8 | A | `show targets` displays supported target profiles when available. |
| 9 | B | Port numbers do not conclusively identify services. |
| 10 | C | Authorization and scope must be confirmed before testing. |

---

## 17. Best Practices

1. Confirm authorization before interacting with a target.
2. Maintain an accurate scope inventory.
3. Record IP addresses and hostnames separately.
4. Identify operating systems using reliable evidence.
5. Verify architecture when relevant.
6. Identify services instead of relying only on port numbers.
7. Treat service version information as evidence, not absolute truth.
8. Inspect module options before configuration.
9. Understand the difference between local and remote options.
10. Verify module compatibility.
11. Document uncertainty and confidence levels.
12. Avoid arbitrary target configuration.
13. Keep assessment records up to date.
14. Use isolated lab environments for learning.
15. Document all significant testing decisions.

---

## 18. Key Takeaways

- Target configuration is a fundamental part of a structured security assessment.
- A target can be a system, application, service, or network component.
- IP addresses and hostnames are different forms of identification.
- Operating system and architecture must be considered separately.
- Service identification provides important compatibility information.
- A port number alone does not prove which service is running.
- Metasploit modules expose different target-related options.
- RHOST, RHOSTS, RPORT, LHOST, and LPORT have different purposes.
- `show options` helps inspect module configuration.
- `show targets` displays target profiles when supported.
- Module compatibility must be verified before an assessment.
- Authorization and scope are more important than technical reachability.

---

## 19. Next Lesson

In the next lesson, we will study:

**14 - Exploit Execution Workflow**

Topics will include:

- Understanding the exploitation workflow.
- Reviewing module requirements.
- Validating target compatibility.
- Understanding the role of payload configuration.
- Pre-execution checks.
- Execution lifecycle concepts.
- Understanding success and failure indicators.
- Safe lab workflow design.
- Documentation and reporting.

---

## 20. References

### Official Metasploit Resources

- Metasploit Framework: https://github.com/rapid7/metasploit-framework
- Metasploit Documentation: https://docs.metasploit.com/
- Rapid7 Metasploit: https://www.rapid7.com/products/metasploit/

### Network Discovery

- Nmap Documentation: https://nmap.org/book/man.html
- Nmap Reference Guide: https://nmap.org/book/man.html

### Security Standards and Guidance

- NIST Cybersecurity Framework: https://www.nist.gov/cyberframework
- NIST Computer Security Resource Center: https://csrc.nist.gov/
- MITRE ATT&CK: https://attack.mitre.org/

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
