
# 08 - Auxiliary Modules

## 1. Introduction

Auxiliary Modules are an important part of the Metasploit Framework.

Unlike exploit modules, Auxiliary Modules are generally designed to perform supporting security assessment tasks without directly exploiting a vulnerability.

They are commonly used for:

- Information gathering.
- Network service discovery.
- Port scanning.
- Service identification.
- Protocol interaction.
- Vulnerability detection.
- Security configuration checks.
- Network enumeration.

Auxiliary Modules help penetration testers understand the attack surface of an authorized target environment before deciding which assessment techniques to use.

## 2. Learning Objectives

By the end of this lesson, you will be able to:

- Understand the purpose of Auxiliary Modules.
- Identify Auxiliary Module categories.
- Search for Auxiliary Modules.
- Inspect module information.
- Configure module options.
- Understand scanner modules.
- Use service-specific enumeration modules.
- Interpret module output.
- Understand the limitations of automated scanning.
- Follow a structured auxiliary assessment workflow.

## 3. What Are Auxiliary Modules?

Auxiliary Modules are Metasploit components designed to perform tasks that support security assessments.

They are located in the following module category:

```text
modules/auxiliary/
```

Common tasks include:

| Task | Description |
|---|---|
| Scanning | Discover open ports and services |
| Enumeration | Collect information about exposed services |
| Information Gathering | Identify systems and technologies |
| Service Analysis | Interact with network services |
| Vulnerability Detection | Check for known security weaknesses |
| Administration | Perform supporting administrative tasks |

Auxiliary Modules do not necessarily require an exploit or payload.

Their primary purpose is to collect information, interact with services, and support the assessment process.

## 4. Auxiliary Module Categories

Auxiliary Modules are organized into different functional categories.

Common directory categories include:

| Category | Purpose |
|---|---|
| `admin/` | Administrative operations and checks |
| `analyze/` | Analysis-related functionality |
| `client/` | Client-side interaction modules |
| `cloud/` | Cloud-related assessment functionality |
| `dos/` | Denial-of-service testing |
| `fuzzers/` | Fuzzing and input testing |
| `gather/` | Information collection |
| `scanner/` | Network and service scanning |
| `server/` | Server-side supporting modules |
| `sniffer/` | Network traffic capture functionality |
| `spoof/` | Spoofing-related functionality |
| `sqli/` | SQL injection-related supporting modules |

**Note:** Available categories and modules can vary between Metasploit versions.

Some module categories contain potentially disruptive functionality. Denial-of-service, fuzzing, spoofing, and similar tests must only be performed in explicitly authorized environments.

## 5. Searching for Auxiliary Modules

Metasploit provides the `search` command to locate modules.

### 5.1 Basic Search

```bash
search auxiliary
```

This searches for modules matching the term.

### 5.2 Searching by Service

Examples:

```bash
search type:auxiliary name:ssh
search type:auxiliary name:ftp
search type:auxiliary name:smb
search type:auxiliary name:http
```

These searches help identify modules associated with particular services.

### 5.3 Searching by Module Category

```bash
search type:auxiliary
```

You can also search for specific functionality:

```bash
search scanner
search gather
search auxiliary scanner
```

Search results depend on the installed module database and Metasploit version.

## 6. Selecting an Auxiliary Module

Once you identify a suitable module, select it with `use`.

Example:

```bash
use auxiliary/scanner/portscan/tcp
```

The console prompt changes to indicate the selected module.

To inspect the module:

```bash
info
```

To display its available configuration:

```bash
show options
```

To inspect additional configuration parameters:

```bash
show advanced
```

Always understand a module's purpose and configuration before using it.

## 7. Understanding Scanner Modules

Scanner modules are among the most commonly used Auxiliary Modules.

They help identify exposed services and gather information about network systems.

Common scanner tasks include:

- TCP port scanning.
- Service detection.
- SSH enumeration.
- FTP enumeration.
- SMB enumeration.
- HTTP service analysis.
- Database service discovery.

Scanner modules are located in paths such as:

```text
auxiliary/scanner/
```

### 7.1 TCP Port Scanner

Example module:

```bash
auxiliary/scanner/portscan/tcp
```

This module performs TCP port scanning.

Select it:

```bash
use auxiliary/scanner/portscan/tcp
```

Inspect its configuration:

```bash
show options
```

Common options may include:

| Option | Description |
|---|---|
| `RHOSTS` | Target host or host range |
| `PORTS` | Ports to scan |
| `THREADS` | Number of concurrent threads |
| `CONCURRENCY` | Concurrent connection handling, where supported |

Exact options depend on the installed module version.

### 7.2 Service Enumeration

Some Auxiliary Modules identify information about services running on a target.

Examples of service categories include:

- SSH.
- FTP.
- SMB.
- HTTP.
- SMTP.
- Database services.

Service enumeration can help identify:

- Service versions.
- Available protocols.
- Server configuration.
- Authentication requirements.
- Exposed functionality.

Do not assume that every scanner provides complete or accurate service identification.

## 8. Working with Information Gathering Modules

Information gathering modules collect details about systems and services.

They may help answer questions such as:

- Which services are exposed?
- Which software versions are running?
- What information does a service disclose?
- Which protocols are supported?
- Are there visible configuration weaknesses?

Information gathering is an important stage of a penetration test.

The results can guide further manual investigation.

### 8.1 Example Search

```bash
search type:auxiliary name:enum
```

Review the results and select a module whose purpose matches your authorized assessment.

### 8.2 Inspecting the Module

```bash
info
show options
```

Read the module description and determine what information it collects.

## 9. Auxiliary Modules vs Exploit Modules

Understanding the difference between these module types is essential.

| Feature | Auxiliary Module | Exploit Module |
|---|---|---|
| Primary purpose | Supporting assessment tasks | Triggering a vulnerability |
| Information gathering | Common | Not the primary purpose |
| Exploitation | Generally not required | Core functionality |
| Payload requirement | Usually not required | Depends on the exploit |
| Typical use | Scanning and enumeration | Vulnerability exploitation |

An Auxiliary Module may identify a potential vulnerability, but that does not automatically prove that the vulnerability can be exploited.

Validation requires appropriate technical investigation.

## 10. Understanding Module Output

After a module performs its task, Metasploit displays output in the console.

Common output indicators include:

| Indicator | Typical meaning |
|---|---|
| `[+]` | Positive result or successful check |
| `[-]` | Negative result or unsuccessful check |
| `[*]` | Informational or progress message |
| `[!]` | Warning or important notice |

The exact meaning depends on the module.

### 10.1 Interpreting Results

When reviewing scanner output, consider:

1. What was actually tested?
2. Which target and port were involved?
3. Was the service reachable?
4. Does the output identify a version or configuration?
5. Is the result conclusive or only indicative?
6. Does the result require manual verification?

Never treat every positive scanner result as a confirmed vulnerability.

## 11. Auxiliary Module Configuration Workflow

Before using an Auxiliary Module, follow a consistent process.

```text
Start msfconsole
      |
      v
Search for an Auxiliary Module
      |
      v
Review Search Results
      |
      v
Select the Module
      |
      v
Read Module Information
      |
      v
Inspect Available Options
      |
      v
Configure Authorized Lab Targets
      |
      v
Verify Configuration
      |
      v
Perform the Approved Assessment
      |
      v
Analyze and Document Results
```

Useful commands:

```bash
search type:auxiliary
use <module_path>
info
show options
show advanced
show missing
```

## 12. Practical Lab - Auxiliary Module Discovery

### Lab Objective

Learn how to search for, select, and inspect Auxiliary Modules without executing a scan.

### Step 1 - Start Metasploit

```bash
msfconsole
```

### Step 2 - Search for Auxiliary Modules

```bash
search type:auxiliary
```

Review the results.

### Step 3 - Search for a TCP Scanner

```bash
search auxiliary/scanner/portscan/tcp
```

### Step 4 - Select the Module

```bash
use auxiliary/scanner/portscan/tcp
```

### Step 5 - Read Module Information

```bash
info
```

Identify:

- Module name.
- Module description.
- Available references.
- Supported options.

### Step 6 - Inspect Configuration

```bash
show options
```

Identify the required and optional parameters.

### Step 7 - Inspect Advanced Options

```bash
show advanced
```

Review the additional configuration parameters.

### Step 8 - Check Missing Options

```bash
show missing
```

Understand which required values would need to be configured before execution.

### Step 9 - Exit the Console

```bash
exit
```

**Lab Safety:** This exercise focuses on module discovery and inspection. No scanning or exploitation is required.

## 13. Common Mistakes

### 13.1 Confusing Auxiliary and Exploit Modules

**Problem:** Assuming every Auxiliary Module exploits vulnerabilities.

**Solution:** Read the module description and understand its intended function.

### 13.2 Selecting the Wrong Module

**Problem:** Choosing a module that does not match the target service or assessment objective.

**Solution:**

```bash
search type:auxiliary name:<service>
info
```

### 13.3 Ignoring Required Options

**Problem:** A module cannot perform its intended task because required parameters are missing.

**Solution:**

```bash
show options
show missing
```

### 13.4 Misinterpreting Scanner Results

**Problem:** Treating a scanner result as definitive proof of a vulnerability.

**Solution:** Validate findings using independent evidence and appropriate manual testing.

### 13.5 Running Disruptive Modules

**Problem:** Using fuzzing, denial-of-service, or other disruptive modules against systems without explicit authorization.

**Solution:** Restrict testing to isolated lab environments or systems covered by written authorization.

## 14. Best Practices

- Understand the purpose of every module before using it.
- Read module documentation with `info`.
- Inspect all required options.
- Use the least disruptive assessment method.
- Start with information gathering before exploitation.
- Verify scanner findings manually.
- Record relevant output and observations.
- Avoid unnecessary network traffic.
- Do not assume module results are always accurate.
- Never scan or test systems without authorization.

## 15. Summary

In this lesson, you learned:

- What Auxiliary Modules are.
- How Auxiliary Modules are organized.
- How to search for modules.
- How to select and inspect modules.
- How scanner modules support security assessments.
- How information gathering modules work.
- The difference between Auxiliary and Exploit Modules.
- How to interpret module output.
- How to follow a structured auxiliary assessment workflow.

Auxiliary Modules provide essential capabilities for discovering and understanding an environment before deeper security testing.

## Next Lesson

**09 - Exploit Modules**

In the next lesson, you will explore Exploit Modules, understand their structure, learn how they interact with vulnerabilities, and examine the exploitation workflow in Metasploit.

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>