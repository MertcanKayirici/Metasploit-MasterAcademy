# Quiz 02 — Part 02 — Modules and Architecture

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Structured Knowledge Assessment
</p>

---

## Assessment Overview

**Scope:** Course lessons 03, 05–12 and Framework Parts 01–03: framework architecture, module loading, categories, module selection, auxiliary and exploit concepts.  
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

Which component is responsible for providing shared framework functionality to modules?

A. Framework core
B. A target service
C. A workspace label
D. A payload file

### Question 2

Which module category is primarily associated with information gathering and service checks?

A. Auxiliary
B. Encoder
C. NOP
D. Payload

### Question 3

Which module category is designed to take advantage of a vulnerability?

A. Exploit
B. Post
C. Encoder
D. Plugin

### Question 4

What is a payload in the Metasploit architecture?

A. The component associated with the code or action delivered by an exploit
B. A database workspace
C. A search filter
D. A service fingerprint

### Question 5

What is the main purpose of an encoder module?

A. Transform payload representation according to supported encoding behavior
B. Discover DNS records
C. Manage workspaces
D. Enumerate SMB shares

### Question 6

What is the conceptual role of a NOP module?

A. Provide no-operation instructions or padding for certain exploit-development contexts
B. Create database backups
C. Identify HTTP headers
D. Manage active sessions

### Question 7

What distinguishes a plugin from a module?

A. A plugin can extend or alter framework-wide behavior, while a module provides a specific capability
B. A plugin is always a payload
C. A module can only be loaded at operating-system boot
D. There is no distinction

### Question 8

Why is module path information useful?

A. It identifies the module's location and category within the framework namespace
B. It proves a target is vulnerable
C. It grants access to the target
D. It identifies the database password

### Question 9

What should guide module selection beyond a matching keyword?

A. Target platform, service/version evidence, references, options, reliability, and scope
B. The module's popularity alone
C. The number of search results
D. The shortest module name

### Question 10

Which command is commonly used to inspect module details?

A. info
B. sessions -K
C. route add
D. makerc

### Question 11

What does `show advanced` provide in module context?

A. Additional module configuration options
B. A list of all local user accounts
C. The complete source history of the framework
D. A remote file listing

### Question 12

What does `show missing` help identify?

A. Required options that have not been supplied
B. Missing operating system patches
C. Deleted workspaces
D. Unloaded plugins

### Question 13

Which statement about module loading is most accurate?

A. The framework discovers and loads modules into its module system; console commands expose module selection and inspection
B. Every module is executed as soon as it is loaded
C. Loading a module establishes a session
D. Modules are stored only in PostgreSQL

### Question 14

What is the difference between vulnerability and exploit?

A. A vulnerability is a weakness; an exploit is a method or code that takes advantage of it
B. They are always interchangeable
C. An exploit is a patch
D. A vulnerability is a payload format

### Question 15

Which is a key reason auxiliary and exploit modules should not be conflated?

A. They have different primary purposes and risk profiles
B. Auxiliary modules cannot have options
C. Exploit modules never use payloads
D. Auxiliary modules are not part of Metasploit

### Question 16

What does target compatibility assessment include?

A. Operating system, architecture, service/version, configuration, and module-specific constraints
B. Only the target's hostname
C. Only whether the host is online
D. Only the module's ranking

### Question 17

What is the safest way to handle an unfamiliar third-party module?

A. Review source provenance, code, metadata, dependencies, and behavior in an isolated lab
B. Load it on a production system immediately
C. Trust its filename
D. Disable all monitoring

### Question 18

Which statement about module ranking or reliability is correct?

A. A ranking is one input, not a guarantee of success or safety
B. A high rank overrides scope restrictions
C. A high rank proves the target is vulnerable
D. Ranking replaces validation

### Question 19

What is a module reference or advisory useful for?

A. Tracing the module's technical basis and related vulnerability information
B. Providing permission to test any host
C. Automatically updating the target
D. Replacing a report

### Question 20

What is the most appropriate outcome of module review when evidence is insufficient?

A. Record uncertainty and defer selection until compatibility can be established
B. Guess the target version
C. Run the module repeatedly
D. Choose the most aggressive option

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
