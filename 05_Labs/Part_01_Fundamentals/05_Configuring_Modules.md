
# Lab 05 — Configuring Metasploit Modules

## 1. Overview

Metasploit modules use configurable options to define how they behave.

These options are stored in the Framework datastore and can exist at different levels:

- Module-level options.
- Global options.
- Advanced options.
- Payload-specific options, when applicable.

Understanding module configuration is essential before performing any security assessment.

In this laboratory, you will inspect module options, configure harmless example values, retrieve configuration values, and reset settings.

**No modules will be executed during this laboratory.**

**Lab Type:** Module Configuration  
**Difficulty:** Beginner  
**Estimated Time:** 40–55 minutes  
**Platform:** Kali Linux / Metasploit Framework

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

- Understand the Metasploit datastore.
- Inspect basic and advanced module options.
- Identify required and optional settings.
- Configure module-level options.
- Configure global options.
- Retrieve configured values.
- Remove individual configuration values.
- Understand the difference between `set` and `setg`.
- Reset configuration safely.
- Recognize common configuration mistakes.

---

## 3. Prerequisites

| Requirement | Description |
|---|---|
| Linux attack machine | Prepared in Lab 01 |
| Metasploit Framework | Installed in Lab 02 |
| Msfconsole basics | Completed Lab 03 |
| Module searching | Completed Lab 04 |

Related labs:

- [01 — Lab Environment](01_Lab_Environment.md)
- [02 — Metasploit Installation](02_Metasploit_Installation.md)
- [03 — Msfconsole Basics](03_Msfconsole_Basics.md)
- [04 — Searching Modules](04_Searching_Modules.md)

---

## 4. Understanding the Metasploit Datastore

The datastore is a collection of named configuration values used by Metasploit components.

It allows modules and other Framework components to receive configuration without requiring their settings to be hardcoded.

For example, a module may define options related to:

- Target addresses.
- Network ports.
- Request paths.
- Timeouts.
- Thread counts.
- Proxy configuration.
- Payload settings.

The available options depend on the selected module.

### 4.1 Module-Level Options

Module-level options belong to the currently selected module.

They are configured with:

```text
set OPTION VALUE
```

### 4.2 Global Options

Global options can be shared across modules.

They are configured with:

```text
setg OPTION VALUE
```

### 4.3 Configuration Overview

| Command | Purpose |
|---|---|
| `set` | Set a module-level or context-specific value |
| `get` | Retrieve a context-specific value |
| `unset` | Remove a context-specific value |
| `setg` | Set a global value |
| `getg` | Retrieve a global value |
| `unsetg` | Remove a global value |
| `show options` | Display basic module options |
| `show advanced` | Display advanced module options |
| `show missing` | Display required options that are not configured |

The exact options available depend on the current module and Framework version.

---

## 5. Exercise 1 — Select a Safe Example Module

### Objective

Load a module so that you can inspect its configuration interface.

### Step 1 — Start Msfconsole

```bash
msfconsole
```

### Step 2 — Select the HTTP Title Auxiliary Module

```text
use auxiliary/scanner/http/title
```

This module is used as a configuration example.

Do not execute it.

### Step 3 — Inspect the Module

```text
info
```

### Step 4 — Display Basic Options

```text
show options
```

### Expected Result

You should see a table containing module options.

Depending on the installed Framework version, the output may include:

| Option | Description |
|---|---|
| RHOSTS | Target host or hosts |
| RPORT | Target service port |
| TARGETURI | HTTP path |
| SSL | Whether SSL/TLS is used |
| THREADS | Number of concurrent workers |
| VHOST | Virtual host value |

The exact output is determined by the installed module.

### Important

Some displayed options refer to network targets. Do not configure real external targets in this lab.

---

## 6. Exercise 2 — Understand Option Properties

### Objective

Learn how to interpret the module options table.

A typical option table contains:

| Column | Meaning |
|---|---|
| Name | Option identifier |
| Current Setting | Current configured value |
| Required | Whether the option is required |
| Description | Explanation of the option |

### Example

```text
Name         Current Setting   Required   Description
----         ---------------   --------   -----------
RHOSTS                         yes        Target host(s)
RPORT        80                yes        Target port
THREADS      1                 yes        Concurrent workers
SSL          false             no         Use SSL/TLS
```

This is an illustrative example, not a guaranteed output.

### Understanding Required Options

- `yes`: The module requires the option to have a valid value for its intended operation.
- `no`: The option is optional and may use a default value.

### Understanding Current Settings

An empty value means that no explicit value is currently displayed.

A populated value may represent:

- A module default.
- A global value.
- A previously configured value.

### Expected Result

You can interpret the basic structure of an options table.

---

## 7. Exercise 3 — Inspect Advanced Options

### Objective

Discover additional configuration options.

### Step 1 — Display Advanced Options

```text
show advanced
```

### Step 2 — Review the Output

Advanced options may control:

- Timeouts.
- Protocol behavior.
- Debugging.
- Connection handling.
- Additional module behavior.

### Step 3 — Compare Basic and Advanced Options

| Basic Options | Advanced Options |
|---|---|
| Common configuration values | Additional configuration values |
| Usually required for normal operation | Often used for specialized behavior |
| Displayed by `show options` | Displayed by `show advanced` |

### Step 4 — Inspect Missing Required Options

```text
show missing
```

This command helps identify required settings that have not been configured.

### Expected Result

You can distinguish basic options, advanced options, and missing required settings.

---

## 8. Exercise 4 — Configure a Module-Level Option

### Objective

Learn how `set` works without configuring a real target.

For this exercise, use a harmless configuration value.

### Step 1 — Confirm the Current Context

```text
show options
```

### Step 2 — Configure a Demonstration Value

```text
set THREADS 2
```

The expected response is similar to:

```text
THREADS => 2
```

### Step 3 — Verify the Value

```text
show options
```

Find the `THREADS` row.

Its current setting should display `2`.

### Step 4 — Retrieve the Value Directly

```text
get THREADS
```

### Understanding `set`

The general syntax is:

```text
set OPTION VALUE
```

Examples of harmless configuration values include:

```text
set THREADS 2
set SSL false
```

Only use an option if it exists in the currently selected module.

### Expected Result

You can configure and verify a module-level option.

---

## 9. Exercise 5 — Remove a Module-Level Option

### Objective

Understand how to remove a configured value.

### Step 1 — Configure a Demonstration Value

```text
set THREADS 2
```

### Step 2 — Remove the Value

```text
unset THREADS
```

### Step 3 — Verify the Result

```text
show options
```

Or:

```text
get THREADS
```

The explicit value should no longer be configured at the module level.

The option may still display its default value or inherit another applicable value.

### Understanding `unset`

General syntax:

```text
unset OPTION
```

It removes the specified context-level setting.

### Expected Result

You can remove a module-level configuration value.

---

## 10. Exercise 6 — Configure a Global Option

### Objective

Understand how `setg` creates a global configuration value.

Global configuration can influence multiple modules, so it should be used carefully.

For this exercise, use a harmless demonstration value.

### Step 1 — Return to the Default Console

```text
back
```

### Step 2 — Set a Global Demonstration Value

```text
setg THREADS 2
```

Expected response:

```text
THREADS => 2
```

### Step 3 — Retrieve the Global Value

```text
getg THREADS
```

### Step 4 — Inspect the Global Value in Another Context

Select the example module again:

```text
use auxiliary/scanner/http/title
```

Inspect its options:

```text
show options
```

If the module recognizes the global `THREADS` option, the global value may be reflected in its current configuration.

### Important

Global values are not necessarily valid or applicable to every module.

A module must recognize an option for it to be meaningful.

### Expected Result

You understand the difference between global and module-level configuration.

---

## 11. Exercise 7 — Remove a Global Option

### Objective

Learn how to remove a global configuration value.

### Step 1 — Return to the Default Console

```text
back
```

### Step 2 — Remove the Global Value

```text
unsetg THREADS
```

### Step 3 — Verify the Result

```text
getg THREADS
```

The explicitly configured global value should no longer be present.

### Understanding `unsetg`

General syntax:

```text
unsetg OPTION
```

This removes a global datastore value.

### Expected Result

You can remove a global configuration value.

---

## 12. Exercise 8 — Compare set, setg, unset, and unsetg

### Objective

Understand the four fundamental configuration commands.

| Command | Scope | Action |
|---|---|---|
| `set` | Current context | Configure a value |
| `setg` | Global | Configure a shared value |
| `unset` | Current context | Remove a value |
| `unsetg` | Global | Remove a shared value |

### Practical Comparison

Module-level configuration:

```text
use auxiliary/scanner/http/title
set THREADS 2
get THREADS
unset THREADS
```

Global configuration:

```text
back
setg THREADS 2
getg THREADS
unsetg THREADS
```

### Key Difference

Use `set` when a value should apply to the current module context.

Use `setg` only when a value is intentionally intended to be shared across modules.

### Expected Result

You can explain the difference between module-level and global configuration.

---

## 13. Exercise 9 — Inspect All Available Datastore Options

### Objective

Understand how to discover the options available in the current context.

### Step 1 — Select the Example Module

```text
use auxiliary/scanner/http/title
```

### Step 2 — Display Basic Options

```text
show options
```

### Step 3 — Display Advanced Options

```text
show advanced
```

### Step 4 — Display Missing Options

```text
show missing
```

### Step 5 — Display Datastore Information

```text
set
```

When used without arguments, `set` displays datastore values available in the current context.

### Expected Result

You can inspect the configuration information available to the selected module.

---

## 14. Exercise 10 — Save and Reset Configuration Carefully

### Objective

Understand configuration persistence and safe cleanup.

### Saving Configuration

Metasploit provides the `save` command:

```text
save
```

It saves active datastore settings.

Be careful when using this command: global and other active settings may be included.

Do not save demonstration values unless you intentionally want them to persist.

### Cleaning Up the Lab

If you configured the example module:

```text
unset THREADS
```

Return to the default console:

```text
back
```

If you configured the global value:

```text
unsetg THREADS
```

Verify:

```text
getg THREADS
```

### Important

Do not use configuration reset commands without understanding their scope.

Before removing settings, identify whether they are module-level or global.

### Expected Result

You can clean up the demonstration configuration without unintentionally retaining settings.

---

## 15. Configuration Workflow

Use this sequence when preparing a module for an authorized assessment.

```text
1. Select the module
          |
          v
2. Read module documentation
          |
          v
3. Display basic options
          |
          v
4. Display advanced options
          |
          v
5. Identify missing required options
          |
          v
6. Verify the authorized scope
          |
          v
7. Configure only necessary values
          |
          v
8. Review all settings
          |
          v
9. Document the configuration
          |
          v
10. Execute only if separately authorized
```

### Configuration Checklist

Before any module execution, verify:

- The module is appropriate for the assessment.
- The target is within the written scope.
- Required options are understood.
- Optional settings are appropriate.
- Global values will not affect unrelated modules.
- No unintended target addresses are configured.
- The configuration has been reviewed.
- The activity is authorized.

---

## 16. Common Configuration Mistakes

| Mistake | Explanation | Recommended Action |
|---|---|---|
| Using `set` in the wrong context | No module is selected or the option is unavailable | Inspect the prompt and module options |
| Confusing `set` with `setg` | Local and global scopes are different | Verify the intended scope |
| Forgetting global values | A value may affect later module configurations | Review and remove unnecessary global values |
| Using an invalid option | The selected module does not recognize it | Check `show options` |
| Ignoring required options | The module may not be ready for operation | Use `show missing` |
| Changing advanced settings without understanding them | Behavior may change unexpectedly | Read module documentation |
| Saving temporary settings | Demonstration values may persist | Review settings before using `save` |
| Assuming defaults are universal | Defaults differ between modules | Inspect the selected module |

---

## 17. Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| Option not recognized | Incorrect option name | Run `show options` |
| `get` returns no value | Option is not explicitly set in the current context | Inspect module and global settings |
| Global value appears unexpectedly | Previously configured global datastore value | Use `getg` and review global settings |
| `unset` does not remove an inherited value | A global or default value may still apply | Inspect the global datastore |
| `show advanced` displays many options | Module has extensive advanced configuration | Review only relevant options |
| `show missing` displays required values | Required configuration is incomplete | Identify the missing values |
| Configuration differs after changing modules | Different modules expose different options | Inspect each module independently |

### Diagnostic Commands

```text
show options
show advanced
show missing
get THREADS
getg THREADS
```

Use these commands to understand the current configuration before changing anything.

---

## 18. Practical Assessment

### Scenario

You are preparing an isolated training environment.

Your task is to inspect a module's configuration interface and demonstrate the difference between local and global settings.

Do not execute any modules.

### Tasks

**Task 1 — Select a Module**

```text
use auxiliary/scanner/http/title
```

**Task 2 — Inspect Basic Options**

```text
show options
```

**Task 3 — Inspect Advanced Options**

```text
show advanced
```

**Task 4 — Inspect Missing Options**

```text
show missing
```

**Task 5 — Configure a Local Demonstration Value**

```text
set THREADS 2
```

Verify:

```text
get THREADS
```

**Task 6 — Remove the Local Value**

```text
unset THREADS
```

**Task 7 — Configure a Global Demonstration Value**

```text
back
setg THREADS 2
```

Verify:

```text
getg THREADS
```

**Task 8 — Remove the Global Value**

```text
unsetg THREADS
```

Verify:

```text
getg THREADS
```

### Submission Table

| Task | Command | Completed |
|---|---|---|
| 1 | `use auxiliary/scanner/http/title` | |
| 2 | `show options` | |
| 3 | `show advanced` | |
| 4 | `show missing` | |
| 5 | `set THREADS 2` / `get THREADS` | |
| 6 | `unset THREADS` | |
| 7 | `setg THREADS 2` / `getg THREADS` | |
| 8 | `unsetg THREADS` | |

---

## 19. Knowledge Check

### Questions

**1. What is the Metasploit datastore?**

A. A database backup tool  
B. A collection of named configuration values  
C. A network scanner  
D. A Linux package manager  

**2. Which command configures a module-level value?**

A. `set`  
B. `setg`  
C. `unsetg`  
D. `back`  

**3. Which command configures a global value?**

A. `get`  
B. `setg`  
C. `unset`  
D. `info`  

**4. Which command displays basic module options?**

A. `show options`  
B. `show sessions`  
C. `show history`  
D. `show modules`  

**5. Which command displays advanced options?**

A. `show advanced`  
B. `show global`  
C. `show database`  
D. `show payloads`  

**6. What does `show missing` display?**

A. Missing Framework files  
B. Required options that have not been configured  
C. Missing modules  
D. Missing Linux packages  

**7. Which command removes a module-level value?**

A. `unset`  
B. `unsetg`  
C. `back`  
D. `exit`  

**8. Which command retrieves a global value?**

A. `get`  
B. `getg`  
C. `set`  
D. `info`  

**9. Why should global values be used carefully?**

A. They may affect configuration across multiple modules  
B. They uninstall modules  
C. They disable the database  
D. They change the operating system  

**10. Does configuring a module automatically execute it?**

A. Yes  
B. No  

### Answer Key

| Question | Answer |
|---|---|
| 1 | B |
| 2 | A |
| 3 | B |
| 4 | A |
| 5 | A |
| 6 | B |
| 7 | A |
| 8 | B |
| 9 | A |
| 10 | B |

---

## 20. Lab Completion Criteria

This laboratory is complete when:

- The datastore concept is understood.
- Basic module options have been inspected.
- Advanced options have been inspected.
- Missing required options have been identified.
- A module-level value has been configured.
- A module-level value has been removed.
- A global value has been configured.
- A global value has been removed.
- `get` and `getg` have been tested.
- Configuration scope is understood.
- Temporary settings have been cleaned up.
- No module has been executed.

### Deliverable

Create a file named:

`module-configuration-record.md`

Suggested contents:

```markdown
# Module Configuration — Lab Record

## Environment
Operating System:
Metasploit Version:

## Selected Module
Module Path:
Module Type:

## Option Inspection
- [ ] Basic options
- [ ] Advanced options
- [ ] Missing options

## Module-Level Configuration
Option:
Demonstration Value:
Verification:
Cleanup:

## Global Configuration
Option:
Demonstration Value:
Verification:
Cleanup:

## Configuration Concepts
Difference Between set and setg:
Difference Between unset and unsetg:

## Safety
Modules Executed: No
Authorized Environment: Yes

## Notes
Problems:
Solutions:
Additional Observations:
```

---

## 21. Official References

- [Rapid7 — Using Metasploit](https://docs.metasploit.com/docs/using-metasploit/basics/using-metasploit.html)
- [Rapid7 — How to Use Datastore Options](https://github.com/rapid7/metasploit-framework/blob/master/docs/metasploit-framework.wiki/How-to-use-datastore-options.md)
- [Rapid7 — How to Use a Metasploit Module Appropriately](https://github.com/rapid7/metasploit-framework/blob/master/docs/metasploit-framework.wiki/How-to-use-a-Metasploit-module-appropriately.md)
- [Rapid7 — Managing Metasploit](https://docs.rapid7.com/metasploit/managing-metasploit/)
- [Metasploit Framework — Console Core Commands](https://github.com/rapid7/metasploit-framework/blob/master/lib/msf/ui/console/command_dispatcher/core.rb)

---

## Related Labs

- [03 — Msfconsole Basics](03_Msfconsole_Basics.md)
- [04 — Searching Modules](04_Searching_Modules.md)
- [06 — Host Discovery](../Part_02_Information_Gathering/06_Host_Discovery.md)

## Related References

- [01 — Msfconsole Commands](../../04_Reference/01_Msfconsole_Commands.md)
- [02 — Module Categories](../../04_Reference/02_Module_Categories.md)
- [04 — Exploit Modules](../../04_Reference/04_Exploit_Modules.md)
- [08 — Msfconsole Options](../../04_Reference/08_Msfconsole_Options.md)
- [14 — Common Troubleshooting](../../04_Reference/14_Common_Troubleshooting.md)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
