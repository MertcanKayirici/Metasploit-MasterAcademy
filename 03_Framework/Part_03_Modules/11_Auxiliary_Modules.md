
# 11. Auxiliary Modules

## 1. Overview

Auxiliary modules are one of the major module categories within the Metasploit Framework.

They provide supporting functionality for security assessments without being primarily designed to deliver an exploit payload.

Auxiliary modules can support activities such as:

- Information gathering.
- Service identification.
- Protocol interaction.
- Security configuration checks.
- Vulnerability assessment.
- Network service analysis.
- Assessment automation.

They are an important part of the Metasploit ecosystem because they allow security professionals to investigate and evaluate systems before making more complex assessment decisions.

This lesson explores the architecture, organization, configuration, execution model, and practical assessment role of Auxiliary modules.

### Learning Objectives

By the end of this lesson, you will be able to:

- Explain what Auxiliary modules are.
- Understand their role in the Metasploit Framework.
- Identify common Auxiliary module categories.
- Understand the Auxiliary directory structure.
- Explain how Auxiliary modules are configured.
- Distinguish between scanning, gathering, and administrative functionality.
- Understand common execution outcomes.
- Identify troubleshooting and safety considerations.

---

## 2. What Are Auxiliary Modules?

Auxiliary modules are framework components designed to perform supporting security-related operations.

Unlike exploit modules, Auxiliary modules are not primarily intended to exploit vulnerabilities and deliver payloads.

Their functionality depends on the individual module implementation.

For example, an Auxiliary module may:

- Collect publicly available service information.
- Identify a service response.
- Check a configuration.
- Interact with a network protocol.
- Perform an authorized vulnerability assessment.
- Collect information from an approved laboratory environment.

### 2.1 Auxiliary Modules in the Framework

Auxiliary modules are stored under:

```text
modules/auxiliary/
```

A simplified structure looks like this:

```text
modules/
└── auxiliary/
    ├── admin/
    ├── analyze/
    ├── client/
    ├── crawler/
    ├── docx/
    ├── dos/
    ├── gather/
    ├── scanner/
    ├── server/
    └── ...
```

The exact directory structure may change between Metasploit versions.

### 2.2 Why Are Auxiliary Modules Important?

Auxiliary modules help analysts understand the environment before making further assessment decisions.

Their benefits include:

| Benefit | Explanation |
|---|---|
| Information gathering | Collect information about approved systems |
| Service identification | Examine available service responses |
| Configuration assessment | Evaluate selected security configurations |
| Protocol analysis | Interact with supported protocols |
| Automation | Repeat defined assessment operations |
| Vulnerability validation | Support authorized security checks |

---

## 3. Auxiliary Modules vs. Exploit Modules

Auxiliary and Exploit modules have different primary responsibilities.

Understanding this distinction is important when selecting a module.

| Feature | Auxiliary | Exploit |
|---|---|---|
| Primary purpose | Supporting assessment operations | Exploitation-related functionality |
| Information gathering | Common use case | Not its primary purpose |
| Payload delivery | Not generally its primary role | May be part of its workflow |
| Session creation | Possible in some implementations, but not typical for many checks | May establish a session |
| Configuration | Module-specific options | Exploit and target-specific options |
| Operational impact | Varies by module | Can be significant |
| Assessment role | Discovery and validation support | Vulnerability exploitation research and validation |

An Auxiliary module is not automatically harmless.

Some Auxiliary modules can generate significant network traffic, modify state, or affect service availability.

Always review the module's documentation before use.

---

## 4. Common Auxiliary Module Categories

Auxiliary modules are organized into functional groups.

The exact groups available depend on the framework version.

### 4.1 Scanner Modules

Scanner modules perform checks against services or systems.

Common purposes include:

- Service identification.
- Protocol response analysis.
- Configuration inspection.
- Authorized vulnerability checks.
- Network service discovery.

Directory:

```text
modules/auxiliary/scanner/
```

Scanner modules may support multiple targets or a range of systems, depending on their implementation.

#### Scanner Characteristics

| Characteristic | Description |
|---|---|
| Target selection | May support one or multiple targets |
| Network interaction | Often communicates with a service |
| Output | May report service details or findings |
| Concurrency | Some modules support configurable threads |
| Scope | Must remain within authorized boundaries |

### 4.2 Gather Modules

Gather modules collect information from supported sources.

Their functionality depends on the specific implementation.

Possible assessment purposes include:

- Collecting service-related information.
- Retrieving supported metadata.
- Organizing information for further analysis.
- Examining information exposed by an approved environment.

Directory:

```text
modules/auxiliary/gather/
```

Gathering should be limited to information that is authorized for collection.

### 4.3 Admin Modules

Administrative modules provide functionality associated with supported administrative services and configurations.

Directory:

```text
modules/auxiliary/admin/
```

Depending on the implementation, these modules may inspect or interact with administrative interfaces.

Because administrative services can expose sensitive information or modify system state, their behavior should be carefully reviewed.

### 4.4 Analyze Modules

Analyze modules provide functionality for examining or processing information.

Directory:

```text
modules/auxiliary/analyze/
```

Their purpose depends on the specific module and supported data.

### 4.5 Server Modules

Server modules provide server-side functionality within supported workflows.

Directory:

```text
modules/auxiliary/server/
```

Some server modules may create temporary services or listeners.

Before using them, understand:

- Which interface they bind to.
- Which port they use.
- Whether the service is exposed externally.
- How the service is stopped.
- Whether temporary files or configuration changes are created.

### 4.6 Other Auxiliary Categories

The framework may contain additional functional groups.

Examples include:

| Category | General Purpose |
|---|---|
| Client | Client-side interaction functionality |
| Crawler | Supported crawling and content discovery |
| DoS | Denial-of-service-related research functionality |
| Fuzzers | Input variation and robustness testing |
| File format groups | Specialized file-related functionality |

Some categories involve higher operational risk.

For example, denial-of-service testing can affect service availability and should only be conducted in explicitly authorized, isolated environments with appropriate safeguards.

---

## 5. Auxiliary Module Architecture

Auxiliary modules operate within the Metasploit Framework and use shared framework functionality.

A conceptual architecture is shown below.

```text
+--------------------------------+
|           MSFconsole           |
+--------------------------------+
                |
                v
+--------------------------------+
|       Module Management        |
+--------------------------------+
                |
                v
+--------------------------------+
|        Auxiliary Module        |
|                                |
|  - Metadata                    |
|  - Options                     |
|  - Validation                  |
|  - Execution Logic             |
|  - Result Handling             |
+--------------------------------+
                |
                v
+--------------------------------+
|       Framework Services       |
|                                |
|  - Network APIs                |
|  - Logging                     |
|  - Database Integration        |
|  - Configuration               |
+--------------------------------+
                |
                v
+--------------------------------+
|      Approved Environment     |
+--------------------------------+
```

This diagram represents the general architectural relationship. Individual modules may use different framework components.

### 5.1 Module Metadata

Auxiliary modules contain metadata that describes their functionality.

Common metadata fields include:

- Name.
- Description.
- Author.
- License.
- References.
- Relevant platform information.

Metadata helps users understand what a module is intended to do.

### 5.2 Module Options

Auxiliary modules define options according to their functionality.

Examples include:

| Option | General Purpose |
|---|---|
| RHOSTS | Target address or range |
| RPORT | Service port |
| THREADS | Concurrency setting |
| TIMEOUT | Connection or operation timeout |
| VERBOSE | Additional output information |

Not every Auxiliary module supports every option.

### 5.3 Execution Logic

The execution logic defines what the module actually does.

Depending on the module, it may:

- Establish a connection.
- Send a protocol request.
- Read a response.
- Evaluate a condition.
- Record a result.
- Display information.

The actual behavior must be verified through the module's documentation and source code.

---

## 6. Discovering Auxiliary Modules

MSFconsole provides a search interface for locating Auxiliary modules.

### 6.1 Searching by Module Type

Example:

```text
msf6 > search type:auxiliary
```

This searches for modules categorized as Auxiliary.

### 6.2 Searching by Keyword

A keyword can narrow the search.

Example:

```text
msf6 > search type:auxiliary http
```

This searches for Auxiliary modules matching the supplied keyword.

### 6.3 Understanding Search Results

Search results may contain:

| Field | Meaning |
|---|---|
| Name | Module identifier |
| Disclosure Date | Associated disclosure date, when available |
| Rank | Applicable module reliability information |
| Check | Whether the module provides a check capability |
| Description | Summary of module functionality |

The exact columns depend on the framework version and search output.

### 6.4 Discovery Is Not Approval

Finding a module does not establish that it is suitable for a particular environment.

Before selecting a module, verify:

- Its intended functionality.
- Its supported services.
- Its required options.
- Its potential impact.
- Its compatibility.
- Its authorization requirements.

---

## 7. Selecting and Inspecting an Auxiliary Module

After identifying a suitable candidate, inspect it before execution.

### 7.1 Selecting a Module

The `use` command selects a module.

Illustrative example:

```text
msf6 > use auxiliary/scanner/example/example_module
```

The example path is illustrative and may not correspond to an installed module.

### 7.2 Inspecting Module Information

Use:

```text
info
```

The output may include:

- Module description.
- Author information.
- References.
- Available options.
- Supported platforms.
- Relevant notes.

### 7.3 Viewing Options

Use:

```text
show options
```

This displays the configuration options available for the selected module.

### 7.4 Reviewing Advanced Options

Some modules provide advanced configuration settings.

Use:

```text
show advanced
```

Do not modify advanced options without understanding their effects.

### 7.5 Inspection Workflow

```text
Search
  |
  v
Select Candidate
  |
  v
Read Module Information
  |
  v
Review Options
  |
  v
Check Compatibility
  |
  v
Confirm Authorization
```

---

## 8. Auxiliary Module Configuration

Configuration determines how an Auxiliary module performs its intended operation.

### 8.1 Target Configuration

Some Auxiliary modules require a target value.

The `RHOSTS` option is commonly used for remote host selection.

Documentation example:

```text
set RHOSTS 192.0.2.10
```

The address belongs to the TEST-NET-1 documentation range and is provided for illustrative purposes.

### 8.2 Port Configuration

Some modules use `RPORT` to specify a service port.

Example:

```text
set RPORT 8080
```

The correct value depends on the selected module and approved test environment.

### 8.3 Thread Configuration

Some scanner modules support concurrent operations through a `THREADS` option.

Concurrency can affect:

- Execution speed.
- Network traffic.
- Target service load.
- Resource consumption.

Higher concurrency is not automatically better.

### 8.4 Timeout Configuration

Timeout settings influence how long a module waits for a response or operation to complete.

Timeout behavior varies by module.

### 8.5 Configuration Review

After configuration, review the values:

```text
show options
```

Verify that:

- The selected module is correct.
- Required options are populated.
- Target values are within scope.
- Optional values are intentional.
- Concurrency settings are appropriate.
- Global options are not causing unexpected behavior.

---

## 9. Executing Auxiliary Modules

Auxiliary modules commonly use the `run` command.

Example:

```text
run
```

This command requests execution of the selected module.

The actual operation depends entirely on the module implementation.

### 9.1 Execution Lifecycle

```text
+----------------------------+
|     Module Selected        |
+----------------------------+
              |
              v
+----------------------------+
|    Module Inspected        |
+----------------------------+
              |
              v
+----------------------------+
|    Options Configured      |
+----------------------------+
              |
              v
+----------------------------+
|    Configuration Reviewed |
+----------------------------+
              |
              v
+----------------------------+
|     Authorized Run         |
+----------------------------+
              |
              v
+----------------------------+
|     Result Processing      |
+----------------------------+
              |
              v
+----------------------------+
|      Output Display        |
+----------------------------+
```

### 9.2 Execution Outcomes

An Auxiliary module may produce several different outcomes.

| Outcome | Explanation |
|---|---|
| Successful check | The module completed its intended check |
| Informational result | The module returned useful information |
| No finding | The expected condition was not observed |
| Connection failure | The required connection could not be established |
| Timeout | The operation exceeded its configured timeout |
| Configuration error | Required options were missing or invalid |
| Unexpected response | The service response differed from expectations |

### 9.3 Interpreting Results

A successful module execution does not necessarily mean that a vulnerability exists.

Likewise, a module that reports no finding does not prove that a system is secure.

Results must be interpreted in the context of the module's purpose and limitations.

---

## 10. Scanner Behavior and Concurrency

Scanner modules often interact with network services.

Some support processing multiple approved targets.

### 10.1 Single Target and Multiple Targets

Depending on the module, target configuration may represent:

- One host.
- Multiple hosts.
- An approved address range.

Only configure targets that are explicitly included in the assessment scope.

### 10.2 Concurrency

Concurrency refers to the number of operations that may be performed at the same time.

A module may expose a `THREADS` option.

The appropriate value depends on:

- Network capacity.
- Target service capacity.
- Assessment restrictions.
- Module implementation.
- Testing window.

### 10.3 Operational Considerations

Excessive concurrency can:

- Increase network traffic.
- Overload services.
- Produce unreliable results.
- Trigger monitoring alerts.
- Affect service availability.

Use conservative settings in controlled environments.

---

## 11. Auxiliary Modules and Database Integration

Some Auxiliary modules can integrate with Metasploit's database functionality.

This can help organize assessment information.

Depending on module implementation and framework configuration, information may be recorded in database-backed structures.

Examples include:

- Hosts.
- Services.
- Notes.
- Other assessment records.

### 11.1 Conceptual Data Flow

```text
+-------------------------+
|    Auxiliary Module     |
+-------------------------+
             |
             v
+-------------------------+
|   Framework Services    |
+-------------------------+
             |
             v
+-------------------------+
| Database Integration    |
+-------------------------+
             |
             v
+-------------------------+
| Assessment Records      |
+-------------------------+
```

Not every Auxiliary module automatically stores its output in the database.

### 11.2 Database-Related Commands

Depending on database configuration, users may inspect stored information with commands such as:

```text
db_status
hosts
services
workspace
```

Database architecture and workspace management are covered in Part 06.

---

## 12. Auxiliary Modules and the Check Capability

Some Metasploit modules implement a check capability.

This allows a module to evaluate whether certain conditions appear to be present without necessarily performing its primary exploitation behavior.

### 12.1 Purpose of Check

A check capability can help determine whether a module's expected conditions are met.

It may evaluate:

- Service responses.
- Version information.
- Configuration details.
- Other module-specific indicators.

### 12.2 Check vs. Run

| Aspect | Check | Run |
|---|---|---|
| Purpose | Evaluate supported conditions | Perform the module's primary operation |
| Behavior | Depends on check implementation | Depends on execution implementation |
| Output | May report a condition or status | May produce information or other results |
| Availability | Only when implemented | Depends on module type |

Not all Auxiliary modules implement a `check` method.

A check result should not be treated as absolute proof of security or vulnerability.

### 12.3 Check Limitations

Check functionality can be affected by:

- Network restrictions.
- Service configuration.
- Version differences.
- Incomplete information.
- Module-specific detection logic.

Always review the module's documentation to understand what its check actually verifies.

---

## 13. Troubleshooting Auxiliary Modules

Auxiliary module failures can occur during discovery, configuration, connection, or execution.

### 13.1 Common Problems

| Problem | Possible Cause | Investigation |
|---|---|---|
| Module not found | Incorrect path or unavailable module | Review search results |
| Missing required option | Incomplete configuration | Inspect `show options` |
| Invalid option value | Incorrect format | Review module documentation |
| Connection refused | Service unavailable or connection rejected | Verify approved lab connectivity |
| Timeout | Delayed or missing service response | Review timeout and environment |
| Unexpected output | Service behavior differs from expectations | Inspect module information |
| Excessive execution time | Concurrency or timeout configuration | Review resource settings |
| No database record | Database integration or module behavior | Check database status and module implementation |

### 13.2 Structured Troubleshooting

Use the following approach:

1. Identify the error message.
2. Confirm the selected module.
3. Review the module documentation.
4. Inspect required options.
5. Verify the approved target environment.
6. Check service availability.
7. Review timeout and concurrency settings.
8. Document the result.

Avoid changing multiple settings simultaneously.

---

## 14. Security and Operational Considerations

Auxiliary modules are often used for information gathering and assessment, but their operational impact can vary considerably.

### 14.1 Authorization

Use Auxiliary modules only against systems that are:

- Owned by you.
- Part of an isolated training environment.
- Explicitly authorized for assessment.

### 14.2 Service Availability

Network scanning and protocol interaction can affect services.

Consider:

- Request frequency.
- Connection volume.
- Timeout settings.
- Concurrency.
- Service sensitivity.

### 14.3 Sensitive Information

Some modules may collect information that should be treated as confidential.

Protect:

- Credentials.
- Internal host information.
- Service metadata.
- Configuration details.
- Assessment records.

### 14.4 Source Code Review

For unfamiliar modules, review their source code.

Pay attention to:

- Network operations.
- File access.
- Data collection.
- State-changing operations.
- External dependencies.

### 14.5 Lab Isolation

For practical learning:

- Use isolated virtual machines.
- Use intentionally vulnerable training systems.
- Keep test networks separate from production.
- Take snapshots before experiments.
- Restore systems after testing.

---

## 15. Practical Learning Workflow

A safe way to study Auxiliary modules is to begin with discovery and inspection rather than immediately executing modules.

### Exercise 1: Discover Auxiliary Modules

Start MSFconsole:

```text
msfconsole
```

Search for Auxiliary modules:

```text
search type:auxiliary
```

Observe the available module categories and descriptions.

### Exercise 2: Inspect a Module

Choose an informational or non-disruptive Auxiliary module from the installed framework.

Select it using its actual path:

```text
use <module_path>
```

Inspect its documentation:

```text
info
```

### Exercise 3: Review Configuration

Display the available options:

```text
show options
```

Identify:

- Required options.
- Optional options.
- Default values.
- Advanced settings.

Do not configure or execute operations against systems outside an approved lab.

### Exercise 4: Review Module Implementation

If the framework source is available, locate the selected module under:

```text
modules/auxiliary/
```

Review:

- Class definition.
- Metadata.
- Option registration.
- Validation logic.
- Execution method.
- Output handling.

### Exercise 5: Document Findings

Create a short module review record:

| Field | Your Notes |
|---|---|
| Module path | |
| Module category | |
| Primary purpose | |
| Required options | |
| Optional options | |
| Expected output | |
| Potential impact | |
| References | |

This exercise develops the ability to understand a module before using it.

---

## 16. Key Takeaways

- Auxiliary modules provide supporting security assessment functionality.
- They are stored under `modules/auxiliary/`.
- Common groups include scanner, gather, admin, analyze, and server.
- Auxiliary modules are not primarily designed to deliver exploit payloads.
- Their actual behavior depends on the individual implementation.
- Module metadata and documentation should be reviewed before use.
- Options such as RHOSTS, RPORT, THREADS, and TIMEOUT are common in relevant modules.
- The `run` command commonly initiates Auxiliary module execution.
- Some modules implement a check capability, but not all do.
- Module execution results require careful interpretation.
- Scanner concurrency can affect service availability.
- Auxiliary modules must only be used within explicitly authorized environments.

---

## 17. Knowledge Check

### Questions

**1. What is the primary purpose of Auxiliary modules?**

A. Replace the Metasploit database  
B. Provide supporting security assessment functionality  
C. Compile the framework  
D. Manage the operating system kernel  

**2. Where are Auxiliary modules generally stored?**

A. `modules/auxiliary/`  
B. `modules/payloads/`  
C. `modules/encoders/`  
D. `modules/nops/`  

**3. Which category commonly contains service-scanning functionality?**

A. NOP  
B. Scanner  
C. Encoder  
D. Payload  

**4. Which command commonly initiates an Auxiliary module's primary operation?**

A. `back`  
B. `info`  
C. `run`  
D. `version`  

**5. What does the THREADS option generally control?**

A. Database size  
B. Concurrent operations  
C. Module installation  
D. Session expiration  

**6. Does every Auxiliary module implement a check capability?**

A. Yes  
B. No  
C. Only on Windows  
D. Only when PostgreSQL is enabled  

**7. What does a negative check result prove?**

A. The system is completely secure  
B. The system has no vulnerabilities  
C. The module did not observe the expected condition  
D. The module has been removed  

**8. Why should concurrency be configured carefully?**

A. It can affect network traffic and service availability  
B. It changes the module category  
C. It disables module metadata  
D. It automatically creates sessions  

**9. Which command displays module information?**

A. `info`  
B. `sessions`  
C. `workspace`  
D. `hosts`  

**10. What is the most appropriate first step when studying an unfamiliar Auxiliary module?**

A. Execute it immediately  
B. Increase its thread count  
C. Inspect its documentation and options  
D. Disable framework logging  

---

## 18. Answer Key

| Question | Correct Answer |
|---|---|
| 1 | B |
| 2 | A |
| 3 | B |
| 4 | C |
| 5 | B |
| 6 | B |
| 7 | C |
| 8 | A |
| 9 | A |
| 10 | C |

---

## 19. References

- [Metasploit Documentation](https://docs.metasploit.com/)
- [Metasploit Framework GitHub Repository](https://github.com/rapid7/metasploit-framework)
- [Metasploit Auxiliary Modules Directory](https://github.com/rapid7/metasploit-framework/tree/master/modules/auxiliary)
- [Metasploit Framework Wiki](https://github.com/rapid7/metasploit-framework/wiki)
- [Rapid7 Metasploit Documentation](https://docs.rapid7.com/metasploit/)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
