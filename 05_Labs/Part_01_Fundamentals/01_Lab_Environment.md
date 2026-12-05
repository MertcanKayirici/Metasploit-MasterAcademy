
# Lab 01 — Metasploit Lab Environment Setup

## 1. Overview

Welcome to the first practical laboratory of Metasploit Master Academy.

Before working with Metasploit modules, payloads, sessions, and security assessment workflows, you need a controlled and reproducible laboratory environment.

This lab focuses on preparing that environment safely.

You will learn how to:

- Understand the laboratory architecture.
- Choose a virtualization platform.
- Separate the testing machine from your everyday environment.
- Prepare an isolated virtual network.
- Configure snapshots.
- Identify the roles of the virtual machines.
- Document your laboratory configuration.
- Verify basic connectivity.

**Lab Type:** Environment Preparation  
**Difficulty:** Beginner  
**Estimated Time:** 45–90 minutes  
**Platform:** Virtualization software + Linux

---

## 2. Learning Objectives

By the end of this lab, you should be able to:

1. Explain why an isolated security laboratory is important.
2. Identify the components of a basic Metasploit lab.
3. Configure virtual machines.
4. Understand common virtual network modes.
5. Create and restore VM snapshots.
6. Establish a documented lab scope.
7. Verify that your laboratory is ready for the next exercises.

---

## 3. Lab Architecture

A basic Metasploit laboratory consists of at least two virtual machines.

```text
                 HOST COMPUTER
                       |
             Virtualization Platform
                       |
                Isolated Network
                       |
             +---------+---------+
             |                   |
             v                   v
       ATTACK MACHINE       TARGET MACHINE
             |                   |
       Kali Linux /          Intentionally
       Ubuntu + MSF          Vulnerable VM
             |                   |
             +---------+---------+
                       |
                 Lab Network
```

### 3.1 Attack Machine

The attack machine contains the security assessment tools.

Recommended operating systems:

- Kali Linux
- Ubuntu Linux
- Parrot Security OS

For this academy, Kali Linux is a convenient starting point because Metasploit is commonly available in its package environment.

### 3.2 Target Machine

The target machine is an intentionally vulnerable system used for controlled exercises.

Possible options:

- Metasploitable 2
- Metasploitable 3
- OWASP Broken Web Applications
- Other deliberately vulnerable training images

Only use systems specifically intended for laboratory testing.

### 3.3 Host Computer

The host computer runs the virtualization software and manages the virtual machines.

Recommended responsibilities:

- Manage VM resources.
- Store snapshots.
- Configure virtual networks.
- Keep lab files organized.
- Monitor system resource usage.

---

## 4. Prerequisites

Before starting, prepare:

| Requirement | Purpose |
|---|---|
| Host computer | Runs virtual machines |
| Virtualization software | Creates and manages VMs |
| Linux VM | Runs Metasploit |
| Target VM | Provides an authorized test environment |
| Virtual network | Connects laboratory systems |
| Storage space | Stores VM disks and snapshots |

### Recommended Software

| Software | Purpose | Official Website |
|---|---|---|
| VirtualBox | Virtual machine management | https://www.virtualbox.org/ |
| VMware Workstation | Virtual machine management | https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion |
| Kali Linux | Security testing environment | https://www.kali.org/ |
| Metasploit Framework | Security assessment framework | https://github.com/rapid7/metasploit-framework |

You do not need to install every virtualization platform. Choose one.

---

## 5. Exercise 1 — Choose a Virtualization Platform

### Objective

Select a platform for running your laboratory machines.

### Instructions

1. Review VirtualBox and VMware Workstation.
2. Confirm compatibility with your host operating system.
3. Check available RAM and storage.
4. Install your selected platform.
5. Open the virtualization manager.

### Verification

Confirm that:

- The virtualization software starts.
- VM creation is available.
- Virtual network settings are accessible.
- Snapshot functionality is available.

### Expected Result

A working virtualization platform ready for VM configuration.

---

## 6. Exercise 2 — Prepare the Attack Machine

### Objective

Create a Linux virtual machine that will host Metasploit.

### Instructions

1. Download an official Kali Linux virtual machine image or installation image.
2. Verify the download source.
3. Create a new VM or import the provided virtual machine.
4. Assign appropriate memory and CPU resources.
5. Attach the Linux disk image.
6. Start the virtual machine.
7. Complete the operating system's initial configuration.

### Suggested Resources

| Resource | Starting Recommendation |
|---|---:|
| RAM | 4 GB |
| CPU | 2 virtual CPUs |
| Disk | 40 GB |
| Network | Isolated lab network |

These are starting values, not universal requirements. Adjust them according to the host machine and the operating system image.

### Verification

Open a terminal inside the Linux VM.

Check the operating system:

```bash
cat /etc/os-release
```

Check available memory:

```bash
free -h
```

Check disk capacity:

```bash
df -h
```

Check network interfaces:

```bash
ip addr
```

### Expected Result

A functioning Linux VM with sufficient resources for the next exercises.

---

## 7. Exercise 3 — Prepare the Target Machine

### Objective

Create a separate virtual machine for controlled testing.

### Instructions

1. Select an intentionally vulnerable training image.
2. Download it from its official project source.
3. Review its documentation.
4. Import or create the target VM.
5. Configure its virtual hardware.
6. Do not connect it directly to a public network.
7. Keep its purpose and limitations documented.

### Important

Some intentionally vulnerable systems contain outdated software and insecure configurations.

They must not be treated like ordinary production machines.

Never expose an intentionally vulnerable VM to the public internet.

### Verification

Confirm that:

- The target VM starts successfully.
- The operating system loads.
- The VM is separate from the attack machine.
- Its network configuration is documented.

### Expected Result

A separate target VM ready for isolated laboratory exercises.

---

## 8. Exercise 4 — Configure the Virtual Network

### Objective

Create a network that allows the laboratory machines to communicate without exposing vulnerable targets unnecessarily.

### 8.1 Understand Virtual Network Modes

| Network Mode | Description | Lab Suitability |
|---|---|---|
| NAT | VM accesses external networks through host translation | Useful for updates, but not ideal as the only isolation control |
| Bridged | VM appears directly on the physical network | Avoid for vulnerable targets |
| Host-only | Communication between host and selected VMs | Useful for isolated labs |
| Internal Network | Communication between VMs on the same internal virtual network | Recommended for isolated VM-to-VM labs |

Names and capabilities can vary between virtualization platforms.

### 8.2 Recommended Architecture

For the initial academy laboratory, use an isolated internal network.

```text
             HOST COMPUTER
                   |
          Virtualization Manager
                   |
             Internal Network
              LAB-NETWORK
                   |
          +--------+--------+
          |                 |
          v                 v
      Kali Linux       Target VM
       (Attacker)      (Training)
```

### 8.3 Configuration Tasks

For both VMs:

1. Open the VM network settings.
2. Select the appropriate virtual network mode.
3. Assign both machines to the same internal network.
4. Use a descriptive network name, such as `METASPLOIT-LAB`.
5. Disable unnecessary network adapters.
6. Save the configuration.

### Security Notes

- Do not use bridged networking for vulnerable target systems.
- Do not assume NAT alone provides complete isolation.
- Avoid enabling unnecessary port forwarding.
- Do not connect vulnerable targets to a production LAN.
- Keep the lab network separate from networks containing sensitive systems.

### Expected Result

Both VMs are attached to the same isolated virtual network.

---

## 9. Exercise 5 — Verify Network Configuration

### Objective

Inspect the network configuration of both virtual machines.

### On the Linux Attack Machine

Run:

```bash
ip addr
```

Review the available interfaces.

Inspect routing:

```bash
ip route
```

### On the Target Machine

Use the operating system's appropriate network inspection utility.

Record:

- Interface name.
- IP address.
- Subnet mask or prefix.
- Network mode.
- Default route, if present.

### Connectivity Test

If the two VMs have addresses on the same isolated network, perform a basic connectivity test between them.

From the attack machine:

```bash
ping -c 4 <TARGET_LAB_IP>
```

Replace the placeholder with the target VM's actual laboratory IP address.

### Interpretation

| Result | Possible Meaning |
|---|---|
| Replies received | Basic IP connectivity is available |
| Destination unreachable | Routing or network configuration issue |
| Request timeout | Connectivity may be blocked or unavailable |
| Unknown host | A hostname resolution issue may exist |

A failed ping does not necessarily mean that the VM is unavailable. ICMP traffic may be disabled.

### Expected Result

The two VMs have documented network settings and, where permitted, basic connectivity.

---

## 10. Exercise 6 — Create VM Snapshots

### Objective

Create a clean recovery point before beginning practical security exercises.

### Instructions

For each VM:

1. Shut down the VM if required by your virtualization platform.
2. Open its snapshot manager.
3. Create a snapshot.
4. Give the snapshot a descriptive name.
5. Record the snapshot date.
6. Confirm that the snapshot is visible.

### Recommended Snapshot Names

| Snapshot | Purpose |
|---|---|
| `clean-install` | Initial operating system state |
| `metasploit-ready` | Attack machine with Metasploit prepared |
| `target-baseline` | Initial target machine state |
| `pre-exercise` | Recovery point before a practical exercise |

### Why Snapshots Matter

Snapshots make it easier to:

- Restore a known state.
- Repeat laboratory exercises.
- Recover from configuration mistakes.
- Compare system states.
- Keep training environments consistent.

A snapshot is not a replacement for a separate backup.

### Expected Result

Both VMs have a documented baseline snapshot.

---

## 11. Exercise 7 — Document the Laboratory

### Objective

Create a record of the environment so that future exercises use consistent information.

Create a file named:

`lab-environment.md`

Example:

```markdown
# Metasploit Lab Environment

## Virtualization
Platform: VirtualBox / VMware
Host OS: <HOST_OS>

## Attack Machine
OS: Kali Linux
Hostname: <ATTACK_HOSTNAME>
IP Address: <ATTACK_LAB_IP>
RAM: <RAM>
CPU: <CPU>

## Target Machine
OS: <TARGET_OS>
Hostname: <TARGET_HOSTNAME>
IP Address: <TARGET_LAB_IP>
Purpose: Intentionally vulnerable training VM

## Network
Network Name: METASPLOIT-LAB
Network Mode: Internal Network
Subnet: <LAB_SUBNET>

## Snapshots
Attack Machine: clean-install
Target Machine: target-baseline

## Scope
Authorized Targets: Laboratory VMs only
Excluded Targets: All external and production systems
```

Do not put passwords, API keys, private keys, or other secrets in this document.

### Expected Result

A written and reproducible description of the laboratory.

---

## 12. Exercise 8 — Final Environment Verification

### Objective

Confirm that the laboratory is ready for the next exercise.

Complete the following checks.

| Check | Expected State |
|---|---|
| Virtualization platform | Operational |
| Attack VM | Starts successfully |
| Target VM | Starts successfully |
| Network configuration | Documented |
| Virtual network | Isolated |
| VM connectivity | Tested where applicable |
| Snapshots | Created |
| Lab documentation | Saved |
| Scope | Defined |

### Final Checklist

- [ ] Virtualization software installed.
- [ ] Linux attack machine prepared.
- [ ] Target machine prepared.
- [ ] Isolated network configured.
- [ ] Network interfaces inspected.
- [ ] Connectivity tested.
- [ ] Baseline snapshots created.
- [ ] Laboratory configuration documented.
- [ ] External and production targets excluded.

---

## 13. Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| VM does not start | Insufficient resources | Review memory and CPU allocation |
| VM cannot access its disk | Incorrect disk attachment | Review VM storage settings |
| No network interface | Virtual adapter disabled | Inspect VM network configuration |
| VMs cannot communicate | Different virtual networks | Verify both network assignments |
| Ping fails | ICMP blocked or network issue | Inspect interfaces and routing |
| VM performance is poor | Host resource limitations | Reduce VM resource allocation |
| Snapshot creation fails | Insufficient storage | Check available disk space |
| Target exposed externally | Incorrect network mode | Shut down and correct the network configuration |

### Diagnostic Commands

```bash
ip addr
ip route
free -h
df -h
```

Use these commands to inspect the Linux VM's basic configuration.

Avoid destructive troubleshooting operations when a simple configuration check is sufficient.

---

## 14. Security Notes

This laboratory must remain isolated from systems that are not part of the authorized exercise.

Follow these principles:

1. Use intentionally vulnerable training systems.
2. Keep vulnerable targets off public networks.
3. Do not use real organizational credentials.
4. Do not store sensitive information in VM snapshots unnecessarily.
5. Keep host operating systems and virtualization software updated.
6. Use snapshots before significant configuration changes.
7. Avoid unnecessary shared folders and clipboard integration.
8. Disable unused network adapters.
9. Review port forwarding settings.
10. Restore or remove training environments when they are no longer required.

---

## 15. Knowledge Check

### Questions

**1. What is the main purpose of an isolated laboratory?**

A. Increase internet speed  
B. Reduce risk to unrelated systems  
C. Replace the host operating system  
D. Disable all network communication  

**2. Which virtual network mode is generally suitable for isolated VM-to-VM communication?**

A. Bridged  
B. Internal Network  
C. Public Wi-Fi  
D. Production LAN  

**3. Why should vulnerable training systems not be exposed to the public internet?**

A. They use too much RAM  
B. They may contain intentionally insecure software  
C. They cannot use IP addresses  
D. They cannot run Linux  

**4. What is the purpose of a VM snapshot?**

A. Increase CPU frequency  
B. Preserve a recoverable machine state  
C. Replace network configuration  
D. Install Metasploit automatically  

**5. What does `ip addr` display?**

A. Installed packages  
B. Network interfaces and addresses  
C. Disk partitions  
D. Running processes  

**6. Does a failed ping always mean that a machine is offline?**

A. Yes  
B. No  
C. Only on Linux  
D. Only in virtual machines  

**7. Which information should not be stored in the laboratory configuration document?**

A. Network mode  
B. VM operating system  
C. Passwords and private keys  
D. Snapshot names  

### Answer Key

| Question | Answer |
|---|---|
| 1 | B |
| 2 | B |
| 3 | B |
| 4 | B |
| 5 | B |
| 6 | B |
| 7 | C |

---

## 16. Lab Completion Criteria

This laboratory is complete when:

- The attack machine is operational.
- The target machine is operational.
- Both machines are assigned to the intended isolated network.
- Network configuration has been inspected.
- Basic connectivity has been tested where applicable.
- Baseline snapshots exist.
- The laboratory configuration has been documented.
- The authorized scope is clearly defined.

**Deliverable:** `lab-environment.md`

---

## 17. Official References

- [Metasploit Framework Documentation](https://docs.metasploit.com/)
- [Rapid7 — Installing the Metasploit Framework](https://docs.rapid7.com/metasploit/installing-the-metasploit-framework/)
- [Kali Linux Documentation](https://www.kali.org/docs/)
- [VirtualBox Documentation](https://www.virtualbox.org/wiki/Documentation)
- [VMware Workstation Documentation](https://knowledge.broadcom.com/)
- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final)

---

## Related Labs

- [02 — Metasploit Installation](02_Metasploit_Installation.md)
- [03 — Msfconsole Basics](03_Msfconsole_Basics.md)

## Related References

- [12 — Metasploit File System](../../04_Reference/12_Metasploit_File_System.md)
- [14 — Common Troubleshooting](../../04_Reference/14_Common_Troubleshooting.md)
- [15 — Metasploit Workflow](../../04_Reference/15_Metasploit_Workflow.md)

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
