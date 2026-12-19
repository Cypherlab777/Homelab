# Cisco Catalyst 3850 — SW-DC2

## Overview

**SW-DC2** is a Cisco Catalyst 3850 operating at the **Core / Distribution layer** of my homelab as part of a collapsed-core architecture.

Together with SW-DC1, it provides inter-VLAN routing, HSRP gateway redundancy, Rapid-PVST+ and redundant connectivity to the access layer.

SW-DC2 acts as the preferred HSRP Active router and STP Root Bridge for VLANs 220 and 230, while providing redundancy for VLANs 200 and 210.

Both Catalyst 2960-X access switches are connected to both distribution switches through redundant 802.1Q trunks.

**Status — Implemented, validated and backed up.**

---

## VLAN Architecture & IP Addressing

### Infrastructure VLANs

| VLAN | Purpose | SW-DC1 | SW-DC2 | pfSense | HSRP Virtual IP |
|---|---|---|---|---|---|
| 50 | Transit | 192.168.50.10 | 192.168.50.11 | 192.168.50.1 | 192.168.50.254 |
| 99 | Management | 192.168.99.10 | 192.168.99.11 | 192.168.99.1 | — |
| 999 | Blackhole / Native VLAN | — | — | — | — |

### Laboratory VLANs

| VLAN | Network | SW-DC1 SVI | SW-DC2 SVI | HSRP Gateway |
|---|---|---|---|---|
| 200 | 192.168.200.0/24 | 192.168.200.2 | 192.168.200.3 | 192.168.200.1 |
| 210 | 192.168.210.0/24 | 192.168.210.2 | 192.168.210.3 | 192.168.210.1 |
| 220 | 192.168.220.0/24 | 192.168.220.2 | 192.168.220.3 | 192.168.220.1 |
| 230 | 192.168.230.0/24 | 192.168.230.2 | 192.168.230.3 | 192.168.230.1 |

All routed VLANs use a `/24` subnet mask.

- **VLAN 50** provides transit connectivity between the Cisco distribution layer and pfSense.
- **VLAN 99** provides dedicated management connectivity.
- **VLANs 200, 210, 220 and 230** provide isolated Layer 2 networks with redundant Layer 3 gateways.
- **VLAN 999** serves as the native VLAN on trunk interfaces and the blackhole VLAN for unused access ports.

**CLI Screenshot — VLAN Configuration**

![VLAN configuration](Pictures/SW-DC2/show_vlan_brief.png)

**CLI Screenshot — Layer 3 Interfaces**

![Layer 3 interfaces](Pictures/SW-DC2/show_ip-int_brief.png)

---

## Layer 3 Routing

IP routing is enabled on both Catalyst 3850 switches, allowing inter-VLAN communication through Switched Virtual Interfaces (SVIs).

### Upstream Routing

SW-DC2 uses a static default route toward pfSense through VLAN 50.

```cisco
ip route 0.0.0.0 0.0.0.0 192.168.50.1
```

Traffic destined for external networks is forwarded to pfSense, which handles firewall filtering, NAT and Internet connectivity.

### Return Routing

Static routes are configured on pfSense toward the Cisco laboratory networks using the HSRP virtual IP address of VLAN 50 as the next hop.

| Device | Destination Network | Next Hop |
|---|---|---|
| pfSense | 192.168.200.0/24 | 192.168.50.254 |
| pfSense | 192.168.210.0/24 | 192.168.50.254 |
| pfSense | 192.168.220.0/24 | 192.168.50.254 |
| pfSense | 192.168.230.0/24 | 192.168.50.254 |

Using the HSRP virtual IP as the next hop allows pfSense to maintain its static routing configuration during an HSRP failover.

**CLI Screenshot — Routing Table**

![Routing table](Pictures/SW-DC2/show_ip_route.png)

**Screenshot — pfSense Static Routes**

![pfSense static routes](Pictures/SW-DC2/Pfsense_static_route.png)

---

## HSRP Redundancy

HSRP version 2 provides default gateway redundancy between SW-DC1 and SW-DC2.

The preferred Active role is distributed across both Catalyst 3850 switches to share the forwarding workload while maintaining gateway redundancy.

### HSRP Configuration

| VLAN | Virtual IP | Local Priority | Preferred Role | Preemption |
|---|---|---|---|---|
| 50 | 192.168.50.254 | 100 | Standby | Disabled |
| 200 | 192.168.200.1 | 100 | Standby | Disabled |
| 210 | 192.168.210.1 | 100 | Standby | Disabled |
| 220 | 192.168.220.1 | 105 | Active | Enabled |
| 230 | 192.168.230.1 | 105 | Active | Enabled |

Preemption allows SW-DC2 to recover its preferred Active role for VLANs 220 and 230 after its HSRP priority is restored.

### HSRP Interface Tracking

HSRP interface tracking is implemented to monitor upstream connectivity and adjust the HSRP priority when a tracked interface fails.

This mechanism allows the peer distribution switch to take over the Active role when the resulting priority and preemption conditions are met, even if the local SVI remains operational.

Gateway failover and interface tracking were tested and validated during the baseline deployment.

**CLI Screenshot — HSRP Status**

![HSRP status](Pictures/SW-DC2/show_standby_brief.png)

---

## Spanning Tree

**Rapid-PVST+** provides Layer 2 loop prevention and rapid convergence across the redundant switching infrastructure.

STP Root Bridge placement is aligned with the preferred HSRP Active router for each laboratory VLAN to optimize Layer 2 forwarding paths toward the default gateway.

### Root Bridge Configuration

| VLAN | Local STP Priority | Preferred STP Role | Preferred HSRP Role |
|---|---|---|---|
| 200 | 28672 | Root Secondary | Standby |
| 210 | 28672 | Root Secondary | Standby |
| 220 | 24576 | Root Primary | Active |
| 230 | 24576 | Root Primary | Active |

```cisco
spanning-tree mode rapid-pvst
spanning-tree vlan 200,210 priority 28672
spanning-tree vlan 220,230 priority 24576
```

This alignment minimizes unnecessary traffic across the inter-distribution trunk under normal operating conditions.

**CLI Screenshot — STP Root Verification**

![Spanning Tree root verification](Pictures/SW-DC2/spanning_tree_root.png)

---

## Trunk Configuration

SW-DC2 uses manually configured 802.1Q trunks to connect the upstream network, the peer distribution switch and both access switches.

| Connection | Local Interface | Allowed VLANs |
|---|---|---|
| Grandstream GWN7822P | Gi1/0/2 | 50, 99 |
| SW-DC1 | Gi1/0/24 | 200, 210, 220, 230 |
| SW-A1 | — | 99, 200, 210, 220, 230 |
| SW-A2 | — | 99, 200, 210, 220, 230 |

Trunk configuration follows these principles:

- Static trunk configuration using `switchport mode trunk`.
- DTP negotiation disabled using `switchport nonegotiate`.
- Explicit allowed VLAN lists.
- Dedicated native VLAN 999.
- Redundant Layer 2 connectivity toward both access switches.

**CLI Screenshot — Trunk Verification**

![Trunk configuration](Pictures/SW-DC2/show_int_trunk.png)

---

## Management & NTP

Management connectivity is provided through a dedicated SVI on VLAN 99.

| Parameter | Configuration |
|---|---|
| Management Interface | VLAN 99 |
| Management IP | 192.168.99.11/24 |
| Management Protocol | SSH |
| Authentication | Local |
| NTP Server | 192.168.99.1 |
| Upstream Gateway | 192.168.50.1 |

SW-DC2 synchronizes its system clock with pfSense to maintain consistent timestamps across network devices and facilitate troubleshooting.

**CLI Screenshot — NTP Synchronization**

![NTP synchronization](Pictures/SW-DC2/show_NTP_asso.png)

---

## Security & Hardening

| Security Mechanism | Implementation |
|---|---|
| Management Segmentation | Dedicated management VLAN 99 |
| SSH | Encrypted remote CLI administration |
| Local Authentication | Authentication through local user accounts |
| DTP Hardening | Dynamic trunk negotiation disabled |
| Trunk VLAN Restrictions | Explicit allowed VLAN lists |
| Native VLAN Hardening | Dedicated native VLAN 999 |
| Blackhole VLAN | Unused access ports assigned to VLAN 999 |
| Administrative Shutdown | Unused interfaces administratively disabled |

---

## Configuration Files

A sanitized version of the switch configuration is available below.

Sensitive information, including authentication credentials and password hashes, has been removed. The published configuration is intended for technical documentation and is not a complete restorable device backup.

[View SW-DC2 show running-config](Configs/show_running-config_SW-DC2.txt)