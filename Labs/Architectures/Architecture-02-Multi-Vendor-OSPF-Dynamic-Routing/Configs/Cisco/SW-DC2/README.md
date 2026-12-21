# Cisco Catalyst 3850 — SW-DC2

## Overview

**SW-DC2** is one of two Cisco Catalyst 3850 distribution switches in my multi-vendor OSPF lab. It provides inter-VLAN routing and DHCP services for the three VLANs connected through SW-A2.

SW-DC2 forms OSPFv2 adjacencies with SW-CORE (Grandstream GWN7822P) and SW-DC1 (Cisco Catalyst 3850) in Area 0.

**Status — Both OSPF neighbors are in FULL state. SW-DC2 reaches the SW-DC1 loopback over Gi1/0/24 at cost 91.**

---

## VLAN Architecture & IP Addressing

### Routed Interfaces

| Interface | Local address | Peer | Peer address |
|---|---|---|---|
| Gi1/0/2 | 10.255.20.2/30 | SW-CORE | 10.255.20.1 |
| Gi1/0/24 | 10.255.30.2/30 | SW-DC1 | 10.255.30.1 |
| Loopback0 | 10.255.20.99/32 | — | — |

Loopback0 provides the management address, the OSPF router ID and the source address for NTP.

### Laboratory VLANs

| VLAN | Name | Network | SVI / Default gateway |
|---|---|---|---|
| 210 | USERS2 | 172.16.210.0/24 | 172.16.210.1 |
| 220 | IT2 | 172.16.220.0/24 | 172.16.220.1 |
| 230 | HR2 | 172.16.230.0/24 | 172.16.230.1 |

SW-DC2 routes traffic between these VLANs locally. VLAN 999 serves as the native VLAN on the access trunk and the parking VLAN for unused ports.


**VLAN membership**

![VLANs 210, 220 and 230 active and unused access ports in VLAN 999](Pictures/SHOW_VLAN_BRIEF.png)

**Layer 3 interfaces**

![Local gateways and Gi1/0/2 up/up on SW-DC2](Pictures/SHOW_IP_INTERFACE_BRIEF.png)

![Gi1/0/24 and Loopback0 up/up on SW-DC2](Pictures/SHOW_IP_INTERFACE_BRIEF_2.png)


---

## Layer 3 Routing

### OSPFv2 Configuration

```cisco
router ospf 1
 router-id 10.255.20.99
 auto-cost reference-bandwidth 100000
 passive-interface Vlan210
 passive-interface Vlan220
 passive-interface Vlan230
 passive-interface Loopback0
```

OSPF is enabled per interface with `ip ospf 1 area 0`. The reference bandwidth is 100,000 Mbps. SW-DC2 advertises its three local subnets and Loopback0 without sending OSPF Hellos on those interfaces.

### OSPF Adjacencies

| Local interface | Neighbor | Neighbor router ID | Network type | Neighbor state |
|---|---|---|---|---|
| Gi1/0/2 | SW-CORE | 10.255.255.255 | Broadcast | FULL/DR |
| Gi1/0/24 | SW-DC1 | 10.255.10.99 | Point-to-point | FULL/- |

![Both OSPF neighbors in FULL state on SW-DC2](Pictures/SHOW_IP_OSPF_NEIGHBOR.png)

During interoperability testing, the Grandstream–Cisco adjacency stalled in EXSTART/EXCHANGE in point-to-point mode. With both ends set to broadcast, SW-CORE became the DR and SW-DC2 the BDR.

### OSPF Interface Costs

Gi1/0/2 has a cost of 100. I set the direct link to SW-DC1 to 90 to prefer it for traffic to the remote loopback.

![OSPF area 0 interface costs on SW-DC2, including 90 on Gi1/0/24 and 100 on Gi1/0/2](Pictures/SHOW_IP_INTERFACE_BRIEF.png)

```cisco
interface GigabitEthernet1/0/24
 description OSPF_P2P_DC1
 no switchport
 ip address 10.255.30.2 255.255.255.252
 ip ospf network point-to-point
 ip ospf 1 area 0
 ip ospf cost 90
```

### Default Route

SW-CORE advertises `0.0.0.0/0` as an OSPF external type 2 route. SW-DC2 also has a floating static default route.

| Route | Next hop under normal conditions | Administrative distance |
|---|---|---:|
| OSPF E2 | 10.255.20.1 | 110 |
| Floating static | 10.255.20.1 | 120 |

```cisco
ip route 0.0.0.0 0.0.0.0 10.255.20.1 120
```

The static route can take over if the OSPF default disappears and the next hop remains reachable. Both routes depend on SW-CORE for upstream connectivity.

---

## OSPF Path Selection

SW-DC2 uses different paths for the SW-DC1 loopback and the subnet connecting SW-DC1 to SW-CORE.

| Destination | Next hop | Exit interface | OSPF cost |
|---|---|---|---:|
| SW-DC1 loopback (`10.255.10.99/32`) | 10.255.30.1 | Gi1/0/24 | 91 |
| VLANs 110, 120 and 130 on SW-DC1 | 10.255.30.1 | Gi1/0/24 | 190 |
| SW-CORE to SW-DC1 link (`10.255.10.0/30`) | 10.255.20.1 | Gi1/0/2 | 101 |

The direct link contributes 90 to the path cost. SW-DC1 adds 1 for its loopback and 100 for each VLAN interface. This explains the metrics of 91 and 190 for routes that share the same next hop.

![SW-DC2 routing table showing the default route via SW-CORE and the routes to SW-DC1](Pictures/SHOW_IP_ROUTE.png)

I tested failover in the opposite direction. After I shut down Gi1/0/24 on SW-DC1, its route to the SW-DC2 loopback (`10.255.20.99/32`) switched from the direct link at cost 91 to SW-CORE at cost 102.

---

## DHCP Services

SW-DC2 provides one DHCP pool per local VLAN. All three pools use their respective SVI as the default gateway and `1.1.1.1` as the DNS server.

| Pool | VLAN | Excluded addresses |
|---|---|---|
| USERS2 | 210 | 172.16.210.1–172.16.210.10 |
| IT2 | 220 | 172.16.220.1–172.16.220.10 and 172.16.220.99 |
| HR2 | 230 | 172.16.230.1–172.16.230.10 |

SW-A2 uses `172.16.220.99` for management, so I excluded it from the IT2 pool.

---

## Spanning Tree & Trunk Configuration

SW-DC2 runs Rapid-PVST+ on its Layer 2 interfaces. Gi1/0/23 is the only trunk to SW-A2. Both OSPF links use routed ports.

```cisco
interface GigabitEthernet1/0/23
 description DOWNLINK SW-A2
 switchport trunk native vlan 999
 switchport trunk allowed vlan 210,220,230
 switchport mode trunk
 switchport nonegotiate
```

The alternate OSPF path protects connectivity between distribution switches. SW-A2 still depends on its single uplink to SW-DC2.

---

## Management & NTP

| Parameter | Configuration |
|---|---|
| Management interface | Loopback0 — 10.255.20.99/32 |
| Remote CLI | SSHv2 with local authentication |
| Management workstation | 192.168.99.50 |
| Console and VTY idle timeout | 60 minutes |
| NTP server | 192.168.99.1 (pfSense) |
| NTP source | Loopback0 |
| Time zone | CET / CEST |

pfSense has static host routes for SW-DC2 (`10.255.20.99/32`) and SW-A2 (`172.16.220.99/32`). Both use the SW-CORE transit address `192.168.50.2` as their next hop.

![pfSense static routes for the management addresses of the five switches via 192.168.50.2](Pictures/SHOW_STATIC_ROUTE.png)

---

## Security & Hardening

Extended ACL 101 is applied inbound to VTY lines 0–15. The rule specifies the management workstation as the source and Loopback0 as the destination.

```cisco
ip access-list extended 101
 10 permit ip host 192.168.99.50 host 10.255.20.99
```

The VTY lines accept SSH only. ACL 101 controls remote CLI access. No inter-VLAN filtering ACL is applied to the three user SVIs in this configuration.

| Mechanism | Implementation |
|---|---|
| Web management | HTTP and HTTPS servers disabled |
| VLAN 999 (BLACKHOLE) | Gi1/0/1 and Gi1/0/3–22 |
| Administrative shutdown | Gi1/0/1, Gi1/0/3–9 and Gi1/0/11–20 |
| DTP | Negotiation disabled on Gi1/0/1 and Gi1/0/3–23 |
| Event logging | Sequence numbers and millisecond timestamps with time zone |

---

## Configuration Files

The published configuration omits local credentials and the enable secret. It is intended for documentation and cannot serve as a complete device backup.

[View the sanitized SW-DC2 running configuration](Configs/show_running-config_SW-DC2.txt)