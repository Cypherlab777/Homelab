# Cisco Catalyst 2960-X — SW-A1

## Overview

**SW-A1** is one of two Cisco Catalyst 2960-X access switches in my multi-vendor OSPF lab.

It provides Layer 2 connectivity, VLAN segmentation and access-layer security for end devices connected to the SW-DC1 distribution switch.

Inter-VLAN routing, DHCP services and OSPF routing are handled by SW-DC1.

SW-A1 operates as an access switch and does not participate in the OSPF routing process.

---

## VLAN Architecture & IP Addressing

### VLAN Allocation

| VLAN | Name | Network | Default gateway |
|---|---|---|---|
| 110 | USERS | 172.16.110.0/24 | 172.16.110.1 |
| 120 | IT | 172.16.120.0/24 | 172.16.120.1 |
| 130 | HR | 172.16.130.0/24 | 172.16.130.1 |
| 999 | BLACKHOLE | — | — |

The default gateways are hosted on SW-DC1 through dedicated Switch Virtual Interfaces (SVIs).

### Access Port Allocation

| Interfaces | VLAN | Purpose |
|---|---|---|
| Gi1/0/1–15 | 110 | Users |
| Gi1/0/16–20 | 120 | IT |
| Gi1/0/21–22 | 130 | Human Resources |
| Gi1/0/23 | Trunk | Uplink to SW-DC1 |
| Gi1/0/24–28 | 999 | Unused ports — Administratively disabled |

![VLAN membership and access port allocation](Pictures/SHOW_VLAN_BRIEF.png)

---

## Trunk Configuration

SW-A1 connects to SW-DC1 through a single IEEE 802.1Q trunk.

| Parameter | Configuration |
|---|---|
| Local interface | Gi1/0/23 |
| Remote device | SW-DC1 |
| Remote interface | Gi1/0/23 |
| Trunk mode | Static |
| Native VLAN | 999 |
| Allowed VLANs | 110, 120, 130 |

![Trunk Configurations](Pictures/SHOW_INTERFACE_TRUNK.png)


The trunk carries the three local VLANs toward their respective default gateways on SW-DC1.

VLAN 999 is configured as the native VLAN and excluded from the allowed VLAN list.

The current architecture uses a single access-layer uplink. Connectivity to the distribution layer therefore depends on Gi1/0/23.

---

## Spanning Tree

SW-A1 uses Rapid-PVST+ to provide per-VLAN spanning-tree instances and Layer 2 loop prevention.

```cisco
spanning-tree mode rapid-pvst
spanning-tree portfast default
spanning-tree portfast bpduguard default
spanning-tree extend system-id
```

| Feature | Purpose |
|---|---|
| Rapid-PVST+ | Per-VLAN loop prevention and rapid convergence |
| PortFast | Immediate transition to forwarding on access ports |
| BPDU Guard | Protection against unexpected BPDUs on PortFast-enabled interfaces |

PortFast and BPDU Guard are enabled globally for access interfaces.

Receiving a BPDU on a BPDU Guard-protected interface places the interface into an err-disabled state.

---

## Management & Layer 3 Connectivity

SW-A1 is managed through a dedicated IP address within the IT VLAN.

| Parameter | Configuration |
|---|---|
| Management VLAN | 120 — IT |
| Management IP | 172.16.120.99/24 |
| Next hop | 172.16.120.1 |
| Management workstation | 192.168.99.50 |
| Remote CLI | SSHv2 |
| Authentication | Local |

```cisco
interface Vlan120
 ip address 172.16.120.99 255.255.255.0
!
ip routing
!
ip route 0.0.0.0 0.0.0.0 172.16.120.1
```

Although SW-A1 primarily performs Layer 2 switching, IP routing is enabled.

A static default route provides connectivity to remote management networks through SW-DC1.

During testing, removing this route caused SSH connectivity from the remote management workstation to fail. With IP routing enabled, the `ip default-gateway` command does not provide the required routing behavior.

The management address is excluded from the DHCP pool configured on SW-DC1 to prevent address conflicts.

---

## Port Security

Port Security is configured on access interfaces to restrict the number of authorized source MAC addresses.

### Configuration

| Parameter | Value |
|---|---|
| Port Security | Enabled |
| Maximum secure MAC addresses | 1 per port |
| MAC address learning | Sticky |
| Violation mode | Restrict |
| DTP on access ports | Disabled |

### Example — Gi1/0/13

```cisco
interface GigabitEthernet1/0/13
 switchport access vlan 110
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

### Understanding the Violation Counters

The non-zero security violation counters shown above were observed during access-port and DHCP troubleshooting tests.

During these tests, I connected the same USB-to-Ethernet adapter to multiple secured access ports.

The adapter's MAC address had previously been learned as a sticky secure address on Gi1/0/1 in VLAN 110.

When the same MAC address appeared on another secured interface within the same VLAN, Port Security detected a violation.

Because the interfaces were configured in `restrict` mode, unauthorized frames were dropped while the interfaces remained operational.

Repeated traffic from the unauthorized source contributed to the increasing violation counters.

The counters represent accumulated security violations. A single device can generate multiple violations during one test.

---

## DHCP & Port Security Troubleshooting

During connectivity testing, a client connected to Gi1/0/13 failed to obtain an IPv4 address from the DHCP server hosted on SW-DC1.

Wireshark captures showed repeated DHCP messages without a successful lease allocation.

Further investigation revealed that the client's MAC address was still associated with another secured interface in VLAN 110.

### Investigation Results

| Test stage | Secure MAC addresses | Security violations |
|---|---:|---:|
| Before DHCP testing | 0 | 0 |
| After unsuccessful DHCP attempts | 0 | 95 |
| During investigation | 0 | 107 |
| After remediation and successful DHCP allocation | 1 | 110 |

After clearing the relevant MAC address and Port Security entries, I repeated the test on Gi1/0/13.

The switch successfully learned the client's MAC address on the new interface, and the client completed the DHCP DORA process.

### Validation

- Successful sticky MAC address learning on Gi1/0/13.
- Successful DHCP Discover, Offer, Request and ACK exchange.
- IPv4 address 172.16.110.16 assigned by SW-DC1.
- Security violation counter remained stable at 110 during subsequent testing.

The existing counter value reflects previous violations and does not, by itself, indicate an ongoing connectivity issue.

**Detailed troubleshooting report**

[DHCP Failure Caused by Port Security Violations](../../../../../../Troubleshooting/2026-12-17-dhcp-port-security/README.md)

The report covers packet captures, MAC address analysis, root cause identification, remediation and validation.

---

## NTP Configuration

SW-A1 uses its management SVI as the source interface for NTP communication.

| NTP server | Device | Preference |
|---|---|---|
| 10.255.10.99 | SW-DC1 | Preferred |
| 10.255.20.99 | SW-DC2 | Standard |
| 192.168.99.1 | pfSense | Standard |

![NTP associations](Pictures/SHOW_NTP_ASSO.png)

Multiple NTP sources are configured to provide alternative time references and support consistent event timestamps across the infrastructure.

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
### SSH Compatibility — Legacy Cisco IOS

During the deployment of SW-A1, I encountered SSH compatibility issues between a modern SSH client and the legacy Cisco IOS release running on the switch.

| Parameter | Value |
|---|---|
| Platform | Cisco Catalyst 2960-X |
| IOS version | 15.2(2)E7 |
| SSH configuration | SSHv2 |
| Management address | 172.16.120.99 |

![SSH configuration and supported cryptographic algorithms](Pictures/SHOW_IP_SSH.png)

Although the switch was reachable and TCP connectivity on port 22 was established, SSH negotiation failed before user authentication.

The following errors were observed during troubleshooting:

- `no matching key exchange method found`
- `no matching MAC found`

Further investigation using `show ip ssh` and the available SSH server configuration commands revealed limitations in the cryptographic algorithms supported by this IOS release.

The switch offered legacy SHA-1-based key exchange methods and the following message authentication algorithms:

- `hmac-sha1`
- `hmac-sha1-96`

These limitations can cause compatibility issues with modern SSH clients and their default security policies.

> [!NOTE]
> Enforcing SSHv2 alone does not guarantee compatibility with modern SSH clients. Both endpoints must also support a common set of cryptographic algorithms.

### Planned Improvement

Evaluate a Cisco IOS upgrade to improve SSH compatibility and security, subject to hardware compatibility, software availability and licensing requirements.

### Implemented Security Controls

| Security mechanism | Implementation |
|---|---|
| SSHv2 | Encrypted remote administration |
| Extended ACL 101 | Management access restricted to 192.168.99.50 |
| Port Security | Maximum of one secure MAC address per access port |
| Sticky MAC learning | Automatic secure MAC address association |
| Restrict mode | Unauthorized frame filtering and violation counting |
| BPDU Guard | Protection against unexpected BPDUs |
| PortFast | Immediate forwarding on access ports |
| DTP | Disabled on access interfaces |
| Native VLAN | Dedicated VLAN 999 |
| Unused interfaces | Assigned to VLAN 999 and administratively disabled |
| HTTP management | Disabled |

---

## Configuration Files

The published configuration has been sanitized to remove authentication credentials and mask learned MAC addresses.

It is intended for technical documentation and cannot serve as a complete device backup.

[View the sanitized SW-A1 running configuration](Configs/show_running-config_SW-A1.txt)