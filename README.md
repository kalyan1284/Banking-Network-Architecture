# 🏦 Enterprise Banking System — Secure Multi-Tier Network Architecture

![Cisco](https://img.shields.io/badge/Cisco-Packet_Tracer_%2F_GNS3-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Security](https://img.shields.io/badge/Security-Zero_Trust_%7C_PCI--DSS-critical?style=for-the-badge)
![Routing](https://img.shields.io/badge/Routing-OSPF_%7C_BGP_%7C_HSRP-success?style=for-the-badge)
![VPN](https://img.shields.io/badge/WAN-IPsec_Site--to--Site_VPN-blueviolet?style=for-the-badge)

A production-grade, fault-tolerant, and PCI-DSS compliant **Enterprise Banking Network Infrastructure** designed using the **Cisco Three-Tier Hierarchical Model** (Core, Distribution, Access) combined with a **Demilitarized Zone (DMZ)**, **High Availability (HSRP/EtherChannel)**, **Multi-Area OSPF**, **BGP Dual-Homed ISP Failover**, and **Site-to-Site IPsec VPN** connectivity between Headquarters, Data Center, and Branch Offices.

---

## 📋 Table of Contents
1. [Project Overview & Business Objectives](#-project-overview--business-objectives)
2. [Network Topology & Architecture](#-network-topology--architecture)
3. [Interactive Topology Flow (Mermaid)](#-interactive-topology-flow-mermaid)
4. [IP Addressing & VLAN Segmentation Plan](#-ip-addressing--vlan-segmentation-plan)
5. [Security & Compliance (PCI-DSS / Zero-Trust)](#-security--compliance-pci-dss--zero-trust)
6. [High Availability & Redundancy](#-high-availability--redundancy)
7. [Repository Structure](#-repository-structure)
8. [How to Simulate in Cisco Packet Tracer](#-how-to-simulate-in-cisco-packet-tracer)
9. [Resume / CV Highlights](#-resume--cv-highlights)

---

## 🎯 Project Overview & Business Objectives
Financial institutions require **99.999% uptime**, strict data isolation, and encrypted inter-branch communications. This project models a complete enterprise banking network with:
- **Headquarters (HQ):** Executive offices, Teller counters, IT Operations, VoIP, and Guest Wi-Fi.
- **Core Data Center (DC):** Core Banking Application Servers, Database Clusters (isolated), HSM (Hardware Security Module), and Active Directory/RADIUS AAA servers.
- **DMZ (Demilitarized Zone):** Public-facing Internet Banking Web Portals, Mobile Banking API Gateways, and Reverse Proxies protected by Dual Next-Gen Firewalls (NGFW).
- **Branch Offices (Branch 1 & Branch 2):** Connected over redundant WAN links using **IPsec AES-256 Site-to-Site VPN** with GRE tunnels and **OSPF** dynamic routing.
- **ATM Network:** Dedicated isolated VLANs and encrypted VPN tunnels for off-site and on-site ATMs.

---

## 🏗️ Network Topology & Architecture

![Enterprise Banking Network Architecture](diagrams/banking_network_architecture.svg)

---

## 🔀 Interactive Topology Flow (Mermaid)

```mermaid
flowchart TB
    subgraph WAN["🌐 External WAN & Dual-Homed ISPs (eBGP AS 65001)"]
        ISPA["ISP-A Primary (AS 64512)"]
        ISPB["ISP-B Backup (AS 64513)"]
    end

    subgraph PERIMETER["🛡️ Perimeter Edge & Firewall HA"]
        EDGE1["HQ-EDGE-RTR1 (BGP + IPsec Hub)"]
        EDGE2["HQ-EDGE-RTR2 (BGP Failover)"]
        ASA["Cisco ASA / FTD NGFW Pair (Active/Standby)"]
    end

    subgraph DMZ["🔥 DMZ Zone (172.16.10.0/24)"]
        WEB["Internet Banking Web (172.16.10.10)"]
        API["Mobile API Gateway (172.16.10.20)"]
    end

    subgraph CORE["⚡ HQ Core & Distribution (OSPF Area 0)"]
        C1["CORE-L3-SW1"] <-->|40G LACP Po1| C2["CORE-L3-SW2"]
        D1["DIST-SW1 (HSRP Active)"]
        D2["DIST-SW2 (HSRP Standby)"]
    end

    subgraph ACCESS["🏢 Segmented Internal VLANs (10.10.0.0/16)"]
        V10["VLAN 10: Core App Servers"]
        V20["VLAN 20: Core DB + HSM (PCI-DSS)"]
        V30["VLAN 30: Teller Desks (802.1X)"]
        V40["VLAN 40: ATM Terminals (ISO-8583)"]
        V60["VLAN 60: SOC / SIEM / TACACS+"]
    end

    subgraph BRANCHES["🏦 Remote Branches (IKEv2 AES-256 IPsec VPN)"]
        BR1["Branch 01: Dhaka Gulshan (OSPF Area 1)"]
        BR2["Branch 02: Chittagong (OSPF Area 2)"]
    end

    ISPA & ISPB --> EDGE1 & EDGE2
    EDGE1 & EDGE2 --> ASA
    ASA --- WEB & API
    ASA --> C1 & C2
    C1 & C2 --> D1 & D2
    D1 & D2 --> V10 & V20 & V30 & V40 & V60
    EDGE1 -.->|IPsec AES-256 Tunnel0| BR1
    EDGE1 -.->|IPsec AES-256 Tunnel1| BR2
```

---

## 🌐 IP Addressing & VLAN Segmentation Plan

**Supernet Block:** `10.10.0.0/16` (Private RFC 1918 Space) | **DMZ Block:** `172.16.10.0/24`

| VLAN ID | Department / Zone | Subnet (CIDR) | Gateway (HSRP VIP) | Security & Access Policy |
| :--- | :--- | :--- | :--- | :--- |
| **VLAN 10** | Core Banking Servers | `10.10.10.0/24` | `10.10.10.1` | Restricted to App Middleware & Admin Jump Host only |
| **VLAN 20** | Core Database Cluster | `10.10.20.0/24` | `10.10.20.1` | **Highest Security (PCI-DSS)** — Zero direct user/DMZ access |
| **VLAN 30** | Teller & Branch Ops | `10.10.30.0/24` | `10.10.30.1` | Access to Core App UI & Payment Gateways only |
| **VLAN 40** | ATM Terminals | `10.10.40.0/24` | `10.10.40.1` | Isolated VRF / ACL; communicates strictly with ATM Switch Server |
| **VLAN 50** | Corporate & Finance | `10.10.50.0/24` | `10.10.50.1` | Standard corporate internet + internal ERP/Email |
| **VLAN 60** | IT & SOC Management | `10.10.60.0/24` | `10.10.60.1` | SSH/TACACS+/RADIUS/Syslog/SNMPv3 management access |
| **VLAN 70** | VoIP & IP Telephony | `10.10.70.0/24` | `10.10.70.1` | QoS Priority Queue (EF / DSCP 46) for crystal-clear voice |
| **VLAN 99** | Native / Blackhole | `10.10.99.0/24` | `N/A` | Unused switch ports parked here & administratively shut down |
| **DMZ** | Public Web / API | `172.16.10.0/24` | `172.16.10.1` | Exposed via Static NAT on Perimeter NGFW (HTTPS 443 only) |

---

## 🔒 Security & Compliance (PCI-DSS / Zero-Trust)

- **Micro-Segmentation & Extended ACLs:** Prevents lateral movement. If a Teller workstation (`VLAN 30`) or Guest device is compromised, it cannot ping, scan, or reach the Database cluster (`VLAN 20`) or Management plane (`VLAN 60`).
- **Site-to-Site IPsec VPN (IKEv2 / AES-256 / SHA-384 / DH Group 14):** All branch and ATM traffic traversing public ISP links is encrypted end-to-end.
- **Layer 2 Hardening:** `DHCP Snooping`, `IP Source Guard`, `Dynamic ARP Inspection (DAI)`, `Port Security` (Sticky MAC), `BPDU Guard`, and `Root Guard`.
- **AAA & Centralized Logging:** Role-Based Access Control (RBAC) via **TACACS+**, **SSHv2 only**, **NTP**, and real-time **Syslog** forwarding to the SOC SIEM server.

---

## ⚡ High Availability & Redundancy

| Layer / Protocol | Mechanism Used | Failover Time | Purpose |
| :--- | :--- | :--- | :--- |
| **ISP / WAN Edge** | Dual-Homed eBGP + IP SLA | `< 3 sec` | Automatic rerouting if primary ISP fails |
| **Firewall** | Active/Standby Stateful Failover | `< 1 sec` | Zero dropped banking sessions during firewall failover |
| **Core / Dist Links** | LACP EtherChannel (802.3ad) | `< 500 ms` | Link aggregation (4x10Gbps) & physical link redundancy |
| **Default Gateway** | HSRP with Preempt & Interface Tracking | `< 1 sec` | Seamless gateway switchover for Tellers & Servers |
| **Dynamic Routing** | Multi-Area OSPF (Area 0 Core, Area 1/2 Branches) | `< 1 sec` | Fast convergence & route summarization |

---

## 📁 Repository Structure

```text
Enterprise-Banking-Network-Architecture/
├── README.md                                  # Complete project documentation & Mermaid topology
├── dashboard/
│   └── index.html                             # Interactive Web Topology & VLAN/ACL Inspector Dashboard
├── diagrams/
│   └── banking_network_architecture.svg       # High-resolution vector architecture diagram
├── configs/
│   ├── 01_HQ_Core_Switch_Config.cfg           # Core L3 Switch (OSPF, LACP EtherChannel, SVI)
│   ├── 02_HQ_Distribution_Switch_Config.cfg   # Dist Switch (HSRP, Inter-VLAN Routing, Extended ACLs)
│   ├── 03_HQ_Access_Switch_Security.cfg       # Access Switch (Port-Security, DHCP Snooping, DAI, 802.1X)
│   ├── 04_Perimeter_Firewall_ASA.cfg          # NGFW / ASA (DMZ, NAT/PAT, Stateful Security Zones)
│   └── 05_Branch_Router_IPsec_VPN.cfg         # Branch Router (IKEv2 IPsec VPN, GRE, OSPF, BGP)
└── docs/
    ├── Packet_Tracer_Step_by_Step_Guide.md    # Complete step-by-step lab build & cabling guide (.pkt)
    └── Security_Audit_and_Verification.md     # Show commands, ping/traceroute tests & PCI-DSS checklist
```

---

## 🧪 How to Simulate in Cisco Packet Tracer
Follow the complete wiring, device selection, and CLI deployment guide in [`docs/Packet_Tracer_Step_by_Step_Guide.md`](docs/Packet_Tracer_Step_by_Step_Guide.md) or open [`dashboard/index.html`](dashboard/index.html) in any browser to inspect zones, subnets, and security policies interactively.

---

## 📄 Resume / CV Highlights

> **Enterprise Banking Network Architecture & Zero-Trust Security Design** | *Cisco IOS, OSPF, BGP, HSRP, IPsec VPN, ASA Firewall*
> - Designed and simulated a PCI-DSS compliant 3-tier enterprise banking network connecting HQ, Core Data Center, DMZ, and remote branches with 99.99% high availability using HSRP, LACP EtherChannel, and dual-homed BGP.
> - Engineered strict VLAN micro-segmentation, stateful firewall zones, Extended ACLs, and Layer 2 hardening (DAI, DHCP Snooping, Port Security) to isolate Core Banking Databases and ATM networks.
> - Configured AES-256 IKEv2 Site-to-Site IPsec VPN tunnels over redundant WAN links for encrypted inter-branch financial transactions.
