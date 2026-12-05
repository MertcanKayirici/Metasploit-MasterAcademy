
# 17. Module Selection and Compatibility

## 1. Overview

Metasploit Framework provides a large collection of modules designed for different security assessment tasks.

Selecting the correct module is an important part of working with the framework.

A module may exist in Metasploit but still be unsuitable for a particular environment because of differences in:

- Operating system.
- Target platform.
- Software version.
- Service configuration.
- Architecture.
- Required options.
- Module dependencies.
- Framework version.

Module selection is therefore not simply a matter of finding a module with a matching name.

A reliable selection process requires understanding module metadata, reviewing compatibility information, validating assumptions, and documenting the assessment.

This lesson explains how to evaluate Metasploit modules and determine whether they are appropriate for an authorized testing environment.

### Learning Objectives

By the end of this lesson, you will be able to:

- Understand the importance of module selection.
- Identify the main factors affecting module compatibility.
- Interpret module metadata.
- Understand platform and architecture compatibility.
- Distinguish module availability from module suitability.
- Inspect module options and requirements.
- Recognize common compatibility problems.
- Apply a structured module selection workflow.

---

## 2. Why Module Selection Matters

Different Metasploit modules serve different purposes.

For example:

| Module Category | General Purpose |
|---|---|
| Auxiliary | Supporting security assessment operations |
| Exploit | Represents a vulnerability exploitation capability |
| Payload | Defines functionality associated with an exploit or test |
| Encoder | Transforms payload representation |
| NOP | Provides architecture-specific NOP functionality |
| Evasion | Supports evasion-related security testing |

Choosing an unsuitable module can result in:

- Incorrect assessment results.
- Configuration errors.
- Unsupported platform combinations.
- Unexpected behavior.
- Failed validation.
- Inaccurate documentation.

### 2.1 Availability Is Not Compatibility

A module appearing in search results does not mean it is compatible with the current environment.

Consider these situations:

- A module supports a different operating system.
- A module requires a specific application version.
- A module expects a particular architecture.
- A module depends on an unavailable service.
- A module requires options that have not been configured.

The module must be evaluated before it is used.

---

## 3. Understanding Module Metadata

Module metadata provides information that helps users understand a module's purpose and requirements.

Metadata can include:

| Metadata Field | Description |
|---|---|
| Name | Module identifier |
| Description | Summary of functionality |
| Author | Module author information |
| License | Licensing information |
| References | Related vulnerability or documentation references |
| Platform | Supported operating system or environment |
| Architecture | Supported processor architecture |
| Targets | Supported target configurations |
| Options | Configurable module parameters |
| Privileged | Whether elevated privileges are relevant |
| Rank | Reliability classification where applicable |

Not every module contains every field.

The available metadata depends on the module type and implementation.

### 3.1 Why Metadata Matters

Metadata helps answer several questions:

1. What is this module designed to do?
2. Which environments does it support?
3. What requirements does it have?
4. Which options must be configured?
5. What documentation supports its intended use?

Metadata should be treated as an important starting point rather than absolute proof of compatibility.

---

## 4. Module Discovery and Search

Metasploit provides search functionality for discovering available modules.

### 4.1 General Search

```text
search <keyword>
```

Searches for modules matching a specified keyword.

### 4.2 Search by Module Type

```text
search type:auxiliary
```

```text
search type:exploit
```

```text
search type:payload
```

```text
search type:evasion
```

These examples demonstrate category-based module discovery.

### 4.3 Search by Platform

Metasploit search filters can also help narrow results by platform.

An illustrative example:

```text
search platform:windows
```

The exact available filters and matching behavior may vary by framework version.

### 4.4 Search Strategy

A useful discovery process is:

1. Identify the assessment objective.
2. Determine the relevant module category.
3. Search using an appropriate keyword.
4. Review the returned module names.
5. Inspect the most relevant candidates.
6. Compare their requirements and compatibility information.

Avoid selecting a module solely because its name appears relevant.

---

## 5. Inspecting a Module

After identifying a candidate module, inspect its metadata.

### 5.1 Module Information

```text
info <module_path>
```

This command displays information about the selected module.

The module path must be replaced with an actual path discovered in the local framework.

### 5.2 Reviewing Module Options

```text
show options
```

This displays the configurable options associated with the currently selected module.

### 5.3 Reviewing Advanced Options

```text
show advanced
```

This displays additional configuration options when supported by the selected module.

### 5.4 Reviewing Target Information

```text
show targets
```

For modules that define selectable targets, this command displays the available target configurations.

Not every module supports selectable targets.

### 5.5 Inspection Checklist

Before selecting a module, review:

- Module description.
- Platform compatibility.
- Architecture requirements.
- Application or service requirements.
- Required options.
- Optional settings.
- References.
- Known limitations.

---

## 6. Platform Compatibility

Platform compatibility describes the environments supported by a module.

Common platform categories include:

- Windows.
- Linux.
- macOS.
- Unix-like systems.
- Network devices.
- Web applications.
- Other specialized environments.

### 6.1 Operating System Compatibility

A module designed for one operating system should not automatically be assumed to work on another.

Operating systems may differ in:

- System APIs.
- Process management.
- File system behavior.
- Security mechanisms.
- Service architecture.
- Permission models.

### 6.2 Application Compatibility

Some modules depend on specific software products or application versions.

For example, a module associated with a particular service may require:

- A specific product.
- A compatible version.
- A particular configuration.
- A required feature being enabled.

### 6.3 Compatibility Principle

A matching operating system alone does not establish full compatibility.

The application, version, configuration, and other requirements must also be considered.

---

## 7. Architecture Compatibility

Processor architecture is another important compatibility factor.

Common architectures include:

| Architecture | Description |
|---|---|
| x86 | 32-bit Intel-compatible architecture |
| x64 | 64-bit x86 architecture |
| ARM | RISC-based processor architecture |
| ARM64 | 64-bit ARM architecture |

### 7.1 Why Architecture Matters

Different architectures have different:

- Instruction sets.
- Register structures.
- Calling conventions.
- Memory models.
- Binary formats.
- Execution requirements.

A component designed for one architecture may not be compatible with another.

### 7.2 Architecture Validation

When reviewing a module, verify:

1. The target architecture.
2. The module's supported architecture.
3. Any architecture-specific dependencies.
4. Whether the surrounding environment supports the required execution model.

Do not assume that a module's platform support automatically includes every architecture.

---

## 8. Module Targets and Compatibility

Some Metasploit modules define multiple target configurations.

A target configuration represents a supported environment or implementation variant.

### 8.1 Target Information

Target metadata may describe:

- Operating system version.
- Application version.
- Architecture.
- Relevant implementation details.
- Other compatibility requirements.

### 8.2 Automatic and Manual Target Selection

Depending on the module, target selection may be automatic or may require an explicit configuration.

The available behavior depends on the module implementation.

### 8.3 Important Considerations

A target listed in module metadata is not proof that every environment matching its description is suitable.

Actual compatibility may depend on:

- Installed software.
- Configuration differences.
- Security updates.
- Runtime dependencies.
- Environmental conditions.

---

## 9. Payload Compatibility

When a module works with payload functionality, compatibility must be evaluated across the relevant components.

A payload is not universally compatible with every module or target.

### 9.1 Important Factors

| Factor | Description |
|---|---|
| Platform | Target operating system |
| Architecture | Processor architecture |
| Payload type | Expected functionality |
| Connection model | Relevant communication model |
| Module requirements | Requirements defined by the selected module |
| Framework support | Availability in the installed framework |

### 9.2 Compatibility Relationships

A simplified conceptual relationship:

```text
+----------------------+
|    Exploit Module    |
+----------------------+
           |
           v
+----------------------+
|   Target Environment |
+----------------------+
           |
           v
+----------------------+
|   Payload Support    |
+----------------------+
           |
           v
+----------------------+
| Compatibility Review |
+----------------------+
```

This diagram represents conceptual compatibility checks, not a guaranteed execution sequence.

### 9.3 Important Principle

Compatibility must be evaluated across all relevant components.

A compatible payload does not automatically make an incompatible module suitable.

---

## 10. Module Ranking and Reliability

Some Metasploit exploit modules include a rank classification.

Ranking provides an indication of the module's expected reliability.

Common rank categories include:

| Rank | General Meaning |
|---|---|
| Excellent | Expected to be highly reliable |
| Great | Expected to be very reliable |
| Good | Generally reliable |
| Normal | Standard reliability |
| Average | More limited reliability |
| Low | Lower expected reliability |
| Manual | Requires careful manual consideration |

### 10.1 Understanding Rankings

A module's rank should not be interpreted as a guarantee.

Actual results may vary because of:

- Target configuration.
- Software version.
- Environmental differences.
- Network conditions.
- Security controls.
- Module implementation details.

### 10.2 Ranking Is Not Compatibility

A high-ranking module can still be unsuitable for a specific environment.

Ranking and compatibility answer different questions:

- Ranking: How reliable is the module expected to be?
- Compatibility: Does the module support the environment being evaluated?

---

## 11. Framework Version Compatibility

Metasploit evolves continuously.

A module's behavior and availability may change between framework versions.

### 11.1 Potential Differences

Framework updates may introduce:

- New modules.
- Module changes.
- Updated dependencies.
- Removed functionality.
- Bug fixes.
- Updated metadata.
- Compatibility improvements.

### 11.2 Version Inspection

The framework version can be reviewed using:

```text
version
```

This helps establish which version is being used during an assessment.

### 11.3 Reproducibility

When documenting results, record:

- Metasploit version.
- Module path.
- Module metadata.
- Relevant configuration.
- Assessment date.
- Environment information.

This makes results easier to reproduce and compare.

---

## 12. Common Compatibility Problems

Module compatibility issues can arise from several different sources.

### 12.1 Unsupported Platform

**Symptom:** The module does not support the target environment.

**Possible explanation:**

The module was designed for a different platform or operating system.

**Recommended review:**

Inspect the module's platform metadata and documented requirements.

### 12.2 Architecture Mismatch

**Symptom:** The selected component does not support the expected architecture.

**Possible explanation:**

The module or associated component was designed for a different processor architecture.

**Recommended review:**

Compare the target architecture with the module's documented support.

### 12.3 Missing Required Options

**Symptom:** The module reports that required configuration is missing.

**Possible explanation:**

One or more mandatory options have not been configured.

**Recommended review:**

Inspect:

```text
show options
```

Review the required fields and their descriptions.

### 12.4 Unsupported Application Version

**Symptom:** The target application does not match the documented requirements.

**Possible explanation:**

The installed software version is outside the module's supported range.

**Recommended review:**

Compare the detected application version with the module's references and documentation.

### 12.5 Missing Dependencies

**Symptom:** The framework cannot load or correctly initialize a module.

**Possible explanation:**

A required dependency may be missing or incompatible.

**Recommended review:**

Check framework documentation, installation requirements, and relevant error messages.

### 12.6 Outdated Module Information

**Symptom:** The module's documented behavior does not match the installed version.

**Possible explanation:**

The framework or module has changed since the documentation was written.

**Recommended review:**

Verify the installed framework version and consult current official documentation.

---

## 13. A Structured Module Selection Workflow

A consistent selection process reduces configuration errors and improves assessment quality.

### Step 1: Define the Objective

Determine what the assessment is intended to evaluate.

Examples:

- Service identification.
- Configuration validation.
- Vulnerability assessment.
- Security monitoring.
- Application security testing.

### Step 2: Identify the Environment

Collect authorized environment information:

- Operating system.
- Application.
- Software version.
- Architecture.
- Relevant configuration.

### Step 3: Determine the Module Category

Select the category that matches the assessment objective.

### Step 4: Discover Candidates

Use Metasploit search functionality to identify possible modules.

### Step 5: Inspect Metadata

Review descriptions, requirements, references, platforms, and supported targets.

### Step 6: Evaluate Compatibility

Compare the module's requirements with the documented target environment.

### Step 7: Review Configuration

Identify required and optional settings.

### Step 8: Validate in an Authorized Lab

Use an isolated and approved environment to validate expected behavior.

### Step 9: Document the Result

Record the module, framework version, environment, and observed outcome.

### Workflow Diagram

```text
+----------------------+
| Define Test Objective|
+----------------------+
           |
           v
+----------------------+
| Identify Environment |
+----------------------+
           |
           v
+----------------------+
| Determine Module Type|
+----------------------+
           |
           v
+----------------------+
| Discover Candidates  |
+----------------------+
           |
           v
+----------------------+
| Inspect Metadata     |
+----------------------+
           |
           v
+----------------------+
| Evaluate Compatibility|
+----------------------+
           |
           v
+----------------------+
| Authorized Validation|
+----------------------+
           |
           v
+----------------------+
| Document Results     |
+----------------------+
```

---

## 14. Practical Learning Exercise

This exercise focuses on module analysis and compatibility evaluation.

### Exercise A: Metadata Review

Choose an available module in your local Metasploit installation.

Use the following commands:

```text
search <keyword>
```

```text
info <module_path>
```

```text
show options
```

Record:

- Module name.
- Module category.
- Description.
- Supported platform.
- Architecture information.
- Required options.
- References.

Do not execute the module as part of this exercise.

### Exercise B: Compatibility Assessment

Consider the following hypothetical environment:

```text
Operating System: Windows
Architecture: x64
Application: Example Server
Application Version: 4.2
Framework Version: Current Installed Version
```

A hypothetical module has the following metadata:

```text
Supported Platform: Linux
Architecture: x86
Application Version: 3.x
```

Answer:

1. Is the module compatible with the described environment?
2. Which metadata fields indicate a mismatch?
3. Why is the module's availability in Metasploit insufficient?
4. What information should be reviewed before selecting another module?

### Exercise C: Documentation

Create a short module evaluation record.

| Field | Value |
|---|---|
| Module Path | To be completed |
| Framework Version | To be completed |
| Module Category | To be completed |
| Platform | To be completed |
| Architecture | To be completed |
| Required Options | To be completed |
| Compatibility Assessment | To be completed |
| References | To be completed |

---

## 15. Best Practices

Follow these principles when selecting Metasploit modules:

1. Define the assessment objective before searching.
2. Verify the target environment.
3. Review module metadata.
4. Check platform compatibility.
5. Check architecture compatibility.
6. Review application and version requirements.
7. Inspect required options.
8. Understand module limitations.
9. Do not treat module ranking as a guarantee.
10. Verify framework version information.
11. Use authorized laboratory environments.
12. Document the selection process and results.
13. Consult official documentation when metadata is unclear.

---

## 16. Key Takeaways

- Metasploit contains multiple module categories with different responsibilities.
- Module discovery and module selection are separate activities.
- Module metadata provides important compatibility information.
- Platform and architecture compatibility must be evaluated independently.
- Some modules support multiple target configurations.
- Payload compatibility depends on the relevant module and target requirements.
- Module ranking describes expected reliability, not universal compatibility.
- Framework updates can affect module availability and behavior.
- Missing options and dependencies can cause configuration problems.
- A structured selection workflow improves reproducibility.
- Module availability does not guarantee suitability.
- All testing must remain within an authorized scope.

---

## 17. Knowledge Check

### Questions

**1. What is the main purpose of module selection?**

A. Increase the number of installed modules  
B. Identify a module appropriate for the assessment environment  
C. Change the operating system  
D. Disable security controls  

**2. Which command displays information about a selected module?**

A. `version`  
B. `info <module_path>`  
C. `exit`  
D. `help search`  

**3. What does platform compatibility describe?**

A. Supported environments  
B. Database permissions  
C. Network speed  
D. User interface design  

**4. Why is architecture compatibility important?**

A. Different architectures have different execution requirements  
B. All architectures use identical instruction sets  
C. Architecture only affects documentation  
D. Architecture does not affect modules  

**5. What does a module rank generally describe?**

A. The module's installation size  
B. Expected reliability  
C. The number of available options  
D. The operating system version  

**6. Does a high module rank guarantee compatibility?**

A. Yes  
B. No  
C. Only on Windows  
D. Only on Linux  

**7. Which command displays module options?**

A. `show options`  
B. `search options`  
C. `version options`  
D. `info options`  

**8. Why should framework versions be documented?**

A. To make assessments reproducible  
B. To change the target architecture  
C. To remove module metadata  
D. To disable framework updates  

**9. What can cause a compatibility problem?**

A. Unsupported platform  
B. Architecture mismatch  
C. Missing dependencies  
D. All of the above  

**10. What should happen before a module is selected for an assessment?**

A. Its name should simply look relevant  
B. Its metadata and requirements should be reviewed  
C. Its rank should be ignored  
D. Its configuration should never be inspected  

---

## 18. Answer Key

| Question | Correct Answer |
|---|---|
| 1 | B |
| 2 | B |
| 3 | A |
| 4 | A |
| 5 | B |
| 6 | B |
| 7 | A |
| 8 | A |
| 9 | D |
| 10 | B |

---

## 19. References

- [Metasploit Documentation](https://docs.metasploit.com/)
- [Metasploit Framework GitHub Repository](https://github.com/rapid7/metasploit-framework)
- [Metasploit Framework Module Documentation](https://docs.metasploit.com/docs/using-metasploit/basics/using-metasploit.html)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
