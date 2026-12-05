
# Common Troubleshooting Reference

Troubleshooting is an essential skill when working with the Metasploit Framework. Installation problems, missing dependencies, database connection failures, module loading errors, and session issues can interrupt an otherwise valid workflow.

This reference provides a structured approach to identifying common problems, understanding their causes, and applying appropriate diagnostic steps.

The focus is on safe diagnosis, framework maintenance, configuration validation, and authorized lab environments.

---

## Table of Contents

1. [Troubleshooting Fundamentals](#1-troubleshooting-fundamentals)
2. [General Diagnostic Workflow](#2-general-diagnostic-workflow)
3. [Installation Problems](#3-installation-problems)
4. [MSFconsole Startup Problems](#4-msfconsole-startup-problems)
5. [Ruby and Dependency Problems](#5-ruby-and-dependency-problems)
6. [Database Connection Problems](#6-database-connection-problems)
7. [Module Loading Problems](#7-module-loading-problems)
8. [Configuration and Option Problems](#8-configuration-and-option-problems)
9. [Payload Compatibility Problems](#9-payload-compatibility-problems)
10. [Session Management Problems](#10-session-management-problems)
11. [Network and Service Identification Problems](#11-network-and-service-identification-problems)
12. [Resource Script Problems](#12-resource-script-problems)
13. [Performance Problems](#13-performance-problems)
14. [Logging and Diagnostic Information](#14-logging-and-diagnostic-information)
15. [Common Error Reference](#15-common-error-reference)
16. [Preventive Maintenance](#16-preventive-maintenance)
17. [Knowledge Check](#17-knowledge-check)
18. [Official References](#18-official-references)

---

## 1. Troubleshooting Fundamentals

Troubleshooting is the process of identifying the cause of a problem and restoring expected functionality.

A good troubleshooting process should be systematic rather than based on random configuration changes.

### Core Principles

| Principle | Description |
|---|---|
| Reproduce | Determine whether the problem can be repeated |
| Isolate | Identify which component is responsible |
| Inspect | Collect relevant diagnostic information |
| Verify | Confirm the suspected cause |
| Correct | Apply the smallest appropriate change |
| Validate | Check whether the problem is resolved |
| Document | Record the cause and resolution |

### Common Problem Categories

| Category | Examples |
|---|---|
| Installation | Missing files, incomplete installation |
| Dependencies | Missing Ruby gems |
| Startup | Console fails to initialize |
| Database | PostgreSQL connection errors |
| Modules | Module not found or failed to load |
| Configuration | Invalid or missing options |
| Payloads | Architecture or platform mismatch |
| Sessions | Session unavailable or disconnected |
| Network | Firewall, routing, or connectivity issues |
| Performance | High memory usage or slow startup |

### Important Rule

Do not assume that every warning indicates a critical failure.

For example, Metasploit can operate without a database connection, although database-dependent functionality will be unavailable.

---

## 2. General Diagnostic Workflow

Use a consistent diagnostic process before modifying the environment.

### Standard Workflow

```text
Problem Detected
       |
       v
Identify the Component
       |
       v
Collect Error Information
       |
       v
Check Configuration
       |
       v
Verify Dependencies
       |
       v
Isolate the Root Cause
       |
       v
Apply a Controlled Fix
       |
       v
Validate the Result
       |
       v
Document the Resolution
```

### Initial Diagnostic Commands

Start with basic Framework inspection.

```text
version
help
db_status
workspace
```

These commands provide information about:

- Framework version.
- Available console commands.
- Database connection status.
- Current workspace context.

### Diagnostic Checklist

- [ ] Identify the exact error message.
- [ ] Record when the problem started.
- [ ] Identify the affected component.
- [ ] Check the Framework version.
- [ ] Verify the relevant configuration.
- [ ] Inspect available logs.
- [ ] Avoid unnecessary configuration changes.
- [ ] Test the resolution.

---

## 3. Installation Problems

Installation issues can prevent Metasploit from starting or functioning correctly.

### 3.1 Installation Directory Not Found

**Possible causes:**

- Incorrect installation path.
- Incomplete installation.
- Framework installed through a different package manager.
- Incorrect working directory.

**Diagnostic commands:**

```bash
which msfconsole
command -v msfconsole
```

For a source installation:

```bash
pwd
ls -la
```

**Recommended actions:**

1. Verify the installation method.
2. Locate the Framework executable.
3. Check whether the installation directory exists.
4. Confirm that the executable is accessible.

### 3.2 Permission Denied

**Possible causes:**

- Incorrect file permissions.
- Restricted installation directory.
- Incorrect file ownership.

Inspect permissions:

```bash
ls -l <FILE>
```

Inspect directory permissions:

```bash
ls -ld <DIRECTORY>
```

Do not solve every permission problem by running the entire Framework as root. Identify the specific permission requirement first.

### 3.3 Incomplete Installation

**Possible causes:**

- Interrupted installation.
- Missing package dependencies.
- Incomplete source checkout.
- Package manager errors.

**Recommended actions:**

- Review installation output.
- Check package manager errors.
- Verify required dependencies.
- Use the official installation documentation for the selected platform.

---

## 4. MSFconsole Startup Problems

MSFconsole is the primary command-line interface for the Framework.

Startup problems can originate from the Ruby environment, missing dependencies, configuration errors, or incomplete installation.

### 4.1 Console Does Not Start

**Possible causes:**

- Missing Ruby dependencies.
- Invalid environment variables.
- Incomplete installation.
- Ruby version incompatibility.
- Permission problems.

**Diagnostic commands:**

```bash
which msfconsole
msfconsole --version
ruby --version
```

For a source-based installation:

```bash
pwd
ls -la
```

### 4.2 Missing Gem Error

A source-based Framework installation may require Ruby gems that have not been installed.

Rapid7 documentation identifies `bundle install` as a way to install missing dependencies when running from a source checkout.

From the appropriate Framework repository directory:

```bash
bundle install
```

After dependency installation, retry the console startup.

**Important:** Use the dependency instructions appropriate for your installation method. Do not run package-management commands in an unrelated directory.

### 4.3 Console Starts but Displays Warnings

Not every warning prevents the console from operating.

For example:

```text
No database support
```

This may indicate that database functionality is unavailable.

Check:

```text
db_status
```

Determine whether the missing component is required for the current task.

### 4.4 Unexpected Console Behavior

Check:

- Whether the console is in the main context or module context.
- Whether a startup resource script is being loaded.
- Whether aliases or plugins are changing behavior.
- Whether the active Framework installation is the expected one.

Related reference: [01 — Msfconsole Commands](01_Msfconsole_Commands.md).

---

## 5. Ruby and Dependency Problems

Metasploit Framework is primarily implemented in Ruby.

Its runtime depends on Ruby libraries and other supporting components.

### 5.1 Ruby Version Issues

**Possible symptoms:**

- Dependency installation failures.
- Ruby compatibility errors.
- Unexpected startup exceptions.

Inspect the installed version:

```bash
ruby --version
```

Inspect the Bundler version:

```bash
bundle --version
```

### 5.2 Missing Dependencies

A missing dependency can prevent a Framework component from loading.

For source-based installations:

```bash
bundle check
```

This checks whether the required gems are available.

If dependencies are missing, consult the repository's dependency instructions.

### 5.3 Bundler Problems

Possible causes include:

- Incorrect Bundler version.
- Incomplete gem installation.
- Network or repository access problems.
- Conflicting Ruby environments.

Useful diagnostic commands:

```bash
gem --version
bundle --version
bundle check
```

### 5.4 Environment Conflicts

Multiple Ruby installations can cause confusion.

Inspect the active executable:

```bash
which ruby
which bundle
which msfconsole
```

If these point to unexpected locations, review the shell environment and installation configuration.

---

## 6. Database Connection Problems

Metasploit supports PostgreSQL as a backend database.

The database is useful for storing and organizing information such as hosts, services, credentials, loot, and other assessment data.

However, a database is not mandatory for basic Framework operation.

### 6.1 Database Is Not Connected

Check the current status:

```text
db_status
```

Possible causes:

- PostgreSQL is not running.
- Database initialization was not completed.
- Connection settings are incorrect.
- Database authentication failed.
- The Framework is using an unexpected configuration.

### 6.2 Check Database Status

From a terminal:

```bash
msfdb status
```

This checks the status of the Metasploit database components managed by `msfdb`.

### 6.3 Initialize the Database

For a new private Metasploit database installation:

```bash
msfdb init
```

Initialization creates and configures the database environment.

Do not use initialization commands as a routine troubleshooting shortcut when existing data may be present.

### 6.4 Start or Restart the Database

```bash
msfdb start
```

```bash
msfdb restart
```

The available options can depend on the installation and platform.

### 6.5 Database Connection Configuration

A manually configured database connection may use:

```text
db_connect <DATABASE_CONNECTION>
```

For example, a connection string can contain:

- Database username.
- Database password.
- Database host.
- Database port.
- Database name.

Do not paste real passwords or connection strings containing secrets into public troubleshooting reports.

### 6.6 Database Troubleshooting Table

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Database disconnected | PostgreSQL unavailable | Check database status |
| Authentication failure | Incorrect credentials | Verify configuration securely |
| Connection refused | Service not listening | Inspect PostgreSQL service status |
| Database not found | Incorrect database name | Verify database configuration |
| Workspace data missing | Different workspace selected | Inspect workspace context |
| Database initialization error | Interrupted setup | Inspect the error and follow official recovery guidance |
| Database service unavailable | Configuration or dependency issue | Review `msfdb status` and PostgreSQL logs |

### 6.7 Important Data Safety Warning

Avoid using destructive database commands as a first troubleshooting step.

In particular, `msfdb reinit` can remove and recreate database configuration and may involve deletion of database contents depending on the selected options.

Before changing database state:

1. Determine whether existing data must be preserved.
2. Check the current database status.
3. Review the official recovery instructions.
4. Back up important data.
5. Confirm the consequences of the proposed operation.

Official reference: [Metasploit Database Support](https://docs.metasploit.com/docs/using-metasploit/intermediate/metasploit-database-support.html).

---

## 7. Module Loading Problems

Modules are core components of the Metasploit Framework.

A module loading problem can prevent a module from appearing in searches or being selected.

### 7.1 Module Not Found

**Possible causes:**

- Incorrect module path.
- Module not included in the installed version.
- Custom module stored in the wrong directory.
- Module discovery issue.

Inspect the module collection:

```text
search <MODULE_NAME>
```

Inspect module information:

```text
info <MODULE_PATH>
```

### 7.2 Custom Module Not Discovered

Common causes:

- Incorrect directory structure.
- Incorrect file extension.
- Invalid module implementation.
- Module placed outside a configured search path.

A common user-specific custom module directory is:

```text
~/.msf4/modules/
```

Custom module paths should follow the Framework's expected category structure.

### 7.3 Module Fails to Load

Possible causes:

- Ruby syntax error.
- Missing dependency.
- Invalid module metadata.
- Incompatible Framework API usage.
- Incorrect module class structure.

For developers, inspect the Ruby source and relevant Framework API documentation.

### 7.4 Module Troubleshooting Checklist

- [ ] Confirm the module path.
- [ ] Confirm the module category.
- [ ] Check the file structure.
- [ ] Review Ruby syntax.
- [ ] Verify required dependencies.
- [ ] Check Framework compatibility.
- [ ] Review the console error output.

Related references:

- [02 — Module Categories](02_Module_Categories.md)
- [03 — Auxiliary Modules](03_Auxiliary_Modules.md)
- [04 — Exploit Modules](04_Exploit_Modules.md)

---

## 8. Configuration and Option Problems

Modules may require specific options before they can perform their intended function.

Configuration problems are among the most common causes of unexpected module behavior.

### 8.1 Required Option Missing

Inspect module options:

```text
show options
```

Required options are generally identified in the module's option list.

### 8.2 Incorrect Option Value

Possible causes:

- Typographical error.
- Incorrect data type.
- Invalid address or path.
- Unsupported value.
- Incorrect target context.

Use:

```text
info <MODULE_PATH>
```

to review the module's documentation and expected configuration.

### 8.3 Global Options vs Module Options

Metasploit supports both module-specific and global configuration.

| Configuration | Scope |
|---|---|
| Module options | Selected module |
| Global options | Shared across applicable module contexts |

An unexpected global value can influence later module configuration.

Review global settings when multiple modules exhibit similar configuration problems.

### 8.4 Configuration Checklist

- [ ] Verify the selected module.
- [ ] Review required options.
- [ ] Check option types.
- [ ] Inspect global configuration.
- [ ] Confirm paths and environment variables.
- [ ] Avoid exposing sensitive configuration values.

Related reference: [08 — Msfconsole Options](08_Msfconsole_Options.md).

---

## 9. Payload Compatibility Problems

Payload compatibility depends on multiple factors.

A payload that is valid in one context may not be suitable for another.

### Common Compatibility Factors

| Factor | Description |
|---|---|
| Platform | Target operating system |
| Architecture | CPU architecture |
| Payload type | Single, staged, or stageless |
| Handler | Compatible session handler |
| Transport | Communication mechanism |
| Target | Module-specific target requirements |
| Environment | Runtime and security restrictions |

### 9.1 Architecture Mismatch

A payload may be incompatible with the target architecture.

Examples of architecture labels include:

- x86
- x64
- ARM
- ARM64

Do not infer architecture solely from an operating system name.

### 9.2 Platform Mismatch

A payload designed for one operating system is not automatically compatible with another.

Verify the target platform and module compatibility information.

### 9.3 Handler Compatibility

Some payload workflows require a compatible handler.

A mismatch between payload characteristics and handler configuration can prevent a session from being established.

### 9.4 Troubleshooting Table

| Symptom | Possible Cause |
|---|---|
| Payload not listed | Unsupported combination or missing component |
| Architecture error | Target and payload architecture differ |
| Platform error | Incompatible operating system |
| Handler mismatch | Incompatible payload or handler configuration |
| Session not established | Network, configuration, compatibility, or environment issue |
| Unexpected behavior | Incorrect target assumptions |

### Important Principle

A missing session does not automatically prove that a vulnerability or payload failed.

First determine whether the issue is related to compatibility, configuration, network connectivity, or the target environment.

Related references:

- [05 — Payload Types](05_Payload_Types.md)
- [06 — Meterpreter Commands](06_Meterpreter_Commands.md)
- [07 — MSFVenom Reference](07_MSFVenom_Reference.md)

---

## 10. Session Management Problems

Sessions represent active or established communication contexts managed by Metasploit.

Session problems may occur because of disconnection, incompatibility, process termination, or network changes.

### 10.1 Session Not Listed

Inspect available sessions:

```text
sessions
```

Possible causes:

- No session was established.
- The session has terminated.
- The session was closed.
- The expected session belongs to another Framework instance.

### 10.2 Session Cannot Be Interacted With

Verify that the session exists and that the correct session identifier is being used.

Inspect the session list:

```text
sessions -l
```

### 10.3 Session Disconnected

Possible causes:

- Network interruption.
- Remote process termination.
- Target system restart.
- Security software interference.
- Session timeout.
- Incompatible communication configuration.

### 10.4 Background vs Termination

These operations have different meanings.

| Operation | Meaning |
|---|---|
| Background | Return to the console while retaining the session if it remains active |
| Terminate | End the session |
| Disconnect | Communication is no longer available |

Do not assume that backgrounding a session terminates it.

### 10.5 Session Troubleshooting Checklist

- [ ] Verify the session identifier.
- [ ] Check whether the session is still listed.
- [ ] Inspect the session type.
- [ ] Review recent console output.
- [ ] Check network connectivity in the authorized lab.
- [ ] Determine whether the remote process is still active.

Related reference: [09 — Session Management](09_Session_Management.md).

---

## 11. Network and Service Identification Problems

Network-related problems can affect service discovery, connectivity, and module behavior.

### 11.1 Host Is Unreachable

Possible causes:

- Incorrect address.
- Routing issue.
- Firewall policy.
- Host unavailable.
- Network interface problem.
- Lab environment not running.

Recommended checks:

```bash
ip addr
ip route
```

These commands display local interface and routing information on Linux.

### 11.2 Unexpected Port State

A port scanner may report:

- Open.
- Closed.
- Filtered.
- Open|Filtered.

These states must be interpreted according to the scan method and protocol.

A filtered result does not prove that the service is unavailable.

### 11.3 Service Identification Is Incorrect

A service may use a non-standard port.

For example:

```text
8080/tcp open http
```

The service is identified as HTTP even though it is not using the conventional port 80.

Use service identification evidence rather than relying only on common port assignments.

### 11.4 Firewall and Routing Problems

Inspect:

- Local routing.
- Network interface configuration.
- Firewall rules.
- VPN state.
- Lab network topology.
- Target availability.

Only perform connectivity tests against systems within your authorized scope.

Related reference: [13 — Common Ports and Services](13_Common_Ports_and_Services.md).

---

## 12. Resource Script Problems

Resource scripts automate sequences of console commands.

A script may fail because of an invalid command, incorrect path, permission issue, or unexpected execution context.

### 12.1 Resource File Not Found

Check the file location:

```bash
ls -la <FILE_PATH>
```

Verify that the path is correct.

### 12.2 Invalid Command

A resource script can contain commands that are unavailable in the current console context or Framework version.

Review the script line by line.

### 12.3 Permission Problem

Check file permissions:

```bash
ls -l <FILE_PATH>
```

### 12.4 Unexpected Script Behavior

Inspect:

- Command sequence.
- Current module context.
- Database state.
- Embedded Ruby or ERB.
- External file references.
- Startup configuration.

Never execute an unfamiliar resource script without reviewing its contents.

Related reference: [11 — Resource Scripts](11_Resource_Scripts.md).

---

## 13. Performance Problems

Metasploit can consume significant system resources depending on the Framework version, modules, database activity, and workload.

### 13.1 Slow Startup

Possible causes:

- Large module collection.
- Dependency initialization.
- Module cache construction.
- Database initialization.
- Slow storage.
- Resource scripts executed during startup.

Recommended actions:

- Check startup output.
- Identify whether the delay is temporary.
- Inspect resource startup scripts.
- Verify database availability.
- Avoid unnecessary plugins.

### 13.2 High Memory Usage

Possible causes:

- Large workloads.
- Multiple active sessions.
- Resource-intensive modules.
- Long-running processes.
- Database activity.

Inspect system memory:

```bash
free -h
```

Inspect processes:

```bash
ps aux
```

### 13.3 High CPU Usage

Possible causes:

- Intensive Framework operations.
- Background jobs.
- Multiple active tasks.
- Database workload.

Inspect system processes and identify the component consuming resources.

### 13.4 Performance Checklist

- [ ] Check CPU usage.
- [ ] Check memory usage.
- [ ] Review active jobs.
- [ ] Review active sessions.
- [ ] Inspect database activity.
- [ ] Review startup scripts.
- [ ] Avoid unnecessary concurrent operations.

---

## 14. Logging and Diagnostic Information

Logs are useful for understanding what happened before an error occurred.

A good troubleshooting report should include relevant context without exposing sensitive information.

### Useful Information to Collect

| Information | Why It Matters |
|---|---|
| Framework version | Identifies possible compatibility issues |
| Operating system | Helps identify environment-specific behavior |
| Installation method | Helps locate dependencies and configuration |
| Exact command | Establishes what was attempted |
| Error message | Identifies the reported failure |
| Relevant logs | Provides additional context |
| Recent changes | Helps identify possible causes |
| Expected behavior | Clarifies what should have happened |

### Framework Version

From the console:

```text
version
```

### Database Status

```text
db_status
```

### System Information

On Linux:

```bash
uname -a
```

```bash
ruby --version
```

### Sanitizing Diagnostic Reports

Before sharing logs or screenshots:

- Remove passwords.
- Remove API tokens.
- Remove private keys.
- Redact sensitive addresses.
- Remove private session information.
- Remove confidential assessment data.

### Example Diagnostic Report

```text
Problem:
MSFconsole starts but the database is disconnected.

Framework Version:
[VERSION]

Operating System:
[OS]

Installation Method:
[PACKAGE / SOURCE / OTHER]

Command:
db_status

Observed Result:
[REDACTED ERROR OUTPUT]

Expected Result:
Database connection should be available.

Recent Changes:
[RELEVANT CONFIGURATION OR SYSTEM CHANGES]

Sensitive Information:
Removed before sharing.
```

---

## 15. Common Error Reference

The following table summarizes common symptoms and first diagnostic actions.

| Symptom or Message | Likely Area | First Diagnostic Action |
|---|---|---|
| `command not found` | PATH or installation | Check `which msfconsole` |
| Missing gem | Ruby dependencies | Review Bundler configuration |
| Permission denied | Filesystem permissions | Inspect ownership and permissions |
| Database not connected | PostgreSQL configuration | Run `db_status` |
| Connection refused | Service or network | Check service availability |
| Module not found | Module discovery | Run `search` and verify paths |
| Invalid option | Module configuration | Run `show options` |
| Incompatible payload | Platform or architecture | Review payload compatibility |
| Session unavailable | Session lifecycle | Run `sessions -l` |
| Resource file not found | File path | Verify the resource path |
| Slow startup | Initialization or dependencies | Review startup output |
| Unexpected command behavior | Console context | Run `help` and inspect current context |

### Diagnostic Priority

When multiple symptoms appear, investigate in this order:

1. Installation and executable availability.
2. Ruby runtime and dependencies.
3. Framework startup.
4. Database availability, if required.
5. Module discovery and loading.
6. Module configuration.
7. Network and environment assumptions.
8. Session or runtime behavior.

This ordering helps prevent troubleshooting higher-level problems before the underlying environment is working correctly.

---

## 16. Preventive Maintenance

Preventive maintenance reduces the likelihood of recurring problems.

### Framework Maintenance

- Keep the Framework updated through the appropriate installation method.
- Review update output.
- Verify dependency compatibility.
- Maintain a record of the installed version.
- Avoid unnecessary modifications to core files.

### Database Maintenance

- Monitor database status.
- Back up important data.
- Protect database credentials.
- Avoid destructive reset operations.
- Review database logs when problems occur.

### Module Maintenance

- Use trusted modules.
- Review custom module code.
- Validate module compatibility.
- Keep custom module paths organized.
- Document local modifications.

### Filesystem Maintenance

- Separate custom files from official installation files.
- Protect logs and loot.
- Review resource scripts.
- Avoid storing secrets in public repositories.
- Back up important configuration.

### Documentation Maintenance

Keep a record of:

- Installation method.
- Framework version.
- Operating system.
- Database configuration status.
- Custom module paths.
- Important troubleshooting solutions.

---

## 17. Knowledge Check

### Questions

**1. Which command displays the Metasploit Framework version?**

A. `show version`  
B. `version`  
C. `framework info`  
D. `msf status`

**2. Which command checks the database connection from msfconsole?**

A. `db_status`  
B. `db_check`  
C. `postgres_info`  
D. `database show`

**3. Is a database mandatory for basic Metasploit Framework operation?**

A. Yes, always  
B. No  
C. Only on Linux  
D. Only when using modules

**4. What should you check when a custom module is not discovered?**

A. Monitor resolution  
B. Module path and directory structure  
C. Keyboard layout  
D. Browser cache

**5. What does backgrounding a session generally do?**

A. Deletes the session  
B. Returns to the console without necessarily terminating the session  
C. Uninstalls the module  
D. Stops PostgreSQL

**6. Which command displays module options?**

A. `show options`  
B. `module config`  
C. `options list`  
D. `display settings`

**7. Why should database reset operations be treated carefully?**

A. They always improve performance  
B. They may affect existing data  
C. They only change console colors  
D. They cannot modify configuration

**8. What should be removed before sharing diagnostic logs?**

A. Framework version  
B. Error messages  
C. Passwords and API tokens  
D. Operating system information

### Answer Key

| Question | Answer |
|---|---|
| 1 | B |
| 2 | A |
| 3 | B |
| 4 | B |
| 5 | B |
| 6 | A |
| 7 | B |
| 8 | C |

---

## 18. Official References

- [Rapid7 — Metasploit Framework](https://help.metasploit.com/Content/framework/about-msf.html)
- [Rapid7 — Installing the Metasploit Framework](https://docs.rapid7.com/metasploit/installing-the-metasploit-framework/)
- [Rapid7 — Managing the Database](https://docs.rapid7.com/metasploit/managing-the-database/)
- [Metasploit — Database Support](https://docs.metasploit.com/docs/using-metasploit/intermediate/metasploit-database-support.html)
- [Metasploit — Setting Up a Development Environment](https://github.com/rapid7/metasploit-framework/blob/master/docs/metasploit-framework.wiki/dev/Setting-Up-a-Metasploit-Development-Environment.md)
- [Metasploit — Module Development](https://docs.metasploit.com/docs/development/developing-modules/)
- [Metasploit — Running Private Modules](https://docs.metasploit.com/docs/using-metasploit/intermediate/running-private-modules.html)
- [Metasploit — Resource Scripts](https://docs.metasploit.com/docs/using-metasploit/basics/using-metasploit.html)

---

## Related References

- [01 — Msfconsole Commands](01_Msfconsole_Commands.md)
- [05 — Payload Types](05_Payload_Types.md)
- [06 — Meterpreter Commands](06_Meterpreter_Commands.md)
- [07 — MSFVenom Reference](07_MSFVenom_Reference.md)
- [08 — Msfconsole Options](08_Msfconsole_Options.md)
- [09 — Session Management](09_Session_Management.md)
- [10 — Database Commands](10_Database_Commands.md)
- [11 — Resource Scripts](11_Resource_Scripts.md)
- [12 — Metasploit File System](12_Metasploit_File_System.md)
- [13 — Common Ports and Services](13_Common_Ports_and_Services.md)
- [15 — Metasploit Workflow](15_Metasploit_Workflow.md)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
