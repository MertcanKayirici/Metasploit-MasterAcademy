
# Lab 43 — Hack The Box Fundamentals

## 1. Lab Overview

Hack The Box (HTB) is a cybersecurity training platform that provides practical environments for learning penetration testing, vulnerability assessment, and defensive security concepts.

This laboratory introduces the HTB platform and explains how to prepare a controlled learning environment.

You will learn:

- How Hack The Box is structured.
- The difference between HTB Labs and HTB Academy.
- How Starting Point works.
- How VPN connectivity provides access to laboratory networks.
- How to use Pwnbox.
- How target machines are started and managed.
- How to organize practical exercises.
- How to document findings responsibly.

**Lab Type:** Platform Fundamentals  
**Difficulty:** Beginner  
**Primary Focus:** Environment Preparation and Safe Learning  
**Tools:** Kali Linux, OpenVPN, Metasploit Framework

## 2. Understanding Hack The Box

Hack The Box provides several learning environments with different objectives.

### HTB Labs

HTB Labs provides practical cybersecurity environments where users can work with intentionally vulnerable machines and challenges.

Common activities include:

- Network enumeration.
- Service identification.
- Vulnerability assessment.
- Security testing.
- Technical documentation.

### HTB Academy

HTB Academy provides structured educational modules and guided learning paths.

It combines theoretical explanations, practical exercises, and knowledge assessments.

### Starting Point

Starting Point is designed to introduce beginners to practical penetration testing.

Its progression is organized into three tiers:

| Tier | Learning Focus |
|---|---|
| Tier 0 | Basic connectivity, enumeration, and service interaction |
| Tier 1 | Fundamental exploitation concepts |
| Tier 2 | Multi-stage assessment scenarios |

The tiers progressively introduce more complex challenges.

**Important:** Availability of individual machines and features depends on the platform's current access model and subscription.

## 3. Understanding the HTB Environment

Before starting a laboratory, understand the basic components.

| Component | Description |
|---|---|
| HTB Account | Your platform identity |
| Target Machine | An intentionally vulnerable training system |
| VPN | Secure connection to the laboratory network |
| OpenVPN | Client used to establish the VPN connection |
| Pwnbox | Browser-based security testing environment |
| Target IP | Address assigned to the active machine |
| Machine Instance | Your running laboratory target |
| Flags | Platform-specific challenge completion evidence |

### Basic Architecture

```text
                 INTERNET
                     |
                     |
              HACK THE BOX
                 PLATFORM
                     |
              VPN CONNECTION
                     |
             +---------------+
             |               |
             |  KALI LINUX   |
             |  ASSESSMENT   |
             |  MACHINE      |
             |               |
             +---------------+
                     |
              ISOLATED LAB
                  NETWORK
                     |
             +---------------+
             |               |
             |  HTB TARGET   |
             |  MACHINE      |
             |               |
             +---------------+
```

The VPN provides access to the designated laboratory environment.

It does not grant authorization to test unrelated systems.

## 4. Creating Your HTB Account

Open the official platform:

https://www.hackthebox.com/

Complete the following steps:

1. Open the official Hack The Box website.
2. Create an account.
3. Verify your account if required.
4. Sign in.
5. Navigate to HTB Labs.
6. Explore the available learning environments.

### Account Preparation Checklist

- [ ] Account created.
- [ ] Account verification completed.
- [ ] Platform dashboard accessible.
- [ ] HTB Labs accessible.
- [ ] Starting Point page reviewed.
- [ ] Platform rules reviewed.

## 5. Understanding VPN Connectivity

Hack The Box uses VPN connectivity to provide access to its private laboratory networks.

A VPN creates an encrypted connection between your assessment environment and the designated laboratory network.

For HTB, this is different from using a commercial VPN to change your apparent internet location.

### OpenVPN

OpenVPN is a common method for connecting to HTB laboratory environments.

The general connection workflow is:

```text
HTB Dashboard
     |
     v
Select Laboratory
     |
     v
Select VPN Access Server
     |
     v
Download .ovpn File
     |
     v
Start OpenVPN Client
     |
     v
Verify Connection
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

### Understanding VPN Configuration Files

HTB provides configuration files with the `.ovpn` extension.

These files contain connection parameters needed by the OpenVPN client.

Treat downloaded VPN configuration files as sensitive information.

Do not:

- Upload them to public repositories.
- Share them publicly.
- Include them in screenshots.
- Commit them to Git.
- Expose private connection details.

### Connecting to HTB

For an authorized HTB laboratory connection, use the configuration file provided by the platform.

```bash
sudo openvpn /path/to/your-file.ovpn
```

A successful connection normally displays:

```text
Initialization Sequence Completed
```

Keep the OpenVPN process running while using the associated laboratory connection.

### Verify the VPN Interface

Open another terminal:

```bash
ip addr
```

Look for a VPN interface such as:

```text
tun0
```

You can also inspect routing information:

```bash
ip route
```

The actual interface name and route configuration can vary.

## 6. Understanding Pwnbox

Pwnbox is a browser-based security testing environment provided by Hack The Box.

It allows users to work without manually preparing their own Linux virtual machine.

### Pwnbox Characteristics

- Browser-based desktop.
- Preconfigured security tools.
- Integrated laboratory connectivity.
- Reduced local installation requirements.
- Temporary working environment.

### Pwnbox vs. Local Kali Linux

| Feature | Pwnbox | Local Kali Linux |
|---|---|---|
| Installation | Platform-managed | User-managed |
| Environment | Browser-based | Local VM or machine |
| Tool configuration | Preconfigured | User-controlled |
| VPN setup | Integrated workflow | Usually manual |
| Customization | More limited | Extensive |
| Local resources | Platform-managed | User hardware |

Both approaches can be useful.

For long-term learning, maintaining your own isolated Linux environment provides additional flexibility.

## 7. Starting a Laboratory Machine

A typical HTB machine workflow involves:

1. Open the appropriate laboratory page.
2. Review the machine description.
3. Confirm the correct access method.
4. Start the machine.
5. Wait for the platform to initialize it.
6. Record the assigned target IP.
7. Confirm that your laboratory connection is active.
8. Work only within the designated target scope.

### Machine Controls

| Control | Purpose |
|---|---|
| Start | Initializes the target machine |
| Reset | Restarts the target environment |
| Stop | Terminates the running instance |

The available controls depend on the laboratory type.

### Target Information Record

Use this template when beginning a laboratory:

| Field | Value |
|---|---|
| Platform | Hack The Box |
| Laboratory | Starting Point |
| Machine | Training machine |
| Target IP | Assigned platform IP |
| Access Method | OpenVPN / Pwnbox |
| Start Time | Record locally |
| Status | Not Started / Active / Completed |
| Scope | Designated target only |

## 8. Understanding Flags and Tasks

Many HTB exercises use flags as completion evidence.

A flag is a specific value that demonstrates completion of a particular challenge objective.

Depending on the exercise, tasks may include:

- Answering technical questions.
- Identifying service information.
- Understanding application behavior.
- Completing designated challenge objectives.
- Submitting required completion evidence.

Some machine-based exercises distinguish between:

| Flag | General Meaning |
|---|---|
| User Flag | Completion evidence associated with a user-level objective |
| Root Flag | Completion evidence associated with a privileged-level objective |

The exact task structure depends on the machine.

Never publish flags from active challenges or content whose sharing is restricted by HTB rules.

## 9. Preparing Your Metasploit Environment

This academy focuses on Metasploit Framework.

Before beginning practical exercises, verify your local installation.

### Verify Metasploit

```bash
msfconsole --version
```

### Start Msfconsole

```bash
msfconsole
```

### Display Framework Information

Inside Msfconsole:

```text
version
```

### Check Database Connectivity

```text
db_status
```

### Inspect Available Workspaces

```text
workspace
```

These commands help verify that your assessment environment is ready.

No exploitation activity is required in this preparation laboratory.

## 10. Organizing Your HTB Notes

Maintaining structured notes is an important professional skill.

Do not rely on memory alone.

A recommended directory structure:

```text
HTB_Notes/
│
├── Starting_Point/
│   ├── Machine_01/
│   │   ├── Overview.md
│   │   ├── Enumeration.md
│   │   ├── Findings.md
│   │   ├── Screenshots/
│   │   └── Lessons_Learned.md
│   │
│   └── Machine_02/
│
├── Challenges/
│
├── Academy/
│
└── Templates/
    └── Assessment_Template.md
```

### Recommended Note Sections

Every machine note should contain:

1. Machine overview.
2. Assigned scope.
3. Environment configuration.
4. Observations.
5. Service inventory.
6. Relevant technical concepts.
7. Evidence references.
8. Lessons learned.
9. Completion status.

### Example Machine Record

```markdown
# Machine Assessment

## Overview

- Platform: Hack The Box
- Machine: Training Machine
- Target IP: [Assigned IP]
- Difficulty: [Platform Rating]
- Status: In Progress

## Scope

- Authorized target:
- Allowed activities:
- Assessment limitations:

## Observations

| Asset | Observation | Evidence |
|---|---|---|
| Target | Example service detected | EV-001 |

## Lessons Learned

- Concept 1:
- Concept 2:

## Conclusion

Summary of the laboratory experience.
```

Do not include credentials, private keys, VPN configuration files, or sensitive personal information in public notes.

## 11. Understanding HTB Platform Rules

Training environments have explicit boundaries.

Read the current official platform rules before beginning practical work.

Important principles include:

- Only interact with designated targets.
- Do not attack other users.
- Do not target unrelated infrastructure.
- Do not perform prohibited denial-of-service activities.
- Respect restrictions on active challenge solutions.
- Follow content-sharing requirements.
- Report accidental interactions with unintended systems through the appropriate platform channel.

**Remember:** Having access to an HTB VPN does not mean every address reachable through that connection is an authorized target.

## 12. Practical Exercise

### Exercise — Environment Readiness Assessment

**Objective:** Prepare your environment for future HTB laboratories.

No exploitation or vulnerability testing is required.

#### Task 1 — Account Preparation

- Access your HTB account.
- Open HTB Labs.
- Review the Starting Point section.
- Read the platform rules.

#### Task 2 — Environment Verification

On your Linux assessment machine, execute:

```bash
whoami
```

```bash
uname -a
```

```bash
ip addr
```

```bash
ip route
```

```bash
openvpn --version
```

Record the results in your laboratory notes.

#### Task 3 — Metasploit Verification

Start Msfconsole:

```bash
msfconsole
```

Execute:

```text
version
```

```text
db_status
```

```text
workspace
```

Record whether the Framework and database are functioning correctly.

#### Task 4 — Documentation

Create a Markdown file named:

```text
HTB_Environment_Readiness.md
```

Include:

- Operating system.
- Assessment environment.
- OpenVPN installation status.
- Metasploit version.
- Database status.
- Notes directory.
- Platform rules reviewed.
- Any configuration issues.

#### Task 5 — Readiness Review

Complete the following checklist:

- [ ] HTB account available.
- [ ] Starting Point reviewed.
- [ ] Platform rules reviewed.
- [ ] Linux assessment environment available.
- [ ] OpenVPN installed.
- [ ] Network interfaces understood.
- [ ] Metasploit installation verified.
- [ ] Database connectivity checked.
- [ ] Notes structure created.
- [ ] Assessment boundaries understood.

## 13. Troubleshooting

| Problem | Possible Cause | Recommended Check |
|---|---|---|
| OpenVPN command unavailable | Client not installed | Verify package installation |
| VPN connection fails | Configuration or network issue | Review OpenVPN logs |
| No VPN interface | Connection not established | Inspect VPN process and logs |
| Target unreachable | Incorrect access configuration | Verify platform connection status |
| Msfconsole unavailable | Framework installation issue | Check package and executable |
| Database disconnected | PostgreSQL configuration | Review `db_status` |
| Incorrect target address | Machine instance changed | Recheck the platform dashboard |

For additional connection troubleshooting, consult the official HTB documentation.

## 14. Knowledge Check

Answer the following questions before continuing.

**Question 1:** What is the primary purpose of the HTB VPN?

**Question 2:** What does the `Initialization Sequence Completed` message indicate?

**Question 3:** What is the difference between Pwnbox and local Kali Linux?

**Question 4:** Why should VPN configuration files be treated as sensitive information?

**Question 5:** What is the purpose of a target IP address?

**Question 6:** Does an active HTB VPN authorize testing every reachable network address?

**Question 7:** Why is structured laboratory documentation important?

**Question 8:** Which Msfconsole command checks database connectivity?

## 15. Completion Criteria

This laboratory is complete when:

- The HTB platform structure is understood.
- The difference between HTB Labs and Academy is clear.
- VPN architecture is understood.
- OpenVPN installation is verified.
- Pwnbox functionality is understood.
- Metasploit installation is verified.
- Database connectivity is checked.
- A laboratory note structure is prepared.
- Platform rules and scope boundaries are understood.

## 16. References

- [Hack The Box — Official Website](https://www.hackthebox.com/)
- [HTB Help Center — Introduction to Starting Point](https://help.hackthebox.com/en/articles/6007919-introduction-to-starting-point)
- [HTB Help Center — Understanding the HTB VPN](https://help.hackthebox.com/en/articles/8602725-understanding-the-hack-the-box-vpn)
- [HTB Help Center — Introduction to Lab Access](https://help.hackthebox.com/en/articles/5185687-introduction-to-lab-access)
- [HTB Help Center — Introduction to Pwnbox](https://help.hackthebox.com/en/articles/5185608-introduction-to-pwnbox)
- [HTB Help Center — Platform Rules](https://help.hackthebox.com/en/articles/12325897-hack-the-box-platform-rules)
- [HTB Help Center — Connection Troubleshooting](https://help.hackthebox.com/en/articles/5185536-connection-troubleshooting)
- [Metasploit Documentation](https://docs.metasploit.com/)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
