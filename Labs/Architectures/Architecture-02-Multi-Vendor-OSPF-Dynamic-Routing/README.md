# 🏗️ Architecture 02 — Multi-Vendor OSPF Dynamic Routing

## Overview

This second architecture of my homelab is based on the deployment of the **OSPFv2** dynamic routing protocol in a physical multi-vendor environment combining two Cisco Catalyst 3850 switches and a Grandstream GWN7822P.

The objective is to experiment with dynamic routing, multi-vendor interoperability, path selection and network convergence in the event of a link failure.

This architecture introduces Layer 3 routed links, distribution switch management through Loopback interfaces and user network segmentation by distribution switch.

**Status — Architecture deployed and OSPF failover validated from SW-DC1 to SW-DC2.**

---

## ⭐ Key Features

- Multi-vendor OSPFv2 dynamic routing (Cisco / Grandstream).
- Single Area architecture (Area 0) with three participating devices.
- Layer 3 routed links using /30 subnets.
- Broadcast and Point-to-Point OSPF networks.
- Distribution switch management through Loopback interfaces.
- OSPF External Type 2 default route advertisement.
- Floating static routes with an administrative distance of 120.
- Path optimization through OSPF cost adjustments.
- Inter-VLAN routing and DHCP services on the Catalyst 3850 switches.
- OSPF failover validation during a link failure.
- Investigation of OSPF interoperability, asymmetric routing and DHCP issues caused by Port Security violations.

---

## 🗺️ Network Topology

![Multi-Vendor OSPF Topology](../../../Diagrams/Ospf/multi-vendor-ospf.png)

*Multi-vendor OSPFv2 architecture with path optimization, management Loopback interfaces and Layer 3 link redundancy.*

### Network Devices and Technical Documentation

| Device | Model | Role | Documentation |
|---|---|---|---|
| SW-CORE | Grandstream GWN7822P | Core Switching — Layer 3 / OSPF | [SW-CORE](Configs/Grandstream/README.md) |
| SW-DC1 | Catalyst 3850 | Core / Distribution — Layer 3 / OSPF | [SW-DC1](Configs/Cisco/SW-DC1/README.md) |
| SW-DC2 | Catalyst 3850 | Core / Distribution — Layer 3 / OSPF | [SW-DC2](Configs/Cisco/SW-DC2/README.md) |
| SW-A1 | Catalyst 2960-X | Access Layer — Layer 2 | [SW-A1](Configs/Cisco/SW-A1/README.md) |
| SW-A2 | Catalyst 2960-X | Access Layer — Layer 2 | [SW-A2](Configs/Cisco/SW-A2/README.md) |

Each device has its own documentation covering its addressing scheme, configuration parameters, interfaces, security mechanisms, CLI screenshots and sanitized configuration.

---

## 🧱 Network Architecture

The infrastructure is based on a triangular Layer 3 topology between SW-CORE, SW-DC1 and SW-DC2, allowing alternative paths to be established within the OSPF domain.

- **pfSense** handles traffic filtering, NAT, static routing, security policies and Internet access.
- **SW-CORE** participates in the OSPF domain, provides connectivity to pfSense and advertises the default route.
- **SW-DC1 and SW-DC2** provide dynamic routing, inter-VLAN routing, user network gateways and DHCP services.
- **SW-A1 and SW-A2** provide Layer 2 switching, VLAN segmentation and access port security.

Each access switch is connected to its distribution switch through an 802.1Q trunk link.

| Access Switch | Distribution | Allowed VLANs | Native VLAN |
|---|---|---|---|
| SW-A1 | SW-DC1 | 110, 120, 130 | 999 |
| SW-A2 | SW-DC2 | 210, 220, 230 | 999 |

---

## 🌐 Network Segmentation and IP Addressing

### Transit Networks and Routed Links

| Link | Subnet | Endpoint A | Endpoint B |
|---|---|---|---|
| pfSense ↔ SW-CORE | 192.168.50.0/30 | 192.168.50.1 | 192.168.50.2 |
| SW-CORE ↔ SW-DC1 | 10.255.10.0/30 | 10.255.10.1 | 10.255.10.2 |
| SW-CORE ↔ SW-DC2 | 10.255.20.0/30 | 10.255.20.1 | 10.255.20.2 |
| SW-DC1 ↔ SW-DC2 | 10.255.30.0/30 | 10.255.30.1 | 10.255.30.2 |

### User Networks

| VLAN | Purpose | Subnet | Gateway | Distribution |
|---|---|---|---|---|
| 110 | Users | 172.16.110.0/24 | 172.16.110.1 | SW-DC1 |
| 120 | IT | 172.16.120.0/24 | 172.16.120.1 | SW-DC1 |
| 130 | HR | 172.16.130.0/24 | 172.16.130.1 | SW-DC1 |
| 210 | Users | 172.16.210.0/24 | 172.16.210.1 | SW-DC2 |
| 220 | IT | 172.16.220.0/24 | 172.16.220.1 | SW-DC2 |
| 230 | HR | 172.16.230.0/24 | 172.16.230.1 | SW-DC2 |

### Management Addresses

| Device | IP Address |
|---|---|
| SW-CORE | 10.255.0.99 |
| SW-DC1 | 10.255.10.99 |
| SW-DC2 | 10.255.20.99 |
| SW-A1 | 172.16.120.99 |
| SW-A2 | 172.16.220.99 |

The Catalyst 3850 Loopback interfaces are configured with `/32` subnet masks, used as OSPF Router IDs and advertised within the routing domain.

The access switches have a management address on the IT VLAN of their respective networks.

---

## 🔀 OSPF Dynamic Routing

### General Parameters

| Parameter | Configuration |
|---|---|
| Protocol | OSPFv2 |
| Architecture | Single Area |
| Area | 0 — Backbone |
| Cisco Process ID | 1 |
| Cisco Reference Bandwidth | 100 000 Mbps |
| Cisco Passive Interfaces | User SVIs and Loopback0 |
| Default Route | OSPF External Type 2 |
| Cisco OSPF Administrative Distance | 110 |

The user VLAN interfaces and Loopback interfaces on the Catalyst 3850 switches are configured as `passive-interface` to advertise their prefixes without establishing OSPF adjacencies on these interfaces.

### OSPF Adjacencies

| Link | OSPF Network Type | Area | State |
|---|---|---|---|
| SW-CORE ↔ SW-DC1 | Broadcast | 0 | FULL |
| SW-CORE ↔ SW-DC2 | Broadcast | 0 | FULL |
| SW-DC1 ↔ SW-DC2 | Point-to-Point | 0 | FULL |

### Cisco / Grandstream Interoperability

During the initial deployment, OSPF adjacencies between Cisco and Grandstream devices remained stuck in the EXSTART/EXCHANGE states when operating in Point-to-Point mode.

The investigation involved Wireshark captures, Database Description (DBD) packet analysis, a review of RFC 2328 and discussions with Grandstream technical support.

Switching to Broadcast mode established stable adjacencies in the FULL state. The Grandstream development team also confirmed that a compatibility adjustment would be included in a future firmware release.

**Full Investigation Report**

[OSPF Adjacency Stuck in EXSTART/EXCHANGE — Cisco Catalyst 3850 & Grandstream GWN7822P](../../../Troubleshooting/2026-11-18-ospf-exstart//README.md)

### Default Route and Internet Connectivity

SW-CORE provides connectivity to pfSense through LACP link aggregation and transit VLAN 50.

It advertises a default route `0.0.0.0/0` within the OSPF domain as an external type 2 route (`O*E2`).

pfSense remains outside the OSPF domain and uses static routes to reach the relevant Cisco laboratory networks through SW-CORE.

A floating static route is also configured on each Catalyst 3850 with an administrative distance of 120. It provides a fallback default route if the OSPF advertisement disappears, provided that the next hop remains reachable.

---

## 🔐 Security and Management

| Mechanism | Implementation |
|---|---|
| Network Segmentation | Separate VLANs for each user group |
| SSH | Encrypted remote administration |
| Management ACLs | Restricted administrative access |
| Loopback Management | Dedicated interfaces for distribution switch management |
| OSPF Passive Interfaces | No adjacencies on user networks |
| Port Security | Sticky MAC and Restrict violation mode |
| BPDU Guard | Access port protection |
| PortFast | Enabled on eligible interfaces |
| DTP Hardening | Dynamic negotiation disabled on the relevant ports |
| Native VLAN Hardening | Use of VLAN 999 |
| Blackhole VLAN | Unused ports assigned to VLAN 999 |
| Administrative Shutdown | Unused ports administratively disabled |
| NTP | Device time synchronization |
| Firewall | Traffic control through pfSense |

### Asymmetric Routing

The deployment of this architecture revealed an asymmetric routing issue causing intermittent SSH disconnections during the administration of Cisco devices.

Analysis of Wireshark captures, ICMP Redirect messages and pfSense TCP states revealed different forward and return paths.

Separating the management network from the transit network, combined with the use of Loopback interfaces, restored a symmetric routing path and stable SSH sessions.

**Full Investigation Report**

[Asymmetric Routing — SSH Disconnections, ICMP Redirects & pfSense Stateful Firewall](../../../Troubleshooting/2026-12-10-asymmetric-routing/README.md)

### DHCP Failure and Port Security Violations

During connectivity testing on SW-A1, a client workstation failed to obtain an IP address through DHCP after being moved between several access ports within VLAN 110.

The investigation involved Wireshark packet captures, MAC address table analysis, sticky MAC address verification and Port Security violation counters.

The root cause was a sticky MAC address that remained associated with a previous access port. Port Security, operating in `restrict` mode, discarded incoming frames from the same MAC address on the new interface while keeping the port operational.

Clearing the relevant MAC address and Port Security entries allowed the switch to relearn the client's MAC address on the new interface.

Successful DHCP DORA exchanges and stable violation counters confirmed the resolution.

**Full Investigation Report**

[DHCP Failure Caused by Port Security Violations — Cisco Catalyst 2960-X](../../../Troubleshooting/2026-12-17-dhcp-port-security/README.md)

---

## 🧪 Validation and Failover Testing

### OSPF Path Optimization

During the initial deployment, the path selected by OSPF to reach the SW-DC2 Loopback from SW-DC1 went through the Grandstream.

To prioritize the direct link between the two distribution switches, the OSPF cost was manually adjusted to **90** on the Gi1/0/24 interfaces of both Catalyst 3850 switches.

A failure test was then performed by administratively shutting down this interface on SW-DC1 to verify OSPF's ability to select an alternative path.

**Source — SW-DC1**  
**Destination — 10.255.20.99/32 (SW-DC2 Loopback0)**

### 1. Normal Operation

When the direct link is operational, SW-DC1 uses the 10.255.30.0/30 network to reach the SW-DC2 Loopback.

The total cost of 91 consists of the cost of 90 configured on the direct link plus the cost of 1 for the remote Loopback.

**Routing Table — Direct Path**

![OSPF Direct Route](Pictures/ROUTING_TABLE_OSPF_P2P_COST_90.png)

**Traceroute — Direct Path**

![OSPF Direct Traceroute](Pictures/COST_OSPF_P2P_90.png)

### 2. Direct Link Failure

After the Gi1/0/24 interface is shut down, OSPF recalculates the path to the remote Loopback and installs an alternative route through SW-CORE.

**Routing Table — Alternative Path**

![OSPF Alternate Route](Pictures/ROUTING_TABLE_OSPF_DEFAULT_COST.png)

**Traceroute — Alternative Path**

![OSPF Alternate Traceroute](Pictures/INT_G24_DOWN_OSPF_REDIRECTION.png)

### 3. Results Comparison

| Parameter | Direct Link Up | Direct Link Down |
|---|---|---|
| Path | SW-DC1 → SW-DC2 | SW-DC1 → SW-CORE → SW-DC2 |
| Exit Interface | Gi1/0/24 | Gi1/0/1 |
| Next Hop | 10.255.30.2 | 10.255.10.1 |
| Route Type | OSPF Intra-Area | OSPF Intra-Area |
| Administrative Distance | 110 | 110 |
| OSPF Metric | 91 | 102 |
| Hop Count | 1 | 2 |

The results confirm that OSPF selects the direct path under normal operating conditions and switches to an alternative path through SW-CORE when the inter-DC link fails.

In both scenarios, the destination remains reachable through a specific OSPF route to the remote Loopback.

The floating static route does not participate in this failover.

---

## Architecture Limitations

The triangular topology provides Layer 3 path redundancy between the devices participating in OSPF.

The main identified points of failure are listed below.

- A single physical link between each access switch and its distribution switch.
- A single gateway for each user VLAN.
- Dependency on SW-CORE for connectivity to pfSense.
- Dependency on pfSense for Internet access.

This architecture provides an environment for experimenting with dynamic path selection and OSPF convergence in a physical multi-vendor network.