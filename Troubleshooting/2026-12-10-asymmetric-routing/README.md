# 🔧 Troubleshooting — Asymmetric Routing and SSH Instability

**Date:** December 10, 2026  
**Environment:** Personal Homelab  
**Category:** Networking / Routing / Stateful Firewall / Troubleshooting  
**Status:** Resolved — Architectural fix implemented and validated  
**Root cause:** Confirmed at the architectural level — Asymmetric routing resulting in incomplete TCP state tracking on pfSense  
**Last update:** December 10, 2026

## TL;DR

- **Symptom:** Intermittent SSH disconnections when managing Cisco switches through pfSense, despite working ICMP connectivity.
- **Evidence:** Incomplete TCP states, ICMP Redirect messages, and TCP PSH-ACK segments blocked by pfSense.
- **Root cause:** Forward traffic traverses pfSense, while return traffic is forwarded directly to the management workstation by the Grandstream switch.
- **Action:** Implementation of a dedicated Layer 3 transit network and migration of the Grandstream management address to a Loopback interface.
- **Status:** Resolved. All three SSH sessions remained stable throughout a one-hour monitoring period, with no further TCP drops or ICMP Redirect messages observed for the affected flows.

## 1. Network Environment

The incident occurred during the implementation of a new network architecture based on OSPF between a Grandstream GWN7822P switch and two Cisco Catalyst 3850 switches.

pfSense provides traffic filtering between the management workstation and the OSPF domain without directly participating in the dynamic routing protocol.

### Initial Architecture

![Initial Architecture](Diagrams/01-initial-architecture.svg)

| Device / Interface | IP Address | Role |
|---|---|---|
| Management Workstation | 192.168.99.50/24 | Administration workstation |
| pfSense — VLAN 99 | 192.168.99.1/24 | Firewall and default gateway |
| Grandstream — VLAN 99 | 192.168.99.2/24 | Management SVI |
| Grandstream — VLAN 250 | 10.255.10.1/30 | OSPF interconnection to DC1 |
| Grandstream — VLAN 251 | 10.255.20.1/30 | OSPF interconnection to DC2 |
| DC1 — Gi1/0/1 | 10.255.10.2/30 | Routed interface |
| DC2 — Gi1/0/2 | 10.255.20.2/30 | Routed interface |
| DC1 — Loopback0 | 10.255.10.99/32 | Management address |
| DC2 — Loopback0 | 10.255.20.99/32 | Management address |

Initially, the management workstation, pfSense, and the Grandstream switch all have an IP address within the same VLAN and subnet.

Static routes are configured on pfSense to reach the Cisco switches' Loopback interfaces through the Grandstream switch.

### Initial Static Routes on pfSense

| Destination | Next Hop |
|---|---|
| 10.255.10.99/32 | 192.168.99.2 |
| 10.255.20.99/32 | 192.168.99.2 |

**Expected behavior:** Establish stable SSH connections to the Cisco switches' Loopback interfaces while maintaining centralized traffic filtering, logging, and connection state tracking on pfSense.

## 2. Symptoms

The following behaviors were observed:

- Working ICMP connectivity to the Loopback interfaces.
- Operational OSPF routing.
- Successful SSH authentication.
- SSH disconnections after session establishment.
- Stable SSH connectivity to DC1 when pfSense is bypassed using a static route configured directly on the management workstation.

The SSH client displayed the following error message during a disconnection:

```text
client_loop: send disconnect: Connection reset
```

Since IP connectivity and initial SSH session establishment were functional, the investigation focused on packet forwarding paths and the firewall's connection state tracking mechanism.

## 3. Investigation

### Step 1 — Firewall Isolation

**Action:** Configure a temporary static route on the management workstation to reach DC1 directly through the Grandstream switch, bypassing pfSense.

**Command / Evidence:**

```powershell
route add 10.255.10.99 mask 255.255.255.255 192.168.99.2
```

Verify the forwarding path:

```powershell
tracert -d 10.255.10.99
```

Observed output:

```text
1    192.168.99.2
2    10.255.10.99
```

**Result:** The SSH connection to DC1 becomes stable when pfSense is bypassed, while connections to DC2, which still traverse the firewall, remain unstable.

This comparison directs the investigation toward the network forwarding path and the pfSense state tracking mechanism, rather than immediately questioning OSPF operation or the Cisco switches' SSH server functionality.

### Step 2 — ICMP Redirect Analysis

**Action:** Perform a packet capture using Wireshark to identify potential ICMP Redirect messages.

**Command / Evidence:**

Wireshark display filter:

```wireshark
icmp.type == 5
```

![ICMP Redirect Capture](Screenshots/ICMP_REDIRECTION.png)

Two ICMP Redirect messages are observed between pfSense and the management workstation.

A detailed analysis of one of the packets reveals the following information:

| Field | Value |
|---|---|
| Source IP | 192.168.99.1 |
| Destination IP | 192.168.99.50 |
| ICMP Type | 5 — Redirect |
| ICMP Code | 1 — Redirect for host |
| Gateway Address | 192.168.99.2 |
| Original Destination IP | 10.255.20.99 |
| Original TCP Destination Port | 22 — SSH |

![ICMP Redirect Gateway Address](Screenshots/ICMP_REDIRECTION_GATEWAY.png)

**Result:** pfSense advises the management workstation to use the Grandstream switch directly as the next hop to reach DC2.

This behavior occurs because pfSense receives and forwards packets through the same network interface, with both the source host and the next hop belonging to the same subnet.

### Step 3 — Windows Destination Cache Verification

**Action:** Verify the next hop used by Windows after establishing a new SSH connection.

**Command / Evidence:**

```powershell
netsh interface ipv4 show destinationcache | Select-String "10.255.20.99"
```

![Windows IPv4 Destination Cache](Screenshots/WINDOWS_DESTINATION_CACHE.png)

**Result:** At the time of verification, Windows is still using pfSense (192.168.99.1) as the next hop to reach DC2.

Although pfSense generated ICMP Redirect messages, their actual acceptance and application by Windows were not demonstrated.

---

### Step 4 — pfSense State Table Analysis

**Action:** Inspect the TCP states associated with the SSH connection to DC2 through **Diagnostics → States** on pfSense.

**Command / Evidence:**

![Incomplete TCP States](Screenshots/TCP_STATE_CLOSED.png)

The following TCP states are observed:

| TCP State | Forward / Return Packets |
|---|---|
| `CLOSED:SYN_SENT` | 20 / 2 |
| `SYN_SENT:CLOSED` | 20 / 0 |

Neither entry matches the expected `ESTABLISHED:ESTABLISHED` state.

**Result:** pfSense does not have complete visibility into the TCP communication. In particular, one of the entries records no packets in the return direction.

This observation is consistent with the asymmetric routing hypothesis, in which responses from the SSH server bypass the firewall.

### Step 5 — Firewall Log Analysis

**Action:** Review the pfSense firewall logs at the time of the SSH disconnection.

**Command / Evidence:**

![TCP Packets Blocked by pfSense](Screenshots/TCP_PACKET_REJECTED_BY_PFSENSE.png)

The logs show multiple dropped packets belonging to the same TCP flow previously identified in the State Table.

| Parameter | Value |
|---|---|
| Interface | MGMT |
| Source | 192.168.99.50:2419 |
| Destination | 10.255.20.99:22 |
| Protocol | TCP |
| Rule | Default deny rule IPv4 |

Packet drop timeline:

| Time | TCP Flags | Action |
|---|---|---|
| 13:50:11 | PSH-ACK | Block |
| 13:50:12 | PSH-ACK | Block |
| 13:50:13 | PSH-ACK | Block |
| 13:50:16 | PSH-ACK | Block |
| 13:50:22 | PSH-ACK | Block |
| 13:50:35 | RST-ACK | Block |

**Result:** This step confirms that pfSense is actively blocking TCP segments belonging to the affected SSH connection, despite the presence of a firewall rule allowing SSH connections to DC2.

The State Table analysis, combined with the firewall logs and the isolation test, strengthens the diagnosis of asymmetric routing and incomplete TCP state tracking.

## 4. Corrective Actions

Two solutions were identified to restore a symmetric communication path.

### Solution 1 — Static Routes on the Management Workstation

This solution consists of configuring static routes directly on the management workstation to reach the Cisco switches' Loopback interfaces, using the Grandstream switch as the next hop.

```powershell
route -p add 10.255.10.99 mask 255.255.255.255 192.168.99.2

route -p add 10.255.20.99 mask 255.255.255.255 192.168.99.2
```

Traffic then follows a symmetric path without traversing pfSense.

```text
PC → Grandstream → Cisco
PC ← Grandstream ← Cisco
```

**Advantages:**

- Simple and quick to implement.
- Elimination of asymmetric routing for the affected flows.
- No changes required within the OSPF domain.

**Disadvantages:**

- Bypasses the pfSense firewall.
- Loss of centralized filtering and logging for the affected flows.
- Configuration must be maintained on each management workstation.
- Requires filtering mechanisms to be implemented directly on the network devices.

This approach was used as an isolation method on DC1 but was not selected as the permanent solution because it does not meet the requirement for centralized traffic filtering through pfSense.

### Solution 2 — Dedicated Transit Network and Loopback-Based Management

**Selected and implemented solution.**

This solution separates transit and management functions to enforce a symmetric forwarding path through pfSense.

![Remediated Architecture](Diagrams/03-remediated-architecture.svg)

The following changes were implemented:

- Implementation of a dedicated Layer 3 transit network between pfSense and the Grandstream switch.
- Migration of the Grandstream management address to a Loopback interface.
- Removal of the Grandstream VLAN 99 SVI to eliminate the direct return path to the management workstation.
- Modification of static routes on pfSense.
- Configuration of the return path toward the management network.
- Adjustment of firewall rules.
- Removal of temporary static routes from the management workstation.

### Updated IP Addressing

| Device | Interface | IP Address |
|---|---|---|
| Management Workstation | VLAN 99 | 192.168.99.50/24 |
| pfSense | VLAN 99 — Management | 192.168.99.1/24 |
| pfSense | VLAN 50 — Transit | 192.168.50.1/30 |
| Grandstream | VLAN 50 — Transit | 192.168.50.2/30 |
| Grandstream | Loopback | 10.255.0.99/32 |
| DC1 | Loopback0 | 10.255.10.99/32 |
| DC2 | Loopback0 | 10.255.20.99/32 |

### Static Routing on pfSense

| Destination | Next Hop |
|---|---|
| 10.255.0.99/32 | 192.168.50.2 |
| 10.255.10.99/32 | 192.168.50.2 |
| 10.255.20.99/32 | 192.168.50.2 |

### Return Routing on the Grandstream Switch

Removing the VLAN 99 SVI eliminates the directly connected route to the management network.

A static route is now used to reach this network through pfSense.

| Destination | Next Hop |
|---|---|
| 192.168.99.0/24 | 192.168.50.1 |

The Cisco switches must also have a valid return path toward the management network through the Grandstream switch.

### Solution Comparison

| Criteria | Solution 1 — Workstation Static Routes | Solution 2 — Dedicated Transit |
|---|---|---|
| Symmetric Routing | Yes | Yes |
| Centralized Filtering | No | Yes |
| Stateful Inspection | Bypassed | Preserved |
| pfSense Logging | No | Yes |
| Per-Workstation Configuration | Required | Not required |
| Scalability | Limited | Improved |
| Implementation Complexity | Low | Medium |
| Decision | Workaround | Selected solution |

**Architectural decision:** The second solution was selected to preserve centralized traffic filtering, TCP state tracking, and logging on pfSense without relaxing the firewall's security mechanisms.

## 5. Root Cause Analysis

### Primary Cause — Asymmetric Routing

![Asymmetric Routing Analysis](Diagrams/02-asymmetric-routing-analysis.svg)

In the initial architecture, the management workstation, pfSense, and the Grandstream switch belong to the same subnet.

When establishing a TCP connection to DC2:

1. The management workstation sends a SYN segment using pfSense as its default gateway.
2. pfSense creates a TCP state entry and forwards the segment to the Grandstream switch according to its static route.
3. The Grandstream switch forwards the segment toward DC2.
4. DC2 responds with a SYN-ACK segment destined for the management workstation.
5. The Grandstream switch checks its routing table and identifies the 192.168.99.0/24 network as directly connected through its VLAN 99 SVI.
6. If necessary, the Grandstream switch resolves the management workstation's MAC address using ARP.
7. The SYN-ACK segment is forwarded directly to the management workstation, bypassing pfSense.
8. The management workstation continues sending TCP segments through pfSense as long as it uses pfSense as its next hop.

**Forward Path:**

```text
PC → pfSense → Grandstream → DC2
```

**Return Path:**

```text
DC2 → Grandstream → PC
```

As a result, pfSense does not properly observe both directions of the TCP communication.

The firewall may retain an incomplete TCP state that can expire prematurely. Subsequent TCP segments that no longer match a valid state and do not initiate a new connection may then be dropped.

This behavior explains how an SSH connection can initially be established before being interrupted, while ICMP connectivity remains functional.

### Additional Factor — ICMP Redirect

The initial architecture also causes pfSense to generate ICMP Redirect messages.

When the firewall determines that the source host and the next hop belong to the same subnet, it may advise the host to use that next hop directly.

In this particular case:

```text
ICMP Type : 5 — Redirect
ICMP Code : 1 — Redirect for host

Source      : 192.168.99.1
Destination : 192.168.99.50
New Gateway : 192.168.99.2
Target Host : 10.255.20.99
```

If the management workstation applies this redirect, packets may temporarily bypass pfSense in both directions.

When the redirect expires, the workstation may resume sending TCP segments through pfSense after the original TCP state has already expired.

This represents an additional scenario that could cause a disconnection. However, its actual involvement in this incident was not demonstrated.

### Level of Certainty

**Confirmed:**

- Generation of ICMP Redirect messages by pfSense.
- Presence of incomplete TCP states.
- TCP PSH-ACK and RST-ACK segments blocked by pfSense.
- Restoration of bidirectional TCP state tracking following the architectural fix.

**Observed:**

- Stable SSH connectivity to DC1 when pfSense is bypassed.
- Use of pfSense as the Windows next hop at the time of verification.
- Elimination of the symptoms following the implementation of the dedicated transit network.

**Suspected:**

- Premature expiration of incomplete TCP states, followed by the dropping of segments belonging to existing SSH connections.

**Unconfirmed:**

- Actual acceptance and application of ICMP Redirect messages by Windows.
- Exact timing of the TCP state expiration preceding the disconnection.

The combination of collected evidence and successful remediation validation confirms asymmetric routing as the primary architectural root cause of the incident.

## 6. Validation and Status

### Forwarding Path Verification to DC1

```powershell
tracert -d 10.255.10.99
```

Output:

```text
1    192.168.99.1
2    192.168.50.2
3    10.255.10.99
```

![Traceroute to DC1 After Remediation](Screenshots/TRACERT_DC1.png)

Traffic now traverses pfSense and the dedicated transit network before reaching DC1.

### Forwarding Path Verification to DC2

```powershell
tracert -d 10.255.20.99
```

Output:

```text
1    192.168.99.1
2    192.168.50.2
3    10.255.10.2
4    10.255.20.99
```

![Traceroute to DC2 After Remediation](Screenshots/TRACERT_DC2.png)

Traffic also traverses pfSense and the dedicated transit network.

The observed forwarding path to DC2 passes through DC1 within the OSPF domain.

### TCP State Verification

Following remediation, new SSH connections are established to all three network devices.

#### Grandstream

![Grandstream TCP Established State](Screenshots/TCP_STATE_ESTABLISHED_GS.png)

#### DC1

![DC1 TCP Established State](Screenshots/TCP_STATE_ESTABLISHED_DC1.png)

#### DC2

![DC2 TCP Established State](Screenshots/TCP_STATE_ESTABLISHED_DC2.png)

The following TCP states are observed on the MGMT and CISCOLAB interfaces of pfSense:

| Device | TCP State | Forward / Return Packets |
|---|---|---|
| Grandstream | `ESTABLISHED:ESTABLISHED` | 17 / 23 |
| DC1 | `ESTABLISHED:ESTABLISHED` | 19 / 23 |
| DC2 | `ESTABLISHED:ESTABLISHED` | 27 / 29 |

These results demonstrate that pfSense now observes both directions of the TCP connections and maintains properly established TCP states.

### Before and After Remediation

| Verification | Before | After |
|---|---|---|
| Routing | Asymmetric | Symmetric through pfSense |
| TCP State | Incomplete, including `SYN_SENT:CLOSED` | `ESTABLISHED:ESTABLISHED` |
| Return Traffic Visibility | Incomplete | Bidirectional |
| Forward Path | VLAN 99 | VLAN 99 → VLAN 50 |
| Return Path | Bypasses pfSense | Traverses pfSense |
| SSH Connections | Unstable | Stable |
| ICMP Redirect | Observed | None observed for the affected flows |
| TCP Drops | Observed | No further drops for the affected flows |
| Stateful Inspection | Incomplete state tracking | Functional |

### Final Validation

A one-hour monitoring period was conducted following the architectural fix.

| Verification | Observed Result | Status |
|---|---|---|
| SSH Session to Grandstream | Stable for one hour | ✅ Passed |
| SSH Session to DC1 | Stable for one hour | ✅ Passed |
| SSH Session to DC2 | Stable for one hour | ✅ Passed |
| TCP State Tracking | `ESTABLISHED:ESTABLISHED` | ✅ Passed |
| Firewall Logs | No further TCP drops for the affected flows | ✅ Passed |
| ICMP Capture | No further ICMP Redirect messages for the affected flows | ✅ Passed |
| Temporary Firewall Rules | Removed and connectivity retested | ✅ Passed |
| Temporary Workstation Static Routes | Removed | ✅ Passed |
| Centralized Filtering on pfSense | Preserved | ✅ Passed |
| Final Configurations | Backed up | ✅ Passed |

**Final Status: RESOLVED**

The architectural fix restored stable SSH connections while preserving centralized traffic filtering and normal TCP state tracking on pfSense.

No further incidents were observed during the validation period.

The incident is considered resolved and closed.

## 7. Lessons Learned

- Working ICMP connectivity does not guarantee that TCP connections will function correctly.
- Individually correct routing tables can still result in an architecture with asymmetric routing.
- Asymmetric routing is not necessarily a problem for a conventional router, but it can interfere with the operation of a stateful firewall.
- A stateful firewall requires sufficient information about both directions of a connection to maintain accurate connection state tracking.
- ICMP Redirect messages can reveal an architecture in which a router receives and forwards packets through the same interface.
- Routing table analysis must consider both forward and return paths.
- Temporarily bypassing a network device is an effective isolation technique during troubleshooting.
- Firewall State Tables and logs are essential sources of evidence that complement Wireshark packet analysis.
- Separating management and transit networks facilitates the implementation of a routed and secure network architecture.
- Loopback interfaces allow management addresses to remain independent of the operational state of a specific physical interface.
- A corrective action must consider security and scalability requirements, rather than focusing solely on restoring connectivity.
- A technical investigation must distinguish observations, hypotheses, and root causes confirmed by evidence.

## References

- [Netgate — Troubleshooting Asymmetric Routing](https://docs.netgate.com/pfsense/en/latest/troubleshooting/asymmetric-routing.html)

## Source Files

The network architecture and analysis diagrams are available in an editable Draw.io format:

[Asymmetric Routing — Draw.io Source File](Diagrams/asymmetric-routing-en.drawio)