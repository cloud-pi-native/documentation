# Utilisateur, groupe et droits SonarQube

Ce document décrit le **modèle d'accès** mis en place dans SonarQube pour chaque projet DSO : qui accède à l'analyse, avec quelles permissions, et comment les rôles sont synchronisés depuis les groupes Keycloak.

> **Version de SonarQube.** La chaîne passe de SonarQube 24.12 à la Community Build 26.10 ([Console #3102](https://github.com/cloud-pi-native/console/issues/3102)). Depuis 26.7, la permission `securityhotspotadmin` est dépréciée avec les Security Hotspots et n'est plus accordée aux nouveaux projets. Les projets créés avant la montée de version **conservent leurs droits historiques** ; les tableaux ci-dessous décrivent le comportement après migration.

## Vue par rôle

Ce que chaque rôle Console obtient réellement dans SonarQube. Les chemins `/console/<rôle>` sont **réservés à l'administration plateforme** et distincts des rôles projet `/<slug>/console/<rôle>` :

| Rôle Console          | Groupe Keycloak                     | Accès obtenu dans SonarQube                                                  |
| --------------------- | ---------------------------------- | ---------------------------------------------------------------------------- |
| Admin plateforme      | `/console/admin`                   | Administer System + profils/gates + création de projets + scan (global)      |
| Administrateur projet | `/<slug>/console/admin`            | Admin du projet + scan, codeviewer, issueadmin                               |
| DevOps                | `/<slug>/console/devops`           | scan + user + codeviewer + issueadmin                                        |
| Développeur           | `/<slug>/console/developer`        | identique DevOps (mêmes permissions projet)                                  |
| Lecture seule         | `/<slug>/console/reader`           | user + codeviewer (projet, visualisation)                                    |
| Lecture seule         | `/console/reader`                  | user + codeviewer (tous projets, visualisation)                              |
| Security              | `/<slug>/console/security`         | identique DevOps (mêmes permissions projet)                                  |
| Security              | `/console/security`                | identique DevOps (tous projets)                                              |
| Guest                 | —                                  | Aucun accès                                                                  |

## 1. Authentification : SonarQube via OIDC Keycloak

- Les utilisateurs se connectent à SonarQube via **OIDC** (Keycloak). Aucun compte/mot de passe local à gérer.
- La Console approvisionne, pour chaque projet, un **groupe Sonar** et lui applique un **modèle de permissions** (permission template) déduit des groupes OIDC.

## 2. Groupes Keycloak et permissions SonarQube

La Console mappe chaque groupe OIDC vers un ensemble de **permissions projet SonarQube**.

| Groupe Keycloak                        | Permissions SonarQube (projet)                                                                                           |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `/console/admin`                       | `admin`, `profileadmin`, `gateadmin`, `scan`, `provisioning` (permissions globales)                                       |
| `/console/security`, `/console/reader` | Appliquent les groupes `/<slug>/console/security` / `/<slug>/console/reader` sur chaque projet                           |
| `/<slug>/console/admin`                | `admin`, `scan`, `user`, `codeviewer`, `issueadmin`                                                                      |
| `/<slug>/console/devops`               | `scan`, `user`, `codeviewer`, `issueadmin`                                                                               |
| `/<slug>/console/developer`            | `scan`, `user`, `codeviewer`, `issueadmin`                                                                               |
| `/<slug>/console/security`             | `scan`, `user`, `codeviewer`, `issueadmin`                                                                               |
| `/<slug>/console/reader`               | `user`, `codeviewer`                                                                                                     |

> **Égalité devops = developer = security.** Sur un projet, les trois rôles `devops`, `developer` et `security` reçoivent **exactement les mêmes permissions** (`scan`, `user`, `codeviewer`, `issueadmin`). Seul `admin` ajoute `admin`. `reader` se limite à `user` + `codeviewer`.

## 3. Points d'attention

- **Developer et Security ne sont pas en lecture seule.** Contrairement à Vault, ils disposent de `scan` (exécution d'analyse) et de `issueadmin` (traitement des tickets de sécurité). La gestion des Security Hotspots, dépréciée à partir de SonarQube 26.7, n'est plus accordée aux nouveaux projets.

## 4. Qui gère quoi ?

| Élément                               | Géré par                  |
| ------------------------------------- | ------------------------- |
| Identité OIDC / groupes Keycloak      | **Keycloak**              |
| Groupes Sonar, permissions, templates | **Console** (automatique) |
| Application des droits                | **SonarQube**             |
