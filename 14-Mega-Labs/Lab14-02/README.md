# Lab 14-02: Implementing FHRP in the Mega-Lab (from 14-01)

## Overview
This lab focuses on implementing a First Hop Redundancy Protocol (FHRP)—specifically Hot Standby Router Protocol (HSRP)—on the topology from Lab 14-01. The base lab is fully functional: PCs successfully receive IP addresses from the DHCP server and can ping other networks. The objective now is to establish gateway redundancy for VLAN 10 and VLAN 13. This ensures that if a primary distribution switch fails, the networks remain available and maintain access to the Internet.

---

### 1. DS1: Configure VLAN 13 
Add VLAN 13 to DS1 and assign the IP address `13.0.0.1`.

```cisco
DS1(config)# int vlan 13
DS1(config-if)# vlan 13
DS1(config-vlan)# name HR
DS1(config-vlan)# int vlan 13
DS1(config-if)# ip add 13.0.0.1 255.0.0.0
```


### 2. DS2: Configure VLAN 10
Add VLAN 10 to DS2, and assign the IP address `10.0.0.2`.

```cisco
DS2(config)#int vlan 10
DS2(config-if)#vlan 10
DS2(config-vlan)#name ENG
DS2(config-vlan)#int vlan 10
DS2(config-if)#ip add 10.0.0.2 255.0.0.0
```

### 3. Update DHCP Server Default Gateways.
Update the virtual interface for each VLAN on the DHCP server to point to the new HSRP Virtual IPs.

* For VLAN 10, change the default gateway from `10.0.0.1` to `10.0.0.100`, then click "save" 

* For VLAN 13, change the default gateway from `13.0.0.2` to `13.0.0.100`, then click "save"

### 4. Configure HSRP on DS1 and DS2
Configure the standby groups on the distribution switches.

> **Note:** Traffic from VLAN 10 needs to use DS1 as the primary gateway, and traffic from VLAN 13 needs to use DS2 as the primary gateway.


A) DS1 Configuration

! VLAN 10
```cisco
DS1(config)#int vlan 10
DS1(config-if)#standby 1 ip 10.0.0.100
DS1(config-if)#standby 1 priority 102
DS1(config-if)#standby 1 preempt 
```

! VLAN 13
```cisco
DS1(config-if)#int vlan 13
DS1(config-if)#standby 2 ip 13.0.0.100
DS1(config-if)#standby 2 priority 101
DS1(config-if)#standby 2 preempt 
```


B) DS2 Configuration

! VLAN 10
```cisco
DS2(config)#int vlan 10
DS2(config-if)#standby 1 ip 10.0.0.100
DS2(config-if)#standby 1 priority 101
DS2(config-if)#standby 1 preempt 
```

! LAN 13
```cisco
DS2(config-if)#int vlan 13
DS2(config-if)#standby 2 ip 13.0.0.100
DS2(config-if)#standby 2 priority 102
DS2(config-if)#standby 2 preempt 
```

5) Verify Configuration:
Verify that the HSRP states, priorities, and virtual IPs are correct.

>**Notes:** Because DS1 is the primary default gateway for VLAN 10, it must have a higher priority (102). Because DS2 is the primary default gateway for VLAN 13, it also receives the higher priority (102) for its respective group.
> HSRP Group 1 is used for VLAN 10, and Group 2 is used for VLAN 13. Since they exist on different subnets, the group numbers could technically be the same, but using different group numbers is best practice to avoid configuration confusion.

```cisco
DS1(config-if)#do sh standby bri
```

6) Verify connectivity
Test pings from the end hosts to ensure traffic is routing successfully.
>**Notes:** Remember to turn off, and turn on the DHCP settings on the PCs so it can get the new default gateway.