
# MSFVenom Reference

> A practical reference for understanding MSFVenom, its command-line options, payload formats, architecture settings, encoding concepts, and safe artifact handling.

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [MSFVenom Architecture](#2-msfvenom-architecture)
3. [Command Structure](#3-command-structure)
4. [Command-Line Options](#4-command-line-options)
5. [Payload Discovery](#5-payload-discovery)
6. [Output Formats](#6-output-formats)
7. [Platform and Architecture](#7-platform-and-architecture)
8. [Encoders and Encoding](#8-encoders-and-encoding)
9. [Bad Characters](#9-bad-characters)
10. [Payload Size and Templates](#10-payload-size-and-templates)
11. [Staged and Stageless Payloads](#11-staged-and-stageless-payloads)
12. [Handler Compatibility](#12-handler-compatibility)
13. [Safe Artifact Handling](#13-safe-artifact-handling)
14. [Common Errors](#14-common-errors)
15. [Quick Reference](#15-quick-reference)
16. [Knowledge Check](#16-knowledge-check)
17. [Official References](#17-official-references)

---

## 1. Introduction

**MSFVenom** is a command-line utility included with the Metasploit Framework. It combines payload generation and encoding functionality into a single tool.

It replaced two older utilities:

- `msfpayload` — Previously used for payload generation.
- `msfencode` — Previously used for payload encoding.

MSFVenom became their replacement on June 8, 2015.

### Primary Capabilities

| Capability | Description |
|---|---|
| Payload selection | Select an available Framework payload |
| Format conversion | Represent output in a supported format |
| Architecture selection | Specify a target architecture |
| Platform selection | Specify a target operating system |
| Encoder selection | Apply a compatible encoder |
| Bad-character handling | Account for restricted byte values |
| Output management | Save generated data to a file |
| Payload inspection | List payload options and metadata |

### Important Principle

MSFVenom does not automatically make an artifact safe, compatible, undetectable, or suitable for a particular environment.

Always validate artifacts in an isolated, authorized laboratory.

---

## 2. MSFVenom Architecture

MSFVenom operates as a standalone payload-generation interface to Metasploit Framework components.

Its general processing model is:

```text
                    MSFVenom
                       |
              Payload Selection
                       |
              Configuration
                       |
             Platform / Architecture
                       |
              Optional Encoding
                       |
                Output Format
                       |
                Artifact Output
```

### Main Components

| Component | Responsibility |
|---|---|
| Payload module | Defines the payload functionality |
| Payload options | Supplies module-specific configuration |
| Encoder | Transforms payload representation |
| Platform | Identifies the intended operating system |
| Architecture | Identifies the intended CPU architecture |
| Formatter | Produces the requested output representation |
| Output handler | Writes the result to a file or standard output |

### MSFVenom and Msfconsole

| MSFVenom | Msfconsole |
|---|---|
| Command-line payload utility | Interactive Framework console |
| Payload generation and formatting | Module discovery and execution |
| Payload and encoder discovery | Exploit, auxiliary, and post-module management |
| File-oriented workflow | Session and job management |

Related reference: [01_Msfconsole_Commands.md](01_Msfconsole_Commands.md)

---

## 3. Command Structure

The general command structure is:

```text
msfvenom [options] [payload-specific options]
```

The main options determine:

- Which payload is selected.
- Which platform and architecture are relevant.
- Which output representation is requested.
- Whether an encoder is specified.
- Where the output is saved.

### Conceptual Command Breakdown

| Element | Purpose |
|---|---|
| `msfvenom` | Starts the utility |
| `-p` | Selects a payload |
| `-f` | Selects an output format |
| `-a` | Specifies architecture |
| `--platform` | Specifies platform |
| `-e` | Selects an encoder |
| `-o` | Specifies an output path |

This document uses option descriptions and discovery commands rather than providing deployable payload-generation recipes.

### Help

Display the options supported by the installed version:

```bash
msfvenom --help
```

or:

```bash
msfvenom -h
```

**Version note:** Available options can change between Framework releases. The local help output is the authoritative reference for the installed version.

---

## 4. Command-Line Options

The following table summarizes commonly encountered MSFVenom options.

| Option | Long Form | Description |
|---|---|---|
| `-p` | `--payload` | Selects a payload |
| `-f` | `--format` | Selects output format |
| `-a` | `--arch` | Specifies architecture |
| `-e` | `--encoder` | Selects an encoder |
| `-i` | `--iterations` | Specifies encoding iterations |
| `-b` | `--bad-chars` | Specifies characters to avoid |
| `-o` | `--out` | Specifies output file |
| `-l` | `--list` | Lists Framework components |
| `-s` | `--space` | Sets a maximum output size |
| `-x` | `--template` | Specifies an executable template |
| `-k` | `--keep` | Requests template behavior preservation |
| `-n` | `--nopsled` | Specifies a NOP sled length |
| `-c` | `--add-code` | Specifies additional Win32 shellcode |
| `-v` | `--var-name` | Sets a variable name for applicable formats |
| `-t` | `--timeout` | Sets the standard-input reading timeout |
| `-h` | `--help` | Displays help |

Additional options may include:

- `--list-options`
- `--platform`
- `--encoder-space`
- `--smallest`
- `--encrypt`
- `--encrypt-key`
- `--encrypt-iv`
- `--pad-nops`
- `--service-name`
- `--sec-name`
- `--refresh-cache`

### Option Categories

| Category | Options |
|---|---|
| Payload selection | `-p` |
| Discovery | `-l`, `--list-options` |
| Output | `-f`, `-o`, `-v` |
| Compatibility | `-a`, `--platform` |
| Encoding | `-e`, `-i`, `-b` |
| Size constraints | `-s`, `--encoder-space` |
| Template handling | `-x`, `-k` |
| Other configuration | `-n`, `-c`, `-t` |

---

## 5. Payload Discovery

MSFVenom can list available Framework components without generating an artifact.

### List Payloads

```bash
msfvenom --list payloads
```

### List Encoders

```bash
msfvenom --list encoders
```

### List Output Formats

```bash
msfvenom --list formats
```

### List Platforms

```bash
msfvenom --list platforms
```

### List Architectures

```bash
msfvenom --list archs
```

### List NOP Modules

```bash
msfvenom --list nops
```

### List Available Categories

```bash
msfvenom --list all
```

### Inspect Payload Options

The `--list-options` option displays the standard, advanced, and evasion options associated with a selected payload.

Use it as an inspection mechanism when studying module configuration.

### Discovery Workflow

```text
Start
  |
  v
Display Help
  |
  v
List Available Payloads
  |
  v
Inspect Payload Metadata
  |
  v
Review Required Options
  |
  v
Check Compatibility
```

**Remember:** A payload appearing in the list does not mean it is compatible with every platform, architecture, or output format.

---

## 6. Output Formats

The `-f` option selects the representation of the output.

The exact supported formats depend on the installed Framework version.

### Common Format Families

| Format | General Representation |
|---|---|
| `raw` | Raw binary data |
| `exe` | Windows executable representation |
| `elf` | ELF executable representation |
| `dll` | Windows dynamic-link library representation |
| `c` | C-style byte representation |
| `python` | Python-compatible representation |
| `ruby` | Ruby-compatible representation |
| `hex` | Hexadecimal representation |
| `psh` | PowerShell-compatible representation |
| `asp` | ASP-compatible representation |

Some formats are executable containers, while others are source-code or data representations.

### Important Distinctions

- A file extension does not prove that the file contains valid executable content.
- A format may not support every payload or architecture.
- Format availability can change between releases.
- Successful output generation does not prove runtime compatibility.

### Inspect Supported Formats

```bash
msfvenom --list formats
```

Always inspect the local list instead of relying on a static format list.

---

## 7. Platform and Architecture

Platform and architecture are separate compatibility properties.

### Platform

The platform describes the intended operating system environment.

Examples include:

- Windows
- Linux
- Android
- macOS
- Unix

### Architecture

Architecture describes the CPU instruction-set environment.

Examples include:

- `x86`
- `x64`
- `arm`
- `aarch64`

The exact identifiers depend on Framework support.

### Compatibility Matrix

| Platform | Example Architecture |
|---|---|
| Windows | x86, x64 |
| Linux | x86, x64, ARM |
| Android | ARM, ARM64 |
| macOS | x64, ARM64 |

This table is illustrative, not a guarantee that every combination is supported by every payload.

### Common Compatibility Problems

| Problem | Possible Explanation |
|---|---|
| Architecture mismatch | Payload and target CPU architecture differ |
| Platform mismatch | Payload targets a different operating system |
| Unsupported combination | Framework does not provide the requested combination |
| Format incompatibility | Selected format cannot represent the selected payload |
| Runtime failure | Target environment does not satisfy payload requirements |

### Discovery

```bash
msfvenom --list platforms
```

```bash
msfvenom --list archs
```

---

## 8. Encoders and Encoding

An encoder transforms the representation of payload data.

In Metasploit, encoders can be used for compatibility requirements and certain byte-level constraints.

### Encoder-Related Options

| Option | Purpose |
|---|---|
| `-e` | Selects an encoder |
| `-i` | Specifies the number of encoding iterations |
| `-b` | Specifies bad characters to avoid |
| `--encoder-space` | Sets the maximum encoded output size |

### List Encoders

```bash
msfvenom --list encoders
```

### Encoding Is Not Encryption

These concepts should not be confused.

| Encoding | Encryption |
|---|---|
| Changes data representation | Protects data through cryptographic transformation |
| May be reversible without a secret | Normally requires cryptographic key material |
| Does not inherently provide confidentiality | Designed to provide confidentiality |
| Does not guarantee antivirus evasion | Is not itself an antivirus-evasion guarantee |

### Encoding and Detection

Encoding should never be treated as a reliable antivirus or endpoint-detection bypass.

Security products may identify payload behavior, structural characteristics, or other indicators independently of simple byte representation.

**Defensive takeaway:** Evaluate detection through controlled security testing rather than assuming that additional encoding iterations make an artifact undetectable.

---

## 9. Bad Characters

A bad character is a byte value that cannot safely appear in a particular data-handling context.

This is especially relevant when data passes through software components that interpret or modify certain byte values.

### Why Bad Characters Matter

Examples of possible causes include:

- Null-terminated string handling.
- Input validation.
- Character conversion.
- Protocol parsing.
- Application-specific filtering.
- Buffer-handling limitations.

### Related Option

`-b` specifies byte values that should be avoided.

### Important Considerations

- Bad characters are context-dependent.
- A character restricted by one application may be valid in another.
- Avoiding a byte does not guarantee payload compatibility.
- The selected encoder must support the relevant architecture and requirements.

### Defensive Perspective

When investigating a byte-handling issue:

1. Identify the component processing the input.
2. Determine which bytes are modified or rejected.
3. Review the input-handling implementation.
4. Reproduce the behavior in an isolated test environment.
5. Document the observed restrictions.

---

## 10. Payload Size and Templates

MSFVenom provides options related to output size and executable templates.

### Size-Related Options

| Option | Description |
|---|---|
| `-s` | Sets a maximum resulting payload size |
| `--encoder-space` | Sets a maximum encoded payload size |
| `--smallest` | Requests the smallest possible payload using available encoders |

### Template-Related Options

| Option | Description |
|---|---|
| `-x` | Specifies a custom executable template |
| `-k` | Requests preservation of template behavior |
| `--service-name` | Specifies a service name for applicable service binaries |
| `--sec-name` | Specifies a section name for applicable Windows binaries |

### Template Considerations

Executable templates introduce additional compatibility and security considerations.

Before examining a template in a laboratory:

- Verify its origin.
- Calculate and record its hash.
- Confirm that it is an authorized test artifact.
- Inspect its architecture and executable format.
- Preserve the original file.
- Avoid executing unknown templates on production systems.

### Size Constraints

A smaller output is not automatically more compatible or more reliable.

Output size can be affected by:

- Payload characteristics.
- Architecture.
- Encoder selection.
- Output format.
- Template requirements.
- Framework implementation details.

---

## 11. Staged and Stageless Payloads

Metasploit payloads can use different delivery structures.

### Staged Payload

A staged payload separates the initial component from the larger payload functionality.

Conceptually:

```text
Initial Component
       |
       v
Stage Delivery
       |
       v
Full Payload Functionality
```

### Stageless Payload

A stageless payload contains the required payload components together.

Conceptually:

```text
Complete Payload
       |
       v
Payload Execution
```

### Comparison

| Property | Staged | Stageless |
|---|---|---|
| Structure | Multiple components | Combined component |
| Initial size | Often smaller | Often larger |
| Delivery | Requires stage delivery | Does not require a separate stage |
| Compatibility | Depends on stage support | Depends on complete payload support |
| Network behavior | May require additional communication | Depends on payload implementation |

### Naming Conventions

Metasploit payload names can indicate whether a payload is staged or stageless.

Common naming patterns include:

- `reverse_tcp`
- `reverse_tcp` with an explicit staged payload path
- `reverse_tcp` with a `shell` or `meterpreter` component
- `reverse_tcp` with a `_stager` or `_stage` naming distinction in applicable modules

Do not infer the complete behavior from a shortened name alone. Inspect the actual module metadata.

Related reference: [05_Payload_Types.md](05_Payload_Types.md)

---

## 12. Handler Compatibility

A generated artifact and its corresponding Metasploit handler must be compatible.

Compatibility can depend on:

- Payload module identity.
- Platform.
- Architecture.
- Transport.
- Connection configuration.
- Staged or stageless structure.
- Required payload options.

### Compatibility Checklist

| Check | Question |
|---|---|
| Payload | Is the intended payload identified correctly? |
| Platform | Does the target environment match? |
| Architecture | Does the CPU architecture match? |
| Transport | Is the expected communication method supported? |
| Options | Are the required configuration values understood? |
| Handler | Does the handler correspond to the payload? |
| Environment | Are laboratory networking conditions appropriate? |

### Common Mistake

Selecting a handler based only on a familiar payload family name can produce a mismatch.

Always inspect the complete payload identity and its documented options.

Related references:

- [05_Payload_Types.md](05_Payload_Types.md)
- [09_Session_Management.md](09_Session_Management.md)

---

## 13. Safe Artifact Handling

Payload artifacts must be treated as potentially dangerous files.

### Artifact Handling Checklist

- [ ] Generate artifacts only in authorized environments.
- [ ] Use isolated virtual machines or dedicated laboratory systems.
- [ ] Keep generated files outside production directories.
- [ ] Record the artifact's purpose and test scope.
- [ ] Calculate a SHA-256 hash.
- [ ] Record the Framework version.
- [ ] Record relevant configuration metadata.
- [ ] Do not distribute artifacts without authorization.
- [ ] Remove temporary artifacts after the exercise.
- [ ] Document any observed security-product detections.

### Calculate SHA-256

Linux:

```bash
sha256sum artifact.bin
```

Windows PowerShell:

```powershell
Get-FileHash .\artifact.bin -Algorithm SHA256
```

### Suggested Artifact Record

| Field | Example |
|---|---|
| Artifact ID | LAB-ART-001 |
| Purpose | Isolated compatibility test |
| Framework version | Locally installed version |
| Payload identifier | Documented module identifier |
| Platform | Recorded target platform |
| Architecture | Recorded target architecture |
| Output format | Recorded format |
| SHA-256 | Calculated hash |
| Test environment | Isolated virtual machine |
| Authorization | Approved laboratory exercise |

---

## 14. Common Errors

| Error | Possible Cause | Recommended Investigation |
|---|---|---|
| Unknown payload | Invalid or unavailable payload name | Inspect the payload list |
| Invalid format | Unsupported output format | Inspect available formats |
| Encoder not found | Invalid encoder identifier | Inspect available encoders |
| Architecture mismatch | Incompatible architecture selection | Review payload metadata |
| Platform mismatch | Incompatible platform selection | Review supported platforms |
| Output too large | Size constraint exceeded | Inspect size-related options |
| Bad character constraint failure | No compatible transformation found | Review application-specific byte restrictions |
| Missing required option | Payload configuration incomplete | Inspect payload options |
| Permission denied | Output directory is not writable | Check directory permissions |
| Invalid option | Option is unavailable or misspelled | Review local help |
| Template error | Invalid or incompatible template | Inspect the template format and architecture |

### Troubleshooting Workflow

```text
Identify the Error
       |
       v
Read the Complete Error Message
       |
       v
Check Local MSFVenom Help
       |
       v
Inspect Payload Metadata
       |
       v
Verify Platform and Architecture
       |
       v
Verify Output Format
       |
       v
Review File Permissions
       |
       v
Document the Result
```

### Diagnostic Commands

```bash
msfvenom --help
```

```bash
msfvenom --list payloads
```

```bash
msfvenom --list encoders
```

```bash
msfvenom --list formats
```

```bash
msfvenom --list platforms
```

These commands support local discovery and inspection without requiring payload generation.

---

## 15. Quick Reference

### Discovery Commands

| Command | Purpose |
|---|---|
| `msfvenom -h` | Display help |
| `msfvenom --list payloads` | List payloads |
| `msfvenom --list encoders` | List encoders |
| `msfvenom --list formats` | List output formats |
| `msfvenom --list platforms` | List platforms |
| `msfvenom --list archs` | List architectures |
| `msfvenom --list nops` | List NOP modules |
| `msfvenom --list all` | List supported categories |

### Important Options

| Option | Meaning |
|---|---|
| `-p` | Payload |
| `-f` | Format |
| `-a` | Architecture |
| `--platform` | Platform |
| `-e` | Encoder |
| `-i` | Encoding iterations |
| `-b` | Bad characters |
| `-o` | Output path |
| `-s` | Maximum size |
| `-x` | Executable template |
| `-k` | Preserve template behavior |

### Core Concepts

| Concept | Remember |
|---|---|
| Payload | Defines the functionality |
| Encoder | Transforms representation |
| Format | Defines output representation |
| Platform | Defines operating system compatibility |
| Architecture | Defines CPU compatibility |
| Bad character | Byte value restricted by a processing context |
| Staged | Separates initial component and stage |
| Stageless | Combines payload components |
| Handler | Receives or manages the corresponding payload connection |

---

## 16. Knowledge Check

### Questions

**1. What is MSFVenom?**

A. A network scanner  
B. A combined payload-generation and encoding utility  
C. A database server  
D. A packet analyzer  

**2. Which older utilities did MSFVenom replace?**

A. Nmap and Netcat  
B. msfconsole and msfdb  
C. msfpayload and msfencode  
D. Meterpreter and Mimikatz  

**3. Which option selects a payload?**

A. `-p`  
B. `-f`  
C. `-o`  
D. `-i`  

**4. Which option lists available output formats?**

A. `--list archs`  
B. `--list formats`  
C. `--list payloads`  
D. `--list nops`  

**5. What does the `-a` option specify?**

A. Output file  
B. Encoder  
C. Architecture  
D. Payload format  

**6. Does encoding guarantee antivirus evasion?**

A. Yes  
B. No  

**7. What is a bad character?**

A. A byte value restricted by a particular processing context  
B. A corrupted executable  
C. A failed network connection  
D. An invalid operating system  

**8. What is the main difference between staged and stageless payloads?**

A. One uses Windows and the other uses Linux  
B. One separates components while the other combines them  
C. One always requires encryption  
D. There is no difference  

**9. Why should artifact hashes be recorded?**

A. To change the artifact's architecture  
B. To verify file integrity and identify the exact artifact  
C. To improve network connectivity  
D. To select an encoder  

**10. What should you do when an option is unavailable?**

A. Assume the command is correct  
B. Ignore the error  
C. Inspect the installed version's help output  
D. Execute the command repeatedly  

### Answer Key

| Question | Answer |
|---|---|
| 1 | B |
| 2 | C |
| 3 | A |
| 4 | B |
| 5 | C |
| 6 | B |
| 7 | A |
| 8 | B |
| 9 | B |
| 10 | C |

---

## 17. Official References

- [Rapid7 Documentation — How to Use MSFVenom](https://docs.metasploit.com/docs/using-metasploit/basics/how-to-use-msfvenom.html)
- [Metasploit Framework — Official GitHub Repository](https://github.com/rapid7/metasploit-framework)
- [MSFVenom Source Code](https://github.com/rapid7/metasploit-framework/blob/master/msfvenom)
- [Metasploit Framework Documentation](https://docs.metasploit.com/)

**Documentation note:** MSFVenom options, supported formats, and module availability can change. Consult the help output and component lists from the installed version.

---

## Related Academy References

| Reference | Relationship |
|---|---|
| [01 - Msfconsole Commands](01_Msfconsole_Commands.md) | Framework console commands |
| [04 - Exploit Modules](04_Exploit_Modules.md) | Exploit module architecture |
| [05 - Payload Types](05_Payload_Types.md) | Payload structure and types |
| [06 - Meterpreter Commands](06_Meterpreter_Commands.md) | Meterpreter functionality |
| [08 - Msfconsole Options](08_Msfconsole_Options.md) | Module configuration |
| [09 - Session Management](09_Session_Management.md) | Session concepts |
| [14 - Common Troubleshooting](14_Common_Troubleshooting.md) | Troubleshooting workflows |
| [15 - Metasploit Workflow](15_Metasploit_Workflow.md) | End-to-end methodology |

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
