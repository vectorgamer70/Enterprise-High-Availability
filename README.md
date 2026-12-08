# Enterprise High Availability Network Design

## Project Overview

This project demonstrates the design, configuration, and verification of a redundant enterprise network using Cisco Packet Tracer.

The network uses a layered architecture consisting of perimeter, core, and access switching, with redundant routing paths and dual ISP connectivity. The design focuses on maintaining network availability during infrastructure failures while providing centralized network services and secure device management.

## Network Topology

![Enterprise High Availability Network Topology](Topology/Enterprise-HA-Topology.png)

*Enterprise network topology created in Cisco Packet Tracer.*

## Key Features

- **Gateway Redundancy:** HSRP provides redundant default gateways across internal VLANs, with active gateway distribution between the two core switches.
- **Dynamic Routing:** OSPF provides internal routing and route exchange between the core and perimeter layers.
- **Dual ISP Connectivity:** eBGP connects the enterprise perimeter to two independent ISP routers.
- **Link Aggregation:** Layer 2 and Layer 3 EtherChannels provide bundled connectivity and link redundancy.
- **VLAN Segmentation:** Separate VLANs support workstation, server, administrative, and management traffic.
- **Spanning Tree:** Rapid-PVST provides Layer 2 loop prevention and optimized root bridge placement.
- **Network Services:** Centralized DHCP, DNS, syslog, NTP, and TACACS+ services.
- **Access Layer Security:** DHCP snooping, Dynamic ARP Inspection, and controlled SSH management access.

## Network Architecture

The network is organized into three primary layers:

### Perimeter Layer
Two Cisco Catalyst 3650 switches provide redundant connections to the internal core and two ISP routers. OSPF and eBGP provide routing between the enterprise network and external networks.

### Core Layer
Two Cisco Catalyst 3650 multilayer switches provide inter-VLAN routing, HSRP gateway redundancy, OSPF routing, and redundant connectivity to the perimeter and access layers.

### Access Layer
Three Cisco Catalyst 2960 switches provide endpoint connectivity through VLAN-based segmentation and redundant uplinks to both core switches. Rapid-PVST manages Layer 2 forwarding paths.

## High Availability and Verification

The network was validated through operational command output, endpoint connectivity testing, and controlled infrastructure failure testing.

Verification included:

- HSRP active and standby gateway operation.
- OSPF neighbor relationships and route propagation.
- eBGP peering and receipt of external network prefixes.
- Six operational EtherChannel links.
- VLAN and trunk configuration.
- Rapid-PVST operation and root bridge placement.
- DHCP address assignment and DNS name resolution.
- DHCP snooping and Dynamic ARP Inspection.
- Centralized syslog, NTP, and TACACS+ services.
- SSH-based network device management.

Controlled shutdown tests were performed on one core switch, one perimeter switch, and one ISP router. The surviving infrastructure maintained network operation through the available redundant switching, routing, and ISP paths.

See [Testing and Verification](Documentation/Testing-and-Verification.md) for additional details.

## Repository Contents

| Directory / File | Description |
|---|---|
| `Topology/` | Network topology image |
| `Packet-Tracer/` | Cisco Packet Tracer project file |
| `Configurations/` | Device configurations |
| `Documentation/IP-Addressing-and-VLANs.md` | VLAN assignments and IP addressing |
| `Documentation/Routing-and-Redundancy.md` | Routing architecture and redundancy design |
| `Documentation/Testing-and-Verification.md` | Operational verification and failover results |

## Technologies

- Cisco Packet Tracer
- Cisco IOS
- Cisco Catalyst 3650 multilayer switches
- Cisco Catalyst 2960 access switches
- Cisco 2911 routers
- HSRP
- OSPF
- eBGP
- EtherChannel / PAgP
- 802.1Q VLAN trunking
- Rapid-PVST
- DHCP and DNS
- DHCP Snooping
- Dynamic ARP Inspection
- SSH
- TACACS+
- Syslog and NTP

## Project Purpose

This project demonstrates practical enterprise networking skills, including network architecture, Layer 2 and Layer 3 configuration, routing, redundancy, troubleshooting, and operational verification.

The objective was to build and validate a functioning enterprise network that can maintain connectivity when individual infrastructure components fail.