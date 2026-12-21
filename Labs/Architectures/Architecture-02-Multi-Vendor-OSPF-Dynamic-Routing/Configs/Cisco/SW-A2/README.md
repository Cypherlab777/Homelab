# Cisco Catalyst 2960-X — SW-A2

## Overview

**SW-A2** is one of two Cisco Catalyst 2960-X access switches in my multi-vendor OSPF lab.

It provides Layer 2 connectivity, VLAN segmentation and access-layer security for end devices connected to the SW-DC2 distribution switch.

Inter-VLAN routing, DHCP services and OSPF routing are handled by SW-DC2.

SW-A2 operates as an access switch and does not participate in the OSPF routing process.

---

## VLAN Architecture & IP Addressing

### VLAN Allocation

| VLAN | Name | Network | Default gateway |
|---|---|---|---|
| 210 | USERS2 | 172.16.210.0/24 | 172.16.210.1 |
| 220 | IT2 | 172.16.220.0/24 | 172.16.220.1 |
| 230 | HR2 | 172.16.230.0/24 | 172.16.230.1 |
| 999 | BLACKHOLE | — | — |

The default gateways are hosted on SW-DC2 through dedicated Switch Virtual Interfaces (SVIs).

### Access Port Allocation

| Interfaces | VLAN | Purpose |
|---|---|---|
| Gi1/0/1–10 | 210 | Users |
| Gi1/0/11–16 | 220 | IT |
| Gi1/0/17–19 | 230 | Human Resources |
| Gi1/0/23 | Trunk | Uplink to SW-DC2 |
| Gi1/0/21–28 | 999 | Unused ports — Administratively disabled |

![VLAN membership and access port allocation](Pictures/SHOW_VLAN_BRIEF.png)

VLAN 230 is configured and available across the trunk. Its assigned access interfaces are currently administratively disabled.

---

## Trunk Configuration

SW-A2 connects to SW-DC2 through a single IEEE 802.1Q trunk.

| Parameter | Configuration |
|---|---|
| Local interface | Gi1/0/23 |
| Remote device | SW-DC2 |
| Remote interface | Gi1/0/23 |
| Trunk mode | Static |
| Native VLAN | 999 |
| Allowed VLANs | 210, 220, 230 |
| DTP | Disabled |

![Trunk configuration and forwarding status](Pictures/SHOW_INTERFACE_TRUNK.png)

The trunk carries the three local VLANs toward their respective default gateways on SW-DC2.

VLAN 999 is configured as the native VLAN and excluded from the allowed VLAN list.

The `show interfaces trunk` output confirms that VLANs 210, 220 and 230 are allowed, active and in the spanning-tree forwarding state on Gi1/0/23.

The current architecture uses a single access-layer uplink. Connectivity to the distribution layer therefore depends on Gi1/0/23.

---

## Spanning Tree

SW-A2 uses Rapid-PVST+ to provide per-VLAN spanning-tree instances and Layer 2 loop prevention.

```cisco
spanning-tree mode rapid-pvst
spanning-tree portfast edge default
spanning-tree portfast edge bpduguard default
spanning-tree extend system-id
```

| Feature | Purpose |
|---|---|
| Rapid-PVST+ | Per-VLAN loop prevention and rapid convergence |
| PortFast Edge | Immediate transition to forwarding on access ports |
| BPDU Guard | Protection against unexpected BPDUs on PortFast-enabled interfaces |

PortFast Edge and BPDU Guard are enabled globally for access interfaces.

Receiving a BPDU on a BPDU Guard-protected interface places the interface into an err-disabled state.

---

## Management & Layer 3 Connectivity

SW-A2 is managed through a dedicated IP address within the IT2 VLAN.

| Parameter | Configuration |
|---|---|
| Management VLAN | 220 — IT2 |
| Management IP | 172.16.220.99/24 |
| Next hop | 172.16.220.1 |
| Management workstation | 192.168.99.50 |
| Remote CLI | SSHv2 |
| Authentication | Local |

```cisco
interface Vlan220
 ip address 172.16.220.99 255.255.255.0
!
ip routing
!
ip route 0.0.0.0 0.0.0.0 172.16.220.1
```

Although SW-A2 primarily performs Layer 2 switching, IP routing is enabled.

A static default route provides connectivity to remote management networks through SW-DC2.

With IP routing enabled, the switch uses its routing table to reach remote networks. The `ip default-gateway` command does not provide the required routing behavior in this configuration.

The management address is excluded from the DHCP pool configured on SW-DC2 to prevent address conflicts.

---

## Port Security

Port Security is configured on access interfaces to restrict the number of authorized source MAC addresses.

### Configuration

| Parameter | Value |
|---|---|
| Port Security | Enabled on Gi1/0/1–20 and Gi1/0/24–28 |
| Maximum secure MAC addresses | 1 per secured port |
| MAC address learning | Sticky |
| Violation mode | Restrict |
| DTP on access ports | Disabled |

### Example — Gi1/0/8

```cisco
interface GigabitEthernet1/0/8
 switchport access vlan 210
 switchport mode access
 switchport nonegotiate
 switchport port-security violation restrict
 switchport port-security mac-address sticky
 switchport port-security mac-address sticky xxxx.xxxx.xxxx
 switchport port-security
```

Sticky MAC address learning dynamically associates a secure MAC address with the interface and adds it to the running configuration.

The learned address can persist across reloads when the running configuration is saved to the startup configuration.

The `restrict` violation mode drops unauthorized frames while keeping the interface operational and incrementing the security violation counter.

### Port Security Verification

![Port Security status and historical violation counters](Pictures/SHOW_PORT_SECURITY.png)

The following interfaces had learned secure MAC addresses at the time of verification.

| Interface | VLAN | Secure MAC addresses | Security violations |
|---|---|---:|---:|
| Gi1/0/8 | 210 | 1 | 0 |
| Gi1/0/16 | 220 | 1 | 0 |

### Understanding the Violation Counters

Several interfaces display accumulated security violations following access-port connectivity tests.

| Interface | VLAN | Security violations |
|---|---|---:|
| Gi1/0/1 | 210 | 55 |
| Gi1/0/2 | 210 | 64 |
| Gi1/0/3 | 210 | 36 |
| Gi1/0/12 | 220 | 173 |

During laboratory testing, I connected the same USB-to-Ethernet adapter to multiple secured access ports.

A MAC address already secured on another interface within the same VLAN can trigger Port Security violations when detected on a different secured port.

Because the interfaces operate in `restrict` mode, unauthorized frames are dropped while the interfaces remain operational.

Repeated traffic from an unauthorized source can generate multiple violations during a single connectivity test.

> [!NOTE]
> Security violation counters represent accumulated events. A non-zero counter alone does not establish that a violation is currently occurring. Monitoring counter changes and inspecting secure MAC address associations help determine whether the issue is ongoing.

---

## DHCP & Port Security Troubleshooting

During the deployment of the access layer, I investigated DHCP connectivity failures associated with sticky MAC address learning and Port Security enforcement.

The detailed investigation was performed on SW-A1, which uses the same Port Security violation mode and MAC learning mechanism as SW-A2.

The investigation demonstrated how an existing secure MAC address association can prevent a client from obtaining a DHCP lease after moving between secured access ports within the same VLAN.

### Troubleshooting Methodology

- Verify VLAN membership and interface status.
- Inspect Port Security violation counters.
- Identify existing secure MAC address associations.
- Capture DHCP traffic using Wireshark.
- Remove obsolete secure MAC address associations.
- Validate DHCP lease allocation and monitor subsequent violations.

### Related Troubleshooting Report

[DHCP Failure Caused by Port Security Violations](../../../../../../Troubleshooting/2026-12-17-dhcp-port-security/README.md)

The report covers packet captures, MAC address analysis, root cause identification, remediation and validation on SW-A1.

---

## NTP Configuration

SW-A2 uses its management SVI as the source interface for NTP communication.

| NTP server | Device | Preference |
|---|---|---|
| 10.255.20.99 | SW-DC2 | Preferred |
| 10.255.10.99 | SW-DC1 | Standard |
| 192.168.99.1 | pfSense | Standard |

![NTP associations](Pictures/SHOW_NTP_ASSO.png)

The `show ntp associations` output confirms that SW-DC2 was selected as the system time source at the time of verification, as indicated by the `*` symbol.

SW-DC1 was also reachable as an alternative NTP source.

Multiple NTP sources are configured to provide alternative time references and support consistent event timestamps across the infrastructure.

The switch uses Central European Time (CET) with automatic daylight saving time adjustment (CEST).

---

## Security & Hardening

### SSH Access Control

Remote administrative access is restricted to the management workstation using an extended access control list applied to the VTY lines.

```cisco
access-list 101 permit tcp host 192.168.99.50 any eq 22
!
line vty 0 4
 access-class 101 in
 login local
 transport input ssh
!
line vty 5 15
 access-class 101 in
 login local
 transport input ssh
```

### SSH Configuration & Compatibility Testing

During the deployment of the access layer, I encountered SSH compatibility issues between a modern SSH client and the legacy Cisco IOS release running on SW-A1.

As part of the troubleshooting process, I performed additional SSH configuration tests on SW-A2 to investigate available cryptographic algorithms, SSH negotiation parameters and compatibility with modern SSH clients.

These tests also provided an opportunity to compare the SSH capabilities and configuration options available on both Catalyst 2960-X switches.

| Parameter | Value |
|---|---|
| Platform | Cisco Catalyst 2960-X |
| IOS release family | 15.2 |
| SSH configuration | SSHv2 |
| Management address | 172.16.220.99 |
| Authentication | Local |
| Minimum Diffie-Hellman key size | 2048 bits |
| Authentication timeout | 120 seconds |
| Authentication retries | 3 |

![SSH configuration and supported cryptographic algorithms](Pictures/SHOW_IP_SSH.png)

### SSH Algorithm Comparison

The following observations are based on the `show ip ssh` output collected from both access switches.

| Parameter | SW-A1 | SW-A2 |
|---|---|---|
| SSH version | 2.0 | 2.0 |
| HMAC-SHA2-256 | Not advertised | Available |
| HMAC-SHA2-512 | Not advertised | Available |
| HMAC-SHA1 | Available | Available |
| HMAC-SHA1-96 | Available | Available |
| AES-CTR | Available | Available |
| AES-CBC | Available | Not advertised |
| 3DES-CBC | Available | Not advertised |
| Minimum Diffie-Hellman key size | 1024 bits | 2048 bits |

The additional configuration tests performed on SW-A2 contributed to the differences observed between the two switches.

Differences in IOS capabilities may also influence the available configuration options and supported algorithms.

### Remaining SSH Compatibility Limitations

Despite the availability of SHA-2-based message authentication algorithms, SW-A2 still advertises the following SHA-1-based key exchange methods.

- `diffie-hellman-group-exchange-sha1`
- `diffie-hellman-group14-sha1`
- `diffie-hellman-group1-sha1`

These legacy key exchange methods can still cause compatibility issues with modern SSH clients and their default security policies.

> [!NOTE]
> SW-A2 was also used as a testing platform during the SSH compatibility investigation. The configuration differences between both access switches reflect the troubleshooting and experimentation performed throughout this lab.
>
> Enforcing SSHv2 alone does not guarantee compatibility with modern SSH clients. Both endpoints must support a common set of cryptographic algorithms.

### Planned Improvement

Evaluate Cisco IOS upgrades and standardize SSH configurations across both access switches to improve security, compatibility and configuration consistency.

### Implemented Security Controls

| Security mechanism | Implementation |
|---|---|
| SSHv2 | Encrypted remote administration |
| Extended ACL 101 | Management access restricted to 192.168.99.50 |
| Port Security | Maximum of one secure MAC address per secured port |
| Sticky MAC learning | Automatic secure MAC address association |
| Restrict mode | Unauthorized frame filtering and violation counting |
| BPDU Guard | Protection against unexpected BPDUs |
| PortFast Edge | Immediate forwarding on access ports |
| DTP | Disabled on access and trunk interfaces |
| Native VLAN | Dedicated VLAN 999 |
| Trunk VLAN restriction | Only VLANs 210, 220 and 230 permitted |
| Blackhole VLAN | Unused interfaces assigned to VLAN 999 and administratively disabled |
| HTTP management | Disabled |
| HTTPS management | Disabled |

---

## Configuration Files

The published configuration has been sanitized to remove authentication credentials and mask learned MAC addresses.

It is intended for technical documentation and cannot serve as a complete device backup.

[View the sanitized SW-A2 running configuration](Configs/show_running-config_SW-A2.txt)