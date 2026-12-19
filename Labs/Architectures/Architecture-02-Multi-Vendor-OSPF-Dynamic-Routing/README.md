# Architecture 02 — Routage dynamique OSPF multiconstructeur

## Présentation

Cette deuxième architecture de mon homelab repose sur le déploiement du protocole de routage dynamique **OSPFv2** dans un environnement physique multiconstructeur associant deux Cisco Catalyst 3850 et un Grandstream GWN7822P.

L'objectif est d'expérimenter le routage dynamique, l'interopérabilité entre constructeurs, la sélection des chemins et la convergence du réseau en cas de défaillance d'une liaison.

Cette architecture introduit des liaisons routées de niveau 3, une administration des équipements de distribution via des interfaces Loopback et une segmentation des réseaux utilisateurs par switch de distribution.

**Statut — Architecture déployée et basculement OSPF validé de SW-DC1 vers SW-DC2.**

---

## ⭐ Points clés

- Routage dynamique OSPFv2 multiconstructeur (Cisco / Grandstream).
- Architecture Single Area (Area 0) avec trois équipements participants.
- Liaisons routées de niveau 3 en /30.
- Réseaux OSPF Broadcast et Point-to-Point.
- Administration des équipements de distribution via des interfaces Loopback.
- Diffusion d'une route par défaut OSPF External Type 2.
- Routes statiques flottantes avec une distance administrative de 120.
- Optimisation des chemins par modification des coûts OSPF.
- Routage inter-VLAN et services DHCP sur les Catalyst 3850.
- Validation du basculement OSPF lors d'une défaillance de liaison.
- Investigation de problèmes d'interopérabilité OSPF et de routage asymétrique.

---

## 🗺️ Topologie réseau

![Multi-Vendor OSPF Topology](Diagrams/multi-vendor-ospf.svg)

*Architecture OSPFv2 multiconstructeur avec optimisation des chemins, interfaces Loopback de management et redondance des liaisons de niveau 3.*

### Équipements et documentation technique

| Équipement | Modèle | Fonction | Documentation |
|---|---|---|---|
| SW-CORE | Grandstream GWN7822P | Commutation centrale — Layer 3 / OSPF | [SW-CORE](Configs/Grandstream/SW-CORE/README.md) |
| SW-DC1 | Catalyst 3850 | Core / Distribution — Layer 3 / OSPF | [SW-DC1](Configs/Cisco/SW-DC1/README.md) |
| SW-DC2 | Catalyst 3850 | Core / Distribution — Layer 3 / OSPF | [SW-DC2](Configs/Cisco/SW-DC2/README.md) |
| SW-A1 | Catalyst 2960-X | Access Layer — Layer 2 | [SW-A1](Configs/Cisco/SW-A1/README.md) |
| SW-A2 | Catalyst 2960-X | Access Layer — Layer 2 | [SW-A2](Configs/Cisco/SW-A2/README.md) |

Chaque équipement dispose d'une documentation individuelle comprenant son plan d'adressage, ses paramètres de configuration, ses interfaces, ses mécanismes de sécurité, ses captures CLI et sa configuration expurgée des informations sensibles.

---

## 🧱 Architecture réseau

L'infrastructure repose sur une topologie triangulaire de niveau 3 entre SW-CORE, SW-DC1 et SW-DC2, permettant l'établissement de chemins alternatifs au sein du domaine OSPF.

- **pfSense** assure le filtrage, le NAT, le routage statique, les politiques de sécurité et l'accès Internet.
- **SW-CORE** participe au domaine OSPF, assure l'interconnexion avec pfSense et annonce la route par défaut.
- **SW-DC1 et SW-DC2** assurent le routage dynamique, le routage inter-VLAN, les passerelles des réseaux utilisateurs et les services DHCP.
- **SW-A1 et SW-A2** assurent la commutation de niveau 2, la segmentation VLAN et la sécurisation des ports d'accès.

Chaque switch d'accès est connecté à son équipement de distribution par une liaison trunk 802.1Q.

| Switch d'accès | Distribution | VLAN transportés | VLAN natif |
|---|---|---|---|
| SW-A1 | SW-DC1 | 110, 120, 130 | 999 |
| SW-A2 | SW-DC2 | 210, 220, 230 | 999 |

---

## 🌐 Segmentation réseau et adressage IP

### Réseaux de transit et liaisons routées

| Liaison | Sous-réseau | Extrémité A | Extrémité B |
|---|---|---|---|
| pfSense ↔ SW-CORE | 192.168.50.0/30 | 192.168.50.1 | 192.168.50.2 |
| SW-CORE ↔ SW-DC1 | 10.255.10.0/30 | 10.255.10.1 | 10.255.10.2 |
| SW-CORE ↔ SW-DC2 | 10.255.20.0/30 | 10.255.20.1 | 10.255.20.2 |
| SW-DC1 ↔ SW-DC2 | 10.255.30.0/30 | 10.255.30.1 | 10.255.30.2 |

### Réseaux utilisateurs

| VLAN | Fonction | Sous-réseau | Passerelle | Distribution |
|---|---|---|---|---|
| 110 | Users | 172.16.110.0/24 | 172.16.110.1 | SW-DC1 |
| 120 | IT | 172.16.120.0/24 | 172.16.120.1 | SW-DC1 |
| 130 | HR | 172.16.130.0/24 | 172.16.130.1 | SW-DC1 |
| 210 | Users | 172.16.210.0/24 | 172.16.210.1 | SW-DC2 |
| 220 | IT | 172.16.220.0/24 | 172.16.220.1 | SW-DC2 |
| 230 | HR | 172.16.230.0/24 | 172.16.230.1 | SW-DC2 |

### Adresses de management

| Équipement | Adresse IP |
|---|---|
| SW-CORE | 10.255.0.99 |
| SW-DC1 | 10.255.10.99 |
| SW-DC2 | 10.255.20.99 |
| SW-A1 | 172.16.120.99 |
| SW-A2 | 172.16.220.99 |

Les interfaces Loopback des Catalyst 3850 sont configurées en `/32`, utilisées comme Router IDs OSPF et annoncées dans le domaine de routage.

Les switches d'accès disposent d'une adresse de management sur le VLAN IT de leur réseau respectif.

---

## 🔀 Routage dynamique OSPF

### Paramètres généraux

| Paramètre | Configuration |
|---|---|
| Protocole | OSPFv2 |
| Architecture | Single Area |
| Area | 0 — Backbone |
| Process ID Cisco | 1 |
| Bande passante de référence Cisco | 100 000 Mbps |
| Interfaces passives Cisco | SVI utilisateurs et Loopback0 |
| Route par défaut | OSPF External Type 2 |
| Distance administrative OSPF Cisco | 110 |

Les interfaces VLAN utilisateurs et les interfaces Loopback des Catalyst 3850 sont configurées en `passive-interface` afin d'annoncer leurs préfixes sans établir d'adjacences OSPF sur ces interfaces.

### Adjacences OSPF

| Liaison | Type de réseau OSPF | Area | État |
|---|---|---|---|
| SW-CORE ↔ SW-DC1 | Broadcast | 0 | FULL |
| SW-CORE ↔ SW-DC2 | Broadcast | 0 | FULL |
| SW-DC1 ↔ SW-DC2 | Point-to-Point | 0 | FULL |

### Interopérabilité Cisco / Grandstream

Lors du déploiement initial, les adjacences OSPF entre les équipements Cisco et Grandstream restaient bloquées aux états EXSTART/EXCHANGE en mode Point-to-Point.

L'investigation a impliqué des captures Wireshark, l'analyse des paquets Database Description (DBD), l'étude de la RFC 2328 et des échanges avec le support technique Grandstream.

Le passage en mode Broadcast a permis d'établir des adjacences stables à l'état FULL. L'équipe de développement Grandstream a également confirmé qu'un ajustement de compatibilité serait intégré dans une future version du firmware.

**Rapport d'investigation complet**

[OSPF Adjacency Stuck in EXSTART/EXCHANGE — Cisco Catalyst 3850 & Grandstream GWN7822P](../../../Troubleshooting/OSPF/README.md)

### Route par défaut et connectivité Internet

SW-CORE assure l'interconnexion avec pfSense à travers une agrégation de liens LACP et le VLAN 50 de transit.

Il annonce une route par défaut `0.0.0.0/0` dans le domaine OSPF sous la forme d'une route externe de type 2 (`O*E2`).

pfSense reste extérieur au domaine OSPF et utilise des routes statiques pour joindre les réseaux concernés du laboratoire Cisco via SW-CORE.

Une route statique flottante est également configurée sur chaque Catalyst 3850 avec une distance administrative de 120. Elle permet de conserver une route par défaut en cas de disparition de l'annonce OSPF, sous réserve que le next hop reste accessible.

---

## 🔐 Sécurité et administration

| Mécanisme | Implémentation |
|---|---|
| Segmentation réseau | VLAN distincts par groupe d'utilisateurs |
| SSH | Administration distante chiffrée |
| ACL de management | Restriction des accès administratifs |
| Loopback Management | Interfaces dédiées à l'administration des équipements de distribution |
| OSPF Passive Interfaces | Absence d'adjacences sur les réseaux utilisateurs |
| Port Security | Sticky MAC et mode de violation Restrict |
| BPDU Guard | Protection des ports d'accès |
| PortFast | Activation sur les interfaces éligibles |
| DTP Hardening | Désactivation de la négociation dynamique sur les ports concernés |
| Native VLAN Hardening | Utilisation du VLAN 999 |
| Blackhole VLAN | Affectation des ports inutilisés au VLAN 999 |
| Administrative Shutdown | Désactivation administrative des ports inutilisés |
| NTP | Synchronisation temporelle des équipements |
| Firewall | Contrôle des flux traversant pfSense |

### Routage asymétrique

La mise en place de cette architecture a permis d'identifier un problème de routage asymétrique provoquant des déconnexions SSH intermittentes lors de l'administration des équipements Cisco.

L'analyse des captures Wireshark, des messages ICMP Redirect et des états TCP de pfSense a mis en évidence des chemins aller et retour différents.

La séparation du réseau de management et du réseau de transit, associée à l'utilisation des interfaces Loopback, a permis de rétablir un chemin symétrique et des sessions SSH stables.

**Rapport d'investigation complet**

[Asymmetric Routing — SSH Disconnections, ICMP Redirects & pfSense Stateful Firewall](../../../Troubleshooting/Asymmetric-Routing/README.md)

---

## 🧪 Validation et tests de basculement

### Optimisation des chemins OSPF

Lors du déploiement initial, le chemin sélectionné par OSPF pour atteindre la Loopback de SW-DC2 depuis SW-DC1 passait par le Grandstream.

Afin de privilégier la liaison directe entre les deux équipements de distribution, le coût OSPF a été ajusté manuellement à **90** sur les interfaces Gi1/0/24 des deux Catalyst 3850.

Un test de défaillance a ensuite été réalisé en désactivant administrativement cette interface sur SW-DC1 afin de vérifier la capacité d'OSPF à sélectionner un chemin alternatif.

**Source — SW-DC1**  
**Destination — 10.255.20.99/32 (Loopback0 de SW-DC2)**

### 1. Fonctionnement nominal

Lorsque la liaison directe est opérationnelle, SW-DC1 utilise le réseau 10.255.30.0/30 pour atteindre la Loopback de SW-DC2.

Le coût total de 91 correspond au coût de 90 configuré sur la liaison directe, auquel s'ajoute le coût de 1 de la Loopback distante.

**Table de routage — Chemin direct**

![OSPF Direct Route](Pictures/ROUTING_TABLE_OSPF_P2P_COST_90.webp)

**Traceroute — Chemin direct**

![OSPF Direct Traceroute](Pictures/COST_OSPF_P2P_90.webp)

### 2. Interruption de la liaison directe

Après la désactivation de l'interface Gi1/0/24, OSPF recalcule le chemin vers la Loopback distante et installe une route alternative via SW-CORE.

**Table de routage — Chemin alternatif**

![OSPF Alternate Route](Pictures/ROUTING_TABLE_OSPF_DEFAULT_COST.webp)

**Traceroute — Chemin alternatif**

![OSPF Alternate Traceroute](Pictures/INT_G24_DOWN_OSPF_REDIRECTION.webp)

### 3. Comparaison des résultats

| Paramètre | Liaison directe active | Liaison directe interrompue |
|---|---|---|
| Chemin | SW-DC1 → SW-DC2 | SW-DC1 → SW-CORE → SW-DC2 |
| Interface de sortie | Gi1/0/24 | Gi1/0/1 |
| Next Hop | 10.255.30.2 | 10.255.10.1 |
| Type de route | OSPF Intra-Area | OSPF Intra-Area |
| Distance administrative | 110 | 110 |
| Métrique OSPF | 91 | 102 |
| Nombre de sauts | 1 | 2 |

Les résultats confirment la sélection du chemin direct en fonctionnement nominal et le basculement vers un chemin alternatif via SW-CORE lors de la défaillance de la liaison inter-DC.

Dans les deux situations, la destination reste accessible grâce à une route OSPF spécifique vers la Loopback distante.

La route statique flottante n'intervient pas dans ce basculement.

---

## Limites de l'architecture

La topologie triangulaire assure une redondance des chemins de niveau 3 entre les équipements participant à OSPF.

Les principaux points de défaillance identifiés sont les suivants.

- Une seule liaison physique entre chaque switch d'accès et son équipement de distribution.
- Une passerelle unique pour chaque VLAN utilisateur.
- Une dépendance à SW-CORE pour la connectivité vers pfSense.
- Une dépendance à pfSense pour l'accès Internet.

Cette architecture permet d'expérimenter la sélection dynamique des chemins et la convergence OSPF dans un environnement physique multiconstructeur.