# Groupes Keycloak et Harbor

Ce document décrit comment la Console propage les **groupes Keycloak** en **rôles Harbor** (membres d'un projet Harbor), et quels droits en résultent.

## Vue par rôle

Ce que chaque rôle Console obtient réellement dans Harbor. Les chemins `/console/<rôle>` sont **réservés à l'administration plateforme** et distincts des rôles projet `/<slug>/console/<rôle>` :

| Rôle Console          | Groupe Keycloak   | Accès obtenu dans Harbor                                |
| --------------------- | --------------------------- | ------------------------------------------------------- |
| Admin plateforme      | `/console/admin`            | **Admin** sur tous les projets Harbor                   |
| Administrateur projet | `/<slug>/console/admin`     | **Project Admin** sur le projet (administration, push/pull d'images) |
| DevOps                | `/<slug>/console/devops`    | **Maintainer** sur le projet (push/pull d'images)       |
| Développeur           | `/<slug>/console/developer` | **Developer** sur le projet (push/pull d'images)        |
| Lecture seule         | `/<slug>/console/readonly`    | **Guest** sur le projet (lecture)                       |
| Lecture seule         | `/console/readonly`           | **Guest** sur **tous** les projets (lecture transverse) |
| Security              | `/<slug>/console/security`  | **Guest** sur le projet (lecture)                       |
| Security              | `/console/security`         | **Guest** sur **tous** les projets (lecture transverse) |
| Guest                 | —                           | Aucun accès                                             |

> Dans la console, le rôle lié au groupe `readonly` s'appelle **Lecture seule**.

## 1. Authentification : Harbor via OIDC Keycloak

- Harbor est fédéré au fournisseur OIDC Keycloak ; les utilisateurs se connectent sans mot de passe local.
- La Console approvisionne, pour chaque projet, le **projet Harbor** et y ajoute les groupes Keycloak comme **membres** avec un rôle (Project Admin / Maintainer / Developer / Guest).

## 2. Groupes Keycloak et rôle Harbor résultant

La Console mappe chaque groupe OIDC vers un **rôle Harbor** et une **portée** (projet ou global).

| Groupe Keycloak          | Rôle Harbor        | Portée                    |
| ---------------------------------- | ------------------ | ------------------------- |
| `/console/admin`                   | **Admin**          | Tous projets              |
| `/console/security`                | **Guest**          | Tous projets (plateforme) |
| `/console/readonly`                  | **Guest**          | Tous projets (plateforme) |
| `/<slug>/console/admin`            | **Project Admin**  | Projet `<name>`           |
| `/<slug>/console/devops`           | **Maintainer**     | Projet `<name>`           |
| `/<slug>/console/developer`        | **Developer**      | Projet `<name>`           |
| `/<slug>/console/security`         | **Guest**          | Projet `<name>`           |
| `/<slug>/console/readonly`           | **Guest**          | Projet `<name>`           |

> Le groupe racine du projet (`/<slug>`) est ajouté en tant que membre avec un niveau **Limited Guest** (lecture seule : pull d'images sans administration) pour l'ensemble de ses membres.

## 3. Points d'attention

- **Les rôles `admin`, `devops` et `developer` poussent des images** (respectivement Project Admin, Maintainer et Developer dans Harbor). Les rôles `security` et `readonly` sont en **Guest** (pull/lecture uniquement).
- **Groupes `security`/`readonly` = Guest transverse.** Ils sont ajoutés en Guest sur **tous** les projets Harbor (portée plateforme), ce qui donne une lecture globale des registres.

## 4. Qui gère quoi ?

| Élément                          | Géré par                  |
| -------------------------------- | ------------------------- |
| Identité OIDC / groupes Keycloak | **Keycloak**              |
| Projets Harbor, membres & rôles  | **Console** (automatique) |
| Application des droits           | **Harbor**                |
