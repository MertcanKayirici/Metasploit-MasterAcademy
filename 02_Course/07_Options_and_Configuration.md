
# 07 - Options and Configuration

## 1. Introduction

Metasploit modules require configuration before they can perform their intended tasks.

Each module has its own set of options. These options define parameters such as target addresses, ports, network interfaces, payloads, and execution settings.

Understanding how to configure these options correctly is essential for using the Metasploit Framework effectively.

This lesson covers module-specific options, global options, required parameters, advanced settings, and configuration management.

## 2. Learning Objectives

By the end of this lesson, you will be able to:

- Understand the Metasploit datastore.
- Identify required and optional module options.
- Display module configuration options.
- Set and unset module-specific values.
- Configure global datastore values.
- Understand the difference between `set` and `setg`.
- Inspect advanced module options.
- Identify missing required parameters.
- Manage configuration safely and efficiently.
- Troubleshoot common configuration mistakes.

## 3. Understanding the Metasploit Datastore

The Metasploit Framework uses a datastore to manage configuration values.

The datastore stores parameters used by modules and other framework components.

Examples include:

- Target IP addresses.
- Target ports.
- Local IP addresses.
- Local ports.
- Payload selections.
- Thread counts.
- SSL settings.
- Module-specific parameters.

Metasploit configuration values can be managed at different levels.

### 3.1 Module-Specific Options

Module-specific options apply to the currently selected module.

Use:

```bash
set OPTION VALUE
```

Example:

```bash
set RHOSTS 192.0.2.10
```

This sets the `RHOSTS` value for the current module.

### 3.2 Global Options

Global options can be shared across modules.

Use:

```bash
setg OPTION VALUE
```

Example:

```bash
setg RHOSTS 192.0.2.10
```

Global values can reduce repetitive configuration when working with multiple compatible modules.

**Important:** Global values may be inherited by modules that recognize the corresponding option. Always inspect the current module configuration before using it.

## 4. Viewing Module Options

After selecting a module, inspect its available options.

```bash
show options
```

This command displays the module's configuration options.

Typical information includes:

| Field | Description |
|---|---|
| Name | Option name |
| Current Setting | Currently configured value |
| Required | Whether the option is required |
| Description | Explanation of the option |

Example:

```bash
use auxiliary/scanner/portscan/tcp
show options
```

The exact options depend on the selected module.

### 4.1 Viewing Advanced Options

Some modules provide additional configuration parameters.

Use:

```bash
show advanced
```

Advanced options may include:

- Connection timeouts.
- Retry behavior.
- Proxy configuration.
- Advanced execution settings.

Not every module provides the same advanced options.

### 4.2 Viewing Missing Options

To identify required options that have not been configured:

```bash
show missing
```

This is useful when troubleshooting a module that is not ready to execute.

### 4.3 Viewing Module Information

Use:

```bash
info
```

This displays information about the currently selected module.

Depending on the module, the output may include:

- Module name and description.
- Author information.
- References.
- Supported targets.
- Available options.
- Related payload information.

## 5. Setting Module Options

The `set` command assigns a value to a module option.

Syntax:

```bash
set OPTION VALUE
```

Examples:

```bash
set RHOSTS 192.0.2.10
set RPORT 80
set THREADS 10
```

These examples demonstrate configuration syntax only. The options must be supported by the selected module.

### 5.1 Reading Current Values

Use:

```bash
get OPTION
```

Example:

```bash
get RHOSTS
```

You can also use:

```bash
show options
```

to review the complete module configuration.

### 5.2 Unsetting Module Options

To remove a module-specific value:

```bash
unset OPTION
```

Example:

```bash
unset RHOSTS
```

Removing a local value may reveal an inherited global value or the module's default value, where applicable.

## 6. Managing Global Options

Global options are useful when multiple modules share configuration parameters.

### 6.1 Setting a Global Option

```bash
setg RHOSTS 192.0.2.10
```

The value becomes available to compatible modules.

### 6.2 Reading a Global Option

```bash
getg RHOSTS
```

### 6.3 Removing a Global Option

```bash
unsetg RHOSTS
```

This removes the global datastore value.

### 6.4 Comparing set and setg

| Command | Scope |
|---|---|
| `set` | Current module |
| `setg` | Global datastore |
| `unset` | Removes a module-specific value |
| `unsetg` | Removes a global value |
| `get` | Reads an option value |
| `getg` | Reads a global option value |

### 6.5 Configuration Precedence

A module may use a module-specific value, an inherited global value, or its default value.

A module-specific setting can override an inherited global value.

For this reason, always inspect the active configuration:

```bash
show options
```

Do not assume that every module uses the same configuration values.

## 7. Common Metasploit Options

Metasploit options vary by module. The following are common examples.

| Option | Description |
|---|---|
| `RHOST` | Remote target host |
| `RHOSTS` | Remote target hosts |
| `RPORT` | Remote target port |
| `LHOST` | Local host or listener address |
| `LPORT` | Local listener port |
| `THREADS` | Number of concurrent threads, where supported |
| `SSL` | Enables or disables SSL, where supported |
| `TARGETURI` | Target application base path |
| `TARGET` | Selects a module-supported target |
| `PAYLOAD` | Selects a compatible payload |

### 7.1 RHOST and RHOSTS

`RHOST` commonly represents a single remote host.

`RHOSTS` commonly represents one or more remote hosts.

Example:

```bash
set RHOSTS 192.0.2.10
```

Not all modules support both options. Always check the module's option list.

### 7.2 RPORT

Specifies the remote service port.

Example:

```bash
set RPORT 80
```

The correct value depends on the target service and selected module.

### 7.3 LHOST and LPORT

These options are commonly used by modules that require a local listener or callback configuration.

Example:

```bash
set LHOST 192.0.2.20
set LPORT 4444
```

Use an address that belongs to your authorized lab environment and is reachable from the relevant network.

### 7.4 THREADS

Controls concurrency in modules that support this option.

Example:

```bash
set THREADS 10
```

Increasing concurrency may increase resource consumption or network traffic.

### 7.5 SSL

Some modules support an SSL option.

Example:

```bash
set SSL true
```

The accepted values and behavior depend on the module.

### 7.6 TARGETURI

Some web application modules require a base URI.

Example:

```bash
set TARGETURI /app/
```

The correct path depends on the application and module documentation.

### 7.7 TARGET

Some exploit modules support multiple target configurations.

Use:

```bash
show targets
```

to inspect supported target profiles.

A target profile may define platform, architecture, or other exploit-specific characteristics.

## 8. Payload Configuration

Exploit modules may support different payloads.

To inspect available payloads for the selected exploit:

```bash
show payloads
```

To select a compatible payload:

```bash
set PAYLOAD <payload_name>
```

Example syntax:

```bash
set PAYLOAD <compatible_payload>
```

The payload must be compatible with the selected exploit module and target.

Inspect the module information and payload list before making a selection.

## 9. Advanced Configuration

Some modules provide advanced options that are not displayed in the standard option list.

Use:

```bash
show advanced
```

Advanced options may affect:

- Network behavior.
- Connection handling.
- Timeouts.
- Retry mechanisms.
- Proxy settings.
- Module execution behavior.

Do not change advanced settings without understanding their purpose.

## 10. Saving Configuration

Metasploit provides a command for saving datastore configuration.

```bash
save
```

This can preserve datastore settings for later console sessions, depending on the configuration and environment.

Avoid saving sensitive values such as passwords, tokens, or private credentials in persistent configuration files.

If you use shared systems or temporary lab environments, review saved settings before leaving the environment.

## 11. Working with Values Containing Spaces

Some option values may contain spaces.

Where supported, use quotation marks to keep the value together.

Example:

```bash
set USERNAME "test user"
```

Always verify the resulting value:

```bash
show options
```

The exact parsing behavior can depend on the console command and option.

## 12. Common Configuration Mistakes

### 12.1 Missing Required Options

**Problem:** A module reports that required options are missing.

**Solution:**

```bash
show missing
show options
```

Configure the missing values supported by the selected module.

### 12.2 Incorrect Option Names

**Problem:** An option is not recognized.

**Solution:**

```bash
show options
show advanced
info
```

Check the exact option name and spelling.

### 12.3 Incorrect Target Address

**Problem:** The configured address does not correspond to the intended lab system.

**Solution:**

```bash
get RHOSTS
show options
```

Verify the target address against your lab documentation.

### 12.4 Unexpected Global Values

**Problem:** A module uses a value that was configured previously.

**Solution:**

```bash
show options
get OPTION
getg OPTION
```

Review both module-specific and global settings.

Remove unwanted values when necessary:

```bash
unset OPTION
unsetg OPTION
```

### 12.5 Incompatible Payload

**Problem:** The selected payload is not compatible with the exploit module.

**Solution:**

```bash
show payloads
info
```

Choose a payload supported by the selected module and target.

## 13. Recommended Configuration Workflow

A consistent configuration workflow reduces mistakes.

```text
Start msfconsole
      |
      v
Select a module
      |
      v
Inspect module information
      |
      v
Show available options
      |
      v
Identify required parameters
      |
      v
Configure module options
      |
      v
Review global and local values
      |
      v
Check missing options
      |
      v
Verify configuration
      |
      v
Ready for the next workflow stage
```

Recommended command sequence:

```bash
use <module_path>
info
show options
show advanced
show missing
```

Configure only the options required for your authorized lab task.

## 14. Practical Lab - Configuration Fundamentals

### Lab Objective

Practice inspecting and managing module options without executing a scan or exploit.

### Step 1 - Start Metasploit

```bash
msfconsole
```

### Step 2 - Select a Module

```bash
use auxiliary/scanner/portscan/tcp
```

### Step 3 - Inspect Its Options

```bash
show options
```

### Step 4 - Configure a Documentation Address

```bash
set RHOSTS 192.0.2.10
```

`192.0.2.10` belongs to the TEST-NET-1 documentation range. It is used here as an example value, not as a real target.

### Step 5 - Read the Configured Value

```bash
get RHOSTS
```

### Step 6 - Inspect Missing Options

```bash
show missing
```

### Step 7 - Remove the Module-Specific Value

```bash
unset RHOSTS
```

### Step 8 - Review the Configuration Again

```bash
show options
```

### Step 9 - Exit Metasploit

```bash
exit
```

**Lab Safety:** This exercise is limited to configuration inspection. Do not execute the module against systems without explicit authorization.

## 15. Knowledge Check

Test your understanding.

1. What is the difference between `set` and `setg`?
2. Which command displays module options?
3. Which command displays advanced options?
4. What does `show missing` identify?
5. Which command removes a module-specific option?
6. Which command removes a global option?
7. What is the purpose of `RHOSTS`?
8. What is the difference between `RHOST` and `LHOST`?
9. Which command displays supported target profiles?
10. Why should global datastore values be reviewed when switching modules?

## 16. Best Practices

- Inspect module information before configuring options.
- Check required parameters before proceeding.
- Prefer module-specific settings when global configuration is unnecessary.
- Review inherited global values when switching modules.
- Verify configured values before moving to the next workflow stage.
- Do not assume every module supports the same options.
- Avoid storing sensitive credentials in persistent configuration.
- Use documentation addresses only for configuration practice.
- Perform security testing only in authorized environments.

## 17. Summary

In this lesson, you learned how to:

- Understand the Metasploit datastore.
- Configure module-specific options.
- Configure global datastore values.
- Inspect standard and advanced options.
- Identify missing required parameters.
- Read and remove configuration values.
- Understand common module options.
- Inspect payload and target compatibility.
- Save configuration settings.
- Troubleshoot common configuration mistakes.

Correct configuration is a fundamental part of working with Metasploit. Before using any module, understand its options and verify the values it will use.

## Next Lesson

**08 - Auxiliary Modules**

In the next lesson, you will explore Metasploit Auxiliary Modules and learn how they support information gathering, service discovery, and security assessment.
