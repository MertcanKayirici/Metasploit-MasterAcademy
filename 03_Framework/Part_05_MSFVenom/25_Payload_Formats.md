
# 25. Payload Formats

## 1. Introduction

Payload formats define how a payload is represented as an output artifact.

In Metasploit, a payload has an internal architecture and can be represented in different output formats depending on the target platform, architecture, and intended laboratory use.

Understanding output formats is important because selecting a compatible payload architecture does not automatically guarantee that the generated artifact is compatible with the intended environment.

This lesson explores common output formats, their characteristics, compatibility considerations, and validation principles.

> **Learning Objective:** Understand the distinction between payload architecture and output format, recognize common format categories, and evaluate generated artifacts safely in an authorized laboratory.

---

## 2. Payload Architecture vs. Output Format

These two concepts are related, but they describe different properties.

| Concept | Description |
|---|---|
| Payload Architecture | Defines the internal behavior and execution model of a payload |
| Output Format | Defines how the payload is represented as an artifact |
| Platform | Identifies the operating system environment |
| Architecture | Identifies the processor architecture |
| File Extension | Provides a filename suffix, but does not prove the actual file format |

### Example

Consider a hypothetical payload intended for a 64-bit Linux environment.

Its architecture and platform describe its compatibility requirements.

Its output format describes how the resulting artifact is represented.

Conceptually:

```text
Payload
   |
   +-- Architecture
   |      |
   |      +-- Singles / Stagers / Stages
   |
   +-- Platform
   |      |
   |      +-- Linux
   |
   +-- Output Format
          |
          +-- ELF
          +-- Raw
```

The same general payload concept can have different representations when the framework and selected payload support those formats.

**Important:** Not every payload supports every output format.

---

## 3. Understanding Output Format Categories

Output formats can be grouped by the type of artifact they represent.

### 3.1 Native Executable Formats

Native executable formats are designed for operating systems and their executable loading mechanisms.

| Format | Typical Environment | Description |
|---|---|---|
| EXE | Windows | Windows executable file format |
| ELF | Linux and other Unix-like systems | Executable and Linkable Format |
| Mach-O | macOS | Native executable format used by Apple operating systems |

#### EXE

EXE is commonly associated with Windows executable files.

Characteristics:

- Uses the Windows PE (Portable Executable) format.
- Contains executable code and associated metadata.
- Depends on platform and architecture compatibility.
- Can be inspected using PE analysis tools.

#### ELF

ELF is widely used on Linux and other Unix-like systems.

Characteristics:

- Supports executable files, object files, and shared libraries.
- Contains structured headers and sections.
- Includes architecture and linking information.
- Can be inspected using ELF analysis tools.

#### Mach-O

Mach-O is the native executable format used by macOS.

Characteristics:

- Supports executable applications and libraries.
- Contains structured load commands.
- Supports multiple CPU architectures and universal binaries.
- Requires compatibility with the intended macOS environment.

---

### 3.2 Library and Shared Module Formats

Some output formats represent libraries or modules rather than standalone applications.

| Format | Environment | Description |
|---|---|---|
| DLL | Windows | Dynamic Link Library |
| SO | Linux | Shared object library |
| DYLIB | macOS | Dynamic library |

#### DLL

A Dynamic Link Library contains code and resources that can be loaded by compatible Windows applications or system components.

Important characteristics:

- Uses the Windows PE format.
- Can export functions.
- Depends on compatible architecture and loading behavior.
- Is not equivalent to a standalone EXE application.

#### SO

A shared object is a dynamically linked library commonly used on Linux.

Important characteristics:

- Uses ELF conventions.
- Can expose symbols for other programs.
- Depends on compatible architecture and runtime libraries.
- Is different from a standalone ELF executable.

**Security Note:** Library formats should be studied through static inspection and controlled test applications. Do not load unknown libraries into production processes.

---

### 3.3 Raw Output

Raw output represents payload data without packaging it into a conventional executable container.

Characteristics:

- Does not necessarily include an executable file header.
- May contain machine-code bytes or another raw representation.
- Requires an appropriate interpretation by the consuming environment.
- Does not automatically provide a complete standalone executable.

Raw output is particularly useful when studying the difference between payload content and executable packaging.

**Important:** Raw bytes should never be assumed to be directly executable.

---

### 3.4 Script-Based Formats

Script-oriented formats represent content using a scripting language or script-compatible structure.

Examples include:

| Format | Associated Environment |
|---|---|
| Python | Python runtime |
| PowerShell | Windows PowerShell / PowerShell |
| ASP | Classic ASP environments |
| ASPX | ASP.NET environments |
| PHP | PHP runtime |
| JSP | Java web environments |

Availability and support depend on the installed Metasploit version and the selected payload.

#### Python

Python output represents content in a Python-compatible form.

Considerations:

- Requires a compatible Python runtime.
- Runtime versions may affect compatibility.
- Source code can be reviewed before execution.
- Dependencies and environment assumptions must be evaluated.

#### PowerShell

PowerShell is a scripting environment commonly associated with Windows administration and automation.

Considerations:

- Depends on the available PowerShell environment.
- Execution policies and security controls may affect behavior.
- Script content should be inspected before laboratory testing.
- PowerShell versions may differ in capabilities.

#### ASP and ASPX

ASP and ASPX are associated with web application environments.

They represent different technologies:

- ASP is associated with classic Active Server Pages.
- ASPX is associated with ASP.NET Web Forms and the ASP.NET application model.

A filename extension alone does not prove that a file is valid or compatible with a particular web server.

#### PHP and JSP

PHP and JSP represent server-side scripting environments.

Their interpretation depends on the corresponding runtime and server configuration.

Do not assume that a script file is a standalone executable.

---

### 3.5 Android and Application Package Formats

Some Metasploit versions and payload modules support Android-related output formats.

| Format | Description |
|---|---|
| APK | Android application package |

An APK is an Android application package.

It contains application components and metadata required by the Android application ecosystem.

Important considerations:

- Android version compatibility matters.
- Package structure and signing requirements matter.
- Runtime permissions affect application behavior.
- Device security controls can restrict installation or execution.

For this academy, Android artifacts should be examined only in an isolated emulator or explicitly authorized test environment.

---

## 4. File Extensions vs. Actual File Formats

A file extension is a naming convention.

It does not independently establish the underlying file structure.

For example:

```text
sample.exe
sample.dll
sample.bin
sample.txt
```

These names do not prove that the files contain valid EXE, DLL, binary, or text data.

The actual format must be determined by examining the file's internal structure.

### Why This Matters

A file can:

- Have an incorrect extension.
- Contain a different format than expected.
- Be incomplete or corrupted.
- Have an invalid header.
- Be incompatible with the intended platform.

### Example

A file named:

```text
report.exe
```

may not contain a valid Windows PE executable.

The filename is not sufficient evidence.

**Professional Rule:** Validate the artifact itself rather than trusting its filename.

---

## 5. Format Compatibility

Output format selection depends on multiple compatibility dimensions.

| Dimension | Question |
|---|---|
| Payload | Does the selected payload support the requested format? |
| Platform | Is the artifact intended for the correct operating system? |
| Architecture | Is the target architecture compatible? |
| Runtime | Does the environment provide the required runtime? |
| Dependencies | Are required libraries or components available? |
| Version | Does the target environment support the relevant features? |

### Compatibility Matrix

The following table describes common format associations, not a guarantee of Metasploit module support.

| Format | Typical Platform | Typical Interpretation |
|---|---|---|
| EXE | Windows | Native executable |
| DLL | Windows | Dynamic library |
| ELF | Linux / Unix-like | Native executable or object |
| SO | Linux / Unix-like | Shared library |
| Mach-O | macOS | Native executable or library |
| Python | Multiple platforms | Python source or script |
| PowerShell | Primarily Windows, also cross-platform | PowerShell script |
| ASP / ASPX | Web server environments | Server-side web application content |
| PHP | Web server environments | PHP script |
| JSP | Java web environments | Java web application content |
| APK | Android | Application package |
| Raw | Depends on the payload | Unpackaged data |

### Compatibility Is Not Guaranteed

A format being associated with a platform does not mean that every payload can be converted into that format.

Compatibility must be checked against the installed framework version and the selected payload's documented capabilities.

---

## 6. Understanding Metasploit Format Information

Metasploit provides informational options that help users inspect supported formats.

Examples:

```bash
msfvenom --list formats
```

Displays the output formats recognized by the installed version.

```bash
msfvenom --list platforms
```

Displays supported platform identifiers.

```bash
msfvenom --list archs
```

Displays architecture identifiers.

These commands are informational. Their results may vary across releases.

### Why Version Awareness Matters

Metasploit evolves over time.

Consequently:

- Available formats can change.
- Payload compatibility can change.
- Some formats may be deprecated.
- Documentation may describe behavior that differs from an older installation.

Always compare local framework information with the documentation for the installed version.

---

## 7. Output Format Selection Principles

Choosing an output format should be based on documented requirements rather than assumptions.

Use the following decision process in an authorized laboratory:

```text
Identify the Test Environment
          |
          v
Determine the Platform
          |
          v
Determine the Architecture
          |
          v
Identify the Required Artifact Type
          |
          v
Check Payload Compatibility
          |
          v
Check Runtime Requirements
          |
          v
Validate the Result
```

### Selection Checklist

Before evaluating an artifact, consider:

- [ ] Is the laboratory environment explicitly authorized?
- [ ] Is the target platform known?
- [ ] Is the target architecture known?
- [ ] Is the required artifact type documented?
- [ ] Does the selected payload support that format?
- [ ] Are runtime requirements understood?
- [ ] Can the generated artifact be inspected safely?
- [ ] Is the artifact stored in an isolated laboratory directory?

---

## 8. Artifact Validation

Artifact validation determines whether an output matches its expected properties.

Validation should begin with static inspection.

### 8.1 File Identification

On Linux, the `file` utility can identify many common file formats.

Example:

```bash
file sample.bin
```

This examines the file's contents and reports its likely type.

The result is an identification aid, not a complete security assessment.

### 8.2 File Metadata

Useful metadata includes:

- File size.
- File extension.
- File permissions.
- Creation and modification timestamps.
- Hash values.

Example:

```bash
sha256sum sample.bin
```

A SHA-256 hash can be used to identify an artifact and verify whether it changes between analysis stages.

### 8.3 Static Inspection

Different file formats require different inspection tools.

| Artifact | Example Inspection Tool |
|---|---|
| PE / EXE / DLL | PE-bear, Detect It Easy |
| ELF / SO | readelf, objdump |
| Mach-O | otool |
| APK | JADX, APKTool |
| Scripts | Text editor or source analyzer |
| Raw binary | Hex editor |

These tools help identify structure, metadata, dependencies, and potentially suspicious content.

### 8.4 Hash Documentation

A simple artifact record might look like this:

| Field | Example |
|---|---|
| Artifact Name | sample.bin |
| Expected Format | ELF |
| Actual Identification | ELF 64-bit |
| SHA-256 | Recorded hash |
| Inspection Status | Completed |
| Test Environment | Isolated Linux VM |

Do not treat a matching file type or hash as proof that an artifact is harmless.

---

## 9. Common Format Problems

| Problem | Possible Explanation | Recommended Investigation |
|---|---|---|
| Unsupported format | Selected payload does not support the requested output | Review payload compatibility |
| Invalid executable | Artifact structure is incomplete or incompatible | Inspect file headers |
| Wrong architecture | Artifact and environment architectures differ | Compare architecture metadata |
| Runtime missing | Required interpreter or runtime is unavailable | Review dependencies |
| Incorrect extension | Filename does not match actual content | Identify the file using its contents |
| Corrupted artifact | Output may be incomplete or damaged | Compare file size and hash |
| Platform mismatch | Artifact is intended for another operating system | Review platform metadata |
| Version mismatch | Framework or runtime versions differ | Check version-specific documentation |

### Troubleshooting Workflow

```text
Unexpected Artifact
       |
       v
Check File Existence
       |
       v
Inspect File Type
       |
       v
Inspect Architecture
       |
       v
Review Dependencies
       |
       v
Compare Against Expected Format
       |
       v
Document the Result
```

Avoid repeatedly changing format options without first identifying the underlying incompatibility.

---

## 10. Safe Artifact Handling

Generated security-testing artifacts must be treated as potentially dangerous.

Follow these principles:

1. Generate artifacts only for explicitly authorized laboratory work.
2. Use isolated virtual machines or dedicated test environments.
3. Do not upload unknown artifacts to public file-sharing services.
4. Do not execute unknown artifacts on production systems.
5. Keep generated artifacts in a clearly identified directory.
6. Record hashes and relevant metadata.
7. Remove temporary artifacts when the laboratory exercise is complete.
8. Follow organizational policies for malware handling and sample retention.

### Suggested Laboratory Directory

```text
metasploit-lab/
│
├── documentation/
│   ├── environment.md
│   └── test-results.md
│
├── artifacts/
│   └── generated-samples/
│
├── analysis/
│   ├── metadata/
│   └── static-inspection/
│
└── reports/
    └── artifact-validation.md
```

This structure separates generated artifacts from inspection results and documentation.

---

## 11. Practical Exercises

These exercises focus on format recognition and static analysis. They do not require generating or executing payloads.

### Exercise 1: Identify the Format

Identify the typical file format associated with each extension.

| Filename | Your Answer |
|---|---|
| application.exe | ? |
| library.dll | ? |
| program.elf | ? |
| module.so | ? |
| application.apk | ? |
| script.py | ? |
| page.aspx | ? |

### Exercise 2: Architecture vs. Format

Explain the difference between:

- Payload architecture.
- Output format.
- Target platform.

Provide one example of each.

### Exercise 3: File Identification

Using a harmless sample file in your laboratory, investigate:

```bash
file sample.bin
sha256sum sample.bin
```

Record:

- Detected format.
- File size.
- SHA-256 hash.
- Whether the detected format matches the expected format.

### Exercise 4: Compatibility Analysis

A hypothetical laboratory environment has these properties:

```text
Operating System: Linux
Architecture: x86_64
Required Artifact: Shared Library
```

Answer:

1. Which general library format is associated with this environment?
2. What does architecture compatibility mean?
3. Why should dependencies be checked?
4. Why is the file extension insufficient evidence?

### Exercise 5: Build a Validation Record

Create a Markdown report containing:

- Artifact name.
- Expected format.
- Actual detected format.
- Architecture.
- SHA-256 hash.
- Inspection tools.
- Validation result.
- Notes and limitations.

---

## 12. Knowledge Check

### Question 1

What does an output format describe?

A. The target's network address  
B. How a payload is represented as an artifact  
C. The user's account permissions  
D. The network protocol  

### Question 2

Which format is commonly associated with Windows executable files?

A. ELF  
B. APK  
C. EXE  
D. Mach-O  

### Question 3

What is ELF commonly associated with?

A. Linux and Unix-like systems  
B. Android package installation only  
C. Windows registry files  
D. PowerShell scripts  

### Question 4

What is a DLL?

A. A Linux executable  
B. A Windows dynamic library  
C. An Android application package  
D. A Python interpreter  

### Question 5

Does a `.exe` extension prove that a file is a valid Windows executable?

A. Yes  
B. No  

### Question 6

Which command can help identify a file's format on Linux?

A. `file`  
B. `mkdir`  
C. `whoami`  
D. `pwd`  

### Question 7

What does a SHA-256 hash help with?

A. Automatically making an artifact safe  
B. Identifying and comparing file contents  
C. Changing an executable's architecture  
D. Installing missing dependencies  

### Question 8

What should be checked before evaluating an artifact?

A. Only its filename  
B. Only its file size  
C. Platform, architecture, format, and dependencies  
D. Only its creation date  

---

## 13. Answer Key

| Question | Correct Answer |
|---|---|
| 1 | B |
| 2 | C |
| 3 | A |
| 4 | B |
| 5 | B |
| 6 | A |
| 7 | B |
| 8 | C |

### Exercise Answers

**Exercise 1**

| Filename | Typical Format |
|---|---|
| application.exe | Windows PE |
| library.dll | Windows PE DLL |
| program.elf | ELF |
| module.so | ELF shared object |
| application.apk | Android application package |
| script.py | Python source |
| page.aspx | ASP.NET web page |

**Exercise 2**

- Payload architecture describes the internal payload model.
- Output format describes the artifact representation.
- Target platform describes the operating system environment.

**Exercise 4**

1. SO (shared object).
2. The artifact must be compatible with the target processor architecture.
3. Missing or incompatible dependencies can prevent correct interpretation or loading.
4. Extensions can be changed without changing the actual file contents.

---

## 14. Key Takeaways

- Payload architecture and output format are different concepts.
- EXE, ELF, Mach-O, DLL, SO, and APK represent different artifact categories.
- Script-based formats depend on compatible runtimes.
- Raw output is not necessarily a standalone executable.
- File extensions do not prove actual file formats.
- Platform and architecture compatibility must be evaluated.
- Static inspection is an essential validation step.
- Generated artifacts must be handled in isolated, authorized environments.
- Framework format support can vary between versions.

---

## 15. References

- [Metasploit Documentation](https://docs.metasploit.com/)
- [Rapid7 Metasploit Framework](https://github.com/rapid7/metasploit-framework)
- [Metasploit Framework Wiki](https://github.com/rapid7/metasploit-framework/wiki)
- [Microsoft PE Format Documentation](https://learn.microsoft.com/en-us/windows/win32/debug/pe-format)
- [ELF Specification](https://refspecs.linuxfoundation.org/elf/elf.pdf)
- [Apple Mach-O Documentation](https://developer.apple.com/documentation/kernel/mach-o)
- [Android APK Documentation](https://developer.android.com/build/building-cmdline)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
