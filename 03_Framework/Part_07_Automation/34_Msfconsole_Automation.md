
# 34. Msfconsole Automation

## 1. Introduction

MSFconsole is the primary command-line interface of Metasploit Framework.

Although it is commonly used interactively, it also supports several automation capabilities through command-line arguments, startup configuration, command execution, plugins, and Resource Scripts.

These capabilities allow security professionals to create repeatable workflows and reduce repetitive manual operations.

This lesson explores how to automate MSFconsole itself rather than focusing only on Resource Scripts.

### Learning Objectives

By the end of this lesson, you should understand:

- How MSFconsole automation works.
- Important command-line options.
- How to execute commands during startup.
- How to load configuration files.
- How to control console output.
- How to manage command history.
- How to combine automation mechanisms.
- How to troubleshoot automated startup workflows.

---

## 2. Understanding MSFconsole Automation

MSFconsole automation means controlling how the console starts, loads configuration, processes commands, and handles output.

There are several automation mechanisms.

| Mechanism | Purpose |
|---|---|
| Command-line arguments | Control console startup |
| Resource Scripts | Execute predefined command sequences |
| Configuration files | Load predefined settings |
| Plugins | Extend Framework functionality |
| Output redirection | Save console output |
| Command history | Review previously entered commands |

### Conceptual Architecture

```text
                MSFconsole
                    |
          +---------+---------+
          |         |         |
          v         v         v
      Startup   Configuration  Plugins
      Options       Files
          |         |         |
          +---------+---------+
                    |
                    v
             Command Processing
                    |
          +---------+---------+
          |         |         |
          v         v         v
       Resource   Interactive  Output
       Scripts    Commands     Handling
```

These mechanisms can be combined to build structured automation workflows.

---

## 3. MSFconsole Command-Line Options

MSFconsole supports several command-line options.

These options are processed before or during console initialization.

To display available options:

```bash
msfconsole --help
```

You can also use:

```bash
msfconsole -h
```

### Common Options

| Option | Description |
|---|---|
| `-h` | Display help |
| `-v` | Display version information |
| `-q` | Start without the startup banner |
| `-r` | Execute a Resource Script |
| `-x` | Execute specified console commands |
| `-c` | Load a configuration file |
| `-o` | Write console output to a file |
| `-H` | Specify a command history file |
| `-p` | Load a plugin at startup |
| `-y` | Specify a YAML database configuration file |
| `-n` | Disable database support |

**Note:** Available options may change between Framework releases. Always check the help output of your installed version.

---

## 4. Quiet Mode

Quiet mode suppresses the normal startup banner.

### Command

```bash
msfconsole -q
```

### Why Use Quiet Mode?

- Cleaner terminal output.
- Less visual clutter.
- Easier automation logs.
- More compact startup behavior.

### Important

Quiet mode does not disable all console output.

Commands can still produce results, errors, and status messages.

It is an output-presentation option, not a security feature.

---

## 5. Executing Commands During Startup

MSFconsole provides the `-x` option to execute console commands.

### Basic Syntax

```bash
msfconsole -x "COMMAND"
```

### Example

```bash
msfconsole -x "version"
```

This starts MSFconsole and executes the specified console command.

### Multiple Commands

Multiple commands can be separated with semicolons.

```bash
msfconsole -x "version; help"
```

### Example: Database Status

```bash
msfconsole -x "db_status"
```

This is useful for checking database integration in a controlled laboratory.

### Example: Display Workspace Information

```bash
msfconsole -x "workspace"
```

### Why Is This Useful?

- Automating initial checks.
- Running predefined inspection commands.
- Testing console availability.
- Creating repeatable laboratory workflows.

### Important Consideration

Command execution does not automatically guarantee that every command succeeded.

Always inspect the resulting output and verify the expected state.

---

## 6. Combining Quiet Mode and Command Execution

Startup options can be combined.

### Example

```bash
msfconsole -q -x "version"
```

This starts the console quietly and executes the version command.

### Another Example

```bash
msfconsole -q -x "db_status; workspace"
```

This performs two inspection operations without displaying the startup banner.

### Benefits

- Cleaner output.
- Less manual interaction.
- Repeatable startup checks.
- Easier integration with laboratory scripts.

---

## 7. Loading Resource Scripts at Startup

MSFconsole supports Resource Scripts through the `-r` option.

### Syntax

```bash
msfconsole -r script.rc
```

### Example

```bash
msfconsole -r database_check.rc
```

The console starts and executes the commands contained in the resource file.

### Combining Options

```bash
msfconsole -q -r database_check.rc
```

This starts MSFconsole without the banner and loads the specified resource script.

### Resource Script vs. Command Execution

| Feature | `-x` | `-r` |
|---|---|---|
| Execute console commands | Yes | Yes |
| Use a separate file | No | Yes |
| Organize larger workflows | Less convenient | More convenient |
| Include embedded Ruby | Not as a standalone file | Yes |
| Reuse a predefined workflow | Limited | Yes |

### Recommended Practice

Use `-x` for short command sequences.

Use Resource Scripts for longer, reusable workflows.

---

## 8. Loading Configuration Files

MSFconsole supports configuration files through the `-c` option.

### Syntax

```bash
msfconsole -c configuration_file
```

Configuration files can provide predefined settings for console initialization.

### Why Configuration Files Matter

They help standardize:

- Console behavior.
- Environment-specific settings.
- Repeated initialization preferences.
- Laboratory configurations.

### Example

```bash
msfconsole -c custom_config.rb
```

The exact configuration format and supported settings depend on the installed Framework version.

### Configuration Security

Configuration files should be reviewed before use.

Avoid storing:

- Passwords.
- API tokens.
- Private keys.
- Database secrets.
- Other sensitive authentication material.

Use approved secret-management mechanisms where applicable.

---

## 9. Database Configuration During Startup

Metasploit can use a YAML configuration file for database connection settings.

The `-y` option specifies the configuration file.

### Syntax

```bash
msfconsole -y /path/to/database.yml
```

### Why Use This Option?

It allows the console to use a specific database configuration.

This can be useful when maintaining separate authorized laboratory environments.

### Important Considerations

- Protect the YAML file.
- Restrict filesystem permissions.
- Avoid committing secrets to Git.
- Verify database connectivity.
- Use the appropriate configuration for the environment.

### Database Verification

After startup:

```text
db_status
```

This displays the database connection status.

---

## 10. Output Management

Automation workflows often need to preserve console output.

MSFconsole provides the `-o` command-line option for writing console output to a file.

### Example

```bash
msfconsole -o console-output.txt
```

The output file can be used for reviewing console activity.

### Why Save Output?

- Assessment documentation.
- Troubleshooting.
- Laboratory records.
- Repeatable testing.
- Technical review.

### Output Considerations

Console output may contain sensitive information.

Before sharing logs:

1. Review the contents.
2. Remove secrets.
3. Redact sensitive host information when necessary.
4. Restrict file permissions.
5. Store the file in an approved location.

---

## 11. Command History Management

MSFconsole maintains command history.

History is useful for reviewing previous interactions and understanding how a workflow was performed.

### History Command

Inside MSFconsole:

```text
history
```

### Display Help

```text
history -h
```

### Custom History File

The `-H` option allows a custom history file to be specified at startup.

```bash
msfconsole -H /path/to/msfconsole_history
```

### Why Use a Custom History File?

- Separate history between laboratory environments.
- Organize testing sessions.
- Simplify workflow review.
- Maintain a dedicated command record.

### Security Considerations

Command history may contain:

- Internal addresses.
- Usernames.
- Sensitive command arguments.
- Configuration values.
- Other confidential information.

Never assume command history is safe to publish.

Avoid entering passwords or secrets directly into commands.

---

## 12. Loading Plugins at Startup

MSFconsole supports plugin loading during initialization.

### Option

```bash
msfconsole -p plugin_name
```

The `-p` option specifies a plugin to load.

### Why Load Plugins at Startup?

- Initialize additional Framework functionality.
- Standardize laboratory environments.
- Make required plugin features available immediately.

### Important Considerations

Before loading a plugin:

- Verify its source.
- Review its documentation.
- Confirm compatibility.
- Understand its behavior.
- Check whether it changes console or Framework functionality.

Only load trusted plugins.

---

## 13. Disabling Database Support

MSFconsole provides the `-n` option to disable database support.

### Command

```bash
msfconsole -n
```

### Why Might This Be Useful?

Some workflows may not require database-backed functionality.

Disabling database support can help distinguish database-related problems from other console issues.

### Limitations

Without database support, database-dependent features are unavailable.

For example, database-backed workspace and record management cannot operate normally.

### Important

Do not use this option when your workflow depends on persistent database records.

---

## 14. Standardized Startup Workflows

A standardized startup workflow helps ensure consistent laboratory initialization.

### Example Workflow

```text
Start MSFconsole
      |
      v
Load Configuration
      |
      v
Initialize Framework
      |
      v
Check Database
      |
      v
Select Workspace
      |
      v
Review Environment
      |
      v
Begin Authorized Work
```

### Example Startup Command

```bash
msfconsole -q -r lab_startup.rc
```

### Example Resource Script

`lab_startup.rc`

```text
# Metasploit laboratory startup

# Verify database connectivity
db_status

# Display available workspaces
workspace

# Display framework version
version

# Display available commands
help
```

This script provides a basic initialization and inspection workflow.

It does not perform scanning or exploitation.

---

## 15. Automation and Operating System Integration

MSFconsole can be launched from operating system scripts.

For example, a Linux shell script can start Metasploit with predefined arguments.

### Example Shell Script

`start_lab.sh`

```bash
#!/usr/bin/env bash

set -euo pipefail

RESOURCE_FILE="./lab_startup.rc"

if [[ ! -f "$RESOURCE_FILE" ]]; then
    echo "Resource file not found."
    exit 1
fi

msfconsole -q -r "$RESOURCE_FILE"
```

### What Does This Script Do?

1. Defines a Bash interpreter.
2. Enables stricter shell error handling.
3. Defines the resource script path.
4. Checks whether the resource file exists.
5. Starts MSFconsole if the file is available.

### Execute the Script

```bash
chmod +x start_lab.sh
./start_lab.sh
```

### Why Use Shell Integration?

- Automate application startup.
- Validate prerequisites.
- Organize laboratory files.
- Integrate Metasploit into local development workflows.

This example only initializes and inspects the local laboratory environment.

---

## 16. Common Problems and Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Unknown command-line option | Unsupported option | Check `msfconsole --help` |
| Resource file not found | Incorrect path | Verify the resource file |
| Configuration loading fails | Invalid configuration | Review the configuration syntax |
| Database unavailable | Connection problem | Run `db_status` |
| No output file appears | Incorrect output path or permissions | Check filesystem access |
| Plugin fails to load | Compatibility or dependency issue | Review plugin documentation |
| History file unavailable | Incorrect path or permissions | Check the specified location |
| Command execution behaves unexpectedly | Incorrect command syntax | Test commands interactively |
| Startup stops unexpectedly | Resource script or configuration error | Review console output |

### Troubleshooting Workflow

```text
MSFconsole Automation Problem
             |
             v
     Check Version and Help
             |
             v
      Verify Arguments
             |
             v
      Check File Paths
             |
             v
   Review Configuration Files
             |
             v
      Check Database
             |
             v
       Review Output
             |
             v
       Retest Safely
```

---

## 17. Practical Exercises

All exercises should be performed in an authorized local laboratory.

### Exercise 1: Explore Command-Line Options

Run:

```bash
msfconsole --help
```

Identify:

- Startup options.
- Resource Script options.
- Output options.
- Configuration options.
- Database-related options.

Document your findings.

### Exercise 2: Quiet Startup

Run:

```bash
msfconsole -q
```

Compare the startup behavior with a normal console launch.

Explain what quiet mode changes.

### Exercise 3: Execute a Single Command

Run:

```bash
msfconsole -x "version"
```

Record the output and explain how command execution differs from interactive operation.

### Exercise 4: Execute Multiple Commands

Run:

```bash
msfconsole -q -x "version; workspace"
```

Identify the order in which commands are processed.

### Exercise 5: Load a Resource Script

Create:

`lab_startup.rc`

```text
db_status
workspace
version
```

Execute:

```bash
msfconsole -q -r lab_startup.rc
```

Document the result.

### Exercise 6: Save Output

Test the output option:

```bash
msfconsole -o console-output.txt
```

Verify:

- Whether the file is created.
- Where it is created.
- What information it contains.
- Whether any sensitive information needs redaction.

### Exercise 7: Custom History

Start the console with:

```bash
msfconsole -H ./lab-history.txt
```

Run a few harmless commands and inspect the history file after exiting.

### Exercise 8: Operating System Integration

Create the Bash startup script from Section 15.

Verify that:

- Missing resource files are detected.
- Valid resource files are passed to MSFconsole.
- The console starts as expected.

---

## 18. Knowledge Check

### Question 1

What is MSFconsole?

A. The primary command-line interface of Metasploit Framework  
B. A PostgreSQL replacement  
C. A network protocol  
D. A Ruby package manager  

### Question 2

Which option suppresses the startup banner?

A. `-r`  
B. `-q`  
C. `-o`  
D. `-H`  

### Question 3

Which option executes specified console commands?

A. `-x`  
B. `-c`  
C. `-p`  
D. `-n`  

### Question 4

Which option loads a Resource Script during startup?

A. `-H`  
B. `-y`  
C. `-r`  
D. `-v`  

### Question 5

Which option specifies a configuration file?

A. `-c`  
B. `-q`  
C. `-p`  
D. `-o`  

### Question 6

Which option specifies a YAML database configuration file?

A. `-x`  
B. `-y`  
C. `-H`  
D. `-v`  

### Question 7

Which option specifies a custom command history file?

A. `-H`  
B. `-n`  
C. `-r`  
D. `-q`  

### Question 8

What does the `-n` option do?

A. Disables database support  
B. Enables a new workspace  
C. Installs a plugin  
D. Creates a resource file  

### Question 9

Why should console output be reviewed before sharing?

A. It may contain sensitive information  
B. It is always encrypted  
C. It cannot contain host information  
D. It is automatically anonymized  

### Question 10

Which option loads a plugin during startup?

A. `-p`  
B. `-o`  
C. `-H`  
D. `-v`  

---

## 19. Answer Key

| Question | Correct Answer |
|---|---|
| 1 | A |
| 2 | B |
| 3 | A |
| 4 | C |
| 5 | A |
| 6 | B |
| 7 | A |
| 8 | A |
| 9 | A |
| 10 | A |

---

## 20. Key Takeaways

- MSFconsole supports multiple automation mechanisms.
- Command-line arguments control startup behavior.
- `-q` suppresses the startup banner.
- `-x` executes console commands.
- `-r` loads a Resource Script.
- `-c` loads a configuration file.
- `-o` specifies an output file.
- `-H` specifies a command history file.
- `-p` loads a plugin.
- `-y` specifies a YAML database configuration.
- `-n` disables database support.
- Operating system scripts can integrate with MSFconsole.
- Automation should be reviewed and tested before important use.

---

## 21. References

- [Metasploit Framework — MSFconsole CLI Documentation](https://github.com/rapid7/metasploit-framework/blob/master/documentation/cli/msfconsole.md)
- [Metasploit Framework — Console Options Implementation](https://github.com/rapid7/metasploit-framework/blob/master/lib/metasploit/framework/parsed_options/console.rb)
- [Rapid7 — Resource Scripts](https://help.metasploit.com/Content/general/resource-scripts.html)
- [Rapid7 — Metasploit Framework](https://help.metasploit.com/Content/framework/about-msf.html)
- [Metasploit Framework — GitHub Repository](https://github.com/rapid7/metasploit-framework)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
