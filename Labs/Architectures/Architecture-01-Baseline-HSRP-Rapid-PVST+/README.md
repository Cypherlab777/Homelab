# 🏗️ Architecture 01 — Baseline HSRP / Rapid-PVST+

Cette première itération constitue l'architecture de référence de mon laboratoire Cisco.

Elle repose sur une architecture de type **Collapsed Core**, composée de deux switches Cisco Catalyst 3850 assurant les fonctions de cœur et de distribution, ainsi que de deux switches Cisco Catalyst 2960-X assurant les fonctions d'accès.

L'objectif est de concevoir une infrastructure réseau redondante, d'assurer la haute disponibilité des passerelles par défaut et de valider les mécanismes de basculement de couche 2 et de couche 3 sur des équipements physiques.

**Statut — Architecture implémentée, validée et sauvegardée.**

---

## ⭐ Points clés

- Segmentation réseau par VLAN et trunks IEEE 802.1Q.
- Routage inter-VLAN sur les Catalyst 3850.
- Redondance des passerelles par défaut avec HSRPv2.
- Suivi d'interfaces HSRP (Interface Tracking).
- Redondance physique des uplinks de la couche d'accès.
- Prévention des boucles avec Rapid-PVST+.
- Alignement des rôles HSRP et Spanning Tree.
- Répartition du trafic entre les switches de distribution.
- Validation des mécanismes de basculement automatique.

---

## Network Topology

![Cisco Baseline Network Topology](/../../../Diagrams/Baseline/cisco-baseline.png)

*Cisco collapsed-core architecture with HSRPv2 gateway redundancy,
Rapid-PVST+ root bridge alignment and redundant access-layer connectivity.*

### Équipements et documentation technique

| Équipement | Modèle | Fonction | Documentation |
|---|---|---|---|
| SW-CORE | Grandstream GWN7822P | Central switching and upstream connectivity | [README](Configs/Grandstream/SW-CORE/README.md) |
| SW-DC1 | Catalyst 3850 | Core / Distribution — Layer 3 | [SW-DC1](Configs/Cisco/SW-DC1/README.md) |
| SW-DC2 | Catalyst 3850 | Core / Distribution — Layer 3 | [SW-DC2](Configs/Cisco/SW-DC2/README.md) |
| SW-A1 | Catalyst 2960-X | Access Layer — Layer 2 | [SW-A1](Configs/Cisco/SW-A1/README.md) |
| SW-A2 | Catalyst 2960-X | Access Layer — Layer 2 | [SW-A2](Configs/Cisco/SW-A2/README.md) |

Chaque équipement dispose d'une documentation individuelle comprenant son plan d'adressage, ses paramètres de configuration, ses interfaces, ses mécanismes de sécurité, ses captures CLI et sa configuration expurgée des informations sensibles.

---

## 🌐 Segmentation réseau

| VLAN | Fonction | Sous-réseau | VIP HSRP |
|---|---|---|---|
| 50 | Transit | 192.168.50.0/24 | 192.168.50.254 |
| 99 | Management | 192.168.99.0/24 | — |
| 200 | Laboratoire Cisco | 192.168.200.0/24 | 192.168.200.1 |
| 210 | Laboratoire Cisco | 192.168.210.0/24 | 192.168.210.1 |
| 220 | Laboratoire Cisco | 192.168.220.0/24 | 192.168.220.1 |
| 230 | Laboratoire Cisco | 192.168.230.0/24 | 192.168.230.1 |
| 999 | Blackhole / Native VLAN | — | — |

- **Le VLAN 50** assure le transit entre la couche de distribution Cisco et pfSense.
- **Le VLAN 99** est dédié à l'administration des équipements réseau.
- **Les VLAN 200, 210, 220 et 230** constituent les réseaux du laboratoire Cisco et disposent chacun d'une passerelle virtuelle redondante.
- **Le VLAN 999** est utilisé comme VLAN natif dédié et pour l'isolation des ports inutilisés.

---

## 🔀 Routage et connectivité

- **Les Catalyst 3850** assurent le routage inter-VLAN au travers de leurs interfaces virtuelles SVI.
- **Les Catalyst 2960-X** assurent la commutation de couche 2 et la connectivité des équipements terminaux.
- **Le Grandstream GWN7822P** assure l'interconnexion de couche 2 entre l'infrastructure Cisco et pfSense.
- **pfSense** assure le filtrage, le NAT et la connectivité vers Internet.

Les deux switches de distribution disposent d'une route statique par défaut vers pfSense (`192.168.50.1`).

Pour le trafic retour, pfSense utilise l'adresse IP virtuelle HSRP du VLAN de transit (`192.168.50.254`) comme prochain saut vers les réseaux du laboratoire Cisco.

Cette configuration permet de conserver un prochain saut redondant indépendamment du switch de distribution assurant le rôle actif sur le VLAN de transit.

---

## 🛡️ Haute disponibilité et redondance

### Redondance physique

Chaque switch d'accès dispose de deux uplinks physiques indépendants vers la couche de distribution.

| Switch d'accès | Uplink 1 | Uplink 2 |
|---|---|---|
| SW-A1 | SW-DC1 | SW-DC2 |
| SW-A2 | SW-DC2 | SW-DC1 |

Cette conception permet de conserver un chemin alternatif en cas de perte d'un uplink vers la couche de distribution.

### Alignement HSRP et Rapid-PVST+

Les rôles HSRP et les priorités Spanning Tree sont répartis entre les deux switches de distribution afin d'optimiser les chemins de commutation vers les passerelles actives.

| VLAN | HSRP Active préféré | HSRP Standby | STP Root Primary | STP Root Secondary |
|---|---|---|---|---|
| 200 | SW-DC1 | SW-DC2 | SW-DC1 | SW-DC2 |
| 210 | SW-DC1 | SW-DC2 | SW-DC1 | SW-DC2 |
| 220 | SW-DC2 | SW-DC1 | SW-DC2 | SW-DC1 |
| 230 | SW-DC2 | SW-DC1 | SW-DC2 | SW-DC1 |

Cette répartition permet d'exploiter les deux switches de distribution en fonctionnement nominal, de répartir les rôles actifs et de limiter les passages inutiles entre les équipements de distribution.

### HSRP Interface Tracking

Le suivi d'interfaces permet d'adapter dynamiquement la priorité HSRP en fonction de la disponibilité des interfaces surveillées.

En cas de perte d'une interface amont surveillée, la diminution de la priorité HSRP permet de provoquer le basculement de la passerelle active vers le second switch de distribution lorsque les conditions d'élection sont réunies.

---

## 🧪 Vérifications et tests de validation

Les différents mécanismes de redondance ont été vérifiés en fonctionnement nominal et lors de défaillances simulées.

| Fonctionnalité | Résultat |
|---|---|
| Connectivité des quatre uplinks physiques | ✅ Validé |
| Routage inter-VLAN | ✅ Validé |
| Connectivité vers le réseau amont | ✅ Validé |
| Administration distante via SSH | ✅ Validé |
| Redondance des passerelles HSRP | ✅ Validé |
| HSRP Interface Tracking | ✅ Validé |
| Basculement de la couche d'accès | ✅ Validé |
| Convergence Rapid-PVST+ | ✅ Validé |
| Alignement HSRP et Rapid-PVST+ | ✅ Validé |

Les vérifications individuelles et les captures CLI sont disponibles dans la documentation de chaque équipement.

---

## 💡 Enseignements techniques

Cette première architecture m'a permis d'approfondir plusieurs concepts étudiés lors de ma préparation au CCNA et de les appliquer sur des équipements physiques.

- Interaction entre les mécanismes de redondance de couche 2 et de couche 3.
- Importance de l'alignement entre les passerelles HSRP actives et les Root Bridges Spanning Tree.
- Influence des priorités sur la sélection des chemins de commutation.
- Importance du suivi des interfaces amont dans une architecture redondante.
- Analyse et validation du comportement des équipements lors de défaillances physiques et logiques.

Les configurations de référence ont été sauvegardées via TFTP afin de permettre la restauration de cette architecture et la réutilisation des équipements pour d'autres scénarios de laboratoire.

---