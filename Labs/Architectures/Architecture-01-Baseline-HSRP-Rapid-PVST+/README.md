# 🏗️ Architecture 01 — Baseline HSRP / Rapid-PVST+

## Overview

This first iteration serves as the reference architecture for my Cisco lab.

It is based on a **Collapsed Core** architecture, consisting of two Cisco Catalyst 3850 switches providing core and distribution functions, along with two Cisco Catalyst 2960-X switches providing access-layer functions.

The objective is to design a redundant network infrastructure, ensure high availability of default gateways and validate Layer 2 and Layer 3 failover mechanisms on physical hardware.

**Status — Architecture implemented, validated and backed up.**

---

## ⭐ Key Features

- Network segmentation using VLANs and IEEE 802.1Q trunks.
- Inter-VLAN routing on the Catalyst 3850 switches.
- Default gateway redundancy with HSRPv2.
- HSRP Interface Tracking.
- Physical redundancy of access-layer uplinks.
- Loop prevention with Rapid-PVST+.
- Alignment of HSRP and Spanning Tree roles.
- Traffic distribution between distribution switches.
- Validation of automatic failover mechanisms.

---

## 🗺️ Network Topology

![Cisco Baseline Network Topology](../../../Diagrams/Baseline/cisco-baseline.png)

*Cisco collapsed-core architecture with HSRPv2 gateway redundancy,
Rapid-PVST+ root bridge alignment and redundant access-layer connectivity.*

### Network Devices and Technical Documentation

| Device | Model | Role | Documentation |
|---|---|---|---|
| SW-CORE | Grandstream GWN7822P | Central switching and upstream connectivity | [SW-CORE](Configs/Grandstream/README.md) |
| SW-DC1 | Catalyst 3850 | Core / Distribution — Layer 3 | [SW-DC1](Configs/Cisco/SW-DC1/README.md) |
| SW-DC2 | Catalyst 3850 | Core / Distribution — Layer 3 | [SW-DC2](Configs/Cisco/SW-DC2/README.md) |
| SW-A1 | Catalyst 2960-X | Access Layer — Layer 2 | [SW-A1](Configs/Cisco/SW-A1/README.md) |
| SW-A2 | Catalyst 2960-X | Access Layer — Layer 2 | [SW-A2](Configs/Cisco/SW-A2/README.md) |

Each device has its own documentation covering its addressing scheme, configuration parameters, interfaces, security mechanisms, CLI screenshots and sanitized configuration.

---

## 🌐 Network Segmentation

| VLAN | Purpose | Subnet | HSRP VIP |
|---|---|---|---|
| 50 | Transit | 192.168.50.0/24 | 192.168.50.254 |
| 99 | Management | 192.168.99.0/24 | — |
| 200 | Cisco Lab | 192.168.200.0/24 | 192.168.200.1 |
| 210 | Cisco Lab | 192.168.210.0/24 | 192.168.210.1 |
| 220 | Cisco Lab | 192.168.220.0/24 | 192.168.220.1 |
| 230 | Cisco Lab | 192.168.230.0/24 | 192.168.230.1 |
| 999 | Blackhole / Native VLAN | — | — |

- **VLAN 50** provides transit between the Cisco distribution layer and pfSense.
- **VLAN 99** is dedicated to network device management.
- **VLANs 200, 210, 220 and 230** form the Cisco lab networks, each with a redundant virtual gateway.
- **VLAN 999** is used as a dedicated native VLAN and for unused port isolation.

---

## 🔀 Routing and Connectivity

- **The Catalyst 3850 switches** provide inter-VLAN routing through their Switch Virtual Interfaces (SVIs).
- **The Catalyst 2960-X switches** provide Layer 2 switching and end-device connectivity.
- **The Grandstream GWN7822P** provides Layer 2 connectivity between the Cisco infrastructure and pfSense.
- **pfSense** handles traffic filtering, NAT and Internet connectivity.

Both distribution switches have a static default route toward pfSense (`192.168.50.1`).

For return traffic, pfSense uses the transit VLAN's HSRP virtual IP address (`192.168.50.254`) as the next hop toward the Cisco lab networks.

This configuration maintains a redundant next hop regardless of which distribution switch holds the active role on the transit VLAN.

---

## 🛡️ High Availability and Redundancy

### Physical Redundancy

Each access switch has two independent physical uplinks to the distribution layer.

| Access Switch | Uplink 1 | Uplink 2 |
|---|---|---|
| SW-A1 | SW-DC1 | SW-DC2 |
| SW-A2 | SW-DC2 | SW-DC1 |

This design maintains an alternative path in the event of an uplink failure toward the distribution layer.

### HSRP and Rapid-PVST+ Alignment

HSRP roles and Spanning Tree priorities are distributed between the two distribution switches to optimize switching paths toward the active gateways.

| VLAN | Preferred HSRP Active | HSRP Standby | STP Root Primary | STP Root Secondary |
|---|---|---|---|---|
| 200 | SW-DC1 | SW-DC2 | SW-DC1 | SW-DC2 |
| 210 | SW-DC1 | SW-DC2 | SW-DC1 | SW-DC2 |
| 220 | SW-DC2 | SW-DC1 | SW-DC2 | SW-DC1 |
| 230 | SW-DC2 | SW-DC1 | SW-DC2 | SW-DC1 |

This distribution allows both distribution switches to be utilized under normal operating conditions, distributes active roles and minimizes unnecessary traffic between distribution devices.

### HSRP Interface Tracking

Interface tracking dynamically adjusts HSRP priority based on the availability of monitored interfaces.

If a monitored upstream interface fails, the resulting decrease in HSRP priority can trigger active gateway failover to the second distribution switch when the election conditions are met.

---

## 🧪 Verification and Validation Testing

The various redundancy mechanisms were verified under normal operating conditions and during simulated failures.

| Feature | Result |
|---|---|
| Connectivity of all four physical uplinks | ✅ Validated |
| Inter-VLAN routing | ✅ Validated |
| Upstream network connectivity | ✅ Validated |
| Remote administration via SSH | ✅ Validated |
| HSRP gateway redundancy | ✅ Validated |
| HSRP Interface Tracking | ✅ Validated |
| Access-layer failover | ✅ Validated |
| Rapid-PVST+ convergence | ✅ Validated |
| HSRP and Rapid-PVST+ alignment | ✅ Validated |

Individual verification results and CLI screenshots are available in each device's documentation.

---

## 💡 Technical Lessons Learned

This first architecture allowed me to deepen my understanding of several concepts studied during my CCNA preparation and apply them to physical hardware.

- Interaction between Layer 2 and Layer 3 redundancy mechanisms.
- Importance of aligning active HSRP gateways with Spanning Tree Root Bridges.
- Influence of priorities on switching path selection.
- Importance of upstream interface tracking in a redundant architecture.
- Analysis and validation of device behavior during physical and logical failures.

The reference configurations were backed up via TFTP to allow this architecture to be restored and the equipment to be reused for other lab scenarios.

---