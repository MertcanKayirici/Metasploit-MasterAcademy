
# Lab 02 — Metasploit Framework Installation

## 1. Overview

In this laboratory, you will install and verify the Metasploit Framework on your Linux attack machine.

Metasploit Framework is a Ruby-based, modular security assessment platform. It provides a collection of tools and modules for vulnerability research, security testing, and controlled laboratory exercises.

This lab focuses on installation, dependency management, console startup, and database verification.

**Lab Type:** Installation and Configuration  
**Difficulty:** Beginner  
**Estimated Time:** 30–60 minutes  
**Platform:** Kali Linux / Ubuntu Linux

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

- Explain what Metasploit Framework is.
- Identify the main installation methods.
- Verify whether Metasploit is installed.
- Install or update Metasploit.
- Launch Msfconsole.
- Understand basic dependency requirements.
- Check database connectivity.
- Diagnose common installation problems.

---

## 3. Prerequisites

Before starting, make sure you have:

| Requirement | Description |
|---|---|
| Linux VM | Prepared in Lab 01 |
| Administrator access | Required for system package installation |
| Internet access | Required for downloading packages |
| Terminal | Linux command-line interface |
| Storage | Sufficient free disk space |
| Lab documentation | Completed environment configuration |

Recommended operating systems:

- Kali Linux
- Ubuntu Linux
- Parrot Security OS

**Note:** Installation commands and package availability may vary between distributions and releases.

---

## 4. Understanding Installation Methods

There are multiple ways to install Metasploit Framework.

### Method 1 — Pre-installed Distribution

Kali Linux commonly includes Metasploit Framework.

Advantages:

- Convenient initial setup.
- Package-managed installation.
- Integrated Linux security environment.

### Method 2 — Official Rapid7 Installer

Rapid7 provides an official installer for Linux and other supported operating systems.

Advantages:

- Maintained installation process.
- Bundled dependencies.
- Dedicated Framework installation.

### Method 3 — Manual Development Setup

A manual setup is intended primarily for people who want to contribute to the Framework or develop custom modules.

It involves managing dependencies and the Ruby development environment.

For this academy, use the distribution package or official installer rather than a development installation.

---

## 5. Exercise 1 — Check Existing Installation

### Objective

Determine whether Metasploit is already installed.

Open a terminal in your attack machine.

Run:

```bash
which msfconsole
```

This checks whether the executable is available through the current PATH.

Next:

```bash
msfconsole --version
```

This requests the installed Framework version.

You can also inspect the package:

```bash
dpkg -l | grep metasploit
```

This command is intended for Debian-based distributions.

### Expected Results

Possible outcomes:

| Result | Meaning |
|---|---|
| Executable path displayed | Msfconsole is available |
| Version displayed | Framework version was identified |
| Package listed | A Metasploit package is installed |
| Command not found | Metasploit may not be installed or PATH is incorrect |

### Record Your Results

```text
Operating System:
Metasploit Installed: Yes / No
Framework Version:
Executable Path:
Package Information:
```

---

## 6. Exercise 2 — Update the Package Index

### Objective

Refresh the package information before installing or updating software.

On Kali Linux or Ubuntu:

```bash
sudo apt update
```

This retrieves updated package metadata from configured repositories.

Review the output for:

- Repository errors.
- Network failures.
- Package index errors.
- Expired repository metadata.

### Important

`apt update` refreshes package metadata. It does not automatically upgrade every installed package.

### Expected Result

The package index update completes without repository or connectivity errors.

---

## 7. Exercise 3 — Install Metasploit on Kali Linux

### Objective

Install or update the Metasploit package using the distribution package manager.

First, check whether the package is available:

```bash
apt policy metasploit-framework
```

Review the available version information.

If the package is available, install it:

```bash
sudo apt install metasploit-framework
```

If it is already installed, the package manager will report its current state or offer an update when one is available.

### Verify Installation

```bash
msfconsole --version
```

Then:

```bash
which msfconsole
```

### Expected Result

The Metasploit executable is available and its version can be displayed.

---

## 8. Exercise 4 — Install Using the Official Rapid7 Installer

### Objective

Understand the official installer workflow for supported Linux systems.

This method is an alternative to distribution-managed installation.

Do not install multiple competing Metasploit distributions over an existing setup without understanding their paths and package ownership.

### Step 1 — Review Official Documentation

Open:

https://docs.rapid7.com/metasploit/installing-the-metasploit-framework/

Verify that your operating system is supported.

### Step 2 — Download the Official Installer Script

Rapid7 documents the following Linux installation workflow:

```bash
curl https://raw.githubusercontent.com/rapid7/metasploit-omnibus/master/config/templates/metasploit-framework-wrappers/msfupdate.erb -o msfinstall
```

### Step 3 — Review the Downloaded File

Before executing an installation script, inspect its source and contents.

```bash
less msfinstall
```

Verify that the download came from the official Rapid7-maintained repository.

### Step 4 — Make the Script Executable

```bash
chmod 755 msfinstall
```

### Step 5 — Run the Installer

```bash
sudo ./msfinstall
```

Follow the installer output and wait for completion.

### Step 6 — Verify the Installation

```bash
msfconsole --version
```

### Important

The official installer may configure a different installation location and package-management arrangement from the distribution package.

Choose one installation method for your lab unless you have a specific reason to maintain multiple installations.

### Expected Result

The Framework is installed using the official Rapid7 installation process.

---

## 9. Exercise 5 — Launch Msfconsole

### Objective

Start the Metasploit command-line interface.

Run:

```bash
msfconsole
```

The first startup may take longer because Metasploit can initialize its module cache and configuration.

### Understand the Prompt

A successfully loaded console displays a prompt similar to:

```text
msf6 >
```

The exact version and prompt can differ.

### Basic Verification Commands

Inside Msfconsole:

```text
version
```

```text
help
```

```text
banner
```

These commands allow you to inspect the Framework version, available console commands, and startup banner.

### Exit the Console

```text
exit
```

### Expected Result

Msfconsole starts successfully and accepts console commands.

---

## 10. Exercise 6 — Understand Dependencies

### Objective

Understand the components that support Metasploit Framework.

Metasploit is primarily written in Ruby.

Its installation and runtime environment may include:

| Component | Purpose |
|---|---|
| Ruby | Main programming language |
| Bundler | Manages Ruby dependencies |
| Ruby Gems | Provides Ruby libraries |
| PostgreSQL | Optional database backend |
| Msfconsole | Main interactive interface |
| Framework Modules | Provide modular functionality |

### Inspect Ruby

```bash
ruby --version
```

### Inspect Bundler

```bash
bundle --version
```

### Important

When using an official installer or distribution package, dependencies are generally managed by that installation method.

Do not install arbitrary Ruby versions or manually replace bundled dependencies without understanding the installation architecture.

### Expected Result

You can identify the major runtime components used by Metasploit.

---

## 11. Exercise 7 — Initialize the Database

### Objective

Understand how Metasploit integrates with PostgreSQL.

The database is useful for organizing assessment information such as:

- Hosts.
- Services.
- Vulnerabilities.
- Notes.
- Workspaces.
- Other assessment records.

Database functionality is optional for many basic Framework operations.

### Step 1 — Check Database Availability

From the terminal:

```bash
msfdb status
```

### Step 2 — Initialize the Database if Required

If your installation supports the `msfdb` utility and the database has not been initialized:

```bash
sudo msfdb init
```

Follow the output provided by your installation.

### Step 3 — Start Msfconsole

```bash
msfconsole
```

### Step 4 — Check Database Connectivity

Inside Msfconsole:

```text
db_status
```

### Expected Result

A successful connection may display:

```text
[*] Connected to msf. Connection type: postgresql.
```

The exact message can vary by Framework version and installation.

### Database Commands

| Command | Purpose |
|---|---|
| `msfdb status` | Check database status |
| `msfdb init` | Initialize database |
| `msfdb start` | Start database |
| `msfdb stop` | Stop database |
| `db_status` | Check connection inside Msfconsole |

**Warning:** Avoid `msfdb reinit` as a routine troubleshooting step. It can delete and recreate database contents.

### Expected Result

You understand how to verify whether Metasploit is connected to its database.

---

## 12. Exercise 8 — Verify the Complete Installation

### Objective

Perform a final installation verification.

Run these commands in the Linux terminal:

```bash
which msfconsole
msfconsole --version
ruby --version
bundle --version
```

Then launch:

```bash
msfconsole
```

Inside the console:

```text
version
help
db_status
```

### Installation Verification Table

| Test | Expected Result |
|---|---|
| `which msfconsole` | Executable path displayed |
| `msfconsole --version` | Framework version displayed |
| `ruby --version` | Ruby version displayed |
| `bundle --version` | Bundler version displayed |
| `version` | Console version information displayed |
| `help` | Available console commands displayed |
| `db_status` | Database connection status displayed |

A database connection is not required for every basic Metasploit activity. Record its status accurately rather than treating a disconnected optional database as proof that the entire Framework installation failed.

---

## 13. Troubleshooting

### Problem 1 — `msfconsole: command not found`

**Possible causes:**

- Metasploit is not installed.
- The executable is not in PATH.
- The installation did not complete.

**Suggested checks:**

```bash
which msfconsole
```

```bash
dpkg -l | grep metasploit
```

Review the installation method and its executable location.

### Problem 2 — Package Not Found

**Possible causes:**

- Package repositories are not configured.
- Package metadata is outdated.
- The package is unavailable for the distribution release.

**Suggested checks:**

```bash
sudo apt update
```

```bash
apt policy metasploit-framework
```

Verify that the configured repositories are appropriate for your operating system.

### Problem 3 — Dependency Errors

**Possible causes:**

- Incomplete installation.
- Incompatible dependency versions.
- Interrupted package installation.

**Suggested approach:**

1. Read the complete error output.
2. Identify the missing dependency.
3. Check the installation source.
4. Review the relevant official documentation.
5. Avoid manually replacing system Ruby components.

### Problem 4 — Database Connection Failed

**Possible causes:**

- PostgreSQL is not running.
- Database initialization is incomplete.
- Connection configuration is incorrect.

**Suggested checks:**

```bash
msfdb status
```

Inside Msfconsole:

```text
db_status
```

Database troubleshooting is covered in:

`../04_Reference/10_Database_Commands.md`

### Problem 5 — Msfconsole Starts Slowly

**Possible causes:**

- Initial module cache construction.
- Limited VM resources.
- Disk performance.
- Dependency initialization.

**Suggested approach:**

- Wait for the initial startup process.
- Check available RAM.
- Check disk space.
- Review console output for actual errors.

### Problem 6 — Missing Ruby Gems

This may occur in manual development environments.

Rapid7's development documentation describes dependency installation through Bundler.

For a development checkout, consult:

https://docs.metasploit.com/docs/development/get-started/setting-up-a-metasploit-development-environment.html

Do not run dependency installation commands from an arbitrary directory. Follow the instructions for the exact installation type.

---

## 14. Security Notes

- Download Metasploit only from official distribution repositories or Rapid7 sources.
- Inspect installation scripts before executing them.
- Avoid mixing package-managed and manually installed versions.
- Do not disable system security controls simply to force an installation.
- Keep the attack VM isolated according to Lab 01.
- Use administrator privileges only when necessary.
- Do not store credentials in installation notes.
- Keep the Framework and operating system maintained.
- Preserve installation logs when diagnosing failures.

---

## 15. Knowledge Check

### Questions

**1. What is the primary language used by Metasploit Framework?**

A. Python  
B. Ruby  
C. PHP  
D. Java  

**2. What is the main purpose of Msfconsole?**

A. Manage virtual machine hardware  
B. Provide an interactive Framework interface  
C. Replace the Linux terminal  
D. Configure PostgreSQL manually  

**3. Which command displays the installed Metasploit version?**

A. `msfconsole --version`  
B. `ip addr`  
C. `df -h`  
D. `ruby install`  

**4. What is Bundler used for?**

A. Network scanning  
B. Ruby dependency management  
C. Database deletion  
D. VM snapshots  

**5. Which database is commonly used by Metasploit Framework?**

A. MongoDB  
B. Redis  
C. PostgreSQL  
D. SQLite only  

**6. Which command checks database connectivity inside Msfconsole?**

A. `db_status`  
B. `db_startup`  
C. `database_info`  
D. `postgres_check`  

**7. Is database connectivity mandatory for every basic Framework operation?**

A. Yes  
B. No  
C. Only on Kali  
D. Only on Ubuntu  

**8. Why should you inspect an installation script before executing it?**

A. To change its file extension  
B. To understand and verify what will run  
C. To increase its permissions automatically  
D. To remove all dependencies  

### Answer Key

| Question | Answer |
|---|---|
| 1 | B |
| 2 | B |
| 3 | A |
| 4 | B |
| 5 | C |
| 6 | A |
| 7 | B |
| 8 | B |

---

## 16. Lab Completion Criteria

This laboratory is complete when:

- Metasploit Framework is installed or its existing installation is verified.
- The Framework version is recorded.
- Msfconsole launches successfully.
- Basic console commands work.
- Ruby and Bundler are identified.
- Database status is checked.
- Installation method is documented.
- Common troubleshooting commands are understood.

### Deliverable

Create a file named:

`metasploit-installation.md`

Suggested contents:

```markdown
# Metasploit Installation Record

## Operating System
Distribution:
Version:

## Installation
Method:
Installation Date:
Framework Version:
Executable Path:

## Dependencies
Ruby Version:
Bundler Version:

## Database
Database Status:
Connection Status:

## Verification
Msfconsole Started: Yes / No
Basic Commands Verified: Yes / No

## Notes
Installation Issues:
Resolution:
```

Do not include passwords, private keys, or other secrets.

---

## 17. Official References

- [Rapid7 — Installing the Metasploit Framework](https://docs.rapid7.com/metasploit/installing-the-metasploit-framework/)
- [Rapid7 — Metasploit Framework Documentation](https://docs.metasploit.com/)
- [Rapid7 — Metasploit Development Environment](https://docs.metasploit.com/docs/development/get-started/setting-up-a-metasploit-development-environment.html)
- [Rapid7 — Managing the Database](https://docs.rapid7.com/metasploit/managing-the-database/)
- [Metasploit Framework — GitHub Repository](https://github.com/rapid7/metasploit-framework)

---

## Related Labs

- [01 — Lab Environment](01_Lab_Environment.md)
- [03 — Msfconsole Basics](03_Msfconsole_Basics.md)

## Related References

- [01 — Msfconsole Commands](../../04_Reference/01_Msfconsole_Commands.md)
- [10 — Database Commands](../../04_Reference/10_Database_Commands.md)
- [12 — Metasploit File System](../../04_Reference/12_Metasploit_File_System.md)
- [14 — Common Troubleshooting](../../04_Reference/14_Common_Troubleshooting.md)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
