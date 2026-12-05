
# Metasploit Module Categories

> A practical reference to the module types available in Metasploit Framework.

## Table of Contents

- [1. Overview](#1-overview)
- [2. Module Categories](#2-module-categories)
  - [2.1 Auxiliary](#21-auxiliary)
  - [2.2 Exploit](#22-exploit)
  - [2.3 Payload](#23-payload)
  - [2.4 Post](#24-post)
  - [2.5 Encoder](#25-encoder)
  - [2.6 NOP](#26-nop)
  - [2.7 Evasion](#27-evasion)
- [3. Module Directory Structure](#3-module-directory-structure)
- [4. Comparing Module Categories](#4-comparing-module-categories)
- [5. Discovering Modules](#5-discovering-modules)
- [6. Understanding the Module Lifecycle](#6-understanding-the-module-lifecycle)
- [7. Choosing the Right Category](#7-choosing-the-right-category)
- [8. Common Misconceptions](#8-common-misconceptions)
- [9. Quick Reference](#9-quick-reference)
- [10. Knowledge Check](#10-knowledge-check)
- [11. Related References](#11-related-references)
- [12. Official Resources](#12-official-resources)

---

## 1. Overview

Metasploit Framework uses a modular architecture. Each module category has a specific responsibility within the framework.

Understanding module categories helps users:

- Identify the purpose of a module.
- Navigate the framework efficiently.
- Understand how modules interact.
- Select the correct module type for an authorized lab.
- Understand the difference between vulnerability validation and post-exploitation functionality.

Metasploit defines seven primary module types:

| Category | Module Type |
|---|---|
| Auxiliary | `auxiliary` |
| Exploit | `exploit` |
| Payload | `payload` |
| Post | `post` |
| Encoder | `encoder` |
| NOP | `nop` |
| Evasion | `evasion` |

These types are defined in the Framework's module constants.

---

## 2. Module Categories

### 2.1 Auxiliary

**Directory:** `modules/auxiliary/`

Auxiliary modules provide supporting functionality without necessarily exploiting a vulnerability.

Typical purposes include:

- Service discovery.
- Information gathering.
- Protocol analysis.
- Security configuration checks.
- Vulnerability scanning.
- Administrative testing.
- Service support utilities.

Common auxiliary subcategories include:

| Subcategory | Purpose |
|---|---|
| `scanner` | Service and security scanning |
| `gather` | Information collection |
| `admin` | Administrative functionality |
| `analyze` | Analysis-related functionality |
| `dos` | Denial-of-service testing |
| `server` | Supporting server functionality |

**Important characteristics:**

- Auxiliary modules do not inherently require an exploit.
- Their behavior depends on the individual module.
- Some modules only collect information.
- Others may modify systems or disrupt services.
- Their impact must be reviewed before use.

**Discovery examples:**

```text
show auxiliary
search type:auxiliary
```

Use `info <module>` to inspect a module's purpose, options, references, and documented behavior.

### 2.2 Exploit

**Directory:** `modules/exploits/`

Exploit modules are designed to leverage vulnerabilities in software, services, or operating systems.

Their primary role is to exercise a vulnerability under controlled conditions.

An exploit module may interact with a payload, depending on its design.

**Important characteristics:**

- Exploit modules target a specific vulnerability or vulnerability class.
- They may have different target configurations.
- Their reliability and stability can vary.
- Some modules provide a vulnerability check capability.
- Exploit attempts may affect system availability or integrity.

**Discovery examples:**

```text
show exploits
search type:exploit
```

Use `info <module>` and review the module's references, targets, requirements, and documented side effects before conducting an authorized test.

### 2.3 Payload

**Directory:** `modules/payloads/`

A payload represents the code or functionality intended to execute as part of a successful exploitation workflow.

Payloads are commonly associated with exploit modules, but they can also be used independently in supported generation workflows.

Payloads can be classified by their architecture and behavior.

| Payload concept | Description |
|---|---|
| Single | A self-contained payload |
| Stager | A small initial component that establishes the conditions for a larger stage |
| Stage | A larger component delivered after a stager |
| Inline | A payload that contains its required functionality in one component |

Payloads may be associated with different session types and execution environments.

**Important characteristics:**

- A payload is not the same thing as an exploit.
- An exploit attempts to leverage a vulnerability.
- A payload defines what code or functionality is associated with successful execution.
- Not every payload creates an interactive session.
- Payload compatibility depends on the target platform, architecture, and execution context.

**Discovery examples:**

```text
show payloads
search type:payload
```

Payload selection and generation are covered in:

- `05_Payload_Types.md`
- `07_MSFVenom_Reference.md`

### 2.4 Post

**Directory:** `modules/post/`

Post modules are designed for activities performed after an authorized session has been established.

They operate within an existing session context.

Typical documented purposes include:

- System information collection.
- Security configuration assessment.
- Environment inspection.
- Host enumeration.
- Authorized post-access validation.

**Important characteristics:**

- Post modules generally require a compatible session.
- Their requirements depend on the individual module.
- Different modules support different session types.
- Their actions may expose sensitive information or modify system state.

**Discovery examples:**

```text
show post
search type:post
```

Before using a post module, inspect its session requirements and documented behavior.

### 2.5 Encoder

**Directory:** `modules/encoders/`

Encoder modules transform payload bytes using an encoding algorithm.

Historically, encoders have been used for tasks such as handling problematic bytes in constrained execution formats.

**Important characteristics:**

- Encoders transform data; they are not vulnerability exploitation modules.
- Encoding does not guarantee that a payload will work.
- Encoding is not equivalent to encryption.
- Encoding does not guarantee antivirus or endpoint protection bypass.
- Compatibility depends on the payload and execution context.

**Discovery examples:**

```text
show encoders
search type:encoder
```

### 2.6 NOP

**Directory:** `modules/nops/`

NOP stands for **No Operation**.

NOP modules generate architecture-specific sequences of instructions that are intended not to perform meaningful state-changing operations.

They are associated with certain low-level code layout and memory-related techniques.

**Important characteristics:**

- NOPs are architecture-dependent.
- They do not independently exploit a vulnerability.
- They are supporting components rather than complete exploitation workflows.
- Their use depends on the technical requirements of the relevant execution environment.

**Discovery examples:**

```text
show nops
search type:nop
```

### 2.7 Evasion

**Directory:** `modules/evasion/`

Evasion modules provide specialized functionality intended to test or evaluate detection controls.

They are distinct from ordinary encoders.

**Important characteristics:**

- Their availability depends on the Framework version.
- Their behavior and supported platforms vary.
- They may interact with endpoint security controls.
- Their use must remain within explicitly authorized testing environments.
- The presence of an evasion module does not imply guaranteed detection bypass.

**Discovery examples:**

```text
show evasion
search type:evasion
```

For defensive testing, focus on documenting whether security controls detect, alert on, or prevent the tested behavior.

---

## 3. Module Directory Structure

Metasploit organizes its built-in modules by category.

```text
metasploit-framework/
└── modules/
    ├── auxiliary/
    ├── exploits/
    ├── payloads/
    ├── post/
    ├── encoders/
    ├── nops/
    └── evasion/
```

The directory names are not always identical to the singular module type names.

| Module Type | Directory |
|---|---|
| `auxiliary` | `modules/auxiliary/` |
| `exploit` | `modules/exploits/` |
| `payload` | `modules/payloads/` |
| `post` | `modules/post/` |
| `encoder` | `modules/encoders/` |
| `nop` | `modules/nops/` |
| `evasion` | `modules/evasion/` |

Modules may also be organized into additional subdirectories.

For example:

```text
modules/
└── auxiliary/
    └── scanner/
        └── http/
```

The category identifies the module type, while the subdirectories help organize its functionality.

---

## 4. Comparing Module Categories

| Category | Main Responsibility | Typical Context |
|---|---|---|
| Auxiliary | Supporting security tasks | Assessment and discovery |
| Exploit | Leverage a vulnerability | Controlled vulnerability validation |
| Payload | Define execution functionality | Exploit integration or generation |
| Post | Operate within an existing session | Authorized post-access assessment |
| Encoder | Transform payload bytes | Payload preparation |
| NOP | Generate no-operation instructions | Low-level supporting functionality |
| Evasion | Evaluate evasion-related behavior | Authorized detection testing |

### Auxiliary vs. Exploit

These categories are frequently confused.

| Auxiliary | Exploit |
|---|---|
| Performs supporting tasks | Attempts to leverage a vulnerability |
| May collect information | May result in code execution |
| Does not inherently require exploitation | Is designed around a vulnerability |
| Can include scanners and administrative tools | Can include local or remote exploit modules |

An auxiliary scanner can identify a potentially vulnerable service without attempting to exploit it.

### Exploit vs. Payload

These are related but different components.

| Exploit | Payload |
|---|---|
| Leverages a vulnerability | Defines the code or functionality |
| Represents the vulnerability-related component | Represents the execution-related component |
| May support payload selection | May be integrated with an exploit |
| Does not describe the payload's complete behavior | Does not independently prove that a vulnerability exists |

### Encoder vs. Evasion

| Encoder | Evasion |
|---|---|
| Transforms payload bytes | Provides specialized evasion-related functionality |
| Historically addresses encoding constraints | Focuses on testing evasion behavior |
| Does not guarantee detection avoidance | Does not guarantee security-control bypass |

---

## 5. Discovering Modules

MSFconsole provides category-specific commands for discovering available modules.

### List modules by category

```text
show auxiliary
show exploits
show payloads
show post
show encoders
show nops
show evasion
```

### Search by module type

```text
search type:auxiliary
search type:exploit
search type:payload
search type:post
search type:encoder
search type:nop
search type:evasion
```

### Inspect a module

```text
info <module_path>
```

The `info` command is useful for reviewing:

- Module name.
- Module type.
- Description.
- Author information.
- References.
- Available options.
- Target information.
- Platform and architecture.
- Documented requirements.

### Search example

```text
search type:auxiliary http
```

This is a discovery example. It does not execute the returned modules.

---

## 6. Understanding the Module Lifecycle

Metasploit modules can participate in different stages of an authorized security assessment.

A simplified conceptual model:

```text
Assessment
    |
    v
Auxiliary
    |
    v
Vulnerability Review
    |
    v
Exploit
    |
    v
Payload (if applicable)
    |
    v
Session (if established)
    |
    v
Post
```

Supporting module types:

```text
Encoder  -> Payload transformation
NOP      -> Low-level supporting functionality
Evasion  -> Detection-control testing
```

**This is a conceptual relationship, not a mandatory execution sequence.**

Not every assessment uses every category.

For example:

- An information-gathering task may only require an auxiliary module.
- A vulnerability validation exercise may involve an exploit module in an isolated lab.
- A post-access assessment requires a compatible session and an appropriate post module.
- Encoder and NOP modules are not required in every exploitation workflow.

---

## 7. Choosing the Right Category

Use the following decision table to understand which category matches a task.

| Assessment Requirement | Relevant Category |
|---|---|
| Discover service information | Auxiliary |
| Review a service for known weaknesses | Auxiliary |
| Validate a vulnerability in an isolated lab | Exploit |
| Understand execution behavior associated with an exploit | Payload |
| Assess an existing authorized session | Post |
| Study payload byte transformations | Encoder |
| Understand architecture-specific NOP functionality | NOP |
| Evaluate endpoint detection controls in a lab | Evasion |

### Selection checklist

Before selecting a module:

1. Identify the assessment objective.
2. Confirm that the environment is authorized.
3. Identify the required module category.
4. Inspect the module documentation.
5. Review platform and architecture compatibility.
6. Review required options and session requirements.
7. Consider stability and potential side effects.
8. Record the result of the assessment.

---

## 8. Common Misconceptions

| Misconception | Correct Understanding |
|---|---|
| Every auxiliary module is harmless | Auxiliary modules can still modify systems or disrupt services |
| Exploit and payload mean the same thing | They have separate responsibilities |
| Every payload creates a session | Some payloads perform other functions |
| Post modules work without a session | They generally require a compatible session |
| Encoders guarantee antivirus bypass | Encoding does not guarantee detection avoidance |
| NOP modules exploit vulnerabilities | They provide supporting low-level functionality |
| Evasion always works | Detection and prevention depend on the environment |
| Every workflow uses all seven categories | Workflows use only the components they require |

---

## 9. Quick Reference

| Command | Purpose |
|---|---|
| `show auxiliary` | List auxiliary modules |
| `show exploits` | List exploit modules |
| `show payloads` | List payload modules |
| `show post` | List post modules |
| `show encoders` | List encoder modules |
| `show nops` | List NOP modules |
| `show evasion` | List evasion modules |
| `search type:auxiliary` | Search auxiliary modules |
| `search type:exploit` | Search exploit modules |
| `search type:payload` | Search payload modules |
| `search type:post` | Search post modules |
| `info <module>` | Inspect module information |

---

## 10. Knowledge Check

Test your understanding of Metasploit module categories.

### Question 1

Which module category is primarily designed for information gathering and supporting assessment tasks?

A. Exploit  
B. Auxiliary  
C. Payload  
D. NOP  

### Question 2

Which component defines the code or functionality associated with successful exploitation?

A. Payload  
B. Encoder  
C. Auxiliary  
D. Post  

### Question 3

Which module category generally requires an existing compatible session?

A. NOP  
B. Encoder  
C. Post  
D. Auxiliary  

### Question 4

What is the primary purpose of an encoder?

A. Establish a session  
B. Transform payload bytes  
C. Discover network services  
D. Validate a database connection  

### Question 5

Which statement about NOP modules is correct?

A. They independently exploit vulnerabilities.  
B. They are used only for information gathering.  
C. They generate architecture-specific no-operation instructions.  
D. They replace exploit modules.

### Answer Key

| Question | Answer |
|---|---|
| 1 | B — Auxiliary |
| 2 | A — Payload |
| 3 | C — Post |
| 4 | B — Transform payload bytes |
| 5 | C — Architecture-specific NOP instructions |

---

## 11. Related References

Continue learning with these documents:

- [MSFconsole Commands](01_Msfconsole_Commands.md)
- [Auxiliary Modules](03_Auxiliary_Modules.md)
- [Exploit Modules](04_Exploit_Modules.md)
- [Payload Types](05_Payload_Types.md)
- [Meterpreter Commands](06_Meterpreter_Commands.md)

---

## 12. Official Resources

- [Metasploit Module Documentation](https://docs.metasploit.com/docs/modules.html)
- [Running Metasploit Modules](https://docs.metasploit.com/docs/using-metasploit/basics/using-metasploit.html)
- [Navigating the Metasploit Codebase](https://docs.metasploit.com/docs/development/get-started/navigating-and-understanding-metasploits-codebase.html)
- [Metasploit Framework Module Constants](https://github.com/rapid7/metasploit-framework/blob/master/lib/msf/core/constants.rb)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
