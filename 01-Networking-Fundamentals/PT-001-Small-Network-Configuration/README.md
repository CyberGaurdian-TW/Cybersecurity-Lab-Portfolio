# PT-001 | Small Network Configuration & Connectivity Analysis

**CyberGuardian | Cybersecurity Technical Portfolio**

---

## 01 | Lab Information

 Category | Details 

 Lab ID | PT-001 
 Platform | Cisco Packet Tracer 
 Discipline | Networking Fundamentals 
 Difficulty | Beginner |
 Date Completed | December 1, 2026 
 Environment | Simulated Local Area Network 
 Configuration Methods | Cisco IOS CLI and GUI 
 Status | Basic connectivity validated 

---

## 02 | Executive Summary

This lab focused on the design, configuration, validation
and analysis of a small local area network using Cisco
Packet Tracer.

The network consisted of a Cisco 2901 router, a Cisco
2960-24TT switch and two endpoint workstations.

The exercise provided hands-on experience with IPv4
addressing, network infrastructure configuration,
default gateway configuration, connectivity testing,
ARP analysis, MAC address correlation and technical
troubleshooting.

---

## 03 | Lab Objectives

- Design and implement a functional local area network.
- Configure a Cisco router using Cisco IOS commands.
- Establish operational switch interfaces.
- Configure endpoint network settings.
- Establish and validate network communication.
- Investigate IP-to-MAC address mappings.
- Examine dynamic MAC address learning.
- Identify and correct configuration errors.
- Develop foundational network investigation skills.

---

## 04 | Tools & Technologies

 Technology | Application 

 Cisco Packet Tracer | Network simulation 
 Cisco IOS CLI | Network device configuration 
 Command Prompt | Network diagnostics 
 IPv4 | Logical network addressing 
 Ethernet | Local network communication 
 ICMP | Connectivity validation 
 ARP | IP-to-MAC address resolution 
 GitHub | Technical documentation 

### Equipment Inventory

 Device Name | Model | Quantity 

 CyberRouter | Cisco 2901 | 1 |
 Cyber Guardian Switch | Cisco 2960-24TT | 1 
 Cyber Endpoint PC1 | PC-PT | 1 |
 Cyber Endpoint C2 | PC-PT | 1 |
 Ethernet Connections | Ethernet Cabling | 3 

---

## 05 | Network Topology

![Network Topology]<img width="1309" height="1375" alt="Network Topology" src="https://github.com/user-attachments/assets/6d73844f-3975-4e5a-afa4-1849e879ce9f" />


### Network Architecture

- Topology: Star
- Network Type: Local Area Network (LAN)
- Network Address: 192.168.1.0
- Subnet Mask: 255.255.255.0
- CIDR: /24
- Default Gateway: 192.168.1.1

Both endpoint workstations were connected to a central
Cisco 2960-24TT switch, which was connected to a
Cisco 2901 router.

The switch facilitates local network communication,
while the router provides the configured default
gateway.

---

## 06 | Implementation Methodology

The following methods were utilized during this lab:

1. Network topology design
2. Physical network connectivity
3. Cisco IOS command-line configuration
4. Static router IPv4 address assignment
5. Subnet configuration
6. Router interface activation
7. Graphical endpoint configuration
8. Default gateway configuration
9. ICMP connectivity testing
10. ARP table analysis
11. MAC address table analysis
12. IP-to-MAC-to-port correlation
13. Configuration error identification
14. Corrective action and validation

---

## 07 | IP Addressing Configuration

 Device | Interface | IPv4 Address | Subnet Mask | Gateway 

 CyberRouter | Gi0/0 | 192.168.1.1 | 255.255.255.0 | N/A 
 Cyber Guardian Switch | Management interface | Not verified | Not verified | Not verified 
 Cyber Endpoint PC1 | Fa0 | 192.168.1.2* | Pending verification | 192.168.1.1 
 Cyber Endpoint C2 | Fa0 | 192.168.1.3* | 255.255.255.0 | 192.168.1.1 

*Workstation IP assignments were inferred from
connectivity tests and ARP evidence. Direct interface
configuration verification is pending.

### Subnet Information

 Parameter | Value 

 Network Address | 192.168.1.0 
 CIDR Notation | /24 
 Subnet Mask | 255.255.255.0 
 First Usable Host | 192.168.1.1 
 Last Usable Host | 192.168.1.254 
 Broadcast Address | 192.168.1.255 
 Total Addresses | 256 |
 Usable Host Addresses | 254 

Usable host calculation:

2^8 - 2 = 254

---

## 08 | Router Configuration

**Device:** Cisco 2901 CyberRouter

**Configuration Method:** Cisco IOS CLI

**Interface:** GigabitEthernet0/0

### Configuration Commands

```text
enable
configure terminal
interface gigabitethernet 0/0
ip address 192.168.1.1 255.255.255.0
no shutdown
```

### Command Analysis

 Command | Purpose 

 enable | Access privileged EXEC mode 
 configure terminal | Enter global configuration mode 
 interface gigabitethernet 0/0 | Select the router interface 
 ip address | Configure IPv4 addressing 
 no shutdown | Administratively enable the interface 

### Configuration Evidence

![Router Configuration]<img width="869" height="702" alt="Router Configuration" src="https://github.com/user-attachments/assets/a2157c19-ccd1-44ad-851a-4ae9551acd34" />


### Router Interface Verification

Verification command:

```text
show ip interface brief
```

 Interface | IP Address | Status | Protocol

 GigabitEthernet0/0 | 192.168.1.1 | Up | Up |
 GigabitEthernet0/1 | Unassigned | Administratively Down | Down 
 VLAN 1 | Unassigned | Administratively Down | Down 

The GigabitEthernet0/0 interface was successfully
activated, with both interface and line protocol
status displaying UP.

### Verification Evidence

![Router Verification]<img width="877" height="703" alt="Router Verification 2026-12-01 200027" src="https://github.com/user-attachments/assets/09391a8f-642e-47b1-9205-804ab6a69cac" />


**Result: PASS**

---

## 09 | Switch Interface Verification

**Device:** Cisco 2960-24TT

**Device Name:** Cyber Guardian Switch

### Verification Command

```text
show ip interface brief
```

### Interface Results

 Interface | IP Address | Status | Protocol 

 FastEthernet0/1 | Unassigned | Up | Up 
 FastEthernet0/2 | Unassigned | Up | Up 
 FastEthernet0/3 | Unassigned | Up | Up 
 FastEthernet0/4-21 | Unassigned | Down | Down 

Three operational FastEthernet interfaces were
identified.

The physical Layer 2 switch interfaces do not require
individual IPv4 addresses to forward Ethernet frames.

Switch management IP configuration was not verified
during evidence collection.

### Supporting Evidence

![Switch Verification]<img width="879" height="695" alt="Switch Verification 2026-12-01 200443" src="https://github.com/user-attachments/assets/c549bcc2-b309-4464-adbf-b426acacdc31" />


**Result: PASS - Three operational switch ports verified.**

---

## 10 | Endpoint Configuration

### Cyber Endpoint PC1

| Parameter | Configuration |

 Device Type | PC-PT 
 Interface | FastEthernet0 
 Configuration Method | GUI 
 IPv4 Address | 192.168.1.2 - Inferred 
 Default Gateway | 192.168.1.1 
 Gateway Assignment | Static 
 DNS Server | Not Configured 

![PC1 Gateway Configuration]<img width="882" height="704" alt="Cyber Gaurdian PC1 Configuration" src="https://github.com/user-attachments/assets/0a8a7528-ff28-4904-a2b0-a4b160ae188c" />


### Cyber Endpoint C2

 Parameter | Configuration 

 Device Type | PC-PT 
 Interface | FastEthernet0 
 Configuration Method | GUI 
 IPv4 Address | 192.168.1.3 - Inferred 
 Subnet Mask | 255.255.255.0 
 Default Gateway | 192.168.1.1 
 Gateway Assignment | Static 
 DNS Server | Not Configured 

![PC2 Gateway Configuration]<img width="879" height="699" alt="Cyber Gaurdian PC2 Configuration" src="https://github.com/user-attachments/assets/c0cb62b4-f188-4370-b17b-e0aab8f4e55a" />


Both endpoints were configured with a default gateway
matching the router's GigabitEthernet0/0 interface.

---

## 11 | Connectivity Testing & Validation

ICMP connectivity testing was performed using the
ping command from both endpoint workstations.

### Test Results

 Test | Source | Destination | Sent | Received | Loss | Result 

 01 | PC1 | 192.168.1.3 | 4 | 4 | 0% | PASS 
 02 | PC1 | 192.168.1.1 | 4 | 4 | 0% | PASS 
 03 | C2 | 192.168.1.2 | 4 | 4 | 0% | PASS 
 04 | C2 | 192.168.1.3 | 4 | 4 | 0% | PASS 
 05 | C2 | 192.168.1.1 | 4 | 4 | 0% | PASS 

Test 04 may represent a self-ping based on the inferred
IP address of C2. It is not counted as independent
evidence of communication between separate devices.

### Correctly Addressed Ping Test Summary

 Metric | Result 

 Successful Ping Tests | 5 
 Total Echo Requests | 20 
 Total Echo Replies | 20 
 Total Packets Lost | 0 
 Packet Loss | 0% |
 Response Success Rate | 100% 

Success rate calculation:

(20 / 20) x 100 = 100%

The summary excludes the incorrectly addressed
destination documented in the troubleshooting section.

Both endpoints successfully communicated with
the configured router gateway.

### PC1 Connectivity Evidence

![PC1 Ping Test] <img width="882" height="704" alt="Cyber Gaurdian PC1 PING" src="https://github.com/user-attachments/assets/325ec8ff-96cb-420e-9ba9-b33eeb945653" />


### PC2 Connectivity Evidence

![PC2 Ping Test]<img width="881" height="699" alt="Cyber Gaurdian PC2 PING" src="https://github.com/user-attachments/assets/bcc0bdb6-7300-459d-94c2-49d1281831ab" />


### PC2 Default Gateway Verification

![PC2 Gateway Test]<img width="433" height="201" alt="CyberGaurdian PING to Router" src="https://github.com/user-attachments/assets/9705e667-8e2b-458f-8d6c-4bd56431680a" />


---

## 12 | ARP Table Analysis

The Address Resolution Protocol was investigated
to examine the relationship between IPv4 addresses
and MAC addresses within the local network.

### Investigation Command

```text
arp -a
```

### PC1 ARP Results

 IPv4 Address | MAC Address | Type 

 192.168.1.3 | 0001.c9d8.ea21 | Dynamic 

### PC1 Supporting Evidence

![PC1 ARP Table]<img width="873" height="633" alt="CyberGaurdian ARP Verification PC1" src="https://github.com/user-attachments/assets/eac14c7c-37b3-4313-bd53-f2e341f50532" />


### PC2 ARP Results

 IPv4 Address | MAC Address | Type 

 192.168.1.1 | 0004.9aca.3401 | Dynamic 
 192.168.1.2 | 0060.4739.9e36 | Dynamic 

### PC2 Supporting Evidence

![PC2 ARP Table] <img width="879" height="631" alt="Cyber Gaurdian ARP Verification PC2" src="https://github.com/user-attachments/assets/87d981d9-3933-4f49-b301-39c7b32c0ed3" />


### Analysis

The dynamically learned ARP entries demonstrate
IP-to-MAC address resolution within the local network.

This process allows devices to identify the destination
MAC address required for local Ethernet communication.

Only the ARP entries visible in the collected
screenshots are documented.

---

## 13 | MAC Address Table Analysis

The switch MAC address table was examined to identify
dynamically learned MAC addresses and their associated
physical switch ports.

### Investigation Command

```text
enable
show mac address-table
```

### Verified MAC Address Table

| VLAN | MAC Address | Type | Switch Port |

 1 | 0004.9aca.3401 | Dynamic | Fa0/3 

### Supporting Evidence

![MAC Address Table <img width="335" height="123" alt="MAC Address Table" src="https://github.com/user-attachments/assets/d4c76d8e-8ac1-4a08-bbc0-c28b973374c4" />


### Analysis

The switch dynamically learned the router's MAC
address through FastEthernet0/3.

This MAC address corresponds to the default gateway
entry observed in the PC2 ARP table.

Only one dynamic MAC address was visible at the time
of collection. MAC address aging is a possible
explanation for the missing endpoint entries, but
the exact cause was not confirmed.

---

## 14 | IP, MAC & Switch Port Correlation

ARP evidence was compared against the switch MAC
address table to correlate logical addressing,
physical addressing and network connectivity.

| Device | IP Address | MAC Address | Switch Port |

 CyberRouter | 192.168.1.1 | 0004.9aca.3401 | Fa0/3 
 Cyber Endpoint PC1* | 192.168.1.2 | 0060.4739.9e36 | Not verified 
 Cyber Endpoint C2* | 192.168.1.3 | 0001.c9d8.ea21 | Not verified 

*Endpoint identities are inferred from the available
ARP and connectivity evidence.

### Investigation Methodology

1. Identify the destination IPv4 address.
2. Examine the endpoint ARP cache.
3. Identify the associated MAC address.
4. Compare the MAC address with the switch table.
5. Identify the associated switch interface.
6. Document verified findings.

The router's IP address, MAC address and switch
interface were successfully correlated.

---

## 15 | Protocols & OSI Model Application

 Protocol | OSI Layer | Application 

 Ethernet | Layer 2 | Local network frame transmission 
 ARP | Layer 2/3 Boundary | IPv4-to-MAC address resolution 
 IPv4 | Layer 3 | Logical network addressing 
 ICMP | Layer 3 | Connectivity testing 

### OSI Layers Examined

 Layer | Name | Lab Application 

 Layer 1  Physical | Ethernet connections and interface status 
 Layer 2  Data Link | MAC addressing and switch forwarding 
 Layer 3  Network | IPv4 addressing and ICMP testing 

The lab demonstrated the relationship between
physical connectivity, Ethernet communication
and logical network addressing.

---

## 16 | Troubleshooting & Corrective Actions

Three technical errors were identified and corrected
during lab execution.

### Incident TR-001 | Invalid Subnet Mask

**Issue:**

An invalid input error occurred while configuring
the router interface.

**Initial Command:**

```text
ip address 192.168.1.1 255.255.0
```

**Root Cause:**

The subnet mask contained only three octets instead
of the required four-octet IPv4 format.

**Corrective Action:**

```text
ip address 192.168.1.1 255.255.255.0
no shutdown
```

**Validation:**

The router accepted the corrected configuration.
The interface and line protocol changed to UP.

**Status: RESOLVED**

---

### Incident TR-002 | Invalid ARP Command

**Issue:**

An invalid command error occurred when attempting
to display the endpoint ARP table.

**Initial Command:**

```text
ARP A
```

**Root Cause:**

Incorrect command syntax. The required hyphen
was missing.

**Corrective Action:**

```text
arp -a
```

**Validation:**

The endpoint successfully displayed dynamically
learned ARP entries.

**Status: RESOLVED**

---

### Incident TR-003 | Incorrect Destination IP

**Issue:**

A connectivity test returned destination host
unreachable messages.

**Initial Command:**

```text
ping 198.162.1.1
```

**Initial Result:**

- Packets Sent: 4
- Echo Replies Received: 0
- Packet Loss: 100%

**Root Cause:**

The incorrect destination IPv4 address was entered.

**Corrective Action:**

```text
ping 192.168.1.1
```

**Final Result:**

- Packets Sent: 4
- Echo Replies Received: 4
- Packet Loss: 0%

**Validation:**

Successful communication with the configured
default gateway was established.

**Status: RESOLVED**

---

### Troubleshooting Summary

 Incident | Issue | Corrective Action | Status 

 TR-001 | Invalid subnet mask | Corrected subnet mask | Resolved 
 TR-002 | Invalid ARP command | Corrected command syntax | Resolved 
 TR-003 | Incorrect destination IP | Corrected destination address | Resolved 

---

## 17 | Command Reference Library

 Command  Environment  Purpose 

 enable | Cisco IOS | Access privileged EXEC mode 
 configure terminal | Cisco IOS | Access global configuration  interface gigabitethernet 0/0 
 Cisco IOS | Select router interface 
 ip address | Cisco IOS | Configure IPv4 addressing 
 no shutdown | Cisco IOS | Enable network interface 
 show ip interface brief | Cisco IOS | Verify interfaces 
 show mac address-table | Cisco IOS | Examine learned MAC addresses 
 ipconfig | Endpoint CLI | Display network configuration 
 ping | Endpoint CLI | Test connectivity |
 arp -a | Endpoint CLI | Examine IP-to-MAC mappings

---

## 18 | Skills Demonstrated

### Network Administration

- Network topology design
- Cisco router configuration
- Switch interface verification
- IPv4 addressing
- Subnet configuration
- Default gateway configuration
- Cisco IOS CLI navigation
- Endpoint configuration

### Network Analysis

- ICMP connectivity testing
- Packet loss analysis
- ARP cache investigation
- MAC address table analysis
- IP and MAC address correlation
- Switch interface identification

### Technical Troubleshooting

- Configuration error identification
- Command syntax correction
- Incorrect destination identification
- Corrective action implementation
- Connectivity revalidation

### Professional Competencies

- Technical documentation
- Evidence collection
- Systematic investigation
- Configuration validation
- Root cause analysis
- Continuous technical development

---

## 19 | Cybersecurity & SOC Application

Understanding network infrastructure is foundational
to effective cybersecurity operations.

The techniques practiced during this lab are relevant
to the following security operations activities:

| SOC Activity | Related Lab Skill |

 Network alert investigation | IP address identification 
 Endpoint identification | IP-to-MAC correlation 
 Network investigation | MAC address table analysis 
 Connectivity diagnostics | ICMP testing |
 Network misconfiguration analysis | Interface verification 
 ARP spoofing investigation | ARP table analysis 
 Asset identification | Switch port correlation 
 Incident documentation | Evidence collection
 Root cause analysis | Technical troubleshooting 

This lab establishes foundational knowledge for
future training in security monitoring, network
traffic analysis and incident investigation.

No simulated cyberattack was investigated during
this exercise.

---

## 20 | Learning Outcomes

The exercise provided practical exposure to:

- Establishing a functional local area network.
- Configuring and activating router interfaces.
- Understanding the purpose of a default gateway.
- Verifying physical and logical connectivity.
- Understanding the difference between ARP tables
  and switch MAC address tables.
- Correlating network information across devices.
- Identifying and correcting technical errors.
- Documenting technical findings using evidence.

### Continued Development

Future networking exercises will focus on:

- Switch management configuration
- Complete endpoint-to-switch-port correlation
- VLAN configuration
- DHCP configuration
- DNS configuration
- Inter-VLAN routing
- Access control lists
- Network traffic and packet analysis
- Network security controls

---

## 21 | Supporting Evidence

 Evidence | File 

 Network Topology | <img width="1309" height="1375" alt="Network Topology" src="https://github.com/user-attachments/assets/7e60ac7c-14ad-464a-aaa6-5584d8d87023" />
 
 Router Configuration | [View]<img width="869" height="702" alt="Router Configuration" src="https://github.com/user-attachments/assets/12905b88-b84c-491b-8238-17de00fd32de" />

 Router Verification | [View] <img width="877" height="703" alt="Router Verification 2026-12-01 200027" src="https://github.com/user-attachments/assets/05002459-8625-4779-9a04-c6d9cf595aca" />

 Switch Verification | [View]<img width="879" height="695" alt="Switch Verification 2026-12-01 200443" src="https://github.com/user-attachments/assets/10eb6d47-6da1-4a2c-9055-8e680ba7623a" />

 PC1 Gateway Configuration | [View]<img width="882" height="704" alt="Cyber Gaurdian PC1 Configuration" src="https://github.com/user-attachments/assets/8625e2b6-e35c-427b-8e28-20ac441e7284" />

 PC2 Gateway Configuration | [View]<img width="879" height="699" alt="Cyber Gaurdian PC2 Configuration" src="https://github.com/user-attachments/assets/6ee12bf2-3f48-4808-b65a-63cffab63b94" />
 
 PC1 Connectivity Test | [View] <img width="882" height="704" alt="Cyber Gaurdian PC1 PING" src="https://github.com/user-attachments/assets/32932ee6-2e76-4838-aac9-48baef6e39fa" />

 PC2 Connectivity Test | [View]<img width="881" height="699" alt="Cyber Gaurdian PC2 PING" src="https://github.com/user-attachments/assets/15b51dff-0ca5-4f23-a94f-ca8b2c9d9537" />

 PC2 Gateway Test | [View] <img width="433" height="201" alt="CyberGaurdian PING to Router" src="https://github.com/user-attachments/assets/cd5e31b0-e136-403c-9771-98ca64712ed6" />

 PC1 ARP Table | [View]<img width="873" height="633" alt="CyberGaurdian ARP Verification PC1" src="https://github.com/user-attachments/assets/22eb31b5-84cb-4c8b-834c-ac34cf32d4aa" />
 
 PC2 ARP Table | [View]<img width="879" height="631" alt="Cyber Gaurdian ARP Verification PC2" src="https://github.com/user-attachments/assets/9a98167e-c2f7-4cdb-a1ce-8cf95f64c924" />

 Switch MAC Address Table | <img width="335" height="123" alt="MAC Address Table" src="https://github.com/user-attachments/assets/78b52d7a-7792-40b6-a0cd-d94817f68de0" />


### Original Packet Tracer Project

The original project can be opened using a compatible
version of Cisco Packet Tracer.

---

## 22 | Lab Conclusion

The implementation of a small local area network
provided hands-on experience in network design,
router configuration, endpoint configuration,
connectivity testing and network investigation.

The router interface was successfully activated,
three switch interfaces were verified as operational,
and both endpoints demonstrated successful
communication with the configured default gateway.

ARP and MAC address table analysis provided additional
visibility into network communication and device
identification.

Three technical errors were successfully corrected
and documented.

Direct endpoint IP verification, switch management
configuration and complete endpoint port correlation
remain areas for additional validation.

This exercise represents foundational practical
development in networking and cybersecurity.

---

**CyberGuardian | Cybersecurity Technical Portfolio**

**Driven by Growth, Innovation & Continuous Improvement.**

**ALWAYS • EVOLVE.**
