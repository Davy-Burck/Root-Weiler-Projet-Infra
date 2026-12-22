<p align="center">
  <img src="diagrams/logo-root-weiler.png" alt="Logo Root-Weiler" width="220" />
</p>

# Projet Root-Weiler — Infrastructure & Sécurité (Préparation AIS)

Projet fil rouge mené en équipe dans le cadre de la formation **Cybersécurité Fullstack** / préparation **AIS (Administrateur d'Infrastructures Sécurisées)**, du **01/12/2026 au 14/12/2026** (projet validé et félicité par le jury).

> **Présentation orale (Demo Day) :** [Consulter la présentation (PDF)](docs/DemoDay_groupe3.pdf) | [Télécharger les slides (PPTX)](docs/DemoDay_groupe3.pptx)

---

## Contexte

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

![Architecture globale GNS3 Root-Weiler](diagrams/Infra-GNS3.jpg)

### Conformité aux exigences techniques minimales
* **Serveur Web (`SRV-SITEWEB`)** : application web (front/back/API) en DMZ avec reverse proxy, gestion de session et protections applicatives.
* **Base de données (`SRV-DB`)** : bases PostgreSQL cloisonnées, accès définis par rôle et flux encadrés depuis la zone web.
* **Serveur de fichiers (`SRV-NAS`)** : espaces séparés par activité (dossiers médicaux/imagerie, administration/facturation, partage commun), droits liés aux groupes AD, signature SMB et montage automatisé via GPO.
* **Active Directory (`SRV-AD` / `rootweiler.local`)** : gestion centralisée des identités, postes, serveurs et groupes métiers selon le moindre privilège, avec GPO de durcissement (verrouillage automatique, restriction admin local, blocage USB, signature SMB).
* **Sauvegarde & supervision (`SRV-BACKUP`, Wazuh, Suricata)** : stratégie de sauvegarde type **3-2-1** (collecte *Pull* `rsync`/SSH, déduplication et chiffrement avec BorgBackup, rétention `7j / 4 sem. / 6 mois`, réplication hors site), détection/blocage réseau (IDS/IPS Suricata) et supervision centralisée des hôtes et journaux (Wazuh).
* **Sécurité réseau & accès** : segmentation par VLANs, filtrage/NAT via pare-feu `pfSense` et accès distant sécurisé par VPN.

### Réactivité face aux imprévus
* **Surcharge ressources de la maquette GNS3** : arbitrage collectif en point de 14h00 pour mutualiser l'image OS sur `PC-ACCUEIL` (avec GPO client restrictives documentées).
* **Indisponibilité temporaire de l'agent Kali pendant le pentest (09/12)** : alerte rapide et restauration de l'agent GreyBox pour maintenir l'audit croisé.
* **Compte de test `pentest01` laissé dans `Domain Admins`** : remédiation immédiate dès la remise du rapport (retrait de `Domain Admins`, désactivation du compte, signature LDAP / Channel Binding et mots de passe à 12 caractères).

---

## Livrables & Structure du dépôt

Le dépôt organise les principaux livrables du projet (adaptez les noms de fichiers exacts selon vos exports finaux) :

```text
root-weiler-infra/
├── README.md
├── docs/
│   ├── specs-et-conformite/        # Spécification technique, conformité, veille technologique (EN)
│   ├── gestion-de-projet/          # Project management file, planning, Kanban
│   ├── pentest-et-remediations/    # Rapport de pentest croisé et remédiations appliquées
│   └── presentation-demoday/       # DemoDay_groupe3.pptx / DemoDay_groupe3.pdf
└── diagrams/
    ├── logo-root-weiler.png
    ├── Infra-GNS3.jpg
    └── ...                         # Schémas techniques et captures d'écran validées
