# DHCP with Server, VTP, and VLAN Configuration

## Overview

This lab demonstrates the implementation of a centralized Dynamic Host Configuration Protocol (DHCP) server with VLAN segmentation and inter-VLAN routing using a Cisco multilayer switch. Multiple VLANs are configured to separate departmental networks, while a dedicated DHCP server provides automatic IP address assignments to devices across different VLANs through DHCP relay configuration.

## Objectives

- Configure VTP to distribute VLAN information between switches.
- Create and name multiple VLANs.
- Configure trunk connections between the CORE multilayer switch and access switches.
- Assign switch access ports to their respective VLANs.
- Configure a centralized DHCP server with multiple DHCP pools.
- Configure Switched Virtual Interfaces (SVIs) for inter-VLAN routing.
- Enable IP routing on the multilayer switch.
- Configure DHCP relay using the `ip helper-address` command.
- Add a new VLAN and configure DHCP services for an additional department.
- Verify DHCP address assignments and inter-VLAN connectivity.

## Network Components

- **CORE Multilayer Switch** – Serves as the VTP server, manages VLANs, provides inter-VLAN routing, and relays DHCP requests.
- **SW0** – Access switch connected to departmental PCs.
- **SW1** – Access switch connected to additional departmental PCs.
- **DHCP Server** – Provides centralized IP address assignments through multiple DHCP pools.
- **PC0, PC1, PC2, and PC3** – Client devices assigned to their respective VLANs.

## VLAN and IP Addressing Table

| VLAN | Department | Network Address | Default Gateway |
|---|---|---|---|
| 10 | Marketing | 192.168.5.0/24 | 192.168.5.1 |
| 20 | Purchasing | 192.168.6.0/24 | 192.168.6.1 |
| 30 | HR | 192.168.7.0/24 | 192.168.7.1 |
| 100 | Server Farm | 192.168.1.0/24 | 192.168.1.1 |

## Key Concepts

| Term | Description |
|---|---|
| DHCP | Automatically assigns IP addresses and network settings to client devices. |
| VLAN | Logically separates devices into different network segments. |
| VTP | Distributes VLAN information between participating switches. |
| Trunk Port | Carries traffic from multiple VLANs between switches. |
| SVI | Provides a Layer 3 interface and gateway for a VLAN. |
| Inter-VLAN Routing | Allows communication between devices belonging to different VLANs. |
| DHCP Relay | Forwards DHCP requests from clients to a DHCP server on another network. |
| IP Helper Address | Relays DHCP broadcast requests to a specified DHCP server. |

## Configuration Highlights

### 1. VTP Configuration – CORE

Configured the CORE multilayer switch as the VTP server.

```cisco
conf t
vtp domain ccnaph
vtp version 2
vtp password cisco
vtp mode server
end
```

### 2. VLAN Creation – CORE

Created the departmental VLANs and assigned their corresponding names.

```cisco
conf t
vlan 10
name Marketing
vlan 20
name Purchasing
vlan 100
name Server_Farm
end
```

### 3. VTP Configuration – SW0 and SW1

Configured both access switches as VTP clients using the same domain, version, and password.

```cisco
conf t
vtp domain ccnaph
vtp version 2
vtp password cisco
vtp mode client
end
```

### 4. Trunk Configuration

Configured trunk connections between the CORE multilayer switch and the access switches to carry multiple VLANs.

**SW1:**
```cisco
conf t
interface fa0/24
switchport mode trunk
end
```

**CORE – Connection to SW1:**
```cisco
conf t
interface fa0/24
switchport mode trunk
switchport trunk encapsulation dot1q
end
```

**SW0:**
```cisco
conf t
interface fa0/23
switchport mode trunk
description to_CORE
end
```

**CORE – Connection to SW0:**
```cisco
conf t
interface fa0/23
switchport trunk encapsulation dot1q
description to_SW0
end
```

### 5. VLAN Port Assignment

Assigned the appropriate access ports to their respective departmental VLANs.

**SW0 – PC0 (Marketing):**
```cisco
conf t
interface fa0/1
switchport mode access
switchport access vlan 10
no shutdown
end
```

**SW0 – PC1 (Purchasing):**
```cisco
conf t
interface fa0/2
switchport mode access
switchport access vlan 20
no shutdown
end
```

**SW1 – PC2 (Marketing):**
```cisco
conf t
interface fa0/1
switchport mode access
switchport access vlan 10
no shutdown
end
```

### 6. DHCP Server Configuration

Configured the dedicated DHCP server with a static IP address in VLAN 100.

**Server Network Settings:**
- IP Address: `192.168.1.2`
- Subnet Mask: `255.255.255.0`
- Default Gateway: `192.168.1.1`

Enabled the DHCP service and created separate DHCP pools for the different networks.

**Server Pool:**
- Pool Name: `serverpool`
- Default Gateway: `192.168.1.1`
- Start IP Address: `192.168.1.4`
- Subnet Mask: `255.255.255.0`

**VLAN 10 – Marketing Pool:**
- Pool Name: `VLAN 10 - Marketing`
- Default Gateway: `192.168.5.1`
- DNS Server: `192.168.1.2`
- Start IP Address: `192.168.5.4`
- Subnet Mask: `255.255.255.0`

Additional DHCP pools were configured for VLAN 20 and VLAN 30 using their respective network addresses, default gateways, and subnet masks.

### 7. Layer 3 VLAN Configuration

Created Switched Virtual Interfaces (SVIs) on the CORE multilayer switch to serve as default gateways for the departmental networks and server farm.

```cisco
conf t
interface vlan 10
ip address 192.168.5.1 255.255.255.0
exit

interface vlan 20
ip address 192.168.6.1 255.255.255.0
exit

interface vlan 100
ip address 192.168.1.1 255.255.255.0
exit
```

### 8. Enable Inter-VLAN Routing

Enabled IP routing on the CORE multilayer switch to allow communication between different VLANs.

```cisco
conf t
ip routing
end
```

### 9. DHCP Relay Configuration

Configured the `ip helper-address` command on the VLAN interfaces to forward DHCP requests to the centralized DHCP server.

```cisco
conf t
interface vlan 10
ip helper-address 192.168.1.2
exit

interface vlan 20
ip helper-address 192.168.1.2
exit
```

### 10. Adding a New VLAN – HR

Created VLAN 30 for the HR department and assigned its corresponding gateway address.

**CORE:**
```cisco
conf t
vlan 30
name HR

interface vlan 30
ip address 192.168.7.1 255.255.255.0
ip helper-address 192.168.1.2
exit
```

**SW1 – PC3:**
```cisco
conf t
interface fa0/2
no shutdown
switchport mode access
switchport access vlan 30
exit
```

A separate DHCP pool for VLAN 30 must also be configured on the DHCP server to provide IP addresses to HR devices.

## Verification Commands

```cisco
show vtp status
show vlan brief
show cdp neighbors
show ip interface brief
show ip route
show running-config
```

These commands verify VTP configuration, VLAN assignments, switch connections, SVI status, routing information, and current device configurations.

## Expected Result

The DHCP server successfully assigns IP addresses to client devices according to their respective VLANs. The CORE multilayer switch relays DHCP requests using the configured helper addresses and enables communication between different VLANs through inter-VLAN routing.

The addition of VLAN 30 (HR) demonstrates how a new departmental network can be integrated into the existing infrastructure by creating its VLAN, assigning a gateway, configuring DHCP relay, and adding a corresponding DHCP pool.

## Learning Outcome

Successfully practiced centralized DHCP configuration, VTP management, VLAN creation, trunking, access port assignment, Layer 3 SVI configuration, inter-VLAN routing, and DHCP relay using a Cisco multilayer switch.
