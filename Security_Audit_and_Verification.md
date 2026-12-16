# 🔍 Network Verification, Testing & PCI-DSS Security Audit

## 1. Connectivity & Isolation Verification Matrix

| Source Zone | Destination Zone | Protocol / Port | Expected Result | Security Control |
| :--- | :--- | :--- | :--- | :--- |
| Internet User | DMZ Web Portal (`172.16.10.10`) | HTTPS (TCP/443) | **PERMIT** | Static NAT + `OUTSIDE_TO_DMZ` ACL |
| Internet User | Core DB (`10.10.20.10`) | Any | **DENY (Dropped)** | Stateful Firewall Default Deny |
| DMZ Web Portal | Core App Server (`10.10.10.10`) | HTTPS (TCP/8443) | **PERMIT** | `DMZ_TO_INSIDE` Middleware Rule |
| DMZ Web Portal | Core DB (`10.10.20.10`) | Oracle/SQL (1521/5432) | **DENY (Logged)** | Zero-Trust Tier Isolation |
| Teller PC (`VLAN 30`) | Core App Server (`10.10.10.10`) | HTTPS (TCP/443) | **PERMIT** | `TELLER_ISOLATION_ACL` |
| Teller PC (`VLAN 30`) | Core DB (`10.10.20.10`) | ICMP / SSH / SQL | **DENY (Logged)** | `PCI_DATABASE_OUTBOUND` ACL |
| ATM Terminal (`VLAN 40`) | ATM Switch (`10.10.10.85`) | ISO-8583 (TCP/8583) | **PERMIT** | `ATM_STRICT_ACL` |
| Branch 1 Teller | HQ Core App (`10.10.10.10`) | HTTPS (TCP/443) | **PERMIT (Encrypted)** | IKEv2 AES-256 IPsec VPN + OSPF |

---

## 2. Key Cisco IOS Verification Outputs

### A. HSRP Gateway Failover Check (`HQ-DIST-SW1# show standby brief`)
```text
Interface   Grp  Pri P State   Active          Standby         Virtual IP
Vl10        10   110 P Active  local           10.10.10.3      10.10.10.1
Vl20        20   110 P Active  local           10.10.20.3      10.10.20.1
Vl30        30   110 P Active  local           10.10.30.3      10.10.30.1
Vl40        40   110 P Active  local           10.10.40.3      10.10.40.1
```

### B. IPsec Site-to-Site VPN Encryption Check (`BR1-ISR4321-RTR# show crypto ipsec sa`)
```text
interface: Tunnel0
    Crypto map tag: Tunnel0-head-0, local addr 198.51.100.2
   protected vrf: (none)
   local  ident (addr/mask/prot/port): (198.51.100.2/255.255.255.255/47/0)
   remote ident (addr/mask/prot/port): (203.0.113.1/255.255.255.255/47/0)
   #pkts encaps: 14820, #pkts encrypt: 14820, #pkts digest: 14820
   #pkts decaps: 14795, #pkts decrypt: 14795, #pkts verify: 14795
   inbound esp sas:
     spi: 0x9A4F21B8(2588877240)
     transform: esp-256-aes esp-sha384-hmac
```
