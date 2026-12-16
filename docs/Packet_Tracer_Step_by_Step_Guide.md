# 🛠️ Cisco Packet Tracer (.pkt) — Step-by-Step Lab Build Guide

Follow these steps in **Cisco Packet Tracer (v8.2 or higher)** to build, wire, configure, and verify the entire **Enterprise Banking Network Topology** and save it as `Enterprise_Banking_Network.pkt`.

---

## Step 1: Place Network Devices on the Workspace

| Zone | Device Name | Packet Tracer Model | Quantity |
| :--- | :--- | :--- | :--- |
| **ISP / WAN** | `ISP-A`, `ISP-B` | `2911` or `ISR4321` Router | 2 |
| **Perimeter Edge** | `HQ-EDGE-RTR1`, `HQ-EDGE-RTR2` | `ISR4321` Router | 2 |
| **Perimeter Firewall** | `HQ-ASA-NGFW-01`, `HQ-ASA-NGFW-02` | `ASA 5506-X` Firewall | 2 |
| **DMZ** | `DMZ-SW1`, `Web-Portal`, `Mobile-API` | `2960-24TT` Switch + 2 `Server-PT` | 3 |
| **Core Layer** | `HQ-CORE-L3-SW1`, `HQ-CORE-L3-SW2` | `3650-24PS` Multilayer Switch (add AC power supply!) | 2 |
| **Distribution Layer** | `HQ-DIST-SW1`, `HQ-DIST-SW2` | `3650-24PS` Multilayer Switch (add AC power supply!) | 2 |
| **Access Layer** | `ACC-DC`, `ACC-TELLER`, `ACC-CORP`, `ACC-SOC` | `2960-24TT` Switch | 4 |
| **End Hosts & Servers** | App, DB, Teller PC, ATM, SOC Server | `Server-PT` & `PC-PT` | 6+ |
| **Remote Branches** | `BR1-ISR4321-RTR`, `BR2-ISR4321-RTR` | `ISR4321` Router + `2960-24TT` + PCs | 2 Branches |

> **Important Note for Cisco 3650 Switches in Packet Tracer:** Open the physical tab of each `3650-24PS` switch and drag the **AC-POWER-SUPPLY** into the empty power slot, otherwise the switch will not boot!

---

## Step 2: Physical Cabling & Port Connections

1. **WAN & ISP Links (Copper Straight-Through / Cross-Over):**
   - `ISP-A (Gig0/0/0)` <---> `HQ-EDGE-RTR1 (Gig0/0/0)` (`203.0.113.0/30`)
   - `ISP-B (Gig0/0/0)` <---> `HQ-EDGE-RTR2 (Gig0/0/0)` (`198.51.100.0/30`)
   - `ISP-A (Gig0/0/1)` <---> `BR1-ISR4321-RTR (Gig0/0/0)` (`198.51.100.0/30`)
2. **Edge to ASA Firewall:**
   - `HQ-EDGE-RTR1 (Gig0/0/1)` <---> `HQ-ASA-NGFW-01 (Gig1/1 - OUTSIDE)`
   - `HQ-ASA-NGFW-01 (Gig1/2 - DMZ)` <---> `DMZ-SW1 (Gig0/1)`
   - `HQ-ASA-NGFW-01 (Gig1/3 - INSIDE)` <---> `HQ-CORE-L3-SW1 (Gig1/0/24)`
3. **Core Layer LACP EtherChannel:**
   - `HQ-CORE-L3-SW1 (Gig1/0/1 - 4)` <---> `HQ-CORE-L3-SW2 (Gig1/0/1 - 4)` (4 parallel Copper Cross-Over cables)
4. **Core to Distribution Layer:**
   - `HQ-CORE-L3-SW1 (Gig1/0/5)` <---> `HQ-DIST-SW1 (Gig1/0/1)`
   - `HQ-CORE-L3-SW1 (Gig1/0/6)` <---> `HQ-DIST-SW2 (Gig1/0/1)`
   - `HQ-CORE-L3-SW2 (Gig1/0/5)` <---> `HQ-DIST-SW1 (Gig1/0/2)`
   - `HQ-CORE-L3-SW2 (Gig1/0/6)` <---> `HQ-DIST-SW2 (Gig1/0/2)`
5. **Distribution to Access Switches:**
   - `HQ-DIST-SW1 (Gig1/0/10)` <---> `ACC-TELLER (Gig0/1)`
   - `HQ-DIST-SW2 (Gig1/0/10)` <---> `ACC-TELLER (Gig0/2)`

---

## Step 3: Load Device Configurations
Open the **CLI** tab of each device, enter `enable` -> `configure terminal`, and paste the matching configuration from the `/configs/` folder:
- `HQ-CORE-L3-SW1` -> `configs/01_HQ_Core_Switch_Config.cfg`
- `HQ-DIST-SW1` -> `configs/02_HQ_Distribution_Switch_Config.cfg`
- `ACC-TELLER` -> `configs/03_HQ_Access_Switch_Security.cfg`
- `HQ-ASA-NGFW-01` -> `configs/04_Perimeter_Firewall_ASA.cfg`
- `BR1-ISR4321-RTR` -> `configs/05_Branch_Router_IPsec_VPN.cfg`

---

## Step 4: End-to-End Verification & Failover Testing

1. **Test HSRP Gateway Redundancy:**
   - Ping `10.10.10.10` continuously from Teller PC (`10.10.30.10`): `ping -t 10.10.10.10`
   - Shut down `HQ-DIST-SW1` uplink interface (`shutdown`).
   - Verify packet loss is at most **1 ICMP packet** before `HQ-DIST-SW2` takes over as HSRP Active.
2. **Test PCI-DSS Zero-Trust Isolation:**
   - From Teller PC (`10.10.30.10`), try `ping 10.10.20.10` (Core Database).
   - Result must be **Destination Host Unreachable** (blocked by `TELLER_ISOLATION_ACL`).
3. **Test IPsec Site-to-Site VPN:**
   - From Branch 1 Teller (`10.20.10.10`), ping HQ App Server (`10.10.10.10`).
   - Run `show crypto ipsec sa` on `BR1-ISR4321-RTR` and verify `#pkts encrypt` and `#pkts decrypt` counters increment.
4. **Save Project:**
   - Click `File -> Save As -> Enterprise_Banking_Network.pkt` and upload it to your GitHub repository!
