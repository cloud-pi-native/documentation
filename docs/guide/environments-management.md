# Gestion des environnements

Depuis la console il est possible de créer des environnements applicatifs pour son projet.

Un environnement correspond à un namespace sur un cluster pour son projet applicatif.

pour chaque environnement, la console crée automatiquement :
 - un namespace applicatif sur le cluster correspondant.
 - le pullsecret associé au projet correspondant au credentials d'accès au repository Harbor de son projet.
 - les quotas correspondant à l'environnement sur le namespace
 - une application ArgoCD pour chaque dépôt de code infrastructure.

## Gestion des quotas sur un projet

Depuis la console, aller dans l'onglet *Configuration* d'un projet afin de configurer les quotas du projet. Ces quotas doivent correspondre à la demande d'hébergement validée par le ministère de l'intérieur.

À l'image de la demande d'hébergement, les quotas sont répartis en **ressources hors production** et **ressources production**. Sur chacun, il est nécessaire d'ajouter les limites en terme de CPU, RAM et GPU.

![type](/img/environnement/quotas-projet.png)

Afin d'assurer la rétro compatibilité avec les anciens projets, il est également possible de supprimer les limites mais cette fonction sera, à terme, supprimée.

 ## Création d'un environnement et quotas associés

Depuis la console aller dans l'onglet ressources ![ressources](/img/environnement/menu.png)

Cliquez sur le bouton **+ Ajouter un nouvel environnement** puis compléter :
  - Un nom à l'environnement, par exemple integration
  - Un type d'environnement (dev / staging / integration / prod), celui-ci donne accès à des clusters différents et permet d'associer les ressources de type **production** ou **hors production**
  ![type](/img/environnement/type-env.png)
  - Le cluster de destination
  ![cluster](/img/environnement/cluster-env.png)
  - Les quotas de l'environnement pour la mémoire, CPU et GPU. Si un projet n'a pas besoin de GPU mettre 0 dans les GPU.
  ![quota](/img/environnement/quotas-new.png)

> Les quotas associés à un environnement correspondent à la somme des valeurs définies dans "resources.limits" de l'ensemble des pods déployés sur le namespace de son projet.

Une fois l'environnement créé, il est possible de voir la consommation total des environnements par rapport aux quotas du projet depuis l'onglet resources du projet.
  ![quota](/img/environnement/environnement-quota.png)

### Erreurs fréquentes liées aux quotas

- **Unités** : le CPU s'exprime en cœurs ou en millicœurs (`1`, `500m`) et la mémoire en `Mi` ou `Gi` (`512Mi`). `500m` (CPU) et `500Mi` (mémoire) ne sont pas équivalents. Vérifiez aussi que vous n'avez pas **inversé** les champs CPU et mémoire dans la définition de l'environnement : la console peut alors annoncer un dépassement de quota alors que la consommation réelle est loin de la limite.
- **`exceeded quota`** : comme le quota est la somme des `limits` des pods, un nouveau pod dont les `limits` ne rentrent pas dans ce qui reste est refusé. Pendant une mise à jour progressive, l'ancienne et la nouvelle version coexistent : prévoyez de la marge (voir [Dépannage](/guide/troubleshooting#pod-en-attente-pending)).
- **`Insufficient cpu` / `Insufficient memory`** : ce message ne concerne pas le quota de l'environnement mais la **capacité du cluster** : aucun nœud n'a assez de ressources libres pour les `requests` du pod. Réduisez les `requests` à ce dont l'application a besoin (voir [Bonnes pratiques](/guide/best-practices)).
- **Pod en erreur qui consomme du quota** : un pod bloqué (par exemple en `ImagePullBackOff`) compte dans le quota. Corrigez-le ou supprimez-le avant de relancer un déploiement.

### Faire évoluer les quotas

Les quotas doivent rester cohérents avec la **demande d'hébergement** validée pour le projet. Une augmentation de ressources (CPU, mémoire, stockage, GPU) ou le passage à un autre gabarit ne se fait donc pas par une simple demande au support : elle nécessite une **évolution de la demande d'hébergement**, portée par le projet. Préparez-la avec, pour chaque type d'environnement (hors production, production) : les ressources souhaitées, la justification et, le cas échéant, les besoins ponctuels de tests de charge.

> Il n'existe pas d'allocation de ressources temporaire : les besoins de tests de performance doivent être prévus dès la demande d'hébergement.

Une fois l'évolution validée, ajustez les quotas du projet et des environnements depuis la console (onglet *Configuration* du projet, puis l'environnement concerné).

## Synchronisation ArgoCD

Une Application ArgoCD est créé pour chaque Environnement déclaré dans la Console (et pour chaque Dépôt de type *infra*, voir [Déploiement](/guide/deployment-with-argo)).
Par défaut, ArgoCD synchronise automatiquement cette Application et les modifications pilotées par la Console. Toutefois si des spécificités ou des `drifts` sont présents, il est nécessaire de désactiver cette synchronisation au niveau du paramétrage de l'Environnement.

![Désactivation de la synchronisation automatique](/img/environnement/env-autosync.png)
