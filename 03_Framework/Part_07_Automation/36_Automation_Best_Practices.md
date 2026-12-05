
# 36. Automation Best Practices

## 1. Introduction

Automation is an essential part of an efficient Metasploit workflow.

Resource Scripts, MSFconsole command-line options, embedded Ruby, and external scripts make it possible to standardize repetitive operations and improve workflow consistency.

However, automation introduces its own risks. An incorrect command, poorly validated input, or unreviewed script can repeat mistakes across an entire workflow.

Professional automation should therefore prioritize reliability, security, reproducibility, maintainability, and documentation.

This lesson brings together the concepts covered throughout Part 07.

### Learning Objectives

By the end of this lesson, you should understand:

- How to design reliable Metasploit automation.
- How to organize automation projects.
- How to write maintainable Resource Scripts.
- How to validate inputs and prerequisites.
- How to handle errors.
- How to manage logs and sensitive information.
- How to make workflows reproducible.
- How to test automation safely.
- How to document and maintain automation projects.

---

## 2. Core Principles of Automation

Professional automation should follow several fundamental principles.

### 2.1 Reliability

Automation should behave predictably.

A workflow should not silently continue when an important prerequisite fails.

### 2.2 Reproducibility

The same inputs and environment should produce consistent results.

### 2.3 Maintainability

Scripts should be easy to understand, modify, and troubleshoot.

### 2.4 Security

Automation should not expose credentials, execute untrusted input, or exceed its authorized scope.

### 2.5 Efficiency

Scripts should avoid unnecessary operations and excessive output.

### 2.6 Transparency

Every important operation should be understandable and documented.

### Automation Quality Model

```text
             Professional Automation
                       |
        +--------------+--------------+
        |              |              |
        v              v              v
    Reliability   Reproducibility   Security
        |              |              |
        +--------------+--------------+
                       |
                       v
                Maintainability
                       |
                       v
                  Efficiency
                       |
                       v
                Documentation
```

---

## 3. Plan Before Automating

Do not begin writing automation code immediately.

First, define what the workflow should accomplish.

### Planning Questions

| Question | Purpose |
|---|---|
| What is the objective? | Defines the workflow |
| Which environment is authorized? | Establishes scope |
| What are the prerequisites? | Prevents initialization problems |
| Which operations are required? | Defines the command sequence |
| What data will be processed? | Identifies input requirements |
| What output is expected? | Defines success criteria |
| What can fail? | Identifies potential problems |
| How will results be verified? | Establishes validation |

### Example: Laboratory Inventory Automation

**Objective:** Review stored information in a dedicated Metasploit laboratory.

**Prerequisites:**

- Metasploit Framework installed.
- Database configured.
- Laboratory workspace available.
- Appropriate filesystem permissions.

**Operations:**

1. Display Framework version.
2. Check database status.
3. Display available workspaces.
4. Review host records.
5. Review service records.
6. Display a completion message.

**Expected result:** A documented inventory review without performing network operations.

Planning prevents unnecessary complexity.

---

## 4. Use Resource Scripts Appropriately

Resource Scripts are useful for grouping repeatable Metasploit console operations.

They should have a clearly defined purpose.

### Recommended Practices

- Use descriptive filenames.
- Keep scripts focused.
- Organize commands logically.
- Add comments.
- Document prerequisites.
- Validate parameters.
- Review scripts before execution.
- Avoid unnecessary complexity.

### Recommended Naming Convention

| Filename | Purpose |
|---|---|
| `database_check.rc` | Database verification |
| `workspace_review.rc` | Workspace inspection |
| `inventory_review.rc` | Asset inventory review |
| `environment_check.rc` | Environment verification |
| `report_preparation.rc` | Reporting preparation |

Avoid vague filenames such as:

```text
test.rc
script2.rc
new_final.rc
random.rc
```

Clear names improve maintainability.

### Example: Well-Organized Resource Script

`environment_review.rc`

```text
# ==========================================
# Metasploit Environment Review
# ==========================================

# Framework information
version

# Database verification
db_status

# Workspace information
workspace

# Assessment inventory
hosts
services

# Completion message
<ruby>
print_good("Environment review completed")
</ruby>
```

This script is intentionally limited to inspection operations.

---

## 5. Keep Automation Modular

A large script containing unrelated operations can become difficult to maintain.

Instead, divide workflows into smaller components.

### Poor Structure

```text
everything.rc
```

A single file containing:

- Environment configuration.
- Database management.
- Inventory processing.
- Reporting.
- Custom Ruby logic.
- Unrelated tasks.

### Better Structure

```text
Metasploit-Automation/
|
+-- scripts/
|   |
|   +-- environment_check.rc
|   +-- database_review.rc
|   +-- workspace_review.rc
|   +-- inventory_review.rc
|
+-- config/
|   |
|   +-- lab_settings.yml
|
+-- logs/
|
+-- reports/
|
+-- docs/
    |
    +-- workflow.md
    +-- troubleshooting.md
```

### Benefits of Modular Automation

- Easier debugging.
- Better organization.
- Reusable components.
- Clearer responsibilities.
- Simpler testing.
- Easier collaboration.

### Single Responsibility Principle

A script should ideally have one primary responsibility.

For example:

- One script checks the database.
- Another reviews workspace records.
- Another prepares a report.

This makes changes more predictable.

---

## 6. Validate Inputs and Prerequisites

Input validation is one of the most important automation practices.

Never assume that an input is correct simply because it was provided.

### Common Inputs

- Workspace names.
- File paths.
- Configuration values.
- Record identifiers.
- Environment names.
- Script arguments.

### Validation Checklist

| Validation | Example |
|---|---|
| Existence | Does the file exist? |
| Format | Is the value in the expected format? |
| Allowed values | Is the value on an approved list? |
| Permissions | Can the process access the resource? |
| Environment | Is the intended laboratory active? |
| Completeness | Are all required arguments present? |

### Example: Bash File Validation

```bash
#!/usr/bin/env bash

set -euo pipefail

CONFIG_FILE="./config/lab_settings.yml"

if [[ ! -f "$CONFIG_FILE" ]]; then
    echo "Configuration file not found."
    exit 1
fi

if [[ ! -r "$CONFIG_FILE" ]]; then
    echo "Configuration file is not readable."
    exit 1
fi

echo "Configuration file validation passed."
```

### Example: Ruby Allow-List Validation

```ruby
<ruby>
allowed_environments = [
  "Training_Lab",
  "WebApp_Lab"
]

requested_environment = ARGV[0]

unless allowed_environments.include?(requested_environment)
  print_error("Invalid environment")
else
  print_good("Environment value accepted")
end
</ruby>
```

The example validates the input without executing it as a command.

### Important Rule

Never treat arbitrary external input as trusted executable instructions.

---

## 7. Design for Failure

A professional automation workflow must account for failure.

Not every operation will succeed.

Possible problems include:

- Database connection failures.
- Missing files.
- Invalid parameters.
- Unsupported commands.
- Permission errors.
- Ruby exceptions.
- Unexpected data.
- Framework version differences.

### Recommended Failure Strategy

```text
              Start
                |
                v
       Check Prerequisites
                |
          +-----+-----+
          |           |
        Valid       Invalid
          |           |
          v           v
    Execute Task   Record Error
          |           |
          v           v
    Validate Result  Stop Safely
          |
     +----+----+
     |         |
   Valid     Invalid
     |         |
     v         v
  Continue   Record Error
     |
     v
  Complete
```

### Error-Handling Principles

1. Detect failures early.
2. Report meaningful errors.
3. Avoid silently ignoring exceptions.
4. Stop when critical prerequisites are missing.
5. Preserve useful diagnostic information.
6. Avoid unsafe automatic recovery.
7. Document known limitations.

### Why Silent Failures Are Dangerous

Suppose a database check fails but the automation continues.

The remaining commands may produce incomplete or misleading results.

A workflow should distinguish between:

- Successful execution.
- Partial completion.
- Failed execution.

---

## 8. Logging and Monitoring

Logs provide a record of what happened during automation.

They are essential for troubleshooting and auditing.

### What Should Be Logged?

| Information | Reason |
|---|---|
| Execution date and time | Establishes chronology |
| Script name | Identifies the workflow |
| Framework version | Supports compatibility analysis |
| Selected workspace | Establishes context |
| Execution status | Identifies success or failure |
| Error messages | Supports troubleshooting |
| Output location | Helps locate generated records |

### Example: Shell Logging

```bash
#!/usr/bin/env bash

set -euo pipefail

LOG_FILE="./logs/automation.log"

mkdir -p ./logs

echo "Automation started: $(date -Is)" >> "$LOG_FILE"

if msfconsole -q -x "version; db_status" >> "$LOG_FILE" 2>&1; then
    echo "Automation completed successfully." >> "$LOG_FILE"
else
    echo "Automation failed." >> "$LOG_FILE"
    exit 1
fi

echo "Automation finished: $(date -Is)" >> "$LOG_FILE"
```

This example records the execution of harmless environment-inspection commands.

### Metasploit Framework Logging

Metasploit maintains Framework logs.

The Framework logging documentation describes `framework.log` and the configured logging directory.

The default logging location can be queried through Framework configuration.

### Logging Best Practices

- Use descriptive log filenames.
- Record timestamps.
- Avoid unnecessary sensitive data.
- Protect log files.
- Define a retention policy.
- Separate application logs from assessment reports.
- Review logs after execution.

---

## 9. Protect Sensitive Information

Automation frequently interacts with configuration files, databases, and assessment records.

These resources may contain confidential information.

### Sensitive Information Examples

- Passwords.
- API tokens.
- Private keys.
- Database connection strings.
- Internal host information.
- Assessment credentials.
- Session information.

### Recommended Practices

1. Never commit secrets to Git.
2. Avoid hardcoding credentials.
3. Restrict access to configuration files.
4. Protect log directories.
5. Redact sensitive information before sharing.
6. Use approved secret-management mechanisms.
7. Avoid printing authentication values.
8. Review generated files before publishing.

### Example: Git Ignore Rules

```gitignore
# Local configuration
.env
.env.*
config/secrets.yml

# Logs
logs/
*.log

# Generated reports
reports/private/

# Local history
msfconsole_history
```

Review ignore patterns before committing a project.

A `.gitignore` file does not remove secrets that have already been committed.

If a secret was exposed, rotate or revoke it and follow the appropriate repository cleanup procedure.

---

## 10. Make Automation Idempotent

Idempotency helps make workflows safe to repeat.

An operation is idempotent when repeating it produces the same intended final state without creating unwanted additional effects.

### Examples

| Operation | Idempotency Consideration |
|---|---|
| Display Framework version | Naturally repeatable |
| Check database status | Naturally repeatable |
| Display host records | Naturally repeatable |
| Create a workspace | Check whether it already exists |
| Create a report | Use predictable output handling |
| Delete records | Requires explicit safeguards |

### Design Questions

Before automating an operation, ask:

- Can it be safely repeated?
- Does it create new records?
- Can it overwrite existing files?
- Does it change the environment?
- Can it be interrupted?
- What happens if it runs twice?

### Practical Recommendation

Prefer inspection operations and predictable state changes when designing reusable workflows.

For operations that modify data, explicitly document their effects and safeguards.

---

## 11. Test Before Deployment

Never assume that a script works simply because it looks correct.

Automation should be tested in stages.

### Recommended Testing Process

**Stage 1 — Static Review**

Inspect the script without executing it.

Check:

- Syntax.
- Commands.
- Inputs.
- File paths.
- Dependencies.
- Potential side effects.

**Stage 2 — Small Laboratory Test**

Use a dedicated environment with synthetic data.

**Stage 3 — Result Validation**

Compare the actual output with the expected output.

**Stage 4 — Failure Testing**

Check how the script behaves when:

- A required file is missing.
- The database is unavailable.
- An argument is invalid.
- Permissions are insufficient.

**Stage 5 — Documentation**

Record the test environment, results, and known limitations.

### Testing Lifecycle

```text
Write
  |
  v
Review
  |
  v
Static Validation
  |
  v
Laboratory Testing
  |
  v
Failure Testing
  |
  v
Result Verification
  |
  v
Documentation
  |
  v
Maintenance
```

---

## 12. Version Compatibility

Metasploit Framework evolves over time.

A script that works in one version may behave differently in another.

### Compatibility Factors

- Framework version.
- Ruby version.
- Operating system.
- Database version.
- Plugin version.
- Dependency versions.
- Resource Script implementation.

### Recommended Practices

- Record the tested Framework version.
- Review release notes.
- Verify command availability.
- Avoid relying on undocumented behavior.
- Test after upgrades.
- Document version-specific requirements.

### Example Documentation

```text
Automation: Environment Review

Framework:
Metasploit Framework

Tested Version:
Record the installed version.

Operating System:
Linux / WSL

Database:
PostgreSQL

Test Environment:
Dedicated local laboratory

Status:
Tested / Not Tested
```

Never claim compatibility with versions that have not been tested.

---

## 13. Documentation Standards

Every reusable automation project should have documentation.

A future user should be able to understand the script without examining its entire implementation first.

### Recommended Documentation Sections

| Section | Description |
|---|---|
| Overview | What the automation does |
| Purpose | Why it exists |
| Requirements | Dependencies |
| Environment | Where it should run |
| Inputs | Required parameters |
| Execution | How to start it |
| Outputs | Expected results |
| Errors | Known failure conditions |
| Security | Sensitive information and scope |
| Version | Tested Framework version |

### Example README Structure

```text
Metasploit-Automation/
|
+-- README.md
+-- scripts/
|   +-- environment_check.rc
|   +-- inventory_review.rc
|
+-- config/
+-- logs/
+-- reports/
+-- docs/
```

### Documentation Example

```markdown
# Metasploit Environment Review

## Purpose

Review the configuration and stored inventory
of an authorized local laboratory.

## Requirements

- Metasploit Framework
- Configured PostgreSQL database
- Existing laboratory workspace

## Execution

```bash
msfconsole -q -r scripts/environment_check.rc
```

## Expected Output

- Framework version
- Database status
- Workspace information
- Inventory information

## Security

This workflow is intended for authorized
laboratory environments.
```

---

## 14. Git and Version Control

Git provides a practical way to maintain automation projects.

It allows you to track changes, review modifications, and restore previous versions.

### Recommended Practices

- Commit source scripts.
- Include documentation.
- Use descriptive commit messages.
- Review changes before merging.
- Exclude secrets and private logs.
- Tag stable versions.
- Keep test evidence separate from sensitive assessment data.

### Example Repository

```text
Metasploit-Automation/
|
+-- .gitignore
+-- README.md
+-- CHANGELOG.md
|
+-- scripts/
|   +-- environment_check.rc
|   +-- inventory_review.rc
|
+-- docs/
|   +-- workflow.md
|   +-- troubleshooting.md
|
+-- tests/
    +-- test-plan.md
```

### Example Commit Messages

```text
feat: add environment review script
docs: document automation prerequisites
fix: validate missing configuration file
test: add resource script review checklist
refactor: separate inventory review workflow
```

### Important

Never upload real credentials, private assessment data, or unredacted sensitive logs to a public repository.

---

## 15. Avoid Over-Automation

Not every operation should be automated.

Some operations require human judgment, authorization checks, or manual confirmation.

### Good Automation Candidates

- Framework version checks.
- Database status checks.
- Workspace inventory reviews.
- Output formatting.
- Report preparation.
- File validation.
- Repetitive documentation tasks.

### Operations Requiring Additional Control

- Destructive database operations.
- Changes to important configuration.
- Actions affecting production systems.
- Operations involving sensitive information.
- Activities that require explicit authorization.
- Any operation with significant operational impact.

### Human-in-the-Loop Model

```text
       Automation
           |
           v
    Prepare Operation
           |
           v
    Validate Parameters
           |
           v
    Human Review
           |
           v
    Authorized Execution
           |
           v
    Verify Results
           |
           v
    Document Outcome
```

Human review is especially important when an operation can modify systems or data.

---

## 16. Automation Quality Checklist

Use this checklist before considering a Metasploit automation workflow complete.

### Planning

- [ ] The objective is clearly defined.
- [ ] The authorized environment is identified.
- [ ] Required inputs are documented.
- [ ] Expected outputs are defined.

### Implementation

- [ ] Scripts have descriptive filenames.
- [ ] Commands are logically organized.
- [ ] Scripts have appropriate comments.
- [ ] Inputs are validated.
- [ ] Error handling is implemented.
- [ ] Unnecessary operations are removed.

### Security

- [ ] No hardcoded secrets exist.
- [ ] Script permissions are appropriate.
- [ ] Sensitive output is protected.
- [ ] The workflow stays within its authorized scope.
- [ ] Untrusted scripts and input are rejected.

### Testing

- [ ] Static review is complete.
- [ ] Laboratory testing is complete.
- [ ] Failure conditions have been tested.
- [ ] Output has been verified.
- [ ] Framework compatibility is documented.

### Maintenance

- [ ] Documentation exists.
- [ ] Git history is maintained.
- [ ] Known limitations are recorded.
- [ ] Future maintenance responsibilities are clear.

---

## 17. Practical Exercises

All exercises should be performed in an authorized local laboratory.

### Exercise 1: Automation Review

Review the Resource Scripts you created in previous lessons.

For each script, document:

- Purpose.
- Required inputs.
- Commands executed.
- Expected output.
- Potential side effects.
- Security considerations.

### Exercise 2: Refactor a Script

Take an existing laboratory inventory script.

Improve it by adding:

- A descriptive filename.
- Section comments.
- Clear command organization.
- A completion message.
- A documentation header.

Keep it limited to inspection operations.

### Exercise 3: Add Prerequisite Validation

Create a Bash wrapper that:

1. Checks whether the Resource Script exists.
2. Checks whether the file is readable.
3. Verifies that the required configuration file exists.
4. Displays an appropriate error if validation fails.
5. Starts the inspection workflow only after validation.

### Exercise 4: Implement Logging

Modify your Bash wrapper to:

- Create a log directory.
- Record the start time.
- Record the execution result.
- Record the completion time.
- Keep errors visible in the log.

Do not store passwords or secrets.

### Exercise 5: Test Failure Conditions

Test the wrapper with:

- A missing Resource Script.
- An unreadable file.
- A missing configuration file.
- A valid configuration.

Document the results.

### Exercise 6: Create a Git Repository

Create a repository named:

```text
Metasploit-Automation-Lab
```

Include:

- `.gitignore`
- `README.md`
- `scripts/`
- `docs/`
- `tests/`

Do not upload private assessment data.

### Exercise 7: Create an Automation Standard

Write a document named:

```text
AUTOMATION_STANDARDS.md
```

Define:

1. Naming conventions.
2. Directory structure.
3. Input validation rules.
4. Logging requirements.
5. Security requirements.
6. Testing requirements.
7. Documentation requirements.
8. Version compatibility policy.

### Exercise 8: Final Workflow Assessment

Design a complete laboratory inspection workflow.

It should:

1. Validate the environment.
2. Check database connectivity.
3. Identify the active workspace.
4. Review host records.
5. Review service records.
6. Save output.
7. Record execution status.
8. Produce a completion summary.

Explain why each stage is necessary.

---

## 18. Knowledge Check

### Question 1

What is the most important purpose of automation planning?

A. To define objectives, requirements, and expected results  
B. To execute commands without review  
C. To remove documentation  
D. To increase script complexity  

### Question 2

Why should scripts have a single primary responsibility?

A. To improve maintainability and troubleshooting  
B. To increase unnecessary dependencies  
C. To prevent testing  
D. To hide their behavior  

### Question 3

What should happen when a critical prerequisite fails?

A. The workflow should stop safely and report the failure  
B. The workflow should ignore the failure  
C. The workflow should execute every remaining command  
D. The workflow should delete its logs  

### Question 4

Why is logging important?

A. It helps establish what happened and supports troubleshooting  
B. It guarantees that every command succeeds  
C. It replaces input validation  
D. It disables errors  

### Question 5

Which information should not be hardcoded into public automation repositories?

A. Passwords and API tokens  
B. Descriptive filenames  
C. Documentation headings  
D. Non-sensitive version information  

### Question 6

What is idempotency?

A. Repeating an operation produces the same intended final state  
B. Repeating an operation always deletes data  
C. An operation must use multiple databases  
D. An operation cannot be tested  

### Question 7

Why should automation be tested in a dedicated laboratory?

A. To identify problems in a controlled environment  
B. To avoid reviewing commands  
C. To increase operational risk  
D. To bypass authorization  

### Question 8

Why should Framework versions be documented?

A. To identify compatibility requirements  
B. To hide implementation details  
C. To prevent updates  
D. To replace error handling  

### Question 9

What is the purpose of Git in an automation project?

A. Version control and change tracking  
B. Database initialization  
C. Network discovery  
D. Payload generation  

### Question 10

Why should some operations require human review?

A. They may have significant operational or security impact  
B. Human review always reduces performance  
C. Automation cannot produce output  
D. All operations are harmless  

### Question 11

What should happen before sharing automation logs?

A. Review and redact sensitive information  
B. Upload them immediately  
C. Remove all timestamps  
D. Disable logging permanently  

### Question 12

What is over-automation?

A. Automating operations that should retain appropriate human oversight  
B. Writing documentation  
C. Testing scripts  
D. Validating input files  

---

## 19. Answer Key

| Question | Correct Answer |
|---|---|
| 1 | A |
| 2 | A |
| 3 | A |
| 4 | A |
| 5 | A |
| 6 | A |
| 7 | A |
| 8 | A |
| 9 | A |
| 10 | A |
| 11 | A |
| 12 | A |

---

## 20. Final Summary

Professional Metasploit automation is not simply about executing commands automatically.

It is about building reliable, secure, repeatable, and maintainable workflows.

The most important principles are:

1. Plan before automating.
2. Use Resource Scripts for repeatable command sequences.
3. Keep scripts modular.
4. Validate inputs and prerequisites.
5. Design for failure.
6. Maintain useful logs.
7. Protect sensitive information.
8. Make operations predictable.
9. Test in controlled environments.
10. Document Framework compatibility.
11. Use Git for version control.
12. Keep human oversight for high-impact operations.

### Part 07 — Automation Completed

You have now covered:

| Lesson | Topic | Status |
|---|---|---|
| 33 | Resource Scripts | Completed |
| 34 | Msfconsole Automation | Completed |
| 35 | Batch Operations | Completed |
| 36 | Automation Best Practices | Completed |

---

## 21. References

- [Rapid7 — Resource Scripts](https://help.metasploit.com/Content/general/resource-scripts.html)
- [Rapid7 — Metasploit Framework Documentation](https://docs.metasploit.com/)
- [Metasploit Framework — Automation Guidelines](https://github.com/rapid7/metasploit-framework/blob/master/docs/metasploit-framework.wiki/Guidelines-for-Accepting-Modules-and-Enhancements.md)
- [Metasploit Framework — Logging](https://docs.metasploit.com/docs/development/developing-modules/libraries/how-to-log-in-metasploit.html)
- [Metasploit Framework — Contributing Guidelines](https://github.com/rapid7/metasploit-framework/blob/master/CONTRIBUTING.md)
- [Git Documentation](https://git-scm.com/doc)
- [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/bash.html)
- [Ruby Documentation](https://docs.ruby-lang.org/en/master/)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
