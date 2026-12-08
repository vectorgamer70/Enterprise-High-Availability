# Network Testing and Verification

## 1. Overview

The enterprise high-availability network was validated using Cisco IOS operational commands and end-to-end connectivity testing in Cisco Packet Tracer.

Verification focused on routing, gateway redundancy, link aggregation, VLAN operation, DHCP services, network security features, and external connectivity.

## 2. HSRP Verification

**Command:**

`show standby brief`

Purpose:
- Verify HSRP group membership.
- Confirm active and standby core switches.
- Confirm virtual IP addresses.
- Verify gateway redundancy assignments.

Expected design:
- VLAN 101: COREsw1 active
- VLAN 102: COREsw2 active
- VLAN 103: COREsw1 active
- VLAN 104: COREsw2 active
- VLAN 999: COREsw1 active

## 3. OSPF Verification

**Commands:**

`show ip ospf neighbor`

`show ip route ospf`

`show ip protocols`

Purpose:
- Verify OSPF neighbor relationships.
- Confirm dynamic route exchange.
- Verify internal VLAN routes are advertised.
- Confirm the default route is available to the core switches.

## 4. BGP Verification

**Commands:**

`show ip bgp summary`

`show ip bgp`

`show ip route bgp`

Purpose:
- Verify BGP neighbor relationships with both ISP routers.
- Confirm external route advertisements.
- Verify that the enterprise has external routing information from the providers.

Expected design:
- Each perimeter switch peers with ISP1 and ISP2.
- ISP1 and ISP2 peer with GOOGLE.RTR.

## 5. EtherChannel Verification

**Command:**

`show etherchannel summary`

Purpose:
- Verify logical port-channel interfaces.
- Confirm physical member links are bundled.
- Verify Layer 2 and Layer 3 EtherChannel operation.

Expected design:
- One Layer 2 EtherChannel between the core switches.
- Routed EtherChannels between the perimeter and core switches.
- One routed EtherChannel between the perimeter switches.

## 6. VLAN and Trunk Verification

**Commands:**

`show vlan brief`

`show interfaces trunk`

Purpose:
- Verify VLAN creation and port assignments.
- Confirm trunk operation.
- Verify native VLAN and allowed VLAN configuration.

## 7. DHCP Snooping and Dynamic ARP Inspection

**Commands:**

`show ip dhcp snooping`

`show ip dhcp snooping binding`

`show ip arp inspection`

`show ip arp inspection interfaces`

Purpose:
- Verify DHCP snooping operation.
- Confirm DHCP client bindings.
- Verify trusted and untrusted interfaces.
- Confirm Dynamic ARP Inspection is active on the configured VLANs.

## 8. Access-Layer Verification

**Commands:**

`show spanning-tree`

`show spanning-tree inconsistentports`

`show cdp neighbors`

Purpose:
- Verify spanning-tree operation and root bridge placement.
- Confirm there are no inconsistent ports.
- Verify physical connectivity between access and core switches.

## 9. Connectivity Verification

Connectivity testing should demonstrate communication across the internal network and through the external routing infrastructure.

Suggested tests:

| Source | Destination | Purpose |
|---|---|---|
| WS1 workstation | Internal server | Internal connectivity |
| WS2 workstation | Internal server | Internal connectivity |
| Administrative jump box | Network devices | Management reachability |
| Internal workstation | Google test server | External connectivity |

**Command:**

`ping <destination-IP>`

Successful replies demonstrate IP reachability between the tested endpoints.

## 10. Centralized Services Verification

Verify that network devices can reach the centralized services server.

Services include:
- DHCP
- DNS
- Syslog
- NTP
- TACACS+

Verify service operation using the relevant device commands and client-side tests.

## 11. Verification Results

| Feature | Verification | Result |
|---|---|---|
| HSRP | `show standby brief` on COREsw1 and COREsw2 | **PASS** — All five VLANs have active and standby gateways. Active gateway assignments match the design. |
| OSPF | `show ip ospf neighbor` and `show ip route ospf` | **PASS** — Both core switches have established OSPF adjacencies with the perimeter switches and each other. External routes are learned through redundant perimeter paths. |
| BGP neighbor verification | `show ip bgp summary` on PERIMETER1 and PERIMETER2 | **PASS** — All four eBGP sessions to ISP1 and ISP2 are established. Each session receives four prefixes. |
| BGP route verification | `show ip bgp` on PERIMETER1 and PERIMETER2 | **PASS** — Both perimeter switches have learned the Google test network through both ISP providers. Internal enterprise routes are also present in the BGP tables. ISP1 is the selected path to the Google test network, with ISP2 available as an alternate. |
| EtherChannel | `show etherchannel summary` on PERIMETER1, PERIMETER2, COREsw1, and COREsw2 | PASS — All 12 port-channels are operational. All member interfaces are bundled using PAgP. Layer 2 and Layer 3 EtherChannels match the network design. |
| VLAN and trunk verification | `show vlan brief` and `show interfaces trunk` on COREsw1 and COREsw2 | PASS — Both core switches have matching VLAN databases. All required VLANs are active, and the core-to-core and access-layer trunks are operational with the intended native VLAN and allowed VLAN assignments. |
| Access VLAN and trunk verification | `show vlan brief` and `show interfaces trunk` on Switch1, Switch2, and Switch3 | PASS — All required VLANs are active, endpoint ports are assigned to their intended VLANs, and all six access uplinks are operational trunks using native VLAN 999. Allowed VLANs match the access-layer design. |
| DHCP snooping and DAI | `show ip dhcp snooping`, `show ip dhcp snooping binding`, `show ip arp inspection`, and `show ip arp inspection interfaces` on Switch1 and Switch2 | PASS — DHCP snooping and Dynamic ARP Inspection are enabled and operational on VLANs 101 and 102. Both switches have learned DHCP client bindings, access ports are untrusted, and uplinks are trusted. No drops or validation failures were recorded. |
| Spanning Tree | `show spanning-tree` and `show spanning-tree inconsistentports` on access switches | PASS — Rapid-PVST root bridge placement and forwarding paths match the intended VLAN design. Redundant uplinks provide loop protection, with no inconsistent ports reported. |
| WS1 connectivity | `ipconfig /renew` and ping tests to 10.1.3.10, 10.1.3.20, and 8.8.8.1 | PASS — WS1 received DHCP address 10.1.1.100 with the correct gateway and DNS settings. All three connectivity tests succeeded with 0% packet loss. |
| WS2 connectivity | `ipconfig /renew` and ping tests to 10.1.3.10, 10.1.3.20, and 8.8.8.1 | PASS — WS2 received DHCP address 10.1.2.101 with the correct gateway and DNS settings. All destinations were reachable. The initial DHCP-server ping lost one packet; subsequent replies succeeded. |
| DHCP services | DHCP server configuration and workstation `ipconfig /renew` results | PASS — Separate DHCP pools serve VLANs 101 and 102. Both pools provide the correct subnet, address range, HSRP default gateway, and DNS server. Both workstations successfully obtained addresses through DHCP relay. |
| DNS resolution | `nslookup google.com` and `nslookup www.google.com` from WS1 | PASS — Both DNS queries successfully resolved to 8.8.8.8 using the internal DNS server at 10.1.3.10. |
| Centralized management services | Syslog, NTP, and TACACS+ service verification | PASS — Syslog is receiving network-device logs, network devices are synchronized through NTP, and TACACS+ authentication has been repeatedly tested successfully. |
| Redundancy and failover testing | Controlled shutdown of one core switch, one perimeter switch, and one ISP router | PASS — Tested failures at the core, perimeter, and ISP layers. The surviving infrastructure maintained network operation through redundant switching, routing, and ISP connectivity. |

## 12. Conclusion

The verification process documents the operational state of the network and provides evidence that the configured high-availability features are functioning as intended.

Command output and connectivity results will be included as supporting project evidence.