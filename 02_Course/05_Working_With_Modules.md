
# 05 - Working With Modules

## 1. Introduction

Metasploit Framework is built around a modular architecture.

Instead of implementing every security assessment operation in a single program, Metasploit separates functionality into independent modules.

Each module is designed to perform a specific task, such as:

- Gathering information.
- Scanning services.
- Validating vulnerabilities.
- Exploiting vulnerabilities.
- Generating payloads.
- Performing post-exploitation operations.
- Encoding payload data.
- Generating NOP sequences.

Understanding modules is essential for using Metasploit effectively.

This lesson explains module categories, naming conventions, metadata, compatibility, options, and the module selection workflow.

### Learning Objectives

After completing this lesson, you will be able to:

- Understand the modular architecture of Metasploit.
- Identify the main module categories.
- Understand module naming conventions.
- Read module metadata.
- Understand module rank.
- Identify supported platforms and architectures.
- Inspect module options.
- Understand module compatibility.
- Select appropriate modules for an assessment.
- Follow a structured module inspection workflow.

---

## 2. What Is a Metasploit Module?

A Metasploit module is an independent component that implements a particular security-related function.

Modules are organized by category and stored in the Framework's module directories.

For example:

```text
modules/
├── auxiliary/
├── encoders/
├── evasion/
├── exploits/
├── nops/
├── payloads/
└── post/
```

Each directory contains modules belonging to a specific category.

### Modular Architecture

```text
                 Metasploit Framework
                          |
          +---------------+---------------+
          |               |               |
          v               v               v
      Auxiliary         Exploit          Post
          |               |               |
          v               v               v
     Information      Vulnerability    Post-Access
      Gathering        Exploitation     Operations

          +---------------+---------------+
                          |
          +---------------+---------------+
          |               |               |
          v               v               v
       Payload         Encoder            NOP
          |               |               |
          v               v               v
      Executable       Data Encoding    NOP Sequence

                          |
                          v
                       Evasion
```

### Why Does Metasploit Use Modules?

The modular architecture provides several advantages:

- Reusability.
- Easier maintenance.
- Separation of responsibilities.
- Extensibility.
- Independent module development.
- Easier testing.
- Flexible assessment workflows.

---

## 3. Main Module Categories

Metasploit Framework includes seven major module categories.

| Module Category | Directory | Primary Purpose |
|---|---|---|
| Auxiliary | `modules/auxiliary/` | Information gathering and other supporting operations. |
| Exploit | `modules/exploits/` | Exploiting security vulnerabilities. |
| Payload | `modules/payloads/` | Defining code executed after successful exploitation or generating standalone payloads. |
| Post | `modules/post/` | Performing operations through an established session. |
| Encoder | `modules/encoders/` | Transforming payload bytes. |
| NOP | `modules/nops/` | Generating no-operation instruction sequences. |
| Evasion | `modules/evasion/` | Supporting payload evasion techniques. |

### 3.1 Auxiliary Modules

Auxiliary modules perform supporting security assessment operations.

They do not normally deliver an exploit payload.

Common use cases include:

- Service discovery.
- Information gathering.
- Protocol enumeration.
- Vulnerability scanning.
- Service analysis.
- Fuzzing.
- Administrative operations.

Example:

```text
auxiliary/scanner/http/title
```

This module retrieves the title information from an HTTP response.

Select it:

```text
msf6 > use auxiliary/scanner/http/title
```

Inspect it:

```text
msf6 auxiliary(scanner/http/title) > info
```

### 3.2 Exploit Modules

Exploit modules attempt to leverage a vulnerability in a target application, service, or operating system.

A successful exploit may allow code execution or another security impact.

Example module path:

```text
exploit/multi/handler
```

The `multi/handler` module is commonly used to handle incoming payload connections.

Important:

An exploit module does not automatically mean that exploitation will succeed.

Success depends on factors such as:

- Target version.
- Vulnerability status.
- Target configuration.
- Platform compatibility.
- Architecture compatibility.
- Exploit reliability.
- Network conditions.

### 3.3 Payload Modules

Payload modules define the code or behavior associated with an exploitation operation.

Depending on the payload, they may establish a session, execute a command, or perform another supported action.

Common payload families include:

| Payload Family | Description |
|---|---|
| Shell | Provides a command shell. |
| Meterpreter | Provides an advanced interactive session. |
| Single | Contains the complete payload in one stage. |
| Stager | Establishes a connection and loads a larger payload. |
| Stage | Contains the larger payload delivered after a stager. |

Payload architecture and behavior are covered in detail in the dedicated Payloads lesson.

### 3.4 Post Modules

Post modules operate after a session has been established.

Common purposes include:

- System information gathering.
- User enumeration.
- Process enumeration.
- Network configuration inspection.
- Security configuration assessment.
- Authorized evidence collection.

Example module path:

```text
post/multi/gather/env
```

Post modules generally require an appropriate active session.

### 3.5 Encoder Modules

Encoder modules transform payload bytes using an encoding algorithm.

Historically, they were particularly useful for handling restricted or problematic bytes in payloads.

Example:

```text
encoder/x86/shikata_ga_nai
```

Important:

Encoding does not guarantee antivirus or endpoint security bypass.

### 3.6 NOP Modules

NOP stands for No Operation.

NOP modules generate sequences of instructions that do not perform meaningful operations.

They have historically been used in certain exploit development techniques, including buffer overflow research.

Example:

```text
nop/x86/single_byte
```

### 3.7 Evasion Modules

Evasion modules provide functionality related to generating payloads designed to avoid certain security detection mechanisms.

Their behavior and effectiveness depend on the target environment and defensive controls.

Evasion techniques must only be evaluated in authorized environments.

---

## 4. Understanding Module Naming Conventions

Metasploit modules follow a structured naming convention.

A module path usually contains:

```text
<category>/<platform-or-purpose>/<technology>/<module-name>
```

The exact structure varies between module categories.

### Example 1

```text
auxiliary/scanner/http/title
```

Breaking it down:

| Component | Meaning |
|---|---|
| `auxiliary` | Module category. |
| `scanner` | Module classification. |
| `http` | Protocol or technology. |
| `title` | Module function. |

### Example 2

```text
exploit/windows/smb/example
```

| Component | Meaning |
|---|---|
| `exploit` | Module category. |
| `windows` | Target platform. |
| `smb` | Technology or service. |
| `example` | Module identifier. |

This is an illustrative path structure, not a claim that a particular module exists.

### Example 3

```text
post/linux/gather/example
```

| Component | Meaning |
|---|---|
| `post` | Post-exploitation category. |
| `linux` | Target platform. |
| `gather` | Operation classification. |
| `example` | Module identifier. |

### Naming Convention Benefits

Module paths help users understand:

- The module category.
- The intended platform.
- The relevant technology.
- The module's general purpose.

However, a module path is only an initial indicator.

Always inspect the module documentation.

---

## 5. Understanding Module Metadata

Module metadata describes the module and its intended behavior.

It helps users determine whether a module is appropriate for a particular assessment.

### Common Metadata Fields

| Metadata | Description |
|---|---|
| Name | Module name. |
| Description | Explanation of module functionality. |
| Author | Module author information. |
| License | Licensing information. |
| References | Related CVEs, advisories, and technical references. |
| Platform | Supported operating system or environment. |
| Architecture | Supported processor architecture. |
| Targets | Supported target configurations, where applicable. |
| Rank | Reliability classification for applicable modules. |
| Options | Configurable module parameters. |
| Notes | Operational characteristics and potential impact. |

### Display Metadata

```text
msf6 > info auxiliary/scanner/http/title
```

### Understanding References

References connect a module to external technical information.

Common reference types include:

- CVE identifiers.
- Security advisories.
- Vendor documentation.
- Research publications.
- Technical vulnerability descriptions.

Example reference:

```text
CVE-2021-44228
```

A reference does not automatically prove that a particular target is vulnerable.

The target must be assessed independently.

### Why Metadata Matters

Before selecting a module, metadata should answer these questions:

1. What does the module do?
2. Which platform does it support?
3. Which architecture does it support?
4. What conditions are required?
5. What options must be configured?
6. What references support its functionality?
7. What operational risks does it introduce?

---

## 6. Understanding Module Rank

Metasploit assigns reliability rankings to applicable modules.

Rank provides an indication of how reliably an exploit is expected to operate.

It is not a guarantee of success.

### Common Rank Levels

| Rank | Meaning |
|---|---|
| Manual | Requires careful manual handling. |
| Low | Low reliability. |
| Average | Average reliability. |
| Normal | Normal reliability. |
| Good | Good reliability. |
| Great | High reliability. |
| Excellent | Very high reliability. |

### Rank Values

The Framework defines these common numeric ranking values:

| Rank | Value |
|---|---:|
| Manual | 0 |
| Low | 100 |
| Average | 200 |
| Normal | 300 |
| Good | 400 |
| Great | 500 |
| Excellent | 600 |

### Important Considerations

A higher rank does not mean:

- The target is vulnerable.
- The module supports every target version.
- The operation is harmless.
- The module is suitable for every environment.
- The operation is guaranteed to succeed.

Rank is one factor in module selection, not the only decision criterion.

---

## 7. Understanding Platform and Architecture

Platform and architecture compatibility are important when selecting modules.

A module designed for one environment may not work in another.

### Platform Examples

| Platform | Description |
|---|---|
| Windows | Microsoft Windows environments. |
| Linux | Linux-based operating systems. |
| OS X | Apple macOS environments. |
| Android | Android operating systems. |
| Unix | Unix-like systems. |
| PHP | PHP-based execution environments. |
| Python | Python-based execution environments. |

The exact platform identifiers supported by Metasploit depend on the module and Framework version.

### Architecture Examples

| Architecture | Description |
|---|---|
| x86 | 32-bit Intel-compatible architecture. |
| x64 | 64-bit x86 architecture. |
| ARM | ARM processor architecture. |
| AARCH64 | 64-bit ARM architecture. |
| MIPS | MIPS processor architecture. |
| PowerPC | PowerPC architecture. |

### Why Architecture Matters

Consider the following situation:

```text
Target Platform: Windows
Target Architecture: x64
```

A module or payload that only supports Linux x86 is not automatically compatible with this target.

### Inspecting Compatibility

```text
msf6 > info <module_path>
```

Look for platform, architecture, and target information.

For exploit modules, inspect available targets where applicable:

```text
msf6 > use <exploit_module>
msf6 exploit(...) > show targets
```

---

## 8. Understanding Target Definitions

Some exploit modules support multiple target configurations.

A target definition can specify characteristics such as:

- Operating system version.
- Application version.
- Architecture.
- Memory layout.
- Exploit-specific configuration.

### Display Available Targets

```text
msf6 exploit(...) > show targets
```

### Inspect the Current Target

```text
msf6 exploit(...) > show options
```

Some modules expose a `TARGET` option.

### Important Note

Selecting the wrong target definition may cause:

- Exploit failure.
- Application instability.
- Unexpected behavior.
- Service disruption.

Target selection should be based on verified technical information, not guesswork.

---

## 9. Understanding Module Options and Datastore

Modules use datastore values to control their behavior.

A datastore is a collection of named configuration values.

There are two important scopes.

### Module Datastore

Configured with:

```text
set <OPTION> <VALUE>
```

Module-level values apply to the selected module.

### Global Datastore

Configured with:

```text
setg <OPTION> <VALUE>
```

Global values can be reused by compatible modules.

### Example

Select a module:

```text
msf6 > use auxiliary/scanner/http/title
```

Inspect its options:

```text
msf6 auxiliary(scanner/http/title) > show options
```

Configure a documentation address:

```text
msf6 auxiliary(scanner/http/title) > set RHOSTS 192.0.2.10
```

Review the configuration:

```text
msf6 auxiliary(scanner/http/title) > show options
```

Remove the configuration:

```text
msf6 auxiliary(scanner/http/title) > unset RHOSTS
```

### Required and Optional Options

| Option Type | Meaning |
|---|---|
| Required | Must be configured before the operation can run. |
| Optional | May use a default value or remain unset. |
| Advanced | Provides additional configuration. |
| Evasion | Controls supported evasion-related behavior. |

The exact option categories depend on the module.

---

## 10. Understanding Module Compatibility

Module compatibility determines whether a module is suitable for a specific environment.

Compatibility is not based on a single field.

It may depend on:

- Operating system.
- Application version.
- Architecture.
- Network protocol.
- Service configuration.
- Authentication requirements.
- Available session type.
- Required module options.
- Framework version.

### Compatibility Checklist

Before selecting a module, review:

```text
[ ] Module category
[ ] Module purpose
[ ] Platform
[ ] Architecture
[ ] Application or service version
[ ] Required options
[ ] Supported targets
[ ] References
[ ] Operational impact
[ ] Authorization and scope
```

### Example Compatibility Analysis

Assume an authorized lab contains:

```text
Operating System: Linux
Architecture: x64
Service: HTTP
Service Port: 8080
```

A suitable module should be evaluated based on:

1. Whether it supports HTTP.
2. Whether it supports the relevant service.
3. Whether its options allow the correct port.
4. Whether the module requires authentication.
5. Whether its operation is safe for the lab.

The fact that a module contains the word `linux` or `http` does not establish full compatibility.

---

## 11. Module Selection Workflow

Choosing the correct module is a structured process.

### Step 1: Define the Assessment Objective

Determine what you want to accomplish.

Examples:

- Identify a running service.
- Gather HTTP information.
- Validate a known vulnerability.
- Inspect an established session.

### Step 2: Search for Relevant Modules

```text
msf6 > search <keyword>
```

### Step 3: Filter by Category

```text
msf6 > search type:auxiliary <keyword>
```

### Step 4: Inspect Candidate Modules

```text
msf6 > info <module_path>
```

### Step 5: Review Compatibility

Check:

- Platform.
- Architecture.
- Application version.
- References.
- Target definitions.

### Step 6: Review Options

```text
msf6 > use <module_path>
msf6 module(...) > show options
```

### Step 7: Review Operational Impact

Check module documentation and notes for possible side effects.

### Step 8: Configure the Module

Only configure values that are appropriate for the authorized assessment environment.

### Step 9: Perform the Authorized Operation

Use only within the defined assessment scope.

### Module Selection Flowchart

```text
       Define Assessment Objective
                  |
                  v
           Search Modules
                  |
                  v
          Identify Candidates
                  |
                  v
           Read Module Info
                  |
                  v
        Check Compatibility
                  |
                  v
          Review Module Options
                  |
                  v
         Assess Operational Risk
                  |
                  v
          Select Appropriate Module
                  |
                  v
          Authorized Assessment
```

---

## 12. Practical Module Inspection Lab

This lab focuses on identifying and inspecting modules.

No exploitation or payload execution is required.

### Lab Environment

| Component | Configuration |
|---|---|
| Operating System | Kali Linux or supported Linux |
| Tool | Metasploit Framework |
| Interface | MSFconsole |
| Target | Not required |
| Objective | Module identification and inspection |

### Exercise 1: Search for Auxiliary Modules

```text
msf6 > search type:auxiliary
```

Observe the available results.

### Exercise 2: Search for HTTP Modules

```text
msf6 > search type:auxiliary http
```

Identify modules related to HTTP.

### Exercise 3: Inspect a Module

```text
msf6 > info auxiliary/scanner/http/title
```

Record:

- Module name.
- Description.
- Author.
- References.
- Available options.

### Exercise 4: Select the Module

```text
msf6 > use auxiliary/scanner/http/title
```

Observe the prompt change.

### Exercise 5: Inspect Module Options

```text
msf6 auxiliary(scanner/http/title) > show options
```

Identify:

- Required options.
- Optional options.
- Default values.
- Option descriptions.

### Exercise 6: Inspect Advanced Options

```text
msf6 auxiliary(scanner/http/title) > show advanced
```

Observe additional configuration parameters.

### Exercise 7: Review Module Context

```text
msf6 auxiliary(scanner/http/title) > info
```

Compare the information with the output from Exercise 3.

### Exercise 8: Return to the Main Console

```text
msf6 auxiliary(scanner/http/title) > back
```

### Exercise 9: Search for Exploit Modules

```text
msf6 > search type:exploit
```

Observe the module names and rank information.

Do not execute any exploit.

### Exercise 10: Inspect a Payload Module

```text
msf6 > info payload/linux/x64/shell/reverse_tcp
```

If the module path is unavailable in your installed Framework version, use `search type:payload linux x64` to identify an available alternative.

Inspect its metadata without generating or executing a payload.

### Exercise 11: Compare Module Categories

Create a small comparison table containing:

| Category | Example Module | Primary Purpose |
|---|---|---|
| Auxiliary | `auxiliary/scanner/http/title` | HTTP information gathering. |
| Exploit | A module found through search | Vulnerability exploitation. |
| Payload | A module found through search | Payload behavior. |
| Post | A module found through search | Session-based operations. |

### Exercise 12: Document Your Findings

Record the following for each inspected module:

- Module path.
- Module category.
- Description.
- Platform.
- Architecture.
- Required options.
- References.
- Potential operational impact.

---

## 13. Common Module Selection Mistakes

| Mistake | Why It Is a Problem | Recommended Approach |
|---|---|---|
| Choosing modules by name alone | Names do not establish compatibility. | Inspect module documentation. |
| Ignoring architecture | Payload or exploit may be incompatible. | Verify architecture. |
| Ignoring platform | Module may not support the target. | Check platform metadata. |
| Ignoring target definitions | Wrong target selection may cause failure. | Review `show targets`. |
| Ignoring references | Vulnerability assumptions may be incorrect. | Review technical references. |
| Assuming high rank guarantees success | Rank is not a guarantee. | Validate target conditions. |
| Ignoring required options | Module may fail to initialize or operate. | Inspect `show options`. |
| Ignoring side effects | Operations may disrupt services. | Review module notes. |
| Confusing module categories | Different categories have different responsibilities. | Understand the seven categories. |

---

## 14. Best Practices for Working With Modules

### 14.1 Always Read Module Documentation

Use:

```text
info <module_path>
```

Do not rely exclusively on search results.

### 14.2 Verify Compatibility

Check platform, architecture, application version, and target configuration.

### 14.3 Understand Operational Impact

Some modules can affect service availability or modify target state.

Review their documentation before use.

### 14.4 Avoid Unnecessary Global Configuration

Global options may be inherited by other modules.

Review global settings when changing context.

### 14.5 Use Search Filters

Instead of searching everything, narrow results by module type, platform, name, or CVE.

### 14.6 Keep Assessment Notes

Document:

- Selected modules.
- Module references.
- Configuration decisions.
- Test results.
- Observed impact.

### 14.7 Respect Assessment Scope

Only use modules against systems you own or have explicit authorization to assess.

---

## 15. Knowledge Check

Answer these questions before continuing.

1. What is a Metasploit module?
2. How many major module categories are covered in this lesson?
3. What is the primary purpose of an auxiliary module?
4. What is the difference between an exploit module and a payload module?
5. When are post modules generally used?
6. What does NOP stand for?
7. What is the purpose of an encoder module?
8. What information does module metadata provide?
9. What does module rank indicate?
10. Does an Excellent rank guarantee exploitation success?
11. Why are platform and architecture important?
12. What is a target definition?
13. What is the difference between module and global datastore values?
14. Which command displays module metadata?
15. Which command displays module options?
16. Why should module references be reviewed?
17. Why should operational impact be considered?
18. What is the first step in a structured module selection workflow?

---

## 16. Lesson Summary

In this lesson, you learned how Metasploit modules are organized and selected.

### Key Takeaways

- Metasploit uses a modular architecture.
- There are seven major module categories.
- Module paths describe category and purpose.
- Metadata provides important technical information.
- Rank indicates exploit reliability classification.
- Platform and architecture determine compatibility.
- Target definitions describe supported configurations.
- Datastore values configure module behavior.
- Module selection should follow a structured process.
- Module documentation should be reviewed before execution.

Understanding modules is one of the most important skills in Metasploit.

---

## 17. Next Lesson

Continue with:

**06 - Search and Module Selection**

In the next lesson, you will study:

- Advanced module searching.
- Search filters.
- Keyword combinations.
- CVE-based searches.
- Platform and architecture filtering.
- Rank filtering.
- Interpreting search results.
- Comparing candidate modules.
- Selecting modules based on assessment objectives.
- Practical module discovery exercises.

---

**Metasploit Master Academy**

*Learn. Practice. Understand. Master.*

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>