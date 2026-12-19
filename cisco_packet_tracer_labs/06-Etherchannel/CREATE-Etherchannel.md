# EtherChannel Part II Configuration

## Overview

This lab demonstrates the implementation of EtherChannel using Cisco switches and two link aggregation protocols: Port Aggregation Protocol (PAgP) and Link Aggregation Control Protocol (LACP). EtherChannel combines multiple physical Ethernet links into a single logical connection, improving bandwidth utilization and providing link redundancy between switches.

## Objectives

- Configure EtherChannel using PAgP and LACP.
- Establish logical Port-Channel connections between switches.
- Configure desirable and auto modes for PAgP negotiation.
- Configure active and passive modes for LACP negotiation.
- Configure trunk ports and assign Native VLAN 99.
- Configure access ports and assign VLAN 10.
- Verify EtherChannel status, switchport configurations, and trunk connections.

## Network Components

- **SW1** – Configured with PAgP and LACP EtherChannel connections.
- **SW2** – Establishes LACP EtherChannel connections with SW1 and SW3.
- **SW3** – Establishes PAgP and LACP EtherChannel connections.
- **PCs** – End devices connected through access ports assigned to VLAN 10.

## Key Concepts

| Term | Description |
|---|---|
| EtherChannel | Combines multiple physical links into one logical connection. |
| PAgP | Cisco-proprietary protocol used to negotiate EtherChannel connections. |
| LACP | IEEE 802.3ad link aggregation protocol used to negotiate EtherChannel connections. |
| Desirable | Actively initiates PAgP negotiation. |
| Auto | Passively waits for PAgP negotiation. |
| Active | Actively initiates LACP negotiation. |
| Passive | Passively waits for LACP negotiation. |
| Port-Channel | Logical interface representing bundled physical links. |
| Trunk Port | Carries traffic from multiple VLANs between switches. |
| Native VLAN | VLAN used for untagged traffic on a trunk link. |

## Configuration Highlights

### 1. PAgP EtherChannel Configuration

Configured SW1 and SW3 to establish an EtherChannel connection using PAgP.

**SW1 – Desirable Mode:**
```cisco
conf t
interface range fa0/3-4
channel-group 1 mode desirable
no shutdown
```

**SW3 – Auto Mode:**
```cisco
conf t
interface range fa0/3-4
channel-group 1 mode auto
no shutdown
```

The desirable mode actively initiates PAgP negotiation, while auto mode waits for the other switch to initiate the negotiation.

### 2. PAgP Port-Channel Trunk Configuration

Configured the logical Port-Channel 1 interface on both switches as a trunk and assigned Native VLAN 99.

**SW1 and SW3:**
```cisco
interface port-channel 1
switchport mode trunk
switchport trunk native vlan 99
```

### 3. LACP EtherChannel Configuration – SW1 and SW2

Configured EtherChannel using LACP between SW1 and SW2 through Port-Channel 2.

**SW1 – Active Mode:**
```cisco
conf t
interface range fa0/1-2
switchport mode trunk
switchport trunk native vlan 99
channel-group 2 mode active
no shutdown
end
write
```

**SW2 – Passive Mode:**
```cisco
conf t
interface range fa0/1-2
switchport mode trunk
switchport trunk native vlan 99
channel-group 2 mode passive
no shutdown
end
write
```

### 4. LACP EtherChannel Configuration – SW2 and SW3

Configured another LACP EtherChannel connection between SW2 and SW3 through Port-Channel 3.

**SW2 – Active Mode:**
```cisco
conf t
interface range fa0/3-4
switchport mode trunk
switchport trunk native vlan 99
channel-group 3 mode active
no shutdown
end
write
```

**SW3 – Passive Mode:**
```cisco
conf t
interface range fa0/1-2
switchport mode trunk
switchport trunk native vlan 99
channel-group 3 mode passive
no shutdown
end
write
```

### 5. Switch-to-PC Access Port Configuration

Configured the switch interfaces connected to end devices as access ports assigned to VLAN 10.

**SW1:**
```cisco
conf t
interface fa0/6
switchport mode access
switchport access vlan 10
no shutdown
```

**SW2:**
```cisco
conf t
interface fa0/18
switchport mode access
switchport access vlan 10
no shutdown
```

## Important Configuration Notes

- PAgP supports desirable and auto negotiation modes.
- LACP supports active and passive negotiation modes.
- Desirable-to-auto is a valid PAgP combination.
- Active-to-passive is a valid LACP combination.
- Auto-to-auto does not establish a PAgP EtherChannel.
- Passive-to-passive does not establish an LACP EtherChannel.
- Corresponding physical interfaces must have compatible configurations.
- Trunk settings and Native VLAN assignments must match between connected switches.

## Verification Commands

Use the following commands to inspect and verify the EtherChannel configuration:

```cisco
show running-config
show interfaces fa0/3 switchport
show etherchannel summary
show interfaces trunk
```

| Command | Purpose |
|---|---|
| `show running-config` | Displays the current switch configuration. |
| `show interfaces fa0/3 switchport` | Checks switchport settings, including Native VLAN. |
| `show etherchannel summary` | Displays EtherChannel groups, protocols, and port status. |
| `show interfaces trunk` | Displays active trunk interfaces and allowed VLAN information. |

## Expected Result

PAgP and LACP EtherChannel connections are established between the switches using the appropriate negotiation modes. Port-Channel interfaces operate as trunk links with Native VLAN 99, while end-device connections use access ports assigned to VLAN 10.

## Learning Outcome

Successfully practiced configuring EtherChannel using PAgP and LACP, establishing logical Port-Channel interfaces, configuring trunk and access ports, assigning Native VLAN 99, and verifying link aggregation using Cisco IOS commands.
