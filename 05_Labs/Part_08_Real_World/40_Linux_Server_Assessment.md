
# Lab 40 — Linux Server Assessment

## Overview

Linux servers are widely used for web hosting, application infrastructure, databases, cloud environments, and enterprise services.

A Linux Server Assessment evaluates the security configuration, exposed services, access controls, patch status, and monitoring capabilities of a Linux-based system.

This laboratory introduces a structured methodology for assessing Linux server security through authorized configuration reviews, service inventory, account policy analysis, network exposure assessment, and defensive validation.

**Safety boundary:** All activities must remain within explicitly authorized systems. This laboratory focuses on configuration review and defensive assessment. It does not include unauthorized access, credential attacks, privilege escalation, persistence, or security-control bypasses.

## Learning Objectives

By the end of this laboratory, you should be able to:

- Explain the purpose of a Linux Server Assessment.
- Identify Linux distributions and system information.
- Review users, groups, and account permissions.
- Evaluate SSH security configuration.
- Identify running services and listening ports.
- Understand Linux firewall configurations.
- Review patch management and package information.
- Examine Linux system logs.
- Understand how Metasploit supports service identification.
- Prepare a structured Linux Server Assessment report.

## 1. Understanding Linux Server Assessments

A Linux Server Assessment evaluates the security posture of a Linux-based system.

Common assessment areas include:

- Distribution and kernel version.
- Installed packages.
- Running services.
- Network interfaces and listening ports.
- User and group management.
- File and directory permissions.
- SSH configuration.
- Firewall rules.
- Security updates.
- System logging.
- Mandatory access control.
- Backup and recovery procedures.

### 1.1 Common Linux Server Distributions

| Distribution | Common use |
|---|---|
| Ubuntu Server | Web hosting, cloud, application infrastructure |
| Debian | Stable server environments |
| Red Hat Enterprise Linux | Enterprise infrastructure |
| Rocky Linux | Enterprise-compatible server environments |
| AlmaLinux | Enterprise-compatible server environments |
| SUSE Linux Enterprise Server | Enterprise and specialized workloads |
| Oracle Linux | Enterprise infrastructure |
| Amazon Linux | AWS-based workloads |

Different distributions may use different package managers, security defaults, service configurations, and support lifecycles.

### 1.2 Assessment Objectives

1. Identify the Linux distribution and version.
2. Review system configuration.
3. Identify running network services.
4. Review user and group permissions.
5. Assess SSH security.
6. Review firewall configuration.
7. Identify missing security updates.
8. Evaluate logging and monitoring.
9. Identify unnecessary services.
10. Document findings and remediation recommendations.

## 2. Scope and Authorization

Before beginning an assessment, identify the systems and activities covered by written authorization.

### 2.1 Scope Definition

| Field | Description |
|---|---|
| Assessment ID | Unique assessment identifier |
| Organization | Organization requesting the assessment |
| Hostname | Approved Linux server hostname |
| IP address | Approved server address |
| Distribution | Linux distribution |
| Server role | Primary business function |
| System owner | Responsible team |
| Assessment window | Approved assessment period |
| Permitted activities | Explicitly approved activities |
| Excluded systems | Systems outside the assessment |
| Emergency contact | Responsible escalation contact |

### 2.2 Rules of Engagement

The Rules of Engagement should define:

- Written authorization.
- Approved target systems.
- Permitted information-gathering activities.
- Assessment schedule.
- Prohibited activities.
- Data-handling requirements.
- Evidence retention.
- Change-management restrictions.
- Incident escalation procedures.
- Stop conditions.

Do not expand the assessment to other hosts or network segments without authorization.

### 2.3 Authorization Checklist

- [ ] Written authorization obtained.
- [ ] Approved Linux systems identified.
- [ ] Excluded systems documented.
- [ ] Assessment window confirmed.
- [ ] Permitted activities documented.
- [ ] Prohibited activities documented.
- [ ] System owner identified.
- [ ] Emergency contact recorded.
- [ ] Evidence-handling requirements reviewed.

## 3. Linux System Information

A reliable system inventory is the foundation of a Linux security assessment.

### 3.1 Distribution Identification

The following command displays distribution information:

```bash
cat /etc/os-release
```

Kernel information can be reviewed using:

```bash
uname -a
```

Hostname information:

```bash
hostnamectl
```

System architecture:

```bash
uname -m
```

### 3.2 System Inventory

| Information | Assessment purpose |
|---|---|
| Distribution | Identifies operating-system family |
| Distribution version | Supports lifecycle assessment |
| Kernel version | Helps evaluate kernel update status |
| Architecture | Identifies system architecture |
| Hostname | Identifies the asset |
| Uptime | Provides operational context |
| Installed packages | Supports software inventory |
| Running services | Identifies active components |
| Network interfaces | Documents connectivity |
| System owner | Establishes accountability |

### 3.3 Inventory Template

| Field | Recorded value |
|---|---|
| Hostname | |
| IP address | |
| Distribution | |
| Distribution version | |
| Kernel version | |
| Architecture | |
| Server role | |
| System owner | |
| Business criticality | |
| Last inventory review | |

Use `Not assessed` where information is unavailable.

## 4. User and Group Management

Linux uses users and groups to control access to system resources.

An assessment should establish whether accounts and permissions follow the principle of least privilege.

### 4.1 User Information

The local account database is represented by:

```text
/etc/passwd
```

Account information can be reviewed using:

```bash
getent passwd
```

Group information can be reviewed using:

```bash
getent group
```

The current user's identity and group memberships can be displayed with:

```bash
id
```

### 4.2 Important Account Categories

| Account category | Purpose |
|---|---|
| Root | Primary administrative identity |
| Standard user | Performs ordinary tasks |
| System account | Supports operating-system services |
| Service account | Runs an application or service |
| Administrative user | Performs approved administration |

### 4.3 Account Review Questions

- Are user accounts assigned to identifiable owners?
- Are inactive accounts reviewed?
- Are unnecessary accounts disabled through an approved process?
- Are administrative privileges limited?
- Are service accounts documented?
- Are group memberships periodically reviewed?
- Are account lifecycle procedures documented?

### 4.4 Privilege Review

The `sudo` mechanism allows approved users to perform administrative operations.

Review the organization's sudo policy through approved configuration-management procedures.

The configuration is commonly associated with:

```text
/etc/sudoers
/etc/sudoers.d/
```

Do not modify these files during an assessment unless separately authorized.

### 4.5 Account Review Table

| Account | Category | Owner | Administrative access | Review result |
|---|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |

Do not collect password hashes or attempt to recover account credentials.

## 5. File System Permissions

Linux permissions determine which users and groups can access files and directories.

### 5.1 Permission Categories

| Permission | File meaning | Directory meaning |
|---|---|---|
| Read (`r`) | Read file contents | List directory contents |
| Write (`w`) | Modify file contents | Create or remove directory entries |
| Execute (`x`) | Execute a file | Traverse a directory |

Permissions are assigned to:

- Owner.
- Group.
- Others.

### 5.2 Permission Review

The following command displays file and directory metadata:

```bash
ls -lah
```

For a specific directory:

```bash
ls -ld /var/log
```

The `stat` command displays detailed metadata:

```bash
stat /var/log
```

### 5.3 Important Review Areas

- Ownership of application files.
- Permissions on configuration files.
- Access to log directories.
- Permissions on backup directories.
- Writable application directories.
- Sensitive file access.
- Service account ownership.

### 5.4 Permission Assessment Table

| Path | Owner | Group | Permissions | Assessment |
|---|---|---|---|---|
| `/etc` | | | | |
| `/var/log` | | | | |
| `/var/www` | | | | |
| Application directory | | | | |
| Backup directory | | | | |

These paths are examples. Actual locations vary by distribution and application.

## 6. SSH Security Assessment

Secure Shell (SSH) provides encrypted remote access and administration.

SSH commonly uses TCP port 22, although deployments may use a different port.

### 6.1 SSH Configuration

The main OpenSSH server configuration file is commonly:

```text
/etc/ssh/sshd_config
```

Configuration may also be included from additional files under:

```text
/etc/ssh/sshd_config.d/
```

### 6.2 Important Configuration Areas

| Setting | Assessment purpose |
|---|---|
| `Port` | Identifies configured listening port |
| `PermitRootLogin` | Reviews direct root login policy |
| `PasswordAuthentication` | Reviews password-based authentication policy |
| `PubkeyAuthentication` | Reviews public-key authentication |
| `AllowUsers` | Restricts permitted user accounts |
| `AllowGroups` | Restricts permitted groups |
| `MaxAuthTries` | Defines authentication attempt limits |
| `X11Forwarding` | Reviews X11 forwarding policy |
| `ClientAliveInterval` | Defines connection activity checks |

Actual configuration behavior may depend on included files, distribution defaults, and the effective SSH daemon configuration.

### 6.3 Effective Configuration Review

Where authorized, the effective SSH configuration can be inspected with:

```bash
sshd -T
```

This displays evaluated configuration values.

Do not change authentication settings during the assessment.

### 6.4 SSH Review Questions

1. Is SSH required?
2. Is administrative access restricted?
3. Is direct root login appropriately controlled?
4. Are approved authentication methods documented?
5. Are access restrictions configured?
6. Are connection events logged?
7. Is the SSH implementation maintained?
8. Are unused forwarding features disabled where appropriate?

### 6.5 SSH Assessment Table

| Review area | Observed configuration | Assessment |
|---|---|---|
| SSH service | | |
| Listening port | | |
| Root login policy | | |
| Password authentication | | |
| Public-key authentication | | |
| User restrictions | | |
| Logging | | |
| Software version | | |

## 7. Running Services and Network Exposure

Linux servers provide network functionality through running services.

An assessment should identify which services are active and whether their exposure is appropriate.

### 7.1 Service Inventory

Systemd-based systems can display service information using:

```bash
systemctl list-units --type=service
```

To inspect a specific service:

```bash
systemctl status ssh
```

The service name may differ by distribution.

### 7.2 Listening Ports

The following command displays listening TCP and UDP sockets:

```bash
ss -tuln
```

To include process information where permissions allow:

```bash
ss -tulnp
```

### 7.3 Common Linux Server Services

| Service | Common port | Assessment consideration |
|---|---:|---|
| SSH | 22 | Remote administration |
| DNS | 53 | Name resolution |
| HTTP | 80 | Web traffic |
| HTTPS | 443 | Encrypted web traffic |
| SMTP | 25 | Mail transfer |
| FTP | 21 | File transfer |
| SMB | 445 | File sharing |
| NFS | 2049 | Network file sharing |
| MySQL | 3306 | Database service |
| PostgreSQL | 5432 | Database service |
| Redis | 6379 | In-memory data service |

Port assignments are conventional and may differ in individual environments.

### 7.4 Service Review Questions

- Is the service required?
- Is the service exposed to the intended network?
- Is authentication appropriately configured?
- Is encryption required?
- Is the software supported?
- Is the service monitored?
- Is service ownership documented?

### 7.5 Service Inventory Table

| Service | Port | Listening interface | Required | Assessment |
|---|---:|---|---|---|
| SSH | | | | |
| Web server | | | | |
| Database | | | | |
| DNS | | | | |
| Other | | | | |

## 8. Linux Firewall Assessment

Linux systems may use different firewall management technologies.

Common examples include:

- nftables.
- iptables.
- UFW.
- firewalld.

### 8.1 UFW Review

On systems using UFW, the following command displays firewall status:

```bash
sudo ufw status verbose
```

### 8.2 firewalld Review

On systems using firewalld:

```bash
sudo firewall-cmd --state
```

To display active zones:

```bash
sudo firewall-cmd --get-active-zones
```

### 8.3 nftables Review

On systems using nftables:

```bash
sudo nft list ruleset
```

These are configuration inspection commands. Their availability depends on the distribution and installed firewall tools.

### 8.4 Firewall Review Areas

- Firewall enabled status.
- Default inbound policy.
- Default outbound policy.
- Permitted services.
- Permitted source networks.
- Interface-to-zone assignments.
- Logging configuration.
- Rule ownership.
- Change-management records.

### 8.5 Firewall Assessment Table

| Control | Observed state | Assessment |
|---|---|---|
| Firewall technology | | |
| Firewall enabled | | |
| Default inbound policy | | |
| SSH restrictions | | |
| Web service restrictions | | |
| Database restrictions | | |
| Logging | | |

Do not disable firewall rules or change network access during this assessment.

## 9. Package Management and Patch Assessment

Linux distributions use package managers to install and maintain software.

### 9.1 Common Package Managers

| Distribution family | Package manager |
|---|---|
| Debian | APT |
| Ubuntu | APT |
| RHEL | DNF |
| Rocky Linux | DNF |
| AlmaLinux | DNF |
| SUSE | Zypper |
| Alpine Linux | APK |

### 9.2 Package Inventory

On Debian-based distributions:

```bash
dpkg -l
```

On RPM-based distributions:

```bash
rpm -qa
```

These commands provide installed package inventories.

### 9.3 Patch Assessment Areas

Review:

- Distribution support lifecycle.
- Installed kernel version.
- Installed security updates.
- Package update policy.
- Repository configuration.
- Update deployment frequency.
- Reboot requirements.
- Maintenance windows.
- Rollback procedures.

### 9.4 Patch Review Questions

1. Is the distribution supported?
2. Are security updates applied consistently?
3. Is the installed kernel supported?
4. Are application packages maintained?
5. Are update records available?
6. Are pending reboots tracked?
7. Is there a documented emergency patch process?

### 9.5 Patch Assessment Table

| Field | Recorded value |
|---|---|
| Distribution | |
| Version | |
| Kernel | |
| Package manager | |
| Latest approved update | |
| Update policy | |
| Support status | |
| Pending reboot | |
| Assessment result | |

An installed package inventory alone does not establish complete vulnerability status. Correlate findings with distribution security advisories and package-specific update information.

## 10. Mandatory Access Control

Mandatory Access Control (MAC) systems provide additional restrictions beyond traditional Unix permissions.

Common Linux security mechanisms include:

- SELinux.
- AppArmor.

### 10.1 SELinux

SELinux applies security policies to processes and resources.

On systems using SELinux, status can be reviewed with:

```bash
getenforce
```

A more detailed status report may be available through:

```bash
sestatus
```

### 10.2 AppArmor

On systems using AppArmor:

```bash
sudo aa-status
```

This can display loaded profiles and their status.

### 10.3 Assessment Considerations

- Is the mechanism enabled?
- Are policies maintained?
- Are application profiles available?
- Are policy violations monitored?
- Are exceptions documented?
- Are enforcement decisions reviewed?

Do not disable MAC mechanisms to make applications work during an assessment.

## 11. Logging and Monitoring

Linux logs provide evidence of system and application activity.

### 11.1 Common Log Locations

| Location | General purpose |
|---|---|
| `/var/log/syslog` | General system messages on some distributions |
| `/var/log/messages` | General system messages on some distributions |
| `/var/log/auth.log` | Authentication-related messages on some distributions |
| `/var/log/secure` | Security and authentication messages on some distributions |
| `/var/log/kern.log` | Kernel messages on some distributions |
| `/var/log/audit/` | Audit subsystem logs where configured |

Log locations vary by distribution and logging configuration.

### 11.2 systemd Journal

On systems using systemd, journal information can be reviewed using:

```bash
journalctl --list-boots
```

To review recent entries:

```bash
journalctl -n 50
```

To review a particular service:

```bash
journalctl -u ssh
```

The service name may vary.

### 11.3 Monitoring Areas

Review whether the organization monitors:

- Successful and failed authentication.
- Administrative activity.
- User and group changes.
- SSH configuration changes.
- Service installation and modification.
- Firewall changes.
- Kernel and system events.
- Application errors.
- Security policy violations.

### 11.4 Logging Quality

Assess:

- Whether important events are collected.
- Whether timestamps are synchronized.
- Whether logs are centrally forwarded.
- Whether retention requirements are met.
- Whether log access is restricted.
- Whether security alerts are investigated.

## 12. Backup and Recovery Assessment

A server security assessment should also consider the ability to recover from incidents.

### 12.1 Backup Review Areas

- Backup frequency.
- Backup scope.
- Backup encryption.
- Backup access controls.
- Off-site or isolated backup copies.
- Retention policy.
- Restoration testing.
- Recovery objectives.
- Backup monitoring.

### 12.2 Recovery Assessment Table

| Control | Evidence | Assessment |
|---|---|---|
| Backup schedule | | |
| Backup encryption | | |
| Access restrictions | | |
| Off-site or isolated copies | | |
| Retention policy | | |
| Restoration tests | | |
| Recovery documentation | | |

The existence of backup files does not prove that restoration will succeed. Recovery should be validated through approved restoration tests.

## 13. Metasploit and Linux Server Assessment

Metasploit provides auxiliary modules that can support authorized service identification.

The Framework can help an assessor understand exposed services and their available metadata.

### 13.1 Example Auxiliary Modules

| Module | General purpose |
|---|---|
| `auxiliary/scanner/ssh/ssh_version` | SSH service version identification |
| `auxiliary/scanner/http/http_version` | HTTP service version identification |
| `auxiliary/scanner/ftp/ftp_version` | FTP service version identification |
| `auxiliary/scanner/portscan/tcp` | TCP port discovery |

Module availability and behavior may vary by Framework version.

### 13.2 Safe Module Inspection

Use Msfconsole to inspect module metadata:

```text
search type:auxiliary platform:linux
```

```text
info auxiliary/scanner/ssh/ssh_version
```

```text
show options
```

These commands support module understanding and configuration review.

No module needs to be executed for this laboratory.

### 13.3 Module Review Checklist

- [ ] Module purpose understood.
- [ ] Supported platform identified.
- [ ] Required options reviewed.
- [ ] Operational impact considered.
- [ ] Assessment scope verified.
- [ ] Authorization confirmed.

## 14. Common Linux Server Security Weaknesses

| Observation | Potential risk | Recommended review |
|---|---|---|
| Unsupported distribution | Missing security updates | Upgrade planning |
| Excessive administrative privileges | Increased impact of account compromise | Review sudo policy |
| Unrestricted SSH access | Excessive remote access | Restrict approved sources and identities |
| Unnecessary services | Increased attack surface | Service inventory and ownership review |
| Weak file permissions | Unauthorized data access or modification | Review ownership and permissions |
| Inadequate firewall restrictions | Unnecessary network exposure | Review firewall policy |
| Missing security logs | Reduced investigation capability | Improve logging and central collection |
| Unmaintained packages | Known vulnerabilities may remain | Review package updates |
| Disabled MAC controls | Reduced defense in depth | Review SELinux or AppArmor policy |
| Unverified backups | Recovery failure | Perform approved restoration testing |

Each observation must be supported by evidence before being classified as a finding.

## 15. Practical Exercise — Linux Server Assessment

This exercise uses a fictional Linux server environment.

No exploitation, credential attacks, privilege escalation, or unauthorized remote access is required.

### Scenario

An organization has authorized a configuration review of a Linux web server.

The fictional inventory is:

| Field | Recorded value |
|---|---|
| Asset ID | LNX-001 |
| Hostname | WEB-LAB-01 |
| Distribution | Ubuntu Server |
| Server role | Web server |
| SSH | Enabled |
| HTTP | Enabled |
| HTTPS | Enabled |
| Firewall | Enabled |
| SELinux/AppArmor | Requires review |
| Patch status | Requires review |
| System owner | Not recorded |

These values are fictional.

### Exercise A: System Inventory

Identify:

1. Which system information is missing?
2. Why is distribution support status important?
3. Which installed packages should be included in the inventory?
4. Who should confirm the server's business owner?
5. Which evidence sources should be recorded?

### Exercise B: Account and Permission Review

Prepare a review checklist covering:

- Standard user accounts.
- Administrative accounts.
- Service accounts.
- Group memberships.
- Sudo permissions.
- Application directory ownership.
- Configuration file permissions.
- Log directory access.

Do not collect credentials or modify account permissions.

### Exercise C: SSH Review

Document:

- Whether SSH is required.
- Approved source networks.
- Root login policy.
- Authentication policy.
- User restrictions.
- Logging coverage.
- Software maintenance status.

Do not attempt to establish an unauthorized remote session.

### Exercise D: Network Exposure

Create a service inventory:

| Service | Port | Business purpose | Approved exposure | Assessment |
|---|---:|---|---|---|
| SSH | 22 | Administration | | |
| HTTP | 80 | Web hosting | | |
| HTTPS | 443 | Secure web hosting | | |
| Database | | Application data | | |
| Other | | | | |

Explain whether each service needs to be reachable from the public network, internal network, or management network.

### Exercise E: Defensive Configuration Review

Evaluate:

- Firewall policy.
- Package update status.
- SELinux or AppArmor.
- Authentication logging.
- Backup and recovery.
- Service ownership.

Identify at least three observations requiring further evidence or remediation.

## 16. Linux Server Assessment Report

### 16.1 Executive Summary

Document:

- Assessment objective.
- Assessed Linux systems.
- Main security observations.
- Highest-priority findings.
- Recommended improvements.

### 16.2 Assessment Scope

| Field | Description |
|---|---|
| Assessment ID | |
| Organization | |
| Assessment owner | |
| Assessment period | |
| Authorized systems | |
| Excluded systems | |
| Permitted activities | |
| Assessment limitations | |

### 16.3 System Inventory

| Hostname | Distribution | Version | Kernel | Server role |
|---|---|---|---|---|
| | | | | |

### 16.4 Access and Service Review

| Area | Observed state | Assessment |
|---|---|---|
| User accounts | | |
| Administrative access | | |
| Service accounts | | |
| SSH configuration | | |
| File permissions | | |
| Running services | | |
| Listening ports | | |
| Firewall | | |

### 16.5 Security Configuration Summary

| Control area | Assessment result | Evidence |
|---|---|---|
| Distribution support | | |
| Package updates | | |
| Authentication policy | | |
| SSH security | | |
| Firewall configuration | | |
| Mandatory access control | | |
| Event logging | | |
| Backup and recovery | | |

### 16.6 Findings

For each finding, use the following structure:

**Finding ID:**

**Title:**

**Severity:**

**Affected system:**

**Observation:**

Describe the observed condition.

**Evidence:**

List supporting configuration records and observations.

**Impact:**

Explain the potential technical or business consequences.

**Recommendation:**

Provide an actionable remediation recommendation.

**Limitations:**

Document missing information or assessment restrictions.

### 16.7 Remediation Plan

| Finding ID | Recommendation | Responsible team | Priority | Target date | Status |
|---|---|---|---|---|---|
| | | | | | |

## 17. Common Mistakes

| Mistake | Why it matters |
|---|---|
| Assuming all Linux distributions use the same tools | Configuration and package management differ |
| Treating every listening port as a vulnerability | Business purpose and exposure determine risk |
| Ignoring service accounts | Unmanaged identities may retain unnecessary access |
| Collecting password hashes | Creates unnecessary sensitive-data exposure |
| Disabling SSH restrictions | Weakens remote administration security |
| Disabling firewall controls | Removes network protection |
| Ignoring file ownership | Can leave sensitive resources improperly accessible |
| Ignoring MAC mechanisms | Reduces defense in depth |
| Assuming package inventory proves patch compliance | Security advisories and support status must also be reviewed |
| Ignoring backup restoration | Backup existence does not prove recoverability |
| Failing to document limitations | Can produce misleading conclusions |

## 18. Knowledge Check

1. What is the purpose of a Linux Server Assessment?
2. Which file commonly contains Linux distribution information?
3. What is the difference between a user and a group?
4. What does the `id` command display?
5. What is the purpose of the sudo mechanism?
6. What do read, write, and execute permissions represent?
7. Which file commonly contains OpenSSH server configuration?
8. What is the purpose of the `ss` command?
9. Name three common Linux firewall technologies.
10. What is the difference between APT and DNF?
11. What is the purpose of SELinux or AppArmor?
12. Why should authentication logs be monitored?
13. Why is a package inventory not a complete vulnerability assessment?
14. Why should backups be tested through approved restoration procedures?
15. How can Metasploit auxiliary module metadata support service identification?
16. Why must all assessment activities remain within the approved scope?

## 19. Completion Checklist

- [ ] Understood Linux Server Assessment objectives.
- [ ] Identified common Linux distributions.
- [ ] Reviewed system inventory requirements.
- [ ] Understood user and group management.
- [ ] Reviewed file and directory permissions.
- [ ] Reviewed SSH security concepts.
- [ ] Identified running services and listening ports.
- [ ] Reviewed Linux firewall technologies.
- [ ] Reviewed package management and patch assessment.
- [ ] Understood SELinux and AppArmor.
- [ ] Reviewed Linux logging and monitoring.
- [ ] Reviewed backup and recovery requirements.
- [ ] Inspected Metasploit auxiliary module metadata.
- [ ] Completed the fictional Linux Server Assessment.
- [ ] Prepared an assessment report.
- [ ] Answered the knowledge check.

## 20. References

- [Ubuntu Server Documentation](https://ubuntu.com/server/docs)
- [Red Hat Enterprise Linux Documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/)
- [Debian Documentation](https://www.debian.org/doc/)
- [OpenSSH Manual Pages](https://man.openbsd.org/ssh)
- [systemd Documentation](https://www.freedesktop.org/software/systemd/man/latest/)
- [SELinux Project](https://selinuxproject.org/)
- [AppArmor Documentation](https://apparmor.net/)
- [Rapid7 — Metasploit Documentation](https://docs.metasploit.com/)
- [NIST — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final)

---

## Next Laboratory

**Lab 41 — Database Server Assessment**

The next laboratory focuses on database service exposure, authentication policy, network restrictions, encryption, access control, patch management, and defensive database assessment.

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
