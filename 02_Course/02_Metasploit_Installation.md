
# 02 - Metasploit Installation

## 1. Introduction

Before using Metasploit Framework, it is necessary to prepare a suitable operating environment and install the required components.

Metasploit can be installed on several operating systems, including Linux, Windows, and macOS.

Kali Linux is one of the most common environments for running Metasploit because the Framework is available through its package repositories.

This lesson explains how to install Metasploit, configure its database, verify the installation, and troubleshoot common setup problems.

### Learning Objectives

After completing this lesson, you will be able to:

- Understand Metasploit installation methods.
- Identify the required system components.
- Install Metasploit Framework on Kali Linux.
- Install Metasploit using the official Linux installer.
- Understand PostgreSQL integration.
- Initialize the Metasploit database.
- Verify the installation.
- Troubleshoot common installation problems.

---

## 2. System Requirements

Before installing Metasploit, ensure that your environment meets the required system specifications.

### Supported Operating Systems

| Operating System | Installation Method |
|---|---|
| Kali Linux | APT package manager |
| Debian | APT or official installer |
| Ubuntu | Official Metasploit installer |
| Windows | Official Windows installer |
| macOS | Official installer |
| Other Linux Distributions | Supported official installation methods |

### Recommended Environment

| Component | Recommendation |
|---|---|
| Operating System | Kali Linux or Ubuntu |
| Architecture | 64-bit |
| RAM | 4 GB minimum for a basic lab; 8 GB or more recommended |
| Storage | Sufficient free space for Framework dependencies and lab data |
| Processor | Modern x86-64 processor |
| Network | Internet connection for installation and updates |
| Permissions | Administrative privileges |

These are practical learning recommendations, not official minimum system requirements.

### Required Components

| Component | Purpose |
|---|---|
| Ruby | Programming language used by Metasploit. |
| PostgreSQL | Database backend. |
| Git | Source code and version management. |
| Bundler | Ruby dependency management. |
| Metasploit Framework | Main security testing platform. |
| msfconsole | Interactive Framework interface. |
| MSFVenom | Payload generation utility. |

### Important Note

The official installer and distribution packages handle many dependencies automatically.

Manual dependency installation is generally unnecessary when using a supported package or installer.

---

## 3. Installation Methods

There are several ways to install Metasploit Framework.

### Method Comparison

| Method | Advantages | Recommended For |
|---|---|---|
| Kali APT | Simple package management and system integration. | Kali Linux users |
| Official Linux Installer | Provides a self-contained installation. | Ubuntu and supported Linux systems |
| Windows Installer | Native Windows installation. | Windows users |
| macOS Installer | Native macOS installation. | macOS users |
| Source Installation | Provides access to development components. | Developers and contributors |

### Recommended Approach

For this academy, Kali Linux installation through APT will be the primary method.

Other installation methods are included for users working on different operating systems.

---

## 4. Installing Metasploit on Kali Linux

Kali Linux provides Metasploit Framework through its official package repositories.

Depending on the Kali installation, Metasploit may already be installed.

### Step 1: Update Package Lists

```bash
sudo apt update
```

This command refreshes the local package index.

### Step 2: Upgrade Installed Packages

```bash
sudo apt upgrade
```

This installs available package updates.

### Step 3: Install Metasploit Framework

```bash
sudo apt install metasploit-framework
```

APT resolves and installs the required package dependencies.

### Step 4: Verify Installation

```bash
msfconsole --version
```

You can also check:

```bash
msfvenom --help
```

### Step 5: Launch Metasploit

```bash
msfconsole
```

To launch without the startup banner:

```bash
msfconsole -q
```

### Installation Workflow

```text
Update Package Lists
        |
        v
Upgrade System Packages
        |
        v
Install Metasploit Framework
        |
        v
Verify Installation
        |
        v
Launch Msfconsole
        |
        v
Initialize Database
```

### Best Practices

- Use official Kali repositories.
- Keep the package manager updated.
- Avoid installing multiple conflicting Metasploit versions.
- Verify the installation before configuring the database.

---

## 5. Installing Metasploit on Ubuntu and Other Supported Linux Systems

Metasploit provides an official Linux installer that handles the installation of the Framework and its required dependencies.

### Step 1: Download the Official Installer

```bash
curl -fsSL \
https://raw.githubusercontent.com/rapid7/metasploit-omnibus/master/config/templates/metasploit-framework-wrappers/msfinstall \
-o msfinstall
```

### Step 2: Make the Installer Executable

```bash
chmod 755 msfinstall
```

### Step 3: Execute the Installer

```bash
sudo ./msfinstall
```

Follow the installation output and wait for the process to complete.

### Step 4: Launch Metasploit

```bash
msfconsole
```

### Step 5: Verify Installation

```bash
msfconsole --version
```

### Important Notes

- Download installation scripts only from trusted official sources.
- Review installation scripts before executing them.
- Use administrator privileges when required.
- Follow the official installation documentation for supported distributions.

---

## 6. Installing Metasploit on Windows

Metasploit provides a Windows installer for supported Windows environments.

### Installation Steps

1. Visit the official Rapid7 download page.
2. Download the Windows installer.
3. Verify that the installer comes from the official source.
4. Run the installer with the required permissions.
5. Follow the installation wizard.
6. Complete the installation.
7. Open a command prompt or the installed Metasploit environment.
8. Launch the Framework console.

### Launching Metasploit

Depending on the installed package and environment:

```cmd
msfconsole.bat
```

### Verification

```cmd
msfconsole.bat --version
```

### Important Notes

- Follow the current installer instructions.
- Keep the installation directory protected.
- Do not disable security controls globally to install Metasploit.
- Use an isolated testing environment.

---

## 7. Understanding PostgreSQL Integration

Metasploit can use PostgreSQL as its database backend.

The database helps organize information collected during security assessments.

Without database integration, some Framework functionality remains available, but database-dependent workflows will be limited.

### Why Does Metasploit Use PostgreSQL?

PostgreSQL stores structured assessment information.

| Data Type | Description |
|---|---|
| Hosts | Discovered target systems. |
| Services | Identified network services. |
| Vulnerabilities | Recorded vulnerability information. |
| Credentials | Stored assessment credentials. |
| Notes | Additional assessment information. |
| Loot | Collected assessment artifacts. |

### Database Architecture

```text
+---------------------------+
|   Metasploit Framework    |
|                           |
|       Msfconsole          |
+-------------+-------------+
              |
              |
              v
+---------------------------+
|   Database Integration    |
+-------------+-------------+
              |
              |
              v
+---------------------------+
|       PostgreSQL          |
|                           |
|  Hosts                    |
|  Services                 |
|  Vulnerabilities          |
|  Credentials              |
|  Notes                    |
|  Loot                     |
+---------------------------+
```

### PostgreSQL vs Metasploit Database

| Component | Responsibility |
|---|---|
| PostgreSQL | Database management system. |
| Metasploit Database | Assessment data stored for Framework use. |
| msfdb | Utility for managing Metasploit database setup and services. |
| db_status | Console command for checking database connectivity. |

### Important Note

PostgreSQL and Metasploit are separate components.

Installing Metasploit does not necessarily mean that its database has already been initialized or connected.

---

## 8. Initializing the Metasploit Database

On Kali Linux, database initialization is commonly performed through the `msfdb` utility.

### Step 1: Initialize the Database

```bash
sudo msfdb init
```

This operation initializes the Metasploit database and prepares the required configuration.

### Step 2: Check Database Status

```bash
sudo msfdb status
```

### Step 3: Launch Metasploit

```bash
msfconsole
```

### Step 4: Verify Database Connectivity

Inside the console:

```text
msf6 > db_status
```

### Expected Result

```text
[*] Connected to msf. Connection type: postgresql.
```

The exact output may vary between Framework versions.

### Database Initialization Workflow

```text
Install Metasploit
        |
        v
Initialize PostgreSQL
        |
        v
Create Metasploit Database
        |
        v
Prepare Database Configuration
        |
        v
Launch Msfconsole
        |
        v
Run db_status
        |
        v
Verify Connection
```

### Important Notes

- Run initialization when required, generally during initial setup.
- Do not repeatedly reinitialize a working database.
- Database initialization and database connectivity are separate operations.
- Protect the database configuration and stored assessment information.

---

## 9. Managing the Metasploit Database

The `msfdb` utility provides commands for managing the database lifecycle.

### Common Commands

| Command | Description |
|---|---|
| `msfdb init` | Initialize the database. |
| `msfdb start` | Start the database service. |
| `msfdb stop` | Stop the database service. |
| `msfdb status` | Display database status. |
| `msfdb run` | Start the database and launch Metasploit. |
| `msfdb reinit` | Delete and recreate the Metasploit database configuration and data. |
| `msfdb delete` | Delete the Metasploit database and stop using it. |

### Starting the Database

```bash
sudo msfdb start
```

### Checking the Status

```bash
sudo msfdb status
```

### Stopping the Database

```bash
sudo msfdb stop
```

### Launching Metasploit with Database Startup

```bash
sudo msfdb run
```

### Warning: Destructive Commands

The following commands can destroy stored database information:

```bash
sudo msfdb reinit
```

```bash
sudo msfdb delete
```

Do not use these commands as routine troubleshooting steps.

Back up important assessment information before performing destructive database operations.

---

## 10. PostgreSQL Service Management

PostgreSQL can also be managed through the Linux service manager.

### Check PostgreSQL Status

```bash
sudo systemctl status postgresql
```

### Start PostgreSQL

```bash
sudo systemctl start postgresql
```

### Stop PostgreSQL

```bash
sudo systemctl stop postgresql
```

### Restart PostgreSQL

```bash
sudo systemctl restart postgresql
```

### Enable PostgreSQL at Boot

```bash
sudo systemctl enable postgresql
```

### Disable PostgreSQL at Boot

```bash
sudo systemctl disable postgresql
```

### Common Service Commands

| Command | Purpose |
|---|---|
| `systemctl status postgresql` | Check service status. |
| `systemctl start postgresql` | Start PostgreSQL. |
| `systemctl stop postgresql` | Stop PostgreSQL. |
| `systemctl restart postgresql` | Restart PostgreSQL. |
| `systemctl enable postgresql` | Enable automatic startup. |
| `systemctl disable postgresql` | Disable automatic startup. |

### Important Note

Kali Linux does not automatically start every network service at boot.

PostgreSQL may need to be started and initialized manually.

---

## 11. Verifying the Installation

After installing Metasploit and configuring PostgreSQL, verify that all important components are available.

### 11.1 Check Metasploit Version

```bash
msfconsole --version
```

### 11.2 Check MSFVenom

```bash
msfvenom --help
```

### 11.3 Check Msfconsole

```bash
msfconsole -q
```

### 11.4 Check Database Connection

```text
msf6 > db_status
```

### 11.5 Check Available Commands

```text
msf6 > help
```

### 11.6 Check Module Search

```text
msf6 > search type:auxiliary
```

### Verification Checklist

| Component | Verification | Expected Result |
|---|---|---|
| Metasploit | `msfconsole --version` | Version information. |
| MSFVenom | `msfvenom --help` | Help information. |
| Msfconsole | `msfconsole` | Interactive console. |
| PostgreSQL | `systemctl status postgresql` | Active service when running. |
| Metasploit Database | `db_status` | Connected database. |
| Module Search | `search type:auxiliary` | Matching module results. |

### Successful Installation

A correctly configured environment should provide:

- A working Metasploit Framework installation.
- A functional Msfconsole interface.
- An available MSFVenom utility.
- A running PostgreSQL service when database functionality is required.
- A successful database connection.

---

## 12. Working with Metasploit in WSL

Windows Subsystem for Linux (WSL) allows Linux distributions to run within Windows.

Metasploit can be installed inside a supported WSL Linux distribution.

### Important Components

| Component | Purpose |
|---|---|
| Windows | Host operating system. |
| WSL | Linux compatibility environment. |
| Ubuntu | Linux distribution running inside WSL. |
| Metasploit | Security testing framework. |
| PostgreSQL | Database backend. |

### Installation

Inside the WSL Ubuntu terminal:

```bash
sudo apt update
```

Follow the official Linux installer procedure described earlier in this lesson.

### Verify WSL Environment

```bash
uname -a
```

### Verify Metasploit

```bash
msfconsole --version
```

### Database Initialization

```bash
sudo msfdb init
```

### Important WSL Considerations

- WSL networking differs from a traditional virtual machine network.
- Network interfaces and addresses may differ between Windows and Linux.
- Some network testing capabilities depend on the WSL version and networking configuration.
- PostgreSQL must be configured and running inside the appropriate environment.
- For isolated multi-machine penetration testing labs, dedicated virtual machines may provide a more predictable network environment.

### WSL Workflow

```text
Windows Host
     |
     v
WSL Ubuntu
     |
     v
Metasploit Installation
     |
     v
PostgreSQL Configuration
     |
     v
Msfconsole
     |
     v
Database Verification
```

---

## 13. Updating Metasploit

Keeping Metasploit updated is important for accessing new modules, improvements, and compatibility fixes.

The update method depends on the installation method.

### Kali Linux

```bash
sudo apt update
```

```bash
sudo apt install --only-upgrade metasploit-framework
```

Alternatively, update the installed packages:

```bash
sudo apt upgrade
```

### Official Linux Installer

Follow the current update instructions provided by Rapid7 for the official installer.

### Check Installed Version

```bash
msfconsole --version
```

### Update Considerations

- Use the same installation method for updates.
- Review package changes before upgrading.
- Back up important assessment data.
- Verify module compatibility after updates.
- Avoid mixing package-managed and manually installed versions.

### Important Note

On Kali Linux, `msfupdate` is not the supported package update method.

Use APT to update the distribution-managed Framework package.

---

## 14. Installation Troubleshooting

Installation problems may occur because of package conflicts, missing dependencies, database configuration issues, or service failures.

### Common Problems

| Problem | Possible Cause | Suggested Solution |
|---|---|---|
| `msfconsole: command not found` | Framework not installed or executable not in PATH. | Verify installation and PATH. |
| `msfvenom: command not found` | Missing package or incorrect installation. | Verify Metasploit package. |
| Database disconnected | PostgreSQL not running. | Start PostgreSQL and check database setup. |
| `msfdb: command not found` | Incomplete installation or unavailable utility. | Verify package installation. |
| PostgreSQL service inactive | Database service stopped. | Start PostgreSQL. |
| Package installation fails | Repository or dependency issue. | Review APT output and package sources. |
| Database initialization fails | Existing configuration or PostgreSQL issue. | Inspect service and database logs. |
| Permission denied | Insufficient privileges. | Use appropriate administrative permissions. |

### Problem 1: Msfconsole Not Found

Check whether Metasploit is installed:

```bash
dpkg -l metasploit-framework
```

If the package is missing:

```bash
sudo apt update
sudo apt install metasploit-framework
```

### Problem 2: PostgreSQL Is Not Running

Check the service:

```bash
sudo systemctl status postgresql
```

Start it:

```bash
sudo systemctl start postgresql
```

Check again:

```bash
sudo systemctl status postgresql
```

### Problem 3: Database Is Not Connected

Check the Metasploit database status:

```bash
sudo msfdb status
```

If the database has not been initialized:

```bash
sudo msfdb init
```

Launch Metasploit again:

```bash
msfconsole
```

Verify:

```text
msf6 > db_status
```

### Problem 4: Package Installation Errors

Update the package index:

```bash
sudo apt update
```

Inspect available package information:

```bash
apt policy metasploit-framework
```

Review dependency errors before attempting additional installation or repair commands.

### Problem 5: PostgreSQL Service Errors

Inspect the service logs:

```bash
sudo journalctl -u postgresql --no-pager -n 50
```

Use the error messages to identify the underlying problem.

### Troubleshooting Workflow

```text
Identify the Error
        |
        v
Inspect Error Message
        |
        v
Check Installation
        |
        v
Check Dependencies
        |
        v
Check PostgreSQL
        |
        v
Inspect Database Status
        |
        v
Apply Appropriate Fix
        |
        v
Verify Again
```

### Best Practices

- Read the complete error message.
- Avoid destructive repair commands without understanding their impact.
- Check service logs before changing configuration.
- Keep backups of important assessment data.
- Verify the system after every repair operation.

---

## 15. Installation Security Best Practices

A properly installed Framework should also be maintained securely.

### Security Recommendations

| Practice | Description |
|---|---|
| Trusted Sources | Download software from official sources. |
| Regular Updates | Keep Framework and dependencies updated. |
| Least Privilege | Avoid unnecessary root-level execution. |
| Database Protection | Protect stored assessment information. |
| Network Isolation | Use dedicated lab networks. |
| Backup | Preserve important assessment records. |
| Access Control | Restrict access to the testing environment. |
| Verification | Confirm installation integrity and functionality. |

### Lab Security

- Use virtual machines for practical exercises.
- Keep intentionally vulnerable systems isolated.
- Avoid exposing vulnerable targets to public networks.
- Use test accounts rather than real user credentials.
- Keep generated files inside the lab environment.
- Take snapshots before conducting practical exercises.

---

## 16. Practical Installation Lab

This lab guides the learner through preparing a basic Metasploit environment on Kali Linux.

### Lab Objectives

- Install Metasploit Framework.
- Verify the installation.
- Initialize PostgreSQL integration.
- Launch Msfconsole.
- Verify database connectivity.

### Lab Environment

| Component | Configuration |
|---|---|
| Operating System | Kali Linux |
| Framework | Metasploit Framework |
| Database | PostgreSQL |
| Interface | Msfconsole |
| Network | Isolated lab environment |

### Exercise 1: Update the System

```bash
sudo apt update
```

**Expected Result:**

The package index is updated successfully.

### Exercise 2: Install Metasploit

```bash
sudo apt install metasploit-framework
```

**Expected Result:**

The Metasploit package and required dependencies are installed.

### Exercise 3: Verify the Installation

```bash
msfconsole --version
```

**Expected Result:**

The installed Framework version is displayed.

### Exercise 4: Initialize the Database

```bash
sudo msfdb init
```

**Expected Result:**

The database initialization process completes successfully.

### Exercise 5: Launch Msfconsole

```bash
msfconsole -q
```

**Expected Result:**

The Metasploit interactive console opens.

### Exercise 6: Verify Database Connectivity

```text
msf6 > db_status
```

**Expected Result:**

The console reports a successful PostgreSQL connection.

### Exercise 7: Inspect Available Modules

```text
msf6 > search type:auxiliary
```

**Expected Result:**

The console displays matching auxiliary modules.

### Exercise 8: Exit the Console

```text
msf6 > exit
```

**Expected Result:**

The Metasploit console closes.

---

## 17. Knowledge Check

Answer these questions before continuing.

1. What is the primary package manager used by Kali Linux?
2. Which command installs Metasploit Framework through APT?
3. What is the purpose of PostgreSQL?
4. What does `msfdb init` do?
5. Which command verifies the installed Metasploit version?
6. How can you check PostgreSQL service status?
7. What is the purpose of `db_status`?
8. What is the difference between PostgreSQL and Metasploit Framework?
9. Why should destructive database commands be used carefully?
10. What are the advantages of an isolated lab environment?
11. How can Metasploit be installed on Ubuntu?
12. Why can WSL networking behave differently from a traditional virtual machine?

---

## 18. Lesson Summary

In this lesson, you learned how to prepare a Metasploit environment and install the Framework.

### Key Takeaways

- Metasploit supports multiple operating systems.
- Kali Linux provides a convenient APT-based installation method.
- The official Rapid7 installer supports other Linux environments.
- PostgreSQL provides database functionality.
- `msfdb init` initializes the Metasploit database.
- `db_status` verifies database connectivity.
- `msfconsole` is the primary interactive interface.
- `msfvenom` is the standalone payload generation utility.
- Database and installation errors should be diagnosed carefully.
- Isolated lab environments are essential for safe practical training.

---

## 19. Next Lesson

Continue with:

**03 - Metasploit Architecture**

In the next lesson, you will learn:

- Framework architecture.
- Core Framework components.
- Module loading and organization.
- Exploit and payload relationships.
- Msfconsole architecture.
- Database integration.
- Session architecture.
- How different components work together.

---

**Metasploit Master Academy**

*Learn. Practice. Understand. Master.*

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>