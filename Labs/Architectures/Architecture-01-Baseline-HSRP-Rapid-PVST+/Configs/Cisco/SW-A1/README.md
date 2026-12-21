# Cisco Catalyst 2960-X — SW-A1

## Overview

**SW-A1** is a Cisco Catalyst 2960-X operating at the **Access Layer** of my homelab as part of a collapsed-core architecture.

It provides Layer 2 switching, VLAN segmentation, redundant uplink connectivity, dedicated management access and access-layer security.

SW-A1 is connected to both Catalyst 3850 distribution switches through redundant 802.1Q trunks. Inter-VLAN routing and HSRP gateway redundancy are handled by SW-DC1 and SW-DC2.

**Status — Implemented, validated and backed up.**

---

## VLAN Architecture & IP Addressing

### Infrastructure VLANs

| VLAN | Purpose | Configuration |
|---|---|---|
| 99 | Infrastructure Management | 192.168.99.20/24 |
| 999 | Blackhole / Native VLAN | No Layer 3 interface |

### Laboratory VLANs

| VLAN | Network | HSRP Gateway | Preferred Active Router |
|---|---|---|---|
| 200 | 192.168.200.0/24 | 192.168.200.1 | SW-DC1 |
| 210 | 192.168.210.0/24 | 192.168.210.1 | SW-DC1 |
| 220 | 192.168.220.0/24 | 192.168.220.1 | SW-DC2 |
| 230 | 192.168.230.0/24 | 192.168.230.1 | SW-DC2 |

- **VLAN 99** provides dedicated management connectivity through an SVI.
- **VLANs 200, 210, 220 and 230** provide Layer 2 connectivity for laboratory devices.
- **VLAN 999** serves as the native VLAN on trunk interfaces and the blackhole VLAN for unused access ports.

**CLI Screenshot — VLAN Configuration**

![VLAN configuration](Pictures/SW-A1/show_vlan_brief.png)

---

## Layer 2 Switching

SW-A1 provides Ethernet switching within each VLAN and forwards frames based on learned MAC addresses.

Traffic between devices within the same VLAN is switched locally whenever possible.

Traffic destined for another subnet is forwarded toward the appropriate HSRP virtual gateway through the 802.1Q uplinks, where the Catalyst 3850 switches perform Layer 3 routing.

The management SVI allows remote administration of SW-A1 independently of the laboratory VLANs.

---

## Spanning Tree

SW-A1 participates in the Layer 2 topology using **Rapid-PVST+** to prevent switching loops and provide rapid convergence in the event of a link failure.

### Root Bridge Distribution

The STP Root Bridges are located at the distribution layer and aligned with the preferred HSRP Active routers.

| VLAN | Preferred Root Bridge | Secondary Root Bridge | HSRP Active Router |
|---|---|---|---|
| 200 | SW-DC1 | SW-DC2 | SW-DC1 |
| 210 | SW-DC1 | SW-DC2 | SW-DC1 |
| 220 | SW-DC2 | SW-DC1 | SW-DC2 |
| 230 | SW-DC2 | SW-DC1 | SW-DC2 |

This design optimizes Layer 2 forwarding paths toward the preferred default gateway for each VLAN and allows both uplinks to carry traffic across different VLANs.

### PortFast & BPDU Guard

PortFast and BPDU Guard are enabled globally for eligible access interfaces.

```cisco
spanning-tree mode rapid-pvst
spanning-tree portfast default
spanning-tree portfast bpduguard default
```

- **PortFast** allows edge ports to transition directly to the forwarding state.
- **BPDU Guard** places PortFast-enabled interfaces into an err-disabled state when unexpected BPDUs are received.

Both features are explicitly disabled on the uplink trunks toward SW-DC1 and SW-DC2.

**CLI Screenshot — STP Root Verification**

![Spanning Tree root verification](Pictures/SW-A1/spanning_tree_root.png)

---

## Trunk Configuration

SW-A1 uses two manually configured 802.1Q trunks to provide redundant Layer 2 connectivity toward the distribution layer.

| Interface | Connection | Allowed VLANs | Native VLAN | Status |
|---|---|---|---|---|
| Gi1/0/21 | SW-DC1 | 99, 200, 210, 220, 230 | 999 | Connected |
| Gi1/0/22 | SW-DC2 | 99, 200, 210, 220, 230 | 999 | Connected |

Both uplinks share the following trunk configuration.

```cisco
switchport trunk native vlan 999
switchport trunk allowed vlan 99,200,210,220,230
switchport mode trunk
switchport nonegotiate
```

Trunk configuration follows these principles:

- Static 802.1Q trunk configuration.
- Dynamic Trunking Protocol (DTP) negotiation disabled.
- Explicit allowed VLAN lists.
- Dedicated native VLAN 999.
- PortFast and BPDU Guard disabled on switch-to-switch links.

Both physical uplinks are operational. Rapid-PVST+ determines the forwarding path independently for each VLAN.

**CLI Screenshot — Trunk Verification**

![Trunk configuration](Pictures/SW-A1/show_int_trunk.png)

---

## Management & NTP

Management connectivity is provided through a dedicated SVI on VLAN 99.

| Parameter | Configuration |
|---|---|
| Management Interface | VLAN 99 |
| Management IP | 192.168.99.20/24 |
| Default Gateway | 192.168.99.1 |
| Management Protocol | SSH |
| Authentication | Local |
| NTP Server | 192.168.99.1 |
| Time Zone | CET (UTC+1, fixed offset) |

Remote CLI administration is restricted to SSH using local authentication.

SW-A1 uses pfSense as its configured NTP server to maintain consistent timestamps across network devices and facilitate troubleshooting.

**CLI Screenshot — NTP Synchronization**

![NTP synchronization](Pictures/SW-A1/show_NTP_asso.png)

---

## Security & Hardening

| Security Mechanism | Implementation |
|---|---|
| Management Segmentation | Dedicated management VLAN 99 |
| SSH | Encrypted remote CLI administration |
| Local Authentication | Authentication through local user accounts |
| Port Security | Sticky MAC learning with restrict violation mode |
| PortFast | Enabled by default on eligible access ports |
| BPDU Guard | Enabled globally on PortFast-enabled interfaces |
| DTP Hardening | Dynamic trunk negotiation disabled |
| Trunk VLAN Restrictions | Explicit allowed VLAN lists |
| Native VLAN Hardening | Dedicated native VLAN 999 |
| Blackhole VLAN | Unused access ports assigned to VLAN 999 |
| Administrative Shutdown | Unused interfaces administratively disabled |
| VLAN 1 Hardening | Default VLAN 1 SVI administratively disabled |

### Port Security

Port Security is configured on access interfaces to restrict the number of authorized MAC addresses and limit unauthorized device connections.

| Parameter | Configuration |
|---|---|
| MAC Address Learning | Sticky |
| Maximum Secure MAC Addresses | 1 (default) |
| Violation Mode | Restrict |

```cisco
switchport mode access
switchport nonegotiate
switchport port-security
switchport port-security mac-address sticky
switchport port-security violation restrict
```

With the `restrict` violation mode, frames from unauthorized source MAC addresses are dropped, the security violation counter is incremented and the interface remains operational.

Unused access interfaces are assigned to VLAN 999 and administratively disabled until required.

**CLI Screenshot — Port Security Verification**

![Port Security verification](Pictures/SW-A1/show_port_security.png)

---

## Configuration Files

A sanitized version of the switch configuration is available below.

Sensitive information, including authentication credentials and password hashes, has been removed. The published configuration is intended for technical documentation and is not a complete restorable device backup.

[View SW-A1 show running-config](Configs/show_running-config_SW-A1.txt)