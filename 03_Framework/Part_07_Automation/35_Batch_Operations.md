
# 35. Batch Operations

## 1. Introduction

Batch Operations allow multiple related tasks to be processed as a coordinated sequence instead of performing each operation manually.

In Metasploit Framework, batch-style automation can be implemented using Resource Scripts, command sequences, Ruby automation, and database-backed workflows.

These techniques are useful when working with repeated laboratory checks, assessment inventories, data reviews, and standardized procedures.

This lesson focuses on organizing and controlling batch operations safely.

### Learning Objectives

By the end of this lesson, you should understand:

- What batch operations are.
- How batch processing works in Metasploit.
- How to organize multiple commands.
- How to process multiple records.
- How to use Resource Scripts for batch workflows.
- How to validate batch inputs.
- How to manage output and errors.
- How to design reusable batch automation.

---

## 2. What Are Batch Operations?

Batch operations involve executing multiple related tasks as a group.

Instead of manually executing every command, an automation workflow processes a predefined sequence.

### Manual Workflow

```text
Command 1
   |
   v
Command 2
   |
   v
Command 3
   |
   v
Command 4
   |
   v
Command 5
```

### Batch Workflow

```text
       Batch Script
            |
            v
    Execute Task Sequence
            |
     +------+------+------+
     |      |      |      |
     v      v      v      v
   Task 1 Task 2 Task 3 Task 4
     |      |      |      |
     +------+------+------+
            |
            v
       Collect Results
```

Batch processing reduces repetitive manual work and helps standardize procedures.

---

## 3. Why Batch Operations Matter

Batch operations provide several benefits.

### 3.1 Efficiency

Multiple related operations can be executed without manually entering every command.

### 3.2 Consistency

A predefined sequence helps ensure that the same steps are performed in the same order.

### 3.3 Reusability

A batch workflow can be reused across multiple authorized laboratory sessions.

### 3.4 Documentation

The automation file documents which operations are performed.

### 3.5 Scalability

Structured automation can process larger sets of records more efficiently than manual review.

### 3.6 Reduced Human Error

Automating repetitive steps reduces the chance of accidentally skipping a required operation.

However, automation can also repeat mistakes at scale. Validation and review remain essential.

---

## 4. Batch Processing in Metasploit

Metasploit supports batch-style operations through several mechanisms.

| Mechanism | Role |
|---|---|
| Resource Scripts | Execute multiple console commands |
| `msfconsole -x` | Execute a short command sequence |
| Embedded Ruby | Add logic and iteration |
| Database commands | Review and organize stored records |
| Output redirection | Collect results |
| External scripts | Coordinate operating system tasks |

### Conceptual Structure

```text
                 Batch Workflow
                       |
          +------------+------------+
          |            |            |
          v            v            v
     Resource       Ruby Logic   External
      Scripts                    Scripts
          |            |            |
          +------------+------------+
                       |
                       v
                Task Execution
                       |
                       v
                Result Collection
                       |
                       v
                Validation
                       |
                       v
                Documentation
```

Resource Scripts are especially useful because they can combine console commands and embedded Ruby.

---

## 5. Executing Multiple Commands

The simplest batch-style operation is executing multiple commands in sequence.

### Example: Short Command Sequence

```bash
msfconsole -x "version; db_status; workspace"
```

This executes:

1. Framework version inspection.
2. Database status inspection.
3. Workspace listing.

### Example: Existing Console

Inside `msfconsole`, commands can be organized in a Resource Script:

```text
version
db_status
workspace
hosts
services
```

Execute it with:

```text
resource inventory_review.rc
```

### When to Use Each Method

| Method | Recommended Use |
|---|---|
| `-x` | Short command sequences |
| `resource` | Reusable command collections |
| Embedded Ruby | Conditional processing and iteration |
| External scripts | Operating system integration |

---

## 6. Designing a Batch Workflow

A good batch workflow should have a clear beginning, processing stage, and completion stage.

### Recommended Structure

```text
1. Initialization
       |
       v
2. Prerequisite Checks
       |
       v
3. Input Validation
       |
       v
4. Task Execution
       |
       v
5. Result Collection
       |
       v
6. Output Validation
       |
       v
7. Completion
```

### Stage 1: Initialization

Prepare the environment.

Examples:

- Verify the Metasploit version.
- Confirm database availability.
- Identify the intended workspace.

### Stage 2: Prerequisite Checks

Check that required components are available.

Examples:

- Required files exist.
- The database is connected.
- The expected workspace exists.

### Stage 3: Input Validation

Check whether supplied values are valid.

Examples:

- Workspace names.
- File paths.
- Record identifiers.
- Allowed environment names.

### Stage 4: Task Execution

Perform the intended operations.

### Stage 5: Result Collection

Collect relevant output.

### Stage 6: Validation

Check whether the output matches expectations.

### Stage 7: Completion

Record the result and document any errors.

---

## 7. Batch Operations with Resource Scripts

Resource Scripts are the primary built-in mechanism for grouping Metasploit console commands.

### Example: Laboratory Inventory Review

Create:

`batch_inventory.rc`

```text
# Batch inventory review

# Check Framework version
version

# Verify database connection
db_status

# Display available workspaces
workspace

# Review host records
hosts

# Review service records
services

# Review vulnerability records
vulns

# Review assessment notes
notes
```

Run:

```text
resource batch_inventory.rc
```

This script reviews stored assessment information.

It does not perform scanning or exploitation.

### Advantages

- Commands are centralized.
- The workflow is reusable.
- The sequence is documented.
- Output can be reviewed consistently.

---

## 8. Batch Operations with Ruby

Ruby can add logic to Resource Scripts.

This is useful when a workflow needs to inspect multiple records or make decisions based on available data.

### Example: Count Host Records

```ruby
<ruby>
hosts = framework.db.hosts

print_status("Total recorded hosts: #{hosts.count}")
</ruby>
```

This example reads the host records available through the Framework database interface and displays their count.

### Example: Review Host Addresses

```ruby
<ruby>
framework.db.hosts.each do |host|
  print_status("Recorded host: #{host.address}")
end
</ruby>
```

This iterates over recorded host objects and displays their addresses.

### Why Use Iteration?

Iteration is useful when:

- Processing multiple records.
- Generating summaries.
- Checking data completeness.
- Creating structured reports.
- Applying consistent validation rules.

### Important

Database query methods and returned objects can differ between Framework versions.

Test Ruby automation against the installed Framework version and a controlled dataset.

---

## 9. Batch Processing with Filtering

Not every record needs to be included in a report.

Filtering helps focus a workflow on relevant information.

### Example: Review Service Records

```text
services
```

### Example: Review a Specific Port

```text
services -p 443
```

### Example: Review TCP Services

```text
services -r tcp
```

### Example: Review Hosts Marked Up

```text
hosts -u
```

### Why Filter Data?

- Reduce unnecessary output.
- Focus on relevant records.
- Simplify reporting.
- Improve review efficiency.

### Important

Filters should be selected according to the assessment objective.

A filter can exclude relevant records if its criteria are too restrictive.

---

## 10. Batch Processing and Workspaces

Workspaces help organize batch operations across different projects.

A batch workflow should identify its intended workspace before reviewing records.

### Example

```text
workspace Training_Lab
hosts
services
notes
```

### Recommended Workflow

```text
Select Workspace
       |
       v
Verify Active Workspace
       |
       v
Review Records
       |
       v
Collect Output
       |
       v
Prepare Report
```

### Workspace Safety

Do not assume that a workspace name is correct simply because a script contains it.

Before processing important information:

- Verify the workspace exists.
- Confirm the active workspace.
- Check that the records belong to the intended project.

---

## 11. Processing External Input

Batch workflows sometimes use external files as input.

For example:

- CSV inventory files.
- Approved asset lists.
- Previously exported assessment records.
- Laboratory configuration files.

### Input Processing Principles

1. Confirm the file exists.
2. Verify the expected format.
3. Validate each record.
4. Reject unexpected values.
5. Avoid executing input as commands.
6. Record rejected entries.
7. Preserve the original input.

### Example: Validate an Input File in Bash

```bash
#!/usr/bin/env bash

set -euo pipefail

INPUT_FILE="./lab_hosts.txt"

if [[ ! -f "$INPUT_FILE" ]]; then
    echo "Input file not found."
    exit 1
fi

if [[ ! -r "$INPUT_FILE" ]]; then
    echo "Input file is not readable."
    exit 1
fi

echo "Input file is available."
```

This example validates file availability without processing or targeting any network systems.

---

## 12. Batch Output Management

A batch workflow should produce understandable results.

Output can include:

- Console messages.
- Database records.
- Text reports.
- CSV files.
- Error logs.
- Execution summaries.

### Example: Save Output at the Operating System Level

```bash
msfconsole -q -x "version; db_status; workspace" > batch-output.txt 2>&1
```

This redirects standard output and standard error to a text file.

### Understanding the Operators

| Operator | Meaning |
|---|---|
| `>` | Redirect standard output |
| `2>` | Redirect standard error |
| `2>&1` | Redirect standard error to the same destination as standard output |
| `>>` | Append standard output |

### Example: Append Output

```bash
msfconsole -q -x "version" >> batch-output.txt 2>&1
```

This appends output to an existing file instead of replacing it.

### Important

Output redirection does not automatically guarantee successful execution.

Review the generated file and verify the expected results.

---

## 13. Error Handling in Batch Operations

A reliable batch workflow must account for failures.

### Common Error Categories

| Error | Possible Cause |
|---|---|
| Missing file | Incorrect input path |
| Database unavailable | Connection problem |
| Invalid workspace | Incorrect configuration |
| Invalid command | Unsupported syntax |
| Ruby exception | Script logic problem |
| Permission denied | Insufficient filesystem permissions |
| Unexpected output | Input or environment mismatch |

### Recommended Error-Handling Strategy

```text
Task Begins
    |
    v
Check Prerequisites
    |
    +---- Failure ----> Record Error
    |                       |
    |                       v
    |                 Stop or Safely Skip
    |
    v
Execute Task
    |
    v
Validate Result
    |
    +---- Failure ----> Record Error
    |
    v
Continue or Complete
```

### Error-Handling Best Practices

- Validate before executing.
- Record meaningful error messages.
- Avoid silently ignoring failures.
- Stop when a critical prerequisite is missing.
- Separate successful and unsuccessful results.
- Make reruns predictable.
- Avoid destructive automatic recovery.

---

## 14. Idempotency and Repeatable Operations

Idempotency is an important concept in automation.

An operation is idempotent when repeating it produces the same intended final state without introducing additional unwanted effects.

### Example

Reading database status is effectively a non-mutating inspection operation.

Repeating it does not create additional assessment records.

By contrast, an operation that creates a new record every time it runs may produce duplicates.

### Why Idempotency Matters

- Prevent duplicate records.
- Make reruns safer.
- Improve reliability.
- Simplify troubleshooting.
- Support predictable automation.

### Recommended Questions

Before adding an operation to a batch workflow, ask:

1. Does it change data?
2. What happens if it runs twice?
3. Can it create duplicate records?
4. Can it overwrite existing information?
5. Can it be safely repeated?

---

## 15. Batch Operations and Performance

Batch processing can improve efficiency, but poorly designed automation can also create unnecessary load.

### Factors Affecting Performance

- Number of records.
- Database response time.
- Ruby processing overhead.
- Output volume.
- Number of external operations.
- Resource consumption.

### Optimization Recommendations

- Process only relevant records.
- Avoid unnecessary repeated queries.
- Use appropriate filters.
- Limit output volume.
- Separate large tasks into manageable stages.
- Monitor database performance.
- Test with small datasets first.

### Example

Instead of repeatedly querying the database inside a loop, retrieve the required records once when appropriate.

Conceptually:

```ruby
<ruby>
hosts = framework.db.hosts

hosts.each do |host|
  print_status(host.address)
end
</ruby>
```

This example keeps the retrieved collection in a variable before iteration.

Actual performance characteristics depend on the database interface and dataset size.

---

## 16. Security Considerations

Batch automation can amplify the impact of a mistake.

A command entered incorrectly once may be harmful. The same command inside a large automated workflow can repeat that mistake across many operations.

### Security Best Practices

1. Use dedicated authorized environments.
2. Review all batch commands.
3. Validate input data.
4. Avoid hardcoded credentials.
5. Protect output files.
6. Restrict filesystem permissions.
7. Avoid untrusted scripts.
8. Limit the scope of automation.
9. Use small test datasets first.
10. Maintain execution records.
11. Avoid automatic destructive operations.
12. Document prerequisites and expected results.

### Risk Model

```text
Poorly Reviewed Automation
          |
          v
Repeated Incorrect Operation
          |
          v
Larger Impact
          |
          v
Data Integrity or Security Problem
```

Automation should always include appropriate safeguards.

---

## 17. Practical Exercises

All exercises should be performed in an authorized local Metasploit laboratory using synthetic or approved assessment data.

### Exercise 1: Create a Batch Inventory Script

Create:

`batch_review.rc`

```text
version
db_status
workspace
hosts
services
vulns
notes
```

Run:

```text
resource batch_review.rc
```

Document the output of each command.

### Exercise 2: Create a Filtered Review

Create:

`service_review.rc`

```text
services -p 443
services -r tcp
services -s http
```

Run the script against your laboratory records.

Explain how each filter changes the output.

### Exercise 3: Review Multiple Host Records

Study the Ruby iteration example in Section 8.

Modify it to display:

- Total host count.
- Host addresses.
- A completion message.

Do not perform network operations.

### Exercise 4: Validate Input Files

Create a Bash script that:

1. Checks whether a file exists.
2. Checks whether it is readable.
3. Displays an error if validation fails.
4. Displays a success message if validation passes.

Use a harmless text file.

### Exercise 5: Capture Batch Output

Run:

```bash
msfconsole -q -x "version; db_status; workspace" > batch-review.txt 2>&1
```

Inspect the output.

Document:

- Which commands executed.
- Which results appeared.
- Whether errors were recorded.
- Whether the output contains sensitive information.

### Exercise 6: Analyze Idempotency

Classify these operations:

| Operation | Likely Repeatability |
|---|---|
| Display Framework version | Safe to repeat |
| Check database status | Safe to repeat |
| Display host records | Safe to repeat |
| Create a workspace | Requires checking whether it already exists |
| Delete a workspace | Destructive; requires explicit safeguards |

Explain why some operations require additional checks before rerunning.

### Exercise 7: Design a Batch Workflow

Design a workflow with these stages:

1. Initialization.
2. Database verification.
3. Workspace verification.
4. Host record review.
5. Service record review.
6. Output collection.
7. Completion summary.

Write the workflow as a Resource Script.

Do not include scanning, exploitation, or destructive operations.

---

## 18. Knowledge Check

### Question 1

What are batch operations?

A. Processing multiple related tasks as a group  
B. Installing PostgreSQL  
C. Creating a single network connection  
D. Replacing the Metasploit Framework  

### Question 2

Which Metasploit mechanism is commonly used for reusable command sequences?

A. Resource Scripts  
B. Database passwords  
C. Network interfaces  
D. Payload formats  

### Question 3

What is the main purpose of input validation?

A. Ensure supplied data meets expected requirements  
B. Increase output volume  
C. Disable the database  
D. Create new modules  

### Question 4

Which Ruby method is commonly used to iterate over a collection?

A. `each`  
B. `delete_all`  
C. `connect`  
D. `install`  

### Question 5

What does `>` do in a Bash command?

A. Redirects standard output to a file  
B. Deletes a workspace  
C. Starts a database  
D. Changes a service port  

### Question 6

What does `2>&1` accomplish?

A. Redirects standard error to the same destination as standard output  
B. Creates two workspaces  
C. Disables error reporting  
D. Starts two Metasploit sessions  

### Question 7

What does idempotency mean?

A. Repeating an operation produces the same intended final state  
B. An operation always deletes data  
C. An operation requires two databases  
D. An operation cannot be automated  

### Question 8

Why should automation be tested with small datasets first?

A. To identify problems before larger execution  
B. To increase network exposure  
C. To avoid documentation  
D. To remove all validation  

### Question 9

What is a major risk of poorly reviewed batch automation?

A. Repeating an incorrect operation at scale  
B. Automatically improving security  
C. Preventing all database errors  
D. Eliminating the need for testing  

### Question 10

What should happen before a destructive operation is automated?

A. Its impact and safeguards should be explicitly reviewed  
B. It should run without validation  
C. It should be hidden from logs  
D. It should be repeated several times  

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

---

## 20. Key Takeaways

- Batch operations process multiple related tasks as a group.
- Resource Scripts are a primary batch automation mechanism in Metasploit.
- Ruby adds iteration and conditional logic.
- Filtering helps reduce unnecessary output.
- Workspaces organize batch operations by assessment.
- Input validation prevents unexpected values from entering workflows.
- Output redirection supports documentation and troubleshooting.
- Error handling improves reliability.
- Idempotency makes repeated execution more predictable.
- Automation can amplify mistakes, so every workflow requires review.

---

## 21. References

- [Rapid7 — Resource Scripts](https://help.metasploit.com/Content/general/resource-scripts.html)
- [Rapid7 — Resource Scripts Documentation](https://docs.rapid7.com/metasploit/resource-scripts/)
- [Metasploit Framework — Resource Scripts Directory](https://github.com/rapid7/metasploit-framework/tree/master/scripts/resource)
- [Metasploit Framework — MSFconsole Documentation](https://github.com/rapid7/metasploit-framework/tree/master/documentation/cli/msfconsole)
- [Ruby Documentation — Enumerable](https://docs.ruby-lang.org/en/master/Enumerable.html)
- [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/bash.html)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
