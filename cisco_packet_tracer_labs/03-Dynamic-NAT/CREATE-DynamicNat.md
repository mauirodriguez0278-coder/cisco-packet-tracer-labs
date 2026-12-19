# Dynamic NAT Configuration (Without Overload)

## Overview

This laboratory exercise demonstrates the configuration of **Dynamic Network Address Translation (Dynamic NAT) without overload** using Cisco Packet Tracer. Dynamic NAT allows multiple internal devices to access an external network by assigning each device an available public IP address from a configured NAT pool.

Unlike NAT Overload (PAT), Dynamic NAT without overload does not allow multiple devices to share the same public IP address simultaneously. Each active translation requires a separate public IP address from the NAT pool.

## Objectives

- Understand how Dynamic NAT works without overload.
- Configure an access control list (ACL) to identify internal network addresses.
- Create a NAT pool containing a range of public IP addresses.
- Configure the router's inside and outside NAT interfaces.
- Verify dynamic address translation using ping and NAT debugging commands.

## Network Configuration

| Device / Interface | Configuration |
|---|---|
| Internal Network | 192.168.1.0/24 |
| External Test Server | 40.40.40.10 |
| NAT Pool Name | poolpool |
| NAT Pool Range | 40.40.40.1 – 40.40.40.6 |
| NAT Pool Subnet Mask | 255.255.255.248 |
| Access Control List | 25 |
| NAT Inside Interface | FastEthernet0/1 |
| NAT Outside Interface | FastEthernet0/0 |

## Configuration

### 1. Remove the Previous NAT Overload Configuration

Before configuring Dynamic NAT, remove the existing NAT Overload configuration from R0 while keeping the required static routing configuration.

```cisco
show running-config

configure terminal
no ip nat inside source list 15 pool swimmingpool overload
exit
```

Enable NAT debugging to monitor address translations:

```cisco
debug ip nat
```

### 2. Configure Dynamic NAT on R0

Configure an access control list to identify the internal network that will be translated.

```cisco
configure terminal

access-list 25 permit 192.168.1.0 0.0.0.255
```

Create the NAT pool with the available public IP address range:

```cisco
ip nat pool poolpool 40.40.40.1 40.40.40.6 netmask 255.255.255.248
```

Associate the access control list with the NAT pool:

```cisco
ip nat inside source list 25 pool poolpool
```

### 3. Configure NAT Interfaces

Configure FastEthernet0/1 as the inside interface:

```cisco
interface fa0/1
ip nat inside
exit
```

Configure FastEthernet0/0 as the outside interface:

```cisco
interface fa0/0
ip nat outside
exit
```

## Verification and Testing

### 1. Test Connectivity

From a PC connected to the internal network, ping the external server:

```cisco
ping 40.40.40.10
```

### 2. Monitor NAT Translations

On R0, use the following commands:

```cisco
show ip nat translations
show ip nat statistics
```

The debug output should show the translation of internal private IP addresses into available public IP addresses from the NAT pool.

Example:

```text
ICMP: echo reply sent, src 40.40.40.10, dst 40.40.40.1
```

Each internal device that initiates communication receives an available public IP address from the configured pool.

### 3. Check ICMP Debugging on R1

Enable ICMP debugging on R1:

```cisco
debug ip icmp
```

When testing connectivity from the PCs, the output may show:

```text
ICMP: echo reply sent, src 40.40.40.10, dst 192.168.1.5

ICMP: echo reply sent, src 40.40.40.10, dst 192.168.1.6
```

These messages show the ICMP replies received by the internal hosts.

## Important Notes

- Dynamic NAT without overload assigns one public IP address to each active internal device translation.
- Public IP addresses are taken from the configured NAT pool.
- The configured pool contains six usable addresses, from 40.40.40.1 to 40.40.40.6.
- Public IP addresses cannot be shared simultaneously by multiple active translations.
- If all available addresses in the NAT pool are in use, additional devices cannot obtain a translation until an address becomes available.
- Unlike NAT Overload, Dynamic NAT without overload does not use port numbers to allow multiple internal devices to share one public IP address.

## Technologies Used

- Cisco Packet Tracer
- Cisco IOS CLI
- Dynamic NAT
- Access Control Lists (ACL)
- NAT Pool
- ICMP and NAT Debugging

## Learning Outcomes

After completing this laboratory exercise, I gained a better understanding of Dynamic NAT without overload, including how to configure a public IP address pool, identify internal addresses through an ACL, assign inside and outside NAT interfaces, and verify translations between private and public IP addresses.


Computer Engineering Student | Networking Laboratory
