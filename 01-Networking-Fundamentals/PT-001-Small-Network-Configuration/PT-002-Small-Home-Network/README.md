# PT-002 — Small Home Network Configuration & Security Analysis

## 01 — Lab Information

**Project Name:** CyberGuardian Home Network

**Lab Number:** PT-002

**Platform:** Cisco Packet Tracer

**Category:** Networking Fundamentals

**Focus:** Network Configuration, Wireless Security & Troubleshooting

**Date:** December 2, 2026

**Status:** Network Implementation Complete

**Additional Study:** Advanced Packet Analysis Ongoing

---

## 02 — Lab Objective

The objective of this lab was to design, configure, secure, troubleshoot, and validate a functional small home network consisting of wired and wireless devices.

This lab focused on developing practical networking skills and applying network configuration, security implementation, troubleshooting, and investigative methodologies relevant to Network Administration and Security Operations Center (SOC) environments.

---

## 03 — Lab Environment

**Software:** Cisco Packet Tracer

**Network Type:** Small Home Network

**Network Architecture:** Wired and Wireless LAN

**Network Address:** 192.168.10.0/24

**Network Configuration:** Static and Dynamic IP Addressing

**Wireless Security:** WPA2 Personal with AES Encryption

---

## 04 — Network Devices Utilized

- WRT300N Wireless Router
- Cisco 2960-24TT Switch
- PC-PT Desktop Computer
- Laptop-PT Wireless Laptop
- Smartphone-PT
- Printer-PT Network Printer
- Copper Ethernet Connections
- WPC300N Wireless Network Adapter

---

## 05 — Network Topology

The network was designed using a centralized wireless router connected to a Layer 2 switch.

The desktop and printer were connected through Ethernet interfaces, while the laptop and smartphone were connected through the router's wireless network.

**Network Architecture:**

- Wireless Router → Switch
- Switch → Desktop Computer
- Switch → Network Printer
- Wireless Router → Laptop
- Wireless Router → Smartphone

![CyberGuardian Home Network Topology](Evidence/CyberGaurdian%20Home%20Network%20Topology.png)

---

## 06 — IP Addressing Configuration

**Network ID:** 192.168.10.0

**Subnet Mask:** 255.255.255.0

**CIDR Notation:** /24

**Default Gateway:** 192.168.10.1

**Broadcast Address:** 192.168.10.255

**Usable Host Range:** 192.168.10.1 – 192.168.10.254

**DHCP Address Range:** 192.168.10.100 – 192.168.10.149

**DHCP Pool Capacity:** 50 Addresses

**Device Assignments:**

- Router: 192.168.10.1 — Static
- Switch: 192.168.10.2 — Static
- Printer: 192.168.10.10 — Static
- Desktop: 192.168.10.101 — DHCP address observed
- Laptop: DHCP Assigned
- Smartphone: DHCP Assigned

---

## 07 — Physical Network Configuration

The following physical connections were established:

- Router Ethernet 1 connected to Switch FastEthernet0/1.
- Desktop FastEthernet0 connected to Switch FastEthernet0/2.
- Printer FastEthernet0 connected to Switch FastEthernet0/3.
- Laptop connected through a wireless network adapter.
- Smartphone connected through its wireless interface.

Physical connectivity was validated through operational link indicators and switch interface verification.

---

## 08 — Router Configuration

The WRT300N wireless router was configured to provide internal network connectivity, default gateway services, DHCP services, and wireless access.

**Configuration:**

- LAN IP Address: 192.168.10.1
- Subnet Mask: 255.255.255.0
- DHCP Service: Enabled
- Starting DHCP Address: 192.168.10.100
- Maximum DHCP Users: 50

The router served as the default gateway and DHCP server for the internal home network.

External internet connectivity was not configured as part of this lab.

---

## 09 — Switch Configuration

The Cisco 2960 switch was configured with a management IP address using a Switch Virtual Interface (SVI).

**Management Interface:** VLAN 1

**Management IP Address:** 192.168.10.2

**Subnet Mask:** 255.255.255.0

**Default Gateway:** 192.168.10.1

**Cisco IOS Configuration Commands:**

```text
enable
configure terminal
interface vlan 1
ip address 192.168.10.2 255.255.255.0
no shutdown
exit
ip default-gateway 192.168.10.1
end
show ip interface brief
copy running-config startup-config
```

The management interface and all three connected physical interfaces were verified as operational.

---

## 10 — Endpoint Configuration

**Desktop Computer**

- Configured to obtain an IPv4 address through DHCP.
- Validated IP configuration using Command Prompt.
- Successfully communicated with the router, switch, and printer.

**Network Printer**

- Configured with static IP address 192.168.10.10.
- Configured with subnet mask 255.255.255.0.
- Configured with default gateway 192.168.10.1.
- Successfully validated through ICMP connectivity testing.

**Wireless Laptop**

- Configured with a wireless network adapter.
- Connected to the secured wireless network.
- Configured to receive network addressing through DHCP.
- Successfully communicated with wired network infrastructure.

**Smartphone**

- Configured through the Wireless0 interface.
- Connected using WPA2-PSK authentication.
- Configured for DHCP addressing.
- Successfully communicated with network infrastructure following troubleshooting.

---

## 11 — DHCP Configuration & Validation

Dynamic Host Configuration Protocol (DHCP) was implemented to automatically distribute IPv4 network configurations to endpoint devices.

The DHCP service was configured to provide:

- IPv4 Addresses
- Subnet Mask
- Default Gateway
- DHCP Lease Information

Automatic IP address assignment was successfully established following troubleshooting and corrective action.

**Commands Utilized:**

```text
ipconfig
ipconfig /all
ipconfig /release
ipconfig /renew
```

---

## 12 — Wireless Network Configuration

The wireless network was configured through the WRT300N router.

**SSID:** CyberGuardian Home

**Network Mode:** Mixed

**Radio Band:** Auto

**Wireless Channel:** Channel 1

**SSID Broadcast:** Enabled

Both wireless endpoints were successfully associated with the router following configuration and troubleshooting.

---

## 13 — Security Configuration

Wireless security controls were implemented to protect the network against unauthorized access.

**Security Mode:** WPA2 Personal

**Client Authentication:** WPA2-PSK

**Encryption:** AES

**Authentication Method:** Pre-Shared Key

**Key Renewal Interval:** 3,600 Seconds

The wireless passphrase has been excluded from this documentation as a security precaution.

**Security Concepts Applied:**

- Authentication
- Confidentiality
- Encryption
- Access Control
- Technical Security Controls
- Preventive Security Controls

---

## 14 — Network Connectivity Verification

ICMP connectivity tests were conducted to validate communication between wired and wireless network devices.

**Desktop Connectivity:**

- Router — PASS
- Switch — PASS
- Printer — PASS
- Final Packet Loss — 0%

**Wireless Laptop Connectivity:**

- Router — PASS
- Switch — PASS
- Printer — Successful connectivity reported

**Smartphone Connectivity:**

- Router — PASS
- Switch — PASS
- Printer — PASS
- Final Packet Loss — 0%

Initial packet timeouts were observed during some connectivity tests. Subsequent tests demonstrated successful communication.

Initial ARP resolution was identified as a possible explanation for the temporary timeouts but was not independently confirmed through packet inspection.

---

## 15 — Security Control Validation

An unauthorized wireless access attempt was simulated by intentionally configuring an incorrect wireless passphrase on the smartphone.

**Test Procedure:**

1. Established authorized wireless connectivity.
2. Verified communication with network infrastructure.
3. Entered an incorrect wireless passphrase.
4. Attempted to communicate with the router.
5. Observed unsuccessful connectivity and ICMP request timeouts.
6. Restored the correct wireless credentials.
7. Successfully restored authorized network access.

**Test Result:** PASS

This exercise demonstrated the effectiveness of the configured wireless authentication control within the simulated network.

---

## 16 — Network Investigation & Evidence Analysis

ARP tables and switch MAC address tables were investigated to identify network devices and correlate physical and logical network addressing.

**ARP Investigation:**

```text
arp -a
```

**Switch MAC Address Investigation:**

```text
show mac address-table
```

**Identified Devices:**

**Wireless Router**

- IP Address: 192.168.10.1
- MAC Address: 000d.bdd3.a0d2
- Switch Port: Fa0/1

**Desktop Computer**

- Observed IP Address: 192.168.10.101
- MAC Address: 0001.96c4.cc8e
- Switch Port: Fa0/2

**Network Printer**

- IP Address: 192.168.10.10
- MAC Address: 0001.4206.ae42
- Switch Port: Fa0/3

**Wireless Laptop**

- MAC Address: 00d0.ff92.8202
- Switch Port: Fa0/1
- Device Identification: Inferred; independent verification pending

**Smartphone**

- MAC Address: 00d0.ffeb.c044
- Switch Port: Fa0/1

**Switch Management Interface**

- IP Address: 192.168.10.2
- MAC Address: 0001.c7c9.baba
- Interface: VLAN 1

This investigation demonstrated how multiple wireless endpoint MAC addresses can be learned through a single physical switch port.

---

## 17 — Packet Analysis & OSI Model Application

Cisco Packet Tracer Simulation Mode was utilized to investigate DHCP network traffic.

**DHCP Release Packet:**

- Source IP: 192.168.10.101
- Destination IP: 255.255.255.255
- Source MAC: 0001.96c4.cc8e
- Destination MAC: FFFF.FFFF.FFFF
- Transport Protocol: UDP
- Source Port: 68
- Destination Port: 67

The observed packet demonstrated the desktop relinquishing its previous DHCP lease. The broadcast destination reflects the behavior observed within Packet Tracer.

**DHCP Discover Packet:**

- Source IP: 0.0.0.0
- Destination IP: 255.255.255.255
- Source MAC: 0001.96c4.cc8e
- Destination MAC: FFFF.FFFF.FFFF
- Transport Protocol: UDP
- Source Port: 68
- Destination Port: 67

The packet demonstrated how a device without an assigned IPv4 address broadcasts a message to locate a DHCP server.

**DHCP Server Response:**

- Source IP: 192.168.10.1
- Destination IP: 255.255.255.255
- Source MAC: 000d.bdd3.a0d2
- Source Port: UDP 67
- Destination Port: UDP 68
- Incoming Switch Port: Fa0/1
- Outgoing Switch Ports: Fa0/2 and Fa0/3

The captured server response was consistent with a DHCP Offer. Independent confirmation of the specific DHCP message type remains a follow-up objective.

**OSI Model Concepts Investigated:**

- Layer 7 — Application: DHCP
- Layer 4 — Transport: UDP Ports 67 and 68
- Layer 3 — Network: Source and Destination IP Addresses
- Layer 2 — Data Link: Ethernet MAC Addresses
- Layer 1 — Physical: Network Interfaces

Additional concepts included inbound and outbound traffic, broadcast communication, Ethernet frame forwarding, and packet encapsulation.

---

## 18 — Troubleshooting & Problem Resolution

### TR-001 — DHCP Assignment Failure

**Issue:**

The desktop repeatedly failed to obtain an automatically assigned IPv4 address.

**Symptoms:**

- DHCP Request Failed
- Missing IPv4 Configuration
- Unsuccessful Router Connectivity

**Investigation:**

- Reviewed DHCP server configuration.
- Verified router LAN addressing.
- Inspected physical connections.
- Temporarily removed the switch from the network.
- Assigned the desktop a temporary static IP address.
- Successfully established communication with the router.

**Corrective Action:**

Disabled and re-enabled the DHCP service, saved the configuration, and initiated a new DHCP request.

**Result:**

Automatic IP address assignment and network connectivity were successfully restored.

**Root Cause:**

The exact underlying cause was not conclusively established.

**Status:** RESOLVED

### TR-002 — Smartphone Wireless Connection Failure

**Issue:**

The smartphone failed to connect to the wireless network and obtain a DHCP address.

**Symptoms:**

- DHCP Request Failed
- APIPA Address: 169.254.192.68
- Unsuccessful Router Connectivity
- Failed Connectivity Using Static IP Addressing

**Investigation:**

- Verified wireless router functionality.
- Confirmed laptop wireless connectivity.
- Verified WPA2-PSK authentication.
- Reviewed AES encryption settings.
- Compared wireless SSID configurations.

**Root Cause:**

An SSID spelling mismatch was identified.

- Router SSID: CyberGuardian Home
- Smartphone SSID: CyberGaurdian Home

**Corrective Action:**

Corrected the smartphone SSID to match the router's wireless network name exactly.

**Result:**

Wireless network connectivity was successfully restored.

**Status:** RESOLVED

### Additional Troubleshooting Observations

- Corrected Cisco IOS command syntax errors.
- Investigated initial ICMP request timeouts.
- Repopulated dynamic switch MAC address entries by generating network traffic.
- Distinguished inactive network interfaces from active network configuration failures.
- Corrected wireless authentication mode selection from WPA2 to WPA2-PSK.

---

## 19 — Commands Utilized

### Cisco IOS Commands

```text
enable
configure terminal
hostname
interface vlan 1
ip address
no shutdown
exit
ip default-gateway
end
show ip interface brief
show mac address-table
copy running-config startup-config
```

### Endpoint Command Prompt

arp -a
ping 192.168.10.1
ping 192.168.10.2
ping 192.168.10.10
```

These commands were utilized during configuration, verification, troubleshooting, and network investigation exercises.

---

## 20 — Skills Developed & Knowledge Applied

- Network Architecture
- Cisco Packet Tracer
- Cisco IOS Command Line Interface
- IPv4 Addressing
- Subnetting
- Static IP Configuration
- Dynamic IP Configuration
- DHCP Configuration
- DHCP Troubleshooting
- Layer 2 Switching
- Switch Virtual Interfaces
- Wireless Network Configuration
- Wireless Authentication
- WPA2 Security
- AES Encryption
- Security Control Validation
- ICMP Connectivity Testing
- ARP Table Investigation
- MAC Address Table Investigation
- Network Packet Analysis
- OSI Model Application
- Broadcast Communication
- UDP Port Identification
- Inbound and Outbound Traffic Analysis
- Evidence Correlation
- Fault Isolation
- Root Cause Analysis
- Technical Troubleshooting
- Technical Documentation


## 21 — Lessons Learned & Cybersecurity Application

This lab was a great exercise, as this reinforced basic fundamentals that are needed.  This was a great refresher as it came with some troubleshooting when connections were not established, it encompassed not only
security but network planning and organization.  I look forward to continuing to practice and polish my networking configuration. 

**Continued Learning Objectives:**
                   Priority 1
- Complete DHCP DORA packet analysis.
- Investigate DHCP Offer, Request, and Acknowledge messages.
- Investigate ARP packets in Simulation Mode.
- Investigate ICMP Echo Requests and Echo Replies.
- Reinforce broadcast and unicast communication.
- Reinforce encapsulation and decapsulation.
- Complete comprehensive knowledge assessments.

---

## 22 — Lab Conclusion

The CyberGuardian Home Network was successfully designed, implemented, configured, and validated within Cisco Packet Tracer.

The lab established wired and wireless connectivity, implemented static and dynamic IP addressing, configured DHCP services, established wireless security controls, and demonstrated successful network communication.

Two operational troubleshooting incidents were investigated and resolved through systematic fault isolation and corrective action.

## 23 — Supporting Evidence & Documentation

The following evidence was collected throughout the configuration, troubleshooting, security validation, and network investigation processes.

### Network Configuration Evidence <img width="519" height="775" alt="CyberGaurdian Home Network Connection Verification" src="https://github.com/user-attachments/assets/f1bac9b4-8668-4bd8-98de-d0d513f6faae" />


- Final Network Topology <img width="759" height="799" alt="CyberGaurdian Home Network Topology" src="https://github.com/user-attachments/assets/e1e7c656-2afc-4994-91e2-9b8aeaf96503" />

- Switch Configuration <img width="877" height="626" alt="Home Network Switch Configuration" src="https://github.com/user-attachments/assets/3ccc4f49-6609-486c-951a-4e00c5979378" />

- Printer Configuration <img width="835" height="578" alt="CyberGaurdian Home Printer Connection Validation" src="https://github.com/user-attachments/assets/73d008d2-18db-44e2-a636-9be14a48ddbf" />


### Network Connectivity Evidence

- Wired Network Connectivity Validation <img width="519" height="775" alt="CyberGaurdian Home Network Connection Verification" src="https://github.com/user-attachments/assets/f917c194-cd47-47a8-b93b-01276566c496" />

- Wireless Laptop Connectivity Validation <img width="877" height="637" alt="CyberGaurdian Home Wireless Laptop Connection Validation" src="https://github.com/user-attachments/assets/7d319fb0-7e17-4392-adfa-8892a8cfde44" />

- Smartphone Connectivity Validation <img width="760" height="605" alt="CyberGaurdian Home Wireless Activation" src="https://github.com/user-attachments/assets/12e4c3c6-0288-457c-9c51-4b9661a48443" />

### Security Validation Evidence

- WPA2 and AES Security Configuration <img width="876" height="631" alt="CyberGaurdian Home Security Setup" src="https://github.com/user-attachments/assets/dc0102f6-2eb1-4f08-974b-3ea1fb6beddb" />

- Unauthorized Access Test <img width="804" height="790" alt="CyberGaurdian Home Unauthorized Access Test" src="https://github.com/user-attachments/assets/92388686-072f-46a0-9b2f-6d80e40664e8" />

### Network Investigation Evidence

<img width="872" height="624" alt="CyberGaudian Home MAC Address Validation" src="https://github.com/user-attachments/assets/e0efdf85-e7e8-4465-b2f8-2be1897426ed" />


