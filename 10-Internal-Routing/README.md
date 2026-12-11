# Lab 10: Open Shortest Path First (OSPF) – Internal Routing Lab

## Overview
This lab demonstrates **OSPF (Open Shortest Path First)** dynamic routing in Cisco Packet Tracer. The network uses **inter-VLAN routing** to forward traffic between `PC0` (VLAN 5) and `PC1` (VLAN 10), while a centralized DHCP server on VLAN 99 dynamically assigns IP addresses to end devices.

## Equipment
| Quantity | Device Type | Model | Hostnames |
| :--- | :--- | :--- | :--- |
| 4 | Router | Cisco 2901 | `R1`, `R2`, `R3`, `R4` |
| 2 | Switch | Cisco Catalyst 2960 | `SW1`, `SW2` |
| 2 | End Device | PC | `PC0`, `PC1` |
| 1 | Server | Generic Server | `DHCP` |

## Network Topology & Addressing

| Device | Interface | IP Address | Subnet | Connected To |
| :--- | :--- | :--- | :--- | :--- |
| **R1** | `Gig0/1` | `192.168.0.1/24` | `192.168.0.0/24` | LAN 1 (`SW1`) |
| **R1** | `Gig0/0` | `192.168.2.2/30` | `192.168.2.0/30` | `R2` (`Gig0/0`) |
| **R2** | `Gig0/0` | `192.168.2.1/30` | `192.168.2.0/30` | `R1` (`Gig0/0`) |
| **R2** | `Gig0/1` | `192.168.2.5/30` | `192.168.2.4/30` | `R3` (`Gig0/1`) |
| **R3** | `Gig0/1` | `192.168.2.6/30` | `192.168.2.4/30` | `R2` (`Gig0/1`) |
| **R3** | `Gig0/0` | `192.168.2.9/30` | `192.168.2.8/30` | `R4` (`Gig0/0`) |
| **R4** | `Gig0/0` | `192.168.2.10/30` | `192.168.2.8/30` | `R3` (`Gig0/0`) |
| **R4** | `Gig0/1` | `192.168.1.1/24` | `192.168.1.0/24` | LAN 2 (`SW2`) |
| **DHCP** | `Fa0` | `10.0.0.2/24` | `10.0.0.0/24` | `SW2` (`Gig0/2`, VLAN 99) |

## VLAN Configuration

| VLAN ID | Name / Purpose | Subnet | Assigned Devices |
| :--- | :--- | :--- | :--- |
| **5** | LAN 1 | `192.168.0.0/24` | `PC0` |
| **10** | LAN 2 | `192.168.1.0/24` | `PC1` |
| **99** | Management / Services | `10.0.0.0/24` | `DHCP` Server |

## Configuration

> **Note:** The sub-interface configuration, and IP assigment is already done. This lab is to focus on OSPF configuration

1) RS1

```cisco
RS1(config)#router ospf 1
RS1(config-router)#network 192.168.0.0 0.0.0.255 area 0
RS1(config-router)#network 192.168.2.0 0.0.0.3 area 0
RS1(config-router)#passive-interface default 
RS1(config-router)#no passive-interface gig0/0
```
>**Note:** We set that passive interface will be the default but only allow the router to send hello packages to the router RS2 to form adjacencies. The same on R4

>**Note2:** We used wildcard subnetmask. We rest 255 from the decimal form to obtain the wildcard subnetmask

2) RS2

```cisco
RS2(config)#router ospf 1
RS2(config-router)#network 192.168.2.3 0.0.0.3 area 0
RS2(config-router)#network 192.168.2.4 0.0.0.3 area 0
```

3) RS3

```cisco
RS3(config)#router ospf 1
RS3(config-router)#network 192.168.2.4 0.0.0.3 area 0
RS3(config-router)#network 192.168.2.8 0.0.0.3 area 0
```

4) RS4

```cisco
RS4(config)#router ospf 1
RS4(config-router)#network 192.168.2.8 0.0.0.3 area 0
RS4(config-router)#network 192.168.1.0 0.0.0.255 area 0
RS4(config-router)#network 10.0.0.0 0.0.0.255 area 0
RS4(config-router)#passive-interface default 
RS4(config-router)#no passive-interface gig0/0
```

## Verification: 

1) 
```cisco
RS2(config-router)#do sh ip route ospf
```
> It will help you see the routes that the router has learned using OSPF

2) 
```cisco
RS2(config-router)#do sh ip ospf neighbor
```
>It will help you see the full state, and full neighbor of the routers.

3) 
```cisco
RS2(config-router)#do sh ip pro
```

>You will be able to see the protocols running on the router. In this case, you will be able to see the router ID

# Adding loopback interface, and changing router ID

A) Create loopback interface for each router

1) RS1

```cisco
RS1(config-router)#int l0
RS1(config-if)#ip add 1.1.1.1 255.255.255.255
```

2) RS2

```cisco
RS2(config-router)#int l0
RS2(config-if)#ip add 2.2.2.2 255.255.255.255

```

3) RS3

```cisco
RS3(config)#int l0
RS3(config-if)#ip add 3.3.3.3 255.255.255.255
```

4) RS4

```cisco
RS4(config-router)#int l0
RS4(config-if)#ip add 4.4.4.4 255.255.255.255
```

B) Assing the routerID for OSPF on each router loopback interface

1) RS1

```cisco
RS1(config-if)#router ospf 1
RS1(config-router)#router-id 1.1.1.1
RS1(config)#do clear ip ospf process
```

2) RS2

```cisco
RS2(config-if)#router ospf 1
RS2(config-router)#router-id 2.2.2.2
RS2(config)#do clear ip ospf process
Reset ALL OSPF processes? [no]: yes
```

3) RS3

```cisco
RS3(config-if)#router ospf 1
RS3(config-router)#router-id 3.3.3.3
RS3(config)#do clear ip ospf process
Reset ALL OSPF processes? [no]: yes
```

4) RS4

```cisco
RS4(config-if)#router ospf 1
RS4(config-router)#router-id 4.4.4.4
RS4(config)#do clear ip ospf pro
```