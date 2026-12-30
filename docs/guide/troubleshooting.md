# Dépannage

Cette page aide à identifier la cause d'un problème courant (déploiement, pipeline, accès) et à savoir **s'il vient de votre application ou de la plateforme**, avant de contacter le support.

::: info Outils à votre disposition
Les projets n'ont **pas d'accès direct aux clusters** (pas de `kubectl` ni de `oc`). Les vérifications décrites ici se font avec les outils fournis par la plateforme : la [Console](/guide/projects-management), [ArgoCD](/guide/deployment-with-argo#visualisation-dans-argocd) (état des ressources, événements, journaux des pods, synchronisation), [GitLab](/services/gitlab) (journaux des pipelines), [Harbor](/guide/rbac/harbor) (images), [Grafana](/guide/metrics) et [Loki](/guide/logs/loki) (métriques et journaux). Ce que vous pouvez faire dans ArgoCD dépend de votre [rôle dans le projet](/guide/rbac/argocd). Les opérations qui exigent un accès direct au cluster sont réalisées par la Service Team, sur demande.
:::

## Avant d'ouvrir un ticket

1. **Lisez le message d'erreur complet** (état, événements et journaux des pods dans ArgoCD, journal du job GitLab). La plupart des causes y sont explicites.
2. **Vérifiez si le problème touche votre projet seul ou aussi d'autres.** Si plusieurs projets, plusieurs services (GitLab, Harbor, ArgoCD, Grafana…) ou plusieurs environnements sont impactés en même temps, il s'agit probablement d'un incident de plateforme : consultez les communications de l'équipe support avant d'ouvrir un ticket.
3. **Relancez le job ou la synchronisation** : certains échecs sont transitoires, surtout juste après une intervention ou un redémarrage de la plateforme.
4. Si le problème persiste, ouvrez un ticket en suivant les indications de la section [Informations à joindre au ticket](#informations-a-joindre-au-ticket).

## Symptômes courants

| Symptôme | Cause probable | Que faire |
| --- | --- | --- |
| Pod en `Pending`, événement `FailedScheduling` (`Insufficient cpu` / `Insufficient memory`) | Les *requests* demandées ne tiennent sur aucun nœud : capacité du cluster, et non quota de l'environnement | [Pod en attente](#pod-en-attente-pending) |
| Pod `Evicted` ou nœud en pression disque (`ephemeral-storage`) | Trop d'écritures locales dans le conteneur ou dans un `emptyDir` | [Pod évincé](#pod-evince-ephemeral-storage) |
| `ImagePullBackOff`, `ErrImagePull`, `unauthorized` | Image ou tag inexistant, secret de registry absent ou invalide, ou indisponibilité temporaire du registry | [Image non téléchargée](#image-non-telechargee) |
| `CrashLoopBackOff` | L'application s'arrête au démarrage (configuration, secret manquant, sondes trop strictes) | [Pod qui redémarre en boucle](#pod-qui-redemarre-en-boucle) |
| `Multi-Attach error` sur un volume | Volume en `ReadWriteOnce` encore attaché à un autre nœud | [Volume déjà attaché](#volume-deja-attache-multi-attach) |
| 502 / 503 / timeout sur l'URL de l'application | Application en erreur, aucun pod prêt, ou appel à un service tiers qui échoue | [Application inaccessible](#application-inaccessible-502-503) |
| ArgoCD : `i/o timeout`, application `Missing` ou `Unknown`, cluster inaccessible | Perte de connectivité vers le cluster (incident de plateforme) | [ArgoCD ne joint pas le cluster](#argocd-ne-joint-pas-le-cluster) |
| Grafana : `400 request header or cookie too large`, ou ArgoCD : `502 Bad Gateway`, alors que cela fonctionne pour vos collègues | Votre compte appartient à trop de projets : le cookie de connexion dépasse la taille maximale | [Accès refusé à Grafana ou ArgoCD](#acces-refuse-a-grafana-ou-argocd-400-502) |
| Logs ou métriques absents dans Grafana | Incident de collecte, job terminé trop vite, ou limite connue | [Logs ou métriques absents](#logs-ou-metriques-absents) |
| Job GitLab : `read_secret` en erreur (HTTP 500 sur l'envoi d'artefact) | Incident temporaire côté plateforme | [Pipeline en échec](#pipeline-en-echec) |
| Image poussée vers `docker.io` au lieu du registry Harbor du projet | Variables de registry absentes ou projet à reprovisionner | [Pipeline en échec](#pipeline-en-echec) |

## Pod en attente (`Pending`)

Dans ArgoCD, ouvrez votre application, cliquez sur le pod concerné puis sur l'onglet **Events** : c'est là qu'apparaît le motif du blocage.

- **`0/N nodes are available: Insufficient cpu` (ou `memory`)** : les *requests* du pod sont supérieures à ce qu'un nœud peut encore offrir. Réduisez-les à ce dont l'application a réellement besoin (voir [Bonnes pratiques](/guide/best-practices) et les [règles Kyverno](/agreement/kyverno) sur les ressources). Si les valeurs sont raisonnables et que le blocage persiste, le cluster manque peut-être de capacité : contactez le support.
- **Mise à jour d'un déploiement qui reste bloquée** : pendant un déploiement progressif, l'ancienne et la nouvelle version coexistent et consomment toutes deux du quota. Si le quota de l'environnement est proche d'être atteint, la nouvelle version ne peut pas démarrer. Prévoyez de la marge dans le quota, ou limitez le nombre de pods supplémentaires pendant la mise à jour (`maxSurge`, `maxUnavailable` de la stratégie `RollingUpdate`). La taille des quotas se règle dans la [gestion des environnements](/guide/environments-management).
- **Message `exceeded quota`** : le quota de l'environnement est atteint. Un pod bloqué (par exemple en `ImagePullBackOff`) consomme aussi du quota : corrigez d'abord les pods en erreur.

## Pod évincé (`ephemeral-storage`)

Un pod est évincé quand le disque local du nœud est saturé. Les causes habituelles sont des fichiers temporaires ou des journaux écrits dans le système de fichiers du conteneur ou dans un volume `emptyDir`.

- Écrivez les journaux sur la sortie standard plutôt que dans des fichiers.
- Nettoyez les fichiers temporaires, ou placez les données volumineuses sur un volume persistant.
- Déclarez des `requests` et `limits` d'`ephemeral-storage` adaptées à l'usage réel.

## Image non téléchargée

- **`not found` / `manifest unknown`** : le nom de l'image ou le tag est incorrect, ou l'image n'a pas été poussée. Vérifiez-la dans Harbor.
- **`unauthorized`** : le secret de registry est absent ou invalide dans le namespace. Voir [Démarrer](/guide/get-started) pour l'utilisation du `registry-pull-secret`.
- **Plusieurs pods concernés en même temps, sans modification de votre part** : possible indisponibilité temporaire du registry. Patientez, puis, si votre rôle le permet, supprimez le pod en erreur depuis ArgoCD (action *Delete* sur la ressource) pour forcer un nouveau téléchargement.

## Pod qui redémarre en boucle

Dans ArgoCD, cliquez sur le pod puis ouvrez l'onglet **Logs** (voir [Logs dans ArgoCD](/guide/logs/argocd)), et regardez les événements dans l'onglet **Events**. Si le pod a déjà redémarré, ses anciens journaux restent consultables dans [Loki](/guide/logs/loki). Les causes fréquentes sont une variable d'environnement ou un secret manquant, une base de données inaccessible, ou une sonde de vivacité (`livenessProbe`) trop stricte qui tue le conteneur avant qu'il soit prêt : pour une application lente à démarrer, ajoutez une sonde de démarrage (`startupProbe`).

## Volume déjà attaché (`Multi-Attach`)

Un volume `ReadWriteOnce` ne peut être attaché qu'à un seul nœud à la fois. Lors d'une mise à jour, la nouvelle version peut être planifiée sur un autre nœud pendant que l'ancienne détient encore le volume.

- Utilisez la stratégie `Recreate` plutôt que `RollingUpdate` pour les déploiements qui montent un volume en `ReadWriteOnce`.
- Ne forcez pas la suppression du pod en espérant que le volume se réattache : cela aggrave souvent le blocage. Si l'erreur persiste, ouvrez un ticket : seule la Service Team peut intervenir sur le volume.

## Application inaccessible (502 / 503)

- **503** : aucun pod prêt derrière le service (par exemple un `Deployment` à 0 réplica, ou des pods qui ne passent pas leur sonde de disponibilité), alors que l'application peut apparaître *Healthy* dans ArgoCD. Vérifiez dans ArgoCD le nombre de réplicas du déploiement et l'état des pods.
- **502** : l'application répond par une erreur. Regardez d'abord ses journaux (ArgoCD, onglet **Logs** du pod, ou [Loki](/guide/logs/loki)) : l'échec d'un appel à un service tiers produit souvent un 502 alors que la plateforme fonctionne.
- **Timeout** : vérifiez que l'application écoute bien sur le port déclaré dans le service et que les flux sortants nécessaires à l'application sont autorisés (voir le [support](/agreement/support)).

## ArgoCD ne joint pas le cluster

Symptômes : message `failed to get server version … i/o timeout`, applications en `Missing` ou `Unknown`, ressources qui ne se rafraîchissent plus, secrets Vault qui ne se synchronisent plus.

Ces symptômes indiquent en général un **incident de connectivité de la plateforme**, qui n'est pas lié à votre configuration. Vérifiez qu'ils touchent aussi d'autres applications ou projets, patientez un court moment, puis relancez la synchronisation. Si le problème persiste, ouvrez un ticket en précisant le nom du cluster, l'application ArgoCD concernée et l'heure de début.

## Accès refusé à Grafana ou ArgoCD (400 / 502)

Si Grafana affiche `400 request header or cookie too large` ou si ArgoCD répond `502 Bad Gateway` **pour vous seul**, alors que vos collègues y accèdent normalement, la cause est en général la taille du cookie de connexion : il contient la liste de vos groupes, c'est-à-dire de vos projets, et dépasse la taille maximale autorisée (4 Ko) lorsque vous appartenez à beaucoup de projets. Vider le cache ou utiliser la navigation privée n'y change rien.

- Retirez-vous des projets de la console qui ne vous concernent plus, puis reconnectez-vous.
- Si le problème persiste, ouvrez un ticket en précisant l'outil concerné, la date et la liste des projets dont vous êtes membre.

## Logs ou métriques absents

1. Vérifiez la période et les filtres (namespace, container) de votre requête, puis le dashboard ou la source de données sélectionnés.
2. Les logs d'un job ou d'un CronJob de très courte durée peuvent ne pas être collectés : consultez les logs du pod créé (voir les [limites connues de Loki](/guide/logs/loki#limites-connues)).
3. Les événements Kubernetes et les métriques de l'infrastructure ne sont pas exposés aux projets (voir les [limites connues des métriques](/guide/metrics#limites-connues)).
4. Si plusieurs projets ou plusieurs outils d'observabilité sont touchés en même temps, il s'agit sans doute d'un incident de plateforme : les données non collectées pendant l'incident ne sont en général pas récupérables.
5. Sinon, ouvrez un ticket en précisant le cluster, l'environnement, le namespace et la période concernée.

## Pipeline en échec

| Erreur | Piste |
| --- | --- |
| `read_secret` en erreur lors de l'envoi de l'artefact (HTTP 500) | Incident temporaire de la plateforme. Relancez le job plus tard. |
| Variables `IMAGE_REPOSITORY`, `REGISTRY_HOST` vides dans un job | Le job doit dépendre du job `read_secret` (`needs`), qui fournit ces variables. |
| L'image est poussée vers `docker.io` | Les variables de registry ne sont pas positionnées. Vérifiez le point précédent, puis reprovisionnez le projet depuis la [page projet](/guide/projects-management). |
| SonarQube : `not authorized` | Utilisez `sonar.token` (et non `sonar.login`, déprécié) avec `-Dsonar.projectKey=<clé du projet>`. Voir [SonarQube](/services/sonarqube). |
| Construction d'image avec un autre outil que Kaniko (BuildKit, Buildah, Docker) qui échoue | Seul Kaniko est validé sur la plateforme : utilisez les modèles `.kaniko:simple-build-push` ou `.kaniko:build-push`. Voir [Artefacts](/services/artefacts#depots-d-images-de-conteneurs-harbor). |
| Kaniko : `must specify a tag name` | Le tag de l'image est vide : renseignez la variable `TAG` (ou `IMAGE_NAMES` avec `nom:tag`). Voir [Artefacts](/services/artefacts#depots-d-images-de-conteneurs-harbor). |
| Le tag de l'image est refusé | Un tag d'image ne peut contenir que des lettres, chiffres, `_`, `.` et `-` (maximum 128 caractères). Le caractère `+` est notamment interdit : remplacez-le, par exemple par `-`. |
| `Missing CI config file` ou étapes de pipeline inattendues | Le fichier de pipeline de la chaîne DSO doit s'appeler exactement `.gitlab-ci-dso.yml` et se trouver à la racine du dépôt : vérifiez son nom et son emplacement. Voir [Gestionnaire de sources](/services/gitlab#depots-applicatifs-et-chaine-de-construction-gitlab-ci). |
| Maven : `Could not resolve dependencies`, dépôt introuvable | Les dépendances passent par le proxy Nexus de la plateforme, qui ne contient que les dépôts configurés. Utilisez `$MVN_CONFIG_FILE` (voir [Artefacts](/services/artefacts#utilisation-depuis-la-ci)) et, pour un dépôt tiers absent, demandez son ajout au support. |
| Maven : `PKIX path building failed` | Problème de certificat : voir la [FAQ](/agreement/faq#j-ai-une-erreur-de-recuperation-des-dependances-java-via-maven-a-cause-d-un-probleme-de-certificat-ssl). Ne désactivez pas la vérification des certificats. |
| Erreur HTTP 413 lors de l'envoi d'un artefact | Les artefacts sont trop volumineux. Ne publiez pas `node_modules`, `.git` ni les dossiers de dépendances ; limitez les `artifacts:paths` au strict nécessaire. |
| Job `Killed` / `OOMKilled` pendant un build | Mémoire du job insuffisante. Réduisez la consommation du build (build multi-étapes dans le `Dockerfile`, une seule tâche gourmande à la fois, voir [Gestionnaire de sources](/services/gitlab#limites-et-bonnes-pratiques-de-build)) ; si le besoin est justifié, ouvrez un ticket. |
| Job `Pending` : `no runners online` / plusieurs jobs bloqués | Incident des runners de la plateforme. Patientez et relancez ; si cela dure, ouvrez un ticket. |
| Échec ponctuel (502, timeout) au premier essai | Relancez le job. Si l'échec se reproduit systématiquement, ouvrez un ticket avec le journal du job. |

## Informations à joindre au ticket

Un ticket est traité plus vite quand il contient :

- le **projet**, l'**environnement** et le **cluster** concernés ;
- le **nom de l'application** (ArgoCD) ou du **dépôt / pipeline** (GitLab) ;
- l'**heure de début** du problème, et s'il est ponctuel ou permanent ;
- le **message d'erreur copié en texte** (et non seulement une capture ou un lien) : événements du pod, extrait des journaux ;
- ce que vous avez déjà essayé (relance, reprovisionnement…).

::: warning
Ne collez jamais de jeton, mot de passe ou secret dans un ticket. Masquez-les avant de copier un journal.
:::

Les tickets se créent sur l'[outil de ticketing du support](/agreement/support).
