# Lab 13: VLAN Trunking Protocol (VTP)

## Overview
In this lab, we will be implementing the VLAN Trunking Protocol (VTP) to reduce administrative overhead when managing VLANs across an organization's switched network. 

## Equipment
- **2 x 3650 Core Switches:** `Core1`, `Core2`
- **2 x Multilayer Distribution Switches:** `MLS1-DS`, `MLS2-DS`
- **2 x 2960 Edge Switches:** `Edge1`, `Edge2`
- **3 x Host PCs:** `PC0`, `PC1`, `PC2`

## Subnet & VLAN Scheme
- **VLAN 10:** `192.168.0.0/24`
- **VLAN 20:** `192.168.1.0/24`
- **VLAN 30:** `192.168.2.0/24` 

## Topology & Addressing

### Host Addressing Table
| Device | Interface | IP Address | Subnet Mask | Default Gateway | Connection / Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PC0** | NIC | `192.168.0.10` | `255.255.255.0` | `192.168.0.1` | Connected to `Edge1` (Fa0/1) |
| **PC1** | NIC | `192.168.1.10` | `255.255.255.0` | `192.168.1.1` | Connected to `Edge2` (Fa0/1) |
| **PC2** | NIC | `192.168.2.10` | `255.255.255.0` | `192.168.3.1` | Connected to `Edge2` (Fa0/2) |


### Switch Interconnection Table
| Device 1 | Interface 1 | Device 2 | Interface 2 | Link Type |
| :--- | :--- | :--- | :--- | :--- |
| **Edge1** | Gig0/1 | **MLS1-DS** | Gig0/1 | Trunk (Edge to Dist) |
| **MLS1-DS** | Gig0/2 | **Core1** | Gig1/0/2 | Trunk (Dist to Core) |
| **Core1** | Gig1/0/1 | **Core2** | Gig1/0/1 | Trunk (Core to Core) |
| **Core2** | Gig1/0/2 | **MLS2-DS** | Gig0/2 | Trunk (Core to Dist) |
| **MLS2-DS**| Gig0/1 | **Edge2** | Gig0/1 | Trunk (Dist to Edge) |

---

## A) Configure VTP
*(Configuration steps to be added)*

## B) Configure Trunking
*(Configuration steps to be added)*

## C) Configure VLANs
*(Configuration steps to be added)*

## D) Verify VTP and VLAN Configurations
*(Configuration steps to be added)*