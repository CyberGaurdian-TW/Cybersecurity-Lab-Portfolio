# SA-001 — Linux System Deployment & Hardware Repurposing

**CYBERGUARDIAN — CYBERSECURITY TECHNICAL PORTFOLIO**

## 01 — Lab Information

- **Project ID:** SA-001
- **Category:** Systems Administration
- **Environment:** Physical Cybersecurity Home Lab
- **Operating System:** Xubuntu 26.04 LTS
- **Difficulty:** Beginner / Intermediate
- **Completion Date:** December 4, 2026
- **Additional Project Cost:** $0.00
- **Project Status:** Completed

## 02 — Executive Summary

This project focused on diagnosing, repurposing and deploying an aging Windows-based laptop into a dedicated Linux cybersecurity lab endpoint.

The project encompassed hardware diagnostics, data preservation, operating system recovery troubleshooting, bootable installation media preparation, Linux deployment, endpoint security configuration, network troubleshooting, secure remote administration and authentication log analysis.

The completed deployment establishes a functional physical cybersecurity environment supporting continued development in systems administration, networking, security operations and incident investigation.

## 03 — Project Objectives

- Repurpose existing computer hardware.
- Preserve existing personal data.
- Perform preliminary storage and hardware diagnostics.
- Investigate Windows recovery failures.
- Create bootable Linux installation media.
- Verify hardware compatibility.
- Deploy a clean Linux operating system.
- Establish a system configuration baseline.
- Configure endpoint security controls.
- Implement secure remote administration.
- Retrieve and analyze authentication logs.
- Establish a physical cybersecurity training environment.

## 04 — Lab Environment

### Primary Administration Workstation

- Manufacturer: HP
- Operating System: Windows 11
- Installed Memory: 16 GB
- Purpose: Remote administration, cybersecurity investigation and technical documentation.
- Applications: PuTTY, Wireshark and Cisco Packet Tracer.

### Linux Endpoint

- Manufacturer: Lenovo
- Model: G505s
- Operating System: Xubuntu Linux
- Purpose: Linux administration, security event generation and authentication monitoring.

### Network Infrastructure

- Existing wireless router.
- Local IPv4 network.
- Wireless endpoint connectivity.
- Secure SSH communication.

## 05 — Tools & Technologies

- Windows Command Prompt
- Windows Management Instrumentation
- CHKDSK
- Rufus
- Xubuntu Linux
- BIOS / UEFI
- GRUB Bootloader
- NTFS
- FAT32
- MBR
- ext4
- Linux Terminal
- APT Package Manager
- UFW Firewall
- OpenSSH Server
- PuTTY SSH Client
- Systemd
- Journalctl
- Grep
- IPv4
- TCP/IP
- ICMP
- SHA256
- ED25519

## 06 — Hardware & Infrastructure

### Lenovo Hardware Baseline

- Manufacturer: Lenovo
- Model: G505s
- Installed Memory: 8 GB
- Usable Memory: 7.0 GiB
- Logical Processors: 4
- CPU Modes: 32-bit and 64-bit
- Physical Address Size: 48 bits
- Virtual Address Size: 48 bits
- CPU Family: 21
- CPU Model Identifier: 19
- Physical Storage Capacity: 931.5 GiB
- Swap Space: 4.0 GiB
- Previous Operating System: Windows 10
- Replacement Operating System: Xubuntu 26.04 LTS
- Identified Linux File System: ext4

Existing hardware was utilized to minimize deployment costs and maximize available technical resources.

## 07 — Initial System Assessment

The existing Lenovo laptop demonstrated significant performance degradation while operating under Windows 10.

### Observed Conditions

- Slow operating system responsiveness.
- Extended application loading times.
- Unsuccessful operating system recovery.
- Elevated cooling fan activity during startup.

### Resolution Strategy

Repurpose the existing hardware through a lightweight Linux operating system deployment rather than purchasing replacement equipment.

## 08 — Data Preservation

Existing personal files were backed up to a separate 1 TB external storage device before initiating destructive operating system changes.

The backup device was designated to remain disconnected during disk formatting and Linux installation.

### Objective

- Preserve existing information.
- Prevent accidental data loss.
- Prepare the internal storage device for operating system replacement.
- Establish responsible data handling practices.

## 09 — Windows Recovery Investigation

An initial Windows factory reset was attempted using the remove-everything option.

The recovery process failed, resulting in Windows displaying an undoing-changes notification during startup.

The system reverted to its previous operating state with existing files and applications still present.

### Resolution

Selected a clean Linux deployment as an alternative to continued Windows recovery troubleshooting.

The precise cause of the original Windows recovery failure was not conclusively established.

## 10 — Storage Health Diagnostics

Opened Windows Command Prompt with administrative privileges.

### Command

```cmd
wmic diskdrive get model,status,size
```

### Purpose

Identify the installed storage device, reported capacity and basic drive health status.

### Results

- Drive Status: OK
- Predicted Drive Failure: Not reported

The preliminary diagnostic did not identify a predicted drive failure.

This result does not conclusively establish complete physical storage health.

## 11 — File System Diagnostics

### Command

```cmd
chkdsk C: /scan
```

### Purpose

Perform an online scan of the Windows file system to identify potential file system inconsistencies.

### Results

- File System: NTFS
- File System Errors: None reported

The preliminary diagnostic results supported proceeding with operating system replacement.

## 12 — Operating System Selection

Xubuntu Linux was selected because of its lightweight graphical desktop environment and suitability for repurposing older computer hardware.

### Installation Image

```text
xubuntu-26.04.1-minimal-amd64.iso
```

### Selection Criteria

- Lightweight desktop environment.
- Reduced preinstalled application footprint.
- Long-term support release.
- Linux terminal accessibility.
- Networking and cybersecurity application compatibility.
- Remote administration capabilities.
- No additional licensing expenditure.

## 13 — Bootable USB Configuration

Utilized Rufus on the Windows administration workstation to prepare bootable Linux installation media.

### Configuration

- USB Capacity: 16 GB
- Boot Selection: Xubuntu ISO
- Partition Scheme: MBR
- Target System: BIOS or UEFI
- File System: FAT32
- Persistent Storage: Disabled
- Write Method: ISO Image Mode

### Result

Successfully created bootable Xubuntu installation media.

## 14 — Bootloader Compatibility

During installation media preparation, Rufus identified a compatibility difference between its included GRUB bootloader version and the version required by the Xubuntu installation image.

Approved the download of the compatible GRUB bootloader component.

An additional device access warning was encountered during USB preparation.

Following the warning, installation media preparation continued and completed successfully.

### Skills Applied

- Bootloader compatibility troubleshooting.
- Installation media preparation.
- Removable storage management.
- Operating system deployment preparation.

## 15 — Boot Menu Troubleshooting

The initial attempt to access the Lenovo boot menu using the F12 key was unsuccessful.

Utilized the Lenovo Novo button as an alternative method of accessing boot options.

Successfully selected the USB installation media and launched the Xubuntu live environment.

### Skills Applied

- BIOS and UEFI navigation.
- Boot device selection.
- Alternative boot menu access.
- Startup troubleshooting.

## 16 — Hardware Compatibility Testing

Successfully launched the Xubuntu live desktop environment before modifying the internal storage device.

### Verified Functionality

- Graphical desktop environment.
- Display functionality.
- Wireless network adapter.
- Wi-Fi connectivity.
- Successful Linux startup.

The live environment provided preliminary confirmation of hardware compatibility before replacing the existing Windows installation.

## 17 — Linux Installation & Deployment

Launched the Xubuntu installer from the live desktop environment.

### Installation Configuration

- Language: English
- Installation Method: Interactive
- Installer Update: Applied
- Third-Party Software: Enabled
- Installation Type: Erase Disk and Install Xubuntu
- Full-Disk Encryption: Not enabled
- Authentication: Local user account

The existing Windows installation was replaced with Xubuntu Linux.

The installer reported successful completion, followed by a system restart and successful access to the Linux desktop.

The disk erasure process was performed for normal hardware reuse rather than certified secure data sanitization.

## 18 — Post-Installation System Verification

Executed Linux terminal commands to establish a preliminary system configuration baseline.

### Operating System Identification

```bash
cat /etc/os-release
```

```bash
lsb_release -a
```

**Purpose:** Identify the installed Linux operating system and release version.

**Result:** Ubuntu 26.04 release identified on the Xubuntu system.

### Hostname Verification

```bash
hostname
```

**Purpose:** Identify the system hostname for network asset identification and endpoint administration.

**Result:** System hostname successfully verified.

### User Account Verification

```bash
whoami
```

**Purpose:** Identify the currently authenticated user account.

**Result:** Authorized Linux user account successfully verified.

### Storage Verification

```bash
lsblk
```

```bash
lsblk -f
```

**Purpose:** Identify physical storage devices, partitions and file system types.

**Results:**

- Physical Storage: 931.5 GiB
- FAT32 partition identified.
- ext4 partition identified.

### Memory Verification

```bash
free -h
```

**Purpose:** Identify usable physical memory and swap space.

**Results:**

- Usable Memory: 7.0 GiB
- Swap Space: 4.0 GiB

### Processor Verification

```bash
lscpu
```

**Purpose:** Identify processor architecture, logical processors and supported CPU modes.

**Results:**

- Logical Processors: 4
- CPU Modes: 32-bit and 64-bit
- Physical Address Size: 48 bits
- Virtual Address Size: 48 bits

## 19 — System Updates & Patch Management

Utilized the Linux APT package manager to refresh package information and install available system updates.

### Commands

```bash
sudo apt update
sudo apt upgrade
```

### Purpose

- Refresh software repository information.
- Install available software updates.
- Reduce exposure to known vulnerabilities.
- Establish a preliminary patch management baseline.

### Result

System updates completed successfully, as reported during deployment.

### Cybersecurity Relevance

Patch management is a fundamental component of vulnerability management and endpoint security.

## 20 — Network Configuration & Troubleshooting

Identified the Linux endpoint's network interfaces and assigned IPv4 addresses.

### Linux Commands

```bash
ip -br addr
hostname -I
```

### Windows Diagnostic Commands

```cmd
ipconfig
ping
```

### Initial Connectivity Issue

The Windows administration workstation and Linux endpoint were initially connected to different wireless networks and assigned addresses within separate IPv4 subnets.

Initial ICMP connectivity testing resulted in 100% packet loss.

### Investigation

- Identified source and destination IP addresses.
- Compared network prefixes.
- Investigated wireless network connectivity.
- Identified differing wireless network associations.

### Corrective Action

Connected both endpoints to the same authorized wireless network and repeated network connectivity testing.

### Result

Successful ICMP communication was established between the administration workstation and Linux endpoint.

### Skills Applied

- IPv4 addressing.
- Subnet identification.
- Network interface identification.
- DHCP fundamentals.
- Wireless network troubleshooting.
- ICMP connectivity verification.
- Network remediation.

## 21 — Endpoint Firewall Configuration

Installed and configured the Uncomplicated Firewall utility to establish baseline endpoint network security.

### Commands

```bash
sudo apt install ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
sudo ufw status verbose
```

### Implemented Firewall Policies

- Firewall Status: Active
- Default Incoming Traffic: Deny
- Default Outgoing Traffic: Allow
- Routed Traffic: Disabled

### Restricted SSH Access

Configured a source-specific firewall rule authorizing SSH traffic from the designated Windows administration workstation.

```bash
sudo ufw allow from ADMIN_WORKSTATION_IP to any port 22 proto tcp
```

The administrator workstation IP is represented by a placeholder to avoid publishing unnecessary internal network information.

### Firewall Verification

```bash
sudo ufw status numbered
sudo ufw status verbose
```

### Result

Successfully established source-specific SSH access control.

### Cybersecurity Relevance

- Network access control.
- Least privilege.
- Endpoint hardening.
- Reduction of unnecessary service exposure.
- Restriction of unauthorized inbound connections.

## 22 — OpenSSH Server Deployment

Installed and configured OpenSSH to enable encrypted remote administration.

### Installation Commands

```bash
sudo apt install openssh-server
sudo systemctl enable --now ssh
```

### Service Verification

```bash
sudo systemctl status ssh
sudo systemctl is-active ssh
```

### Listening Port Verification

```bash
sudo ss -tlnp
```

### Service Configuration

- Service: OpenSSH
- Application Protocol: SSH
- Transport Protocol: TCP
- Destination Port: 22
- Service Status: Active

### Result

OpenSSH was successfully deployed and made accessible to the authorized Windows administration workstation through the configured firewall rule.

## 23 — SSH Host Key Verification

Retrieved the SSH server's ED25519 public host key fingerprint.

### Command

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

### Cryptographic Components

- Host Key Algorithm: ED25519
- Fingerprint Hash Algorithm: SHA256
- Purpose: SSH server identity verification.

The fingerprint was retrieved directly from the Linux endpoint for comparison with the PuTTY security prompt.

### Cybersecurity Relevance

Comparing an SSH server fingerprint against a trusted reference helps protect against server impersonation and man-in-the-middle attacks.

## 24 — Secure Remote Administration

Configured PuTTY on the Windows administration workstation to establish an SSH connection to the Linux endpoint.

### Connection Configuration

- Client Application: PuTTY
- Server Application: OpenSSH
- Connection Type: SSH
- Transport Protocol: TCP
- Destination Port: 22
- Authentication: Password-based local user authentication.
- Firewall Access: Restricted to the authorized source IP address.

An initial remote connection did not display the expected authentication prompt.

A subsequent connection successfully authenticated the authorized Linux user.

### Remote Session Verification

```bash
whoami
hostname
hostname -I
who
uptime
echo $SSH_CONNECTION
```

### SSH Connection Analysis

The active SSH connection information identified the following components:

- Source IPv4 address.
- Temporary client source port.
- Destination IPv4 address.
- Destination SSH port.
- Established remote administration session.

### Result

Successfully established remote administration of the Linux endpoint from the Windows workstation.

Commands entered through PuTTY executed remotely on the Linux endpoint.

## 25 — Security Log Investigation

Utilized the Linux system journal to retrieve and investigate SSH authentication events.

### Initial Log Retrieval

```bash
sudo journalctl -u ssh -n 30 --no-pager
```

### Expanded Log Retrieval

```bash
sudo journalctl -u ssh -n 50 --no-pager
```

### Time-Based Log Retrieval

```bash
sudo journalctl -u ssh --since "10 minutes ago" --no-pager
```

### Successful Authentication Filtering

```bash
sudo journalctl -u ssh --no-pager | grep -i "accepted password"
```

### Failed Authentication Filtering

```bash
sudo journalctl -u ssh --no-pager | grep -i "failed password"
```

These filters provide a method for isolating specific authentication outcomes within the SSH service logs.

A dedicated failed-password investigation remains a follow-up exercise.

### Observed Security Events

- SSH service startup.
- SSH server listening on TCP port 22.
- Authentication timeout.
- Successful password authentication.
- Authorized user session establishment.

### Investigation Methodology

1. Identify the event timestamp.
2. Identify the source IP address.
3. Identify the destination endpoint.
4. Identify the targeted user account.
5. Identify the authentication method.
6. Determine the authentication outcome.
7. Correlate the event with known authorized activity.
8. Establish an investigation verdict.

### Investigation Findings

Successfully correlated firewall configuration, active SSH session information and authentication logs.

The successful authentication event was consistent with authorized remote administration from the Windows workstation.

The authentication timeout was consistent with an earlier connection issue, although its precise cause was not conclusively established.

### Investigation Verdict

- Event Classification: Authentication Event
- Successful Authentication Verdict: Benign
- Activity: Authorized remote administration
- Escalation Required: No, for the verified authorized login.

## 26 — Troubleshooting & Remediation

### Incident 01 — Windows Factory Reset Failure

**Issue:** Windows recovery failed and reverted the operating system to its previous state.

**Investigation:** Performed preliminary storage health and file system diagnostics.

**Resolution:** Selected clean Linux installation using bootable USB media.

**Status:** System deployment resolved through operating system replacement. Original recovery failure cause undetermined.

### Incident 02 — GRUB Bootloader Compatibility

**Issue:** Rufus identified a bootloader compatibility difference.

**Resolution:** Approved the download of the compatible GRUB bootloader component.

**Status:** Resolved.

### Incident 03 — USB Device Access Conflict

**Issue:** Another process was reportedly accessing the USB device during installation media preparation.

**Resolution:** Continued installation media preparation after addressing the device access warning.

**Status:** USB preparation completed successfully.

### Incident 04 — Boot Menu Access Failure

**Issue:** F12 did not successfully open the Lenovo boot menu.

**Resolution:** Utilized the Lenovo Novo button.

**Status:** Resolved.

### Incident 05 — Network Connectivity Failure

**Issue:** The Windows and Linux endpoints could not communicate through ICMP.

**Investigation:** Identified separate wireless networks and IPv4 subnets.

**Resolution:** Connected both endpoints to the same authorized wireless network.

**Status:** Resolved.

### Incident 06 — SSH Authentication Timeout

**Issue:** The initial SSH connection did not display the expected authentication prompt.

**Investigation:** Reviewed network connectivity, SSH configuration and authentication logs.

**Resolution:** Reestablished the SSH connection and successfully authenticated.

**Status:** Remote access restored. Original timeout cause undetermined.

### Incident 07 — Security Log Retrieval

**Issue:** Initial time-restricted authentication log search returned no entries.

**Resolution:** Expanded the log search and retrieved SSH events directly from the Linux endpoint.

**Status:** Successful log retrieval verified.

## 27 — Security Considerations

The deployed system is intended exclusively for authorized cybersecurity training within a controlled physical home lab environment.

### Implemented Security Controls

- Default-deny inbound firewall policy.
- Default-allow outbound firewall policy.
- Source-specific SSH access control.
- Encrypted remote administration.
- Local user authentication.
- Operating system patch management.
- Authentication event monitoring.
- Security log investigation.

### Security Limitations

- Full-disk encryption was not enabled.
- SSH currently utilizes password-based authentication.
- DHCP-assigned addresses may change.
- Advanced endpoint hardening has not yet been implemented.
- Centralized security monitoring has not yet been configured.
- Dedicated failed-authentication analysis remains a future exercise.

Sensitive personal and business information should not be stored on the unencrypted laboratory endpoint.

Authentication credentials and unnecessary identifying information are excluded from public project documentation.

## 28 — Cybersecurity Relevance & Skills Demonstrated

### Systems Administration

- Hardware repurposing.
- Operating system deployment.
- Storage diagnostics.
- File system identification.
- Linux terminal administration.
- System identification.
- Package management.
- Patch management.
- Service administration.
- Remote endpoint administration.

### Networking

- IPv4 addressing.
- Network interface identification.
- Subnet analysis.
- DHCP fundamentals.
- Wireless network troubleshooting.
- ICMP connectivity testing.
- TCP port identification.
- Network access control.
- Network remediation.

### Cybersecurity Operations

- Endpoint security configuration.
- Firewall policy implementation.
- Least privilege.
- Cryptographic fingerprint identification.
- Secure remote administration.
- Authentication monitoring.
- Security log retrieval.
- Log filtering.
- Event correlation.
- Security event triage.
- Evidence-based investigation.
- Technical documentation.

## 29 — Project Results

### Project Status: Completed

Successfully repurposed an aging Windows-based laptop into a functional Linux cybersecurity lab endpoint.

### Verified Accomplishments

- Personal data preservation.
- Preliminary storage diagnostics.
- Bootable Linux installation media creation.
- Boot menu troubleshooting.
- Linux hardware compatibility testing.
- Xubuntu operating system deployment.
- Hardware and operating system baseline identification.
- System updates.
- Endpoint firewall configuration.
- Source-specific SSH access control.
- OpenSSH server deployment.
- SSH host key fingerprint retrieval.
- Physical network connectivity remediation.
- Successful remote authentication.
- Security log retrieval.
- Authentication event analysis.
- Supporting evidence collection.
- Evidence transfer using removable USB storage.

The Linux endpoint is operational and remotely accessible from the Windows administration workstation.

The deployment establishes a functional foundation for future Linux administration, security monitoring, threat detection and controlled cybersecurity investigations.

### Additional Project Expenditure

$0.00

Existing hardware, installation media and freely available software were utilized throughout the project.

## 30 — Lessons Learned

- Existing hardware can be repurposed to establish a functional cybersecurity training environment.
- Data preservation should precede destructive operating system changes.
- Preliminary diagnostic results must be interpreted within their limitations.
- Operating system compatibility should be tested before installation.
- Network connectivity issues should be investigated systematically.
- Firewall access should be restricted to authorized sources whenever practical.
- SSH host key fingerprints support server identity verification.
- Remote terminal commands execute on the connected endpoint rather than the local administration workstation.
- Security events should be correlated with known activity and supporting evidence.
- Empty log search results do not conclusively establish the absence of an event.
- Technical documentation should distinguish verified results from assumptions and future objectives.

## 31 — Professional Development

This project demonstrates resourcefulness, technical troubleshooting, independent learning and the practical application of systems administration and cybersecurity fundamentals.

The deployment represents continued development beyond simulated networking environments and into the operation of physical cybersecurity infrastructure.

Through hands-on practice, I am continuing to strengthen my understanding of Linux administration, network infrastructure, endpoint security, remote administration, security monitoring and event investigation.

I remain committed to professional growth, technological innovation and continuous improvement through practical application and self-directed learning.

## 32 — Supporting Evidence

Supporting technical screenshots were collected throughout the project to document system deployment, configuration accuracy, troubleshooting methodology and successful system verification.

### 32.1 — Operating System Deployment

- Xubuntu operating system installation.
- Operating system release verification.
- Successful Linux desktop access.
- System hostname identification.
- Local user account verification.

### 32.2 — Hardware & System Verification

- Processor specifications.
- CPU architecture.
- Logical processor identification.
- Physical memory configuration.
- Swap space identification.
- Storage device identification.
- Partition and file system identification.

### 32.3 — Network Configuration

- Linux network interface configuration.
- IPv4 address identification.
- Windows network configuration.
- Initial network connectivity failure.
- Network connectivity remediation.
- Successful ICMP connectivity verification.

### 32.4 — Endpoint Security Configuration

- UFW firewall activation.
- Default inbound firewall policy.
- Default outbound firewall policy.
- Source-specific SSH firewall rule.
- OpenSSH service verification.
- SSH listening port verification.
- SSH host key fingerprint retrieval.

### 32.5 — Remote Administration

- PuTTY client configuration.
- Successful SSH connection.
- Authorized remote user authentication.
- Remote Linux system identification.
- Active SSH connection information.
- Source and destination connection correlation.

### 32.6 — Security Log Investigation

- SSH service startup events.
- Authentication timeout events.
- Successful authentication events.
- Authorized user session establishment.
- Linux system journal retrieval.
- Authentication event correlation.

### 32.7 — Evidence Collection & Preservation

Supporting technical screenshots were captured throughout the project and transferred from the Linux endpoint to the primary Windows administration workstation using removable USB storage.

Evidence is organized for inclusion within the project repository.

Supporting screenshots are below

<img width="1085" height="457" alt="SA-001-SSH-NO-FAILED-AUTHENTICATION" src="https://github.com/user-attachments/assets/b715026e-6ad7-4be9-a449-8d3da1a296cf" />
<img width="1361" height="705" alt="SA-001-SSH-Authentication-Log-Aanalysis" src="https://github.com/user-attachments/assets/3a2ca39b-5a5d-4a2c-991d-7e7b4f692169" />
<img width="1122" height="124" alt="SA-001-SSH-Accepted-Authentication" src="https://github.com/user-attachments/assets/4e4767d9-21eb-48c1-82a0-d373f4ca5cff" />


**PROJECT CYBERGUARDIAN**

**PROTECT • DETECT • DEFEND**

**ALWAYS • EVOLVE**
