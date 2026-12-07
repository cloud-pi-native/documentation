# Groupes Keycloak et GitLab

Ce document décrit comment la Console propage les **groupes Keycloak** en **niveaux d'accès GitLab** (membres du groupe du projet), et quels droits en résultent.

---

## Vue par rôle

Ce que chaque rôle Console obtient réellement dans GitLab. `<slug>` est l'identifiant technique du projet : `/mon-projet/console/devops` désigne ainsi le rôle DevOps du projet `mon-projet` :

| Rôle Console          | Groupe Keycloak             | Accès obtenu dans GitLab     |
| --------------------- | --------------------------- | ---------------------------- |
| Propriétaire projet  | —                           | **Owner** sur le groupe      |
| Administrateur projet | `/<slug>/console/admin`     | **Maintainer** sur le groupe |
| DevOps                | `/<slug>/console/devops`    | **Maintainer** sur le groupe |
| Développeur           | `/<slug>/console/developer` | **Developer** sur le groupe  |
| Lecture seule         | `/<slug>/console/readonly`  | **Reporter** sur le groupe   |
| Security              | `/<slug>/console/security`  | **Reporter** sur le groupe   |
| Admin plateforme      | `/console/admin`            | **Admin GitLab** (administration de toute l'instance) |
| Audit plateforme      | `/console/readonly`, `/console/security` | **Auditeur GitLab** (audit de toute l'instance) |

Sens des niveaux GitLab : **Owner**, contrôle total du groupe (membres, paramètres) ; **Maintainer**, gestion du groupe et des dépôts (branches protégées, paramètres) sans transfert de propriété ; **Developer**, contribution au code (branches, merge requests) ; **Reporter**, consultation du code et issues/merge requests sans écriture. Les flags d'instance (`admin`, `auditor`) s'appliquent à toute l'instance GitLab et ne se limitent pas au groupe du projet.

---

## 1. Authentification : GitLab via OIDC Keycloak

- GitLab est fédéré au fournisseur OIDC Keycloak ; les utilisateurs se connectent sans mot de passe local.
- La Console approvisionne, pour chaque projet, le **groupe GitLab** et y ajoute les membres avec un niveau d'accès (Owner / Maintainer / Developer / Reporter / Guest).

---

## 2. Règles d'attribution

- **Propriétaire du projet** : **Owner** (toujours le niveau le plus élevé, indépendamment des rôles).
- **Cumul des rôles** : en cas de rôles multiples, le **niveau le plus élevé** l'emporte.
- **Rôle sans groupe OIDC reconnu** : le membre reçoit **Guest** (accès minimal au groupe).
- **Rôles plateforme** : les membres d'`/console/admin` reçoivent le flag GitLab **admin** (administration de toute l'instance) ; les membres des groupes d'audit (`/console/readonly`, `/console/security`) reçoivent le flag **auditor** (audit de toute l'instance).
- Cette correspondance peut être adaptée via la configuration du plugin GitLab (`projectMaintainerGroupPathSuffix`, `projectDeveloperGroupPathSuffix`, `projectReporterGroupPathSuffix`, `adminGroupPath`, `auditorGroupPath`).

---

## 3. Points d'attention

- **Gérez les membres depuis la Console, pas dans GitLab.** À chaque synchronisation, la Console réapplique la liste des membres et leurs droits : une personne ajoutée uniquement dans GitLab est retirée du groupe du projet et les changements manuels de droits sont remplacés par ceux définis dans la Console — un retrait du groupe, pas une suppression de compte. Ce retrait n'intervient que si la purge des membres orphelins est explicitement activée pour le projet ; sinon, la Console signale le membre dans ses journaux sans le retirer.
- Les dépôts `infra-apps` et `mirror` sont des dépôts techniques Console, jamais des cibles de mirroring.

---

## 4. Qui gère quoi ?

| Élément                            | Géré par                  |
| ---------------------------------- | ------------------------- |
| Identité OIDC / groupes Keycloak   | **Keycloak**              |
| Groupes GitLab, membres & niveaux  | **Console** (automatique) |
| Application des droits             | **GitLab**                |

---
