# Gestion des secrets (de la chaine)

## Présentation

Pour la gestion de l'ensemble des secrets, l'usine logicielle de l'offre Cloud π Native vous propose le service de gestion de secrets **Vault** en version communautaire.

Les secrets des services de l'usine logicielle de l'offre Cloud π Native sont gérés par un coffre [Hashicorp Vault](https://www.vaultproject.io/). Ce service permet également aux clients (utilisateurs de l'offre Cloud π Native) de gérer leurs secrets applicatifs : voir la [documentation dédiée](/guide/secrets-vault).

## Organisation du Vault

Les secrets de la chaine DevSecOps sont stockés sur Vault sur un engine kv v2 (clé / valeur). Ces secrets sont traités de façon hiérarchique dans une arborescence :

  - /
    - projects/
      - projetslug1/
        - REGISTRY/
          - rw-robot
        - SONAR
        - NEXUS
        - [...]
      - projetslug2/
      - projetslug3/
      - projetslug4/
      - [...]

Pour chaque projet, les secrets sont rangés par service de la chaine : par exemple, `REGISTRY/rw-robot` contient les identifiants utilisés par la CI pour pousser les images dans Harbor, `SONAR` le jeton d'analyse SonarQube et `NEXUS` les identifiants du dépôt d'artefacts.

## Intégration dans la chaine gitlab-ci

Lors de la construction applicative par gitlab-ci, une première étape consiste à récupérer les secrets liés au projet. Pour cela gitlab-ci se connecte à vault via le protocole OpenId Connect et récupère uniquement les secrets liés à son projet applicatif. Vault génère un token d'accès unique, à durée courte, et limité au périmètre du projet lié au projet dans gitlab. La première étape d'une pipeline gitlab consiste donc à récupérer les secrets de son environnement. Afin de simplifier cette étape, les templates de pipeline fournis par la console inclus directement cette étape comme suit :

```yaml
read_secret:
  stage: read-secret
  extends:
    - .vault:read_secret
```

La consultation de cette étape sur la pipeline peut être consultée depuis le menu de gitlab CI/CD -> pipeline :

![stage_read_secret](/img/gitlab-ci-read-secrets.png)

et les logs:

![log_read_secret](/img/gitlab-ci-vault.png)

> Cette étape est **obligatoire** afin de réaliser une construction d'artefact.
