# Advanced OSPF and Routing Configuration

## Overview

This project demonstrates the implementation of advanced routing protocols and configurations using Cisco Packet Tracer. It covers EIGRP, OSPF, route redistribution, multi-area OSPF, route summarization, special OSPF area types, and virtual links.

The laboratory involves configuring multiple routers to establish routing relationships, exchange network information, and provide connectivity across different networks and OSPF areas.

## Objectives

- Configure EIGRP and OSPF routing protocols.
- Implement route redistribution between EIGRP and OSPF.
- Configure multi-area OSPF and assign router IDs.
- Implement OSPF and EIGRP route summarization.
- Configure Stub and Totally Stubby Areas.
- Establish OSPF virtual links.
- Verify routing tables, neighbor relationships, and network connectivity.

## Network Topology

![Network Topology](topology.png)

## Configurations and Implementations

### EIGRP Configuration
- Configured EIGRP using Autonomous System number 50.
- Advertised network and loopback addresses.
- Disabled automatic route summarization.
- Verified learned routes and routing protocols.

### OSPF Configuration
- Configured OSPF using Process ID 20.
- Assigned unique router IDs.
- Advertised networks under their respective OSPF areas.
- Established OSPF neighbor relationships.

### Route Redistribution
- Implemented mutual redistribution between EIGRP and OSPF.
- Enabled routing information exchange between different routing protocols.
- Verified connectivity across routing domains.

### Multi-Area OSPF
- Configured Area 0, Area 1, Area 2, and Area 3.
- Established Area Border Routers (ABRs).
- Advertised networks across multiple OSPF areas.

### Route Summarization
- Configured OSPF route summarization on ABRs.
- Implemented EIGRP route summarization.
- Verified summarized routes in routing tables.

### OSPF Special Area Types
- Configured Stub Areas.
- Configured Totally Stubby Areas.
- Applied matching configurations on neighboring routers.
- Verified default route advertisements and OSPF neighbor relationships.

### OSPF Virtual Links
- Configured virtual links between OSPF routers.
- Used Area 3 as the transit area.
- Established logical connectivity to the OSPF backbone.
- Verified routing information and end-to-end connectivity.

## Verification Commands

```bash
show ip route
show ip protocols
show ip interface brief
show ip ospf neighbor
show ip ospf interface
show running-config
ping
```

## Tools and Technologies

- Cisco Packet Tracer
- Cisco IOS CLI
- EIGRP
- OSPF
- Route Redistribution
- Multi-Area OSPF
- Route Summarization
- Stub and Totally Stubby Areas
- OSPF Virtual Links

## Files Included

- `topology.png` – Network topology screenshot.
- `.pkt` – Cisco Packet Tracer project file.

## Learning Outcomes

This project provided hands-on experience in configuring advanced routing protocols, managing routing information, implementing multiple OSPF areas, summarizing network routes, and establishing virtual links. It strengthened my understanding of routing operations and network troubleshooting.

## Author

Computer Engineering Student  
Cisco Networking and IT Enthusiast
