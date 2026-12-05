
# Metasploit File System Reference

The Metasploit Framework uses a structured filesystem to organize its modules, libraries, plugins, scripts, configuration files, runtime data, logs, and user-generated content.

Understanding this structure is essential for framework navigation, module development, troubleshooting, customization, and maintaining a clean environment.

This reference explains the major directories, their purposes, common file locations, and practical filesystem management concepts.

---

## Table of Contents

1. [Metasploit Filesystem Overview](#1-metasploit-filesystem-overview)
2. [Framework Root Directory](#2-framework-root-directory)
3. [Core Directories](#3-core-directories)
4. [Module Directory Structure](#4-module-directory-structure)
5. [User Configuration Directory](#5-user-configuration-directory)
6. [Configuration and Runtime Files](#6-configuration-and-runtime-files)
7. [Custom Module Locations](#7-custom-module-locations)
8. [Finding Important Files](#8-finding-important-files)
9. [Filesystem Management](#9-filesystem-management)
10. [Installation Differences](#10-installation-differences)
11. [Security and Maintenance](#11-security-and-maintenance)
12. [Common Troubleshooting](#12-common-troubleshooting)
13. [Quick Reference](#13-quick-reference)
14. [Knowledge Check](#14-knowledge-check)
15. [Official References](#15-official-references)

---

## 1. Metasploit Filesystem Overview

The Metasploit Framework is not a single executable file. It is a collection of directories and components that work together.

Its filesystem contains:

- Framework libraries.
- Exploit and auxiliary modules.
- Payload definitions.
- Encoders and NOP generators.
- Plugins.
- Resource and automation scripts.
- Runtime data.
- Documentation.
- Configuration files.
- Logs and generated artifacts.

### Simplified Architecture

```text
Metasploit Framework
│
├── Core Libraries
│   └── lib/
│
├── Modules
│   └── modules/
│
├── Plugins
│   └── plugins/
│
├── Scripts
│   └── scripts/
│
├── Runtime Data
│   └── data/
│
├── Documentation
│   └── documentation/
│
├── Utilities
│   └── tools/
│
└── User Configuration
    └── ~/.msf4/
```

The exact directory structure depends on the installation method and Framework version.

---

## 2. Framework Root Directory

The Framework root directory is the main installation directory.

It contains the components required to run and maintain Metasploit.

### Common Installation Locations

| Environment | Example Location |
|---|---|
| Kali Linux package | `/usr/share/metasploit-framework/` |
| Source repository | `~/metasploit-framework/` |
| Custom installation | Depends on installation prefix |
| Windows | Depends on the installed package and directory |

These are common examples, not universal paths.

### Source Repository Example

A source-based installation may look like this:

```text
metasploit-framework/
│
├── data/
├── db/
├── documentation/
├── external/
├── lib/
├── modules/
├── plugins/
├── scripts/
├── spec/
├── test/
├── tools/
├── Gemfile
├── Gemfile.lock
├── LICENSE
└── README.md
```

The repository may contain additional directories and files as the project evolves.

---

## 3. Core Directories

Understanding the main directories makes it easier to navigate the Framework.

### Directory Reference

| Directory | Purpose |
|---|---|
| `data/` | Runtime data, templates, wordlists, and supporting files |
| `db/` | Module metadata and database-related framework information |
| `documentation/` | Framework and module documentation |
| `external/` | External dependencies and supporting source code |
| `lib/` | Core Ruby libraries and Framework implementation |
| `modules/` | Framework modules |
| `plugins/` | Runtime-loadable plugins |
| `scripts/` | Framework and session-related scripts |
| `spec/` | Automated specifications and tests |
| `test/` | Tests for Framework components |
| `tools/` | Development and utility tools |

### 3.1 `data/`

Contains supporting runtime files used by different Framework components.

Examples include:

- Wordlists.
- Templates.
- Supporting binaries.
- Payload-related data.
- Auxiliary resources.

This directory is not the same as the user-specific loot directory.

### 3.2 `db/`

Contains database-related Framework information.

It also includes module metadata used for functionality such as module discovery and console autocomplete.

### 3.3 `documentation/`

Contains documentation for Framework components and modules.

A typical module documentation structure includes:

```text
documentation/
└── modules/
    ├── auxiliary/
    ├── exploit/
    ├── payload/
    └── post/
```

The documentation structure is useful when researching module behavior and development conventions.

### 3.4 `external/`

Contains external source code and supporting dependencies used by the Framework.

It helps organize components that are maintained separately from the main Framework implementation.

### 3.5 `lib/`

Contains the core Ruby implementation.

It includes shared libraries and Framework functionality used by multiple components.

### 3.6 `modules/`

Contains the actual Metasploit modules.

This directory is one of the most important locations for understanding how the Framework is organized.

See [Section 4 — Module Directory Structure](#4-module-directory-structure).

### 3.7 `plugins/`

Contains Framework plugins.

Plugins extend or modify Framework functionality and can introduce additional console commands and integrations.

### 3.8 `scripts/`

Contains scripts used by different parts of Metasploit.

Depending on the script category, these may support console automation or session-related functionality.

### 3.9 `spec/` and `test/`

These directories support Framework testing.

They are especially relevant when developing custom modules or contributing to the Framework.

### 3.10 `tools/`

Contains standalone utilities and development tools.

The available tools depend on the Framework version.

---

## 4. Module Directory Structure

Metasploit organizes modules by category.

The module directory contains separate locations for different module types.

### Main Module Categories

```text
modules/
│
├── auxiliary/
├── encoders/
├── evasion/
├── exploits/
├── nops/
├── payloads/
└── post/
```

### Category Reference

| Directory | Module Type | Purpose |
|---|---|---|
| `auxiliary/` | Auxiliary | Supporting operations and information gathering |
| `encoders/` | Encoder | Payload encoding |
| `evasion/` | Evasion | Evasion-related functionality |
| `exploits/` | Exploit | Vulnerability exploitation |
| `nops/` | NOP | NOP generation |
| `payloads/` | Payload | Payload definitions |
| `post/` | Post | Operations involving established sessions |

### Nested Categories

Module directories are further organized into categories.

For example:

```text
modules/
└── auxiliary/
    └── scanner/
        └── http/
            └── example_module.rb
```

The exact module names and directory contents vary across releases.

### Understanding Module Paths

A module path is generally expressed relative to the module root.

For example:

```text
auxiliary/scanner/http/example_module
```

This helps identify the module category and its location in the Framework.

### Why This Structure Matters

Understanding module paths helps with:

- Finding module source files.
- Reading module implementations.
- Creating custom modules.
- Understanding module naming.
- Troubleshooting module discovery.
- Reviewing Framework updates.

Related reference: [02 — Module Categories](02_Module_Categories.md).

---

## 5. User Configuration Directory

Metasploit maintains a separate directory for user-specific data.

On many Linux installations, the default location is:

```text
~/.msf4/
```

This directory is important because it separates user-generated content from the main Framework installation.

### Common User Directory Structure

```text
~/.msf4/
│
├── config
├── modules/
├── plugins/
├── scripts/
├── logs/
│   └── sessions/
├── loot/
├── local/
└── history
```

The actual contents depend on the installation, configuration, and features used.

### Directory Reference

| Directory or File | Purpose |
|---|---|
| `config` | Framework configuration |
| `modules/` | User-specific custom modules |
| `plugins/` | User-specific plugins |
| `scripts/` | User-specific scripts |
| `logs/` | Framework logs |
| `logs/sessions/` | Session log storage |
| `loot/` | Collected or generated assessment artifacts |
| `local/` | Other local Framework data |
| `history` | Console command history |

Some installations may use different names or additional files.

### Why User-Specific Storage Matters

Keeping custom files in the user configuration directory provides several benefits:

- Reduces modifications to the installed Framework.
- Keeps personal modules separate from official modules.
- Helps preserve custom content across Framework upgrades.
- Makes backups easier.
- Improves organization.

**Important:** The user directory is not necessarily a complete backup of the Framework or its database.

---

## 6. Configuration and Runtime Files

Metasploit uses configuration files and runtime directories to manage its behavior.

### 6.1 Framework Configuration

The Framework configuration directory stores user-specific settings.

A common configuration location is:

```text
~/.msf4/
```

The main configuration file may be named:

```text
config
```

The exact location is determined by the Framework configuration system.

### 6.2 Database Configuration

A database configuration file may be present:

```text
database.yml
```

It can contain connection settings for database services.

Its presence and location depend on the installation and database setup.

Never publish a database configuration file without checking it for credentials and other sensitive values.

### 6.3 Resource Startup File

A user may configure a startup resource script:

```text
~/.msf4/msfconsole.rc
```

This file can contain commands that are loaded during console startup when supported by the active configuration.

See [11 — Resource Scripts](11_Resource_Scripts.md).

### 6.4 Logs

Logs help record Framework activity.

Common locations include:

```text
~/.msf4/logs/
```

Session logs may be stored under:

```text
~/.msf4/logs/sessions/
```

Logging configuration and generated files vary by environment.

### 6.5 Loot

Loot is used to store collected or generated assessment artifacts.

A common location is:

```text
~/.msf4/loot/
```

Loot can contain sensitive information.

Treat it as protected assessment data rather than ordinary temporary files.

### 6.6 History

Console history can help users review previously entered commands.

A common location is:

```text
~/.msf4/history
```

Command history may contain sensitive values or environment-specific information.

Review it before sharing diagnostic files.

---

## 7. Custom Module Locations

Metasploit supports user-specific custom modules.

A common default location is:

```text
~/.msf4/modules/
```

The directory structure should mirror the Framework's module categories.

### Example

```text
~/.msf4/modules/
│
├── auxiliary/
│   └── example/
│
├── exploits/
│   └── example/
│
└── post/
    └── example/
```

The exact directory hierarchy depends on the module type and category.

### Important Naming Rules

Use the correct category directory.

Examples:

| Module Type | Directory |
|---|---|
| Auxiliary | `auxiliary/` |
| Exploit | `exploits/` |
| Post | `post/` |
| Payload | `payloads/` |
| Encoder | `encoders/` |
| NOP | `nops/` |

The directory names must match the Framework's expected module structure.

### Custom Module Discovery

Metasploit supports additional module search paths.

The Framework API includes functionality for adding module directories and loading modules from those paths.

Module loading behavior can depend on:

- Directory structure.
- File naming.
- Module implementation.
- Framework version.
- File permissions.
- Module reload behavior.

For development guidance, see:

- [Metasploit — Running Private Modules](https://docs.metasploit.com/docs/using-metasploit/intermediate/running-private-modules.html)
- [Metasploit — Module Development](https://docs.metasploit.com/docs/development/developing-modules/)

---

## 8. Finding Important Files

You do not need to memorize every installation path.

Use the operating system and Framework documentation to identify the relevant locations.

### 8.1 Inspect the Installation Directory

On Linux:

```bash
ls -la /usr/share/metasploit-framework/
```

This example applies to installations that use the Kali package path.

### 8.2 Inspect the User Directory

```bash
ls -la ~/.msf4/
```

If the directory does not exist, it may not have been initialized yet.

### 8.3 Inspect Module Directories

```bash
ls -la /usr/share/metasploit-framework/modules/
```

### 8.4 Inspect User Modules

```bash
ls -la ~/.msf4/modules/
```

### 8.5 Inspect Logs

```bash
ls -la ~/.msf4/logs/
```

### 8.6 Inspect Loot

```bash
ls -la ~/.msf4/loot/
```

### Important Note

These commands inspect local filesystem locations.

If Metasploit is installed in another directory, replace the example paths with the actual installation paths.

---

## 9. Filesystem Management

Good filesystem management helps maintain a stable and understandable Metasploit environment.

### 9.1 Separate Official and Custom Files

Avoid modifying official Framework files unnecessarily.

Prefer user-specific directories for:

- Custom modules.
- Personal plugins.
- Custom scripts.
- User-specific configuration.

### 9.2 Organize Custom Content

Use meaningful names and categories.

Example:

```text
~/.msf4/
│
├── modules/
│   └── auxiliary/
│       └── internal/
│
├── plugins/
│
└── scripts/
```

### 9.3 Backup Important Data

Consider backing up:

- Custom modules.
- Custom plugins.
- Resource scripts.
- Configuration files.
- Documentation.
- Important assessment records.

Backups should be stored securely.

### 9.4 Do Not Confuse Loot and Logs

| Location | Main Purpose |
|---|---|
| `loot/` | Assessment artifacts |
| `logs/` | Activity and session records |
| `modules/` | Module definitions |
| `scripts/` | Automation and supporting scripts |
| `data/` | Framework runtime resources |

These directories serve different purposes and should not be treated as interchangeable storage.

---

## 10. Installation Differences

Not every Metasploit installation uses the same filesystem layout.

Differences may result from:

- Operating system.
- Package manager.
- Source installation.
- Containerized deployment.
- Custom installation prefix.
- Framework version.
- User permissions.

### Package Installation

A Linux package installation may use:

```text
/usr/share/metasploit-framework/
```

### Source Installation

A source installation may use:

```text
~/metasploit-framework/
```

### User Data

A Linux user-specific configuration directory commonly uses:

```text
~/.msf4/
```

### Containers

Containerized installations may store Framework files inside the container filesystem.

Persistent data may be mounted separately through volumes.

Do not assume that paths inside a container are identical to paths on the host operating system.

### Best Practice

When troubleshooting, identify the actual installation root and user configuration directory before changing files.

---

## 11. Security and Maintenance

The Metasploit filesystem can contain sensitive operational information.

Proper handling is important.

### Sensitive Locations

| Location | Potential Risk |
|---|---|
| `~/.msf4/loot/` | Sensitive collected artifacts |
| `~/.msf4/logs/` | Session and activity information |
| `~/.msf4/history` | Previously entered commands |
| `database.yml` | Database connection details |
| `~/.msf4/modules/` | Custom executable module code |
| `~/.msf4/plugins/` | Custom executable plugin code |

### Security Recommendations

- Protect user configuration directories with appropriate permissions.
- Do not publish loot or session logs.
- Remove exposed credentials from configuration files.
- Review custom modules before loading them.
- Back up important files securely.
- Avoid unnecessary modifications to official Framework files.
- Keep Framework installations updated.
- Review files before sharing troubleshooting archives.

### Git Repository Hygiene

Do not commit the following to a public repository:

- Private credentials.
- Database passwords.
- Session logs.
- Sensitive loot.
- Private assessment data.
- Personal command history.
- Internal configuration files.

Use `.gitignore` rules to reduce accidental disclosure.

---

## 12. Common Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Framework directory not found | Different installation path | Check the package or source installation location |
| `.msf4` directory missing | User configuration not initialized | Check Framework initialization and user context |
| Custom module not discovered | Incorrect directory hierarchy | Verify module category and path |
| Module fails to load | Invalid Ruby code or missing dependencies | Review Framework output and module implementation |
| Permission denied | Incorrect ownership or permissions | Inspect file permissions |
| Missing loot files | Different user or configuration directory | Verify the active Metasploit user |
| Logs not appearing | Logging configuration or path differences | Inspect Framework logging configuration |
| Custom plugin unavailable | Incorrect plugin path or loading issue | Verify plugin directory and loading requirements |
| Files disappear after upgrade | Custom files stored in installation directory | Use user-specific storage and backups |

### Troubleshooting Workflow

```text
Filesystem Problem
        |
        v
Identify Installation Type
        |
        v
Locate Framework Root
        |
        v
Locate User Configuration
        |
        v
Check Directory Structure
        |
        v
Inspect Permissions
        |
        v
Review Framework Output
        |
        v
Verify the Result
```

---

## 13. Quick Reference

### Important Directories

| Path | Purpose |
|---|---|
| `modules/` | Framework modules |
| `lib/` | Core Ruby libraries |
| `data/` | Runtime resources |
| `db/` | Module metadata and database-related information |
| `documentation/` | Documentation |
| `external/` | External dependencies |
| `plugins/` | Plugins |
| `scripts/` | Scripts |
| `tools/` | Utilities |
| `~/.msf4/` | User-specific Framework data |
| `~/.msf4/modules/` | Custom modules |
| `~/.msf4/plugins/` | Custom plugins |
| `~/.msf4/scripts/` | Custom scripts |
| `~/.msf4/logs/` | Logs |
| `~/.msf4/loot/` | Assessment artifacts |

### Useful Files

| File | Purpose |
|---|---|
| `config` | Framework configuration |
| `database.yml` | Database connection configuration, when present |
| `msfconsole.rc` | Console startup resource script, when configured |
| `history` | Console command history |

### Useful Linux Commands

| Command | Purpose |
|---|---|
| `pwd` | Display current directory |
| `ls -la` | List files and permissions |
| `cd <PATH>` | Change directory |
| `find <PATH> -name <PATTERN>` | Search for matching files |
| `stat <FILE>` | Inspect file metadata |
| `file <FILE>` | Identify file type |

### Recommended Workflow

1. Identify the installation method.
2. Locate the Framework root directory.
3. Locate the user configuration directory.
4. Understand the purpose of important directories.
5. Separate custom content from official files.
6. Protect logs, loot, and configuration.
7. Maintain secure backups.

---

## 14. Knowledge Check

### Questions

**1. Which directory contains the main Framework modules?**

A. `data/`  
B. `modules/`  
C. `logs/`  
D. `tools/`

**2. What is the common Linux user-specific Metasploit directory?**

A. `~/.msf4/`  
B. `/etc/msf/`  
C. `/var/modules/`  
D. `/tmp/metasploit/`

**3. Which directory contains the core Ruby libraries?**

A. `plugins/`  
B. `scripts/`  
C. `lib/`  
D. `loot/`

**4. What is the primary purpose of the `loot/` directory?**

A. Store Framework source code  
B. Store collected or generated assessment artifacts  
C. Store official module documentation  
D. Store operating system packages

**5. Where should user-specific custom modules normally be stored?**

A. `~/.msf4/modules/`  
B. `~/.msf4/logs/`  
C. `data/modules/`  
D. `documentation/modules/`

**6. Why should session logs and loot be protected?**

A. They are always empty  
B. They may contain sensitive assessment information  
C. They are required for Ruby installation  
D. They cannot be backed up

### Answer Key

| Question | Answer |
|---|---|
| 1 | B |
| 2 | A |
| 3 | C |
| 4 | B |
| 5 | A |
| 6 | B |

---

## 15. Official References

- [Metasploit Framework — Navigating and Understanding the Codebase](https://github.com/rapid7/metasploit-framework/blob/master/docs/metasploit-framework.wiki/Navigating-and-Understanding-Metasploits-Codebase.md)
- [Metasploit — Configuration API](https://docs.metasploit.com/api/Msf/Config.html)
- [Metasploit — Running Private Modules](https://docs.metasploit.com/docs/using-metasploit/intermediate/running-private-modules.html)
- [Metasploit — Module Documentation](https://docs.metasploit.com/docs/using-metasploit/basics/module-documentation.html)
- [Metasploit — Plugin Documentation](https://docs.metasploit.com/docs/using-metasploit/intermediate/how-to-use-plugins.html)
- [Metasploit — Standard API Methods Reference](https://docs.rapid7.com/metasploit/standard-api-methods-reference/)

---

## Related References

- [01 — Msfconsole Commands](01_Msfconsole_Commands.md)
- [02 — Module Categories](02_Module_Categories.md)
- [03 — Auxiliary Modules](03_Auxiliary_Modules.md)
- [04 — Exploit Modules](04_Exploit_Modules.md)
- [06 — Meterpreter Commands](06_Meterpreter_Commands.md)
- [10 — Database Commands](10_Database_Commands.md)
- [11 — Resource Scripts](11_Resource_Scripts.md)
- [14 — Common Troubleshooting](14_Common_Troubleshooting.md)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
