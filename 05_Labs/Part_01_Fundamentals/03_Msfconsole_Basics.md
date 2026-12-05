
# Lab 03 — Msfconsole Basics

## 1. Overview

In this laboratory, you will become familiar with the Metasploit Framework command-line interface: Msfconsole.

Msfconsole is the primary interactive interface for working with Metasploit Framework. It provides access to modules, configuration options, sessions, database functionality, and other Framework features.

This lab focuses on understanding the console rather than executing security testing operations.

You will learn how to navigate the interface, access documentation, inspect commands, and understand the current console context.

**Lab Type:** Console Fundamentals  
**Difficulty:** Beginner  
**Estimated Time:** 30–45 minutes  
**Platform:** Kali Linux / Metasploit Framework

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

- Launch and exit Msfconsole.
- Understand the Msfconsole prompt.
- Use the built-in help system.
- Display Framework version information.
- Understand command syntax.
- Navigate the console.
- Inspect available commands.
- Understand module context.
- Use command history.
- Recognize common console mistakes.

---

## 3. Prerequisites

Before starting, make sure you have:

| Requirement | Description |
|---|---|
| Linux attack machine | Prepared in Lab 01 |
| Metasploit Framework | Installed in Lab 02 |
| Terminal | Linux command-line interface |
| Basic Linux knowledge | Familiarity with terminal commands |

Complete these labs first:

- [01 — Lab Environment](01_Lab_Environment.md)
- [02 — Metasploit Installation](02_Metasploit_Installation.md)

---

## 4. Exercise 1 — Launch Msfconsole

### Objective

Start the Metasploit command-line interface.

### Step 1 — Open a Terminal

Launch the terminal inside your Linux virtual machine.

### Step 2 — Start Msfconsole

Run:

```bash
msfconsole
```

Wait for the Framework to initialize.

The startup process may take some time depending on your machine and installation.

### Step 3 — Identify the Prompt

A successfully started console displays a prompt similar to:

```text
msf6 >
```

The version number may differ.

### Understanding the Prompt

| Element | Meaning |
|---|---|
| `msf` | Metasploit console |
| `6` | Framework major version in this example |
| `>` | Console is ready for input |

### Expected Result

Msfconsole starts and displays an interactive prompt.

---

## 5. Exercise 2 — Understand the Startup Banner

### Objective

Understand the information displayed when Msfconsole starts.

The startup banner may contain:

- Metasploit ASCII artwork.
- Framework version.
- Module statistics.
- Documentation URL.
- Console prompt.

Example:

```text
       =[ metasploit v6.x.x
+ -- --=[ exploits - auxiliary - post
+ -- --=[ payloads - encoders - nops
+ -- --=[ evasion

       Metasploit Documentation:
       https://docs.metasploit.com/

msf >
```

The actual output depends on the installed Framework version and available modules.

### Display the Banner Again

Inside Msfconsole:

```text
banner
```

### Expected Result

The Metasploit banner is displayed again.

---

## 6. Exercise 3 — Use the Help System

### Objective

Learn how to discover available console commands.

### Step 1 — Display General Help

```text
help
```

You can also use:

```text
?
```

Both commands open the help interface.

### Step 2 — Review Command Categories

The help output may contain commands related to:

- Core console functionality.
- Module interaction.
- Session management.
- Job management.
- Database functionality.
- Plugins.
- Resource scripts.

The exact command list depends on the installed Framework version and loaded components.

### Step 3 — Request Specific Command Help

Many commands provide their own usage information.

For example:

```text
search -h
```

```text
sessions -h
```

```text
jobs -h
```

These commands display help for their respective command interfaces.

### Expected Result

You can access general and command-specific documentation without leaving Msfconsole.

---

## 7. Exercise 4 — Display Framework Version

### Objective

Identify the installed Framework and console library versions.

### Step 1 — Use the Version Command

```text
version
```

### Step 2 — Compare with the Terminal

Exit the console:

```text
exit
```

Then run:

```bash
msfconsole --version
```

### Step 3 — Record the Results

```text
Framework Version:
Console Version:
Operating System:
Installation Method:
```

### Why Version Information Matters

Framework versions can differ in:

- Available modules.
- Command options.
- Module behavior.
- Dependency requirements.
- Bug fixes.
- Compatibility.

When troubleshooting, always record the installed version.

### Expected Result

You can identify the installed Metasploit version from both the terminal and the console.

---

## 8. Exercise 5 — Understand Console Context

### Objective

Understand how the prompt changes when interacting with different parts of Metasploit.

Msfconsole uses context to indicate where you are working.

### 8.1 Default Context

When no module is selected:

```text
msf >
```

You are in the general Framework console.

### 8.2 Module Context

Selecting a module changes the prompt.

For this exercise, use a non-executing module inspection example:

```text
use auxiliary/scanner/http/title
```

The prompt may change to:

```text
msf auxiliary(scanner/http/title) >
```

This indicates that the selected module is an auxiliary module.

Do not execute the module in this exercise.

### 8.3 Inspect the Selected Module

```text
info
```

Review the module information.

Then:

```text
show options
```

This displays the module's configurable options.

### 8.4 Return to the Default Context

```text
back
```

The prompt should return to:

```text
msf >
```

### Expected Result

You can distinguish between the default console context and a selected module context.

---

## 9. Exercise 6 — Navigate the Module Interface

### Objective

Understand the basic module navigation commands.

The following commands help you inspect and navigate modules.

| Command | Purpose |
|---|---|
| `search` | Search for modules |
| `use` | Select a module |
| `info` | Display module information |
| `show options` | Display module options |
| `show advanced` | Display advanced options when available |
| `show targets` | Display supported targets when available |
| `show payloads` | Display compatible payloads when applicable |
| `back` | Leave the selected module context |
| `help` | Display help information |

### Exercise

Run these commands one by one:

```text
search type:auxiliary http
```

Review the results.

Select the example module:

```text
use auxiliary/scanner/http/title
```

Inspect it:

```text
info
```

Review its options:

```text
show options
```

Return to the general console:

```text
back
```

### Important

Searching for or selecting a module does not execute it.

Execution requires a separate action and must only take place within the authorized laboratory scope.

### Expected Result

You can search, select, inspect, and leave a module without performing an assessment against a target.

---

## 10. Exercise 7 — Use Command History

### Objective

Review commands entered during the current console session.

### Step 1 — Enter Several Safe Commands

```text
version
help
banner
db_status
```

### Step 2 — Review Command History

```text
history
```

### Step 3 — Navigate Previous Commands

Depending on the terminal and console configuration, use the keyboard's:

- Up Arrow — Previous command.
- Down Arrow — Next command.

### Why Command History Matters

Command history helps you:

- Review previous actions.
- Repeat safe inspection commands.
- Understand the sequence of console operations.
- Troubleshoot mistakes.

Be careful when sharing command history. It may contain internal addresses or other sensitive information.

### Expected Result

You can review and navigate commands entered in the console.

---

## 11. Exercise 8 — Understand Command Completion

### Objective

Use the console's command completion feature.

### Instructions

1. Start typing a command.
2. Press the Tab key.
3. Review the available completion suggestions.
4. Continue typing or select the desired completion.

For example, begin typing:

```text
ver
```

Then press Tab.

Depending on the console context, completion may suggest an available command.

### Module Path Completion

You can also explore completion while entering a module path:

```text
use auxiliary/
```

Press Tab to inspect available completions.

### Expected Result

You understand how command completion can reduce typing errors.

---

## 12. Exercise 9 — Inspect Console State

### Objective

Inspect basic Framework information without executing modules.

### Step 1 — Display Version

```text
version
```

### Step 2 — Display Database Status

```text
db_status
```

### Step 3 — Inspect Sessions

```text
sessions -l
```

This lists active sessions, if any.

### Step 4 — Inspect Jobs

```text
jobs -l
```

This lists background jobs, if any.

### Step 5 — Review Available Commands

```text
help
```

### Interpretation

| Command | Information |
|---|---|
| `version` | Framework version |
| `db_status` | Database connection state |
| `sessions -l` | Active session information |
| `jobs -l` | Background job information |
| `help` | Available console commands |

An empty session or job list is a normal result in a newly prepared lab.

### Expected Result

You can inspect the basic state of a Metasploit console.

---

## 13. Exercise 10 — Exit Msfconsole Correctly

### Objective

Understand how to leave the console.

### Step 1 — Return to the Default Context

If you are inside a selected module:

```text
back
```

### Step 2 — Exit the Console

```text
exit
```

You can also use:

```text
quit
```

### Important Distinction

The meaning of `exit` depends on the current interface.

For example:

- In the main Msfconsole, it exits the console.
- In an active session interface, it may terminate that session.

Always identify the current prompt before using an exit command.

### Expected Result

You return to the Linux terminal.

---

## 14. Common Msfconsole Commands

This table summarizes the commands covered in this lab.

| Command | Description |
|---|---|
| `help` | Display help |
| `?` | Help alias |
| `banner` | Display the startup banner |
| `version` | Display version information |
| `search` | Search for modules |
| `use` | Select a module |
| `info` | Display module information |
| `show options` | Display module options |
| `show advanced` | Display advanced options |
| `show targets` | Display supported targets |
| `show payloads` | Display compatible payloads |
| `back` | Return to the previous console context |
| `history` | Display command history |
| `sessions -l` | List active sessions |
| `jobs -l` | List background jobs |
| `db_status` | Check database connection |
| `exit` | Exit the current interface |
| `quit` | Exit the current interface |

Command availability and behavior may vary with context and Framework version.

---

## 15. Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| `msfconsole` not found | Framework not installed or PATH issue | Review Lab 02 |
| Console starts slowly | Initial initialization or limited resources | Wait and inspect output |
| `help` produces an error | Incorrect input or console issue | Check prompt and command spelling |
| Module cannot be found | Incorrect module path or unavailable module | Search for the module |
| `show options` displays unexpected output | No module selected | Select a module first |
| Tab completion does not work | Terminal or completion issue | Check terminal input and try again |
| Database disconnected | Database unavailable or not configured | Review database status |
| Command not recognized | Wrong command or wrong context | Use `help` and inspect the prompt |

### Diagnostic Commands

```text
version
help
db_status
```

Use these commands before attempting more complicated troubleshooting.

---

## 16. Knowledge Check

### Questions

**1. What is Msfconsole?**

A. A Linux package manager  
B. The interactive Metasploit Framework interface  
C. A database server  
D. A virtualization platform  

**2. Which command displays available console commands?**

A. `help`  
B. `install`  
C. `scan`  
D. `start`  

**3. What does the prompt `msf >` indicate?**

A. Meterpreter session  
B. Default Framework console context  
C. Linux root terminal  
D. PostgreSQL shell  

**4. Which command displays Framework version information?**

A. `version`  
B. `status`  
C. `show modules`  
D. `identify`  

**5. What does the `use` command do?**

A. Execute every module  
B. Select a module  
C. Install a package  
D. Close a session  

**6. Which command returns from a selected module context?**

A. `quit`  
B. `back`  
C. `clear`  
D. `reset`  

**7. Does selecting a module automatically execute it?**

A. Yes  
B. No  
C. Only auxiliary modules  
D. Only exploit modules  

**8. What is the purpose of `history`?**

A. Display network routes  
B. Display previously entered commands  
C. Display installed packages  
D. Display target operating systems  

**9. Which command lists active sessions?**

A. `sessions -l`  
B. `session-start`  
C. `show active`  
D. `list-hosts`  

**10. Why should you inspect the current prompt before using `exit`?**

A. The command may behave differently depending on the current interface  
B. It changes the Framework version  
C. It automatically installs modules  
D. It always deletes the database  

### Answer Key

| Question | Answer |
|---|---|
| 1 | B |
| 2 | A |
| 3 | B |
| 4 | A |
| 5 | B |
| 6 | B |
| 7 | B |
| 8 | B |
| 9 | A |
| 10 | A |

---

## 17. Lab Completion Criteria

This laboratory is complete when:

- Msfconsole starts successfully.
- The startup banner is understood.
- General help is accessible.
- Version information is recorded.
- Module context is understood.
- A module can be selected and inspected.
- The `back` command is understood.
- Command history is reviewed.
- Active sessions and jobs can be inspected.
- Msfconsole can be exited correctly.

### Deliverable

Create a file named:

`msfconsole-basics.md`

Suggested contents:

```markdown
# Msfconsole Basics — Lab Record

## Environment
Operating System:
Metasploit Version:

## Console
Msfconsole Started: Yes / No
Startup Banner Reviewed: Yes / No

## Commands Tested
- help
- version
- banner
- search
- use
- info
- show options
- back
- history
- db_status
- sessions -l
- jobs -l
- exit

## Module Context
Selected Module:
Module Information Reviewed: Yes / No
Module Executed: No

## Notes
Problems:
Solutions:
Additional Observations:
```

---

## 18. Official References

- [Metasploit — Using Metasploit](https://docs.metasploit.com/docs/using-metasploit/basics/using-metasploit.html)
- [Metasploit — Module Documentation](https://docs.metasploit.com/docs/using-metasploit/basics/module-documentation.html)
- [Metasploit — How to Use a Module Appropriately](https://docs.metasploit.com/docs/using-metasploit/basics/how-to-use-a-metasploit-module-appropriately.html)
- [Metasploit — Managing Sessions](https://docs.metasploit.com/docs/using-metasploit/basics/managing-sessions.html)
- [Metasploit Framework — GitHub Repository](https://github.com/rapid7/metasploit-framework)

---

## Related Labs

- [01 — Lab Environment](01_Lab_Environment.md)
- [02 — Metasploit Installation](02_Metasploit_Installation.md)
- [04 — Searching Modules](04_Searching_Modules.md)
- [05 — Configuring Modules](05_Configuring_Modules.md)

## Related References

- [01 — Msfconsole Commands](../../04_Reference/01_Msfconsole_Commands.md)
- [02 — Module Categories](../../04_Reference/02_Module_Categories.md)
- [08 — Msfconsole Options](../../04_Reference/08_Msfconsole_Options.md)
- [09 — Session Management](../../04_Reference/09_Session_Management.md)
- [14 — Common Troubleshooting](../../04_Reference/14_Common_Troubleshooting.md)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
