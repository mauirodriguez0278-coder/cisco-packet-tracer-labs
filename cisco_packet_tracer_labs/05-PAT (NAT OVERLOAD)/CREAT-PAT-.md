# NAT Overload (PAT) Configuration

## Overview
This lab demonstrates the configuration of Network Address Translation Overload (NAT Overload), also known as Port Address Translation (PAT), using Cisco routers and switches. PAT allows multiple devices with private IP addresses to share a single public IP address by using different port numbers to distinguish their connections.

## Objectives
- Configure router interfaces and assign IP addresses.
- Establish connectivity between internal and external networks.
- Configure static default routes on both routers.
- Create an access control list (ACL) to identify internal network addresses.
- Configure a NAT pool with a single public IP address.
- Implement NAT Overload to allow multiple devices to share one public IP address.
- Verify NAT translations and monitor traffic using debugging commands.

## Network Components
- Cisco Router0 – Performs NAT Overload and routes traffic between internal and external networks.
- Cisco Router1 – Represents the external network.
- Cisco Switch0 – Connects the internal network devices.
- PC0, PC1, and PC2 – Internal devices sharing a single public IP address.

## Key Concepts

| Term | Description |
|---|---|
| NAT | Translates private IP addresses into public IP addresses. |
| PAT | Allows multiple devices to share one public IP using different port numbers. |
| Overload | Enables multiple simultaneous NAT translations using a shared public IP. |
| Access Control List (ACL) | Identifies which internal IP addresses are permitted for NAT translation. |
| NAT Pool | Defines the public IP address or range available for translation. |
| NAT Inside | Identifies the internal-facing router interface. |
| NAT Outside | Identifies the external-facing router interface. |

## Configuration Highlights

### 1. Router Interface Configuration
Configured Router0 and Router1 interfaces with appropriate IP addresses to establish connectivity between the internal and external networks.

### 2. Switch Trunking
Configured the switch interface to operate in trunk mode where required by the topology.

### 3. PC Configuration
Assigned private IP addresses, subnet masks, and default gateways to PC0, PC1, and PC2.

### 4. Default Routing
Configured default static routes on both routers to forward traffic between the internal and external networks.

**Router0:**
```cisco
ip route 0.0.0.0 0.0.0.0 40.40.40.10
```

**Router1:**
```cisco
ip route 0.0.0.0 0.0.0.0 40.40.40.1
```

### 5. NAT Overload Configuration
Created an access control list to identify the internal network, configured a NAT pool containing one public IP address, and enabled overload.

```cisco
access-list 15 permit 192.168.1.0 0.0.0.255
ip nat pool swimmingpool 40.40.40.1 40.40.40.1 netmask 255.255.255.0
ip nat inside source list 15 pool swimmingpool overload
```

### 6. NAT Inside and Outside Interfaces
Identified the internal and external interfaces responsible for NAT translation.

```cisco
interface fa0/1
ip nat inside
exit

interface fa0/0
ip nat outside
```

## Debugging and Verification Commands

```cisco
show ip route
show ip nat translations
show ip interface brief
debug ip nat
debug ip icmp
```

These commands help verify routing configurations, monitor NAT translations, inspect ICMP traffic, and observe how private IP addresses are translated into a shared public IP address.

## Expected Result
PC0, PC1, and PC2 can simultaneously communicate with the external network using the same public IP address, **40.40.40.1**. Different port numbers distinguish their connections, allowing multiple devices to share one public IP address through NAT Overload.

## Learning Outcome
Successfully practiced configuring NAT Overload (PAT), implementing default static routes, creating access control lists, configuring NAT pools, and verifying simultaneous IP address translations using Cisco IOS commands.
