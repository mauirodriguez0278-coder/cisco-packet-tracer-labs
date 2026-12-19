# Static NAT Configuration

## Overview
This lab demonstrates the configuration of **Static Network Address Translation (Static NAT)** using Cisco routers and switches in a network topology. Static NAT establishes a permanent one-to-one mapping between an internal private IP address and a dedicated public IP address.

## Objectives
- Configure inside and outside NAT interfaces.
- Establish connectivity between routers and internal devices.
- Configure permanent one-to-one IP address translation.
- Assign dedicated public IP addresses to multiple internal devices.
- Verify NAT translations using Cisco IOS commands.

## Network Components
- Cisco Router0 – Performs Static NAT translation.
- Cisco Router1 – Represents the external network.
- Cisco Switch0 – Connects network devices.
- Server – Represents an internal device requiring public IP mapping.

## Key Concepts
| Term | Description |
|---|---|
| Inside Local | Private IP address of an internal device. |
| Inside Global | Public IP address assigned to represent an internal device. |
| Static NAT | Permanent one-to-one mapping between private and public IP addresses. |
| NAT Inside | Identifies the internal-facing router interface. |
| NAT Outside | Identifies the external-facing router interface. |

## Configuration Highlights

### 1. Interface Configuration
Configured the router interfaces with appropriate IP addresses and identified the inside and outside network connections.

### 2. Switch Trunking
Configured the switch interface to operate in trunk mode where required by the topology.

### 3. Static NAT Translation
Configured a permanent mapping between the server's private IP address and its corresponding public IP address.

**Command Syntax:**
```cisco
ip nat inside source static <inside-local-ip> <inside-global-ip>
```

**Example:**
```cisco
ip nat inside source static 192.168.1.20 30.30.30.1
```

### 4. Multiple Static NAT Mappings
Additional mappings can be configured to assign individual public IP addresses to multiple internal devices.

```cisco
ip nat inside source static 192.168.1.10 40.40.40.1
ip nat inside source static 192.168.1.11 40.40.40.2
ip nat inside source static 192.168.1.12 40.40.40.3
```

## Verification Commands

```cisco
show ip interface brief
show ip nat translations
```

These commands help verify interface configurations and display the active Static NAT translation entries.

## Expected Result
Each configured internal device receives a dedicated public IP address through a permanent one-to-one NAT mapping. This allows external networks to identify and communicate with internal devices using their assigned public addresses, provided that the necessary routing and connectivity are properly configured.

## Learning Outcome
Successfully practiced configuring, implementing, and verifying Static NAT in a Cisco networking environment, including one-to-one IP address mapping and multiple static translations.
