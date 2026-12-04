# PT-004 — Cloud-Connected Network Deployment & Traffic Analysis

## 01 — Project Overview

<img width="1848" height="1343" alt="Cloud Connected Network Topology" src="https://github.com/user-attachments/assets/b0a6707e-c7d2-4d82-9687-b06e1cd67c68" />


Designed, configured, deployed and troubleshot a simulated cloud-connected network using Cisco Packet Tracer. The project established communication between a private local network and remotely hosted DNS and web services through a simulated ISP infrastructure.

## 02 — Project Objective

- Establish connectivity between multiple networks.
- Configure enterprise router interfaces.
- Configure WAN and LAN addressing.
- Deploy DNS and web services.
- Establish wired and wireless access to remote services.
- Investigate network traffic and troubleshoot connectivity failures.

## 03 — Tools & Technologies

- Cisco Packet Tracer
- Cisco IOS CLI
- Cisco 2911 Router
- Cisco 2960-24TT Switches
- HomeRouter-PT-AC
- Server-PT
- IPv4
- DHCP
- DNS
- HTTP / HTTPS
- NAT
- ARP
- ICMP
- UDP

## 04 — Network Architecture

Simulated Cloud Network:

DNS Server and Web Server → Cloud Switch → ISP Router → Home Router → Local Switch → Desktop PC

The wireless laptop connects directly to the Home Router.

## 05 — Equipment Inventory

- 1 Cisco 2911 ISP Router
- 1 Home Router
- 2 Cisco 2960 Switches
- 2 Server-PT devices
- 1 Desktop PC
- 1 Wireless Laptop
- 1 Cloud-PT device reserved for future WAN exercises

## 06 — Network Addressing

- Local Network: 192.168.10.0/24
- WAN Network: 198.51.100.0/30
- Cloud Network: 203.0.113.0/24

External addresses and the .test domain are reserved for documentation and testing.

## 07 — IP Address Assignments

- Home Router LAN: 192.168.10.1
- Home Router WAN: 198.51.100.2
- ISP Router Gi0/0: 198.51.100.1
- ISP Router Gi0/1: 203.0.113.1
- Cloud Switch VLAN 1: 203.0.113.2
- DNS Server: 203.0.113.10
- Web Server: 203.0.113.20
- Desktop and Laptop: DHCP

## 08 — Physical Connections

- ISP Router Gi0/0 → Home Router Internet Port
- ISP Router Gi0/1 → Cloud Switch Fa0/1
- Cloud Switch Fa0/2 → DNS Server Fa0
- Cloud Switch Fa0/3 → Web Server Fa0
- Home Router LAN Port → Local Switch Fa0/1
- Local Switch Fa0/2 → Desktop PC
- Home Router Wireless → Laptop

## 09 — ISP Router Configuration

Commands executed:

```
enable
configure terminal
hostname Cyber-ISP-Router
interface gigabitEthernet 0/0
ip address 198.51.100.1 255.255.255.252
no shutdown
exit
interface gigabitEthernet 0/1
ip address 203.0.113.1 255.255.255.0
no shutdown
end
show ip interface brief
copy running-config startup-config
```

## 10 — Cloud Switch Configuration

Commands executed:

```
enable
configure terminal
hostname Cyber-Cloud-Switch
interface vlan 1
ip address 203.0.113.2 255.255.255.0
no shutdown
exit
ip default-gateway 203.0.113.1
end
show ip interface brief
ping 203.0.113.1
copy running-config startup-config
```

## 11 — DNS Server Configuration

Static IPv4 configuration:

- IP Address: 203.0.113.10
- Subnet Mask: 255.255.255.0
- Default Gateway: 203.0.113.1
- DNS Server: 203.0.113.10

DNS service enabled through the Services tab.

## 12 — DNS Resource Record

- Record Type: A Record
- Domain Name: [www.cyberguardian.test](http://www.cyberguardian.test)
- Resolved Address: 203.0.113.20

Successfully tested domain name resolution.

## 13 — Web Server Configuration

- IP Address: 203.0.113.20
- Subnet Mask: 255.255.255.0
- Default Gateway: 203.0.113.1
- DNS Server: 203.0.113.10
- HTTP Service: Enabled
- HTTPS Service: Enabled

## 14 — Home Router WAN Configuration

- Connection Type: Static
- IPv4 Address: 198.51.100.2
- Subnet Mask: 255.255.255.252
- Default Gateway: 198.51.100.1
- DNS Server: 203.0.113.10

## 15 — DHCP Configuration

The Home Router provided automatic IP addressing to local endpoints.

The DHCP DNS configuration was updated to distribute the cloud DNS server address.

Client verification commands:

```
ipconfig /release
ipconfig /renew
ipconfig /all
```

## 16 — Connectivity Verification

Commands executed from local endpoints:

```
ping 192.168.10.1
ping 198.51.100.1
ping 203.0.113.1
ping 203.0.113.10
ping 203.0.113.20
```

All destination connectivity tests passed.

## 17 — Application Service Verification

Successfully accessed the simulated website using:

```
http://203.0.113.20
http://www.cyberguardian.test
```

Wireless endpoint HTTP and HTTPS validation also passed based on the completed lab tests.

## 18 — Routing Table Investigation

Command executed:

```
show ip route
```

Verified directly connected networks:

- 198.51.100.0/30 — GigabitEthernet0/0
- 203.0.113.0/24 — GigabitEthernet0/1

Both networks were present in the ISP router's routing table.

## 19

## 20 — Network Troubleshooting

**Incident 01 — Incorrect Switch IP Address**

Observed address: 203.0.133.2

Corrected address: 203.0.113.2

**Incident 02 — Disabled Router Interface**

The ISP router's cloud-facing interface was unassigned and administratively down.

Assigned the correct IP address and enabled the interface using the no shutdown command.

**Incident 03 — Incorrect Physical Port Assignment**

The WAN and cloud-facing router connections were reversed.

Reconnected both cables to their designated interfaces and verified successful communication.

**Incident 04 — Missing Client DNS Configuration**

The desktop initially displayed a DNS server address of 0.0.0.0.

Updated DHCP DNS settings, renewed the client configuration and successfully verified DNS resolution.

**Incident 05 — ICMP Host Unreachable**

Observed ICMP Type 3, Code 1 during packet investigation.

Investigated routing tables, ARP mappings, server reachability and client DNS configuration.

Subsequent connectivity and DNS tests passed. The precise cause of the original ICMP error was not conclusively established.

## 21 — DNS Packet Investigation

Used Packet Tracer Simulation Mode to observe DNS request and response traffic.

Command executed:

```
nslookup www.cyberguardian.test
```

Successfully observed the DNS request travel through the network to the DNS server and return to the desktop.

Observed outbound packet at the ISP router:

- Source IP: 198.51.100.2
- Destination IP: 203.0.113.10
- Protocol: UDP
- IP Protocol Number: 17
- Source Port: 1027
- Destination Port: 53
- TTL: 126

Preliminary verdict: Expected network activity consistent with an authorized DNS request.

## 22 — NAT Investigation

The DNS packet observed at the ISP router contained the Home Router's WAN address as its source address.

This is consistent with source NAT.

A direct inbound and outbound packet comparison at the Home Router remains a follow-up investigation.

## 23 — Cybersecurity Relevance

This project strengthened practical skills in:

- Network traffic analysis
- Network troubleshooting
- Protocol identification
- IP and MAC address correlation
- DNS investigation
- Routing table interpretation
- ICMP error analysis
- Network infrastructure deployment
- Evidence-based investigation
- Technical documentation

These competencies support SOC alert triage, network security monitoring and incident investigation.

## 24 — Skills Demonstrated

- Network architecture deployment
- Cisco IOS administration
- Router and switch configuration
- Static IP addressing
- DHCP troubleshooting
- WAN and LAN configuration
- DNS administration
- Web service deployment
- Packet inspection
- Root cause investigation
- Connectivity validation

## 25 — Project Results

Successfully deployed and verified a simulated multi-network environment supporting wired and wireless access to remotely hosted DNS and web services.

Core deployment: Completed.

Follow-up analytical exercises:

- TCP three-way handshake analysis
- HTTP packet inspection
- Direct NAT translation comparison
- DNS application header analysis

## 26 — Supporting Evidence

Supporting screenshots and the Packet Tracer project file will be maintained in the project directory.

Evidence includes network topology, interface configurations, routing tables, ARP mappings, DNS configuration, successful connectivity tests and packet analysis.

## 27 — Professional Development

This project represents continued hands-on development in networking, system administration, cybersecurity operations and technical troubleshooting.  I am continuing to grow, self-taught and utilizing the web a lot for guidance and information.&#x20;

**PROJECT CYBERGUARDIAN**

**LEARN • BUILD • INVESTIGATE • MASTER**

**ALWAYS • EVOLVE**
