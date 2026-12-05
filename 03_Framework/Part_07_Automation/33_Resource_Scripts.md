
# 33. Resource Scripts

## 1. Introduction

Resource Scripts are one of the simplest and most useful automation mechanisms in Metasploit Framework.

They allow users to save multiple `msfconsole` commands in a file and execute them sequentially.

Instead of manually entering the same commands every time, an analyst can create a reusable resource script.

Resource Scripts are commonly stored with the `.rc` extension.

### Learning Objectives

By the end of this lesson, you should understand:

- What Resource Scripts are.
- How resource scripts work.
- The `.rc` file structure.
- How to create resource scripts.
- How to execute resource scripts.
- How to use command-line arguments.
- How `makerc` works.
- How Ruby can be embedded in resource scripts.
- How to troubleshoot automation problems.
- How to create safe and reusable automation workflows.

---

## 2. What Are Resource Scripts?

A Resource Script is a text file containing commands that Metasploit executes sequentially.

Conceptually, it works like a batch script, but its commands are interpreted by Metasploit.

### Example

Imagine that you regularly perform these operations:

1. Start Metasploit.
2. Check database connectivity.
3. Select a workspace.
4. Review recorded hosts.
5. Review recorded services.

Instead of entering these commands manually, you can save them in a resource script.

### Example File

`lab_inventory.rc`

```text
db_status
workspace Training_Lab
hosts
services
```

When executed, Metasploit processes the commands in order.

### Basic Execution Model

```text
Resource Script
      |
      v
Read Commands
      |
      v
Execute Command 1
      |
      v
Execute Command 2
      |
      v
Execute Command 3
      |
      v
Complete Processing
```

---

## 3. Why Resource Scripts Matter

Resource Scripts provide several advantages.

### 3.1 Reusability

Frequently used command sequences can be saved and reused.

### 3.2 Consistency

The same sequence can be executed repeatedly, reducing manual differences.

### 3.3 Efficiency

Repeated console operations can be automated.

### 3.4 Documentation

A resource script can document the exact sequence of commands used in a workflow.

### 3.5 Reproducibility

A well-maintained script makes it easier to reproduce authorized laboratory procedures.

### 3.6 Integration

Resource Scripts can combine Metasploit console commands with embedded Ruby functionality.

---

## 4. Resource Script File Structure

Resource Scripts are plain-text files.

They typically use the `.rc` extension.

### Example Directory

```text
Metasploit-Lab/
    |
    +-- scripts/
    |     |
    |     +-- database_check.rc
    |     +-- lab_inventory.rc
    |     +-- workspace_setup.rc
    |
    +-- documentation/
          |
          +-- automation_notes.md
```

### Example Resource Script

`database_check.rc`

```text
db_status
workspace
```

### Important Characteristics

- Commands are written as text.
- Commands are processed sequentially.
- Files commonly use the `.rc` extension.
- Resource Scripts can contain Ruby code.
- Scripts can be executed from an existing console or during startup.

---

## 5. Creating Your First Resource Script

Let's create a basic script for inspecting an authorized laboratory environment.

### Step 1: Create a File

Create:

```text
lab_inventory.rc
```

### Step 2: Add Commands

```text
db_status
workspace
hosts
services
```

### Step 3: Save the File

Save it in a directory that is accessible to Metasploit.

### Step 4: Run the Script

Start `msfconsole` and execute:

```text
resource /path/to/lab_inventory.rc
```

Metasploit processes the commands in sequence.

### Expected Workflow

```text
Start msfconsole
      |
      v
Run resource command
      |
      v
Load lab_inventory.rc
      |
      v
Check Database
      |
      v
Display Workspaces
      |
      v
Display Hosts
      |
      v
Display Services
```

The actual output depends on the database contents.

---

## 6. Executing Resource Scripts

There are two common ways to execute Resource Scripts in Metasploit Framework.

### 6.1 Execute from an Existing Console

Use:

```text
resource /path/to/script.rc
```

This loads the specified script into the currently running console.

Example:

```text
resource ~/metasploit-lab/lab_inventory.rc
```

### 6.2 Execute During Startup

Resource Scripts can also be executed when Metasploit starts.

```bash
msfconsole -r /path/to/script.rc
```

This starts `msfconsole` and loads the specified resource file.

### Comparison

| Method | Description |
|---|---|
| `resource script.rc` | Executes a script in an existing console |
| `msfconsole -r script.rc` | Loads a script during startup |

### When Should You Use Each Method?

Use the existing-console method when:

- Metasploit is already running.
- You want to execute a specific workflow.
- You need to inspect results interactively.

Use the startup method when:

- You want a predefined initialization sequence.
- You are building a repeatable laboratory environment.
- You want to automate initial console configuration.

---

## 7. Using makerc

Metasploit provides a command called `makerc`.

It records commands entered into the console and saves them into a resource script.

### Basic Syntax

```text
makerc /path/to/output.rc
```

### Example

Suppose you execute:

```text
workspace Training_Lab
db_status
hosts
services
```

You can save the recorded command sequence with:

```text
makerc ~/metasploit-lab/session.rc
```

The resulting file contains the recorded commands.

### Why Is makerc Useful?

- Converts interactive workflows into reusable scripts.
- Reduces manual file creation.
- Helps document laboratory procedures.
- Provides a starting point for custom automation.

### Important Considerations

Before reusing a generated script:

1. Review its contents.
2. Remove unnecessary commands.
3. Verify workspace names.
4. Remove sensitive information.
5. Confirm that all commands are appropriate for the intended environment.

Do not assume that every recorded command is safe to replay.

---

## 8. Passing Arguments to Resource Scripts

Resource Scripts can receive positional arguments.

These arguments can be referenced inside the script using Ruby's argument handling.

### Conceptual Example

Suppose a resource script receives a workspace name.

The script can use a parameter to select the intended workspace.

A simplified example:

```ruby
<ruby>
workspace_name = ARGV[0]

if workspace_name.nil? || workspace_name.empty?
  print_error("Workspace name is required")
else
  run_single("workspace #{workspace_name}")
end
</ruby>
```

Run it with:

```text
resource workspace_check.rc Training_Lab
```

### Important

Resource Script argument handling is implemented through the resource script processing environment.

Argument availability and parsing behavior should be verified against the installed Framework version.

Never insert untrusted input directly into dynamically executed commands.

For production-quality scripts, validate input before using it.

---

## 9. Embedded Ruby

Resource Scripts can contain Ruby code.

This provides capabilities beyond simple command sequences.

Metasploit processes resource scripts as ERB templates, allowing Ruby code to be embedded.

### Basic Structure

```ruby
<ruby>
# Ruby code
</ruby>
```

### Example: Displaying a Message

```ruby
<ruby>
print_status("Starting laboratory workflow")
</ruby>
```

### Example: Checking an Argument

```ruby
<ruby>
if ARGV[0].nil?
  print_error("Missing required argument")
else
  print_status("Argument received")
end
</ruby>
```

### Why Embed Ruby?

Ruby can help with:

- Conditional logic.
- Data processing.
- Argument validation.
- Iteration.
- Accessing Framework APIs.
- Database interaction.
- Generating structured output.

### Important Distinction

A regular resource script primarily executes console commands.

Embedded Ruby allows more advanced automation through the Metasploit Framework environment.

This makes resource scripts considerably more flexible.

---

## 10. Command Execution Order

Resource Scripts execute commands sequentially.

Consider:

```text
db_status
workspace Training_Lab
hosts
services
```

The intended sequence is:

1. Check database connectivity.
2. Select the workspace.
3. Display hosts.
4. Display services.

### Why Order Matters

Some commands depend on earlier configuration.

For example:

- Selecting a workspace before reviewing its records.
- Setting configuration before using a module.
- Checking database connectivity before database-dependent operations.

### Recommended Structure

Organize resource scripts into logical sections.

```text
# Database verification
db_status

# Workspace selection
workspace Training_Lab

# Assessment data review
hosts
services

# Completion message
<ruby>
print_good("Inventory review completed")
</ruby>
```

This structure improves readability and maintenance.

---

## 11. Comments and Documentation

Comments help explain the purpose of a resource script.

Use clear descriptions before important command groups.

### Example

```text
# ----------------------------------------
# Training Laboratory Inventory
# ----------------------------------------

# Check database connectivity
db_status

# Select the laboratory workspace
workspace Training_Lab

# Review stored assets
hosts

# Review recorded services
services
```

### Documentation Best Practices

- Explain the script's purpose.
- Identify prerequisites.
- Document required arguments.
- Describe expected results.
- Mention potential side effects.
- Include a version or maintenance date when useful.

---

## 12. Built-in Resource Scripts

Metasploit Framework includes community-contributed resource scripts.

They are commonly located in:

```text
metasploit-framework/scripts/resource/
```

The exact installation path depends on the operating system and installation method.

### Discovering Available Scripts

You can inspect the resource scripts directory to identify available examples.

On a Linux installation, a typical location may be:

```bash
ls /usr/share/metasploit-framework/scripts/resource/
```

The location can differ between package-managed and source installations.

### Before Running a Built-in Script

Read its contents and documentation first.

Check:

- Its purpose.
- Required parameters.
- Dependencies.
- Modules it loads.
- Whether it changes configuration.
- Whether it performs network activity.
- Whether it creates files or other artifacts.

A built-in script is not automatically appropriate for every environment.

---

## 13. Resource Script Parameters and Validation

Scripts that accept arguments should validate them.

Poor validation can cause unexpected behavior.

### Example Validation Checklist

| Validation | Purpose |
|---|---|
| Argument exists | Prevent missing input |
| Argument format | Ensure expected syntax |
| Allowed values | Reject unsupported options |
| Environment | Confirm correct laboratory context |
| Permissions | Ensure authorized execution |

### Example: Simple Workspace Validation

```ruby
<ruby>
allowed_workspaces = [
  "Training_Lab",
  "WebApp_Lab"
]

requested_workspace = ARGV[0]

if allowed_workspaces.include?(requested_workspace)
  print_status("Workspace selection accepted")
else
  print_error("Workspace is missing or not allowed")
end
</ruby>
```

This example validates a value without executing it.

### Why Use Allow Lists?

Allow lists reduce the risk of unexpected input being interpreted as commands.

Avoid using arbitrary external input to construct executable console commands.

---

## 14. Resource Scripts and Automation Boundaries

Resource Scripts are powerful, but automation should remain controlled.

A script may execute several commands without requiring manual confirmation between each operation.

Therefore, review its behavior before execution.

### Safe Automation Principles

1. Use a dedicated laboratory.
2. Review every command.
3. Validate parameters.
4. Avoid unnecessary privileges.
5. Keep scripts focused.
6. Log relevant results.
7. Avoid hardcoded secrets.
8. Use clear naming conventions.
9. Test changes before using them in important environments.
10. Preserve an auditable history.

### Risky Automation Patterns

Avoid:

- Automatically executing unreviewed modules.
- Using arbitrary target ranges.
- Embedding passwords in scripts.
- Running destructive commands without safeguards.
- Executing scripts obtained from untrusted sources.
- Allowing untrusted input to become executable commands.

---

## 15. Common Problems and Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Resource file not found | Incorrect path | Verify the file location |
| Permission denied | Insufficient file permissions | Check file access permissions |
| Command fails | Unsupported command or incorrect syntax | Review command help |
| Wrong workspace selected | Incorrect script configuration | Verify workspace name |
| Database command fails | Database disconnected | Check `db_status` |
| Script stops unexpectedly | Ruby or command error | Review console output |
| Argument missing | Incorrect invocation | Check required parameters |
| Unexpected behavior | Unreviewed script content | Inspect the entire file |

### Troubleshooting Workflow

```text
Resource Script Problem
          |
          v
    Verify File Path
          |
          v
    Inspect Script
          |
          v
  Check Prerequisites
          |
          v
 Validate Arguments
          |
          v
 Review Console Output
          |
          v
  Correct and Retest
```

---

## 16. Practical Exercises

All exercises should be performed in an authorized local Metasploit laboratory.

### Exercise 1: Create a Basic Resource Script

Create:

```text
database_check.rc
```

Contents:

```text
db_status
workspace
```

Run:

```text
resource database_check.rc
```

Record the output.

### Exercise 2: Create an Inventory Script

Create:

```text
inventory_review.rc
```

Contents:

```text
db_status
workspace Training_Lab
hosts
services
```

Execute it and explain the order of operations.

### Exercise 3: Execute During Startup

Use:

```bash
msfconsole -r database_check.rc
```

Compare the result with running the same file from an existing console.

### Exercise 4: Use makerc

1. Start Metasploit.
2. Execute a small set of harmless inspection commands.
3. Use `makerc` to save them.
4. Open the generated file.
5. Review its contents.
6. Explain why reviewing recorded commands is important.

### Exercise 5: Add Comments

Modify your inventory script to include:

- A title.
- A purpose description.
- Prerequisites.
- Command explanations.
- Expected results.

### Exercise 6: Validate Arguments

Study the Ruby validation examples.

Explain:

- Why missing arguments should be rejected.
- Why allow lists are useful.
- Why untrusted input should not be inserted directly into commands.

### Exercise 7: Script Review

Choose an existing resource script from the Framework installation.

Do not execute it.

Document:

- Its purpose.
- Commands used.
- Required arguments.
- Potential side effects.
- Whether it is appropriate for your laboratory.

---

## 17. Knowledge Check

### Question 1

What is a Resource Script?

A. A PostgreSQL database  
B. A file containing sequential Metasploit commands  
C. A network protocol  
D. A payload format  

### Question 2

Which file extension is commonly used for Resource Scripts?

A. `.py`  
B. `.exe`  
C. `.rc`  
D. `.sql`  

### Question 3

Which command executes a Resource Script inside an existing console?

A. `resource script.rc`  
B. `workspace script.rc`  
C. `hosts script.rc`  
D. `db_status script.rc`  

### Question 4

Which command saves previously entered console commands to a resource file?

A. `savecmd`  
B. `makerc`  
C. `export`  
D. `record`  

### Question 5

Which option loads a Resource Script during startup?

A. `msfconsole -r`  
B. `msfconsole -h`  
C. `msfconsole -v`  
D. `msfconsole -q`  

### Question 6

Can Resource Scripts contain embedded Ruby?

A. Yes  
B. No  

### Question 7

Why is command order important?

A. Commands may depend on earlier configuration  
B. It changes the operating system  
C. It disables the database  
D. It automatically creates payloads  

### Question 8

Why should resource scripts be reviewed before execution?

A. They may contain unexpected or potentially harmful operations  
B. They cannot contain commands  
C. They always require internet access  
D. They only display help information  

### Question 9

What is an allow list used for?

A. Restricting accepted input to predefined values  
B. Disabling database connections  
C. Creating network interfaces  
D. Installing modules  

### Question 10

What does `makerc` provide?

A. A way to save console command history as a resource script  
B. A way to delete every workspace  
C. A way to configure PostgreSQL  
D. A way to install Ruby  

---

## 18. Answer Key

| Question | Correct Answer |
|---|---|
| 1 | B |
| 2 | C |
| 3 | A |
| 4 | B |
| 5 | A |
| 6 | A |
| 7 | A |
| 8 | A |
| 9 | A |
| 10 | A |

---

## 19. Key Takeaways

- Resource Scripts automate repetitive Metasploit console operations.
- They commonly use the `.rc` file extension.
- Commands are processed sequentially.
- `resource` executes scripts inside an existing console.
- `msfconsole -r` loads scripts during startup.
- `makerc` records console commands into a resource file.
- Embedded Ruby enables more advanced automation.
- Arguments should be validated.
- Scripts should be reviewed before execution.
- Automation should remain limited to authorized environments.

---

## 20. References

- [Rapid7 — Resource Scripts](https://help.rapid7.com/metasploit/Content/general/resource-scripts.html)
- [Rapid7 — Managing Metasploit](https://docs.rapid7.com/metasploit/managing-metasploit/)
- [Metasploit Framework — Console Options](https://github.com/rapid7/metasploit-framework/blob/master/lib/metasploit/framework/parsed_options/console.rb)
- [Metasploit Framework — Resource Scripts Directory](https://github.com/rapid7/metasploit-framework/tree/master/scripts/resource)
- [Rapid7 — Metasploit Framework](https://github.com/rapid7/metasploit-framework)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
