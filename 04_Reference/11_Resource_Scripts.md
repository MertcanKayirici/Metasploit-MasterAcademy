
# Resource Scripts Reference

Resource scripts are reusable command sequences that automate repetitive tasks in the Metasploit Framework. They help standardize console workflows, reduce manual input, and make routine activities easier to document and reproduce.

This reference covers resource script structure, execution, safe automation practices, troubleshooting, and practical examples.

---

## Table of Contents

1. [What Are Resource Scripts?](#1-what-are-resource-scripts)
2. [How Resource Scripts Work](#2-how-resource-scripts-work)
3. [Resource Script Commands](#3-resource-script-commands)
4. [Creating a Resource Script](#4-creating-a-resource-script)
5. [Resource Script Structure](#5-resource-script-structure)
6. [Running Resource Scripts](#6-running-resource-scripts)
7. [Safe Example Script](#7-safe-example-script)
8. [Automation Design Principles](#8-automation-design-principles)
9. [Resource Scripts vs Other Automation Methods](#9-resource-scripts-vs-other-automation-methods)
10. [Security Considerations](#10-security-considerations)
11. [Common Troubleshooting](#11-common-troubleshooting)
12. [Quick Reference](#12-quick-reference)
13. [Knowledge Check](#13-knowledge-check)
14. [Official References](#14-official-references)

---

## 1. What Are Resource Scripts?

A Resource Script is a text file containing commands that Metasploit can execute sequentially.

Resource scripts commonly use the `.rc` extension.

They are useful when you need to:

- Repeat a known console workflow.
- Initialize a consistent console environment.
- Set up a workspace.
- Display environment and database information.
- Standardize routine assessment preparation.
- Reduce repetitive manual command entry.
- Document reproducible procedures.

Resource scripts can contain Metasploit console commands. They can also support embedded Ruby and ERB-style processing, which makes them more powerful than simple command lists.

### Example Concept

Instead of manually entering several inspection commands every time, you can save them in a resource script and execute the file when needed.

```text
version
help
db_status
workspace
```

The script executes these commands in sequence.

### Key Characteristics

| Characteristic | Description |
|---|---|
| File extension | `.rc` |
| Execution environment | Metasploit Framework |
| Primary interface | `msfconsole` |
| Execution order | Sequential |
| Main purpose | Repeatable automation |
| Advanced capabilities | Embedded Ruby and ERB processing |

**Important:** A resource script is executable automation, not merely a passive configuration file.

---

## 2. How Resource Scripts Work

Resource scripts are processed by the Metasploit console.

A typical execution flow looks like this:

```text
Resource Script (.rc)
        |
        v
Metasploit Console
        |
        v
Command Processing
        |
        v
Sequential Execution
        |
        v
Console Output
```

### Execution Model

1. The user selects a resource script.
2. Metasploit reads the script.
3. Commands are processed in sequence.
4. Each command runs in the current console context.
5. Results and errors are displayed in the console.

The execution context matters.

For example, a command may behave differently depending on whether:

- A module is currently selected.
- A database connection is available.
- A workspace has been selected.
- Required options have already been configured.

### Resource Scripts and Ruby

Resource scripts can include embedded Ruby code.

This provides access to more advanced framework functionality, including interactions with framework objects and database information.

Because Ruby code can perform actions beyond ordinary console inspection, scripts containing embedded code require additional review.

For introductory workflows, simple console commands are easier to understand, audit, and maintain.

---

## 3. Resource Script Commands

Metasploit provides two primary commands for working with resource scripts.

### 3.1 `resource`

Executes commands stored in a resource file.

```text
resource <FILE>
```

Example:

```text
resource ./04_Reference/example.rc
```

The path must point to a readable resource file.

### 3.2 `makerc`

Saves commands entered since the console started into a resource file.

```text
makerc <OUTPUT_FILE>
```

Example:

```text
makerc ./session-history.rc
```

This is useful for creating a reusable record of console commands.

**Important:** Review the generated file before reusing or sharing it. Command history may contain sensitive information, environment-specific paths, or commands that should not be repeated.

### 3.3 Command Help

Use the built-in help commands:

```text
resource
resource -h
makerc
makerc -h
```

The exact help output may vary between Framework versions.

### Command Summary

| Command | Purpose |
|---|---|
| `resource <FILE>` | Execute a resource script |
| `makerc <FILE>` | Save recent console commands |
| `resource -h` | Display resource command help |
| `makerc -h` | Display makerc command help |

---

## 4. Creating a Resource Script

A resource script can be created with any text editor.

Common editors include:

- Visual Studio Code
- Vim
- Nano
- Notepad++

### Step 1: Create a File

Create a new file:

```text
environment-check.rc
```

### Step 2: Add Commands

Add the Metasploit commands you want to execute.

For example:

```text
version
help
db_status
workspace
```

### Step 3: Save the File

Save the file with the `.rc` extension.

### Step 4: Review the Script

Before execution, check:

- Are all commands valid?
- Are commands appropriate for the current environment?
- Does the script contain sensitive information?
- Could any command modify the environment?
- Are external dependencies documented?

### Step 5: Execute the Script

From an active Metasploit console:

```text
resource ./environment-check.rc
```

---

## 5. Resource Script Structure

A resource script is generally organized as a sequence of commands.

A maintainable script should have:

1. A clear filename.
2. A documented purpose.
3. Required environment assumptions.
4. Commands arranged in logical order.
5. No unnecessary sensitive information.

### Recommended Organization

```text
# ==========================================
# Environment Inspection
# Purpose: Display basic Metasploit context
# ==========================================

version
help
db_status
workspace
```

### Comments

Use comments to explain the purpose of script sections.

```text
# Display Framework version
version

# Display available console commands
help
```

Comments improve readability and make scripts easier to maintain.

### Parameters

Resource scripts can accept parameters when invoked.

The exact way parameters are consumed depends on the script implementation.

For example, a resource script may be invoked with additional arguments:

```text
resource <FILE> <PARAMETER_1> <PARAMETER_2>
```

Document required parameters clearly. Never assume that a script will validate its arguments automatically.

### Embedded Ruby

Resource scripts support embedded Ruby through ERB-style processing.

This allows advanced scripts to interact with Framework objects and perform more complex operations.

However, embedded Ruby increases the script's execution power and review requirements.

For this academy, understand the capability without treating unfamiliar scripts as safe by default.

---

## 6. Running Resource Scripts

Resource scripts can be executed in two common ways.

### 6.1 From an Active Console

Start Metasploit:

```bash
msfconsole
```

Then execute:

```text
resource ./environment-check.rc
```

This approach is useful when you want to inspect the console context before running the script.

### 6.2 During Console Startup

Metasploit supports the `-r` option for loading a resource file during startup.

General syntax:

```bash
msfconsole -r <RESOURCE_FILE>
```

Example:

```bash
msfconsole -r ./environment-check.rc
```

This approach is useful for repeatable console initialization.

### Choosing an Execution Method

| Method | Best Use |
|---|---|
| `resource <FILE>` | Loading a script into an existing session |
| `msfconsole -r <FILE>` | Loading a script during startup |
| `makerc <FILE>` | Saving recent console commands |

### Resource Script Locations

Metasploit Framework includes community-contributed resource scripts.

A common location in a source-based installation is:

```text
metasploit-framework/scripts/resource/
```

Installation paths can differ depending on the operating system and installation method.

You can also store custom scripts in your own project directory.

---

## 7. Safe Example Script

The following example performs basic environment inspection.

It does not select or execute modules, scan targets, establish sessions, or modify remote systems.

### File: `environment-check.rc`

```text
# ==========================================
# METASPLOIT ENVIRONMENT CHECK
# ==========================================
# Purpose:
# Display basic Framework and console information.
#
# Operations:
# - Display Framework version
# - Display console help
# - Check database connection status
# - Display current workspace context
#
# This script is intended for local inspection.
# ==========================================

# Framework version
version

# Console command reference
help

# Database connection status
db_status

# Current workspace information
workspace
```

### Expected Behavior

When executed, Metasploit processes the commands sequentially.

The output depends on:

- Installed Framework version.
- Database configuration.
- Current workspace.
- Console environment.

A database warning does not necessarily mean Metasploit itself is unusable. Database functionality is optional for many Framework workflows.

### Suggested Repository Structure

```text
Metasploit-MasterAcademy/
│
├── 04_Reference/
│   ├── 11_Resource_Scripts.md
│   │
│   └── examples/
│       └── environment-check.rc
│
└── README.md
```

Keeping examples separate from reference documentation makes the repository easier to navigate.

---

## 8. Automation Design Principles

Good resource scripts should be predictable, understandable, and maintainable.

### 8.1 Keep Scripts Focused

A script should have one clear responsibility.

Examples:

- Environment inspection.
- Workspace initialization.
- Local configuration checks.
- Documentation-oriented reporting.

Avoid combining unrelated procedures into one large script.

### 8.2 Use Logical Command Order

Commands should appear in the order required by their dependencies.

For example:

```text
# Display Framework version
version

# Check database availability
db_status

# Display workspace context
workspace
```

### 8.3 Document Dependencies

A script should explain any requirements.

Examples:

- Database service availability.
- Required Framework version.
- Expected workspace.
- Required local files.

### 8.4 Consider Repeatability

A repeatable script should produce predictable results when executed more than once.

Before reusing a script, determine whether its commands:

- Only inspect information.
- Change local console state.
- Create or modify database records.
- Start background jobs.
- Interact with external systems.

Not every script is safe to execute repeatedly.

### 8.5 Keep Output Understandable

Use clear comments and descriptive section headings.

A reviewer should be able to understand the purpose of the script without executing it.

---

## 9. Resource Scripts vs Other Automation Methods

Metasploit provides multiple ways to customize and automate workflows.

| Method | Main Purpose |
|---|---|
| Resource Scripts | Execute sequences of console commands |
| Aliases | Provide shortcuts for commands |
| Plugins | Extend Framework functionality |
| Ruby Scripts | Implement custom Framework logic |
| Shell Scripts | Automate operating-system tasks |

### Resource Scripts

Best suited for repeatable console procedures.

### Aliases

Useful when a frequently used command needs a shorter name.

### Plugins

Useful when deeper integration or persistent Framework extensions are required.

### Ruby Scripts

Useful for custom logic and programmatic interactions with Framework components.

### Shell Scripts

Useful for automating tasks outside Metasploit.

**Key distinction:** Resource scripts automate console workflows, while plugins extend the Framework itself.

---

## 10. Security Considerations

Resource scripts can execute commands with the permissions and capabilities available to the Metasploit process.

Treat them as executable code.

### Before Executing a Script

- Read the complete file.
- Identify every command.
- Inspect embedded Ruby or ERB sections.
- Check for external file references.
- Review hardcoded addresses and credentials.
- Determine whether commands interact with remote systems.
- Confirm authorization and scope.

### Sensitive Information

Avoid storing the following in resource scripts:

- Passwords.
- API tokens.
- Private keys.
- Session identifiers.
- Sensitive internal addresses.
- Personal information.

If a script requires sensitive configuration, use an appropriate secure configuration mechanism rather than committing secrets to a public repository.

### Repository Hygiene

For public repositories:

- Include safe demonstration scripts.
- Exclude sensitive execution history.
- Review generated `.rc` files before committing.
- Document prerequisites.
- Use descriptive filenames.
- Avoid unexplained destructive operations.

### Trust Boundary

A resource script obtained from the internet should be treated as untrusted until reviewed.

A `.rc` extension does not make a script harmless.

---

## 11. Common Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Resource file not found | Incorrect path | Verify the file location |
| Permission denied | File access restrictions | Check file permissions |
| Unknown command | Invalid or unavailable command | Verify command spelling and version |
| Unexpected output | Different console context | Inspect current module and workspace |
| Database error | Database unavailable | Check `db_status` and database configuration |
| Script stops unexpectedly | Invalid command or execution issue | Review console output and isolate the failing command |
| Wrong file generated by `makerc` | Incorrect output path | Verify the destination path |
| Sensitive information in script | Command history included secrets | Remove secrets and rotate exposed credentials if necessary |

### Troubleshooting Workflow

```text
Resource Script Fails
        |
        v
Verify File Path
        |
        v
Check File Permissions
        |
        v
Review Script Contents
        |
        v
Check Command Availability
        |
        v
Inspect Console Output
        |
        v
Test a Minimal Safe Script
```

### Diagnostic Commands

```text
version
help
resource -h
makerc -h
db_status
workspace
```

These commands help inspect the Framework environment without requiring module execution.

---

## 12. Quick Reference

### Core Commands

| Command | Description |
|---|---|
| `resource <FILE>` | Execute a resource file |
| `makerc <FILE>` | Save recent console commands |
| `resource -h` | Show resource help |
| `makerc -h` | Show makerc help |
| `msfconsole -r <FILE>` | Start the console with a resource file |

### Important Concepts

| Concept | Meaning |
|---|---|
| `.rc` | Resource script file extension |
| Sequential execution | Commands are processed in order |
| Embedded Ruby | Advanced scripting capability |
| `resource` | Loads and executes a script |
| `makerc` | Saves recent console command history |
| Startup loading | Executes a script when the console launches |

### Recommended Workflow

1. Define the script's purpose.
2. Create the `.rc` file.
3. Add documented commands.
4. Review the complete script.
5. Verify the environment.
6. Execute in an authorized environment.
7. Review output and errors.
8. Update documentation when necessary.

---

## 13. Knowledge Check

### Questions

**1. What is a Metasploit Resource Script?**

A. A database file  
B. A sequence of commands executed by Metasploit  
C. A network protocol  
D. A payload format  

**2. Which command executes a resource script?**

A. `loadrc`  
B. `makerc`  
C. `resource`  
D. `execute-file`  

**3. What is the primary purpose of `makerc`?**

A. Create a new module  
B. Save recent console commands to a file  
C. Connect to PostgreSQL  
D. Start a session  

**4. Which option loads a resource script during console startup?**

A. `-r`  
B. `-v`  
C. `-q`  
D. `-p`  

**5. Why should resource scripts be reviewed before execution?**

A. They can contain executable commands and embedded code  
B. They only contain comments  
C. They cannot interact with Framework components  
D. They are always read-only  

### Answer Key

| Question | Answer |
|---|---|
| 1 | B |
| 2 | C |
| 3 | B |
| 4 | A |
| 5 | A |

---

## 14. Official References

The following resources provide additional information about Resource Scripts and the Metasploit Framework.

- [Rapid7 — Resource Scripts](https://help.metasploit.com/Content/general/resource-scripts.html)
- [Rapid7 Documentation — Resource Scripts](https://docs.rapid7.com/metasploit/resource-scripts/)
- [Metasploit Framework — Resource Command Implementation](https://github.com/rapid7/metasploit-framework/blob/master/lib/msf/ui/console/command_dispatcher/resource.rb)
- [Metasploit Framework — Console Startup Options](https://github.com/rapid7/metasploit-framework/blob/master/lib/metasploit/framework/parsed_options/console.rb)
- [Metasploit Documentation — Getting Started](https://docs.metasploit.com/docs/using-metasploit/basics/using-metasploit.html)

---

## Related References

- [01 — Msfconsole Commands](01_Msfconsole_Commands.md)
- [08 — Msfconsole Options](08_Msfconsole_Options.md)
- [10 — Database Commands](10_Database_Commands.md)
- [14 — Common Troubleshooting](14_Common_Troubleshooting.md)
- [15 — Metasploit Workflow](15_Metasploit_Workflow.md)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
