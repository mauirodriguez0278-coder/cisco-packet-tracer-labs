# Basic HSRP Configuration

## Overview

This lab demonstrates the implementation of the Hot Standby Router Protocol (HSRP) using two Cisco Layer 3 switches. HSRP provides default gateway redundancy by allowing multiple routers or Layer 3 switches to share a Virtual IP address. One device operates as the Active router, while another remains in Standby mode and takes over when the Active router becomes unavailable.

## Objectives

- Configure Layer 3 interfaces on both core switches.
- Assign IP addresses to the core switch interfaces.
- Configure HSRP using the same standby group number.
- Assign a shared Virtual IP address.
- Configure HSRP priority values to determine the Active and Standby roles.
- Enable HSRP preemption.
- Configure HSRP Version 2.
- Verify HSRP status and test gateway failover.

## Network Components

- **CORE_01** – Primary core device with a higher HSRP priority of 110.
- **CORE_02** – Secondary core device with an HSRP priority of 100.
- **Access Switch** – Connects the access network to the core devices.

## Key Concepts

| Term | Description |
|---|---|
| HSRP | Provides default gateway redundancy. |
| Active Router | Handles packet forwarding for the virtual gateway. |
| Standby Router | Monitors the Active router and takes over when necessary. |
| Virtual IP | Shared IP address used as the default gateway by end devices. |
| Priority | Determines which device is preferred to become Active. |
| Preemption | Allows a higher-priority router to reclaim the Active role when it returns. |
| Standby Group | Identifies the HSRP group shared by participating devices. |

### Important HSRP Notes

- Default HSRP priority: **100**
- Highest possible priority: **255**
- Higher priority increases the chance of becoming Active.
- `standby preempt` allows a higher-priority device to reclaim the Active role.
- Both devices must use the same HSRP group number and Virtual IP address.

## Configuration Highlights

### 1. CORE_01 Interface Configuration

Configured the Layer 3 interface on CORE_01 with an IP address and enabled the interface.

```cisco
conf t
interface g0/1
no shutdown
no switchport
ip address 192.168.1.1 255.255.255.0
description CORE_01_TO_ACCESS_01
```

### 2. CORE_02 Interface Configuration

Configured the Layer 3 interface on CORE_02 with an IP address and enabled the interface.

```cisco
conf t
interface g0/2
no shutdown
no switchport
ip address 192.168.1.2 255.255.255.0
description CORE_02_TO_ACCESS_01
```

### 3. HSRP Configuration – CORE_01

Configured CORE_01 with Virtual IP address 192.168.1.10, priority 110, preemption, and HSRP Version 2.

```cisco
conf t
interface g0/1
standby 10 ip 192.168.1.10
standby 10 priority 110
standby 10 preempt
standby version 2
```

### 4. HSRP Configuration – CORE_02

Configured CORE_02 with the same Virtual IP address and standby group, but with the default priority of 100.

```cisco
conf t
interface g0/2
standby 10 ip 192.168.1.10
standby 10 priority 100
standby 10 preempt
standby version 2
```

## HSRP Configuration Summary

| Configuration | CORE_01 | CORE_02 |
|---|---|---|
| Interface | G0/1 | G0/2 |
| Physical IP | 192.168.1.1 | 192.168.1.2 |
| Virtual IP | 192.168.1.10 | 192.168.1.10 |
| Group Number | 10 | 10 |
| Priority | 110 | 100 |
| Preemption | Enabled | Enabled |
| HSRP Version | 2 | 2 |
| Initial Role | Active | Standby |

## Verification Commands

```cisco
show ip interface brief
show running-config
show standby
```

- `show ip interface brief` – Checks interface status and assigned IP addresses.
- `show running-config` – Displays the current HSRP configuration.
- `show standby` – Displays HSRP group information, Virtual IP address, priority, and Active/Standby roles.

## Failover Testing

To test gateway redundancy, shut down the HSRP interface on CORE_01.

```cisco
conf t
interface g0/1
shutdown
```

CORE_02 should automatically take over the Active role because CORE_01 is no longer available.

When CORE_01 becomes available again, its higher priority of 110 and enabled preemption allow it to reclaim the Active role.

## Expected Result

CORE_01 initially operates as the Active router because it has a higher priority of 110, while CORE_02 remains in Standby mode with a priority of 100. Both devices share the Virtual IP address 192.168.1.10. When CORE_01 becomes unavailable, CORE_02 automatically takes over the Active role, maintaining gateway availability.

## Learning Outcome

Successfully practiced configuring and verifying HSRP gateway redundancy using two Layer 3 core switches, implementing Active and Standby roles, assigning a shared Virtual IP address, configuring priority and preemption, and testing automatic failover.
