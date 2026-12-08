# Routing and Redundancy Design

## 1. Overview

The enterprise network is designed with redundant Layer 2 and Layer 3 paths to reduce single points of failure and maintain connectivity during network disruptions.

The architecture consists of redundant perimeter switches, redundant core switches, dual ISP connections, and multiple access-layer uplinks.

The design incorporates HSRP, OSPF, eBGP, EtherChannel, and Rapid-PVST.

## 2. Layer 3 Switching Architecture

Two Cisco Catalyst 3650 switches provide the perimeter switching layer:

- PERIMETER1
- PERIMETER2

Two additional Cisco Catalyst 3650 switches provide the core switching layer:

- COREsw1
- COREsw2

Both perimeter switches connect to both core switches using routed Layer 3 EtherChannels.

A separate routed EtherChannel connects the two perimeter switches.

This arrangement provides multiple Layer 3 paths between the perimeter and core layers.

## 3. HSRP Gateway Redundancy

Hot Standby Router Protocol (HSRP) provides redundant default gateways for internal VLANs.

Each internal VLAN has a virtual IP address shared by the two core switches.

The active gateway assignments are distributed between the core switches:

| VLAN | Active Gateway |
|---|---|
| 101 - WS1 | COREsw1 |
| 102 - WS2 | COREsw2 |
| 103 - SERVER | COREsw1 |
| 104 - ADMIN | COREsw2 |
| 999 - SINKHOLE | COREsw1 |

The standby core switch can assume the virtual gateway role if the active switch becomes unavailable.

This arrangement also distributes normal gateway traffic across both core switches.

## 4. OSPF Internal Routing

Open Shortest Path First (OSPF) provides dynamic routing between the core and perimeter switching layers.

OSPF Area 0 is used for the internal routed infrastructure.

OSPF operates across:

- PERIMETER1 to COREsw1
- PERIMETER1 to COREsw2
- PERIMETER2 to COREsw1
- PERIMETER2 to COREsw2
- PERIMETER1 to PERIMETER2

The core switches advertise internal VLAN networks into OSPF.

The perimeter switches redistribute learned BGP routes into OSPF and originate a default route for the internal network.

This allows internal devices to reach external destinations without requiring external routing knowledge on the access layer.

## 5. External BGP Connectivity

External Border Gateway Protocol (eBGP) provides connectivity to two independent ISP routers.

| Device | Autonomous System |
|---|---|
| Enterprise | AS 65100 |
| ISP1 | AS 65001 |
| ISP2 | AS 65002 |
| GOOGLE.RTR | AS 65008 |

Both perimeter switches establish eBGP sessions with both ISP routers.

This creates four enterprise-to-provider BGP sessions.

The ISP routers also establish BGP sessions with the upstream Google test router.

The enterprise perimeter switches redistribute OSPF routes into BGP, allowing internal enterprise networks to be advertised through the external routing design.

## 6. Route Redistribution

Route redistribution connects the internal OSPF routing domain with the external BGP routing domain.

The perimeter switches implement:

- BGP-to-OSPF redistribution for external routes.
- OSPF-to-BGP redistribution for internal enterprise routes.

This enables internal and external routing information to be exchanged across the routing boundary.

## 7. EtherChannel Redundancy

EtherChannel combines multiple physical Ethernet links into logical interfaces.

The design uses both Layer 2 and Layer 3 EtherChannels.

### Layer 2 EtherChannel

A Layer 2 EtherChannel connects COREsw1 and COREsw2.

The logical connection operates as a trunk and carries the required VLANs between the core switches.

### Layer 3 EtherChannels

Routed EtherChannels connect:

- PERIMETER1 to COREsw1
- PERIMETER1 to COREsw2
- PERIMETER2 to COREsw1
- PERIMETER2 to COREsw2
- PERIMETER1 to PERIMETER2

These logical routed connections participate in OSPF.

Multiple physical links provide additional link capacity and resilience against an individual member-link failure.

## 8. Access-Layer Redundancy

Each access switch has separate uplinks to both core switches.

Rapid Per-VLAN Spanning Tree (Rapid-PVST) provides Layer 2 loop prevention.

The spanning-tree root bridge placement is coordinated with the HSRP active gateway assignments.

This allows the preferred forwarding path for each VLAN to align with its active gateway.

The redundant uplink remains available as an alternate path when spanning-tree recalculates following a topology change.

## 9. ISP Redundancy

Two separate ISP routers provide external connectivity.

Both perimeter switches connect to both provider networks through dedicated ISP Layer 2 switches.

BGP provides the routing exchange between the enterprise and the providers.

The dual-provider architecture provides alternate external routing paths if one provider or its associated connection becomes unavailable.

## 10. High Availability Design Summary

The network incorporates multiple layers of redundancy:

| Component | Technology | Purpose |
|---|---|---|
| Default gateways | HSRP | Gateway redundancy |
| Internal routing | OSPF | Dynamic route exchange |
| External routing | eBGP | Dual ISP connectivity |
| Physical link aggregation | EtherChannel | Link resilience and capacity |
| Layer 2 loop prevention | Rapid-PVST | Prevent switching loops |
| Core switching | Dual Catalyst 3650 | Redundant core infrastructure |
| Perimeter switching | Dual Catalyst 3650 | Redundant network edge |
| Internet connectivity | Dual ISP routers | Alternate external paths |

## 11. Platform

- Cisco Packet Tracer
- Cisco Catalyst 3650 Layer 3 switches
- Cisco Catalyst 2960 Layer 2 switches
- Cisco 2911 routers
- Cisco IOS command-line configuration