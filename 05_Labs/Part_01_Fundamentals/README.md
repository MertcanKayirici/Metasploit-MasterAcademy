
# Part 01 — Fundamentals

## 1. Overview

Welcome to Part 01 of Metasploit Master Academy.

This section introduces the fundamental concepts required to work with Metasploit Framework.

Before performing information gathering, vulnerability assessment, or controlled exploitation, you must understand the laboratory environment, installation process, console interface, module discovery, and configuration system.

This part establishes that foundation.

**Part:** 01 — Fundamentals  
**Difficulty:** Beginner  
**Labs:** 5  
**Estimated Duration:** 3–4 hours

---

## 2. Learning Objectives

By completing this section, you will be able to:

- Prepare an isolated cybersecurity laboratory.
- Install and verify Metasploit Framework.
- Navigate Msfconsole.
- Understand console commands and contexts.
- Search for modules using different filters.
- Interpret module search results.
- Inspect module documentation.
- Understand the Metasploit datastore.
- Configure module-level and global options.
- Identify common configuration mistakes.
- Prepare a structured environment for subsequent labs.

---

## 3. Laboratory Structure

| # | Laboratory | Difficulty | Status |
|---|---|---|---|
| 01 | Lab Environment | Beginner | Completed |
| 02 | Metasploit Installation | Beginner | Completed |
| 03 | Msfconsole Basics | Beginner | Completed |
| 04 | Searching Modules | Beginner | Completed |
| 05 | Configuring Modules | Beginner | Completed |

---

## 4. Laboratory Details

### Lab 01 — Lab Environment

**File:** `01_Lab_Environment.md`

Learn how to prepare an isolated cybersecurity laboratory.

Topics:

- Virtualization fundamentals.
- Attack and target machines.
- Virtual network modes.
- Internal network configuration.
- Connectivity verification.
- VM snapshots.
- Lab documentation.
- Isolation and safety considerations.

**Expected Outcome:** A documented and isolated testing environment.

### Lab 02 — Metasploit Installation

**File:** `02_Metasploit_Installation.md`

Learn how to install and verify Metasploit Framework.

Topics:

- Checking existing installations.
- Package manager installation.
- Official Rapid7 installation method.
- Ruby and Bundler verification.
- Msfconsole startup.
- Database configuration.
- Installation troubleshooting.

**Expected Outcome:** A working Metasploit Framework installation.

### Lab 03 — Msfconsole Basics

**File:** `03_Msfconsole_Basics.md`

Learn how to navigate the Metasploit command-line interface.

Topics:

- Starting and exiting Msfconsole.
- Understanding the console prompt.
- Startup banner.
- Help system.
- Framework version.
- Console context.
- Basic module navigation.
- Command history.
- Tab completion.
- Session and job inspection.

**Expected Outcome:** Ability to navigate Msfconsole and understand its basic commands.

### Lab 04 — Searching Modules

**File:** `04_Searching_Modules.md`

Learn how to discover and evaluate Metasploit modules.

Topics:

- Basic keyword searches.
- Module type filters.
- Platform filters.
- Name and path filters.
- CVE-based searches.
- Author-based searches.
- Combined search filters.
- Search result interpretation.
- Module rankings.
- Module documentation.

**Expected Outcome:** Ability to discover and evaluate relevant modules.

### Lab 05 — Configuring Modules

**File:** `05_Configuring_Modules.md`

Learn how to inspect and configure module options.

Topics:

- Metasploit datastore.
- Basic module options.
- Advanced options.
- Required options.
- Module-level configuration.
- Global configuration.
- `set` and `setg`.
- `unset` and `unsetg`.
- Configuration verification.
- Configuration cleanup.

**Expected Outcome:** Ability to understand and manage module configuration safely.

---

## 5. Recommended Learning Sequence

Complete the laboratories in the following order:

```text
Lab Environment
      |
      v
Metasploit Installation
      |
      v
Msfconsole Basics
      |
      v
Searching Modules
      |
      v
Configuring Modules
      |
      v
Part 01 Assessment
      |
      v
Part 02 — Information Gathering
```

Each laboratory builds upon concepts introduced in the previous one.

Do not skip the environment preparation and installation stages.

---

## 6. Practical Requirements

Before moving to Part 02, verify that your environment meets these requirements.

### Environment

- [ ] Virtual machine is available.
- [ ] Attack machine is configured.
- [ ] Target laboratory is isolated.
- [ ] Network connectivity has been verified.
- [ ] VM snapshots are available.

### Installation

- [ ] Metasploit Framework is installed.
- [ ] Msfconsole starts successfully.
- [ ] Framework version is recorded.
- [ ] Database status has been inspected.
- [ ] Installation notes are documented.

### Console Fundamentals

- [ ] General help is accessible.
- [ ] Console context is understood.
- [ ] Module inspection commands are understood.
- [ ] Command history has been tested.
- [ ] Console can be exited correctly.

### Module Discovery

- [ ] Basic searches have been performed.
- [ ] Type and platform filters have been tested.
- [ ] CVE and author searches have been explored.
- [ ] Search results have been interpreted.
- [ ] Module documentation has been inspected.

### Module Configuration

- [ ] Basic options have been inspected.
- [ ] Advanced options have been reviewed.
- [ ] Required options are understood.
- [ ] Module-level configuration has been tested.
- [ ] Global configuration has been tested.
- [ ] Temporary values have been cleaned up.

---

## 7. Part 01 Final Assessment

Complete the following assessment before proceeding.

### Task 1 — Environment Verification

Document:

- Attack machine operating system.
- Virtualization platform.
- Network mode.
- Target machine.
- Snapshot status.

### Task 2 — Installation Verification

Run:

```bash
msfconsole --version
```

Record the installed Framework version.

### Task 3 — Console Verification

Start Msfconsole:

```bash
msfconsole
```

Run:

```text
help
version
banner
db_status
```

### Task 4 — Module Discovery

Run:

```text
search type:auxiliary http
```

Identify one relevant module and inspect its documentation.

### Task 5 — Configuration Verification

Select the example module:

```text
use auxiliary/scanner/http/title
```

Inspect:

```text
show options
show advanced
show missing
```

Configure a harmless demonstration value:

```text
set THREADS 2
get THREADS
unset THREADS
```

Return to the default console:

```text
back
```

### Task 6 — Cleanup

Verify that temporary global settings have not been left behind.

Exit Msfconsole:

```text
exit
```

### Assessment Deliverable

Create:

`part-01-final-assessment.md`

Include:

- Environment details.
- Installation verification.
- Framework version.
- Console commands tested.
- Module search results.
- Module inspection notes.
- Configuration exercises.
- Problems encountered.
- Solutions applied.
- Final observations.

---

## 8. Safety Guidelines

All exercises in this academy must be performed within an explicitly authorized environment.

Follow these principles:

1. Use isolated laboratory systems.
2. Do not scan or test systems without permission.
3. Verify target scope before any assessment.
4. Understand module behavior before execution.
5. Avoid unnecessary global configuration.
6. Document changes and observations.
7. Preserve snapshots before significant laboratory changes.
8. Do not interpret a module search result as proof of vulnerability.

This section focuses on foundational knowledge and non-executing module inspection.

---

## 9. Completion Criteria

Part 01 is complete when:

- All five laboratories are completed.
- The laboratory environment is documented.
- Metasploit installation is verified.
- Msfconsole navigation is understood.
- Module searching is understood.
- Module configuration is understood.
- The final assessment record is created.

<badge color="success">5 / 5 Labs Completed</badge>

---

## 10. Next Section

After completing Part 01, continue to:

# Part 02 — Information Gathering

The next section introduces information gathering concepts and Metasploit auxiliary modules used for authorized discovery and service assessment.

Planned laboratories:

- 06 — Host Discovery
- 07 — Service Enumeration
- 08 — Port Scanning with Auxiliary
- 09 — Network Information Gathering

**Next Directory:** `Part_02_Information_Gathering/`

---

## Official References

- [Rapid7 — Metasploit Documentation](https://docs.metasploit.com/)
- [Rapid7 — Metasploit Framework](https://github.com/rapid7/metasploit-framework)
- [Kali Linux Documentation](https://www.kali.org/docs/)
- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
