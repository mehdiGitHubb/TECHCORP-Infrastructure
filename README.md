# TECHCORP – Infrastructure informatique d'entreprise

## Présentation du projet

TECHCORP est un projet pratique de conception et de déploiement d'une infrastructure informatique virtualisée, reproduisant l'environnement d'une petite entreprise.

L'objectif est de mettre en place une architecture réseau sécurisée, une gestion centralisée des utilisateurs et des postes de travail, ainsi qu'une solution de supervision permettant de surveiller les équipements et les services informatiques.

## Architecture technique

L'infrastructure repose sur plusieurs machines virtuelles déployées avec VirtualBox.

- **OPNsense** : pare-feu, routage et segmentation réseau.
- **Windows Server** : Active Directory, DNS et gestion centralisée des utilisateurs.
- **Windows 11** : poste client intégré au domaine.
- **Ubuntu Server** : serveur Linux hébergeant Zabbix.
- **Zabbix 8.0** : supervision et surveillance de l'infrastructure.

## Réseau et sécurité

Le réseau comprend plusieurs segments correspondant aux différents services de l'entreprise :

| Service | VLAN | Réseau |
|---|---:|---|
| Direction | 10 | 192.168.110.0/24 |
| Ressources humaines | 20 | 192.168.120.0/24 |
| Informatique | 30 | 192.168.130.0/24 |
| Commercial | 40 | 192.168.140.0/24 |

La segmentation est assurée par OPNsense, avec une gestion du trafic inter-VLAN à travers des règles de pare-feu.

## Administration et supervision

- Déploiement d'un domaine Active Directory : `techcorp.local`.
- Organisation des utilisateurs et des groupes par service.
- Intégration d'un poste Windows 11 au domaine.
- Configuration des services réseau et DNS.
- Installation et configuration de Zabbix 8.0.
- Déploiement de l'agent Zabbix sur Windows Server.
- Vérification de la communication entre le serveur Zabbix et l'agent Windows.

## Résultats

Les tests réalisés ont permis de vérifier :
- Le fonctionnement de la segmentation réseau.
- La communication entre les équipements.
- L'intégration du poste client au domaine.
- La communication entre Zabbix Server et l'agent Windows.
- La remontée des données de supervision dans l'interface Zabbix.

## Technologies utilisées

VirtualBox · OPNsense · Windows Server · Active Directory · Windows 11 · Ubuntu Server · Zabbix 8.0 · DHCP · DNS · VLAN · TCP/IP

## Documentation du projet

Le portfolio PDF présente l'architecture, les configurations réalisées, les technologies utilisées et les résultats des tests.

## Captures d'écran

### 1. Environnement virtualisé – VirtualBox

![Architecture VirtualBox](docs/architecture-virtualbox.png)

### 2. Pare-feu et segmentation réseau – OPNsense

![Tableau de bord OPNsense](docs/opnsense-dashboard.png)

### 3. Gestion centralisée – Active Directory

![Structure Active Directory](docs/active-directory-structure.png)

**[Consulter le portfolio complet (PDF)](docs/TECHCORP_Portfolio_FR.pdf)**

---

Projet personnel de laboratoire – Infrastructure informatique et administration systèmes et réseaux.
