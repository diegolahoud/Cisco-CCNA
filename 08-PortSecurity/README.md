# Lab 08: Port & LAN Security

## Overview
If a malicious actor gains physical access to a switch port, robust security measures must be in place to prevent an attack. Furthermore, Layer 2 attacks are often overlooked, despite being highly effective and disruptive to network operations.

## Subnet Scheme
- **LAN:** `192.168.0.0/24` (255.255.255.0)

## Equipment
- **2 x Multilayer Switches:** `MLS1`, `MLS2`
- **1 x AAA Server:** `AAA`
- **4 x Host PCs:** 
  - `PC0`, `PC1`, `PC2` (Authorized Hosts)
  - `Bad-Actor` (Unauthorized Host)
- **1 x Host Laptop:**
  - `Bad-Actor2`
- **1 x Bad-Switch**

## Topology & Addressing Table

| Device | Interface | IP Address | Subnet Mask | Connection / Notes | MAC Address
| :--- | :--- | :--- | :--- | :--- | :--- |
| **MLS1** | G1/0/1 | N/A | N/A | Connects to `PC0` | N/A
| **MLS1** | G1/0/2 | N/A | N/A | Connects to `PC1` | N/A
| **MLS1** | G1/0/3 | N/A | N/A | Connects to `PC2` | N/A
| **MLS1** | G1/0/24 | N/A | N/A | Trunk link to `MLS2` | N/A
| **MLS2** | G1/0/24 | N/A | N/A | Trunk link to `MLS1` | N/A 
| **MLS2** | G1/0/23 | N/A | N/A | Connects to `AAA` Server | 
| **AAA Server** | NIC | `192.168.0.4` | `255.255.255.0` | Connected to `MLS2` (G1/0/23) | 000C.8559.694D
| **PC0** | NIC | `192.168.0.1` | `255.255.255.0` | Connected to `MLS1` (G1/0/1) | 00D0.974D.7A41
| **PC1** | NIC | `192.168.0.2` | `255.255.255.0` | Connected to `MLS1` (G1/0/2) | 0003.E442.D685
| **PC2** | NIC | `192.168.0.3` | `255.255.255.0` | Connected to `MLS1` (G1/0/3) | 0001.96D3.E693
| **Bad-Actor** | NIC | `192.168.0.5` | 255.255.255.0 | Currently disconnected (Standby for physical access simulation) | 0009.7CAB.0851
| **Bad-Actor2** | NIC | `192.168.0.6` | 255.255.255.0 | Currently disconnected (Standby for physical access simulation) | 00D0.9791.40C0
| **Bad-Switch** | NIC | N/A | N/A | Currently disconnected | 

## A) Secure Unused Ports:

>**Notes:** The best way to implement security is having the ports that are not being used as shutdown. In a large environment, it is difficult to track to when users disconnect devices, and might leave active ports open. We will secure most of the ports but to show user error, we will be leaving port Gig1/0/4 - 5 open on MLS1

1) Ports Shutdown

! MLS1
```cisco
MLS1(config)#int range gig1/0/6 - 23
MLS1(config-if-range)#shutdown 
MLS1(config-if-range)#int range gig1/1/1 - 4
MLS1(config-if-range)#shutdown 
```

! MLS2
```cisco
MLS2(config)#int range gig1/0/1 - 22
MLS2(config-if-range)#shutdown 
MLS2(config-if-range)#int range gig1/1/1 - 4
MLS2(config-if-range)#shutdown 
```

## B) Mitigate VLANs Hopping Attacks

> **Notes:** Disable DTP, disabled unused ports (did above) and assign those ports on an unused VLAN (VLAN2), set the native vlan other than 1 in the trunk ports. I will move the unused ports on a different VLAN just on MLS1 because that is the user-facing switch.

! MLS1
```cisco
MLS1(config)#int gig1/0/1
MLS1(config-if)#switchport mode access
MLS1(config-if)#switchport nonegotiate 
MLS1(config-if)#int gig1/0/24
MLS1(config-if)#switchport mode trunk 
MLS1(config-if)#switchport nonegotiate 

MLS1(config)#int range gig1/0/6 - 23
MLS1(config-if-range)#switchport mode access 
MLS1(config-if-range)#switchport access vlan 2
MLS1(config-if-range)#int range gig1/1/1 - 4
MLS1(config-if-range)#switchport mode access
MLS1(config-if-range)#switchport access vlan 2

MLS1(config-if-range)#int gig1/0/24
MLS1(config-if)#switchport trunk native vlan 10
```

! MLS2
```cisco
MLS2(config)#int gig1/0/24
MLS2(config-if)#switchport mode trunk 
MLS2(config-if)#switchport nonegotiate 
MLS2(config-if)#switchport trunk native vlan 10
```

## C) Mitigate MAC Address Table Attacks

> **Notes:** Bad actors might overflow the MAC address tables from the switch by injecting many MAC address until the MAC table address of the switch cannot learn anymore. To prevent this, we need to enable port security, and limit the MAC address a port can learn.

>**Notes2:** We will be using three different method of port security, and how a interface can learn MAC address. Each port will be slightly different.

1) MAC Address manually configured - MLS1/gig1/0/1 - Aging: Absolute (it is de default) - Violation Protect

! MLS1 

```cisco
MLS1(config)#int gig1/0/1
MLS1(config-if)#switchport port-security 
MLS1(config-if)#switchport port-security mac-address 00D0.974D.7A41
MLS1(config-if)#switchport port-security violation protect 
```

2) MAC Address Dynamically learned - MLS1/gig1/0/2 - Aging: Inactivity - Violation Restrict - Max 3 MACs.

```cisco   
MLS1(config-if)#int gig1/0/2
MLS1(config-if)#switchport port-security 
MLS1(config-if)#switchport port-security maximum 3
MLS1(config-if)#switchport port-security violation restrict 
```

NOTE: STILL NEED TO BE CHANGE TO INACTIVITY

3) MAC Address Dynamically learned (sticky) - MLS1/gig1/0/3 - Aging: Inactivity - Violation Shutdown - Max 3 MACs.

```cisco
MLS1(config)#int gig1/0/3
MLS1(config-if)#switchport port-security 
MLS1(config-if)#switchport port-security mac-address sticky 
MLS1(config-if)#switchport port-security violation shutdown 
MLS1(config-if)#switchport port-security maximum 3
```

## D) Mitigate Spanning Tree Protocol Attacks

```cisco
MLS1(config)#spanning-tree portfast default 
MLS1(config)#spanning-tree portfast bpduguard default 
```

## E) What port security method to use?

The security method to use will depend on the needs of your users, and the infrastructure you are setting up. A library will be different than a corporate private office. As a standard, a port should have 

      1) BPDU Guard
      2) Root Guard
      3) Disable DTP
      4) Change the native VLAN
      5) Active nonegotiate
      6) Set the max MAC address depending on the needs of the environment.


## F) Configuring the AAA Server



## G) Verify Port Security

! To verify the Port Security on all ports on the switch
```cisco
MLS1#sh port-security 
```

! To verify the Port Security on a specific interface on the switch
```cisco
MLS1#sh port-security int gig1/0/1
MLS1#sh port-security int gig1/0/2
MLS1#sh port-security int gig1/0/3
```

! To verify the learned MAC address
```cisco
MLS1#sh running-config 
```

! Verify Secure MAC Address
```cisco
MLS1#sh port-security address 
```


## H) Mitigate DHCP Attacks


## Questions for the professor:

1) How to add AAA server
2) How to add inactivity in interface
3)