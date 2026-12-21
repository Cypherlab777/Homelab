# Grandstream GWN7822P — SW-CORE

## Overview

**SW-CORE** is the core switch of my Homelab infrastructure. It provides connectivity between the pfSense firewall, Cisco devices, the Proxmox virtualization environment and the various local networks.

In this architecture, the Grandstream participates in the OSPF domain alongside two Cisco Catalyst 3850 switches and provides connectivity between the laboratory's dynamic routing domain and pfSense's static routing environment.

| Parameter | Value |
|---|---|
| Manufacturer | Grandstream |
| Model | GWN7822P |
| Hostname | SW-CORE |
| Firmware | 1.0.15.137 |
| Role | Core Switch / L3 Routing |
| Routing Protocol | OSPFv2 |
| Router ID | 10.255.255.255 |
| Management Address | 10.255.0.99/32 |

---

## VLAN Architecture & IP Addressing

### VLAN Allocation

| VLAN | Name | Purpose |
|---|---|---|
| 10 | FAMILLE | Home network |
| 50 | CISCO | Transit between pfSense and SW-CORE |
| 99 | MGMT | Management network |
| 100 | PROXMOX | Virtualization environment |
| 250 | OSPF_DC1 | OSPF interconnection with SW-DC1 |
| 251 | OSPF_DC2 | OSPF interconnection with SW-DC2 |
| 300 | AI | Dedicated environment for AI projects |
| 999 | BLACKHOLE | Unused port isolation and native VLAN |

### Layer 3 Interfaces

| Interface | IP Address | Purpose |
|---|---|---|
| Loopback1 | 10.255.0.99/32 | SW-CORE management |
| VLAN 50 | 192.168.50.2/30 | Transit to pfSense |
| VLAN 250 | 10.255.10.1/30 | SW-DC1 interconnection |
| VLAN 251 | 10.255.20.1/30 | SW-DC2 interconnection |

![Grandstream IPv4 interfaces](Pictures/SHOW_IP_INTERFACE.png)

All four IPv4 interfaces used in this architecture are operational (`UP/UP`).

Management relies on a dedicated Loopback interface. The VLAN 99 SVI was removed following an investigation into an asymmetric routing issue.

---

## Physical Interconnections & Trunking

| Interface | Mode | Purpose |
|---|---|---|
| eth1/0/1 | Access VLAN 250 | SW-DC1 OSPF interconnection |
| eth1/0/2 | Access VLAN 251 | SW-DC2 OSPF interconnection |
| eth1/0/3 | Access VLAN 99 | Management |
| eth1/0/4 | 802.1Q Trunk | Zyxel uplink |
| eth1/0/8 | Access VLAN 10 | Home network |
| eth1/0/21 | Access VLAN 99 | Proxmox management |
| eth1/0/22 | 802.1Q Trunk | Proxmox virtual networks |
| eth1/0/23–24 | LACP — LAG1 | pfSense interconnection |

### Link Aggregation to pfSense

The configuration aggregates two physical interfaces into the logical LAG1 interface.

| Parameter | Configuration |
|---|---|
| Protocol | LACP |
| Mode | Active |
| Member interfaces | eth1/0/23 and eth1/0/24 |
| Configured speed | 2.5 Gbit/s |
| Native VLAN | 999 |
| Allowed VLANs | 10, 50, 99, 100, 300, 999 |
| DHCP Snooping | Trusted |
| Dynamic ARP Inspection | Trusted |

---

## OSPFv2 Configuration

SW-CORE participates in the OSPF domain within Area 0 alongside the two Cisco Catalyst 3850 distribution switches.

```text
router ospf
 router-id 10.255.255.255
 spf-schedule-interval 0 50 5000
 timers lsa all 5000
 timers lsa arrival 1000
 default-route-advertise always metric 1 metric-type 2
```

The OSPF Router ID is manually configured and remains distinct from the management IP address assigned to Loopback1.

### OSPF Interfaces

The Grandstream–Cisco interconnections rely on two dedicated VLANs, each with its own /30 subnet.

| Parameter | SW-DC1 | SW-DC2 |
|---|---|---|
| Grandstream interface | eth1/0/1 | eth1/0/2 |
| Logical interface | VLAN 250 | VLAN 251 |
| Cisco interface | Gi1/0/1 | Gi1/0/2 |
| Grandstream address | 10.255.10.1/30 | 10.255.20.1/30 |
| Cisco address | 10.255.10.2/30 | 10.255.20.2/30 |
| Area | 0 | 0 |
| Network Type | Broadcast | Broadcast |
| Grandstream OSPF cost | 1 | 1 |
| MTU | 1500 | 1500 |
| Hello / Dead Interval | 10s / 40s | 10s / 40s |

The Grandstream physical interfaces operate in access mode, while routing and OSPF are configured on the corresponding VLAN interfaces.

On the Cisco side, the interconnections use routed physical interfaces configured with `no switchport`.


**VLAN 250 — SW-DC1**

![OSPF interface VLAN 250](Pictures/SHOW_IP_OSPF_VLAN_250.png)

**VLAN 251 — SW-DC2**

![OSPF interface VLAN 251](Pictures/SHOW_IP_OSPF_VLAN_251.png)


### OSPF Adjacencies

| Neighbor | Router ID | Neighbor Address | Interface | State |
|---|---|---|---|---|
| SW-DC1 | 10.255.10.99 | 10.255.10.2 | VLAN 250 | FULL/Backup |
| SW-DC2 | 10.255.20.99 | 10.255.20.2 | VLAN 251 | FULL/Backup |

![Grandstream OSPF adjacencies](Pictures/SHOW_IP_OSPF_NEIGHBOR.png)

SW-CORE acts as the Designated Router (DR) on both segments, while the Catalyst 3850 switches act as Backup Designated Routers (BDRs) on their respective segments.

At the time of the capture, both adjacencies had been established for more than 46 hours.

### Grandstream — Cisco Interoperability

During the initial deployment, OSPF adjacencies configured in Point-to-Point mode remained stuck during the EXSTART and EXCHANGE phases.

The investigation involved several comparative tests, Wireshark captures, DBD packet analysis and discussions with Grandstream technical support.

Switching both ends to Broadcast mode established the adjacencies in the FULL state.

| Interconnection | Network Type | Result |
|---|---|---|
| Grandstream ↔ Cisco | Point-to-Point | EXSTART / EXCHANGE |
| Grandstream ↔ Cisco | Broadcast | FULL |
| Cisco ↔ Cisco | Point-to-Point | FULL |

Grandstream support confirmed that a compatibility adjustment would be included in a future firmware release.

**Troubleshooting Report**

[OSPF Adjacency Stuck in EXSTART/EXCHANGE — Cisco Catalyst 3850 & Grandstream GWN7822P](../../../../../Troubleshooting/2026-11-18-ospf-exstart/README.md)

---

## Dynamic Routing & Path Selection

### Default Route Advertisement

SW-CORE injects a default route into the OSPF domain.

```text
default-route-advertise always metric 1 metric-type 2
```

Both Catalyst 3850 switches learn this route as `O*E2` in their routing tables.

> [!NOTE]
> The `always` parameter causes the default route to be advertised unconditionally. A loss of connectivity to pfSense could therefore result in external traffic being blackholed if the OSPF adjacencies remain operational.
> In the current architecture, the additional impact of this behavior remains limited because pfSense is the only Internet exit point. Withdrawing the OSPF advertisement would not restore connectivity in the absence of an alternative path.

### IPv4 Routing Table

SW-CORE combines directly connected networks, static routes and routes dynamically learned through OSPF.

![Grandstream IPv4 routing table](Pictures/SHOW_IP_ROUTE.png)

All six user networks and both Catalyst 3850 management loopbacks are learned dynamically.

### OSPF Cost Calculation

The Grandstream OSPF interfaces have a manually configured cost of 1.

The Catalyst 3850 switches use a reference bandwidth of 100 Gbit/s, while their direct interconnection has a manually configured cost of 90.

| Destination | Calculation | Total Cost |
|---|---|---:|
| Catalyst 3850 loopbacks | 1 + 1 | 2 |
| User networks | 1 + 100 | 101 |
| SW-DC1 ↔ SW-DC2 interconnection | 1 + 90 | 91 |

These results illustrate the cumulative and directional nature of OSPF costs.

### Equal-Cost Multi-Path (ECMP)

Two equal-cost paths are installed toward the interconnection network between the Catalyst 3850 switches.

| Destination | Next hop | Interface | Cost |
|---|---|---|---:|
| 10.255.30.0/30 | 10.255.10.2 | VLAN 250 | 91 |
| 10.255.30.0/30 | 10.255.20.2 | VLAN 251 | 91 |

The simultaneous presence of these two paths in the routing table illustrates how ECMP operates.

---

## Static Routing & Route Summarization

### Interconnection with pfSense

pfSense does not participate in the OSPF routing process.

The interconnection between the dynamic routing domain and the firewall relies on a dedicated transit network and static routes.

| Device | IP Address |
|---|---|
| pfSense | 192.168.50.1/30 |
| SW-CORE | 192.168.50.2/30 |

### Grandstream Configuration

```text
ip unicast-routing
ip default-gateway 192.168.50.1
ip route 192.168.99.0/24 192.168.50.1
ip route 10.255.0.0/19 null0
```

| Destination | Next hop | Purpose |
|---|---|---|
| 0.0.0.0/0 | 192.168.50.1 | Default route |
| 192.168.99.0/24 | 192.168.50.1 | Return path to the management network |
| 10.255.0.0/19 | Null0 | Discard route |

### Static Routes on pfSense

The static routes configured on pfSense use the SW-CORE transit address as their next hop.

![Static routes configured on pfSense](Pictures/SHOW_STATIC_ROUTE.png)

| Destination | Next hop | Purpose |
|---|---|---|
| 10.255.0.99/32 | 192.168.50.2 | SW-CORE management |
| 10.255.10.99/32 | 192.168.50.2 | SW-DC1 management |
| 10.255.20.99/32 | 192.168.50.2 | SW-DC2 management |
| 10.255.0.0/19 | 192.168.50.2 | OSPF infrastructure network summary |
| 172.16.120.99/32 | 192.168.50.2 | SW-A1 management |
| 172.16.220.99/32 | 192.168.50.2 | SW-A2 management |

The `10.255.0.0/19` prefix covers the address range from `10.255.0.0` to `10.255.31.255`.

The specific /32 routes to the loopbacks are retained in the pfSense configuration, although they are also covered by the summary route.

### Routing Loop Prevention with Null0

The /19 summary also includes destinations that do not correspond to any currently deployed network.

Without a discard route, an unknown destination within this summary could cause a routing loop between pfSense and SW-CORE due to their respective routes.

A static route to Null0 is therefore configured on the Grandstream.

```text
ip route 10.255.0.0/19 null0
```

This route appears in the routing table with the `B` (Blackhole) flag.

### Applying Longest Prefix Match

| Destination | Selected Prefix | Action |
|---|---|---|
| 10.255.0.99 | 10.255.0.99/32 | Local loopback |
| 10.255.10.99 | 10.255.10.99/32 | OSPF via SW-DC1 |
| 10.255.20.99 | 10.255.20.99/32 | OSPF via SW-DC2 |
| 10.255.30.1 | 10.255.30.0/30 | OSPF — ECMP |
| 10.255.15.50 | 10.255.0.0/19 | Discard via Null0 |
| 8.8.8.8 | 0.0.0.0/0 | pfSense |

More specific routes take precedence over the discard route through Longest Prefix Match.

---

## Management & Asymmetric Routing

SW-CORE management relies on a dedicated Loopback interface.

```text
interface loopback1
 ip address 10.255.0.99/32
```

Unlike the Catalyst 3850 loopbacks, this interface is not explicitly included in the OSPF routing process.

### Initial Issue

In a previous configuration, SW-CORE had an SVI directly connected to VLAN 99, which was shared with pfSense and the management workstation.

This configuration allowed return traffic to bypass pfSense, causing intermittent SSH disconnections and ICMP Redirect messages.

### Implemented Solution

- Removal of the VLAN 99 SVI from SW-CORE.
- Use of management loopbacks on Layer 3 devices.
- Use of the `192.168.50.0/30` transit network.
- Configuration of the required static routes on pfSense.
- Configuration of a return route to the management network on SW-CORE.

This change restored a symmetric path through the firewall and stabilized SSH sessions.

**Troubleshooting Report**

[Asymmetric Routing — SSH Disconnections, ICMP Redirects & pfSense Stateful Firewall](../../../../../Troubleshooting/2026-12-10-asymmetric-routing/README.md)

---

## Security & Hardening

Access to the Grandstream management services is restricted to the management workstation through the `MGMT_ONLY` ACL.

| Mechanism | Implementation |
|---|---|
| Management ACL | Authorized source address 192.168.99.50/32 |
| SSH | TCP/22 |
| HTTPS | TCP/443 |
| DHCP Snooping | VLANs 10 and 100 |
| Dynamic ARP Inspection | VLANs 10 and 100 |
| Port Security | Relevant access interfaces |
| Sticky MAC Learning | Secure MAC address learning |
| Restrict Mode | Filtering of violating frames |
| Spanning Tree | Layer 2 loop prevention |
| BPDU Guard | Protection of the relevant Edge interfaces |
| VLAN 999 | Unused port isolation |
| LLDP | Disabled |

### Time Synchronization

SW-CORE uses pfSense as its reference server for time synchronization through SNTP.

```text
sntp host 192.168.99.1 port 123
```

Time synchronization facilitates event correlation across different devices during network investigations.

---

## Configuration Files

The published configuration has been sanitized to remove authentication credentials and mask sensitive hardware identifiers.

It is intended for technical laboratory documentation and does not constitute a complete backup suitable for full device restoration.

[View the SW-CORE configuration](Configs/show_running-config_SW-CORE.txt)