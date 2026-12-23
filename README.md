<p align="center">
  <img src="diagrams/logo-root-weiler.png" alt="Logo Root-Weiler" width="220" />
</p>

# Projet Root-Weiler — Infrastructure & Sécurité (Préparation AIS)

Projet fil rouge mené en équipe dans le cadre de la formation **Cybersécurité Fullstack** / préparation **AIS (Administrateur d'Infrastructures Sécurisées)**, du **01/12/2026 au 14/12/2026** (projet validé et félicité par le jury).

> **Présentation orale (Demo Day) :** [Consulter la présentation (PDF)](doc.présentation/DemoDay_groupe3.pdf) — *synthèse de l'architecture, des choix techniques, des retours d'audit et des perspectives d'évolution.*

---

## Contexte

## Contexte & L'entreprise fictive

**Root-Weiler** est une **clinique vétérinaire fictive** basée à **Breuschwickersheim (Alsace)**, imaginée comme cas concret pour concevoir, déployer, sécuriser et auditer un système d'information complet de PME (du **01/12/2026 au 14/12/2026**).

### L'activité & les locaux de la clinique
* **1 espace d'accueil** (gestion des clients, rendez-vous et facturation)
* **2 salles d'examen** et **1 salle d'imagerie**
* **1 salle d'opération**
* **1 service de vétérinaire à domicile** (accès distant sécurisé par VPN)
* **1 site web client** (vitrine et prise de rendez-vous en ligne)

### Les enjeux métier & sécurité
Comme toute structure manipulant des dossiers médicaux, des images et des données personnelles clients, la clinique avait besoin d'une infrastructure :
* **Cloisonnée** : séparer strictement le site web public (DMZ), les serveurs internes, les postes employés et les salles opérationnelles.
* **Sécurisée & conforme** : appliquer le moindre privilège par métier (*vétérinaires, accueil, auxiliaires, stagiaires*) pour protéger la confidentialité des données.
* **Résiliente** : garantir la disponibilité et la récupération des données grâce à une stratégie de sauvegarde **3-2-1**.
* **Supervisée & auditée** : détecter les anomalies réseau/système et corriger les vulnérabilités identifiées lors d'un pentest croisé.

Conception, déploiement, sécurisation et audit (pentest croisé) du système d'information du cabinet vétérinaire fictif **Root-Weiler** (`rootweiler.local`, Breuschwickersheim) : segmentation réseau, gestion centralisée des identités et des droits, stockage sécurisé, sauvegarde 3-2-1, application web/base de données et supervision.

---

## Équipe & Organisation (Méthodologie Agile)

Le projet a été réalisé au sein du **Groupe 3** avec une répartition claire des rôles selon les compétences de chacun et une entraide transversale sur les points critiques :

| Membre | Rôle & Responsabilités principales |
| :--- | :--- |
| **Vincent Depeyre** | Réseau, firewall `pfSense`, site web (front/back/API), SIEM Wazuh, durcissement |
| **Davy Burck** | Réseau (`SW-Core`, `pfSense`), Active Directory (`SRV-AD`), serveur de fichiers (`SRV-NAS`), sauvegardes (`SRV-BACKUP`), durcissement |
| **Marc Dallet** | Réseau (`pfSense`), IDS Suricata, SIEM Wazuh, VPN mobile |
| **Julie Roux** | Base de données (`SRV-DB`), animation du Kanban Notion, tests applicatifs, conformité/régulations |

### Pilotage quotidien & pratiques Agile
* **Kanban partagé (Notion)** : suivi des tâches, assignation, priorisation des tâches bloquantes et visibilité continue de l'avancement.
* **3 rituels quotidiens** :
  * **09h30** : répartition des tâches de la journée en fonction de l'avancement de la veille.
  * **14h00** : point d'avancement et résolution collégiale des blocages.
  * **17h30** : bilan de fin de journée et sauvegarde quotidienne de la maquette.
* **Découpage par jalons & Definition of Done** : 5 phases (*Cadrage & Architecture → Déploiement Infrastructure → Durcissement & Supervision → Pentest croisé & Remédiations → Consolidation & Demo Day*). Une tâche n'est passée en *Done* qu'après validation fonctionnelle, capture d'écran de preuve et documentation associée.

---

## Périmètre & Architecture

![Architecture globale GNS3 Root-Weiler](diagrams/Infra-GNS3.png)

> **Documentation technique complète :** [Consulter le dossier d'infrastructure (PDF)](doc.infra/Infrastructure%20Deploy_groupe3.pdf)

### Conformité aux exigences techniques minimales
* **Serveur Web (`SRV-SITEWEB`)** : application web (front/back/API) en DMZ avec reverse proxy Nginx, gestion de session sécurisée et protections applicatives.
* **Base de données (`SRV-DB`)** : bases PostgreSQL cloisonnées (`WebDB`, `VetDB`, `Fournisseurs`), accès définis par rôle et flux encadrés depuis la zone web.
* **Serveur de fichiers (`SRV-NAS`)** : espaces séparés par activité (dossiers médicaux/imagerie, administration/facturation, partage commun), droits liés aux groupes AD, signature SMB et montage automatisé via GPO.
* **Active Directory (`SRV-AD` / `rootweiler.local`)** : gestion centralisée des identités, postes, serveurs et groupes métiers selon le moindre privilège, avec GPO de durcissement (verrouillage automatique, restriction admin local, blocage USB, signature SMB).
* **Sauvegarde & supervision (`SRV-BACKUP`, Wazuh, Suricata)** : stratégie de sauvegarde type **3-2-1** (collecte *Pull* `rsync`/SSH, déduplication et chiffrement avec BorgBackup, rétention `7j / 4 sem. / 6 mois`, réplication hors site avec `rclone`), détection/blocage réseau (IDS/IPS Suricata) et supervision centralisée des hôtes et journaux (Wazuh).
* **Sécurité réseau & accès** : segmentation par VLANs (`10` Admin, `20` Serveurs internes, `30` DMZ, `40` Postes employés, `50` Postes salles op.), filtrage/NAT via pare-feu `pfSense` et accès distant sécurisé par VPN.

---

## Audit, Remédiations & Réactivité

> **Rapport de remédiation :** [Consulter le dossier Remédiation & Durcissement AD (PDF)](doc.remédiation/Remédiation%20%26%20Durcissement%20AD.pdf)

### Mesures correctives appliquées suite au pentest
* **Critique (24–48h) — Compte `pentest01`** : retrait du groupe `Domain Admins` et désactivation immédiate du compte.
* **Élevée (< 1 semaine) — Sécurité LDAP (389)** : signature LDAP obligatoire et activation du Channel Binding via GPO.
* **Élevée (< 1 semaine) — Politique de mots de passe AD** : longueur minimale relevée à 12 caractères.

### Réactivité face aux imprévus
* **Surcharge ressources de la maquette GNS3** : arbitrage collectif en point de 14h00 pour mutualiser l'image OS sur `PC-ACCUEIL` (avec GPO client restrictives documentées).
* **Indisponibilité temporaire de l'agent Kali pendant le pentest (09/12)** : alerte rapide et restauration de l'agent GreyBox pour maintenir l'audit croisé.

---

## Structure du dépôt

```text
Root-Weiler-Projet-Infra/
├── README.md
├── diagrams/
│   ├── Infra-GNS3.png
│   └── logo-root-weiler.png
├── doc.infra/
│   └── Infrastructure Deploy_groupe3.pdf
├── doc.présentation/
│   └── DemoDay_groupe3.pdf
└── doc.remédiation/
    └── Remédiation & Durcissement AD.pdf
