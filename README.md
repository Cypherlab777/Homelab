# 🏠 Homelab Infrastructure Project

This repository documents the design, deployment, operation and troubleshooting of my personal IT infrastructure, built using physical networking equipment and a virtualization platform.

I created this project to put into practice the knowledge acquired through my CompTIA Network+ and Cisco CCNA certifications while developing my skills in network engineering, infrastructure administration and cybersecurity.

The infrastructure evolves through several architectural iterations, each addressing specific technical objectives and challenges.

The goal is to document the entire engineering process.

**Design → Implementation → Verification → Troubleshooting → Improvement**

---

## ⭐ Key Features

- **Physical network infrastructure** consisting of managed Cisco Catalyst, Grandstream and Zyxel switches.
- **Network segmentation** based on VLANs, 802.1Q trunks and dedicated filtering policies.
- **High availability** with HSRP, interface tracking and Rapid-PVST+.
- **Multi-vendor dynamic routing** with OSPFv2 between Cisco and Grandstream devices.
- **Network security** with pfSense, ACLs, Port Security, DHCP Snooping, Dynamic ARP Inspection and BPDU Guard.
- **IPv6 deployment** with DHCPv6 Prefix Delegation and SLAAC.
- **Virtualization infrastructure** with Proxmox VE.
- **[Troubleshooting reports](Troubleshooting/README.md)** including packet captures, CLI outputs, root cause analyses and validation tests.

---

## 🚧 Current Project Status

**Main infrastructure operational — Multi-vendor OSPF architecture deployed.**

*Last updated — December 19, 2026*

The main infrastructure is operational, including Internet connectivity, firewall services, network segmentation, wired and wireless access, IPv6 connectivity and the virtualization platform.

The Cisco environment allows different network architectures to be deployed using the same physical equipment.

The current iteration focuses on dynamic routing, multi-vendor interoperability, OSPF path selection and routing resilience.

---

## 🗺️ Network Architectures

The infrastructure is documented through several independent architectural iterations.

Each iteration has its own documentation covering its topology, addressing scheme, technical design decisions, configurations and validation tests.

| Architecture | Main Technologies | Status | Documentation |
|---|---|---|---|
| **01 — High Availability and Switching** | HSRP, Rapid-PVST+, interface tracking, uplink redundancy | ✅ Implemented, validated and backed up | [View architecture](Labs/Architectures/Architecture-01-Baseline-HSRP-Rapid-PVST+/README.md) |
| **02 — Multi-Vendor OSPF Routing** | OSPFv2, Layer 3 switching, path selection, floating static routes | 🟢 Deployed — OSPF failover validated | [View architecture](Labs/Architectures/Architecture-02-Multi-Vendor-OSPF-Dynamic-Routing/README.md) |

### Global Infrastructure Topology

![Global Homelab Topology](Diagrams/Global/homelab-global.png)

*Global infrastructure topology representing the HSRP / Rapid-PVST+ baseline architecture.*

Each architectural iteration also has a dedicated diagram illustrating its topology and specific technical characteristics.

---

## 🖥️ Hardware Infrastructure

The homelab combines professional networking equipment, a dedicated firewall platform and a virtualization environment.

| Device | Role | Documentation |
|---|---|---|
| VOO GigaMax Modem | Internet connectivity — Bridge mode | — |
| Mini PC — Intel N300 | pfSense firewall, NAT, routing and security policies | [Hardware](Materials/Mini-PC%20Pfsense/README.md) |
| Grandstream GWN7822P | Managed Layer 3 core switch with PoE | [Hardware](Materials/Grandstream/README.md) |
| Zyxel GS1200-8HP v3 | Managed access switch | [Hardware](Materials/Zyxel/README.md) |
| Grandstream GWN7660E | Wi-Fi 6 access point | [Hardware](Materials/Grandstream%20AP/README.md) |
| GMKtec NucBox K8 Plus | Proxmox VE virtualization host | [Hardware](Materials/Mini-PC%20Proxmox/README.md) |
| 2 × Cisco Catalyst 3850 | Network core and distribution — Layer 3 switching | [Hardware-01](Materials/Cisco-Switchs/Cisco-3850-1/README.md)  [Hardware-02](Materials/Cisco-Switchs/Cisco-3850-2/README.md) |
| 2 × Cisco Catalyst 2960-X | Access layer — Layer 2 switching | [Hardware-01](/Materials/Cisco-Switchs/Cisco-2960x-1/README.md)  [Hardware-02](/Materials/Cisco-Switchs/Cisco-2960x-2/README.md) |
| Lanberg 15U Rack | Physical infrastructure | [Hardware](Materials/Rack/README.md) |
| Atlantis A03-HP2003 UPS | Electrical protection and backup power | [Hardware](Materials/UPS/README.md) |

The hardware documentation covers selection criteria, acquisition, inspection, technical specifications, software versions and photographs of the equipment.

---

## 🌐 Network Segmentation

The infrastructure is divided into several network segments to separate household devices, management traffic, virtualized services and laboratory environments.

### Main Infrastructure

| VLAN | Purpose |
|---|---|
| 10 | Home network |
| 50 | Transit network to the laboratory infrastructure |
| 99 | Management network |
| 100 | Virtualization and server network |
| 300 | Dedicated environment for artificial intelligence and automation |
| 999 | Dedicated VLAN for unused ports and native VLAN in the Cisco lab |

### Distribution of Network Responsibilities

- **pfSense** provides firewall, NAT, routing and security policy enforcement for the main infrastructure.
- **The Grandstream GWN7822P** provides core switching for the infrastructure, interconnects the various network segments and participates in dynamic routing within the OSPF architecture.
- **The Cisco Catalyst 3850 switches** provide Layer 3 routing within the Cisco lab, including inter-VLAN routing, gateway redundancy with HSRP in the baseline architecture and dynamic routing in the OSPF iteration.
- **The Cisco Catalyst 2960-X switches** provide Layer 2 switching, end-device connectivity and security mechanism enforcement on access ports.
- **The Zyxel GS1200-8HP v3** primarily provides Layer 2 switching within the home network.
- **VLAN 50** carries transit traffic between the firewall and the laboratory environment according to the deployed architecture.
- **VLAN 99** carries management traffic originating from authorized devices.

This segmentation isolates the laboratory from the home network while allowing controlled access to the Internet and management services.

Dedicated firewall rules control communication between segments whose traffic passes through pfSense.

This design also allows me to experiment with different architectures and routing protocols while minimizing the risk of disruption to the home network.

### 🧱 Cisco Lab and Architecture-Specific Segmentation

The Cisco lab consists of four physical switches deployed in a collapsed-core design:

- **2 × Cisco Catalyst 3850** — Core / Distribution Layer (Layer 3).
- **2 × Cisco Catalyst 2960-X** — Access Layer (Layer 2).

The lab is reconfigured between network architectures to experiment with different switching, routing and redundancy mechanisms.

Each architecture's configurations are backed up using TFTP, allowing previous configurations to be restored and scenarios to be reproduced.

The Cisco lab VLANs, addressing schemes, routing protocols and gateway assignments vary according to the deployed architecture.

#### Lab Scenarios

| Architecture | Network Design | Status |
|---|---|---|
| [Baseline — HSRP / Rapid-PVST+](Labs/Architectures/Architecture-01-Baseline-HSRP-Rapid-PVST+/README.md) | Shared VLANs, HSRP with interface tracking, Rapid-PVST+ root alignment, redundant access-layer uplinks, inter-VLAN routing and failover validation | ✅ Implemented, validated and backed up |
| [OSPF — Dynamic Routing](Labs/Architectures/Architecture-02-Multi-Vendor-OSPF-Dynamic-Routing/README.md) | Multi-vendor OSPFv2 between Grandstream and Cisco, independent VLAN groups, Layer 3 routed interconnections, Loopback management, path optimization and routing failover | 🟢 Deployed — OSPF failover validated |

Detailed network topologies, addressing schemes, interface assignments, routing configurations, security mechanisms and validation results are documented within each architecture.

---

## 🧪 Virtualization and System Administration

The Proxmox VE environment provides a dedicated platform for deploying and experimenting with virtualized infrastructure services.

The systems lab covers the following areas at various stages of implementation.

- Windows Server administration
- Active Directory Domain Services
- Group Policy Objects (GPOs)
- Linux server administration
- Docker and containerized services
- Network monitoring and centralized logging
- IT Service Management (ITSM)
- Infrastructure automation

Virtual machines are integrated into dedicated network segments according to their function and security requirements.

---

## 🔧 Troubleshooting Reports

Troubleshooting is a central component of this project.

Incidents encountered during the deployment and operation of the infrastructure are documented using a common methodology.

- Initial context and expected behavior
- Observed symptoms
- Investigation and hypothesis testing
- Packet captures and CLI outputs
- Root cause analysis
- Resolution or workaround
- Validation and technical lessons learned

### Documented Incidents

| Incident | Technical Area |
|---|---|
| LACP link instability between Grandstream and pfSense | Link aggregation |
| LACP throughput limited to 1 Gbit/s | Network performance |
| IPv6 Prefix Delegation and SLAAC | IPv6 |
| OSPF adjacency stuck in EXSTART/EXCHANGE | Routing and multi-vendor interoperability |
| Asymmetric routing and intermittent SSH disconnections | Routing and stateful firewall |
| DHCP failure caused by Port Security violations | Layer 2 security and DHCP |

**[→ View all troubleshooting reports](Troubleshooting/README.md)**

The documentation distinguishes between confirmed root causes, hypotheses, workarounds and unresolved issues.

---

## 📂 Repository Structure

| Directory | Description |
|---|---|
| `Materials/` | Hardware documentation, equipment selection, technical specifications and photographs |
| `Labs/` | Hands-on labs, experiments and validation procedures |
| `Labs/Architectures/` | Network architectures, design decisions and implementation details |
| `Diagrams/` | Network topologies, SVG diagrams and editable Draw.io source files |
| `Troubleshooting/` | Incident reports, diagnostic evidence and technical lessons learned |

---

## 🔐 Security

Security considerations are integrated into the infrastructure design and the various laboratory iterations.

Multiple protection mechanisms are deployed at different levels of the infrastructure, depending on device capabilities and the objectives of each scenario.

### Network Segmentation and Filtering

- Logical network segmentation using VLANs
- Isolation of the home network and laboratory environments
- Stateful Firewall
- Inter-VLAN filtering policies on pfSense
- Restricted communication with private networks (RFC 1918) depending on the segment
- Inbound and outbound traffic restrictions based on service requirements
- Application of the principle of least privilege

### Layer 2 Security

- Port Security
- Secure MAC address learning (Sticky MAC)
- Port Security violation handling in Restrict mode
- DHCP Snooping on the relevant VLANs
- Dynamic ARP Inspection (DAI) on the relevant VLANs
- PortFast combined with BPDU Guard on access ports
- Dynamic Trunking Protocol (DTP) negotiation disabled on the relevant ports
- Restriction of allowed VLANs on 802.1Q trunks
- Use of a dedicated native VLAN
- Assignment of unused ports to a dedicated VLAN
- Administrative shutdown of unused ports

### Management Access Security

- Dedicated management network
- SSHv2 administration of Cisco devices
- SSH access restrictions through ACLs on VTY lines
- Local administrator authentication
- Restriction of remote management protocols
- Unused HTTP and HTTPS services disabled on distribution switches
- Use of Loopback interfaces for distribution switch management in the OSPF architecture

### Logging and Traceability

- Device time synchronization with NTP
- System event timestamping
- Authentication event logging on the relevant devices
- Monitoring of security violations and firewall logs

Detailed configurations and validation procedures for these mechanisms are documented within the corresponding architectures and labs.

### Repository Security Policy

- No passwords or authentication secrets
- No private keys or API tokens
- No real public IP addresses
- No raw configuration backups
- Verification and removal of sensitive information before publication

---

## 📋 Roadmap

Following the deployment and validation of the initial network architectures, the next phase of this project will focus on extending the existing infrastructure and developing practical skills in system administration, cybersecurity, monitoring and automation.

The physical network infrastructure and Proxmox VE virtualization platform will serve as the foundation for the following projects.

### 🌐 Network Architecture Expansion — OSPF

Extend the existing multi-vendor OSPF architecture by integrating virtualized Debian-based routers into the physical network.

- Virtualized Linux routers using FRRouting (FRR).
- OSPF interoperability between Cisco, Grandstream and Linux.
- Multi-area OSPF deployment.
- Route summarization and redistribution.
- Routing policy and path optimization.
- Network convergence and failure scenario testing.
- Integration of physical and virtual network environments.

### 🖥️ Windows Server & Active Directory — Enterprise Infrastructure

Design and deploy a simulated enterprise IT infrastructure for a fictional company, reproducing common business requirements and administrative scenarios.

- Enterprise domain design and deployment.
- Windows Server and Active Directory Domain Services (AD DS).
- Domain controller redundancy and replication.
- DNS and DHCP services.
- Organizational Units (OUs), users and security groups.
- Group Policy Objects (GPOs).
- File servers, shared folders and NTFS permissions.
- Department-based network segmentation.
- Windows client deployment and domain integration.
- User lifecycle management and access control.
- Backup, recovery and troubleshooting scenarios.

### 🐧 Linux System Administration — LFCS

Develop practical Linux system administration skills through dedicated laboratories aligned with the Linux Foundation Certified System Administrator (LFCS) certification objectives.

- Users, groups and permissions.
- Storage management, filesystems and LVM.
- Network configuration and routing.
- Service management with systemd.
- Firewall configuration and system hardening.
- Shell scripting and task automation.
- Containers and application deployment.
- System maintenance and troubleshooting.

### 🛡️ Linux Infrastructure & Cybersecurity

Design and deploy a centralized security and monitoring infrastructure to improve visibility across the homelab and experiment with defensive cybersecurity practices.

- Linux server deployment and hardening.
- Centralized log collection and management.
- Security Information and Event Management (SIEM).
- Network monitoring and alerting.
- Intrusion Detection and Prevention Systems (IDS/IPS).
- Network traffic analysis.
- Security event correlation and detection.
- Windows, Linux, firewall and network device log integration.
- Incident investigation and response scenarios.
- Security dashboards and reporting.

### 🤖 AI Agent & Infrastructure Automation

Deploy a self-hosted AI agent within a dedicated and isolated network environment to explore artificial intelligence applications in IT infrastructure management.

- Dedicated network segmentation and access control.
- Linux-based AI agent deployment.
- Integration with infrastructure monitoring and logging services.
- Automated log analysis and technical assistance.
- Infrastructure documentation and knowledge management.
- Administrative task automation.
- Security boundaries, permissions and human approval mechanisms.

---

Each project will be progressively documented using the same methodology applied throughout this repository.

**Design → Implementation → Verification → Troubleshooting → Improvement**

Future projects will include architecture diagrams, technical design decisions, sanitized configurations, validation procedures, troubleshooting reports and lessons learned.

This roadmap will evolve as new technical requirements, learning objectives and infrastructure capabilities emerge.

---

## 🎯 Project Objectives

This homelab serves as a long-term learning and experimentation environment designed to develop my practical skills in the following areas.

- Network engineering
- Infrastructure administration
- Network security
- Incident diagnosis and resolution
- Monitoring and operations
- Technical documentation

Each new architectural iteration builds on previous experiences and introduces new technical challenges.

The documentation presents successful implementations, unsuccessful attempts, architectural limitations and the reasoning behind technical decisions.

---