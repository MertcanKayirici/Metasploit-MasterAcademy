
# Lab 48 — Metasploit Resource Scripts

## 1. Lab Overview

Resource Scripts are one of the simplest ways to automate repetitive tasks in Metasploit Framework.

A Resource Script is a text file containing a sequence of commands that Msfconsole processes automatically.

Resource Scripts use the `.rc` file extension.

They allow security professionals to create repeatable workflows, reduce manual configuration, and standardize assessment procedures.

In this laboratory, you will learn how to:

- Understand Resource Script architecture.
- Locate existing Resource Scripts.
- Create custom `.rc` files.
- Execute scripts through Msfconsole.
- Use parameters in Resource Scripts.
- Understand the `makerc` command.
- Organize reusable automation workflows.
- Review script behavior before execution.
- Create a safe assessment preparation script.

**Lab Type:** Practical  
**Difficulty:** Intermediate  
**Primary Tool:** Metasploit Framework  
**File Format:** `.rc`

> **Safety requirement:** All exercises use harmless console commands, module metadata inspection, and local assessment preparation. Do not automate exploitation, payload delivery, credential collection, or unauthorized activity.

## 2. What Are Resource Scripts?

Resource Scripts automate sequences of Msfconsole commands.

Without automation, an operator may need to enter the same commands every time an assessment begins.

For example:

```text
workspace
db_status
version
help
```

A Resource Script can store these commands in a file and execute them sequentially.

### 2.1 Basic Architecture

```text
Resource Script (.rc)
        |
        v
    Msfconsole
        |
        v
Commands Processed
Sequentially
        |
        v
Assessment Output
```

### 2.2 Main Characteristics

| Characteristic | Description |
|---|---|
| File Extension | `.rc` |
| Execution | Sequential |
| Main Interface | Msfconsole |
| Purpose | Repetitive task automation |
| Content | Msfconsole commands |
| Advanced Capability | Embedded Ruby |
| Reusability | High |

Resource Scripts can also contain embedded Ruby code. This provides access to more advanced framework capabilities, but it also introduces additional security and maintenance considerations.

This laboratory focuses on straightforward console commands.

## 3. Understanding Resource Script Files

A Resource Script is a plain-text file.

Example:

**`basic_check.rc`**

```text
version
db_status
workspace
```

Each line represents a command that Msfconsole processes.

### 3.1 File Creation

Create a directory for your scripts:

```bash
mkdir -p ~/metasploit-academy/resource-scripts
```

Navigate into it:

```bash
cd ~/metasploit-academy/resource-scripts
```

Create a file:

```bash
nano basic_check.rc
```

Add:

```text
version
db_status
workspace
```

Save the file.

### 3.2 Verify the File

```bash
cat basic_check.rc
```

Check its location:

```bash
pwd
```

### 3.3 Important File Rules

- Use the `.rc` extension.
- Put one command on each line.
- Avoid unnecessary commands.
- Review the complete file before execution.
- Keep scripts organized.
- Never store passwords or secrets in scripts.
- Do not execute scripts from untrusted sources.

## 4. Running Resource Scripts

There are two common ways to execute Resource Scripts with Metasploit Framework.

### 4.1 Method One — Inside Msfconsole

Start Metasploit:

```bash
msfconsole
```

Execute the script:

```text
resource ~/metasploit-academy/resource-scripts/basic_check.rc
```

Metasploit processes the commands in the file.

### 4.2 Method Two — During Startup

Resource Scripts can also be loaded when Msfconsole starts.

From the Linux terminal:

```bash
msfconsole -r ~/metasploit-academy/resource-scripts/basic_check.rc
```

This loads the specified Resource Script during startup.

### 4.3 Execution Comparison

| Method | Command | Use Case |
|---|---|---|
| Existing Console | `resource file.rc` | Load a script in an active session |
| Startup | `msfconsole -r file.rc` | Load a script when launching Msfconsole |

### 4.4 Execution Verification

After execution, verify:

- Whether the file was found.
- Whether commands were processed.
- Whether any command produced an error.
- Whether the resulting output matches expectations.

Do not assume that every command succeeded simply because the script started.

## 5. Understanding the Resource Command

The `resource` command loads a Resource Script.

General syntax:

```text
resource <path_to_script>
```

Example:

```text
resource ~/metasploit-academy/resource-scripts/basic_check.rc
```

### 5.1 Command Help

Inside Msfconsole:

```text
help resource
```

Review the available syntax supported by your installed version.

### 5.2 Script Location

Resource Scripts can be stored in different directories.

A common Framework location is:

```text
metasploit-framework/scripts/resource/
```

Custom scripts can also be stored in a personal directory.

Using an explicit path makes it easier to identify which file is being executed.

## 6. Creating a Custom Assessment Script

Now create a more structured Resource Script.

The goal is to prepare an Msfconsole session and inspect basic framework information.

### 6.1 Create the Script

```bash
nano assessment_setup.rc
```

Add:

```text
version
db_status
workspace
help
```

Save the file.

### 6.2 Understand Each Command

| Command | Purpose |
|---|---|
| `version` | Displays the Metasploit version |
| `db_status` | Displays database connectivity |
| `workspace` | Displays available workspaces |
| `help` | Displays available console commands |

This script performs preparation and information review only.

### 6.3 Execute the Script

Start Msfconsole:

```bash
msfconsole
```

Run:

```text
resource ~/metasploit-academy/resource-scripts/assessment_setup.rc
```

### 6.4 Expected Result

The console should process each command in sequence.

Your output will depend on the installed version and database configuration.

For example:

- Metasploit version information.
- Database connection status.
- Workspace information.
- Available command categories.

## 7. The makerc Command

Metasploit provides a command named `makerc`.

It can save commands entered during a console session into a Resource Script.

### 7.1 Basic Syntax

```text
makerc <output_file>
```

Example:

```text
makerc ~/metasploit-academy/resource-scripts/session_history.rc
```

### 7.2 Why Is It Useful?

It can help you:

- Preserve a sequence of console commands.
- Build reusable scripts.
- Reproduce preparation workflows.
- Document command sequences.
- Reduce repetitive manual input.

### 7.3 Important Security Consideration

A recorded command sequence may contain sensitive information or actions that should not be repeated.

Before reusing a generated file:

1. Open the file in a text editor.
2. Review every command.
3. Remove secrets and unnecessary information.
4. Identify commands that change system state.
5. Confirm that the remaining commands are appropriate.
6. Test the script in a controlled environment.

Never assume a generated Resource Script is safe to reuse without inspection.

## 8. Resource Script Parameters

Resource Scripts can accept parameters.

This allows a script to use different input values without changing the file itself.

### 8.1 Conceptual Example

A script may be designed to display a supplied assessment label.

Example structure:

```text
echo Assessment: $1
```

The exact parameter syntax and expansion behavior should be verified against the installed Metasploit version before relying on it in an operational workflow.

### 8.2 Why Use Parameters?

Parameters can make scripts:

- More reusable.
- Easier to maintain.
- Less dependent on hardcoded values.
- Adaptable to different assessment records.

### 8.3 Parameter Safety

Never pass:

- Passwords.
- Private keys.
- API secrets.
- Authentication tokens.
- Other confidential information.

Prefer non-sensitive labels and documentation identifiers.

## 9. Understanding Embedded Ruby

Resource Scripts can include Ruby code.

This makes them more powerful than ordinary command lists.

For example, Rapid7 documents the use of embedded Ruby for interacting with framework APIs and database objects.

A conceptual structure looks like this:

```text
<ruby>
# Ruby code goes here
</ruby>
```

### 9.1 Why Embedded Ruby Matters

Embedded Ruby can support:

- Framework API interaction.
- Database queries.
- Data processing.
- Conditional logic.
- Iteration.
- Custom automation behavior.

### 9.2 Security Considerations

Ruby code inside a Resource Script is executable code.

A script may therefore do much more than display information.

Before running a script containing Ruby:

- Inspect every Ruby block.
- Understand the APIs being called.
- Identify database modifications.
- Identify network operations.
- Review file-system operations.
- Check for external command execution.
- Confirm the script's authorization and purpose.

### 9.3 Academy Scope

This laboratory does not require custom Ruby automation.

Ruby-based workflows will be discussed at a conceptual level here and can be explored separately in controlled development exercises.

## 10. Organizing Resource Scripts

A professional project should separate scripts according to their purpose.

Recommended structure:

```text
metasploit-academy/
│
├── resource-scripts/
│   │
│   ├── fundamentals/
│   │   ├── basic_check.rc
│   │   └── assessment_setup.rc
│   │
│   ├── information-gathering/
│   │   └── environment_review.rc
│   │
│   ├── reporting/
│   │   └── report_preparation.rc
│   │
│   └── README.md
│
└── documentation/
    └── resource-script-guidelines.md
```

### 10.1 Naming Conventions

Use descriptive file names.

| Recommended | Avoid |
|---|---|
| `basic_check.rc` | `script1.rc` |
| `assessment_setup.rc` | `test.rc` |
| `environment_review.rc` | `newfile.rc` |
| `report_preparation.rc` | `final2.rc` |

### 10.2 Script Documentation

Every script should document:

- Purpose.
- Required environment.
- Commands used.
- Expected output.
- Potential side effects.
- Execution instructions.
- Maintenance notes.

## 11. Script Review and Troubleshooting

A Resource Script can fail for several reasons.

### 11.1 Common Problems

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| File not found | Incorrect path | Verify the full path |
| Permission denied | File permissions | Review file permissions |
| Invalid command | Unsupported command | Check Msfconsole help |
| Unexpected output | Environment differences | Verify system configuration |
| Database error | Database unavailable | Review `db_status` |
| Script stops unexpectedly | Command error | Inspect the output and script |

### 11.2 Review File Contents

```bash
cat assessment_setup.rc
```

### 11.3 Review File Permissions

```bash
ls -l assessment_setup.rc
```

Resource Scripts are loaded by Metasploit and do not normally need to be executable as standalone Linux programs.

### 11.4 Validate Before Execution

Use this review checklist:

- [ ] File path is correct.
- [ ] File contents are readable.
- [ ] Commands are recognized.
- [ ] No secrets are present.
- [ ] No unintended state-changing actions exist.
- [ ] Embedded code has been reviewed.
- [ ] The script matches the intended environment.

## 12. Practical Exercise

### Exercise — Build a Safe Assessment Preparation Script

**Objective:** Create and execute a Resource Script that prepares an Msfconsole session for a future assessment.

### Task 1 — Create the Directory

```bash
mkdir -p ~/metasploit-academy/resource-scripts
```

### Task 2 — Create the Script

```bash
nano ~/metasploit-academy/resource-scripts/final_setup.rc
```

Add:

```text
version
db_status
workspace
help
```

### Task 3 — Inspect the Script

```bash
cat ~/metasploit-academy/resource-scripts/final_setup.rc
```

### Task 4 — Start Msfconsole

```bash
msfconsole
```

### Task 5 — Execute the Script

```text
resource ~/metasploit-academy/resource-scripts/final_setup.rc
```

### Task 6 — Record the Results

Document:

- Metasploit version.
- Database status.
- Available workspace information.
- Whether the commands completed.
- Any errors.
- Any environment limitations.

### Task 7 — Create Documentation

Create:

`resource-scripts/README.md`

Use this template:

```markdown
# Metasploit Resource Scripts

## Purpose

Describe the purpose of this script collection.

## Scripts

| Script | Purpose |
|---|---|
| final_setup.rc | Assessment preparation |

## Execution

Describe how to load a Resource Script.

## Safety

Explain how scripts are reviewed before execution.

## Maintenance

Document how scripts are updated and tested.
```

## 13. Knowledge Check

Answer these questions after completing the exercise.

**Question 1:** What is a Metasploit Resource Script?

**Question 2:** Which file extension is used for Resource Scripts?

**Question 3:** What is the purpose of the `resource` command?

**Question 4:** What is the difference between `resource` and `msfconsole -r`?

**Question 5:** What does the `makerc` command do?

**Question 6:** Why should generated Resource Scripts be reviewed before reuse?

**Question 7:** What additional capabilities does embedded Ruby provide?

**Question 8:** Why should sensitive information not be stored in `.rc` files?

**Question 9:** Why is script organization important in a large assessment project?

**Question 10:** What should be checked before executing an untrusted Resource Script?

## 14. Completion Checklist

- [ ] Understand Resource Script architecture.
- [ ] Understand the `.rc` file format.
- [ ] Create a basic Resource Script.
- [ ] Execute a script inside Msfconsole.
- [ ] Understand startup execution with `-r`.
- [ ] Understand `makerc`.
- [ ] Understand parameter concepts.
- [ ] Understand embedded Ruby at a conceptual level.
- [ ] Organize scripts into directories.
- [ ] Review scripts for unsafe commands.
- [ ] Complete the practical exercise.
- [ ] Answer the knowledge check.

## 15. References

- [Rapid7 — Resource Scripts](https://help.rapid7.com/metasploit/Content/general/resource-scripts.html)
- [Rapid7 — Metasploit Documentation](https://docs.metasploit.com/)
- [Rapid7 — Metasploit Framework Repository](https://github.com/rapid7/metasploit-framework)
- [Metasploit Framework — Scripts Directory](https://github.com/rapid7/metasploit-framework/tree/master/scripts)
- [Metasploit Framework — Msfconsole Documentation](https://github.com/rapid7/metasploit-framework/blob/master/documentation/cli/msfconsole.md)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
