
# Metasploit Master Academy

## Metasploit Cheat Sheet

**Version:** 1.0

**Document Type:** Quick Reference Guide

**Language:** English

**Difficulty Level:** Beginner • Intermediate • Advanced

**Compatible With:** Metasploit Framework 6.x+

---

### Description

This cheat sheet provides a comprehensive reference to the most commonly used Metasploit Framework commands, module categories, exploitation workflows, payload configuration, Meterpreter operations, database management, and automation techniques.

It is designed for cybersecurity students, penetration testers, security researchers, and professionals who need a fast and reliable reference while learning or conducting authorized security assessments.

---

**Master Academy**

Professional Cybersecurity Documentation Series

---

# 1. Basic Syntax

Metasploit Framework provides an interactive console and a collection of command-line utilities for security testing. Understanding its basic syntax is essential before working with individual modules.

### Common Commands

| Command | Description |
|----------|-------------|
| `msfconsole` | Launch the Metasploit interactive console. |
| `msfconsole -q` | Start the console without the startup banner. |
| `msfconsole -h` | Display command-line help. |
| `msfconsole -v` | Display the Metasploit version. |
| `msfvenom -h` | Display MSFVenom help. |
| `msfconsole -x "help"` | Execute a console command at startup. |
| `help` | Display available console commands. |
| `version` | Display the Framework version. |
| `exit` | Exit the console. |

### Syntax

```bash
msfconsole [options]
```

### General Structure

```text
msfconsole
    |
    ├── search
    ├── use
    ├── show
    ├── info
    ├── set
    ├── check
    ├── run / exploit
    ├── sessions
    └── jobs
```

### Example Commands

```bash
# Start Metasploit
msfconsole

# Start without banner
msfconsole -q

# Display help
msfconsole -h

# Display version
msfconsole -v

# Execute a console command at startup
msfconsole -x "help"

# Display available commands
msf6 > help

# Display Framework version
msf6 > version
```

### Notes

- `msfconsole` is the primary interactive interface.
- `msfvenom` is a standalone payload generation utility.
- Commands are context-sensitive.
- Module-specific commands become available after selecting a module.
- Use `help` whenever you need to inspect available commands.

---

# 2. Metasploit Installation & Environment

Metasploit can be installed on supported Linux systems and security testing distributions.

### Installation Methods

| Method | Description |
|----------|-------------|
| Kali Linux | Commonly available through the distribution's package management system. |
| Debian-based Linux | Can be installed using supported packages or the official installer. |
| Official Installer | Uses Rapid7's installation method. |
| Source Installation | Runs the Framework from its source repository. |
| Docker | Uses an isolated container environment where supported. |

### Kali Linux Installation

```bash
# Update package lists
sudo apt update

# Install Metasploit Framework
sudo apt install metasploit-framework

# Verify installation
msfconsole --version

# Launch Metasploit
msfconsole
```

### Database Status

```bash
# Start PostgreSQL
sudo systemctl start postgresql

# Enable PostgreSQL
sudo systemctl enable postgresql

# Initialize Metasploit database when required
sudo msfdb init

# Check database connection
msfconsole
```

Inside Metasploit:

```text
msf6 > db_status
```

### Environment Verification

| Command | Purpose |
|----------|---------|
| `msfconsole -v` | Verify Framework version. |
| `msfvenom -h` | Verify MSFVenom availability. |
| `ruby -v` | Check Ruby version. |
| `postgresql --version` | Check PostgreSQL version. |
| `db_status` | Check Metasploit database connectivity. |

### Best Practices

- Keep Metasploit updated.
- Use supported installation methods.
- Verify database connectivity before database-dependent workflows.
- Prefer isolated virtual machines for practical exercises.
- Avoid mixing multiple installations without understanding their paths.

---

# 3. Msfconsole Navigation

The Metasploit console provides an interactive environment for searching modules, configuring options, executing tasks, and managing sessions.

### Common Navigation Commands

| Command | Description |
|----------|-------------|
| `help` | Display available commands. |
| `back` | Return to the previous context. |
| `info` | Display selected module information. |
| `show options` | Display module configuration options. |
| `show advanced` | Display advanced module options. |
| `show targets` | Display supported targets. |
| `show payloads` | Display compatible payloads. |
| `show encoders` | Display available encoders. |
| `show nops` | Display available NOP generators. |
| `show auxiliary` | List auxiliary modules. |
| `show exploits` | List exploit modules. |
| `version` | Display Framework version. |
| `history` | Display command history. |
| `clear` | Clear the console screen. |
| `exit` | Exit Metasploit. |

### Example Commands

```text
# Display help
msf6 > help

# Return from the current module
msf6 > back

# Display version
msf6 > version

# Display command history
msf6 > history

# Clear terminal
msf6 > clear
```

### Context Navigation

```text
msf6 > use auxiliary/scanner/ssh/ssh_version

msf6 auxiliary(scanner/ssh/ssh_version) >

msf6 auxiliary(scanner/ssh/ssh_version) > back

msf6 >
```

### Best Practices

- Understand the current console context before executing commands.
- Use `back` to return to the global console.
- Review module information before configuring it.
- Use `show options` to understand required parameters.

---

# 4. Module Search & Selection

Metasploit modules are organized into categories. Searching and selecting the appropriate module is one of the most important parts of using the Framework.

### Module Categories

| Category | Description |
|----------|-------------|
| `auxiliary` | Scanning, enumeration, and other supporting operations. |
| `exploit` | Modules designed to validate and demonstrate vulnerabilities through exploitation. |
| `payload` | Code executed as part of an exploit workflow. |
| `encoder` | Payload encoding modules. |
| `nop` | No-operation generators. |
| `evasion` | Modules designed for specific security testing evasion scenarios. |
| `post` | Post-exploitation assessment modules. |

### Search Commands

| Command | Description |
|----------|-------------|
| `search <term>` | Search modules using a keyword. |
| `search type:exploit` | Search exploit modules. |
| `search type:auxiliary` | Search auxiliary modules. |
| `search type:post` | Search post modules. |
| `search platform:windows` | Filter by platform. |
| `search platform:linux` | Filter by platform. |
| `search name:<term>` | Search by module name. |
| `search cve:<CVE-ID>` | Search using a CVE identifier. |

### Example Commands

```text
# Search for SSH modules
msf6 > search ssh

# Search for HTTP modules
msf6 > search http

# Search for exploit modules
msf6 > search type:exploit

# Search for auxiliary modules
msf6 > search type:auxiliary

# Search Windows modules
msf6 > search platform:windows

# Search by CVE
msf6 > search cve:2021-44228

# Search for a specific module
msf6 > search name:ftp_version
```

### Selecting a Module

```text
# Select an auxiliary module
msf6 > use auxiliary/scanner/ssh/ssh_version

# Inspect the selected module
msf6 auxiliary(scanner/ssh/ssh_version) > info

# Display its configuration
msf6 auxiliary(scanner/ssh/ssh_version) > show options
```

### Module Selection Workflow

```text
Identify Assessment Objective
          |
          v
Search Available Modules
          |
          v
Review Module Information
          |
          v
Check Platform Compatibility
          |
          v
Review Required Options
          |
          v
Select Appropriate Module
```

### Best Practices

- Search by vulnerability identifier when available.
- Verify module descriptions and references.
- Check supported platforms and targets.
- Do not assume a module is compatible simply because its name matches a service.
- Prefer non-intrusive validation when possible.

---

# 5. Module Information & Configuration

Before executing a module, understand its purpose, required options, supported targets, and configuration requirements.

### Common Configuration Commands

| Command | Description |
|----------|-------------|
| `info` | Display detailed module information. |
| `show options` | Display required and optional parameters. |
| `show advanced` | Display advanced configuration. |
| `show targets` | Display supported targets. |
| `show payloads` | Display compatible payloads. |
| `set <OPTION> <VALUE>` | Configure a module option. |
| `unset <OPTION>` | Remove an option value. |
| `setg <OPTION> <VALUE>` | Set a global option. |
| `unsetg <OPTION>` | Remove a global option. |
| `get <OPTION>` | Display an option value. |
| `check` | Check whether a module can validate the target. |

### Example Configuration

```text
# Select a module
msf6 > use auxiliary/scanner/ssh/ssh_version

# Display module information
msf6 auxiliary(scanner/ssh/ssh_version) > info

# Display configuration options
msf6 auxiliary(scanner/ssh/ssh_version) > show options

# Configure the authorized lab target
msf6 auxiliary(scanner/ssh/ssh_version) > set RHOSTS 192.168.56.10

# Configure the target port
msf6 auxiliary(scanner/ssh/ssh_version) > set RPORT 22

# Display configuration again
msf6 auxiliary(scanner/ssh/ssh_version) > show options

# Execute the auxiliary scanner
msf6 auxiliary(scanner/ssh/ssh_version) > run
```

### Common Option Types

| Option | Description |
|----------|-------------|
| `RHOSTS` | Remote target hosts. |
| `RHOST` | Remote target host, where supported. |
| `RPORT` | Remote target port. |
| `LHOST` | Local listening or callback address, where applicable. |
| `LPORT` | Local listening port, where applicable. |
| `TARGET` | Selected target implementation. |
| `PAYLOAD` | Selected payload. |
| `THREADS` | Number of concurrent threads, where supported. |
| `VERBOSE` | Enable additional output, where supported. |

### Configuration Example

```text
msf6 > set RHOSTS 192.168.56.10
msf6 > set RPORT 22
msf6 > set THREADS 5
msf6 > show options
```

### Best Practices

- Always inspect module options before execution.
- Confirm target addresses and ports.
- Avoid setting global values unless they are intentionally needed.
- Verify all required options are configured.
- Use conservative thread counts in sensitive environments.

---

# 6. Auxiliary Modules

Auxiliary modules provide supporting capabilities such as service discovery, information gathering, enumeration, and security assessment.

### Common Auxiliary Module Types

| Category | Purpose |
|----------|---------|
| Scanner | Discover services and gather information. |
| Enumeration | Identify exposed resources and configurations. |
| Fuzzing | Test application behavior with controlled input variations. |
| Administration | Assess exposed administrative interfaces. |
| Analysis | Support security assessment activities. |

### Common Auxiliary Modules

| Module | Description |
|----------|-------------|
| `auxiliary/scanner/ssh/ssh_version` | Identify SSH service versions. |
| `auxiliary/scanner/http/http_version` | Identify HTTP server versions. |
| `auxiliary/scanner/http/title` | Retrieve HTTP page titles. |
| `auxiliary/scanner/ftp/ftp_version` | Identify FTP service versions. |
| `auxiliary/scanner/smb/smb_version` | Identify SMB service versions. |
| `auxiliary/scanner/portscan/tcp` | Perform TCP port scanning. |
| `auxiliary/scanner/dns/dns_version` | Identify DNS service information. |

### Example: SSH Version Detection

```text
msf6 > use auxiliary/scanner/ssh/ssh_version

msf6 auxiliary(scanner/ssh/ssh_version) > show options

msf6 auxiliary(scanner/ssh/ssh_version) > set RHOSTS 192.168.56.10

msf6 auxiliary(scanner/ssh/ssh_version) > set RPORT 22

msf6 auxiliary(scanner/ssh/ssh_version) > run
```

### Example: HTTP Version Detection

```text
msf6 > use auxiliary/scanner/http/http_version

msf6 auxiliary(scanner/http/http_version) > set RHOSTS 192.168.56.10

msf6 auxiliary(scanner/http/http_version) > set RPORT 80

msf6 auxiliary(scanner/http/http_version) > run
```

### Example: HTTP Title Detection

```text
msf6 > use auxiliary/scanner/http/title

msf6 auxiliary(scanner/http/title) > set RHOSTS 192.168.56.10

msf6 auxiliary(scanner/http/title) > run
```

### Best Practices

- Begin with non-intrusive information gathering.
- Validate discovered service versions.
- Use only authorized target systems.
- Review module output carefully.
- Avoid aggressive scanning against production services.

---

# 7. Exploit Modules

Exploit modules are designed to demonstrate and validate vulnerabilities in target systems.

An exploit module generally requires a compatible target, appropriate configuration, and a suitable execution method.

### Common Exploit Commands

| Command | Description |
|----------|-------------|
| `use <module>` | Select an exploit module. |
| `info` | Display module information. |
| `show options` | Display configuration options. |
| `show targets` | List supported targets. |
| `show payloads` | List compatible payloads. |
| `set TARGET <ID>` | Select a target profile. |
| `set PAYLOAD <name>` | Select a compatible payload. |
| `check` | Attempt vulnerability validation, if supported. |
| `exploit` | Execute the selected exploit. |
| `run` | Execute a module where supported. |

### General Exploit Workflow

```text
Identify Potential Vulnerability
              |
              v
Search for Relevant Module
              |
              v
Review Module Information
              |
              v
Verify Target Compatibility
              |
              v
Configure Required Options
              |
              v
Run Supported Validation
              |
              v
Controlled Lab Execution
              |
              v
Analyze Results
```

### Example Module Inspection

```text
# Search for a module
msf6 > search type:exploit name:example

# Select a module
msf6 > use exploit/example/example_module

# Inspect the module
msf6 exploit(example_module) > info

# Review options
msf6 exploit(example_module) > show options

# Review available targets
msf6 exploit(example_module) > show targets

# Review compatible payloads
msf6 exploit(example_module) > show payloads

# Run validation if supported
msf6 exploit(example_module) > check
```

### Exploit Module Considerations

| Factor | Description |
|----------|-------------|
| Platform | Operating system compatibility. |
| Architecture | CPU architecture requirements. |
| Version | Affected software versions. |
| Target | Supported target implementation. |
| Payload | Compatible execution component. |
| Privileges | Required execution privileges. |
| Reliability | Expected stability of the module. |

### Best Practices

- Verify the vulnerability before attempting exploitation.
- Read the module references.
- Review the module's reliability information.
- Prefer a safe validation method.
- Test exploit behavior in isolated environments.
- Document the exact module and configuration used.

---

# 8. Payloads

Payloads define the action or execution component associated with an exploit workflow.

Metasploit supports different payload types depending on the platform, architecture, and execution requirements.

### Payload Categories

| Payload Type | Description |
|--------------|-------------|
| Singles | Self-contained payloads. |
| Stagers | Small components that establish a communication channel. |
| Stages | Larger components delivered after a stager. |
| Inline | Payloads delivered as a single component. |
| Staged | Payloads delivered in multiple stages. |
| Meterpreter | Provides an advanced interactive session. |
| Command Shell | Provides a command-line session. |

### Common Payload Naming Structure

```text
<platform>/<architecture>/<type>/<name>
```

Example:

```text
windows/x64/meterpreter/reverse_tcp
```

### Payload Listing

```bash
# List all payloads
msfvenom -l payloads

# Filter payloads by platform
msfvenom -l payloads --platform windows

# List encoders
msfvenom -l encoders

# List supported formats
msfvenom -l formats
```

### Payload Components

| Component | Description |
|----------|-------------|
| Platform | Target operating system. |
| Architecture | Target CPU architecture. |
| Stager | Initial communication component. |
| Stage | Additional payload functionality. |
| Transport | Communication mechanism. |
| Handler | Receives and manages supported connections. |

### Staged vs Inline Payloads

| Feature | Staged | Inline |
|----------|--------|--------|
| Delivery | Multiple stages | Single component |
| Initial Size | Usually smaller | Usually larger |
| Network Dependency | Often requires additional delivery | Depends on payload type |
| Structure | Stager + Stage | Single payload |
| Use Case | Multi-stage execution | Self-contained execution |

### Best Practices

- Select payloads based on platform and architecture.
- Understand staged and inline differences.
- Verify compatibility before using a payload.
- Avoid generating or deploying payloads outside authorized test environments.
- Treat generated payload files as potentially dangerous.

---

# 9. Encoders & NOP Modules

Metasploit provides encoder and NOP modules as additional components of its Framework architecture.

### Encoders

Encoders transform payload representations according to their supported encoding methods.

```bash
# List available encoders
msfvenom -l encoders
```

### Common Encoder Commands

| Command | Description |
|----------|-------------|
| `show encoders` | Display available encoders in the console. |
| `msfvenom -l encoders` | List MSFVenom encoders. |
| `-e <encoder>` | Select an encoder in MSFVenom. |
| `-i <count>` | Specify encoding iterations. |

### NOP Modules

NOP generators create no-operation sequences for supported payload and exploit workflows.

```bash
# List available NOP generators
msfvenom -l nops
```

### Common Commands

| Command | Description |
|----------|-------------|
| `show nops` | Display available NOP modules. |
| `msfvenom -l nops` | List NOP generators. |

### Important Notes

- Encoding does not guarantee antivirus or security control bypass.
- NOP generators are architecture-dependent.
- Module compatibility must be verified.
- Modern security solutions use multiple detection mechanisms.

---

# 10. Meterpreter

Meterpreter is an advanced payload component that provides an interactive session for authorized security assessments.

### Common Meterpreter Commands

| Command | Description |
|----------|-------------|
| `help` | Display available Meterpreter commands. |
| `sysinfo` | Display system information. |
| `getuid` | Display the current user context. |
| `pwd` | Display the current directory. |
| `ls` | List directory contents. |
| `cd` | Change directory. |
| `cat` | Display file contents. |
| `ps` | List running processes. |
| `getpid` | Display the current process ID. |
| `ipconfig` | Display network configuration. |
| `ifconfig` | Display network interfaces where supported. |
| `background` | Background the current session. |
| `exit` | Close the Meterpreter session. |

### Basic Information Commands

```text
# Display help
meterpreter > help

# Display system information
meterpreter > sysinfo

# Display current user
meterpreter > getuid

# Display current directory
meterpreter > pwd

# List files
meterpreter > ls

# Display process information
meterpreter > ps

# Display network information
meterpreter > ipconfig
```

### File System Commands

| Command | Description |
|----------|-------------|
| `pwd` | Display current directory. |
| `cd <path>` | Change directory. |
| `ls` | List files. |
| `cat <file>` | Read a file. |
| `download <file>` | Retrieve an authorized lab file. |
| `upload <file>` | Transfer a file to an authorized lab target. |

### Session Management

```text
# Background the current session
meterpreter > background

# Return to the main console
msf6 >

# Display active sessions
msf6 > sessions -l

# Interact with session 1
msf6 > sessions -i 1
```

### Best Practices

- Understand the permissions of the current session.
- Do not access unrelated user data.
- Avoid modifying target systems unnecessarily.
- Close sessions when testing is complete.
- Document all actions performed during an assessment.

---

# 11. Session Management

Metasploit sessions represent active communication channels established through supported modules.

### Common Session Commands

| Command | Description |
|----------|-------------|
| `sessions` | Display session management help. |
| `sessions -l` | List active sessions. |
| `sessions -i <ID>` | Interact with a session. |
| `sessions -k <ID>` | Terminate a session. |
| `sessions -K` | Terminate all sessions. |
| `sessions -n <NAME> -i <ID>` | Name a session. |
| `background` | Background the current session. |

### Example Commands

```text
# List sessions
msf6 > sessions -l

# Interact with session 1
msf6 > sessions -i 1

# Background current session
meterpreter > background

# Rename a session
msf6 > sessions -n lab-session -i 1

# Terminate session 1
msf6 > sessions -k 1
```

### Session Lifecycle

```text
Module Execution
       |
       v
Session Established
       |
       v
Session Listed
       |
       v
Session Interaction
       |
       v
Background or Close
       |
       v
Assessment Documentation
```

### Best Practices

- Monitor active sessions.
- Use descriptive session names.
- Avoid leaving unused sessions active.
- Terminate sessions after completing the assessment.
- Record session identifiers during testing.

---

# 12. Post-Exploitation Modules

Post modules support security assessment activities after an authorized session has been established.

### Post Module Categories

| Category | Description |
|----------|-------------|
| Enumeration | Collect permitted system information. |
| Configuration Assessment | Inspect system configuration. |
| Privilege Assessment | Evaluate the current security context. |
| Network Assessment | Review network configuration. |
| System Assessment | Gather system-level information. |

### Common Commands

```text
# Search post modules
msf6 > search type:post

# Search Windows post modules
msf6 > search type:post platform:windows

# Search Linux post modules
msf6 > search type:post platform:linux

# Inspect a selected module
msf6 > info
```

### Example Workflow

```text
Authorized Session
       |
       v
Identify System Context
       |
       v
Review Available Post Modules
       |
       v
Check Module Requirements
       |
       v
Perform Approved Assessment
       |
       v
Document Findings
```

### Best Practices

- Use post modules only within the approved assessment scope.
- Review module requirements before execution.
- Avoid unnecessary system modifications.
- Protect collected information.
- Document all assessment activities.

---

# 13. MSFVenom

MSFVenom combines payload generation and encoding capabilities into a standalone command-line utility.

### Basic Syntax

```bash
msfvenom [options]
```

### Common Options

| Option | Description |
|----------|-------------|
| `-p` | Select payload. |
| `-f` | Select output format. |
| `-o` | Specify output file. |
| `-l` | List available components. |
| `--list payloads` | List payloads. |
| `--list formats` | List output formats. |
| `--list encoders` | List encoders. |
| `--list platforms` | List supported platforms. |
| `--list archs` | List supported architectures. |
| `-a` | Specify architecture. |
| `--platform` | Specify target platform. |
| `-e` | Specify encoder. |
| `-i` | Specify encoding iterations. |

### Listing Components

```bash
# List payloads
msfvenom -l payloads

# List output formats
msfvenom -l formats

# List encoders
msfvenom -l encoders

# List supported platforms
msfvenom -l platforms

# List architectures
msfvenom -l archs
```

### Payload Configuration Reference

```text
-p <payload>
LHOST=<local_address>
LPORT=<local_port>
```

### Output Format Reference

| Format | Description |
|--------|-------------|
| `elf` | Linux executable format. |
| `exe` | Windows executable format. |
| `raw` | Raw payload output. |
| `python` | Python representation. |
| `c` | C representation. |
| `ruby` | Ruby representation. |
| `hex` | Hexadecimal representation. |
| `ps1` | PowerShell representation. |

### Example: Inspect Available Formats

```bash
msfvenom --list formats
```

### Example: Generate a Harmless Test Output

```bash
# Generate a raw test payload for an isolated lab
msfvenom -p generic/custom -f raw -o lab-test.bin
```

### Best Practices

- Verify platform and architecture compatibility.
- Select the correct output format.
- Keep generated files inside isolated lab environments.
- Never distribute generated payloads without authorization.
- Do not assume encoding makes a payload undetectable.

---

# 14. Handlers & Listeners

Handlers are used to manage supported incoming connections associated with Metasploit payload workflows.

### Common Handler Commands

| Command | Description |
|----------|-------------|
| `use exploit/multi/handler` | Select the generic handler module. |
| `show options` | Display handler options. |
| `set PAYLOAD <name>` | Configure the compatible payload. |
| `set LHOST <address>` | Configure the local address. |
| `set LPORT <port>` | Configure the local port. |
| `run` | Start the handler. |
| `jobs -l` | List running jobs. |
| `jobs -k <ID>` | Terminate a job. |

### Handler Configuration Reference

```text
msf6 > use exploit/multi/handler

msf6 exploit(multi/handler) > show options
```

### Important Concepts

| Term | Description |
|------|-------------|
| Handler | Manages incoming payload connections. |
| Listener | Waits for supported incoming communication. |
| LHOST | Local listening or callback address. |
| LPORT | Local listening port. |
| Payload | Defines the communication and execution behavior. |

### Best Practices

- Use handlers only in authorized lab scenarios.
- Verify network interface and address configuration.
- Avoid exposing listeners to untrusted networks.
- Stop unused handlers after testing.

---

# 15. Database & Workspaces

Metasploit integrates with PostgreSQL to store assessment information, including hosts, services, credentials, vulnerabilities, notes, and loot.

### Database Commands

| Command | Description |
|----------|-------------|
| `db_status` | Check database connection. |
| `db_connect` | Connect to a database. |
| `db_disconnect` | Disconnect from a database. |
| `db_rebuild_cache` | Rebuild the module cache. |
| `db_export` | Export database information. |
| `db_import` | Import supported scan results. |
| `db_nmap` | Run Nmap and import its results. |

### Database Status

```text
msf6 > db_status
```

### Workspace Commands

| Command | Description |
|----------|-------------|
| `workspace` | List available workspaces. |
| `workspace -a <name>` | Create a workspace. |
| `workspace <name>` | Switch workspace. |
| `workspace -d <name>` | Delete a workspace. |
| `workspace -r <old> <new>` | Rename a workspace. |
| `workspace -v` | Display workspace information. |

### Example Commands

```text
# Check database
msf6 > db_status

# List workspaces
msf6 > workspace

# Create a workspace
msf6 > workspace -a Lab_Assessment

# Switch workspace
msf6 > workspace Lab_Assessment

# Display current workspace
msf6 > workspace
```

### Database Information Commands

| Command | Description |
|----------|-------------|
| `hosts` | Display discovered hosts. |
| `services` | Display discovered services. |
| `creds` | Display stored credentials. |
| `vulns` | Display recorded vulnerabilities. |
| `notes` | Display assessment notes. |
| `loot` | Display collected assessment artifacts. |

### Importing Scan Results

```text
# Import an existing Nmap XML file
msf6 > db_import scan.xml

# Run an authorized Nmap scan and import results
msf6 > db_nmap -sV 192.168.56.10

# Display discovered hosts
msf6 > hosts

# Display discovered services
msf6 > services
```

### Best Practices

- Use separate workspaces for different assessments.
- Keep imported scan results organized.
- Protect stored credentials and collected data.
- Export assessment data when required.
- Verify database connectivity before relying on stored results.

---

# 16. Jobs & Background Tasks

Metasploit supports background jobs for modules and other long-running operations.

### Common Job Commands

| Command | Description |
|----------|-------------|
| `jobs` | Display job management help. |
| `jobs -l` | List active jobs. |
| `jobs -i <ID>` | Display job information. |
| `jobs -k <ID>` | Terminate a specific job. |
| `jobs -K` | Terminate all jobs. |
| `jobs -v` | Display detailed job information. |

### Example Commands

```text
# List active jobs
msf6 > jobs -l

# Display job information
msf6 > jobs -i 0

# Terminate a job
msf6 > jobs -k 0

# Terminate all jobs
msf6 > jobs -K
```

### Sessions vs Jobs

| Feature | Sessions | Jobs |
|----------|----------|------|
| Purpose | Manage established communication sessions. | Manage background module tasks. |
| Listing | `sessions -l` | `jobs -l` |
| Interaction | `sessions -i` | `jobs -i` |
| Termination | `sessions -k` | `jobs -k` |

### Best Practices

- Monitor background tasks.
- Terminate unnecessary jobs.
- Keep track of job identifiers.
- Avoid leaving unused processes running.

---

# 17. Resource Scripts & Automation

Resource scripts allow multiple Metasploit console commands to be executed from a script file.

### Common Commands

| Command | Description |
|----------|-------------|
| `resource <file>` | Execute a resource script. |
| `makerc <file>` | Save console commands to a resource script. |
| `save` | Save current Framework settings. |
| `load <plugin>` | Load a supported plugin. |

### Resource Script Example

Example file: `lab-workflow.rc`

```text
version
db_status
workspace
help
```

### Execute a Resource Script

```text
msf6 > resource lab-workflow.rc
```

### Save Console Commands

```text
msf6 > makerc saved-workflow.rc
```

### Automation Workflow

```text
Prepare Resource Script
          |
          v
Review Commands
          |
          v
Verify Assessment Scope
          |
          v
Execute in Lab Environment
          |
          v
Review Output
          |
          v
Document Results
```

### Best Practices

- Review scripts before execution.
- Avoid hardcoding sensitive information.
- Use separate scripts for separate workflows.
- Validate commands in an isolated environment.
- Keep scripts version-controlled.

---

# 18. Plugins & Extensions

Metasploit supports plugins that extend the Framework's functionality.

### Common Commands

| Command | Description |
|----------|-------------|
| `load <plugin>` | Load a plugin. |
| `unload <plugin>` | Unload a plugin. |
| `load -l` | List available plugins. |
| `help` | Display available plugin-related commands. |

### Example Commands

```text
# Display plugin-related help
msf6 > help

# Load a supported plugin
msf6 > load plugin_name

# Unload a plugin
msf6 > unload plugin_name
```

### Plugin Considerations

- Plugins can add commands and capabilities.
- Plugin availability depends on the installation.
- Third-party plugins should be reviewed before loading.
- Plugin compatibility may vary between Framework versions.

### Best Practices

- Use trusted plugin sources.
- Review plugin documentation.
- Check compatibility before installation.
- Avoid loading unverified extensions.

---

# 19. Pivoting & Routing

Pivoting allows an authorized assessment to evaluate network reachability through an existing access point or session.

### Important Concepts

| Term | Description |
|------|-------------|
| Pivoting | Using an authorized intermediate system to reach another network. |
| Routing | Defining network paths through available sessions. |
| Subnet | A logically defined network range. |
| Route | A path used to reach a network. |
| Autoroute | A Metasploit capability for managing routes through sessions. |

### Common Commands

```text
# Display routing information
msf6 > route

# Display available sessions
msf6 > sessions -l

# Display help for routing
msf6 > route -h
```

### Pivoting Workflow

```text
Authorized Assessment Session
             |
             v
Identify Reachable Networks
             |
             v
Review Routing Information
             |
             v
Configure Approved Routes
             |
             v
Validate Network Reachability
             |
             v
Document Network Topology
```

### Best Practices

- Confirm that pivoting is explicitly included in the assessment scope.
- Document all network paths.
- Avoid accessing unrelated network segments.
- Monitor traffic and system impact.
- Remove temporary routes after testing.

---

# 20. Troubleshooting

Metasploit may encounter problems related to installation, database connectivity, module compatibility, payload configuration, and session management.

### Common Problems

| Problem | Possible Cause | Suggested Action |
|----------|----------------|------------------|
| `msfconsole: command not found` | Missing installation or PATH configuration. | Verify installation. |
| Database disconnected | PostgreSQL is not running. | Check PostgreSQL service. |
| Module not found | Incorrect module path or unavailable module. | Search module database. |
| Invalid option | Unsupported or incorrectly configured option. | Review `show options`. |
| Payload incompatible | Platform or architecture mismatch. | Verify payload compatibility. |
| Session not established | Network or configuration issue. | Review module and network settings. |
| Port already in use | Another process is using the port. | Check local port usage. |
| Permission denied | Insufficient permissions. | Review environment permissions. |

### Database Troubleshooting

```bash
# Check PostgreSQL status
sudo systemctl status postgresql

# Start PostgreSQL
sudo systemctl start postgresql

# Check database from Metasploit
msfconsole
```

```text
msf6 > db_status
```

### Module Troubleshooting

```text
# Search module again
msf6 > search <keyword>

# Inspect module
msf6 > info <module_path>

# Review options
msf6 > show options

# Display advanced options
msf6 > show advanced
```

### Best Practices

- Read error messages carefully.
- Verify module compatibility.
- Check database and service status.
- Review configuration before repeating an operation.
- Keep a record of recurring problems and their solutions.

---

# 21. Output & Reporting

Metasploit provides several ways to review and preserve assessment information.

### Common Output Commands

| Command | Description |
|----------|-------------|
| `spool <file>` | Save console output to a file. |
| `spool off` | Stop output logging. |
| `hosts` | Display discovered hosts. |
| `services` | Display discovered services. |
| `vulns` | Display vulnerability records. |
| `creds` | Display credential records. |
| `notes` | Display assessment notes. |
| `loot` | Display collected artifacts. |
| `db_export` | Export supported database information. |

### Spool Example

```text
# Start recording console output
msf6 > spool assessment.log

# Execute assessment commands
msf6 > hosts
msf6 > services
msf6 > vulns

# Stop recording
msf6 > spool off
```

### Database Export

```text
# Display export help
msf6 > db_export -h
```

### Reporting Workflow

```text
Collect Assessment Data
          |
          v
Organize Hosts and Services
          |
          v
Review Findings
          |
          v
Validate Evidence
          |
          v
Export Required Information
          |
          v
Prepare Final Report
```

### Best Practices

- Record assessment activities.
- Protect sensitive output files.
- Remove unnecessary sensitive information from reports.
- Include module names and relevant references.
- Distinguish confirmed vulnerabilities from potential findings.

---

# 22. Common Metasploit Workflows

This section provides concise workflows for frequently performed assessment activities.

### Basic Console Workflow

```text
msfconsole

help

search <keyword>

use <module>

info

show options

back
```

### Service Enumeration Workflow

```text
# Select an SSH scanner
use auxiliary/scanner/ssh/ssh_version

# Review configuration
show options

# Configure authorized target
set RHOSTS 192.168.56.10

# Execute scanner
run
```

### Database Workflow

```text
# Check database
db_status

# Create workspace
workspace -a Lab_Assessment

# Import scan results
db_import scan.xml

# Display hosts
hosts

# Display services
services
```

### Session Workflow

```text
# List sessions
sessions -l

# Interact with a session
sessions -i 1

# Display system information
sysinfo

# Return to console
background

# Close session when finished
sessions -k 1
```

### Resource Script Workflow

```text
# Create a resource script
nano lab-workflow.rc

# Execute resource script
msfconsole -r lab-workflow.rc
```

### Best Practices

- Follow a consistent assessment workflow.
- Keep reconnaissance and validation results organized.
- Verify findings using independent evidence.
- Use separate workspaces for different projects.
- Maintain clear documentation.

---

# 23. Useful Command Combinations

This section collects frequently used command combinations for quick reference.

### Console Management

```text
help
```

```text
version
```

```text
show options
```

```text
show advanced
```

```text
history
```

### Module Search

```text
search ssh
```

```text
search type:auxiliary
```

```text
search type:exploit
```

```text
search platform:windows
```

### Module Configuration

```text
info
```

```text
show options
```

```text
show targets
```

```text
show payloads
```

### Database

```text
db_status
```

```text
workspace
```

```text
hosts
```

```text
services
```

### Session Management

```text
sessions -l
```

```text
sessions -i 1
```

```text
jobs -l
```

### Output

```text
spool assessment.log
```

```text
spool off
```

### MSFVenom

```bash
msfvenom -h
```

```bash
msfvenom -l payloads
```

```bash
msfvenom -l formats
```

```bash
msfvenom -l encoders
```

---

# 24. Command Comparison Matrix

Understanding the differences between Metasploit commands and module categories helps improve workflow efficiency.

### Module Category Comparison

| Category | Main Purpose | Typical Usage |
|----------|--------------|---------------|
| Auxiliary | Information gathering and supporting operations. | Enumeration |
| Exploit | Vulnerability exploitation and validation. | Exploitation |
| Payload | Execution component. | Payload configuration |
| Encoder | Payload encoding. | Encoding |
| NOP | No-operation generation. | Exploit support |
| Evasion | Security control testing. | Controlled assessment |
| Post | Post-session assessment. | Post-exploitation |

### Console Command Comparison

| Command | Function | Context |
|---------|----------|---------|
| `search` | Find modules. | Global |
| `use` | Select module. | Global |
| `info` | Display information. | Global / Module |
| `show options` | Display configuration. | Module |
| `set` | Configure option. | Module |
| `check` | Validate vulnerability where supported. | Module |
| `run` | Execute module. | Module |
| `exploit` | Execute exploit module. | Exploit |
| `sessions` | Manage sessions. | Global |
| `jobs` | Manage background jobs. | Global |
| `workspace` | Manage workspaces. | Global |
| `db_status` | Check database connection. | Global |

### Sessions vs Jobs

| Feature | Sessions | Jobs |
|---------|----------|------|
| Represents | Active communication sessions. | Background tasks. |
| List | `sessions -l` | `jobs -l` |
| Interact | `sessions -i` | `jobs -i` |
| Terminate | `sessions -k` | `jobs -k` |

### Staged vs Inline Payloads

| Feature | Staged | Inline |
|---------|--------|--------|
| Structure | Multiple components. | Single component. |
| Delivery | Stager followed by stage. | Complete payload. |
| Initial Size | Generally smaller. | Generally larger. |
| Dependencies | May require additional delivery. | Depends on payload type. |

### Decision Guide

```text
Need to discover a service?

        |
        v

Use an Auxiliary Module

──────────────────────────

Need to inspect a module?

        |
        v

Use info and show options

──────────────────────────

Need to validate a vulnerability?

        |
        v

Review the relevant Exploit Module
and its check capability

──────────────────────────

Need to manage an active session?

        |
        v

Use sessions

──────────────────────────

Need to inspect assessment data?

        |
        v

Use hosts, services, vulns and notes

──────────────────────────

Need to automate console commands?

        |
        v

Use Resource Scripts
```

### Best Practices

- Choose modules according to the assessment objective.
- Understand the difference between modules, payloads, sessions, and jobs.
- Prefer safe validation methods.
- Keep database records organized.
- Verify command behavior against the installed Framework version.

---

# Final Notes

- This cheat sheet is intended as a quick reference for Metasploit Framework.
- Detailed explanations and guided exercises are available in the Course, Framework, and Labs sections.
- Module availability and behavior may differ between Framework versions.
- Always inspect module documentation before execution.
- Use only systems that you own or have explicit authorization to assess.
- Keep generated payloads, collected data, and assessment logs protected.
- Prefer isolated virtual machines and dedicated lab networks for practical exercises.

---

**Metasploit Master Academy**

Professional Cybersecurity Documentation Series

**Learn. Practice. Understand. Master.**
