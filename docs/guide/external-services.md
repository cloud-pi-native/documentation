# Services externes

Lorsqu'un projet est selectionné, il est possible d'accéder à l'ensemble des services CPiN depuis l'onglet ```Services externes``` du menu Projet :

![services externes](/img/guide/services/menu.png)

Une fois le menu ```Services externes``` selectionné, la page affiche 2 grandes parties :
 - Services externes
 - Configuration des plugins

## Services externes

Cette partie représente des liens d'accès aux différents services CPiN positionnés sur projet :

 - ArgoCD : Accès au service [ArgoCD](/services/gitops#argocd) positionné sur son projet. À noter qu'il existe plusieurs entrées ArgoCD :
   - ArgoCD DSO : à utiliser en priorité
   - ArgoCD zone xxx : correspondant à l'instance ArgoCD de la zone sur lequel le projet est déployé (feature en cours)
 - Gitlab : Accès au [Gitlab](/services/gitlab) positionné sur le groupe de son projet
 - Grafana : Accès à [Grafana](/guide/metrics) pour la consultation des métriques et logs de son projet. À noter qu'il existe 2 entrées grafana :
   - Hors production : pour les métriques des environnements **non taggués production**
   - Production : pour les métriques des environnements **taggués production**
 - Harbor : Accès au service [Harbor](/services/artefacts#depots-d-images-de-conteneurs-harbor) positionné sur son projet.
 - SonarQube : Accès au service [SonarQube](/services/sonarqube) positionné sur son projet.

![liens services externes](/img/guide/services/services-externes.png)

## Configuration des plugins

Cette partie permet d'afficher et de modifier la configuration des différents plugins pour son projet.

### ArgoCD

Il est possible d'ajouter d'autres sources que le gitlab CPiN. À noter que cette configuration n'est pas modifiable par le projet mais uniquement par les administrateurs après validation du besoin. En effet, cette pratique doit rester exceptionnelle.

![configuration-argocd](/img/guide/services/configuration-argocd.png)

### Harbor

Il est possible de configurer Harbor afin de créer un compte de type robot permettant d'accéder en lecture et/ou écriture aux images du dépôt Harbor du projet. De plus, il est possible d'ajouter un quota de taille maximale pour le projet sur Harbor.

À noter que cette configuration est en lecture seule pour les utilisateurs et seuls les administrateurs CPiN peuvent la modifier. En cas de besoin de modification de cette configuration, le projet doit faire un ticket sur l'outil de ticketing [outil de ticket](https://support.dev.numerique-interieur.com/)

![configuration-argocd](/img/guide/services/configuration-harbor.png)

Le robot projet est un compte de service Harbor en lecture seule, créé par la console lorsque l'option « Publication du robot projet » est activée sur le projet. Ses identifiants sont écrits dans l'espace Vault du projet sous `REGISTRY/project-robot` et sont affichés aux personnes autorisées à voir les secrets du projet (permission `SeeSecrets`) via le bouton « Afficher les secrets des services » du tableau de bord : clés `HOST`, `USERNAME`, `TOKEN` et `DOCKER_CONFIG`, ce dernier étant le contenu d'un fichier `config.json` Docker prêt à l'emploi. La console n'expose les identifiants que par cet affichage ; c'est au projet de les copier et de les distribuer à ses consommateurs.

Le robot projet n'a pas d'expiration par défaut (`HARBOR_ROBOT_EXPIRATION_PROJECT_DAYS` vaut `-1`, la durée reste configurable et une durée positive peut entraîner une rotation, y compris pour le robot projet). Les robots `ro-robot` et `rw-robot` expirent par défaut au bout de 60 jours ; la console régénère un robot lorsque sa durée de vie restante passe sous le seuil de rotation (30 jours par défaut).

Depuis la version 9.29.0, la désactivation de l'option révoque le robot à la réconciliation du projet, manuelle ou planifiée : le compte est supprimé dans Harbor et le secret `REGISTRY/project-robot` est détruit dans Vault. Sous la réconciliation NestJS de la 9.28.0, la désactivation ne révoquait pas le robot (elle se limitait à ne plus l'alimenter) ; le plugin Harbor historique, lui, le supprimait. Un projet passé par la réconciliation NestJS avec l'option désactivée peut donc conserver un robot résiduel encore actif dans Harbor, avec son secret `REGISTRY/project-robot` dans Vault : traiter ces robots résiduels avant la **première** réconciliation suivant la mise à niveau, même si l'option est déjà désactivée.

Les identifiants copiés avant la désactivation cessent de fonctionner dès la réconciliation qui supprime le compte, et la réactivation de l'option régénère des identifiants différents. Avant toute désactivation, le projet doit recenser ses consommateurs et basculer chacun d'eux sur une authentification de remplacement testée. Procédure à valider sur un consommateur témoin (nouvelle authentification testée avant révocation, ancienne refusée et nouvelle maintenue après) :

1. Recenser les consommateurs du jeton : fichiers `config.json` Docker, variables `TOKEN` et `USERNAME`, scripts `docker login` dans les dépôts et pipelines du projet, et secrets Kubernetes de tirage d'images (`imagePullSecrets`) des déploiements concernés.
2. Choisir pour chaque consommateur l'authentification de remplacement ; si un identifiant Harbor dédié est nécessaire, le demander via l'[outil de ticket](https://support.dev.numerique-interieur.com/).
3. Basculer chaque consommateur sur la nouvelle authentification et la tester avant toute désactivation — par exemple vérifier qu'un tirage d'image privée réussit avec le nouveau compte.
4. Désactiver « Publication du robot projet », déclencher la réconciliation du projet ou attendre la synchronisation planifiée, puis vérifier séparément que l'ancien accès est refusé et que la nouvelle authentification fonctionne toujours — un HTTP 401 précis n'est pas le seul critère de succès.
5. Si l'option est réactivée ultérieurement, re-copier les nouveaux identifiants régénérés ; les anciens restent définitivement invalides.

### Nexus

Des repos Nexus peuvent être créés pour le projet par la console CPiN, par exemple pour stocker une librairie commune entre plusieurs composants applicatifs.
Deux types de repos peuvent ainsi être créés :
 - Repos de type NPM
 - Repos de type Maven : Pour Maven, trois repos sont créés :
   - Un repo de type SNAPSHOT
   - Un repo de type RELEASE
   - Un repo de type groupe pointant sur les deux repos SNAPSHOT et RELEASE du projet.

La configuration du plugin permet au projet d'activer ou non la création du ou des repos ainsi que la politique d'écriture associée (la possibilité de redéployer un articfact avec la même version)

![configuration-argocd](/img/guide/services/configuration-nexus.png)
