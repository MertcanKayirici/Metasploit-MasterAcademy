
# 03 - Metasploit Architecture

## 1. Introduction

Metasploit Framework uses a modular and extensible architecture that allows security professionals to perform different types of security assessments through a unified platform.

Its architecture is designed around reusable components that communicate with each other through defined interfaces.

Understanding this architecture is essential for working effectively with Metasploit, troubleshooting module behavior, understanding execution workflows, and eventually developing custom modules.

### Learning Objectives

After completing this lesson, you will be able to:

- Understand the overall Metasploit architecture.
- Identify the main Framework components.
- Explain the role of the Framework Core.
- Understand the module architecture.
- Explain how modules are loaded and executed.
- Understand payload architecture.
- Identify session management components.
- Understand database integration.
- Explain the role of plugins and extensions.
- Understand how the different components interact.

---

## 2. High-Level Architecture

Metasploit consists of several interconnected components.

The main architecture can be divided into:

| Component | Responsibility |
|---|---|
| Framework Core | Provides fundamental Framework functionality. |
| Module System | Organizes and manages reusable modules. |
| Msfconsole | Provides the interactive command-line interface. |
| Payload System | Manages payload definitions and functionality. |
| Session Manager | Manages active sessions. |
| Database Integration | Stores and retrieves assessment information. |
| Plugin System | Extends Framework functionality. |
| External Utilities | Provides additional tools such as MSFVenom. |

### Architecture Overview

```text
+------------------------------------------------------+
|                 Metasploit Framework                 |
+------------------------------------------------------+
|                                                      |
|                    Msfconsole                        |
|                                                      |
+--------------------------+---------------------------+
|                          |                           |
|                     Framework Core                   |
|                          |                           |
+--------------------------+---------------------------+
|                          |                           |
|       Module System      |      Session Manager      |
|                          |                           |
|  +-------------------+   |   +-------------------+   |
|  | Auxiliary         |   |   | Active Sessions   |   |
|  | Exploit           |   |   | Meterpreter       |   |
|  | Payload           |   |   | Shell             |   |
|  | Encoder           |   |   | Session Handling  |   |
|  | NOP               |   |   +-------------------+   |
|  | Evasion           |   |                           |
|  | Post              |   |                           |
|  +-------------------+   |                           |
|                          |                           |
+--------------------------+---------------------------+
|                                                      |
|             Database and Plugin System               |
|                                                      |
+------------------------------------------------------+
```

This diagram represents a conceptual overview. Actual internal execution paths are more complex.

---

## 3. Framework Core

The Framework Core provides the fundamental infrastructure used by Metasploit components.

It is responsible for supporting common operations and providing services required by modules and other Framework components.

### Main Responsibilities

- Framework initialization.
- Component management.
- Module interaction.
- Configuration handling.
- Logging and error handling.
- Session infrastructure.
- Database integration.
- Communication between components.

### Core Architecture

```text
+--------------------------------+
|       Metasploit Framework     |
+--------------------------------+
|                                |
|          Framework Core        |
|                                |
|  +--------------------------+  |
|  | Configuration            |  |
|  +--------------------------+  |
|  | Logging                  |  |
|  +--------------------------+  |
|  | Module Management        |  |
|  +--------------------------+  |
|  | Session Infrastructure   |  |
|  +--------------------------+  |
|  | Database Integration     |  |
|  +--------------------------+  |
|                                |
+--------------------------------+
```

### Important Concept

The Framework Core provides shared infrastructure rather than implementing every individual security testing operation itself.

Specific operations are implemented through specialized modules and supporting components.

---

## 4. Module Architecture

Modules are one of the most important parts of Metasploit.

Each module is designed to perform a particular operation within the Framework.

Instead of implementing every security testing feature directly in the console, Metasploit uses a modular system.

### Module Categories

| Category | Purpose |
|---|---|
| Auxiliary | Supporting operations, scanning, and enumeration. |
| Exploit | Vulnerability exploitation and validation. |
| Payload | Execution functionality associated with exploit workflows. |
| Encoder | Payload encoding. |
| NOP | No-operation generation. |
| Evasion | Controlled security control testing. |
| Post | Post-session assessment activities. |

### Module Directory Structure

A typical Metasploit Framework source tree contains module directories such as:

```text
modules/
|
+-- auxiliary/
|
+-- encoders/
|
+-- evasion/
|
+-- exploits/
|
+-- nops/
|
+-- payloads/
|
+-- post/
```

### Module Organization Example

```text
modules/
|
+-- auxiliary/
|   +-- scanner/
|   +-- gather/
|   +-- admin/
|
+-- exploits/
|   +-- linux/
|   +-- windows/
|   +-- multi/
|
+-- payloads/
|   +-- singles/
|   +-- stagers/
|   +-- stages/
|
+-- post/
    +-- linux/
    +-- windows/
```

The exact directory contents and available modules vary between Framework versions.

### Module Identification

Metasploit modules have structured names.

Example:

```text
auxiliary/scanner/http/title
```

Breaking down the path:

| Part | Meaning |
|---|---|
| auxiliary | Module category. |
| scanner | Module classification. |
| http | Protocol or technology. |
| title | Specific module functionality. |

Another example:

```text
exploit/multi/http/example
```

This identifies an exploit module organized under the multi-platform HTTP category.

---

## 5. Module Loading Architecture

Metasploit uses a module loading system to discover and make modules available to the Framework.

Modules are loaded from Framework module paths and can also be introduced through supported custom module paths.

### Module Loading Process

```text
+--------------------------+
| Framework Initialization |
+------------+-------------+
             |
             v
+--------------------------+
| Discover Module Paths    |
+------------+-------------+
             |
             v
+--------------------------+
| Locate Module Files      |
+------------+-------------+
             |
             v
+--------------------------+
| Load and Process Modules|
+------------+-------------+
             |
             v
+--------------------------+
| Register Module Metadata |
+------------+-------------+
             |
             v
+--------------------------+
| Make Modules Available   |
+--------------------------+
```

### Important Concepts

**Module Path**

A location where Metasploit searches for module files.

**Module Metadata**

Information describing a module, including its name, description, author, references, and supported options.

**Module Registry**

The Framework's internal mechanisms for tracking available modules.

**Custom Modules**

Additional modules created by users or obtained from trusted sources.

### Useful Commands

Inside Msfconsole:

```text
msf6 > show auxiliary
```

```text
msf6 > show exploits
```

```text
msf6 > show payloads
```

```text
msf6 > show post
```

To inspect available module paths:

```text
msf6 > show -h
```

---

## 6. Exploit and Payload Architecture

Exploit modules and payloads are separate components that can work together.

An exploit module focuses on a vulnerability and its exploitation mechanism.

A payload provides the functionality associated with a successful exploitation workflow.

### Relationship

```text
+----------------------+
|     Exploit Module   |
+----------+-----------+
           |
           |
           v
+----------------------+
|    Payload System    |
+----------+-----------+
           |
           |
           v
+----------------------+
|  Payload Execution   |
+----------+-----------+
           |
           |
           v
+----------------------+
|   Session Creation   |
+----------------------+
```

### Exploit Responsibilities

- Identify the relevant vulnerability implementation.
- Define supported target configurations.
- Define required module options.
- Integrate compatible payload functionality.
- Implement the exploitation procedure.

### Payload Responsibilities

- Define execution functionality.
- Specify supported platforms and architectures.
- Define connection behavior where applicable.
- Provide session functionality when supported.

### Exploit and Payload Comparison

| Feature | Exploit | Payload |
|---|---|---|
| Primary Purpose | Exploits a vulnerability. | Provides execution functionality. |
| Target Compatibility | Depends on vulnerability and target. | Depends on operating system and architecture. |
| Module Type | Exploit module. | Payload module. |
| Session Creation | May enable a session through a compatible payload. | May provide a session when successfully executed. |
| Independent Role | Defines the exploitation mechanism. | Defines post-exploitation or execution behavior. |

### Important Note

Not every exploit supports every payload.

Compatibility depends on the exploit implementation, target platform, architecture, and supported payload configuration.

---

## 7. Payload Architecture

Metasploit payloads are organized according to their execution structure and functionality.

### Main Payload Types

| Type | Description |
|---|---|
| Singles | Self-contained payloads. |
| Stagers | Small components that establish or prepare a communication channel. |
| Stages | Larger components delivered after a compatible stager. |
| Staged Payloads | Payloads combining a stager and a separately delivered stage. |
| Inline Payloads | Payloads that contain their functionality without a separate stage delivery. |

### Staged Payload Architecture

A staged payload consists of two main components.

```text
+----------------------+
|        Exploit       |
+----------+-----------+
           |
           v
+----------------------+
|        Stager        |
+----------+-----------+
           |
           v
+----------------------+
|         Stage        |
+----------+-----------+
           |
           v
+----------------------+
|   Session Function   |
+----------------------+
```

### Stager

A stager is a smaller initial component that prepares the delivery of a larger stage.

### Stage

A stage contains additional functionality delivered after the stager establishes the required communication mechanism.

### Inline Payload Architecture

```text
+----------------------+
|        Exploit       |
+----------+-----------+
           |
           v
+----------------------+
|    Inline Payload    |
+----------+-----------+
           |
           v
+----------------------+
|   Payload Execution  |
+----------------------+
```

### Key Difference

| Feature | Staged | Inline |
|---|---|---|
| Structure | Multiple components. | Single self-contained payload. |
| Initial Component | Stager. | Complete payload. |
| Additional Delivery | Required for the stage. | Not required as a separate stage. |
| Size | Initial component is generally smaller. | May be larger. |
| Compatibility | Depends on staged support. | Depends on inline support. |

---

## 8. Session Architecture

A session represents an active communication channel established through a supported Metasploit workflow.

Metasploit provides a session management system to organize and interact with these connections.

### Session Types

| Session Type | Description |
|---|---|
| Shell | Command-line access to a target environment. |
| Meterpreter | Advanced interactive payload environment. |
| Other Supported Sessions | Additional session implementations depending on the installed Framework. |

### Session Lifecycle

```text
+----------------------+
|  Module Execution    |
+----------+-----------+
           |
           v
+----------------------+
| Successful Connection|
+----------+-----------+
           |
           v
+----------------------+
|   Session Creation   |
+----------+-----------+
           |
           v
+----------------------+
|  Session Management  |
+----------+-----------+
           |
           v
+----------------------+
| Session Interaction |
+----------+-----------+
           |
           v
+----------------------+
|   Session Closure    |
+----------------------+
```

### Session Manager Responsibilities

- Track active sessions.
- Assign session identifiers.
- Maintain session state.
- Support session interaction.
- Handle session termination.
- Provide session information to the Framework.

### Useful Commands

```text
msf6 > sessions
```

Display active sessions.

```text
msf6 > sessions -l
```

List active sessions.

```text
msf6 > sessions -h
```

Display available session command options.

### Important Concept

A session is not the same as a module.

Modules perform operations, while sessions represent communication channels maintained by supported workflows.

---

## 9. Meterpreter Architecture

Meterpreter is an advanced interactive payload environment within Metasploit.

It provides a structured interface for performing authorized post-exploitation assessment activities.

### Main Characteristics

- Interactive command interface.
- Platform-dependent functionality.
- File system interaction.
- Process information.
- System information collection.
- Supported network operations.
- Extensible functionality.

### Meterpreter Components

```text
+--------------------------+
|      Meterpreter         |
+--------------------------+
|                          |
| Command Interface        |
|                          |
+--------------------------+
| Core Functionality       |
+--------------------------+
|                          |
| File System Operations   |
| Process Management       |
| System Information       |
| Network Functionality    |
| Extension Management     |
|                          |
+--------------------------+
```

### Meterpreter vs Shell

| Feature | Meterpreter | Shell |
|---|---|---|
| Interface | Specialized interactive interface. | Standard command-line interface. |
| Functionality | Framework-integrated capabilities. | Depends on the target shell. |
| Extensibility | Supports extensions. | Limited by the available shell. |
| System Interaction | Provides structured commands. | Uses operating system commands. |
| Platform Support | Depends on available implementation. | Depends on target shell. |

### Important Note

Meterpreter functionality depends on the selected implementation, operating system, permissions, and environment.

Not every command or extension is available on every platform.

---

## 10. Database Architecture

Metasploit integrates with PostgreSQL to store and organize assessment information.

The database integration helps maintain structured records throughout an engagement.

### Main Data Categories

| Data Category | Description |
|---|---|
| Hosts | Identified systems. |
| Services | Discovered network services. |
| Vulnerabilities | Recorded vulnerability information. |
| Credentials | Assessment credentials. |
| Notes | Additional assessment observations. |
| Loot | Collected files and artifacts. |
| Workspaces | Logical separation of assessment data. |

### Database Architecture

```text
+--------------------------+
|   Metasploit Framework   |
+------------+-------------+
             |
             v
+--------------------------+
|   Database Integration   |
+------------+-------------+
             |
             v
+--------------------------+
|       PostgreSQL         |
+------------+-------------+
             |
             v
+--------------------------+
|      Assessment Data     |
|                          |
| Hosts                    |
| Services                 |
| Vulnerabilities          |
| Credentials              |
| Notes                    |
| Loot                     |
+--------------------------+
```

### Database Responsibilities

- Store assessment information.
- Organize discovered hosts and services.
- Maintain credential records.
- Support workspace management.
- Provide structured access to collected data.

### Important Commands

```text
msf6 > db_status
```

Check database connectivity.

```text
msf6 > db_hosts
```

Display recorded hosts.

```text
msf6 > db_services
```

Display recorded services.

```text
msf6 > db_vulns
```

Display recorded vulnerabilities.

---

## 11. Workspace Architecture

Workspaces provide logical separation for assessment information.

They are useful when working on multiple authorized assessments or lab environments.

### Example Structure

```text
Metasploit Database
       |
       +-- Workspace: Lab_01
       |      |
       |      +-- Hosts
       |      +-- Services
       |      +-- Notes
       |
       +-- Workspace: Lab_02
       |      |
       |      +-- Hosts
       |      +-- Services
       |      +-- Vulnerabilities
       |
       +-- Workspace: Internal_Assessment
              |
              +-- Hosts
              +-- Services
              +-- Credentials
```

### Workspace Commands

```text
msf6 > workspace
```

List available workspaces.

```text
msf6 > workspace -a Lab_01
```

Create a workspace.

```text
msf6 > workspace Lab_01
```

Switch to a workspace.

```text
msf6 > workspace -d Lab_01
```

Delete a workspace.

### Important Note

Deleting a workspace can remove its associated assessment records.

Always verify the selected workspace before performing destructive operations.

---

## 12. Plugin Architecture

Plugins extend Metasploit Framework functionality.

Unlike ordinary modules, plugins can integrate with the Framework and modify or extend its behavior.

### Main Characteristics

- Extend Framework functionality.
- Integrate additional features.
- Provide additional console commands.
- Support custom integrations.
- Enable specialized workflows.

### Plugin Architecture

```text
+--------------------------+
|   Metasploit Framework   |
+------------+-------------+
             |
             v
+--------------------------+
|      Plugin System       |
+------------+-------------+
             |
      +------+------+
      |      |      |
      v      v      v
   Plugin  Plugin  Plugin
     A       B       C
```

### Loading a Plugin

Inside Msfconsole:

```text
msf6 > load plugin_name
```

The exact plugin name depends on the installed plugin.

### Module vs Plugin

| Feature | Module | Plugin |
|---|---|---|
| Purpose | Performs a specific operation. | Extends Framework functionality. |
| Execution | Selected and executed as a module. | Loaded into the Framework. |
| Scope | Usually task-specific. | Can affect broader Framework behavior. |
| Integration | Uses module interfaces. | Integrates with Framework components. |

---

## 13. Resource Scripts and Automation Architecture

Resource Scripts provide a way to automate sequences of Msfconsole commands.

They are useful for repeatable workflows and reducing manual operations.

### Automation Architecture

```text
+--------------------------+
|     Resource Script      |
+------------+-------------+
             |
             v
+--------------------------+
|       Msfconsole         |
+------------+-------------+
             |
             v
+--------------------------+
|   Command Interpretation |
+------------+-------------+
             |
             v
+--------------------------+
|   Framework Components   |
+--------------------------+
```

### Example Resource Script

```text
version
help
db_status
workspace
```

Save the commands in a file named:

```text
basic-check.rc
```

Execute it inside Msfconsole:

```text
msf6 > resource basic-check.rc
```

### Benefits

- Repeatable command sequences.
- Consistent environment checks.
- Reduced manual work.
- Easier documentation.
- Reusable lab preparation.

---

## 14. MSFVenom Architecture

MSFVenom is a standalone utility associated with Metasploit Framework.

It combines payload generation and encoding functionality into a single command-line utility.

### Main Responsibilities

- Payload selection.
- Platform selection.
- Architecture selection.
- Format selection.
- Encoding options.
- Output generation.

### Conceptual Architecture

```text
+--------------------------+
|        MSFVenom          |
+------------+-------------+
             |
             v
+--------------------------+
|    Payload Selection     |
+------------+-------------+
             |
             v
+--------------------------+
| Platform and Architecture|
+------------+-------------+
             |
             v
+--------------------------+
|   Format Configuration   |
+------------+-------------+
             |
             v
+--------------------------+
|     Output Generation    |
+--------------------------+
```

### MSFVenom vs Msfconsole

| Feature | Msfconsole | MSFVenom |
|---|---|---|
| Interface | Interactive console. | Command-line utility. |
| Module Management | Yes | No |
| Session Management | Yes | No |
| Payload Selection | Yes | Yes |
| Payload Generation | Integrated Framework workflows. | Primary purpose. |
| Database Operations | Yes | No |

---

## 15. External Tool Integration

Metasploit is frequently used with other security tools.

Its architecture allows it to operate as part of a broader security assessment workflow.

### Common Integrations

| Tool | Integration Purpose |
|---|---|
| Nmap | Network discovery and service information. |
| PostgreSQL | Assessment data storage. |
| Git | Framework source management. |
| Ruby | Framework implementation and module development. |
| Wireshark | Network traffic analysis. |
| Burp Suite | Web application security testing. |

### Example Workflow

```text
+----------------------+
|        Nmap          |
+----------+-----------+
           |
           v
+----------------------+
| Service Information  |
+----------+-----------+
           |
           v
+----------------------+
|   Manual Analysis    |
+----------+-----------+
           |
           v
+----------------------+
|      Metasploit      |
+----------+-----------+
           |
           v
+----------------------+
| Vulnerability Review |
+----------+-----------+
           |
           v
+----------------------+
|   Evidence and Logs  |
+----------------------+
```

Integration methods vary depending on the tools, data formats, and installed versions.

---

## 16. Complete Architecture Workflow

The following diagram combines the main Metasploit components into one conceptual workflow.

```text
                   +--------------------+
                   |     Msfconsole     |
                   +---------+----------+
                             |
                             v
                   +--------------------+
                   |   Framework Core   |
                   +---------+----------+
                             |
                             v
                   +--------------------+
                   |   Module Manager   |
                   +---------+----------+
                             |
              +--------------+--------------+
              |              |              |
              v              v              v
         Auxiliary        Exploit          Post
              |              |
              |              v
              |           Payload
              |              |
              |              v
              |           Handler
              |              |
              |              v
              |           Session
              |              |
              |              v
              |          Meterpreter
              |
              v
        Information
         Gathering

                   +--------------------+
                   | Database System    |
                   | PostgreSQL         |
                   +--------------------+

                   +--------------------+
                   | Plugin System      |
                   +--------------------+
```

### Workflow Explanation

1. The user interacts with Metasploit through Msfconsole.
2. The Framework Core provides shared infrastructure.
3. The module manager makes available modules accessible.
4. An appropriate module is selected.
5. Required options are configured.
6. The selected operation is performed.
7. Supported workflows may establish a session.
8. The session manager tracks active sessions.
9. Assessment information can be stored in the database.
10. Plugins and automation mechanisms extend the overall workflow.

This is a simplified conceptual model, not a strict execution sequence for every module.

---

## 17. Architecture Troubleshooting

Understanding the architecture makes it easier to identify where problems occur.

### Common Issues

| Problem | Possible Component |
|---|---|
| Module not found | Module loading system or module paths. |
| Module fails to load | Module dependencies or implementation. |
| Payload compatibility error | Exploit and payload configuration. |
| Session not established | Payload, handler, connectivity, or target conditions. |
| Database disconnected | PostgreSQL or database integration. |
| Plugin fails to load | Plugin dependencies or compatibility. |
| Resource Script fails | Command syntax or execution context. |
| Meterpreter command unavailable | Platform or implementation limitations. |

### Diagnostic Commands

```text
msf6 > version
```

```text
msf6 > help
```

```text
msf6 > show auxiliary
```

```text
msf6 > show payloads
```

```text
msf6 > db_status
```

```text
msf6 > sessions
```

### Troubleshooting Methodology

```text
Identify the Problem
        |
        v
Determine the Component
        |
        v
Inspect Configuration
        |
        v
Review Error Messages
        |
        v
Check Compatibility
        |
        v
Apply the Appropriate Fix
        |
        v
Verify the Result
```

---

## 18. Practical Architecture Lab

### Lab Objectives

This lab focuses on exploring Metasploit's architecture without performing exploitation.

You will inspect:

- Framework version.
- Available module categories.
- Module information.
- Payload organization.
- Database connectivity.
- Session management interface.

### Exercise 1: Start Msfconsole

```bash
msfconsole -q
```

### Exercise 2: Check Framework Version

```text
msf6 > version
```

### Exercise 3: Inspect Available Module Categories

```text
msf6 > show auxiliary
```

```text
msf6 > show exploits
```

```text
msf6 > show payloads
```

```text
msf6 > show post
```

### Exercise 4: Search for a Safe Auxiliary Module

```text
msf6 > search type:auxiliary name:version
```

Review the returned module descriptions without executing them.

### Exercise 5: Inspect Module Information

Select a suitable module from the search results and inspect it:

```text
msf6 > info auxiliary/scanner/http/title
```

### Exercise 6: Inspect Database Connectivity

```text
msf6 > db_status
```

### Exercise 7: Inspect Session Management

```text
msf6 > sessions -l
```

### Exercise 8: Review Available Commands

```text
msf6 > help
```

### Expected Results

By completing this lab, you should understand:

- How module categories are organized.
- How the Framework exposes module information.
- How database integration is checked.
- How sessions are managed.
- How Msfconsole provides access to Framework components.

---

## 19. Knowledge Check

Answer these questions before continuing.

1. What is the purpose of the Framework Core?
2. What are the main components of Metasploit architecture?
3. What is a module?
4. What is the difference between an exploit module and an auxiliary module?
5. What is the purpose of the module loading system?
6. What is the difference between staged and inline payloads?
7. What is a stager?
8. What is a session?
9. What is the role of Meterpreter?
10. What is the purpose of PostgreSQL integration?
11. What is a workspace?
12. What is the difference between a module and a plugin?
13. What is the purpose of Resource Scripts?
14. What is the role of MSFVenom?
15. How do Metasploit components work together during an authorized assessment?

---

## 20. Lesson Summary

In this lesson, you explored the internal architecture of Metasploit Framework.

### Key Takeaways

- Metasploit uses a modular architecture.
- Framework Core provides shared infrastructure.
- Modules implement specialized functionality.
- Module loading makes components available to the Framework.
- Exploit modules and payloads have different responsibilities.
- Staged payloads consist of a stager and a stage.
- Sessions represent active communication channels.
- Meterpreter provides advanced interactive functionality.
- PostgreSQL stores structured assessment information.
- Workspaces organize assessment records.
- Plugins extend Framework functionality.
- Resource Scripts support automation.
- MSFVenom handles standalone payload generation.

---

## 21. Next Lesson

Continue with:

**04 - Msfconsole Basics**

In the next lesson, you will learn:

- Msfconsole interface and navigation.
- Understanding the console prompt.
- Command structure and syntax.
- Help and documentation commands.
- Module navigation.
- Context-sensitive commands.
- Command history.
- Background operations.
- Console configuration.
- Practical console exercises.

---

**Metasploit Master Academy**

*Learn. Practice. Understand. Master.*

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>