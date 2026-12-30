# Cisco Packet Tracer Enterprise Networking Labs

![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=flat-square&logo=cisco&logoColor=white)
![Level](https://img.shields.io/badge/Level-CCNA%20Enterprise-2E8B57?style=flat-square)
![Topics](https://img.shields.io/badge/Topics-Routing%20%7C%20Switching%20%7C%20Security-4A5568?style=flat-square)
![Labs](https://img.shields.io/badge/Labs-22%20Topologies-orange?style=flat-square)

A structured, hands-on portfolio of **Cisco Packet Tracer (`.pkt`)** labs demonstrating **CCNA-level** enterprise network design, Cisco IOS CLI configuration, and troubleshooting—spanning IPv4 VLSM subnetting, Layer 2 switching & redundancy, dynamic routing protocols, and network security.

---

## Table of Contents

- [Repository Structure](#repository-structure)
- [Featured Case Studies](#featured-case-studies)
- [Complete Lab Catalog](#complete-lab-catalog)
  - [1. Subnetting & Network Services](#1-subnetting--network-services)
  - [2. Switching & Redundancy](#2-switching--redundancy)
  - [3. Routing Protocols](#3-routing-protocols)
  - [4. Network Security](#4-network-security)
- [Sample Cisco IOS Configurations](#sample-cisco-ios-configurations)
- [Verification & Troubleshooting Commands](#verification--troubleshooting-commands)
- [How to Use](#how-to-use)

---

## Repository Structure

```text
cisco-packet-tracer-labs/
├── 01-Subnetting-and-Services/
├── 02-Switching-and-Redundancy/
├── 03-Routing-Protocols/
├── 04-Network-Security/
├── images/
│   ├── ospf-multi-area-eigrp.png
│   ├── extended-acl-policy.png
│   ├── aaa-radius-tacacs.png
│   └── stp-hierarchical.png
└── README.md
```

---

## Featured Case Studies

### 1. Multi-Area OSPF & EIGRP Integration (ABR / ASBR)
![Multi-Area OSPF & EIGRP](images/ospf-multi-area-eigrp.png)

* **Objective:** Design a scalable enterprise routing backbone segmented into multiple OSPF areas (`Area 0`, `Area 1`, `Area 2`) and connect it to an external EIGRP autonomous system.
* **Key Roles:** Configured **ABR (Area Border Router)** on `R2` and `R3` to summarize and advertise inter-area routes, and **ASBR (Autonomous System Boundary Router)** on `R5` to bridge OSPF with EIGRP (`R6`).
* **Lab File:** `03-Routing-Protocols/ospf-multi-area-and-eigrp-redistribution.pkt`

---

### 2. Extended ACL — Bidirectional LAN & Internet Security Policy
![Extended ACL Policy](images/extended-acl-policy.png)

* **Objective:** Enforce strict Layer 3/4 traffic filtering between an internal corporate LAN (`192.168.1.0/24`, `192.168.3.0/24`) and external Internet servers (`3.3.3.0/24`, `4.4.4.0/24`).
* **Applied Policy:**
  1. Allow external Internet hosts to access **only HTTP (port 80)** on the internal LAN Web Server.
  2. Permit internal workstations (`PC2`, `PC3`) to access external **Web** and **FTP** servers.
  3. Explicitly drop all other unauthorized traffic (`implicit deny any`).
* **Lab File:** `04-Network-Security/extended-acl-lan-internet-policy.pkt`

---

### 3. Centralized AAA Authentication (RADIUS & TACACS+)
![AAA RADIUS and TACACS+](images/aaa-radius-tacacs.png)

* **Objective:** Replace local device authentication with centralized **Authentication, Authorization, and Accounting (AAA)** across multiple network routers and switches.
* **Key Implementation:** Integrated an AAA Server (`192.168.1.40`) supporting both **RADIUS** (`R1`, `R3`) and **TACACS+** (`R2`, `SW1`) to secure administrative VTY/console access.
* **Lab File:** `04-Network-Security/aaa-radius-tacacs-authentication.pkt`

---

### 4. Redundant Hierarchical STP Topology
![Hierarchical STP Topology](images/stp-hierarchical.png)

* **Objective:** Prevent Layer 2 switching loops while maintaining high availability across a 3-tier redundant switch architecture (Core/Distribution/Access).
* **Key Concepts:** Root Bridge election, Root/Designated/Alternate port roles, and automatic failover verification when primary uplinks go down.
* **Lab File:** `02-Switching-and-Redundancy/stp-redundant-hierarchical-topology.pkt`

---

## Complete Lab Catalog

### 1. Subnetting & Network Services
*Directory: `01-Subnetting-and-Services/`*

| Lab File | Key Concepts |
| :--- | :--- |
| `soho-wireless-dsl-network.pkt` | SOHO topology with Wireless Router, DSL Modem, and centralized DNS/DHCP/Web services |
| `vlsm-ip-subnetting-enterprise.pkt` | Enterprise VLSM subnetting designed around departmental host requirements (Sales, Production, Design, HR) |
| `dhcp-server-and-relay.pkt` | Centralized DHCP server configuration with multi-network DHCP Relay (`ip helper-address`) |
| `dns-and-web-server.pkt` | Inter-network DNS name resolution and HTTP Web Server communication |
| `ntp-and-syslog-server.pkt` | Network Time Protocol (NTP) clock synchronization and centralized Syslog logging |

### 2. Switching & Redundancy
*Directory: `02-Switching-and-Redundancy/`*

| Lab File | Key Concepts |
| :--- | :--- |
| `vlan-segmentation-and-trunking.pkt` | VLAN creation, access port assignment, and IEEE 802.1Q trunking across switches |
| `vtp-server-client-transparent.pkt` | VLAN Trunking Protocol (VTP) domain with Server, Client, and Transparent modes |
| `inter-vlan-routing-multilayer-switch.pkt` | Inter-VLAN routing using Layer 3 Multilayer Switch SVIs (`ip routing`) |
| `inter-vlan-routing-router-on-a-stick.pkt` | Inter-VLAN routing using Router-on-a-Stick subinterfaces (`encapsulation dot1Q`) |
| `stp-redundant-hierarchical-topology.pkt` | Spanning Tree Protocol (STP) port states and loop prevention in a 3-tier redundant design |
| `cdp-and-lldp-discovery.pkt` | Layer 2 neighbor discovery using Cisco Discovery Protocol (CDP) and LLDP (including IP Phone) |

### 3. Routing Protocols
*Directory: `03-Routing-Protocols/`*

| Lab File | Key Concepts |
| :--- | :--- |
| `branch-to-branch-basic-routing.pkt` | Site-to-site routing between two corporate branch offices (Istanbul – Ankara) |
| `static-routing-multi-hop.pkt` | Multi-hop IPv4 static routing across multiple routers |
| `administrative-distance-rip-vs-ospf.pkt` | Best-path selection comparing Administrative Distance between RIP (120) and OSPF (110) |
| `ospf-single-area-serial.pkt` | Single-Area OSPF (Area 0) over redundant serial WAN links |
| `ospf-dr-bdr-election.pkt` | OSPF Designated Router (DR) and Backup Designated Router (BDR) election via interface priority |
| `ospf-multi-area-and-eigrp-redistribution.pkt` | Multi-Area OSPF (Area 0, 1, 2) with ABR/ASBR roles and EIGRP integration |

### 4. Network Security
*Directory: `04-Network-Security/`*

| Lab File | Key Concepts |
| :--- | :--- |
| `standard-acl-filtering.pkt` | Source-IP-based traffic filtering using Standard Access Control Lists (ACLs) |
| `extended-acl-lan-internet-policy.pkt` | Granular protocol/port-based Extended ACLs controlling bidirectional LAN–Internet traffic |
| `nat-static-and-pat.pkt` | Inside/Outside Network Address Translation (Static NAT / PAT) |
| `nat-dynamic-pool.pkt` | Dynamic NAT configuration using a public IP address pool |
| `switch-port-security.pkt` | Layer 2 Switch Port Security for MAC address limiting and violation handling |
| `aaa-radius-tacacs-authentication.pkt` | Centralized Authentication, Authorization, and Accounting (AAA) using RADIUS and TACACS+ |

---

## Sample Cisco IOS Configurations

Below are representative CLI snippets implemented across these labs:

<details>
<summary><strong>Multi-Area OSPF & Route Redistribution (ASBR)</strong></summary>

```ios
router ospf 1
 router-id 5.5.5.5
 network 10.0.4.0 0.0.0.255 area 2
 redistribute eigrp 100 subnets

router eigrp 100
 no auto-summary
 network 10.0.5.0 0.0.0.255
 redistribute ospf 1 metric 10000 100 255 1 1500
```
</details>

<details>
<summary><strong>Extended ACL — Granular HTTP & FTP Policy</strong></summary>

```ios
ip access-list extended INTERNET-TO-LAN
 permit tcp any host 192.168.1.10 eq www
 deny ip any any

interface GigabitEthernet0/1
 ip access-group INTERNET-TO-LAN in
```
</details>

<details>
<summary><strong>AAA Configuration (TACACS+ & RADIUS)</strong></summary>

```ios
aaa new-model
tacacs-server host 192.168.1.40 key CiscoLabKey
aaa authentication login default group tacacs+ local

line vty 0 4
 login authentication default
 transport input ssh
```
</details>

<details>
<summary><strong>Switch Port Security</strong></summary>

```ios
interface range FastEthernet0/1 - 3
 switchport mode access
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation restrict
```
</details>

---

## Verification & Troubleshooting Commands

Each lab was validated using standard Cisco IOS `show` and connectivity commands:

| Domain | Key Verification Commands |
| :--- | :--- |
| **Switching & STP** | `show vlan brief`, `show interfaces trunk`, `show spanning-tree`, `show vtp status` |
| **Routing (OSPF/EIGRP)** | `show ip route`, `show ip ospf neighbor`, `show ip ospf interface`, `show ip protocols` |
| **Security (ACL / NAT / AAA)** | `show access-lists`, `show ip nat translations`, `show port-security interface`, `show aaa sessions` |
| **Services & Discovery** | `show cdp neighbors detail`, `show lldp neighbors`, `show ntp status`, `show logging` |

---

## How to Use

1. Install **Cisco Packet Tracer** (v8.x or newer recommended).
2. Clone this repository:
   ```bash
   git clone https://github.com/<mehmetbulut02>/cisco-packet-tracer-labs.git
   ```
3. Open any `.pkt` file in Cisco Packet Tracer to inspect the running configurations (`show running-config`) and test end-to-end connectivity.