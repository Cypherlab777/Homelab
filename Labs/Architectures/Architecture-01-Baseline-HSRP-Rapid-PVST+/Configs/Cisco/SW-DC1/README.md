# Cisco Catalyst 3850 — SW-DC1

## Overview

**SW-DC1** is one of two Cisco Catalyst 3850 switches operating at the **Core / Distribution layer** of my homelab's baseline architecture.

The infrastructure follows a simplified **Collapsed Core architecture**, providing Layer 3 switching, inter-VLAN routing, HSRPv2 gateway redundancy, Rapid-PVST+ and dedicated management connectivity.

SW-DC1 operates alongside SW-DC2 and serves as the preferred HSRP Active router and Spanning Tree Root Bridge for VLANs 200 and 210.

Both Catalyst 2960-X access switches are connected to both distribution switches through redundant 802.1Q uplinks.

**Status — Implemented, validated and backed up.**

---

## VLAN Architecture & IP Addressing

### Infrastructure VLANs

| VLAN | Purpose | SW-DC1 | SW-DC2 | pfSense | HSRP VIP |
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

- **VLAN 50** provides upstream transit connectivity toward pfSense.
- **VLAN 99** provides dedicated management connectivity.
- **VLANs 200–230** provide independent laboratory networks with redundant default gateways.
- **VLAN 999** is dedicated to unused access ports and native VLAN configuration.

**CLI Screenshot — VLAN Configuration**

![VLAN configuration](Pictures/SW-DC1/show_vlan_brief.png)

**CLI Screenshot — Layer 3 Interfaces**

![Layer 3 interfaces](Pictures/SW-DC1/show_ip-int_brief.png)

---

## Layer 3 Routing

IP routing is enabled on SW-DC1 to provide inter-VLAN routing through Switch Virtual Interfaces (SVIs).

Each laboratory VLAN uses an HSRP virtual IP address as its default gateway.

### Upstream Routing

SW-DC1 uses a static default route toward pfSense through VLAN 50.

```cisco
ip route 0.0.0.0 0.0.0.0 192.168.50.1
```

### Return Routing

For return traffic, pfSense uses the HSRP virtual IP address `192.168.50.254` as the next hop toward the Cisco laboratory networks.

| Source | Destination | Next Hop |
|---|---|---|
| SW-DC1 | 0.0.0.0/0 | 192.168.50.1 |
| pfSense | 192.168.200.0/24 | 192.168.50.254 |
| pfSense | 192.168.210.0/24 | 192.168.50.254 |
| pfSense | 192.168.220.0/24 | 192.168.50.254 |
| pfSense | 192.168.230.0/24 | 192.168.50.254 |

This design provides a redundant next hop for pfSense, allowing return traffic to follow the active HSRP router on the transit network.

**CLI Screenshot — Routing Table**

![Routing table](Pictures/SW-DC1/show_ip_route.png)

**Screenshot — pfSense Static Routes**

![pfSense static routes](Pictures/SW-DC1/Pfsense_static_route.png)

---

## HSRP Redundancy

HSRP version 2 is configured on both Catalyst 3850 switches to provide redundant default gateways and upstream transit redundancy.

### HSRP Configuration

| VLAN | Virtual IP | Local Priority | Preferred Role | Preemption |
|---|---|---|---|---|
| 50 | 192.168.50.254 | 105 | Active | Enabled |
| 200 | 192.168.200.1 | 105 | Active | Enabled |
| 210 | 192.168.210.1 | 105 | Active | Enabled |
| 220 | 192.168.220.1 | 100 | Standby | Disabled |
| 230 | 192.168.230.1 | 100 | Standby | Disabled |

SW-DC1 is configured as the preferred Active router for VLANs 50, 200 and 210.

SW-DC2 is configured as the preferred Active router for VLANs 220 and 230, distributing gateway responsibilities across both distribution switches.

### HSRP Interface Tracking

Interface tracking is implemented to adjust HSRP priorities when a monitored interface becomes unavailable.

This mechanism allows the Standby router to take over the Active role when an upstream interface failure reduces the current Active router's priority below that of its peer and the preemption conditions are met.

Gateway failover and interface tracking were tested and validated during the baseline deployment.

**CLI Screenshot — HSRP Status**

![HSRP status](Pictures/SW-DC1/show_standby_brief.png)

---

## Spanning Tree

SW-DC1 operates in **Rapid-PVST+** mode to provide Layer 2 loop prevention and rapid convergence across the redundant switching infrastructure.

### Root Bridge Configuration

| VLAN | Local STP Priority | Preferred STP Role | Preferred HSRP Role |
|---|---|---|---|
| 200 | 24576 | Root Primary | Active |
| 210 | 24576 | Root Primary | Active |
| 220 | 28672 | Root Secondary | Standby |
| 230 | 28672 | Root Secondary | Standby |

```cisco
spanning-tree mode rapid-pvst
spanning-tree vlan 200,210 priority 24576
spanning-tree vlan 220,230 priority 28672
```

Spanning Tree root placement is aligned with HSRP Active router distribution to optimize Layer 2 forwarding paths toward the preferred default gateways and reduce unnecessary traffic across the inter-switch trunk.

**CLI Screenshot — Spanning Tree Root Verification**

![Spanning Tree configuration](Pictures/SW-DC1/spanning_tree_root.png)

---

## Trunk Configuration

SW-DC1 uses manually configured IEEE 802.1Q trunks to provide connectivity between the upstream infrastructure, the distribution switches and the access layer.

| Connection | Local Interface | Allowed VLANs |
|---|---|---|
| Grandstream GWN7822P | Gi1/0/1 | 50, 99 |
| SW-DC2 | Gi1/0/24 | 200, 210, 220, 230 |
| SW-A1 | — | 99, 200, 210, 220, 230 |
| SW-A2 | — | 99, 200, 210, 220, 230 |

The access switches are dual-homed to SW-DC1 and SW-DC2, providing redundant Layer 2 paths.

Trunk configurations include the following security measures:

- Static trunk configuration using `switchport mode trunk`.
- DTP negotiation disabled using `switchport nonegotiate`.
- Explicitly restricted allowed VLAN lists.
- Dedicated native VLAN 999.

**CLI Screenshot — Trunk Verification**

![Trunk configuration](Pictures/SW-DC1/show_int_trunk.png)

---

## Management & NTP

SW-DC1 is managed through a dedicated management SVI on VLAN 99.

| Service | Configuration |
|---|---|
| Management Interface | VLAN 99 |
| Management IP | `192.168.99.10/24` |
| Management Access | SSH |
| Authentication | Local |
| NTP Server | `192.168.99.1` |
| Upstream Gateway | `192.168.50.1` |

The pfSense firewall provides NTP services to maintain consistent timestamps across the infrastructure and facilitate event correlation during troubleshooting.

**CLI Screenshot — NTP Synchronization**

![NTP synchronization](Pictures/SW-DC1/show_NTP_asso.png)

---

## Security & Hardening

The following security controls are implemented as part of the baseline configuration.

| Security Mechanism | Implementation |
|---|---|
| Management VLAN | Dedicated VLAN 99 for administrative access |
| SSH Management | Remote CLI access through SSH |
| Local Authentication | Authentication using locally configured accounts |
| Blackhole VLAN | Unused access ports assigned to VLAN 999 |
| Administrative Shutdown | Unused access ports administratively disabled |
| DTP Hardening | Dynamic trunk negotiation disabled on manually configured trunks |
| Native VLAN Hardening | Dedicated native VLAN 999 |
| VLAN Pruning | Explicit restriction of allowed VLANs on trunk interfaces |

---

## Configuration Files

A sanitized version of the switch configuration is included in this repository.

Authentication credentials, password hashes and unnecessary system-generated sections have been intentionally removed before publication.

The published configuration is intended for technical documentation. Complete configuration backups are stored separately for recovery and laboratory restoration.

**Sanitized running configuration:** [View SW-DC1 show running-config](Configs/show_running-config_SW-DC1.txt)

---