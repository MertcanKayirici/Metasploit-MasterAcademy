
# Payload Types

> A practical reference to Metasploit payload architecture, payload classifications, staged and stageless designs, transports, and compatibility.

## Table of Contents

- [1. Introduction](#1-introduction)
- [2. What Is a Payload?](#2-what-is-a-payload)
- [3. Payload Architecture](#3-payload-architecture)
- [4. Single Payloads](#4-single-payloads)
- [5. Staged Payloads](#5-staged-payloads)
- [6. Stageless Payloads](#6-stageless-payloads)
- [7. Stager and Stage](#7-stager-and-stage)
- [8. Payload Naming Convention](#8-payload-naming-convention)
- [9. Common Payload Families](#9-common-payload-families)
- [10. Connection Types](#10-connection-types)
- [11. Meterpreter and Shell Payloads](#11-meterpreter-and-shell-payloads)
- [12. Payload Compatibility](#12-payload-compatibility)
- [13. Discovering Payloads](#13-discovering-payloads)
- [14. Payload Architecture Comparison](#14-payload-architecture-comparison)
- [15. Common Misconceptions](#15-common-misconceptions)
- [16. Troubleshooting Concepts](#16-troubleshooting-concepts)
- [17. Quick Reference](#17-quick-reference)
- [18. Knowledge Check](#18-knowledge-check)
- [19. Related References](#19-related-references)
- [20. Official Resources](#20-official-resources)

---

## 1. Introduction

Payloads are an important component of Metasploit Framework.

They define the functionality associated with successful exploitation or other supported execution workflows.

Understanding payload types helps users:

- Distinguish single and staged payloads.
- Understand the relationship between stagers and stages.
- Identify payload naming conventions.
- Understand reverse and bind connection models.
- Review exploit and payload compatibility.
- Troubleshoot payload-related configuration issues.

Metasploit supports different payload architectures depending on the platform, architecture, transport, and execution requirements.

---

## 2. What Is a Payload?

A payload is a component that defines what functionality is associated with execution.

Depending on its implementation, a payload may:

- Provide a command shell.
- Provide a Meterpreter session.
- Establish a communication mechanism.
- Execute a specific operation.
- Perform a task without creating an interactive session.

A payload is distinct from an exploit.

| Exploit | Payload |
|---|---|
| Attempts to leverage a vulnerability | Defines execution-related functionality |
| Focuses on the vulnerability | Focuses on the resulting functionality |
| May support payload integration | May be used with compatible exploit modules |
| Defines target-specific exploitation behavior | Defines platform and execution characteristics |

Not every exploit requires a payload, and not every payload is used through an exploit module.

---

## 3. Payload Architecture

Metasploit organizes payload components into several types.

The core concepts are:

| Type | Description |
|---|---|
| Single | Self-contained payload |
| Stager | Initial component responsible for establishing communication and obtaining a stage |
| Stage | Main functionality delivered by a stager |
| Adapter | Framework component used to adapt payload functionality |

The first three are the most important concepts when learning staged and stageless payloads.

### Payload directory structure

```text
modules/
└── payloads/
    ├── singles/
    ├── stagers/
    └── stages/
```

The Framework combines compatible stagers and stages into logical staged payloads.

Payload names represent the resulting combination.

---

## 4. Single Payloads

A single payload is self-contained.

It does not require a separate stage to provide its intended functionality.

### Characteristics

- Contains its functionality in one payload.
- Does not use the conventional stager-to-stage delivery process.
- Can establish communication when its design requires it.
- May perform a task without creating an interactive session.
- Can be useful where separate stage delivery is unavailable or unsuitable.

### Conceptual architecture

```text
Single Payload
      |
      v
Self-contained Functionality
      |
      v
Execution Outcome
```

### Naming convention

Single payload names commonly use an underscore between the functionality and transport components.

Example:

```text
windows/shell_reverse_tcp
```

This naming convention is useful when distinguishing single payloads from staged payloads.

The exact name and availability depend on the Framework version.

---

## 5. Staged Payloads

A staged payload consists of two principal components:

1. Stager
2. Stage

The stager is the initial component. It establishes the communication mechanism and obtains the larger stage.

The stage contains the main payload functionality.

### Conceptual architecture

```text
Initial Execution
       |
       v
     Stager
       |
       v
Communication Setup
       |
       v
Stage Delivery
       |
       v
      Stage
       |
       v
Main Functionality
```

### Characteristics

- The initial component is relatively small.
- The main functionality is delivered separately.
- The stager and stage have distinct responsibilities.
- The communication mechanism is associated with the stager.
- The final stage provides the intended functionality.

### Example naming convention

```text
windows/meterpreter/reverse_tcp
```

This is a staged payload naming pattern.

Conceptually:

| Component | Value |
|---|---|
| Platform | `windows` |
| Functionality | `meterpreter` |
| Stager | `reverse_tcp` |

### Advantages

- A smaller initial component.
- Separation between communication and final functionality.
- Reusable stager and stage components.
- Useful when the initial execution environment has size constraints.

### Limitations

- Requires successful stage delivery.
- Depends on communication conditions.
- Adds another stage of execution.
- Can fail if the stager and stage are incompatible.

---

## 6. Stageless Payloads

A stageless payload contains the main functionality without relying on the conventional separate stage-delivery process.

The payload is prepared as a more complete unit.

### Conceptual architecture

```text
Stageless Payload
        |
        v
Main Functionality
        |
        v
Execution Outcome
```

### Characteristics

- No separate conventional stage-delivery step.
- Contains the required main payload functionality.
- Often larger than a staged initial component.
- Can reduce dependencies associated with stage delivery.
- Still depends on its configured communication and execution environment.

### Naming convention

Stageless payload names commonly use an underscore between the functionality and transport components.

Example:

```text
windows/meterpreter_reverse_tcp
```

Compare:

```text
Staged:
windows/meterpreter/reverse_tcp

Stageless:
windows/meterpreter_reverse_tcp
```

The naming difference is significant.

However, payload naming conventions can vary by platform and implementation.

### Advantages

- Avoids a separate conventional stage download.
- Keeps the main payload functionality together.
- Can simplify certain delivery scenarios.

### Limitations

- Larger initial payload.
- May be unsuitable where initial payload size is heavily restricted.
- Still depends on platform and architecture compatibility.
- Does not eliminate network or execution dependencies.

---

## 7. Stager and Stage

Understanding the difference between these two components is essential.

### 7.1 Stager

A stager is the initial component of a staged payload.

Its primary responsibilities are:

- Establishing the communication mechanism.
- Connecting to the configured handler.
- Obtaining the next stage.
- Passing execution to the stage.

A stager is generally designed to be relatively small.

### 7.2 Stage

A stage is the larger component delivered after the stager establishes the required communication.

It provides the primary functionality.

Examples of stage functionality include:

- Command shell.
- Meterpreter.
- Other supported execution components.

### Stager vs. Stage

| Stager | Stage |
|---|---|
| Initial component | Subsequent component |
| Establishes communication | Provides main functionality |
| Generally smaller | Can be considerably larger |
| Obtains the stage | Is obtained by the stager |
| Has its own configuration | Has its own configuration |

### Important concept

The stager and stage are separate components, but the Framework presents compatible combinations as complete payloads.

A mismatch between their communication or configuration requirements can cause a session to fail.

---

## 8. Payload Naming Convention

Payload names provide useful information about their architecture.

A common staged payload structure is:

```text
<platform>/<architecture>/<stage>/<stager>
```

A common single payload structure is:

```text
<platform>/<architecture>/<single>
```

Architecture may be omitted when it is implied or unnecessary.

### Example

```text
windows/x64/meterpreter/reverse_tcp
```

| Segment | Meaning |
|---|---|
| `windows` | Platform |
| `x64` | Architecture |
| `meterpreter` | Stage functionality |
| `reverse_tcp` | Stager and transport |

Another example:

```text
windows/meterpreter_reverse_tcp
```

This represents a stageless Meterpreter naming pattern.

### Common naming elements

| Element | General Meaning |
|---|---|
| `windows` | Windows platform |
| `linux` | Linux platform |
| `x64` | 64-bit architecture |
| `x86` | 32-bit architecture |
| `meterpreter` | Meterpreter functionality |
| `shell` | Command shell functionality |
| `reverse_tcp` | Reverse TCP communication |
| `bind_tcp` | Bind TCP communication |
| `reverse_http` | Reverse HTTP communication |
| `reverse_https` | Reverse HTTPS communication |

These are naming elements, not guarantees that every combination exists.

---

## 9. Common Payload Families

Metasploit includes multiple payload families.

### 9.1 Shell

Shell payloads provide command-shell functionality.

Their exact capabilities depend on the platform and implementation.

### 9.2 Meterpreter

Meterpreter is an advanced, extensible payload environment.

It supports an interactive session and additional functionality through extensions.

Its capabilities depend on the platform, session type, and available extensions.

Related document:

`06_Meterpreter_Commands.md`

### 9.3 Command

Command-oriented payloads provide command execution functionality in supported environments.

They do not necessarily provide a full interactive Meterpreter session.

### 9.4 Generic

Generic payloads provide platform-independent or abstracted functionality in supported contexts.

Their behavior depends on the selected implementation.

### Payload family comparison

| Family | Main Purpose |
|---|---|
| Shell | Command-shell functionality |
| Meterpreter | Advanced interactive session |
| Command | Command execution |
| Generic | Generalized payload functionality |

---

## 10. Connection Types

Payloads may use different communication models.

Two important concepts are reverse and bind connections.

### 10.1 Reverse Connection

In a reverse connection model, the target initiates a connection toward the configured handler.

Conceptual direction:

```text
Target
  |
  | Outbound Connection
  v
Handler
```

The exact transport depends on the selected payload.

### 10.2 Bind Connection

In a bind connection model, the target-side component provides a listening endpoint, and the handler connects to it.

Conceptual direction:

```text
Handler
   |
   | Connection
   v
Target Listener
```

### Comparison

| Reverse | Bind |
|---|---|
| Target initiates the connection | Handler initiates the connection |
| Requires suitable outbound connectivity | Requires reachable target-side listener |
| Depends on outbound network policy | Depends on inbound network policy |
| May be affected by egress filtering | May be affected by firewalls and NAT |

These are architectural concepts. Actual behavior depends on the selected payload and environment.

### Transport concepts

| Transport | General Description |
|---|---|
| TCP | Connection-oriented transport |
| HTTP | Application-layer protocol over HTTP |
| HTTPS | HTTP protected by TLS |
| IPv6 | Internet Protocol version 6 networking |

A transport name alone does not establish that a connection will succeed.

---

## 11. Meterpreter and Shell Payloads

Meterpreter and shell payloads serve different purposes.

### Shell payload

A shell payload provides command-line functionality.

Typical characteristics:

- Basic command interaction.
- Smaller conceptual functionality set.
- Behavior dependent on platform and shell environment.

### Meterpreter payload

Meterpreter provides an advanced session environment.

Typical characteristics:

- Extensible functionality.
- Structured command interface.
- Session management.
- Platform-dependent extensions.
- Dedicated communication protocol.

### Comparison

| Feature | Shell | Meterpreter |
|---|---|---|
| Command interaction | Yes | Yes |
| Extensible architecture | Limited | Yes |
| Dedicated command interface | Shell-dependent | Yes |
| Session functionality | Basic | Advanced |
| Extension support | Not equivalent | Yes |

Meterpreter is not simply another name for a command shell.

---

## 12. Payload Compatibility

A payload must be compatible with the execution environment and the selected exploit module when used together.

Compatibility may depend on:

- Platform.
- Architecture.
- Payload type.
- Exploit implementation.
- Target configuration.
- Session requirements.
- Communication transport.

### Compatibility table

| Factor | Example |
|---|---|
| Platform | Windows, Linux |
| Architecture | x86, x64 |
| Payload family | Shell, Meterpreter |
| Payload architecture | Single, staged, stageless |
| Transport | TCP, HTTP, HTTPS |
| Exploit support | Module-specific compatibility |

### Inspect compatible payloads

Within MSFconsole, after selecting an exploit module:

```text
show payloads
```

This displays payloads supported by the selected module.

### Inspect payload information

```text
info <payload_path>
```

Review:

- Description.
- Platform.
- Architecture.
- Payload type.
- Connection characteristics.
- Requirements.
- References.

### Important warning

A payload appearing in a module's compatibility list does not guarantee successful execution.

Compatibility is necessary, but environmental conditions also matter.

---

## 13. Discovering Payloads

MSFconsole provides commands for payload discovery.

### List available payloads

```text
show payloads
```

### Search payloads

```text
search type:payload
```

### Search by platform

```text
search type:payload platform:windows
```

### Search by keyword

```text
search type:payload meterpreter
```

### Inspect a payload

```text
info <payload_path>
```

### Inspect compatible payloads

After selecting a supported exploit module:

```text
show payloads
```

These commands are for discovery and documentation review.

---

## 14. Payload Architecture Comparison

### Single vs. Staged vs. Stageless

| Characteristic | Single | Staged | Stageless |
|---|---|---|---|
| Self-contained functionality | Yes | No, separate stage | Yes |
| Separate stage delivery | No | Yes | No |
| Initial component size | Depends on functionality | Usually smaller | Usually larger |
| Stager component | No conventional stager | Yes | No separate conventional stager |
| Stage component | No separate stage | Yes | Included in the complete payload |
| Additional delivery dependency | No separate stage delivery | Yes | No separate stage delivery |

### Choosing the architecture

| Requirement | Relevant Concept |
|---|---|
| Self-contained functionality | Single |
| Small initial component | Staged |
| Separate stage delivery | Staged |
| Main functionality included together | Stageless |
| Understanding initial communication | Stager |
| Understanding main functionality | Stage |

No architecture is universally superior. Selection depends on the supported environment and module requirements.

---

## 15. Common Misconceptions

| Misconception | Correct Understanding |
|---|---|
| Exploit and payload are the same | They have separate responsibilities |
| Every payload creates Meterpreter | Some provide other functionality |
| Every payload is staged | Single and stageless payloads also exist |
| Stager and stage are identical | They perform different roles |
| Stageless means no network communication | It means no separate conventional stage-delivery step |
| Reverse always works through firewalls | Network policy may prevent the connection |
| Bind is always easier | Reachability and filtering affect its behavior |
| A compatible payload guarantees success | Compatibility does not guarantee execution |
| Meterpreter is just a normal shell | It is an extensible session environment |
| Payload names are arbitrary | Their structure often communicates useful technical information |

---

## 16. Troubleshooting Concepts

Payload-related problems can originate from different components.

| Symptom | Possible Explanation |
|---|---|
| Payload not listed | Exploit compatibility restriction |
| Unsupported architecture | Platform or architecture mismatch |
| Handler cannot establish communication | Network or transport problem |
| Stage delivery fails | Stager or stage communication issue |
| Session does not become available | Payload execution or session initialization failure |
| Shell behaves unexpectedly | Platform or shell environment differences |
| Meterpreter session becomes unstable | Session or transport-related issue |
| Payload generation fails | Invalid configuration or unsupported combination |

### Recommended diagnostic process

1. Confirm the payload name.
2. Inspect payload documentation.
3. Confirm platform and architecture.
4. Review exploit compatibility.
5. Understand whether the payload is single, staged, or stageless.
6. Review transport requirements.
7. Check the relevant handler and session documentation.
8. Record the error and environmental conditions.

Avoid repeatedly attempting execution when the underlying compatibility issue has not been understood.

---

## 17. Quick Reference

| Concept | Meaning |
|---|---|
| Single | Self-contained payload |
| Staged | Uses a stager and separate stage |
| Stageless | Main functionality delivered together |
| Stager | Initial communication component |
| Stage | Main functionality component |
| Reverse | Target initiates the connection |
| Bind | Handler connects to target listener |
| Shell | Command-shell functionality |
| Meterpreter | Advanced extensible session |
| Handler | Handles the communication mechanism and session |

### Useful commands

| Command | Purpose |
|---|---|
| `show payloads` | List available payloads |
| `search type:payload` | Search payload modules |
| `info <payload>` | Inspect payload information |
| `show options` | Review payload options |
| `show advanced` | Review advanced options |

---

## 18. Knowledge Check

### Question 1

What is a single payload?

A. A payload requiring a separate stage  
B. A self-contained payload  
C. A scanner module  
D. A NOP module  

### Question 2

What are the two main components of a staged payload?

A. Encoder and NOP  
B. Exploit and auxiliary  
C. Stager and stage  
D. Shell and scanner  

### Question 3

What is the primary responsibility of a stager?

A. Establish communication and obtain the stage  
B. Perform vulnerability research  
C. Generate a CVE identifier  
D. Manage database records  

### Question 4

Which naming pattern commonly represents a staged Meterpreter payload?

A. `windows/meterpreter_reverse_tcp`  
B. `windows/meterpreter/reverse_tcp`  
C. `windows/shell`  
D. `windows/auxiliary`

### Question 5

What distinguishes a stageless payload?

A. It cannot communicate over a network.  
B. It always requires a separate stage.  
C. Its main functionality is included without conventional separate stage delivery.  
D. It is an exploit module.

### Question 6

In a reverse connection model, which side initiates the connection?

A. Handler  
B. Target  
C. Database  
D. Scanner  

### Question 7

Which command displays payloads supported by a selected exploit?

A. `show sessions`  
B. `show targets`  
C. `show payloads`  
D. `show jobs`

### Question 8

Is payload compatibility a guarantee of successful execution?

A. Yes  
B. No

### Answer Key

| Question | Answer |
|---|---|
| 1 | B |
| 2 | C |
| 3 | A |
| 4 | B |
| 5 | C |
| 6 | B |
| 7 | C |
| 8 | B |

---

## 19. Related References

- [MSFconsole Commands](01_Msfconsole_Commands.md)
- [Module Categories](02_Module_Categories.md)
- [Exploit Modules](04_Exploit_Modules.md)
- [Meterpreter Commands](06_Meterpreter_Commands.md)
- [MSFVenom Reference](07_MSFVenom_Reference.md)
- [MSFconsole Options](08_Msfconsole_Options.md)
- [Session Management](09_Session_Management.md)
- [Metasploit Workflow](15_Metasploit_Workflow.md)

---

## 20. Official Resources

- [Working with Payloads — Rapid7](https://docs.rapid7.com/metasploit/working-with-payloads/)
- [How Payloads Work — Metasploit Framework](https://github.com/rapid7/metasploit-framework/blob/master/docs/metasploit-framework.wiki/How-payloads-work.md)
- [Stageless Meterpreter — Metasploit Documentation](https://docs.metasploit.com/docs/using-metasploit/advanced/meterpreter/meterpreter-stageless-mode.html)
- [Metasploit Payload API](https://docs.metasploit.com/api/Msf/Payload.html)
- [Metasploit Framework Payload Source](https://github.com/rapid7/metasploit-framework/tree/master/modules/payloads)
- [Debugging Dead Meterpreter Sessions](https://docs.metasploit.com/docs/using-metasploit/advanced/meterpreter/debugging-dead-meterpreter-sessions.html)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
