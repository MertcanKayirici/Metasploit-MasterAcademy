
# Lab 49 — Msfconsole Automation

## 1. Lab Overview

Msfconsole provides several capabilities for automating repetitive tasks and standardizing Metasploit workflows.

Automation helps security professionals reduce manual effort, improve consistency, and make assessment procedures easier to reproduce.

In this laboratory, you will explore Msfconsole automation beyond basic Resource Script creation.

You will learn how to:

- Understand Msfconsole automation concepts.
- Execute multiple console commands.
- Use command-line startup options.
- Automate environment preparation.
- Organize repeatable assessment workflows.
- Review command output.
- Understand automation limitations.
- Apply safe automation practices.
- Build a reusable assessment preparation workflow.

**Lab Type:** Practical  
**Difficulty:** Intermediate  
**Primary Tool:** Metasploit Framework  
**Automation Interface:** Msfconsole

> **Safety requirement:** All practical examples are restricted to local environment checks, framework information, database status, workspace inspection, and module metadata review. Do not automate exploitation, payload delivery, credential collection, or unauthorized scanning.

## 2. What Is Msfconsole Automation?

Msfconsole automation means using scripts, command-line options, and predefined command sequences to reduce repetitive manual interaction.

Common automation approaches include:

| Method | Purpose |
|---|---|
| Resource Scripts | Execute predefined console commands |
| Command-Line Options | Control Msfconsole startup |
| Multiple Commands | Execute several console commands in one invocation |
| Embedded Ruby | Extend automation through framework APIs |
| Database Integration | Organize and retrieve assessment information |

Resource Scripts were introduced in Lab 48.

This laboratory focuses on how these mechanisms fit into a repeatable automation workflow.

## 3. Understanding Msfconsole Command-Line Options

Msfconsole supports command-line options that influence how the console starts.

To view available options:

```bash
msfconsole --help
```

### 3.1 Important Options

| Option | Purpose |
|---|---|
| `-h` | Display help |
| `-v` | Display version information |
| `-q` | Start without the standard banner |
| `-r` | Load a Resource Script |
| `-x` | Execute specified console commands |
| `-o` | Specify an output file |
| `-H` | Specify a history file |

The exact available options may differ between Framework releases.

Always verify the options supported by your installed version.

### 3.2 Version Verification

```bash
msfconsole --version
```

### 3.3 Help Verification

```bash
msfconsole --help
```

### 3.4 Why Command-Line Options Matter

They allow automation workflows to control:

- Startup behavior.
- Script loading.
- Console output.
- Command execution.
- Command history.

## 4. Executing Multiple Console Commands

The `-x` option allows commands to be passed when starting Msfconsole.

### 4.1 Basic Syntax

```bash
msfconsole -x "<COMMAND>"
```

### 4.2 Multiple Commands

Multiple console commands can be separated with semicolons.

Example:

```bash
msfconsole -x "version; db_status; workspace"
```

This example displays:

1. Metasploit version.
2. Database connection status.
3. Available workspaces.

No target interaction is required.

### 4.3 Quiet Startup

You can combine quiet startup with command execution:

```bash
msfconsole -q -x "version; db_status"
```

The `-q` option suppresses the standard startup banner.

### 4.4 When to Use This Approach

Multiple-command execution is useful when:

- Only a few commands are required.
- A short verification sequence is needed.
- A complete Resource Script would be unnecessary.
- A simple startup workflow must be repeated.

For larger workflows, Resource Scripts are generally easier to maintain.

## 5. Capturing Automation Output

Automation is more useful when its output can be reviewed later.

The `-o` option can specify an output file.

### 5.1 Example

```bash
msfconsole -q -o msfconsole-output.txt -x "version; db_status"
```

Review the output file:

```bash
cat msfconsole-output.txt
```

### 5.2 Output Organization

For a practical assessment, organize output files by purpose.

```text
assessment/
│
├── documentation/
│
├── output/
│   ├── framework-version.txt
│   ├── database-status.txt
│   └── workspace-review.txt
│
└── scripts/
    └── environment-check.rc
```

### 5.3 Output Review

Always check:

- Whether the output file exists.
- Whether it contains the expected information.
- Whether an error occurred.
- Whether sensitive information was recorded.
- Whether the output corresponds to the correct assessment.

Do not treat the existence of an output file as proof that every command succeeded.

## 6. Combining Command-Line Options and Resource Scripts

Resource Scripts and command-line options can be combined.

This makes it possible to start Msfconsole and load a predefined workflow automatically.

### 6.1 Create a Resource Script

Create a directory:

```bash
mkdir -p ~/metasploit-academy/automation
```

Create a file:

```bash
nano ~/metasploit-academy/automation/environment_check.rc
```

Add:

```text
version
db_status
workspace
```

### 6.2 Execute the Script at Startup

```bash
msfconsole -q -r ~/metasploit-academy/automation/environment_check.rc
```

### 6.3 What Happens?

1. Msfconsole starts.
2. Quiet startup suppresses the banner.
3. The Resource Script is loaded.
4. Commands are processed sequentially.
5. Output is displayed for review.

### 6.4 Workflow Diagram

```text
Linux Terminal
      |
      v
msfconsole -q -r
      |
      v
Load Resource Script
      |
      v
Process Commands
      |
      v
Display Results
      |
      v
Manual Verification
```

## 7. Creating a Repeatable Environment Check

A repeatable environment check helps ensure that an assessment begins with a consistent preparation process.

### 7.1 Required Checks

The workflow should review:

- Metasploit version.
- Database connectivity.
- Available workspaces.
- Framework command availability.
- Current assessment documentation.

### 7.2 Create the Script

```bash
nano ~/metasploit-academy/automation/assessment_precheck.rc
```

Add:

```text
version
db_status
workspace
help
```

### 7.3 Run the Script

```bash
msfconsole -q -r ~/metasploit-academy/automation/assessment_precheck.rc
```

### 7.4 Expected Output

The output should contain information about:

| Check | Expected Information |
|---|---|
| Version | Installed Metasploit release |
| Database | Connection status |
| Workspace | Available workspace names |
| Help | Available console commands |

The actual output depends on the installed environment.

### 7.5 Document the Results

Create:

`assessment_precheck.md`

Use this template:

```markdown
# Assessment Precheck

## Environment

- Operating System:
- Metasploit Version:
- Assessment Date:

## Verification Results

| Check | Result |
|---|---|
| Metasploit Version | |
| Database Status | |
| Workspace Availability | |
| Console Commands | |

## Issues

Document any errors or unexpected results.

## Conclusion

Describe whether the environment is ready.
```

## 8. Understanding Command History Automation

Msfconsole maintains command history.

Command history can help operators review previously entered commands and understand how a workflow was performed.

### 8.1 Reviewing Command History

Inside Msfconsole:

```text
history
```

### 8.2 Saving a Command Sequence

The `makerc` command can save console commands to a Resource Script.

Example:

```text
makerc ~/metasploit-academy/automation/recorded_workflow.rc
```

### 8.3 Reviewing the Generated File

From the Linux terminal:

```bash
cat ~/metasploit-academy/automation/recorded_workflow.rc
```

### 8.4 Important Considerations

Command history may contain:

- Target information.
- Internal addresses.
- Authentication-related values.
- Sensitive configuration.
- Commands that change system state.

Before reusing or sharing a recorded workflow, inspect its contents and remove sensitive information.

## 9. Database-Aware Automation

Metasploit can integrate with a database to organize assessment information.

Database integration can support structured workflows involving:

- Workspaces.
- Hosts.
- Services.
- Vulnerability records.
- Imported assessment data.

### 9.1 Check Database Connectivity

Inside Msfconsole:

```text
db_status
```

### 9.2 Review Workspaces

```text
workspace
```

### 9.3 Review Host Records

```text
hosts
```

### 9.4 Review Service Records

```text
services
```

These commands help review existing database information.

They do not automatically prove that the records are complete or current.

### 9.5 Database Review Workflow

```text
db_status
workspace
hosts
services
```

### 9.6 Important Distinction

Database-aware automation is different from network discovery.

A database query displays information already available in the selected workspace.

It does not necessarily perform a new scan or verify that an asset is currently online.

## 10. Automation Design Principles

A reliable automation workflow should be designed before it is executed.

### 10.1 Keep Workflows Small

Start with a limited number of commands.

Large scripts are more difficult to review and troubleshoot.

### 10.2 Use Descriptive Names

Examples:

- `environment_check.rc`
- `workspace_review.rc`
- `module_metadata_review.rc`
- `assessment_precheck.rc`

### 10.3 Separate Responsibilities

Avoid putting unrelated tasks into a single script.

For example:

| Script | Responsibility |
|---|---|
| `environment_check.rc` | Environment verification |
| `workspace_review.rc` | Workspace information |
| `module_review.rc` | Module metadata inspection |
| `report_preparation.rc` | Reporting preparation |

### 10.4 Validate Before Execution

Every workflow should be reviewed before it is executed.

Check:

- Command validity.
- File paths.
- Environment assumptions.
- Potential side effects.
- Output destinations.
- Sensitive information.
- Authorization requirements.

### 10.5 Make Workflows Reproducible

Document the environment and tool version used for each execution.

Different Metasploit versions may produce different output or support different command options.

## 11. Automation Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Unknown command | Incorrect command syntax | Review console help |
| Resource file not loaded | Incorrect path | Verify the file location |
| No output file | Incorrect output configuration | Review `-o` usage |
| Database unavailable | Database service not running | Review database status |
| Unexpected output | Environment differences | Compare tool versions |
| Script stops early | Command error | Inspect the console output |
| Incorrect workspace | Wrong workspace selected | Verify workspace context |

### 11.1 Diagnostic Sequence

Start with:

```bash
msfconsole --version
```

Then:

```bash
msfconsole --help
```

Inside Msfconsole:

```text
db_status
workspace
help
```

Use the results to identify the source of the problem.

## 12. Practical Exercise

### Exercise — Build an Automated Assessment Precheck

**Objective:** Build a repeatable workflow that verifies the Metasploit environment and records its output.

### Task 1 — Create the Project Directory

```bash
mkdir -p ~/metasploit-academy/final-automation/output
mkdir -p ~/metasploit-academy/final-automation/scripts
```

### Task 2 — Create a Resource Script

Create:

`environment_check.rc`

Content:

```text
version
db_status
workspace
help
```

### Task 3 — Review the Script

```bash
cat ~/metasploit-academy/final-automation/scripts/environment_check.rc
```

### Task 4 — Execute the Workflow

```bash
msfconsole -q -r ~/metasploit-academy/final-automation/scripts/environment_check.rc
```

### Task 5 — Try Multiple-Command Execution

```bash
msfconsole -q -x "version; db_status; workspace"
```

### Task 6 — Compare the Results

Document the differences between:

- Interactive execution.
- Resource Script execution.
- Multiple-command execution.

### Task 7 — Prepare the Results

Create:

`final-automation/output/automation-results.md`

Record:

- Tool version.
- Database status.
- Workspace information.
- Execution method.
- Errors.
- Observed differences.
- Final assessment.

## 13. Knowledge Check

Answer these questions after completing the exercise.

**Question 1:** What is Msfconsole automation?

**Question 2:** What is the purpose of the `-x` option?

**Question 3:** How can multiple console commands be executed in one invocation?

**Question 4:** What is the purpose of the `-q` option?

**Question 5:** What does the `-o` option control?

**Question 6:** How can a Resource Script be loaded during Msfconsole startup?

**Question 7:** What is the difference between a Resource Script and multiple-command execution?

**Question 8:** Why should command history be reviewed before sharing it?

**Question 9:** What is the difference between database review and network discovery?

**Question 10:** Why should automation workflows be tested before being used in an assessment?

## 14. Completion Checklist

- [ ] Understand Msfconsole automation concepts.
- [ ] Review command-line options.
- [ ] Execute multiple console commands.
- [ ] Understand quiet startup.
- [ ] Capture console output.
- [ ] Combine command-line options with Resource Scripts.
- [ ] Review command history.
- [ ] Understand database-aware automation.
- [ ] Create a repeatable environment check.
- [ ] Troubleshoot common automation problems.
- [ ] Complete the practical exercise.
- [ ] Answer the knowledge check.

## 15. References

- [Rapid7 — Metasploit Resource Scripts](https://docs.rapid7.com/metasploit/resource-scripts/)
- [Rapid7 — Metasploit Framework Documentation](https://docs.metasploit.com/)
- [Metasploit Framework — Msfconsole Documentation](https://github.com/rapid7/metasploit-framework/blob/master/documentation/cli/msfconsole.md)
- [Metasploit Framework — Official Repository](https://github.com/rapid7/metasploit-framework)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
