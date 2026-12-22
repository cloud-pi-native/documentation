# Foire aux questions

Cette section regroupe les questions fréquentes de nos clients.

## Construction

### Comment puis-je lancer la pipeline de synchronisation de mes repos depuis mes repos externes ?

Pour synchroniser le code tu peux suivre la procédure suivante.
Sur GitLab:

- Aller sur ton projet
- Aller sur le dépôt mirror
- Dans la barre latérale gauche Build > Pipelines
- Cliquer en haut à droite de l'écran sur Run pipeline
- Ajouter comme valeur pour la variable PROJECT_NAME le nom du dépôt (dans le GitLab) que tu souhaites synchroniser
- Ajouter la variable GIT_BRANCH_DEPLOY avec comme valeur la branche que tu souhaites synchroniser
- Cliquer sur Run pipeline

### Comment puis-je déployer une image personnalisée ?

Toutes les images déployées sur la plateforme Cloud π Native doivent :
  - Etre construite par l'offre
  - Faire partie des repo publics autorisés par exemple les images officielles de Docker Hub (règle non encore mise en place)

Afin de construire une image personnalisée, il est nécessaire de créer un Dockerfile dans son repo de sources applicative et d'intégrer la construction de cette image dans l'étape de construction de l'application.

Extrait du .gitlab-ci-dso.yml
```yaml
build_docker_custom:
  variables:
    WORKING_DIR: images
    IMAGE_NAME: image_custom_to_build
    DOCKERFILE: Dockerfile-custom
  stage: build-docker
  extends:
    - .kaniko:simple-build-push
```

Fichier images/Dockerfile-custom dans le répertoire
```dockerfile
FROM alpine:edge

WORKDIR /tmp
RUN apk upgrade --update-cache --available
[...]
CMD [ "command_to_execute"]
```

### Puis-je pousser directement un binaire non construit par l'offre Cloud π Native ?

Toutes les images et librairies utilisées sur la plateforme doivent être construites par la chaine DSO ou être disponibles sur les repos publics dont l'auteur est reconnu et autorisé (par exemple les images officielles de Docker Hub).

Il n'est pas possible d'uploader un binaire directement sur le gestionnaire d'artefacts (Nexus) en dehors de la chaine de construction DSO.

Ainsi, il est possible d'utiliser une image non construite sur DSO, par exemple, l'image officielle postgres, en revanche il est interdit d'utiliser my-nickname/postgresql ni de faire un docker push d'une image construite sur son poste.

### Quelles sont les contraintes génériques d'Openshift par rapport à Kubernetes ?

- Les images doivent être rootless
- Les ports d'écoute des PODs doivent être supérieurs à 1024
- L'utilisateur (uid) du conteneur est un nombre aléatoire, attention aux permissions des fichiers

### J'ai une erreur de récupération des dépendances Java via Maven à cause d'un problème de certificat SSL:

Cette erreur apparait lors des appels internes au cluster qui ne reconnait pas les certificats présentés:

Message d'erreur :
```
proxy: ProxyInfo{host='192.168.xx.xx', userName='null', port=3128, type='http', nonProxyHosts='null'} @ line 82, column 25: PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target -> [Help 2]
```
Solution :
Ne désactivez pas la vérification des certificats. Les jobs du catalogue GitLab CI (`.java:build`, `.java:sonar`, etc.) importent automatiquement le certificat d'autorité de la plateforme (variable `CA_BUNDLE`) dans le magasin de certificats Java. Vérifiez que votre job étend bien l'un de ces jobs dans le fichier `.gitlab-ci-dso.yml` :

```yaml
package-app:
  variables:
    BUILD_IMAGE_NAME: maven:3.8-openjdk-17
    WORKING_DIR: .
    ARTEFACT_DIR: target
    MAVEN_OPTS: -Dmaven.repo.local=$CI_PROJECT_DIR/.m2/repository
    MVN_CONFIG_FILE: $MVN_CONFIG
  stage: package-app
  extends:
    - .java:build
```

Si cela ne corrige pas le problème, ouvrez un ticket auprès du support en joignant le journal du job : ne désactivez pas la vérification des certificats.


## Déploiement

### Comment déployer une base postgreSQL via manifests ?

Le fichier manifest suivant présente le déploiement d'un service [PostgreSQL](/examples/postgres.yaml) à partir de l'image officielle PostgreSQL. Il peut servir de base pour un déploiement manuel d'une instance PostgreSQL. Pour un déploiement plus complexe, par exemple avec une gestion du clustering, il est préférable d'utiliser un déploiement par chart Helm ou par opérateur.

### Comment déployer une base postgreSQL via un chart Helm ?

L'utilisation de chart Helm est une autre solution pour déployer une base de données PostgreSQL pour son application. Helm permet de déclarer des dépendances vers d'autres charts Helm existants. Ainsi, il est possible de packager son application sous la forme d'un chart Helm et de déclarer une dépendances vers un chart de base de données postgreSQL.

Voici un exemple de déclaration de dépendances vers le chart Helm PostgreSQL de CloudPirates, utilisé dans la formation :
```yaml
dependencies:
  - name: postgres
    version: "0.11.1"
    repository: "oci://registry-1.docker.io/cloudpirates"
```

La configuration de la base se fait dans la section `postgres` du fichier `values.yaml` de votre chart, par exemple :
```yaml
postgres:
  fullnameOverride: postgres
  auth:
    existingSecret: pg-secret # secret géré avec SOPS ou Vault
    username: "userdemo"
    database: "userdemo"
  resources:
    limits:
      memory: "512Mi"
      cpu: "500m"
    requests:
      memory: "512Mi"
      cpu: "100m"
```

Un exemple complet est présent dans le dépôt de la formation [formation-cpin-deploiement](https://github.com/cloud-pi-native/formation-cpin-deploiement).

### Comment déployer une base postgreSQL via un opérateur ?

La plateforme propose l'opérateur [CloudNativePG](https://cloudnative-pg.io/) (voir [Opérateurs](/platform/operators)). Vous déclarez dans votre dépôt d'infrastructure une ressource `Cluster` dans le namespace de votre projet, qui respecte les [règles Kyverno](/agreement/kyverno) (labels, `requests` et `limits`). Exemple à adapter :

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: ma-base
  labels:
    app: mon-application
    env: dev
    tier: backend
spec:
  instances: 2
  storage:
    size: 5Gi
  resources:
    requests:
      cpu: 250m
      memory: 512Mi
    limits:
      cpu: 500m
      memory: 512Mi
```

Pour sauvegarder la base vers un stockage S3, l'opérateur utilise le **plugin Barman Cloud** : vous référencez dans le `Cluster` une ressource `ObjectStore` (groupe `barmancloud.cnpg.io`) que vous créez dans votre namespace, avec les paramètres de votre bucket S3 et le secret contenant les identifiants.

> Si ArgoCD indique que la ressource `ObjectStore` (ou tout autre CRD) est introuvable, le plugin n'est pas installé sur votre cluster : ouvrez un ticket. Voir [Opérateurs](/platform/operators).

Surveillez la taille des volumes, en particulier celui des journaux d'écriture (WAL), qui doit rester dimensionné pour éviter que la base ne démarre plus (voir [Bonnes pratiques](/guide/best-practices#volumes-persistants)).

## Exploitation

Questions concernant l'exploitabilité et l'observabilité des applications

### Comment puis-je déployer un backup postgreSQL à façon ?

Pour créer un backup "fonctionnel" sur une base postgres en plus des backup proposés par l'offre DSO, il est possible de procéder comme suit :
Création d'un CronJob avec 2 pods partageant le même volume :
  - Un container (initContainer) à partir d'une image postgres se connectant au service de base de données et réalisant le dump
  - Un container récupérant le dump et l'envoyant sur un stockage S3.

Création d'un script d'upload de backup vers un stockage S3 (monté comme configMap)
```sh
#!/bin/sh

now=`date +"%Y_%m_%d_%H%M%S"`
year=`date +"%Y"`
day=`date +"%d"`
month=`date +"%m"`

for f in /backup/*.pgdump; do
  if test -f "$f"; then
    echo "upload file $f to s3://$BUCKET_NAME/${f}-${now}"

    aws s3 cp $f s3://$BUCKET_NAME/${f}-${now} --endpoint-url https://${BUCKET_HOST}:${BUCKET_PORT}

    fi
done
```

Exemple de CronJob
```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: postgres-backup
  namespace: my-namespace
spec:
  schedule: "0 6 * * *" # Tous les jours à 6h00 du matin
  # [..]
  jobTemplate:
    spec:
      # [..]
      template:
        spec:
          initContainers:
            - name: dump
              image: postgres:12.1-alpine
              volumeMounts:
                - name: data
                  mountPath: /backup
              args: [pg_dump, -Fc, -f, /backup/backup.pgdump, -h, postgresql-svc]
              env:
                - name: PGPASSWORD
                  valueFrom:
                    secretKeyRef:
                      name: db-secret
                      key: POSTGRES_PASSWORD
          containers:
            - name: s3
              image: mesosphere/aws-cli
              volumeMounts:
                - name: data
                  mountPath: /backup
                - name: config-volume
                  mountPath: /backup-script
              envFrom:
                - configMapRef:
                    name: env-backup-s3
              command: [/backup-script/backup-s3.sh]
          restartPolicy: Never
          volumes:
            - name: config-volume
              configMap:
                name: backup-s3.sh
            - name: data
              emptyDir: {}
```

### Comment tester mon container en lecture seul ?

Il est possible de lancer le container en mode **read_only** via la commande docker suivantes:
```sh
docker run --read-only [image-name]
```

ou via docker compose avec le yaml suivant :
```yaml
version: "3.9"
services:
  example:
    image: [image-name]
    read_only: true
```
### Comment obtenir les droits Maintainer dans GitLab ? Mon rôle Maintainer a disparu.

Depuis la version 9.29.0 de la Console, le niveau Maintainer est donné automatiquement aux membres du projet ayant le rôle **Administrateur** ou **DevOps**. Demandez à un administrateur de votre projet de vous attribuer l'un de ces rôles dans la Console. Un droit posé à la main dans GitLab est écrasé à la synchronisation suivante : c'est la cause habituelle d'un rôle qui « disparaît ». Pour les versions antérieures et les cas particuliers (transfert de propriété, droits d'administration), voir [Obtenir le rôle Maintainer](/guide/rbac/gitlab#_5-obtenir-le-role-maintainer).

### Comment puis-je accéder aux logs de mon application ?

Les logs de vos conteneurs sont collectés automatiquement et consultables dans **Grafana (Loki)** : dans la Console, ouvrez `Mes projets > votre projet > Services externes` et cliquez sur l'icône Grafana du cluster concerné, puis **Explore** et la source de données **Loki**. Filtrez par `namespace` pour retrouver les logs de votre application. Pour un diagnostic rapide, les logs d'un pod sont aussi visibles dans l'onglet *Logs* de la ressource dans ArgoCD. Voir [Loki](/guide/logs/loki) pour le détail (filtres, parsing JSON/logfmt, dashboards) et ses [limites connues](/guide/logs/loki#limites-connues). Si les logs sont absents, consultez le [dépannage](/guide/troubleshooting#logs-ou-métriques-absents).

### Comment puis-je accéder aux métriques de mon application ?

Les métriques de vos namespaces (CPU, mémoire, réseau, stockage, quotas) sont consultables dans **Grafana** : dans la Console, ouvrez `Mes projets > votre projet > Services externes` et cliquez sur l'icône Grafana du cluster concerné. Un dashboard d'infrastructure est fourni par défaut, et vous pouvez créer les vôtres. Pour exposer les métriques propres à votre application, déclarez un `ServiceMonitor` ou un `PodMonitor`. Voir [Métriques](/guide/metrics) et ses [limites connues](/guide/metrics#limites-connues), ainsi que [Alerting](/guide/alerting) pour être prévenu en cas de dépassement de seuil.

## Limites connues de la plateforme

Certaines demandes reviennent régulièrement alors que la plateforme ne les permet pas (ou pas encore). Les évolutions demandées sont suivies sous forme d'issues sur le [dépôt de la console](https://github.com/cloud-pi-native/console/issues) (voir aussi [Contribuer](/contribution/contribute)).

### Puis-je utiliser GitLab Pages ?

Non, GitLab Pages n'est pas activé pour le moment. La demande est suivie dans l'[issue #1636 de la console](https://github.com/cloud-pi-native/console/issues/1636).

### Puis-je donner des accès différents selon les environnements d'un même projet ?

Non, pas pour le moment. Les rôles s'appliquent au projet : un membre de l'équipe a le même niveau d'accès sur tous les environnements du projet (voir [Gestion des rôles](/guide/roles)). Si vous avez un besoin fort de cloisonnement (par exemple, une équipe de développement qui ne doit pas accéder à la production), la seule solution est de créer **deux projets distincts**. Dans ce cas, les namespaces sont séparés, les images doivent être reconstruites dans chaque projet et les échanges entre les deux projets passent par des *NetworkPolicies*.

### Puis-je partager des images ou des ressources entre deux projets ?

Non. Il n'est pas possible de partager des images entre projets : le projet qui déploie une application doit aussi construire ses images. De même, au sein d'un projet, toute l'équipe a une visibilité sur l'ensemble des ressources (dépôts, environnements, déploiements) : il n'est pas possible de masquer le code applicatif à certains membres ou de séparer les droits entre développeurs et exploitants au-delà des rôles du projet.

### Puis-je avoir plusieurs propriétaires pour un projet ?

Non, un projet n'a qu'un seul propriétaire. Il est possible de changer de propriétaire depuis la page *Equipe* du projet (voir [Gestion des équipes](/guide/team)). Pour éviter de dépendre d'une seule personne, donnez le rôle **Administrateur** à d'autres membres de l'équipe.

### Puis-je créer des ressources à l'échelle du cluster (`ClusterRole`, `ClusterIssuer`…) ?

Non, ces ressources sont réservées à la plateforme (voir [Opérateurs](/platform/operators)). En revanche, les ressources limitées à votre namespace, comme `Role` et `RoleBinding`, sont autorisées : un de vos pods peut par exemple créer dynamiquement un `Job` dans son namespace si vous lui donnez les droits correspondants avec un `Role`.

### Puis-je utiliser ArgoCD Image Updater, la console du cluster ou la CLI ArgoCD ?

Non. ArgoCD Image Updater n'est pas disponible, la console web de l'orchestrateur Kubernetes n'est pas accessible aux projets (voir [Accompagnement](/agreement/support#acces-aux-clusters)) et la connexion à la CLI ArgoCD par SSO n'est pas supportée. Utilisez les outils de la Console.

### Puis-je utiliser une image de base ou un chart Helm hébergés dans un registre privé ?

Pas en autonomie. Une image de base qui nécessite une authentification (par exemple sur Docker Hub), ou un chart Helm hébergé dans un registre OCI privé, doit être rendu accessible par la plateforme, par exemple avec un proxy du registre dans Harbor, créé par la Service Team à partir des identifiants que vous fournissez. Ouvrez un ticket.

### Puis-je régler la rétention des images dans Harbor ?

Non, la politique de rétention des images est gérée par la plateforme et n'est pas modifiable par le projet. Conservez dans vos pipelines les tags dont vous avez besoin (par exemple ceux des branches principales) et ne comptez pas sur des tags anciens.

### Les bouchons fournis sont-ils utilisables en production ?

Non. Les bouchons (S3 avec Garage, etc.) sont fournis à titre d'exemple pour tester une application. Ce ne sont pas des solutions de production. Les nouveaux bouchons proposés par les projets sont les bienvenus : proposez-les sur le dépôt des bouchons ([helm-projects-mocks](https://github.com/cloud-pi-native/helm-projects-mocks)).

