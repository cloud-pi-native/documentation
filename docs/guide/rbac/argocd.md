# Groupes Keycloak et ArgoCD

Ce document décrit comment les **groupes Keycloak** se traduisent en **permissions ArgoCD** (politiques RBAC), et quels droits en résultent sur les applications, projets, dépôts et clusters ArgoCD.

> ⚠️ Les permissions décrites ici sont susceptibles d'être affinées au niveau des ressources (actions sur les objets Kubernetes gérés par les applications).

## Vue par rôle

Ce que chaque rôle Console obtient réellement dans ArgoCD. Les chemins `/console/<rôle>` sont **réservés à l'administration plateforme** et distincts des rôles projet `/<slug>/console/<rôle>` :

| Rôle Console          | Groupe Keycloak             | Accès obtenu dans ArgoCD                                                                                  |
| --------------------- | --------------------------- | --------------------------------------------------------------------------------------------------------- |
| Admin plateforme      | `/admin`, `/console/admin`  | **Admin global** : toutes actions sur toutes les ressources ArgoCD                                        |
| Administrateur projet | `/<slug>/console/admin`     | Lire, synchroniser, modifier et supprimer les applications du projet ; modifier le projet ArgoCD          |
| DevOps                | `/<slug>/console/devops`    | Lire, synchroniser et modifier les applications du projet ; supprimer des ressources (pas l'application)  |
| Développeur           | `/<slug>/console/developer` | Lire, synchroniser et modifier les applications du projet ; supprimer des ressources (pas l'application)  |
| Security              | `/<slug>/console/security`  | Lecture des applications et du projet ; lecture des dépôts et clusters                                    |
| Lecture seule         | `/<slug>/console/readonly`    | Lecture des applications et du projet uniquement                                                          |
| Security              | `/console/security`         | Lecture de **toutes** les applications, projets, dépôts, clusters et comptes (audit transverse)           |
| Lecture seule         | `/console/readonly`           | Lecture de **toutes** les applications, projets, dépôts et clusters                                       |
| Guest                 | —                           | Aucun accès                                                                                               |

> Dans la console, le rôle lié au groupe `readonly` s'appelle **Lecture seule**.

## 1. Authentification : ArgoCD via OIDC Keycloak

- ArgoCD est fédéré au fournisseur OIDC Keycloak ; les utilisateurs se connectent sans compte local.
- Les groupes Keycloak de l'utilisateur sont transmis dans le jeton OIDC et associés à des **rôles ArgoCD** via la politique RBAC (format **Casbin**).
- Chaque projet Console dispose d'un **projet ArgoCD** `<name>` ; ses applications sont adressées sous la forme `<name>/*`.

## 2. Groupes Keycloak et permissions ArgoCD

Une ligne de politique Casbin s'écrit `p, <rôle>, <ressource>, <action>, <objet>, allow`. Le tableau ci-dessous résume, pour chaque groupe, les actions autorisées par ressource.

| Groupe Keycloak             | `applications`                                               | `projects`             | `repositories` | `clusters` | `accounts` |
| --------------------------- | ------------------------------------------------------------ | ---------------------- | -------------- | ---------- | ---------- |
| `/admin`, `/console/admin`  | `*` sur `*`                                                  | `*`                    | `*`            | `*`        | `*`        |
| `/console/security`         | `get` sur `*/*`                                              | `get` sur `*`          | `get` sur `*`  | `get` sur `*` | `get` sur `*` |
| `/console/readonly`           | `get` sur `*/*`                                              | `get` sur `*`          | `get` sur `*`  | `get` sur `*` | —          |
| `/<slug>/console/admin`     | `get`, `update`, `delete`, `delete/*`, `sync` sur `<name>/*` | `get`, `update` sur `<name>` | `get` sur `*` | `get` sur `*` | — |
| `/<slug>/console/devops`    | `get`, `sync`, `update`, `delete/*` sur `<name>/*`           | `get` sur `<name>`     | `get` sur `*`  | `get` sur `*` | —          |
| `/<slug>/console/developer` | `get`, `sync`, `update`, `delete/*` sur `<name>/*`           | `get` sur `<name>`     | `get` sur `*`  | `get` sur `*` | —          |
| `/<slug>/console/security`  | `get` sur `<name>/*`                                         | `get` sur `<name>`     | `get` sur `*`  | `get` sur `*` | —          |
| `/<slug>/console/readonly`    | `get` sur `<name>/*`                                         | `get` sur `<name>`     | —              | —          | —          |

Les administrateurs plateforme sont rattachés au rôle `role:platform-admin`, défini par la politique :

```csv
p, role:platform-admin, *, *, *, allow
```

### Signification des actions sur les applications

| Action     | Effet                                                                                       |
| ---------- | ------------------------------------------------------------------------------------------- |
| `get`      | Consulter l'application, son état, ses ressources, logs et événements                       |
| `sync`     | Déclencher une synchronisation (bouton _SYNC_)                                              |
| `update`   | Modifier l'application ou ses ressources (ex. paramètres, refresh, rollback)                |
| `delete`   | Supprimer l'**application** ArgoCD elle-même                                                |
| `delete/*` | Supprimer des **ressources** Kubernetes gérées par l'application (ex. redémarrer un pod)    |

## 3. Points d'attention

- **Seul `/<slug>/console/admin` supprime une application.** DevOps et Développeur disposent de `delete/*` (suppression de ressources gérées, par exemple un pod) mais **pas** de `delete` sur l'application elle-même.
- **DevOps et Développeur ont les mêmes droits ArgoCD.** Leur différence porte sur la Console (secrets, hooks, environnements), pas sur ArgoCD.
- **Seul `/<slug>/console/admin` modifie le projet ArgoCD** (`projects update`). Les autres rôles projet le consultent uniquement.
- **Lecture seule projet sans dépôts ni clusters.** `/<slug>/console/readonly` ne voit que les applications et le projet ; il n'a pas de lecture sur `repositories` ni `clusters`.
- **`accounts` réservé à la sécurité plateforme.** Seuls les admins plateforme et `/console/security` peuvent consulter les comptes ArgoCD.
- **Modifications depuis la Console.** Même avec `update`, la configuration des applications (valeurs, sources, synchronisation automatique) doit être modifiée depuis la Console : une modification faite directement dans ArgoCD n'est pas prise en compte et sera écrasée. Voir [Déploiement de votre application](/guide/deployment-with-argo).

## 4. Qui gère quoi ?

| Élément                          | Géré par                  |
| -------------------------------- | ------------------------- |
| Identité OIDC / groupes Keycloak | **Keycloak**              |
| Projets et applications ArgoCD   | **Console** (automatique) |
| Politique RBAC Casbin            | **Plateforme** (configuration ArgoCD) |
| Application des droits           | **ArgoCD**                |
