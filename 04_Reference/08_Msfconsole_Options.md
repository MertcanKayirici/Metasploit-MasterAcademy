
# Msfconsole Options Reference

> A practical reference to Metasploit module options, datastore variables, configuration commands, option validation, and configuration troubleshooting.

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Understanding Module Options](#2-understanding-module-options)
3. [Option Categories](#3-option-categories)
4. [Inspecting Options](#4-inspecting-options)
5. [Understanding Option Tables](#5-understanding-option-tables)
6. [Setting Module Options](#6-setting-module-options)
7. [Global Datastore Options](#7-global-datastore-options)
8. [Removing and Resetting Options](#8-removing-and-resetting-options)
9. [Common Option Types](#9-common-option-types)
10. [Required and Optional Options](#10-required-and-optional-options)
11. [Payload Options](#11-payload-options)
12. [Advanced and Evasion Options](#12-advanced-and-evasion-options)
13. [Option Persistence](#13-option-persistence)
14. [Option Validation](#14-option-validation)
15. [Common Configuration Errors](#15-common-configuration-errors)
16. [Quick Reference](#16-quick-reference)
17. [Knowledge Check](#17-knowledge-check)
18. [Official References](#18-official-references)

---

## 1. Introduction

Metasploit modules use configurable options to define how they operate.

Options allow users to provide information such as:

- Target addresses.
- Network ports.
- Authentication parameters.
- Local interface addresses.
- Payload configuration.
- Timeouts.
- File paths.
- Module-specific settings.

The Metasploit console provides commands for inspecting, changing, and removing these values.

### Why Options Matter

Correct configuration is essential for understanding module behavior.

An incorrect option can cause:

- Connection failures.
- Invalid module configuration.
- Compatibility problems.
- Unexpected network behavior.
- Incorrect test results.

**Important:** Only configure modules for systems and environments covered by your authorization.

---

## 2. Understanding Module Options

When a module is loaded, it registers a collection of options in its datastore.

The datastore stores configuration values used by the active module and other Framework components.

### Example Module Context

```text
msf > use auxiliary/scanner/http/title
msf auxiliary(scanner/http/title) >
```

The prompt indicates that a module is active.

Inspect its configuration:

```text
show options
```

The output displays the options registered by the module.

### Datastore Concept

```text
                 Metasploit Framework
                         |
                         v
                   Active Module
                         |
                         v
                      Datastore
                         |
              +----------+----------+
              |          |          |
              v          v          v
           Option A   Option B   Option C
```

### Option Properties

An option can contain:

| Property | Meaning |
|---|---|
| Name | Identifier used to reference the option |
| Description | Explanation of the option |
| Default | Initial value |
| Required | Whether a value is required |
| Type | Expected value type |
| Constraints | Validation rules |

Not every option table displays every property.

---

## 3. Option Categories

Metasploit organizes options into different categories.

| Category | Description |
|---|---|
| Basic options | Common module configuration |
| Advanced options | Additional module configuration |
| Evasion options | Module-specific evasion-related configuration |
| Payload options | Configuration required by the selected payload |
| Global options | Framework-wide datastore values |

### Basic Options

These are the options normally displayed by:

```text
show options
```

### Advanced Options

These provide additional configuration beyond the basic option set.

Inspect them with:

```text
show advanced
```

### Evasion Options

Some modules expose a separate collection of evasion-related settings.

Inspect them with:

```text
show evasion
```

Availability depends on the active module.

### Payload Options

Exploit modules may expose a second option table for the selected payload.

These options are separate from the exploit module's own configuration.

### Global Options

Global options are stored in the Framework datastore and can be shared across module contexts.

Related reference: [01_Msfconsole_Commands.md](01_Msfconsole_Commands.md)

---

## 4. Inspecting Options

The following commands help inspect module configuration.

| Command | Description |
|---|---|
| `show options` | Displays basic options |
| `options` | Alias for `show options` |
| `show advanced` | Displays advanced options |
| `show evasion` | Displays evasion options |
| `show missing` | Displays required options that are not configured |
| `set` | Displays option values or sets an option |
| `info` | Displays module information |

### Display Basic Options

```text
show options
```

### Display Advanced Options

```text
show advanced
```

### Display Evasion Options

```text
show evasion
```

### Display Missing Required Options

```text
show missing
```

### Display All Datastore Values

```text
set
```

The `set` command without arguments displays the currently configured datastore values.

The `show options` command does not display every possible datastore setting. Use `show advanced`, `show evasion`, and `set` when a more complete configuration review is needed.

### Recommended Inspection Sequence

```text
1. show options
2. show advanced
3. show evasion
4. show missing
5. set
```

Not every module supports every category.

---

## 5. Understanding Option Tables

A typical Metasploit option table looks like this:

```text
Module options:

Name       Current Setting    Required    Description
----       ---------------    --------    -----------
RHOSTS                         yes        Target host(s)
RPORT      80                  yes        Target port
SSL        false               no         Use SSL/TLS
```

This is an illustrative table, not the output of a specific module.

### Column Definitions

| Column | Meaning |
|---|---|
| Name | Option identifier |
| Current Setting | Currently configured value |
| Required | Whether a value is required |
| Description | What the option controls |

### Required Column

- `yes`: A valid value is required.
- `no`: The option is optional.

An optional option can still be important for a particular test.

### Current Setting Column

The current setting may contain:

- A default value.
- A user-provided value.
- An empty value.
- A Framework-provided value.

An empty setting does not always indicate an error. Check whether the option is required.

---

## 6. Setting Module Options

The `set` command assigns a value to an option in the active module's datastore.

### General Syntax

```text
set <OPTION> <VALUE>
```

### Safe Configuration Example

```text
set VERBOSE true
```

This illustrates setting a Boolean-style option. The option must exist in the active module.

### Display a Specific Option

```text
set VERBOSE
```

When a value is omitted, the command displays the current value of the specified option.

### Display Current Datastore Values

```text
set
```

### Important Rules

- Option names are commonly written in uppercase.
- Values must match the expected option type.
- Some options accept multiple values.
- Some options accept paths or file references.
- Module-specific options vary.
- A value being accepted by the console does not guarantee that it is valid for the target environment.

### Configuration Review

After changing a value, inspect the options again:

```text
show options
```

For required-option validation:

```text
show missing
```

---

## 7. Global Datastore Options

Metasploit supports global configuration values.

These values can be shared across module contexts.

### Set a Global Option

```text
setg <OPTION> <VALUE>
```

### Example

```text
setg VERBOSE true
```

This is a configuration illustration. The option must be recognized by the relevant Framework component.

### Inspect Global Options

```text
show options
```

When no module is active, this command displays global options.

### Global vs. Module-Specific Configuration

| Property | `set` | `setg` |
|---|---|---|
| Scope | Active module datastore | Global datastore |
| Command | `set OPTION VALUE` | `setg OPTION VALUE` |
| Intended use | Module-specific configuration | Shared configuration |
| Effect on other modules | Not intended as a global setting | Can affect other module contexts |

### When to Use Global Options

Global settings are useful when a value should be shared across multiple modules.

However, global configuration can also cause confusion if a value is inappropriate for a different module.

**Best practice:** Prefer module-specific settings when a value should apply only to one module.

---

## 8. Removing and Resetting Options

Metasploit provides commands for removing configured values.

### Remove a Module-Specific Option

```text
unset <OPTION>
```

### Remove Multiple Options

```text
unset OPTION_A OPTION_B
```

### Remove All Module Datastore Values

```text
unset all
```

Use this carefully because it clears all entries in the applicable datastore.

### Remove a Global Option

```text
unsetg <OPTION>
```

### Remove All Global Values

```text
unsetg all
```

### Clear a Value Explicitly

The `set` command supports a clear operation:

```text
set -c <OPTION>
```

This explicitly sets the option to `nil`, returning it to its default/unset state as applicable.

### Comparison

| Command | Purpose |
|---|---|
| `unset OPTION` | Removes a module-specific value |
| `unset all` | Clears module datastore entries |
| `unsetg OPTION` | Removes a global value |
| `unsetg all` | Clears global datastore entries |
| `set -c OPTION` | Explicitly clears an option value |

### Configuration Hygiene

After removing or clearing values:

1. Inspect the active module.
2. Review the current settings.
3. Check required options.
4. Confirm that no unintended global value remains.

---

## 9. Common Option Types

Metasploit modules can use different option types.

### Common Types

| Type | Description | Example Value |
|---|---|---|
| String | Text value | `example` |
| Boolean | True or false | `true` |
| Integer | Whole number | `8080` |
| Address | Network address | `192.0.2.10` |
| Port | Network port | `443` |
| Path | Filesystem location | `/tmp/example.txt` |
| Enum | One value from a defined set | `automatic` |
| Array | Multiple values | A list of addresses |

The actual validation rules are defined by the option implementation.

### Boolean Options

Boolean values commonly represent enabled or disabled behavior.

```text
set VERBOSE true
```

### Integer Options

Integer options require numeric values.

```text
set THREADS 5
```

This is an illustrative configuration example. Only use it if the active module defines the option.

### String Options

String options accept text values.

```text
set USER_AGENT ExampleClient
```

### Address and Port Options

Common network-related option names include:

| Option | General Meaning |
|---|---|
| `RHOST` | Remote host |
| `RHOSTS` | Remote hosts |
| `RPORT` | Remote port |
| `LHOST` | Local host or listener address |
| `LPORT` | Local port |
| `SRVHOST` | Local service host |
| `SRVPORT` | Local service port |

These are common conventions, not universal requirements.

---

## 10. Required and Optional Options

Each module defines which options are required.

### Required Options

A required option must have an acceptable value before the module can perform its intended operation.

### Optional Options

An optional option may have a default value or may be left unset.

### Inspect Missing Values

```text
show missing
```

This displays required options that have not been configured.

### Example

```text
Name       Current Setting    Required
----       ---------------    --------
RHOSTS                         yes
RPORT      80                  yes
SSL        false               no
```

In this illustrative table:

- `RHOSTS` is required.
- `RPORT` is required.
- `SSL` is optional.

### Required Does Not Mean Sufficient

A module can have every required option configured and still fail.

Other factors can include:

- Network connectivity.
- Target availability.
- Authentication requirements.
- Platform compatibility.
- Module-specific prerequisites.
- Incorrect assumptions about the environment.

---

## 11. Payload Options

Exploit modules can expose options belonging to both the exploit and the selected payload.

### Two Configuration Layers

```text
                Exploit Module
                      |
             +--------+--------+
             |                 |
             v                 v
       Module Options    Payload Selection
                               |
                               v
                        Payload Options
```

### Example Structure

```text
Module options:

Name       Current Setting    Required
RHOSTS                         yes
RPORT      80                  yes


Payload options:

Name       Current Setting    Required
LHOST                          yes
LPORT      4444                yes
```

This is an illustrative example.

### Why Two Tables Exist

The exploit module and payload have different responsibilities.

| Component | Responsibility |
|---|---|
| Exploit module | Defines the exploit-specific behavior |
| Payload | Defines the post-exploitation payload behavior |
| Module datastore | Holds the active configuration values |

### Inspect Payload Configuration

```text
show options
```

When a compatible payload is selected, the output can include a separate payload options section.

### Common Mistake

Configuring the exploit options while forgetting that the selected payload may have its own required settings.

Related references:

- [04_Exploit_Modules.md](04_Exploit_Modules.md)
- [05_Payload_Types.md](05_Payload_Types.md)

---

## 12. Advanced and Evasion Options

Not every module exposes all options in the basic table.

### Advanced Options

Advanced options provide additional configuration.

Inspect them with:

```text
show advanced
```

Examples of advanced configuration areas can include:

- Connection behavior.
- Timeouts.
- Retry behavior.
- Threading.
- Protocol-specific settings.
- Logging and debugging.

The actual options depend on the module.

### Evasion Options

Some modules expose a separate evasion option category.

Inspect it with:

```text
show evasion
```

These options are module-specific. Their presence does not imply that evasion is appropriate or effective in a particular environment.

### Important Distinction

| Command | Displays |
|---|---|
| `show options` | Basic module options |
| `show advanced` | Advanced module options |
| `show evasion` | Evasion-related module options |
| `show missing` | Missing required options |
| `set` | Current datastore values |

---

## 13. Option Persistence

Metasploit provides configuration-saving functionality.

### Save Configuration

```text
save
```

This saves applicable Framework configuration and datastore settings.

### Load Saved Module Options

The console supports loading saved module options through the module option-loading functionality.

The exact behavior depends on the active module and Framework configuration.

### Set Command Configuration Flags

The `set` command supports additional flags in current Framework implementations.

| Flag | Purpose |
|---|---|
| `-g` | Operate on global datastore variables |
| `-c` | Clear a value by explicitly setting it to `nil` |

The console also provides saved-option management functionality in supported versions.

### Persistence Best Practices

- Avoid saving temporary laboratory values unintentionally.
- Review global settings before beginning a new exercise.
- Do not store secrets in shared screenshots or public logs.
- Keep environment-specific values documented separately.
- Recheck settings after loading a saved configuration.

---

## 14. Option Validation

Option validation determines whether a supplied value satisfies the option's requirements.

### Common Validation Checks

| Validation | Example |
|---|---|
| Presence | Required option is not empty |
| Type | Integer supplied where a number is expected |
| Range | Value outside an allowed range |
| Format | Invalid address or path |
| Enumeration | Unsupported selection |
| Compatibility | Value incompatible with module behavior |

### Validation Workflow

```text
Inspect Module
      |
      v
Show Options
      |
      v
Identify Required Values
      |
      v
Review Option Types
      |
      v
Configure Authorized Lab Values
      |
      v
Show Missing
      |
      v
Review Configuration
```

### Validation Principles

1. Read the option description.
2. Check whether the option is required.
3. Identify its expected data type.
4. Review any default value.
5. Confirm that the value is appropriate for the laboratory.
6. Reinspect the configuration after changes.

A console accepting a value does not necessarily mean that the value is semantically correct.

---

## 15. Common Configuration Errors

| Error | Possible Cause | Recommended Action |
|---|---|---|
| Required option missing | No value was configured | Inspect `show missing` |
| Invalid value | Value does not match expected type | Read the option description |
| Wrong target value | Incorrect module configuration | Recheck the authorized lab details |
| Global value conflict | A shared setting affects the active module | Inspect global configuration |
| Payload option missing | Payload configuration is incomplete | Review the payload options table |
| Advanced setting overlooked | Required behavior depends on an advanced option | Inspect `show advanced` |
| Unexpected default | Module or Framework supplied a default | Review module information |
| Value not retained | Configuration was not saved or loaded | Review persistence behavior |
| Unknown option | Option is not registered in the active context | Inspect module options and metadata |
| Incorrect option scope | Global and module-specific settings were confused | Use the appropriate datastore command |

### Troubleshooting Checklist

- [ ] Confirm the correct module is active.
- [ ] Run `show options`.
- [ ] Run `show advanced`.
- [ ] Run `show evasion` when applicable.
- [ ] Run `show missing`.
- [ ] Run `set` to inspect datastore values.
- [ ] Check whether a global setting is involved.
- [ ] Review the module description.
- [ ] Verify the expected option type.
- [ ] Recheck the configuration before continuing.

---

## 16. Quick Reference

### Inspection Commands

| Command | Purpose |
|---|---|
| `show options` | Show basic options |
| `options` | Alias for basic options |
| `show advanced` | Show advanced options |
| `show evasion` | Show evasion options |
| `show missing` | Show missing required options |
| `set` | Display configured datastore values |
| `info` | Display module details |

### Configuration Commands

| Command | Purpose |
|---|---|
| `set OPTION VALUE` | Set module option |
| `set OPTION` | Display one option's value |
| `setg OPTION VALUE` | Set global option |
| `unset OPTION` | Remove module option |
| `unsetg OPTION` | Remove global option |
| `unset all` | Clear module datastore entries |
| `unsetg all` | Clear global datastore entries |
| `set -c OPTION` | Explicitly clear an option |
| `save` | Save applicable configuration |

### Option Categories

| Category | Inspection Command |
|---|---|
| Basic | `show options` |
| Advanced | `show advanced` |
| Evasion | `show evasion` |
| Missing required | `show missing` |
| Datastore | `set` |
| Global | `show options` outside a module context |

### Essential Concepts

| Concept | Meaning |
|---|---|
| Datastore | Stores configuration values |
| Module option | Setting associated with a module |
| Global option | Shared Framework setting |
| Required option | Must have a valid value |
| Optional option | Does not require an explicit value |
| Advanced option | Additional module configuration |
| Payload option | Setting associated with a selected payload |
| Validation | Checks whether a value meets requirements |

---

## 17. Knowledge Check

### Questions

**1. Which command displays basic module options?**

A. `show sessions`  
B. `show options`  
C. `show jobs`  
D. `show plugins`

**2. Which command displays advanced options?**

A. `show advanced`  
B. `show missing`  
C. `show targets`  
D. `show payloads`

**3. What does `show missing` display?**

A. Missing Framework files  
B. Missing required module options  
C. Missing database records  
D. Missing sessions

**4. Which command sets an option for the active module?**

A. `setg`  
B. `unset`  
C. `set`  
D. `save`

**5. What is the main difference between `set` and `setg`?**

A. They perform identical operations  
B. `set` is module-specific, while `setg` operates on the global datastore  
C. `setg` only displays options  
D. `set` only works with payloads

**6. Which command removes a global option?**

A. `unsetg`  
B. `unset`  
C. `back`  
D. `clear`

**7. Why can an exploit module display two option tables?**

A. It has two targets  
B. It has exploit-module options and payload options  
C. It uses two databases  
D. It has two sessions

**8. Does an optional option always have to be configured?**

A. Yes  
B. No

**9. Which command displays the current datastore values?**

A. `set`  
B. `search`  
C. `jobs`  
D. `sessions`

**10. Does satisfying all required options guarantee successful module operation?**

A. Yes  
B. No

### Answer Key

| Question | Answer |
|---|---|
| 1 | B |
| 2 | A |
| 3 | B |
| 4 | C |
| 5 | B |
| 6 | A |
| 7 | B |
| 8 | B |
| 9 | A |
| 10 | B |

---

## 18. Official References

- [Rapid7 — How to Use a Metasploit Module Appropriately](https://docs.metasploit.com/docs/using-metasploit/basics/how-to-use-a-metasploit-module-appropriately.html)
- [Rapid7 — How to Use Datastore Options](https://docs.metasploit.com/docs/development/developing-modules/module-metadata/how-to-use-datastore-options.html)
- [Rapid7 — Running Modules](https://docs.metasploit.com/docs/using-metasploit/basics/using-metasploit.html)
- [Rapid7 — Setting Module Options](https://docs.metasploit.com/docs/pentesting/metasploit-guide-setting-module-options.html)
- [Metasploit Console Core Command API](https://docs.metasploit.com/api/Msf/Ui/Console/CommandDispatcher/Core.html)
- [Metasploit Framework — Official GitHub Repository](https://github.com/rapid7/metasploit-framework)

**Documentation note:** Console commands and option behavior can evolve. Use the installed Framework version's help output and official documentation when investigating version-specific behavior.

---

## Related Academy References

| Reference | Relationship |
|---|---|
| [01 - Msfconsole Commands](01_Msfconsole_Commands.md) | Console command reference |
| [02 - Module Categories](02_Module_Categories.md) | Module types |
| [04 - Exploit Modules](04_Exploit_Modules.md) | Exploit configuration |
| [05 - Payload Types](05_Payload_Types.md) | Payload configuration |
| [07 - MSFVenom Reference](07_MSFVenom_Reference.md) | Payload generation options |
| [09 - Session Management](09_Session_Management.md) | Session configuration |
| [14 - Common Troubleshooting](14_Common_Troubleshooting.md) | Configuration troubleshooting |
| [15 - Metasploit Workflow](15_Metasploit_Workflow.md) | Practical workflow |

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
