# Groupes Keycloak et GitLab

Ce document décrit comment la Console propage les **groupes Keycloak** en **niveaux d'accès GitLab** (membres du groupe du projet), et quels droits en résultent.

## Vue par rôle

Ce que chaque rôle Console obtient réellement dans GitLab :

| Rôle Console          | Groupe Keycloak             | Accès obtenu dans GitLab     |
| --------------------- | --------------------------- | ---------------------------- |
| Propriétaire projet  | —                           | **Owner** sur le groupe      |
| Administrateur projet | `/<slug>/console/admin`     | **Maintainer** sur le groupe |
| DevOps                | `/<slug>/console/devops`    | **Maintainer** sur le groupe |
| Développeur           | `/<slug>/console/developer` | **Developer** sur le groupe  |
| Lecture seule         | `/<slug>/console/readonly`  | **Reporter** sur le groupe   |
| Security              | `/<slug>/console/security`  | **Reporter** sur le groupe   |
| Admin plateforme      | `/console/admin`            | **Admin GitLab** (flag instance) |
| Audit plateforme      | `/console/readonly`, `/console/security` | **Auditeur GitLab** (flag auditor) |

## 1. Authentification : GitLab via OIDC Keycloak

- GitLab est fédéré au fournisseur OIDC Keycloak ; les utilisateurs se connectent sans mot de passe local.
- La Console approvisionne, pour chaque projet, le **groupe GitLab** et y ajoute les membres avec un niveau d'accès (Owner / Maintainer / Developer / Reporter / Guest).

## 2. Groupes Keycloak et niveau GitLab résultant

| Groupe Keycloak             | Niveau GitLab   |
| --------------------------- | --------------- |
| `/<slug>/console/admin`     | **Maintainer**  |
| `/<slug>/console/devops`    | **Maintainer**  |
| `/<slug>/console/developer` | **Developer**   |
| `/<slug>/console/readonly`  | **Reporter**    |
| `/<slug>/console/security`  | **Reporter**    |

- **Propriétaire du projet** : **Owner** (toujours le niveau le plus élevé, indépendamment des rôles).
- **Cumul des rôles** : en cas de rôles multiples, le **niveau le plus élevé** l'emporte.
- **Rôle sans groupe OIDC reconnu** : le membre reçoit **Guest** (accès minimal au groupe).
- **Rôles plateforme** : les membres d'`/console/admin` reçoivent le flag GitLab **admin** (administration de l'instance) ; les membres des groupes d'audit (`/console/readonly`, `/console/security`) reçoivent le flag **auditor** (lecture sur toute l'instance).
### Adaptation par configuration du plugin GitLab

| Clé                                  | Rôle                                    | Valeur par défaut                 |
| ------------------------------------ | --------------------------------------- | --------------------------------- |
| `projectMaintainerGroupPathSuffix`   | Suffixes OIDC donnant l'accès **Maintainer** | `/console/admin,/console/devops`  |
| `projectDeveloperGroupPathSuffix`    | Suffixe OIDC donnant l'accès **Developer**   | `/console/developer`              |
| `projectReporterGroupPathSuffix`     | Suffixes OIDC donnant l'accès **Reporter**   | `/console/readonly,/console/security` |
| `adminGroupPath`                     | Groupe OIDC donnant le flag **admin** GitLab | `/console/admin`               |
| `auditorGroupPath`                   | Groupes OIDC donnant le flag **auditor** GitLab | `/console/readonly,/console/security` |

## 3. Points d'attention

- **Provisionnement autoritaire.** La Console aligne systématiquement le niveau d'accès de chaque membre tracé : les modifications manuelles dans GitLab sont écrasées à la synchronisation. Les membres non tracés par la Console sont **supprimés** uniquement lorsque la purge est activée (config plugin `purge` = `enabled`) ; sinon ils sont seulement signalés dans les journaux.
- Les dépôts `infra-apps` et `mirror` sont des dépôts techniques Console, jamais des cibles de mirroring.

## 4. Qui gère quoi ?

| Élément                            | Géré par                  |
| ---------------------------------- | ------------------------- |
| Identité OIDC / groupes Keycloak   | **Keycloak**              |
| Groupes GitLab, membres & niveaux  | **Console** (automatique) |
| Application des droits             | **GitLab**                |

## 5. Obtenir le rôle Maintainer

Depuis la version **9.29.0** de la Console, le niveau **Maintainer** dans GitLab s'obtient uniquement en ayant, dans la Console, le rôle **Administrateur** ou **DevOps** sur le projet (voir [Rôles](/guide/roles)) :

1. Demandez à un Administrateur du projet de vous attribuer le rôle **DevOps** dans la Console (onglet « Equipe », voir [Gestion des équipes](/guide/team)).
2. Si le niveau n'est pas appliqué immédiatement, utilisez le bouton *Reprovisionner le projet* (voir [Gestion des projets](/guide/projects-management)), puis reconnectez-vous à GitLab.

Ce droit est conservé aux synchronisations suivantes, contrairement à un droit posé à la main dans GitLab (voir point 3).

::: warning Versions antérieures à 9.29.0
Avant cette version, les rôles de la Console n'étaient pas tous traduits en niveaux GitLab. Le niveau **Maintainer** était donné manuellement par l'équipe de support, sur demande (ticket de type « Droit Maintainer », avec l'e-mail de la personne et l'identifiant numérique du **groupe GitLab** du projet, visible dans le menu « ⋮ » de la page du groupe). Ces droits manuels pouvaient être perdus lors d'un reprovisionnement. Si vous êtes sur une version antérieure, contactez le support.
:::
