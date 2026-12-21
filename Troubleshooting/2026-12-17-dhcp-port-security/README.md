# 🔧 Troubleshooting — DHCP Failure Caused by Port Security Violations

**Date:** December 17, 2026  
**Environment:** Personal Homelab  
**Category:** Networking / DHCP / Port Security / Troubleshooting  
**Status:** Resolved — DHCP lease acquisition validated on Gi1/0/13 of SW-A1  
**Root cause:** Confirmed — The adapter's MAC address was still secured on Gi1/0/1 in VLAN 110  
**Last update:** December 19, 2026

## TL;DR

- **Symptom** — DHCP lease allocation worked on Gi1/0/1 but failed on Gi1/0/2 and Gi1/0/13.
- **Evidence** — Gi1/0/13 recorded 107 violations despite having no secure MAC addresses registered on the interface.
- **Root cause** — The USB-to-Ethernet adapter's MAC address was still associated with Gi1/0/1 when I moved it to another interface.
- **Corrective action** — Cleared the MAC address table and Port Security entries on SW-A1.
- **Status** — Gi1/0/13 successfully learned the MAC address and the client obtained the IPv4 address `172.16.110.16`. The violation counter remained stable during subsequent tests.

## Quick Timeline

| Phase | Event |
|---|---|
| Detection | Repeated DHCP Discover messages observed after moving the adapter between several access ports. |
| Investigation | Analysis of Wireshark captures and Port Security violation counters. |
| Identification | Identification of the sticky MAC address binding still present on Gi1/0/1. |
| Resolution | Cleared the MAC address table and Port Security entries. |
| Validation | Successful DHCP lease allocation on Gi1/0/13 and stabilization of the violation counter. |

## 1. Network Environment

The incident occurred during connectivity tests on a Cisco Catalyst 2960-X access switch (SW-A1), following the implementation of Port Security within a multi-vendor OSPF architecture.

The client workstation was connected through a USB-to-Ethernet adapter and moved between several access ports assigned to VLAN 110 (USERS).

Port Security was configured with sticky MAC address learning, a maximum of one secure MAC address per interface and the `restrict` violation mode.

DHCP services for VLAN 110 were provided by SW-DC1, a Cisco Catalyst 3850 acting as the default gateway for the subnet.

### DHCP Failure and Port Security Violations

![DHCP Failure and Port Security Troubleshooting](Diagrams/DHCP-Port-Security-EN.png)

*Comparison of DHCP behavior before and after clearing the MAC address table and Port Security entries on SW-A1.*

| Component | Configuration / Role |
|---|---|
| SW-A1 | Cisco Catalyst 2960-X — Access switch |
| Gi1/0/1, Gi1/0/2, Gi1/0/13 | VLAN 110 — Sticky MAC address learning — Maximum of one secure MAC address per port — Violation mode `restrict` |
| SW-DC1 | Cisco Catalyst 3850 — DHCP server for VLAN 110 — `172.16.110.1` |
| Client | USB-to-Ethernet adapter — `00e0.4c3c.7730` — Wireshark capture on `Ethernet 4` |

**Expected behavior** — An authorized client connected to an access port assigned to VLAN 110 should be able to obtain a DHCP lease within the `172.16.110.0/24` subnet.


---

## 2. Symptoms

- On [Gi1/0/1](Screenshots/DHCP_G1_SUCCESS.png), the client successfully obtains the IPv4 address `172.16.110.16`.
- On [Gi1/0/2](Screenshots/DHCP_G2_FAIL.png) and Gi1/0/13, the same client fails to obtain a DHCP lease.
- Interface Gi1/0/13 remains operational and displays a `Secure-up` status despite the DHCP failure.

## 3. Investigation

### Step 1 — Comparison of Wireshark Captures

**Action** — I used the same USB-to-Ethernet adapter on all three interfaces and applied the `dhcp` display filter in Wireshark to compare the DHCP exchanges.

![DHCP failure on Gi1/0/13 before remediation](Screenshots/DHCP_G13_FAIL.png)

**Result** — Over a period of approximately 130 seconds, the client sends several DHCP Request messages, followed by repeated DHCP Discover messages.

No DHCP Offer or DHCP ACK messages are visible in the capture.

This initial observation confirms the failure of the DHCP exchange. However, the client-side capture alone does not determine where the packets are being dropped.

### Step 2 — Verification of Secure MAC Addresses

**Action** — A review of the [Port Security violation counters](Screenshots/SHOW_PORT_SECURITY_VIOLATION_COUNT.png) reveals 267 violations on Gi1/0/2, compared with none on Gi1/0/1.

Several other interfaces also show a significant number of violations.

I then checked the secure MAC address table to identify the interface on which the adapter's MAC address had been learned.

**Command used**

`show port-security address`

![Secure MAC address table on SW-A1](Screenshots/SHOW_PORT_SECURITY_ADDRESS.png)

**Result** — The MAC address `00e0.4c3c.7730` is still registered on Gi1/0/1 in VLAN 110 with the `SecureSticky` type.

The binding between this MAC address and its original interface therefore remains in place after physically moving the adapter.

### Step 3 — Correlation Between the Violations and the Adapter's MAC Address

**Action** — I examined the detailed Port Security status on Gi1/0/13 to identify the last source MAC address that triggered a violation and its associated VLAN.

**Command used**

`show port-security interface gigabitEthernet 1/0/13`

![Detailed Port Security status on Gi1/0/13](Screenshots/SHOW_PORT_SECURITY_G13.png)

**Result** — The `Last Source Address:Vlan` field displays `00e0.4c3c.7730:110`, which exactly matches the MAC address previously identified on Gi1/0/1.

Several parameters are particularly significant.

| Parameter | Value |
|---|---|
| Port Security | Enabled |
| Port Status | Secure-up |
| Violation Mode | Restrict |
| Maximum MAC Addresses | 1 |
| Total MAC Addresses | 0 |
| Sticky MAC Addresses | 0 |
| Last Source Address:Vlan | 00e0.4c3c.7730:110 |
| Security Violation Count | 107 |

**Gi1/0/13 has recorded 107 violations despite having no secure MAC addresses registered on the interface.**

The maximum number of MAC addresses allowed on Gi1/0/13 has therefore not been reached.

Correlating the two command outputs identifies the sticky MAC address binding still present on Gi1/0/1 as the cause of the violations.

## 4. Corrective Actions

- Cleared the MAC address table entries on SW-A1.
- Cleared the Port Security entries on SW-A1.
- Repeated the DHCP lease acquisition test on Gi1/0/13 using the same USB-to-Ethernet adapter.
- Verified MAC address learning and monitored changes in the violation counter using the `show port-security` command.

## 5. Root Cause Analysis

### Confirmed Root Cause

During the initial tests, the USB-to-Ethernet adapter's MAC address was dynamically learned through Port Security's sticky MAC address learning mechanism on Gi1/0/1.

When I moved the adapter to another secured interface within the same VLAN, its MAC address was still associated with its original interface.

SW-A1 then detected a MAC address that was already secured on another interface within the same VLAN and triggered Port Security violations.

### Observed Behavior

Since the interfaces were configured with the `restrict` violation mode, frames originating from the offending MAC address were dropped while the interfaces remained operational.

This behavior explains the various symptoms observed.

- DHCP Discover and DHCP Request messages were visible in Wireshark on the client side.
- No DHCP Offer or DHCP ACK messages were received by the client.
- The Port Security violation counter increased.
- The interface retained its `Secure-up` status.

The client therefore continued sending DHCP requests while the access switch dropped the corresponding frames.

### Correlation with Violations Observed on Other Interfaces

During connectivity testing, the same USB-to-Ethernet adapter was successively connected to several secured interfaces on the switch.

The DHCP failures encountered on several of these interfaces, the high violation counters and the persistent sticky MAC address binding on Gi1/0/1 show a strong correlation with the successive movements of the adapter.

The behavior observed on Gi1/0/13, where the MAC address responsible for the violations was conclusively identified, supports the hypothesis that a significant proportion of the violations recorded on the other tested interfaces resulted from the same mechanism.

However, the source of each individual violation was not verified across all interfaces.

## 6. Validation and Status

After clearing the relevant entries, I repeated the DHCP test on Gi1/0/13 using the same USB-to-Ethernet adapter.

![Successful DHCP lease allocation on Gi1/0/13 after remediation](Screenshots/DHCP_G13_SUCCESS_AFTER_CLEAR_PORT_SECURITY.png)

The Wireshark capture now shows a complete DHCP DORA exchange following a retransmission of the Discover message.

| Frame | DHCP Message | Source | Destination |
|---|---|---|---|
| 81 | Discover | 0.0.0.0 | 255.255.255.255 |
| 82 | Offer | 172.16.110.1 | 172.16.110.16 |
| 83 | Request | 0.0.0.0 | 255.255.255.255 |
| 84 | ACK | 172.16.110.1 | 172.16.110.16 |

All four messages share the same Transaction ID `0x4a26af41`.

The DHCP server hosted on SW-DC1 successfully assigned the IPv4 address `172.16.110.16` to the client.

| Check | Observed Result | Status |
|---|---|---|
| DHCP lease allocation on Gi1/0/13 | Complete DORA exchange and assignment of the address `172.16.110.16`. | Resolved |
| MAC address learning | One secure MAC address learned on Gi1/0/13. | Confirmed |
| Additional tests | The violation counter remains stable at 110. | Confirmed |

## 7. Summary Table

Changes in the Port Security counters on Gi1/0/13 throughout the investigation.

| Stage | Secure MAC Addresses | Violations | Observation |
|---|---:|---:|---|
| [Before DHCP testing](Screenshots/SHOW_PORT_SECURITY_G13_BEFORE_DHCP.png) | 0 | 0 | Initial interface state. |
| [After unsuccessful DHCP attempts](Screenshots/SHOW_PORT_SECURITY_G13_AFTER_DHCP.png) | 0 | 95 | Increase in the violation counter without learning the MAC address. |
| During the investigation | 0 | 107 | Identification of the MAC address already secured on Gi1/0/1. |
| [After remediation and successful DHCP allocation](Screenshots/SHOW_PORT_SECURITY_AFTER_DHCP_SUCCESS_COUNT.png) | 1 | 110 | Successful MAC address learning and DHCP lease allocation. |

The violation counter remained stable at 110 during subsequent tests.

The presence of historical violations in the counter is consistent with service restoration. The determining factor is the absence of new violations during subsequent attempts.

## 8. Lessons Learned

- An interface with its full MAC address learning capacity still available can trigger a violation if the source MAC address is already secured on another interface within the same VLAN.

- The `restrict` Port Security violation mode can cause a loss of connectivity while keeping the interface operational.

- A client-side Wireshark capture allows locally transmitted messages to be observed but does not guarantee that they are actually forwarded by the switch.

- Comparing counters before and after each test helps distinguish historical violations from ongoing violations.

- The Port Security counter records violations regardless of the protocol involved. The 110 violations observed therefore do not necessarily correspond to 110 unsuccessful DHCP attempts.

- When moving a device between multiple secured interfaces, it is important to check the existing MAC address bindings in the switch's Port Security table.

- A DHCP failure can originate from a Layer 2 security mechanism. Checking the access switch's security mechanisms is therefore an integral part of the troubleshooting process.

## References

- [SW-A1 — Access Switch Configuration and Port Security](../../Labs/Architectures/Architecture-02-Multi-Vendor-OSPF-Dynamic-Routing/Configs/Cisco/SW-A1/README.md)
- [SW-DC1 — VLAN Interfaces and DHCP Services](../../Labs/Architectures/Architecture-02-Multi-Vendor-OSPF-Dynamic-Routing/Configs/Cisco/SW-DC1/README.md)