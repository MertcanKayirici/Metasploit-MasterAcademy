# Quiz 06 — Part 06 — Automation

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Structured Knowledge Assessment
</p>

---

## Assessment Overview

**Scope:** Course lesson 22 and Framework Part 07; Labs 48–51: Resource Scripts, Msfconsole command-line options, batch operations, modular workflows, validation, and reporting.  
**Format:** Multiple choice and applied reasoning  
**Questions:** 20  
**Suggested Time:** 45 minutes  
**Total:** 100 points

This assessment checks understanding, interpretation, and professional decision-making. Choose the single best answer for each multiple-choice question. Unless stated otherwise, each question has one correct answer.

### Scoring

- Multiple-choice questions are equally weighted.
- Convert the number of correct answers to a percentage: `(correct answers / 20) × 100`.
- The suggested pass threshold is **70%**.
- The answer key is provided in the separate `Answer_Key.md` file. Complete the quiz before reviewing it.

## Section A — Multiple Choice

### Question 1

What is the primary purpose of a Resource Script?

A. Run a predefined sequence of Msfconsole commands
B. Compile Ruby modules
C. Replace PostgreSQL
D. Install Metasploit

### Question 2

Which file extension is commonly used for Resource Scripts?

A. .rc
B. .py
C. .sh
D. .msfdb

### Question 3

Which command loads a Resource Script from an active Msfconsole prompt?

A. resource
B. loadrc
C. script
D. execute

### Question 4

Which startup option loads a Resource Script when launching Msfconsole?

A. -r
B. -q
C. -v
D. -p

### Question 5

What is the purpose of the `-q` option?

A. Start Msfconsole in quiet mode
B. Select a workspace
C. Export a database
D. Enable verbose debugging

### Question 6

Which startup option executes a console command string?

A. -x
B. -r
C. -o
D. -h

### Question 7

What does `makerc` do?

A. Writes recorded console commands to a Resource Script file
B. Creates a database backup
C. Builds a payload
D. Updates modules

### Question 8

Why should Resource Scripts be reviewed before execution?

A. They may contain state-changing or network-active commands and must be understood
B. The extension guarantees safety
C. Scripts cannot perform operations
D. Review is only needed for Ruby files

### Question 9

What is the strongest reason to split a large automation workflow into modules?

A. Clear responsibilities improve testing, reuse, and troubleshooting
B. More files always run faster
C. It removes the need for error handling
D. It hides the workflow

### Question 10

Which command reports database connectivity?

A. db_status
B. db_check
C. database
D. status

### Question 11

Which command displays workspace context?

A. workspace
B. hosts
C. services
D. sessions

### Question 12

Which command displays stored host records?

A. hosts
B. services
C. route
D. jobs

### Question 13

Which command displays stored service records?

A. services
B. hosts
C. sessions
D. search

### Question 14

What does an empty host inventory prove?

A. Only that no host records were returned in that context; it does not prove no hosts exist
B. The network has no hosts
C. The database is corrupt
D. The framework is uninstalled

### Question 15

What is idempotency in workflow design?

A. Repeated execution under the same conditions does not create unintended duplicate effects
B. A script always succeeds
C. A command runs only once ever
D. The output is encrypted

### Question 16

Why should automation record timestamps and environment details?

A. To support traceability, comparison, and reproducibility
B. To make the script longer
C. To replace scope approval
D. To hide errors

### Question 17

Which output organization is most maintainable?

A. Separate outputs by workflow and use descriptive, timestamped names
B. Append everything to an unnamed file
C. Store reports in a password file
D. Delete output after every run

### Question 18

What is a safe automation scope for the academy capstone?

A. Framework verification, workspace review, existing inventory review, metadata inspection, and reporting
B. Automated exploitation and payload delivery against arbitrary hosts
C. Credential dumping and persistence
D. Unbounded network scanning

### Question 19

Why is successful script execution not sufficient validation?

A. Commands can run but return incomplete, stale, or contextually incorrect information
B. A successful exit always proves accuracy
C. Validation is only for exploit modules
D. Output never changes

### Question 20

What should a toolkit do when a workflow encounters an unexpected condition?

A. Stop or fail safely, preserve diagnostic context, and document the issue
B. Continue with guessed defaults
C. Suppress all errors
D. Change target scope automatically

## Section B — Applied Reflection

Answer in your own words. These prompts are intended for discussion or instructor review and are not included in the multiple-choice score.

1. Which concept in this section is easiest to misunderstand, and why?
2. What evidence would you collect before making a technical conclusion?
3. Identify one operational risk and one mitigation relevant to this section.
4. Explain how you would document uncertainty rather than presenting an assumption as fact.

## Submission Checklist

- [ ] Every multiple-choice question answered.
- [ ] Applied reflection completed.
- [ ] Uncertain answers marked for later review.
- [ ] Answers checked only after completing the assessment.

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
