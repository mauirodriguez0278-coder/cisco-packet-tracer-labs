# GRE Tunnel Configuration and Routing

## Overview

This project demonstrates the configuration and implementation of Generic Routing Encapsulation (GRE) tunnels using Cisco Packet Tracer. It covers the establishment of a GRE tunnel between two routers over a WAN connection and the configuration of internal routers to enable communication between remote networks through the tunnel.

The laboratory also implements EIGRP routing to advertise internal networks and the GRE tunnel network, allowing routers to exchange routing information and establish end-to-end connectivity.

## Objectives

- Configure WAN interfaces between two routers.
- Establish a GRE tunnel between remote routers.
- Configure tunnel source and destination addresses.
- Assign IP addresses to GRE tunnel interfaces.
- Connect internal routers to the GRE tunnel endpoints.
- Configure EIGRP to advertise internal networks and tunnel interfaces.
- Verify tunnel connectivity and routing information.

## Network Topology

![Network Topology](topology.png)

## Configurations and Implementations

### GRE Tunnel Configuration

- Configured physical WAN interfaces between R1 and R2.
- Assigned IP addresses to the WAN interfaces.
- Created Tunnel 0 on both routers.
- Configured tunnel source and destination addresses.
- Applied GRE IP tunnel mode.
- Assigned IP addresses to the tunnel interfaces.
- Verified tunnel interface status and connectivity.

### Internal Router Configuration

- Connected R3 and R4 to R1.
- Connected R5 and R6 to R2.
- Assigned IP addresses to the internal router interfaces.
- Configured interface descriptions and enabled the interfaces.

### EIGRP Routing Through GRE

- Configured EIGRP using Autonomous System number 100.
- Advertised the GRE tunnel network.
- Advertised internal networks connected to R1 and R2.
- Disabled automatic route summarization.
- Enabled routing information exchange through the GRE tunnel.

### GRE Tunnel Verification

- Verified physical and tunnel interfaces using `show ip interface brief`.
- Checked tunnel configurations using `show running-config interface tunnel 0`.
- Verified learned routes using `show ip route`.
- Tested connectivity between tunnel endpoints and internal networks using ping.

## Important Verification Commands

```bash
show ip interface brief
show ip route
show ip protocols
show running-config interface tunnel 0
ping
```

## Technologies and Tools

- Cisco Packet Tracer
- Cisco IOS CLI
- Generic Routing Encapsulation (GRE)
- EIGRP
- WAN Serial Interfaces
- Tunnel Interfaces
- IPv4 Addressing
- Network Routing and Troubleshooting

## GRE Tunnel Notes

- GRE supports multicast and broadcast traffic.
- GRE supports IPv4 and IPv6 encapsulation.
- GRE alone does not provide authentication or encryption.
- GRE over IPsec can provide additional security through encryption and authentication.

## Learning Outcomes

This laboratory provided practical experience in establishing GRE tunnels, configuring WAN connections, connecting internal networks, and implementing EIGRP routing through tunnel interfaces. It strengthened my understanding of tunneling technologies and communication between geographically separated networks.

## Author

Computer Engineering Student  
Cisco Networking and IT Enthusiast
