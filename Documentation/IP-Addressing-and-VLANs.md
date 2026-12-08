# IP Addressing and VLAN Design

## 1. Overview

The enterprise network uses segmented IPv4 subnets to separate workstation, server, administrative, and management traffic. Layer 3 gateway redundancy is provided by HSRP across two Cisco Catalyst 3650 core switches.

The internal VLANs use `/24` subnets. Routed point-to-point connections between the perimeter and core switches use `/30` subnets.

## 2. Internal VLANs

| VLAN | Name | Subnet | HSRP Virtual IP | Active Gateway |
|---|---|---|---|---|
| 101 | WS1 | 10.1.1.0/24 | 10.1.1.1 | COREsw1 |
| 102 | WS2 | 10.1.2.0/24 | 10.1.2.1 | COREsw2 |
| 103 | SERVER | 10.1.3.0/24 | 10.1.3.1 | COREsw1 |
| 104 | ADMIN | 10.1.4.0/24 | 10.1.4.1 | COREsw2 |
| 999 | SINKHOLE | 10.9.1.0/24 | 10.9.1.1 | COREsw1 |

### HSRP addressing

Each internal VLAN has an HSRP virtual IP address used as the default gateway by devices in that subnet.

The core switch interface addresses are:

| VLAN | COREsw1 | COREsw2 |
|---|---|---|
| 101 | 10.1.1.2 | 10.1.1.3 |
| 102 | 10.1.2.2 | 10.1.2.3 |
| 103 | 10.1.3.2 | 10.1.3.3 |
| 104 | 10.1.4.2 | 10.1.4.3 |
| 999 | 10.9.1.2 | 10.9.1.3 |

HSRP active gateway assignments are distributed between the two core switches to provide gateway redundancy and load distribution.

## 3. Infrastructure and server addressing

| Device / Function | IP Address | Network |
|---|---|---|
| DHCP Server | 10.1.3.10 | VLAN 103 |
| Syslog / NTP / TACACS+ Server | 10.1.3.20 | VLAN 103 |
| Administrative Jump Box | 10.1.4.10 | VLAN 104 |
| Switch1 Management | 10.9.1.10 | VLAN 999 |
| Switch2 Management | 10.9.1.11 | VLAN 999 |
| Switch3 Management | 10.9.1.12 | VLAN 999 |

The DHCP server provides address assignment for the workstation VLANs. DHCP relay is configured on the corresponding core switch VLAN interfaces.

## 4. Core-to-perimeter routed links

Layer 3 EtherChannels provide redundant routed connections between the perimeter and core switching layers.

| Connection | Network | First Endpoint | Second Endpoint |
|---|---|---|---|
| PERIMETER1 – COREsw1 | 10.0.0.0/30 | PERIMETER1: 10.0.0.1 | COREsw1: 10.0.0.2 |
| PERIMETER1 – COREsw2 | 10.0.0.4/30 | PERIMETER1: 10.0.0.5 | COREsw2: 10.0.0.6 |
| PERIMETER2 – COREsw1 | 10.0.0.8/30 | PERIMETER2: 10.0.0.9 | COREsw1: 10.0.0.10 |
| PERIMETER2 – COREsw2 | 10.0.0.12/30 | PERIMETER2: 10.0.0.13 | COREsw2: 10.0.0.14 |

## 5. Perimeter interconnection

A dedicated routed EtherChannel connects the two perimeter switches.

| Connection | Network | First Endpoint | Second Endpoint |
|---|---|---|---|
| PERIMETER1 – PERIMETER2 | 10.0.0.16/30 | PERIMETER1: 10.0.0.17 | PERIMETER2: 10.0.0.18 |

This link participates in the internal OSPF routing design.

## 6. ISP connectivity and BGP addressing

The enterprise network connects to two independent ISP routers using separate point-to-point Ethernet segments.

### ISP1

| Device | Interface Address |
|---|---|
| ISP1 | 1.1.1.1/29 |
| PERIMETER1 | 1.1.1.2/29 |
| PERIMETER2 | 1.1.1.3/29 |

Network: `1.1.1.0/29`

### ISP2

| Device | Interface Address |
|---|---|
| ISP2 | 2.2.2.1/29 |
| PERIMETER1 | 2.2.2.2/29 |
| PERIMETER2 | 2.2.2.3/29 |

Network: `2.2.2.0/29`

Both perimeter switches establish external BGP sessions with both ISP routers.

### Upstream test network

The upstream Google test router provides an external connectivity destination.

| Device | Interface Address |
|---|---|
| GOOGLE.RTR | 8.8.9.1/29 |
| ISP1 | 8.8.9.2/29 |
| ISP2 | 8.8.9.3/29 |

Transit network: `8.8.9.0/29`

Google test server network: `8.8.8.0/24`

Google test router gateway: `8.8.8.1`

## 7. Routing and redundancy summary

- HSRP provides redundant default gateways for internal VLANs.
- OSPF provides internal Layer 3 route exchange between the core and perimeter switches.
- eBGP provides external routing through two ISP connections.
- Layer 3 EtherChannels provide redundant routed links between switching layers.
- Layer 2 trunks carry the required VLANs between the core and access switches.
- Rapid-PVST provides Layer 2 loop prevention and path selection.



