# 🖧 Dikhil Services – Conception et configuration d'un réseau multisite

## 📌 Présentation du projet

Ce projet consiste à concevoir et à mettre en œuvre une infrastructure réseau multisite pour une entreprise fictive nommée **Dikhil Services**, à l'aide de Cisco Packet Tracer.

L'objectif est de mettre en pratique les compétences en administration des réseaux, en routage, en segmentation, en services réseau et en sécurisation des infrastructures informatiques.

L'architecture repose sur deux sites interconnectés par des équipements Cisco, avec une connexion vers un fournisseur d'accès Internet simulé.

## 🎯 Objectifs du projet

- Concevoir une architecture réseau multisite.
- Segmenter le réseau à l'aide des VLAN.
- Configurer le routage inter-VLAN.
- Mettre en place l'attribution automatique des adresses IP avec DHCP.
- Assurer la communication entre les différents sites avec OSPF.
- Configurer le NAT/PAT pour l'accès au réseau externe.
- Déployer les services DNS, WEB, NTP et FTP.
- Sécuriser l'administration des équipements avec SSH.
- Mettre en place des mécanismes de contrôle des accès réseau.
- Vérifier le fonctionnement de l'infrastructure à travers des tests.

## 🏗️ Architecture réseau

L'infrastructure comprend trois équipements de routage principaux :

| Équipement | Fonction |
|---|---|
| R1-SIEGE | Routeur principal du siège |
| R2-AGENCE | Routeur du site distant |
| R3-FAI | Routeur simulant le fournisseur d'accès Internet |
 
Les deux sites sont interconnectés à travers le réseau de transit `10.0.12.0/30`.

### Segmentation réseau

**Site du siège :**

| VLAN | Service | Réseau |
|---|---|---|
| VLAN 10 | Administration | 192.168.10.0/24 |
| VLAN 20 | Informatique | 192.168.20.0/24 |
| VLAN 30 | Ressources humaines | 192.168.30.0/24 |
| VLAN 40 | Serveurs | 192.168.40.0/24 |

**Site de l'agence :**

| VLAN | Service | Réseau |
|---|---|---|
| VLAN 50 | Finance | 192.168.50.0/24 |
| VLAN 60 | Support | 192.168.60.0/24 |
| VLAN 70 | Invités | 192.168.70.0/24 |

Chaque VLAN dispose de sa propre passerelle afin d'assurer la communication entre les différents réseaux selon les règles de routage configurées.

## ⚙️ Technologies et configurations utilisées

### 1. VLAN et routage inter-VLAN
- Création et configuration des VLAN.
- Segmentation logique des différents services.
- Configuration des sous-interfaces sur les routeurs.
- Mise en place des liaisons trunk.

### 2. Routage dynamique OSPF
- Configuration d'OSPF en area 0.
- Interconnexion du siège et de l'agence.
- Échange dynamique des routes entre les routeurs.
- Diffusion de la route par défaut vers le réseau distant.

### 3. DHCP
- Configuration des pools DHCP.
- Attribution automatique des adresses IP aux postes clients.
- Configuration du DHCP Relay sur le routeur de l'agence.

### 4. NAT/PAT
- Configuration du NAT avec surcharge (PAT).
- Traduction des adresses privées vers l'adresse publique.
- Vérification des traductions et des connexions externes.

### 5. Services réseau
Déploiement et configuration des services suivants :

- **DNS :** résolution des noms de domaine internes et externes simulés.
- **WEB :** hébergement d'un serveur web.
- **NTP :** synchronisation de l'heure des équipements.
- **FTP :** transfert de fichiers et gestion des permissions utilisateurs.

### 6. Sécurisation des équipements
- Activation de SSH version 2.
- Génération des clés RSA.
- Restriction de l'administration distante par ACL.
- Limitation de l'accès SSH aux réseaux autorisés.

## 🧪 Tests et vérifications

Les configurations ont été vérifiées à travers plusieurs tests pratiques :

- Attribution automatique des adresses IP par DHCP.
- Connectivité entre les différents VLAN.
- Communication entre le siège et l'agence.
- Vérification des voisins OSPF.
- Vérification de la table de routage.
- Résolution DNS.
- Accès aux services réseau.
- Vérification des traductions NAT/PAT.
- Connexion distante sécurisée par SSH.
- Vérification des permissions FTP.

## 🛠️ Environnement technique

| Outil / Technologie | Utilisation |
|---|---|
| Cisco Packet Tracer | Simulation et conception réseau |
| Routeurs Cisco | Routage et interconnexion |
| Commutateurs Cisco | Segmentation et commutation |
| VLAN | Segmentation réseau |
| OSPF | Routage dynamique |
| DHCP | Attribution automatique des IP |
| NAT/PAT | Traduction d'adresses |
| DNS, HTTP, NTP, FTP | Services réseau |
| SSH | Administration sécurisée |

## 📁 Contenu du dépôt

```text
Cisco-Multisite-Network-Project/
│
├── README.md
│
├── TP_DIKHIL_SERVICE.pkt
│
├── Documentation/
│   ├── Plan_Adressage.md
│   └── Configurations.md
│
└── Screenshots/
    ├── Topologie.png
    ├── OSPF.png
    ├── DHCP.png
    └── NAT.png
```

## 🎓 Compétences développées

Ce projet m'a permis de développer des compétences pratiques dans les domaines suivants :

- Administration des infrastructures réseau.
- Conception d'architectures réseau multisites.
- Routage et commutation.
- Segmentation et gestion des VLAN.
- Configuration des services réseau.
- Administration et sécurisation des équipements Cisco.
- Diagnostic et résolution des problèmes de connectivité.

## 📎 Fichier du projet

Le fichier de simulation Cisco Packet Tracer est disponible dans ce dépôt :

**`TP_DIKHIL_SERVICE.pkt`**

Logiciel nécessaire : [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer).

---

**Projet académique – Dikhil Services**

*Administration réseaux | Réseaux multisites | Routage 
