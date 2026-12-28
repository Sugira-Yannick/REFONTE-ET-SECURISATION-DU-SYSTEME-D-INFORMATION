![Refonte et sécurisation du système d'information](https://repository-images.githubusercontent.com/1160345155/bc2666a3-2f84-45cf-a32b-dfee3063af97)

# Refonte et sécurisation du système d'information

Audit puis refonte complète du SI d'une PME e-commerce fictive, **Ouzbek Global** : nouvelle architecture réseau, quinze serveurs, sauvegarde, supervision et rapport destiné à la direction.

**Rapport en ligne :** https://sugira-yannick.github.io/REFONTE-ET-SECURISATION-DU-SYSTEME-D-INFORMATION/

**Anatomy interactive :** https://sugira-yannick.github.io/REFONTE-ET-SECURISATION-DU-SYSTEME-D-INFORMATION/Refonte_SI_Anatomy.html
30 briques en 8 zones, 8 trajets simulés et des captures reconstituées, du pare-feu à la sauvegarde.

| | |
|---|---|
| Cadre | Projet de groupe AFCI, 4 administrateurs |
| Version | 2.0, 17 février 2026 |
| Évaluation | 19/20 |
| Référentiels | ANSSI, RGPD, ISO 27001 |

## Point de départ

Un réseau plat sans segmentation, un pare-feu absent ou minimal, aucun journal centralisé. L'objectif était de livrer un SI segmenté, administrable et auditable sans changer de matériel d'hyperviseur (VMware Workstation, donc pas de VLAN).

![Architecture initiale](Images/architecture_initiale.PNG)

## Architecture cible

Un pare-feu OPNsense route et filtre quatre zones de niveau 3 :

```text
            Internet
               │
         ┌─────┴─────┐
         │  OPNsense │
         └─┬───┬───┬─┘
   WAN     │   │   │
192.168.255.0/24   │   └── DMZ  172.16.11.32/28   Postfix, Apache TLS 1.3
               │   └────── SRV  172.16.11.0/27    AD, DHCP, MariaDB, Nextcloud, GLPI, supervision
               └────────── LAN  172.16.10.0/24    postes utilisateurs
```

![Architecture cible](Images/Architecture-Cible.png)

## Services déployés

| Domaine | Brique | Détail |
|---|---|---|
| Identité | Active Directory sur Windows Server 2025 | contrôleur principal + ADC sur site secondaire, DNS intégré |
| Adressage | Kea DHCP | 172.16.11.2 |
| Données | MariaDB | bases dédiées par application |
| Collaboratif | Nextcloud, GLPI | stockage interne, gestion de parc et tickets |
| Messagerie | Postfix (DMZ) + Dovecot | accès base via tunnel SSH |
| Web | Apache | TLS 1.3 uniquement |
| Accès admin | Apache Guacamole | bastion unique, plus aucun RDP/SSH direct |
| Supervision | Prometheus, Grafana, ELK | métriques et journaux centralisés |
| Sauvegarde | Veeam | règle 3-2-1-1-0, dépôt durci immuable |
| Extensions | XiVO, contrôleur Wi-Fi | téléphonie IP et sans-fil |

La matrice de flux LAN / SRV / DMZ / WAN est détaillée dans le rapport : tout est refusé par défaut, chaque ouverture est justifiée.

## Quelques preuves

| | |
|---|---|
| ![Règles OPNsense](Images/regles_opnsense.PNG) | ![Bastion Guacamole](Images/page_connexion_guacamole.PNG) |
| Règles de filtrage OPNsense | Bastion Guacamole |
| ![Grafana](Images/dashboard_grafana_metriques.PNG) | ![Veeam](Images/console_veejam.PNG) |
| Supervision Grafana | Console Veeam |

## Projets liés

Chaque brique a son propre dossier technique :

- [Active Directory et services métiers](https://github.com/Sugira-Yannick/Infrastructure-Active-Directory-Services-Metiers)
- [Messagerie d'entreprise](https://github.com/Sugira-Yannick/Plateforme-de-Messagerie-Entreprise)
- [Base de données centralisée](https://github.com/Sugira-Yannick/Plateforme-de-Base-de-Donnees-Centralisee)
- [Supervision centralisée](https://github.com/Sugira-Yannick/Plateforme-de-Supervision-Centralisee)

## Contenu du dépôt

```text
index.html                rapport complet (version direction)
Refonte_SI_Anatomy.html   Anatomy interactive du SI
Images/                   schémas d'architecture et captures de validation
```

## Licence

Documentation sous licence [CC BY-NC-SA 4.0](LICENSE).
