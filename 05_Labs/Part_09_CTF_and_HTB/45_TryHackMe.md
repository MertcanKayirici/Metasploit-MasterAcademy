
# Lab 45 — TryHackMe

## 1. Lab Overview

TryHackMe is a practical cybersecurity learning platform built around guided rooms, interactive tasks, and virtual laboratory environments.

It provides structured learning experiences for beginners and experienced security learners.

In this laboratory, you will explore how TryHackMe works and how its training environments can support your Metasploit learning journey.

You will learn:

- How TryHackMe rooms and tasks are structured.
- How learning paths organize cybersecurity topics.
- How to launch laboratory machines.
- How to use the AttackBox.
- How to connect through OpenVPN.
- How to organize practical exercises.
- How to document findings.
- How to connect TryHackMe exercises with Metasploit concepts.

**Lab Type:** Platform Fundamentals  
**Difficulty:** Beginner  
**Primary Focus:** Guided Cybersecurity Learning  
**Tools:** TryHackMe, AttackBox, Kali Linux, OpenVPN, Metasploit Framework

## 2. Understanding TryHackMe

TryHackMe organizes its learning content into interactive environments called **Rooms**.

A room generally contains multiple tasks that introduce concepts, provide instructions, and test understanding.

### Core Components

| Component | Description |
|---|---|
| Room | A complete learning environment |
| Task | An individual section within a room |
| Learning Path | A structured sequence of learning content |
| AttackBox | Browser-based Linux assessment environment |
| Lab Machine | A target virtual machine attached to an exercise |
| Questions | Knowledge checks within tasks |
| Flags | Challenge completion evidence |
| Progress | Recorded learning activity |

### Room Structure

```text
              TRYHACKME
                  |
                  v
                 ROOM
                  |
        +---------+---------+
        |         |         |
        v         v         v
      TASK 1    TASK 2    TASK 3
        |         |         |
        v         v         v
     THEORY    PRACTICE   QUESTIONS
        |         |         |
        +---------+---------+
                  |
                  v
           ROOM COMPLETION
```

Not every room follows exactly the same structure. Some focus on theory, while others provide practical machines or interactive exercises.

## 3. Understanding Learning Paths

Learning paths organize related rooms into a progression.

They help learners develop knowledge in a logical sequence rather than choosing unrelated challenges.

Examples of learning areas include:

| Learning Area | Focus |
|---|---|
| Pre Security | Computing and networking fundamentals |
| Cyber Security 101 | Introductory cybersecurity concepts |
| Complete Beginner | Foundational security testing |
| Web Fundamentals | Web technologies and security |
| Jr Penetration Tester | Practical penetration testing concepts |
| SOC Level 1 | Security monitoring and defensive operations |

Availability and naming may change as TryHackMe updates its catalog.

### Choosing a Learning Path

Before starting a path, consider:

- Your current knowledge.
- The required prerequisites.
- The topics covered.
- The practical exercises.
- The estimated learning time.
- Whether the content supports your current objectives.

For this academy, prioritize rooms related to networking, Linux, enumeration, vulnerability assessment, and Metasploit.

## 4. Creating a TryHackMe Account

Open the official website:

https://tryhackme.com/

Complete these steps:

1. Create an account.
2. Verify your account if required.
3. Sign in.
4. Explore the learning dashboard.
5. Open the Rooms or learning content section.
6. Review the available beginner content.

### Account Preparation Checklist

- [ ] Account created.
- [ ] Account verification completed.
- [ ] Dashboard accessible.
- [ ] Rooms section explored.
- [ ] Learning paths reviewed.
- [ ] Platform rules reviewed.

## 5. Understanding the AttackBox

AttackBox is a cloud-based Linux environment provided by TryHackMe.

It allows users to perform laboratory activities directly through a browser.

### AttackBox Characteristics

- Browser-based desktop.
- Linux environment.
- Preinstalled security tools.
- Integrated laboratory workflow.
- No local virtual machine installation required.
- Platform-managed resources.

### Launching AttackBox

The general workflow is:

1. Open a room that supports AttackBox.
2. Select the Start AttackBox option.
3. Wait for the environment to initialize.
4. Open the browser-based desktop.
5. Start the required laboratory machine separately when the task requires one.

### Important Distinction

AttackBox and a target laboratory machine are different systems.

| Component | Purpose |
|---|---|
| AttackBox | Your assessment environment |
| Lab Machine | The system assigned to the exercise |

Both may have different IP addresses.

Do not confuse the AttackBox address with the target address.

### AttackBox vs. Local Kali Linux

| Feature | AttackBox | Local Kali Linux |
|---|---|---|
| Environment | Cloud-based | Local |
| Installation | Platform-managed | User-managed |
| Browser access | Yes | Depends on setup |
| Tool customization | More limited | Extensive |
| Hardware usage | Cloud resources | Local hardware |
| VPN configuration | Platform-integrated workflow | Usually manual |

AttackBox availability and usage limits depend on the current subscription and platform policy.

## 6. Connecting Through OpenVPN

TryHackMe also supports connecting your own machine to its laboratory network.

OpenVPN is one method for establishing this connection.

### General Connection Architecture

```text
+-------------------+
|   KALI LINUX      |
|                   |
|  Metasploit       |
|  Nmap             |
|  Other Tools      |
+-------------------+
          |
          |
      OpenVPN
          |
          |
+-------------------+
| TRYHACKME VPN     |
|                   |
| Laboratory Access |
+-------------------+
          |
          |
+-------------------+
| LAB MACHINE       |
|                   |
| Assigned Target   |
+-------------------+
```

### Installing OpenVPN

On Debian-based Linux distributions:

```bash
sudo apt update
sudo apt install openvpn -y
```

Verify the installation:

```bash
openvpn --version
```

### Configuration File

TryHackMe provides VPN configuration through its account and connection settings.

Treat downloaded configuration files as sensitive information.

Never:

- Upload configuration files to public repositories.
- Share private VPN details.
- Commit configuration files to Git.
- Publish sensitive connection information.

### Starting a Connection

Use the configuration file provided by TryHackMe:

```bash
sudo openvpn /path/to/your-file.ovpn
```

A successful OpenVPN connection commonly displays:

```text
Initialization Sequence Completed
```

### Verify Network Interfaces

```bash
ip addr
```

Inspect the routing table:

```bash
ip route
```

The VPN interface name can vary.

### Important Connection Rule

Do not assume that the same VPN profile can be used simultaneously in multiple locations.

Follow the platform's current connection restrictions.

If you use AttackBox, verify whether your selected environment already manages the relevant connection.

## 7. Starting a Laboratory Machine

Many TryHackMe rooms provide machines that can be deployed for practical tasks.

The general workflow:

1. Open the selected room.
2. Read the task instructions.
3. Select Start Machine when required.
4. Wait for initialization.
5. Record the assigned target IP.
6. Select AttackBox or use your authorized VPN connection.
7. Complete the exercise within its defined scope.
8. Terminate the machine when finished.

### Machine Information

A deployed machine may provide:

| Field | Description |
|---|---|
| Machine Name | Exercise target |
| IP Address | Assigned network address |
| Status | Current machine state |
| Expiry | Remaining deployment time |
| Controls | Start, reset, or terminate options |

The available controls depend on the room and machine type.

### Machine Lifecycle

```text
      NOT STARTED
           |
           v
        START
           |
           v
      INITIALIZING
           |
           v
         ACTIVE
           |
           v
       EXERCISE
           |
           v
       TERMINATE
           |
           v
        STOPPED
```

Always terminate laboratory machines when the exercise is complete.

## 8. Understanding Tasks and Questions

TryHackMe tasks combine learning material with practical activities.

A task may contain:

- Explanations.
- Command examples.
- Configuration instructions.
- Screenshots.
- Practical objectives.
- Questions.
- Completion requirements.

### Question Types

| Type | Description |
|---|---|
| Knowledge Question | Tests theoretical understanding |
| Technical Question | Requires identifying a technical value |
| Practical Question | Requires completing an exercise |
| Flag Submission | Requires challenge completion evidence |

### Effective Learning Method

Do not immediately search for answers.

Use the following process:

1. Read the task carefully.
2. Identify the learning objective.
3. Review the relevant theory.
4. Complete the authorized exercise.
5. Record the observations.
6. Answer the questions.
7. Review incorrect answers.
8. Summarize what you learned.

The objective is to understand the concept, not simply complete the room.

## 9. Selecting TryHackMe Rooms for Metasploit Learning

TryHackMe contains rooms covering different cybersecurity topics.

The following subjects are particularly relevant to Metasploit learning.

| Topic | Why It Matters |
|---|---|
| Linux Fundamentals | Understand the assessment environment |
| Windows Fundamentals | Understand Windows infrastructure |
| Networking | Understand ports, protocols, and routing |
| Nmap | Learn host and service discovery |
| Vulnerability Assessment | Understand security weaknesses |
| Metasploit | Learn Framework concepts |
| Web Fundamentals | Understand web services |
| Network Services | Understand exposed services |
| Privilege and Permissions | Understand access-control concepts |

### Recommended Starting Resources

These official rooms can help you become familiar with the platform:

- [Welcome](https://tryhackme.com/room/hello)
- [Tutorial](https://tryhackme.com/room/tutorial)
- [How to use TryHackMe](https://tryhackme.com/room/howtousetryhackme)
- [Getting Started](https://tryhackme.com/room/gettingstarted)

Room availability and content may change.

## 10. Integrating Metasploit into TryHackMe

Metasploit is a framework used for security testing and vulnerability validation.

TryHackMe can provide isolated exercises in which relevant concepts can be studied.

### Suggested Learning Workflow

```text
          TRYHACKME ROOM
                 |
                 v
          READ THE TASK
                 |
                 v
         UNDERSTAND THE SCOPE
                 |
                 v
         REVIEW THE TARGET
                 |
                 v
        IDENTIFY RELEVANT SERVICES
                 |
                 v
        STUDY METASPLOIT MODULES
                 |
                 v
        REVIEW MODULE DOCUMENTATION
                 |
                 v
          RECORD OBSERVATIONS
                 |
                 v
           COMPLETE TASK
```

### Metasploit Preparation

Verify the local Framework installation:

```bash
msfconsole --version
```

Start Msfconsole:

```bash
msfconsole
```

Check the database:

```text
db_status
```

Inspect available modules:

```text
search type:auxiliary
```

Search for a relevant module:

```text
search <KEYWORD>
```

Inspect the module before using it:

```text
info <MODULE_PATH>
```

Review its configuration:

```text
use <MODULE_PATH>
show options
```

These commands demonstrate module discovery and inspection.

Only use modules within an exercise's explicit authorization and restrictions.

## 11. Documentation and Note Organization

Maintain separate notes for each room.

Recommended directory structure:

```text
TryHackMe_Notes/
│
├── Platform_Fundamentals/
│   ├── Welcome.md
│   └── Tutorial.md
│
├── Networking/
│   ├── Network_Basics.md
│   └── Service_Identification.md
│
├── Metasploit/
│   ├── Framework_Basics.md
│   └── Module_Review.md
│
├── Web_Security/
│
├── Windows/
│
├── Linux/
│
└── Templates/
    └── Room_Report.md
```

### Room Documentation Template

```markdown
# TryHackMe Room Report

## Room Information

- Room:
- Topic:
- Difficulty:
- Date:
- Completion Status:

## Learning Objectives

- Objective 1:
- Objective 2:

## Environment

- AttackBox / Local Machine:
- VPN Status:
- Target Machine:
- Assigned IP:

## Tasks

### Task 1

- Main Concept:
- Observations:
- Questions:
- Lessons Learned:

### Task 2

- Main Concept:
- Observations:
- Questions:
- Lessons Learned:

## Tools Used

| Tool | Purpose |
|---|---|
| Example | Example purpose |

## Challenges

- Problem:
- Investigation:
- Resolution:

## Final Summary

Summarize the concepts learned.
```

Do not publish restricted challenge solutions, active flags, credentials, or private configuration details.

## 12. Practical Exercise

### Exercise — TryHackMe Environment Preparation

**Objective:** Become familiar with the TryHackMe platform and prepare a working laboratory environment.

No exploitation activity is required.

### Task 1 — Platform Familiarization

1. Open the official TryHackMe website.
2. Create or access your account.
3. Open the Welcome room.
4. Review its task structure.
5. Identify the learning objectives.

Record your observations.

### Task 2 — Understand AttackBox

Review the AttackBox documentation.

Identify:

- What AttackBox is.
- Which operating system it uses.
- How it differs from a target machine.
- How it connects to laboratory machines.
- How it differs from local Kali Linux.

### Task 3 — Review VPN Connectivity

If you plan to use your local Linux environment:

Verify OpenVPN:

```bash
openvpn --version
```

Review network interfaces:

```bash
ip addr
```

Review routes:

```bash
ip route
```

Do not establish a connection unless you have the correct configuration and are following the platform's current connection instructions.

### Task 4 — Verify Metasploit

Run:

```bash
msfconsole --version
```

Start the console:

```bash
msfconsole
```

Check:

```text
version
```

```text
db_status
```

```text
workspace
```

Record the results.

### Task 5 — Create Documentation

Create:

```text
TryHackMe_Environment_Readiness.md
```

Include:

- Account readiness.
- Room structure.
- AttackBox understanding.
- VPN preparation.
- Local Linux environment.
- Metasploit installation.
- Database status.
- Notes directory.
- Platform rules reviewed.

### Task 6 — Complete a Beginner Room

Choose an introductory room such as Welcome or Tutorial.

Follow its instructions and complete the platform familiarization activities.

Record what you learned rather than copying answers from external walkthroughs.

## 13. Troubleshooting

| Problem | Possible Cause | Recommended Check |
|---|---|---|
| AttackBox does not start | Resource or browser issue | Review platform status and retry |
| Target machine unavailable | Initialization delay | Wait and refresh machine status |
| Target IP unreachable | VPN or machine issue | Verify the correct connection |
| OpenVPN fails | Configuration or network problem | Review client logs |
| VPN interface missing | Connection not established | Inspect network interfaces |
| Room task does not update | Submission or page issue | Verify the answer and refresh |
| Metasploit unavailable | Local installation issue | Check Framework installation |
| Database disconnected | PostgreSQL configuration | Review `db_status` |

For platform-specific problems, consult the official TryHackMe Help Center.

## 14. Knowledge Check

Answer the following questions.

**Question 1:** What is a TryHackMe Room?

**Question 2:** What is the difference between a Room and a Task?

**Question 3:** What is the purpose of AttackBox?

**Question 4:** What is the difference between AttackBox and a target laboratory machine?

**Question 5:** What is the purpose of OpenVPN?

**Question 6:** Why should a deployed laboratory machine be terminated after completing an exercise?

**Question 7:** Why are learning paths useful?

**Question 8:** How can Metasploit module documentation support a TryHackMe exercise?

**Question 9:** Why should practical observations be documented?

**Question 10:** Does access to a TryHackMe VPN authorize testing unrelated systems?

## 15. Completion Criteria

This laboratory is complete when:

- [ ] TryHackMe platform structure is understood.
- [ ] Rooms and Tasks are understood.
- [ ] Learning paths are understood.
- [ ] AttackBox functionality is understood.
- [ ] Target machine lifecycle is understood.
- [ ] VPN connectivity concepts are understood.
- [ ] Metasploit environment is verified.
- [ ] Introductory room reviewed or completed.
- [ ] Documentation structure prepared.
- [ ] Platform boundaries understood.

## 16. References

- [TryHackMe — Official Website](https://tryhackme.com/)
- [TryHackMe — Welcome Room](https://tryhackme.com/room/hello)
- [TryHackMe — Tutorial](https://tryhackme.com/room/tutorial)
- [TryHackMe — How to Use TryHackMe](https://tryhackme.com/room/howtousetryhackme)
- [TryHackMe — Getting Started](https://tryhackme.com/room/gettingstarted)
- [TryHackMe Help Center — Getting Started](https://help.tryhackme.com/en/collections/3601905-getting-started-with-tryhackme)
- [TryHackMe Help Center — AttackBox Explained](https://help.tryhackme.com/en/articles/6721845-the-attackbox-explained)
- [TryHackMe Help Center — Starting Your First Machine](https://help.tryhackme.com/en/articles/7977454-how-to-starting-your-first-tryhackme-machine)
- [Metasploit Documentation](https://docs.metasploit.com/)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
