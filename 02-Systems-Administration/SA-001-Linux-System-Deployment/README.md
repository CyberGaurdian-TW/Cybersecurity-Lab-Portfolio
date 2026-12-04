# SA-001 — Linux System Deployment & Hardware Repurposing

**CyberGuardian | Cybersecurity Technical Portfolio**

---

## 01 — Lab Information

| Category | Details |
|---|---|
| Project ID | SA-001 |
| Category | Systems Administration |
| Platform | Physical Hardware |
| Operating System | Xubuntu 26.04.1 LTS Minimal |
| Difficulty | Beginner |
| Date | December 4, 2026 |
| Project Cost | $0 additional expenditure |
| Status | Installation Complete — Verification Pending |

---

## 02 — Executive Summary

This project focused on diagnosing, repurposing and deploying an aging Windows-based laptop into a dedicated Linux system for cybersecurity training and practical systems administration.

The project involved data preservation, storage diagnostics, operating system troubleshooting, bootable installation media preparation, hardware compatibility testing and clean Linux deployment.

## 03 — Project Objectives

- Repurpose existing computer hardware.
- Perform basic hardware and storage diagnostics.
- Preserve existing personal data.
- Investigate operating system recovery failures.
- Create bootable Linux installation media.
- Verify Linux hardware compatibility.
- Deploy a clean Linux operating system.
- Establish a dedicated cybersecurity lab endpoint.

## 04 — Hardware Inventory

| Component | Specification |
|---|---|
| Manufacturer | Lenovo |
| Model | G505s |
| Memory | 8 GB RAM |
| Architecture | 64-bit |
| Previous OS | Windows 10 |
| Replacement OS | Xubuntu Linux |
| Installation Media | 16 GB USB flash drive |
| Administration Workstation | HP Windows 11 laptop |

## 05 — Tools & Technologies

- Windows Command Prompt
- Windows Management Instrumentation
- CHKDSK
- Rufus
- Xubuntu Linux
- GRUB Bootloader
- BIOS / UEFI
- NTFS
- FAT32
- MBR partitioning
- Bootable USB installation media

## 06 — Initial System Assessment

The existing Windows 10 system demonstrated significant performance degradation, extended processing times and unsuccessful operating system recovery.

The device was selected for repurposing rather than replacement to support the development of a cost-effective cybersecurity home lab.

## 07 — Data Preservation

Personal files were backed up to a separate 1 TB external storage device before operating system replacement.

The backup device was designated to remain disconnected during installation to prevent accidental data loss.

## 08 — Windows Recovery Investigation

An initial Windows factory reset was attempted using the remove-everything option.

The reset failed, resulting in Windows displaying an undoing-changes notification and reverting to its previous operating state.

The precise cause of the reset failure was not conclusively established.

## 09 — Storage Health Diagnostics

Executed the following command through an administrative Windows Command Prompt:

```
wmic diskdrive get model,status,size
```

**Result:** OK

No predicted drive failure was reported through this basic diagnostic.

This result does not conclusively establish complete physical storage health.

## 10 — File System Diagnostics

Executed:

```
chkdsk C: /scan
```

**File System:** NTFS

**Result:** No file system errors reported.

The diagnostic results supported proceeding with operating system replacement.

## 11 — Operating System Selection

Selected Xubuntu Linux because of its lightweight desktop environment and suitability for older computer hardware.

Installation image:

```
xubuntu-26.04.1-minimal-amd64.iso
```

The Minimal edition was selected to reduce unnecessary preinstalled applications while retaining a graphical desktop environment.

## 12 — Bootable USB Configuration

Utilized Rufus to create bootable Linux installation media.

| Setting | Configuration |
|---|---|
| USB Capacity | 16 GB |
| Boot Selection | Xubuntu ISO |
| Partition Scheme | MBR |
| Target System | BIOS or UEFI |
| File System | FAT32 |
| Persistence | Disabled |
| Write Method | ISO Image Mode |

## 13 — Bootloader Compatibility

Rufus identified a compatibility difference between its included GRUB bootloader version and the version required by the Xubuntu installation image.

Approved the download of the compatible bootloader component.

Successfully completed installation media preparation.

## 14 — Boot Menu Troubleshooting

The initial attempt to access the boot menu using F12 was unsuccessful.

Utilized the Lenovo Novo button as an alternative method.

Successfully accessed the boot options and launched Linux from the USB installation media.

## 15 — Hardware Compatibility Testing

Successfully booted into the Xubuntu live desktop environment.

Verified:

- Graphical desktop functionality.
- Display compatibility.
- Wireless network adapter functionality.
- Wi-Fi connectivity.
- Successful Linux startup.

## 16 — Linux Installation Configuration

Configured the Xubuntu installer with the following options:

- Language: English
- Installation Method: Interactive
- Installer Update: Applied
- Third-Party Software: Enabled
- Installation Type: Erase Disk and Install Xubuntu
- Full-Disk Encryption: Not enabled

The existing Windows installation was designated for replacement with Linux.

This installation process was performed for normal hardware reuse rather than certified secure data sanitization.

## 17 — User Account Configuration

Configured a local Linux user account for system administration and cybersecurity training.

The intended configuration included password-based authentication and disabled automatic login.

Authentication credentials are excluded from public documentation.

## 18 — Operating System Deployment

Successfully initiated the clean installation of Xubuntu Linux onto the internal storage device.

The installer reported successful installation completion and requested a system restart.

Independent boot verification from the internal storage device remains pending.

## 19 — Troubleshooting Summary

| Incident | Resolution |
|---|---|
| Failed Windows factory reset | Selected clean Linux deployment |
| Slow system performance | Selected lightweight Linux distribution |
| GRUB compatibility warning | Approved compatible bootloader download |
| USB access conflict | Addressed device access warning and completed preparation |
| F12 boot menu failure | Utilized Lenovo Novo button |

## 20 — Post-Installation Verification

The following validation activities are pending:

- Independent boot from internal storage.
- Successful account authentication.
- Operating system version verification.
- Hostname verification.
- Storage partition verification.
- Network connectivity.
- System resource utilization.
- Operating system updates.

## 21 — Planned Linux Verification Commands

```
whoami
hostname
hostnamectl
uname -a
cat /etc/os-release
ip addr
ip route
lsblk
df -h
free -h
uptime
```

These commands represent planned post-installation verification activities.

## 22 — Planned Cybersecurity Applications

- Linux terminal administration.
- User and group management.
- File and directory permissions.
- SSH remote administration.
- Linux firewall configuration.
- Authentication log investigation.
- System event monitoring.
- Network traffic analysis.
- Syslog integration.
- Controlled security incident simulations.

## 23 — Cybersecurity Relevance

This project supports practical competency development in:

- Endpoint administration.
- Operating system deployment.
- Asset management.
- Hardware and software troubleshooting.
- Linux security fundamentals.
- Access control.
- System configuration.
- Security monitoring.
- Incident investigation.

## 24 — Security Considerations

The system is intended for authorized cybersecurity training within a controlled home lab environment.

Sensitive personal and business information will not be stored on the unencrypted lab system.

Remote administration and security testing will be restricted to authorized devices.

## 25 — Project Cost

| Resource | Additional Cost |
|---|---:|
| Existing Lenovo Laptop | $0 |
| Existing USB Drive | $0 |
| Xubuntu Linux | $0 |
| Rufus | $0 |
| **Total** | **$0** |

## 26 — Project Results

Successfully completed preliminary storage diagnostics, operating system troubleshooting, bootable media preparation, Linux compatibility testing and operating system installation.

The installer reported successful deployment of Xubuntu Linux.

Final system verification and cybersecurity endpoint configuration remain pending.

## 27 — Professional Development

This project demonstrates resourcefulness, technical troubleshooting, systems administration fundamentals and the practical application of self-directed learning.

The deployment establishes the foundation for expanding the CyberGuardian physical cybersecurity home lab and developing practical Linux administration, security monitoring and incident investigation capabilities.

---

**CYBERGUARDIAN**

**PROTECT • DETECT • DEFEND**

**ALWAYS • EVOLVE**
