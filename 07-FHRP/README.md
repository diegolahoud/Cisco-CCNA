# Lab 07: First Hop Redundancy Protocol (FHRP) - HSRP

## Overview
The primary objective of this lab is to configure a high-availability network design using Cisco's proprietary First Hop Redundancy Protocol (FHRP): **Hot Standby Router Protocol (HSRP)**. By assigning a Virtual Gateway IP address shared between Active and Standby routers, end hosts maintain uninterrupted connectivity even if the primary default gateway fails.

---

## Subnet Scheme (VLSM)

*Note: Subnets are allocated starting with the largest host requirements first.*

- **LAN 1:** `192.168.0.0/24` (255.255.255.0)
- **LAN 2:** `192.168.1.0/24` (255.255.255.0) – *HSRP Subnet*
- **LAN 3:** `192.168.2.0/29` (255.255.255.248) – *Point-to-Point Link (RS2 ↔ RS3)*
- **LAN 4:** `192.168.2.8/29` (255.255.255.248) – *Point-to-Point Link (RS1 ↔ RS3)*

---

## Equipment

- **1 x Cisco Router:** `RS1` (Cisco 2901) – HSRP Active (Priority 102, Preempt)
- **1 x Cisco Router:** `RS2` (Cisco 2901) – HSRP Standby (Priority 101, Preempt)
- **1 x Cisco Router:** `RS3` (Cisco 2911) – Core/Distribution Router
- **2 x Cisco Switches:** `SW1`, `SW2` (Cisco 2960) – Access Layer Switches
- **3 x Host PCs:**
  - `PC0` – LAN 2 Host
  - `PC1` – LAN 2 Host
  - `PC2` – LAN 1 Host

---

## Initial Topology & Addressing Table

| Device | Interface | IP Address | Subnet Mask | Default Gateway 
| :--- | :--- | :--- | :--- | :--- | :--- |
| **RS1** | G0/1 | `192.168.1.2` | `255.255.255.0` | N/A |
| **RS1** | G0/0 | `192.168.2.9` | `255.255.255.248` | N/A | Point-to-Point Link (LAN 4) |
| **RS2** | G0/0 | `192.168.1.1` | `255.255.255.0` | N/A |
| **RS2** | G0/1 | `192.168.2.1` | `255.255.255.248` | N/A | Point-to-Point Link (LAN 3) |
| **RS3** | G0/2 | `192.168.0.1` | `255.255.255.0` | N/A | Gateway for LAN 1 |
| **RS3** | G0/1 | `192.168.2.2` | `255.255.255.248` | N/A | Point-to-Point Link (LAN 3) |
| **RS3** | G0/0 | `192.168.2.10` | `255.255.255.248` | N/A | Point-to-Point Link (LAN 4) |
| **PC0** | NIC | `192.168.1.3` | `255.255.255.0` | `192.168.1.1` |
| **PC1** | NIC | `192.168.1.4` | `255.255.255.0` | `192.168.1.1` |
| **PC2** | NIC | `192.168.0.2` | `255.255.255.0` | `192.168.0.1` | LAN 1 Host |

---

## Commands

1) Adding the static routes in RS1 and RS2

! RS1
```cisco
RS1(config)#ip route 192.168.0.0 255.255.255.0 192.168.2.10
```

! RS2
```cisco
RS2(config)#ip route 192.168.0.0 255.255.255.0 192.168.2.2
```

! RS3
```cisco
RS3(config)#ip route 192.168.1.0 255.255.255.0 192.168.2.1 
RS3(config)#ip route 192.168.1.0 255.255.255.0 192.168.2.9
```

! At this point, all the PCs should be able to ping each other with the default gateway of the RS2 (192.168.1.1). The problem on the LAN2 is that if RS2 goes down, they will not be able to have a default gateway and connect to external networks. This is where FHRP fixes the problem by adding a virtual IP default gateway (192.168.1.100)


2) Adding FHRP/HSRP

! RS1
```cisco
RS1(config)#int gig0/1
RS1(config-if)#standby 1 ip 192.168.1.100
RS1(config-if)#standby 1 priority 101
RS1(config-if)#standby 1 preempt 
```

! RS2
```cisco
RS2(config)#int g0/0
RS2(config-if)#standby 1 ip 192.168.1.100
RS2(config-if)#standby 1 priority 102
RS2(config-if)#standby 1 preempt 
```

> **Notes:** Remember to change the default gateway for PC0 and PC1 to the virtual IP

---

## Final Topology & Addressing Table

| Device | Interface | IP Address | Subnet Mask | Default Gateway | HSRP Role / Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **RS1** | G0/1 | `192.168.1.2` | `255.255.255.0` | N/A | **Standby** (Priority: 101, Preempt, VIP: `192.168.1.100`) |
| **RS1** | G0/0 | `192.168.2.9` | `255.255.255.248` | N/A | Point-to-Point Link (LAN 4) |
| **RS2** | G0/0 | `192.168.1.1` | `255.255.255.0` | N/A | **Active** (Priority: 102, Preempt, VIP: `192.168.1.100`) |
| **RS2** | G0/1 | `192.168.2.1` | `255.255.255.248` | N/A | Point-to-Point Link (LAN 3) |
| **RS3** | G0/2 | `192.168.0.1` | `255.255.255.0` | N/A | Gateway for LAN 1 |
| **RS3** | G0/1 | `192.168.2.2` | `255.255.255.248` | N/A | Point-to-Point Link (LAN 3) |
| **RS3** | G0/0 | `192.168.2.10` | `255.255.255.248` | N/A | Point-to-Point Link (LAN 4) |
| **PC0** | NIC | `192.168.1.3` | `255.255.255.0` | `192.168.1.100` | LAN 2 Host (Uses HSRP Virtual Gateway) |
| **PC1** | NIC | `192.168.1.4` | `255.255.255.0` | `192.168.1.100` | LAN 2 Host (Uses HSRP Virtual Gateway) |
| **PC2** | NIC | `192.168.0.2` | `255.255.255.0` | `192.168.0.1` | LAN 1 Host |

---