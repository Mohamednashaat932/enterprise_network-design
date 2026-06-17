# 🌐 Enterprise Multi-Branch Network Project

> **GNS3 Topology | Multi-Site Enterprise Network**
> EIGRP · OSPF over GRE · VLANs · NAT/PAT · HSRP · EtherChannel · High Redundancy

---

## 📋 Project Overview

A production-grade enterprise network simulation with **3 branch sites** interconnected through ISP clouds via GRE tunnels, implementing dual-protocol routing, full Layer 2/3 redundancy, and security hardening.

| Item | Details |
|------|---------|
| **Simulator** | GNS3 |
| **Sites** | HQ-Riyadh · B-Mekka · B-Jeddah |
| **WAN** | ISP1 · ISP2 · ISP3 (Cloud NAT) |
| **GRE Tunnels** | tunnel1 (60.0.0.0/30) · tunnel2 (70.0.0.0/30) · tunnel3 (80.0.0.0/30) |
| **Internal Routing** | EIGRP |
| **Inter-site Routing** | OSPF over GRE |
| **NAT** | PAT (NAT Overload) on all border routers |
| **Gateway Redundancy** | HSRP Active/Standby on Distribution switches |
| **L2 Redundancy** | EtherChannel (LACP) + Rapid-PVST |
| **VLAN Management** | VTP Server/Client |
| **DHCP** | Local DHCP server per branch + ip helper-address |
| **Security** | SSH · Port Security · BPDU Guard · PortFast |

---

## 🗺️ Topology Overview

```
                    ISP3
                      |
B-Jeddah (1.130) ── ISP2 ──────── B-Mekka (1.128)
     |                                   |
     └────────── ISP1 ─────── HQ-Riyadh (1.129)
```

---

## 🏢 Sites

### 🔴 HQ — Riyadh
- **Distribution:** DIST1 + DIST2 — dual L3, HSRP Active/Standby
- **Access:** ACC-HR · ACC-IT · ACC-FIN · ACC-SALES · ACC-VOICE · SERVER-SWITCH
- **VLANs:** HR `192.168.10.0/24` · IT `192.168.20.0/24` · FIN `192.168.30.0/24` · SALES `192.168.40.0/24`

### 🕌 Branch — Mekka
- **Distribution:** DIST5 + DIST4 — dual L3, HSRP Active/Standby
- **Core L2:** IOU1 · IOU2
- **VLANs:** USERS `90.0.10.0/24` · IT `90.0.20.0/24` · HR `90.0.30.0/24` · SALES `90.0.40.0/24` · DC `90.0.99.0/24`

### 🕌 Branch — Jeddah
- **Distribution:** DIST3 · **Access:** B-1
- **VLANs:** HR `19.0.10.0/24` · IT `19.0.20.0/24` · FIN `19.0.30.0/24` · SALES `19.0.40.0/24` · SERVER `19.0.99.0/24`

---

## ⚙️ Key Features

### Dual Routing Protocol
- **EIGRP** — internal LAN routing within each site
- **OSPF** — inter-site routing running over GRE tunnels
- Route redistribution configured on all border routers

### High Redundancy Design
- Dual Distribution switches per site with **HSRP** virtual gateway per VLAN
- **EtherChannel (LACP)** between Distribution and Access layers
- Dual uplinks from every Access switch to both Distribution switches
- **Rapid-PVST** for fast STP convergence
- Dual ISP paths on Mekka and Jeddah

### Inter-VLAN Routing
- SVI method on all Distribution L3 switches (`ip routing`)
- No router-on-a-stick used

### DHCP
- Local DHCP server per branch
- `ip helper-address` on every SVI for relay across VLANs
- Static routes on border routers ensure DHCP return traffic reaches all subnets

### Security
| Feature | Where | Detail |
|---------|-------|--------|
| Telnet | Routers only (HQ-Riyadh · B-Mekka · B-Jeddah) | `transport input telnet` on VTY |
| Port Security | All access switch ports | Max 1 MAC, violation shutdown |
| Port Security | All access ports | Max 1 MAC, violation shutdown |
| BPDU Guard | PortFast access ports | Auto-shutdown on rogue switch |
| Enable Secret | All devices | Encrypted |

---

## 🛠️ Technologies

![Cisco](https://img.shields.io/badge/Cisco-IOS-1BA0D7?logo=cisco)
![GNS3](https://img.shields.io/badge/GNS3-Simulator-green)
![EIGRP](https://img.shields.io/badge/Routing-EIGRP-blue)
![OSPF](https://img.shields.io/badge/Routing-OSPF-orange)
![GRE](https://img.shields.io/badge/Tunnel-GRE-purple)
![HSRP](https://img.shields.io/badge/Redundancy-HSRP-red)
![EtherChannel](https://img.shields.io/badge/L2-EtherChannel-yellow)
![VTP](https://img.shields.io/badge/VLAN-VTP-lightgrey)
![NAT](https://img.shields.io/badge/NAT-PAT-critical)
![Telnet](https://img.shields.io/badge/Access-Telnet-blue)

---

## 👤 Author

**Muhamed** — Network Engineering Student | Cisco IOS | GNS3 & Packet Tracer
