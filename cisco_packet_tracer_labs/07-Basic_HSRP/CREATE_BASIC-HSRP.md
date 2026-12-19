# HSRP Configuration – Dual Network Gateway Redundancy

## Overview

This lab demonstrates the implementation of the Hot Standby Router Protocol (HSRP) using two Cisco routers, two switches, and two PCs. HSRP provides gateway redundancy by allowing multiple routers to share a Virtual IP address. One router operates as the Active router, while the other serves as the Standby router.

Two HSRP groups are configured to provide gateway redundancy for two separate LAN networks. Each router takes the Active role for a different network based on its configured priority, demonstrating gateway redundancy and load sharing across both networks.

## Objectives

- Configure router interfaces and assign IP addresses.
- Configure trunk connections between switches and routers.
- Implement HSRP Version 2 on both routers.
- Create two separate HSRP groups for different LAN networks.
- Assign shared Virtual IP addresses as default gateways.
- Configure HSRP priorities and preemption.
- Establish communication between different LAN networks.
- Verify Active and Standby router roles.
- Test gateway failover by changing priorities or shutting down active interfaces.
- Use traceroute to identify the network path between PCs.

## Network Components

- **Router0 (R0)** – Serves as the primary Active router for the first LAN network.
- **Router1 (R1)** – Serves as the primary Active router for the second LAN network.
- **Switch0 (SW0)** – Connects Router0, Router1, and PC0.
- **Switch1 (SW1)** – Connects Router0, Router1, and PC1.
- **PC0** – End device connected to the first LAN network.
- **PC1** – End device connected to the second LAN network.

## IP Addressing and HSRP Summary

| Device | Interface | Physical IP Address | HSRP Group | Virtual IP |
|---|---|---|---|---|
| Router0 | Fa0/0 | 192.168.1.2 | 5 | 192.168.1.1 |
| Router1 | Fa0/0 | 192.168.1.3 | 5 | 192.168.1.1 |
| Router0 | Fa0/1 | 192.168.2.2 | 10 | 192.168.2.1 |
| Router1 | Fa0/1 | 192.168.2.3 | 10 | 192.168.2.1 |

### PC Configuration

| Device | IP Address | Default Gateway |
|---|---|---|
| PC0 | 192.168.1.10 | 192.168.1.1 |
| PC1 | 192.168.2.10 | 192.168.2.1 |

## Key Concepts

| Term | Description |
|---|---|
| HSRP | Provides gateway redundancy between multiple routers. |
| Active Router | Handles packet forwarding for the shared Virtual IP. |
| Standby Router | Takes over when the Active router becomes unavailable. |
| Virtual IP | Shared gateway address used by end devices. |
| HSRP Priority | Determines the preferred Active router. |
| Preemption | Allows a higher-priority router to reclaim the Active role. |
| HSRP Group | Identifies a specific HSRP redundancy group. |
| Traceroute | Identifies the path packets take toward a destination. |

## Configuration Highlights

### 1. Router0 Interface Configuration

Configured Router0 with two physical interfaces connected to separate LAN networks.

```cisco
conf t
interface fa0/0
no shutdown
ip address 192.168.1.2 255.255.255.0
description to_sw0_fa0/23
exit

interface fa0/1
no shutdown
ip address 192.168.2.2 255.255.255.0
description to_sw1_fa0/23
```

### 2. Router1 Interface Configuration

Configured Router1 with corresponding IP addresses for both LAN networks.

```cisco
conf t
interface fa0/0
no shutdown
ip address 192.168.1.3 255.255.255.0
description to_sw0_fa0/24
exit

interface fa0/1
no shutdown
ip address 192.168.2.3 255.255.255.0
description to_sw1_fa0/24
```

### 3. Switch Trunk Configuration

Configured the switch interfaces connected to the routers as trunk ports.

**SW0:**
```cisco
conf t
interface fa0/23
switchport mode trunk
exit

interface fa0/24
switchport mode trunk
end
```

**SW1:**
```cisco
conf t
interface fa0/23
switchport mode trunk
exit

interface fa0/24
switchport mode trunk
end
```

### 4. HSRP Group 5 – First LAN Network

Configured HSRP Group 5 on the first LAN network using Virtual IP address 192.168.1.1.

**Router0 – Priority 120:**
```cisco
conf t
interface fa0/0
standby version 2
standby 5 ip 192.168.1.1
standby 5 priority 120
standby 5 preempt
```

**Router1 – Default Priority 100:**
```cisco
conf t
interface fa0/0
standby version 2
standby 5 ip 192.168.1.1
standby 5 preempt
```

Router0 becomes the preferred Active router because it has a higher priority of 120, while Router1 operates as the Standby router with the default priority of 100.

### 5. HSRP Group 10 – Second LAN Network

Configured HSRP Group 10 on the second LAN network using Virtual IP address 192.168.2.1.

**Router0 – Priority 100:**
```cisco
conf t
interface fa0/1
standby version 2
standby 10 ip 192.168.2.1
standby 10 preempt
standby 10 priority 100
```

**Router1 – Priority 150:**
```cisco
conf t
interface fa0/1
standby version 2
standby 10 ip 192.168.2.1
standby 10 preempt
standby 10 priority 150
```

Router1 becomes the preferred Active router for Group 10 because it has a higher priority of 150, while Router0 operates as the Standby router.

## HSRP Role Summary

| HSRP Group | Network | Virtual IP | Active Router | Standby Router |
|---|---|---|---|---|
| 5 | 192.168.1.0/24 | 192.168.1.1 | Router0 (120) | Router1 (100) |
| 10 | 192.168.2.0/24 | 192.168.2.1 | Router1 (150) | Router0 (100) |

This configuration distributes the Active gateway roles between the two routers, providing gateway redundancy for both LAN networks.

## Verification Commands

```cisco
show ip interface brief
show running-config
show standby
show ip route
```

- `show ip interface brief` – Checks router interface status and IP addresses.
- `show running-config` – Displays the current router configuration.
- `show standby` – Displays HSRP group information, priorities, Virtual IP addresses, and Active/Standby roles.
- `show ip route` – Displays the routing table and directly connected networks.

## Connectivity Testing

Test communication between PC0 and PC1 using:

```text
ping 192.168.2.10
```

Use traceroute to examine the path toward the destination:

```text
tracert 192.168.2.10
```

The first hop identifies the gateway or first Layer 3 device encountered along the path, while the final hop identifies the destination.

## Failover Testing

Test HSRP redundancy by shutting down the active router interface or changing the HSRP priority.

Example on Router0:

```cisco
conf t
interface fa0/0
shutdown
```

Router1 should automatically take over the Active role for HSRP Group 5 when Router0 becomes unavailable.

After restoring Router0, its higher priority and enabled preemption allow it to reclaim the Active role.

## Expected Result

Both LAN networks successfully communicate with each other using their respective HSRP Virtual IP addresses as default gateways. Router0 initially serves as the Active router for Group 5, while Router1 serves as the Active router for Group 10. When an Active router becomes unavailable, the corresponding Standby router automatically takes over, maintaining gateway availability.

## Learning Outcome

Successfully practiced configuring HSRP Version 2 across two LAN networks, implementing multiple redundancy groups, assigning Virtual IP addresses, configuring router priorities and preemption, distributing Active gateway roles, testing inter-network connectivity, and verifying gateway failover using Cisco IOS commands.
