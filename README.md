# 🏠 Projet d'infrastructure Homelab

Ce dépôt documente la conception, le déploiement, l'exploitation et le dépannage de mon infrastructure informatique personnelle, construite à partir d'équipements réseau physiques et d'une plateforme de virtualisation.

J'ai créé ce projet afin de mettre en pratique les connaissances acquises lors de mes certifications CompTIA Network+ et Cisco CCNA, tout en développant mes compétences en ingénierie réseau, en administration d'infrastructures et en cybersécurité.

L'infrastructure évolue au travers de plusieurs itérations architecturales, chacune répondant à des objectifs techniques et à des problématiques spécifiques.

L'objectif est de documenter l'ensemble de la démarche d'ingénierie.

**Conception → Implémentation → Vérification → Dépannage → Amélioration**

---

## ⭐ Points clés

- **Infrastructure réseau physique** composée de switches administrables Cisco Catalyst, Grandstream et Zyxel.
- **Segmentation réseau** reposant sur les VLAN, les trunks 802.1Q et des politiques de filtrage dédiées.
- **Haute disponibilité** avec HSRP, le suivi d'interfaces et Rapid-PVST+.
- **Routage dynamique multiconstructeur** avec OSPFv2 entre des équipements Cisco et Grandstream.
- **Sécurité réseau** avec pfSense, les ACL, Port Security, DHCP Snooping, Dynamic ARP Inspection et BPDU Guard.
- **Déploiement IPv6** avec DHCPv6 Prefix Delegation et SLAAC.
- **Infrastructure de virtualisation** avec Proxmox VE.
- **[Rapports de dépannage](Troubleshooting/README.md)** accompagnés de captures réseau, de sorties CLI, d'analyses des causes racines et de tests de validation.

---

## 🚧 État actuel du projet

**Infrastructure principale opérationnelle — Architecture OSPF multiconstructeur déployée.**

*Dernière mise à jour — 17 décembre 2026*

L'infrastructure principale est opérationnelle, notamment la connectivité Internet, le pare-feu, la segmentation réseau, les accès filaires et sans fil, la connectivité IPv6 et la plateforme de virtualisation.

L'environnement Cisco permet de déployer différentes architectures réseau en réutilisant les mêmes équipements physiques.

L'itération actuelle est consacrée au routage dynamique, à l'interopérabilité entre constructeurs, à la sélection des chemins OSPF et à la résilience du routage.

---

## 🗺️ Architectures réseau

L'infrastructure est documentée au travers de plusieurs itérations architecturales indépendantes.

Chaque itération dispose de sa propre documentation comprenant sa topologie, son plan d'adressage, ses choix techniques, ses configurations et ses tests de validation.

| Architecture | Technologies principales | Statut | Documentation |
|---|---|---|---|
| **01 — Haute disponibilité et commutation** | HSRP, Rapid-PVST+, suivi d'interfaces, redondance des uplinks | ✅ Implémentée et validée | [Consulter l'architecture](Labs/Architectures/Architecture-01-Baseline-HSRP-Rapid-PVST+/README.md) |
| **02 — Routage OSPF multiconstructeur** | OSPFv2, commutation de couche 3, sélection des chemins, routes statiques flottantes | 🟢 Déployée — Tests complémentaires en cours | [Consulter l'architecture](Labs/Architectures/Architecture-02-Multi-Vendor-OSPF-Dynamic-Routing/README.md) |

### Topologie globale de l'infrastructure

![Topologie globale du Homelab](Diagrams/Global/homelab-global.png)

*Topologie globale de l'infrastructure représentant l'architecture de référence HSRP / Rapid-PVST+.*

Chaque itération architecturale possède également un schéma dédié représentant sa topologie et ses spécificités techniques.

---

## 🖥️ Infrastructure matérielle

Le homelab associe des équipements réseau professionnels, une plateforme dédiée au pare-feu et un environnement de virtualisation.

| Équipement | Rôle | Documentation |
|---|---|---|
| Modem VOO GigaMax | Connectivité Internet — Mode bridge | — |
| Mini PC — Intel N300 | Pare-feu pfSense, NAT, routage et politiques de sécurité | [Matériel](Materials/Mini-PC%20Pfsense/README.md) |
| Grandstream GWN7822P | Switch central administrable de couche 3 avec PoE | [Matériel](Materials/Grandstream/README.md) |
| Zyxel GS1200-8HP v3 | Switch d'accès administrable | [Matériel](Materials/Zyxel/README.md) |
| Grandstream GWN7660E | Point d'accès Wi-Fi 6 | [Matériel](Materials/Grandstream%20AP/README.md) |
| GMKtec NucBox K8 Plus | Hôte de virtualisation Proxmox VE | [Matériel](Materials/Mini-PC%20Proxmox/README.md) |
| 2 × Cisco Catalyst 3850 | Cœur et distribution du réseau — Commutation de couche 3 | [Baseline](Labs/Architectures/Baseline/README.md) · [OSPF](Labs/Architectures/OSPF/README.md) |
| 2 × Cisco Catalyst 2960-X | Couche d'accès — Commutation de couche 2 | [Baseline](Labs/Architectures/Baseline/README.md) · [OSPF](Labs/Architectures/OSPF/README.md) |
| Baie Lanberg 15U | Infrastructure physique | [Matériel](Materials/Rack/README.md) |
| Onduleur Atlantis A03-HP2003 | Protection électrique et alimentation de secours | [Matériel](Materials/UPS/README.md) |

La documentation matérielle présente les critères de sélection, l'acquisition, l'inspection, les caractéristiques techniques, les versions logicielles et les photographies des équipements.

---

## 🌐 Segmentation réseau

L'infrastructure est divisée en plusieurs segments réseau afin de séparer les équipements familiaux, le trafic d'administration, les services virtualisés et les environnements de laboratoire.

### Infrastructure principale

| VLAN | Fonction |
|---|---|
| 10 | Réseau familial |
| 50 | Réseau de transit vers l'infrastructure de laboratoire |
| 99 | Réseau d'administration |
| 100 | Réseau de virtualisation et de serveurs |
| 300 | Environnement dédié à l'intelligence artificielle et à l'automatisation |
| 999 | VLAN dédié aux ports inutilisés et VLAN natif dans le laboratoire Cisco |

### Répartition des responsabilités réseau

- **pfSense** assure les fonctions de pare-feu, de NAT, de routage et d'application des politiques de sécurité de l'infrastructure principale.
- **Le Grandstream GWN7822P** assure la commutation centrale de l'infrastructure, l'interconnexion des différents segments réseau et participe au routage dynamique dans l'architecture OSPF.
- **Les Cisco Catalyst 3850** assurent le routage de couche 3 au sein du laboratoire Cisco, notamment le routage inter-VLAN, la redondance des passerelles avec HSRP dans l'architecture de référence et le routage dynamique dans l'itération OSPF.
- **Les Cisco Catalyst 2960-X** assurent la commutation de couche 2, l'accès des équipements terminaux et l'application des mécanismes de sécurité sur les ports d'accès.
- **Le Zyxel GS1200-8HP v3** assure principalement des fonctions de commutation de couche 2 au sein du réseau familial.
- **Le VLAN 50** transporte le trafic de transit entre le pare-feu et l'environnement de laboratoire selon l'architecture déployée.
- **Le VLAN 99** transporte le trafic d'administration provenant des équipements autorisés.

Cette segmentation permet d'isoler le laboratoire du réseau familial tout en autorisant un accès contrôlé à Internet et aux services d'administration.

Des règles de pare-feu dédiées contrôlent les communications entre les segments dont le trafic traverse pfSense.

Cette organisation me permet également d'expérimenter différentes architectures et différents protocoles de routage tout en limitant les risques de perturbation du réseau familial.

### Segmentation propre aux architectures

Les VLAN du laboratoire Cisco, les plans d'adressage, les protocoles de routage et l'attribution des passerelles évoluent en fonction de l'architecture déployée.

| Architecture | Conception réseau |
|---|---|
| [Baseline — HSRP / Rapid-PVST+](Labs/Architectures/Architecture-01-Baseline-HSRP-Rapid-PVST+/README.md) | VLAN partagés, passerelles par défaut redondantes et redondance de couche 2 |
| [OSPF — Routage dynamique](Labs/Architectures/Architecture-02-Multi-Vendor-OSPF-Dynamic-Routing/README.md) | Groupes de VLAN indépendants, interconnexions routées, interfaces Loopback et calcul dynamique des chemins |

Les plans d'adressage détaillés, l'affectation des interfaces et les configurations de routage sont documentés dans chaque architecture.

---

## 🧪 Virtualisation et administration système

L'environnement Proxmox VE fournit une plateforme dédiée au déploiement et à l'expérimentation de services d'infrastructure virtualisés.

Le laboratoire système couvre les domaines suivants, à différents stades d'implémentation.

- Administration Windows Server
- Active Directory Domain Services
- Stratégies de groupe (GPO)
- Administration de serveurs Linux
- Docker et services conteneurisés
- Supervision réseau et centralisation des journaux
- Gestion des services informatiques (ITSM)
- Automatisation de l'infrastructure

Les machines virtuelles sont intégrées à des segments réseau dédiés selon leur fonction et leurs exigences de sécurité.

---

## 🔧 Rapports de dépannage

Le dépannage constitue une composante centrale de ce projet.

Les incidents rencontrés lors du déploiement et de l'exploitation de l'infrastructure sont documentés selon une méthodologie commune.

- Contexte initial et comportement attendu
- Symptômes observés
- Investigation et vérification des hypothèses
- Captures réseau et sorties CLI
- Analyse de la cause racine
- Résolution ou solution de contournement
- Validation et enseignements techniques

### Incidents documentés

| Incident | Domaine technique |
|---|---|
| Instabilité des liens LACP entre Grandstream et pfSense | Agrégation de liens |
| Débit LACP limité à 1 Gbit/s | Performances réseau |
| Délégation de préfixe IPv6 et SLAAC | IPv6 |
| Adjacence OSPF bloquée en EXSTART/EXCHANGE | Routage et interopérabilité multiconstructeur |
| Routage asymétrique et déconnexions SSH intermittentes | Routage et pare-feu à états |

**[→ Consulter l'ensemble des rapports de dépannage](Troubleshooting/README.md)**

Les causes racines confirmées, les hypothèses, les solutions de contournement et les problèmes encore ouverts sont distingués dans la documentation.

---

## 📂 Organisation du dépôt

| Dossier | Description |
|---|---|
| `Materials/` | Documentation matérielle, sélection des équipements, caractéristiques techniques et photographies |
| `Labs/` | Laboratoires pratiques, expérimentations et procédures de validation |
| `Labs/Architectures/` | Architectures réseau, choix de conception et détails d'implémentation |
| `Configs/` | Configurations des équipements expurgées des informations sensibles |
| `Diagrams/` | Topologies réseau, schémas SVG et fichiers sources Draw.io modifiables |
| `Troubleshooting/` | Rapports d'incidents, éléments de diagnostic et enseignements techniques |

---

## 🔐 Sécurité

Les considérations de sécurité sont intégrées à la conception de l'infrastructure et aux différentes itérations du laboratoire.

Plusieurs mécanismes de protection sont déployés à différents niveaux de l'infrastructure, selon les capacités des équipements et les objectifs de chaque scénario.

### Segmentation et filtrage réseau

- Segmentation logique des réseaux par VLAN
- Isolation du réseau familial et des environnements de laboratoire
- Pare-feu à états (Stateful Firewall)
- Politiques de filtrage inter-VLAN sur pfSense
- Restriction des communications vers les réseaux privés (RFC 1918) selon les segments
- Restriction des flux entrants et sortants selon les besoins des services
- Application du principe du moindre privilège

### Sécurité de couche 2

- Port Security
- Apprentissage des adresses MAC sécurisées (Sticky MAC)
- Gestion des violations Port Security en mode Restrict
- DHCP Snooping sur les VLAN concernés
- Dynamic ARP Inspection (DAI) sur les VLAN concernés
- PortFast associé à BPDU Guard sur les ports d'accès
- Désactivation de la négociation dynamique des trunks (DTP) sur les ports concernés
- Restriction des VLAN autorisés sur les trunks 802.1Q
- Utilisation d'un VLAN natif dédié
- Affectation des ports inutilisés à un VLAN dédié
- Désactivation administrative des ports inutilisés

### Sécurisation des accès d'administration

- Réseau d'administration dédié
- Administration SSHv2 des équipements Cisco
- Restriction des accès SSH par ACL sur les lignes VTY
- Authentification locale des administrateurs
- Restriction des protocoles d'administration à distance
- Désactivation des services HTTP et HTTPS inutilisés sur les switches de distribution
- Utilisation d'interfaces Loopback pour l'administration des switches de distribution dans l'architecture OSPF

### Journalisation et traçabilité

- Synchronisation temporelle des équipements avec NTP
- Horodatage des événements système
- Journalisation des événements d'authentification sur les équipements concernés
- Surveillance des violations de sécurité et des journaux du pare-feu

Les configurations détaillées et les procédures de validation de ces mécanismes sont documentées dans les architectures et les laboratoires correspondants.

### Politique de sécurité du dépôt

- Aucun mot de passe ni secret d'authentification
- Aucune clé privée ni jeton d'API
- Aucune adresse IP publique réelle
- Aucune sauvegarde de configuration brute
- Vérification et suppression des informations sensibles avant publication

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

## 🎯 Objectifs du projet

Ce homelab constitue un environnement d'apprentissage et d'expérimentation à long terme destiné à développer mes compétences pratiques dans les domaines suivants.

- Ingénierie réseau
- Administration d'infrastructures
- Sécurité réseau
- Diagnostic et résolution d'incidents
- Supervision et exploitation
- Documentation technique

Chaque nouvelle itération architecturale s'appuie sur les expériences précédentes et introduit de nouveaux défis techniques.

La documentation présente les implémentations réussies, les tentatives infructueuses, les limites des architectures et le raisonnement qui accompagne les décisions techniques.

---