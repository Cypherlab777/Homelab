# Cisco Catalyst 3850 — SW-DC1

## Overview

**SW-DC1** is one of two Cisco Catalyst 3850 distribution switches in my multi-vendor OSPF lab. It provides inter-VLAN routing and DHCP services for the three VLANs connected through SW-A1.

SW-DC1 forms OSPFv2 adjacencies with SW-CORE (Grandstream GWN7822P) and SW-DC2 (Cisco Catalyst 3850) in Area 0.

**Status — Direct routing and failover to the SW-DC2 loopback verified from SW-DC1.**

---

## VLAN Architecture & IP Addressing

### Routed Interfaces

| Interface | Local address | Peer | Peer address |
|---|---|---|---|
| Gi1/0/1 | 10.255.10.2/30 | SW-CORE | 10.255.10.1 |
| Gi1/0/24 | 10.255.30.1/30 | SW-DC2 | 10.255.30.2 |
| Loopback0 | 10.255.10.99/32 | — | — |

Loopback0 provides the management address, the OSPF router ID and the source address for NTP.

### Laboratory VLANs

| VLAN | Purpose | Network | SVI / Default gateway |
|---|---|---|---|
| 110 | Users | 172.16.110.0/24 | 172.16.110.1 |
| 120 | IT | 172.16.120.0/24 | 172.16.120.1 |
| 130 | HR | 172.16.130.0/24 | 172.16.130.1 |

SW-DC1 routes traffic between these VLANs locally. VLAN 999 serves as the native VLAN on the access trunk and the parking VLAN for unused ports.

**VLAN membership**

![VLANs 110, 120 and 130 active and ports Gi1/0/2 through Gi1/0/22 assigned to VLAN 999](Pictures/SHOW_VLAN_BRIEF.webp)

**Layer 3 interfaces**

![Local gateways and Gi1/0/1 up/up on SW-DC1](Pictures/SSHOW_IP_INTERFACE_BRIEF.webp)

![Gi1/0/24 and Loopback0 up/up on SW-DC1](Pictures/SHOW_IP_INTERFACE_BRIEF_2.webp)

---

## Layer 3 Routing

### OSPFv2 Configuration

```cisco
router ospf 1
 router-id 10.255.10.99
 auto-cost reference-bandwidth 100000
 passive-interface Vlan110
 passive-interface Vlan120
 passive-interface Vlan130
 passive-interface Loopback0
```

OSPF is enabled per interface with `ip ospf 1 area 0`. The reference bandwidth is 100,000 Mbps. SW-DC1 advertises its three local subnets and Loopback0 without sending OSPF Hellos on those interfaces.

### OSPF Adjacencies

| Local interface | Neighbor | Neighbor router ID | Network type | Neighbor state |
|---|---|---|---|---|
| Gi1/0/1 | SW-CORE | 10.255.255.255 | Broadcast | FULL/DR |
| Gi1/0/24 | SW-DC2 | 10.255.20.99 | Point-to-point | FULL/– |

![Both OSPF neighbors in FULL state on SW-DC1](Pictures/SHOW_IP_OSPF_NEIGHBOR.webp)

During interoperability testing, the Grandstream–Cisco adjacency stalled in EXSTART/EXCHANGE in point-to-point mode. With both ends set to broadcast, SW-CORE became the DR and SW-DC1 the BDR.

### OSPF Interface Costs

Gi1/0/1 has a cost of 100. I set the direct link to SW-DC2 to 90 to prefer it for traffic to the remote loopback.

![OSPF area 0 interface costs on SW-DC1, including 90 on Gi1/0/24 and 100 on Gi1/0/1](Pictures/SHOW_IP_OSPF_INTERFACE_BRIEF.webp)

```cisco
interface GigabitEthernet1/0/24
 description OSPF_P2P_DC2
 no switchport
 ip address 10.255.30.1 255.255.255.252
 ip ospf network point-to-point
 ip ospf 1 area 0
 ip ospf cost 90
```

### Default Route

SW-CORE advertises `0.0.0.0/0` as an OSPF external type 2 route. SW-DC1 also has a floating static default route.

| Route | Next hop under normal conditions | Administrative distance |
|---|---|---:|
| OSPF E2 | 10.255.10.1 | 110 |
| Floating static | 10.255.10.1 | 120 |

```cisco
ip route 0.0.0.0 0.0.0.0 10.255.10.1 120
```

The static route can take over if the OSPF default disappears and the next hop remains reachable. Both routes depend on SW-CORE for upstream connectivity.

---

## OSPF Path Selection & Failover

SW-DC1 reaches the SW-DC2 loopback (`10.255.20.99/32`) directly via `10.255.30.2` at cost 91. The route to the separate transit network `10.255.20.0/30` goes through SW-CORE at cost 101.

![SW-DC1 routing table showing the OSPF E2 default via SW-CORE and the direct route to the SW-DC2 loopback](Pictures/SHOW_IP_ROUTE.webp)

After I shut down Gi1/0/24, SW-DC1 reached the same loopback through SW-CORE at cost 102. In both cases, an intra-area OSPF route to the /32 carried the traffic. The architecture README contains the before-and-after routing tables and traceroutes.

---

## DHCP Services

SW-DC1 provides one DHCP pool per local VLAN. All three pools use their respective SVI as the default gateway and `1.1.1.1` as the DNS server.

| Pool | VLAN | Excluded addresses |
|---|---|---|
| USERS | 110 | 172.16.110.1–172.16.110.10 |
| IT | 120 | 172.16.120.1–172.16.120.10 and 172.16.120.99 |
| HR | 130 | 172.16.130.1–172.16.130.10 |

The additional exclusion in the IT pool protects the static management address of SW-A1.

---

## Spanning Tree & Trunk Configuration

SW-DC1 runs Rapid-PVST+ on its Layer 2 interfaces. Gi1/0/23 is the only trunk to SW-A1. Both OSPF links use routed ports.

```cisco
interface GigabitEthernet1/0/23
 description DOWNLINK_SW-A1
 switchport trunk native vlan 999
 switchport trunk allowed vlan 110,120,130
 switchport mode trunk
 switchport nonegotiate
```

The alternate OSPF path protects connectivity between distribution switches. SW-A1 still depends on its single uplink to SW-DC1.

---

## Management & NTP

| Parameter | Configuration |
|---|---|
| Management interface | Loopback0 — 10.255.10.99/32 |
| Remote CLI | SSHv2 with local authentication |
| Management workstation | 192.168.99.50 |
| Console and VTY idle timeout | 60 minutes |
| NTP server | 192.168.99.1 (pfSense) |
| NTP source | Loopback0 |
| Time zone | CET / CEST |

pfSense forwards traffic for `10.255.10.99/32` to SW-CORE at `192.168.50.2`. SW-CORE uses `10.255.0.99` for management and `10.255.255.255` as its OSPF router ID.

![pfSense static routes for the management addresses of the five switches via 192.168.50.2](Pictures/SHOW_STATIC_ROUTE.webp)

---

## Security & Hardening

Extended ACL 101 is applied inbound to VTY lines 0–15. The rule specifies the management workstation as the source and Loopback0 as the destination.

```cisco
ip access-list extended 101
 10 permit ip host 192.168.99.50 host 10.255.10.99
```

The VTY lines accept SSH only. ACL 101 controls remote CLI access. No inter-VLAN filtering ACL is applied to the three user SVIs in this configuration.

| Mechanism | Implementation |
|---|---|
| Web management | HTTP and HTTPS servers disabled |
| Unused access ports | Gi1/0/2–22 assigned to VLAN 999 and shut down |
| DTP | Negotiation disabled on Gi1/0/2–23 |
| Login auditing | Successful logins recorded |
| Event logging | Sequence numbers and millisecond timestamps with time zone |

---

## Configuration Files

The published configuration omits local credentials and the enable secret. It is intended for documentation and cannot serve as a complete device backup.

[View the sanitized SW-DC1 running configuration](Configs/show_running-config_SW-DC1.txt)
