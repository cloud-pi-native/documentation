# Artefacts

## Nexus

### Présentation

Pour stocker et gérer vos artefacts applicatifs, l'usine logicielle de l'offre Cloud π Native vous propose le service de gestionnaire d'artefacts applicatif **Nexus** en version communautaire.

Il est mis à à disposition des projets afin de stocker les artefacts "intermédiaires" (library java, js, ...) necessaires pour la construction des artefacts finaux embarqués sur les images des conteneurs projets.

A noter que cette instance Nexus fait également *proxy* vers les différents repos publics (maven central, npm, composer, etc.)

### Utilisation depuis la CI

Pour utiliser le service Nexus pour vos projets Maven ou NPM, des variables d'environnements sont préconfigurées dans le service GitLab:

 - MVN_CONFIG_FILE
 - NPM_FILE

Pour l'utilisation d'un langage de programmation différent dans le développement de vos applications, les variables d'environnement suivantes présentes dans GitLab définissant l'accès au service nexus:

 - NEXUS_HOST_URL
 - NEXUS_PASSWORD
 - NEXUS_USERNAME

Les urls de repositories seront toujours constuites de la même façon **\${NEXUS_HOST_URL}/repository/${PROJECT_PATH}-XXX**

> Nexus n'est utilisable que **depuis la chaîne CI** de la plateforme : il n'y a pas de connexion par un utilisateur (interface web ou poste de développement). Si vous avez besoin d'un Nexus accessible à vos équipes, vous pouvez en déployer un dédié sur la plateforme.

Exemple pour Maven : passez le fichier de configuration préconfiguré à la commande avec l'option `-gs` :

```bash
mvn -gs $MVN_CONFIG_FILE clean package
```

Passer par le proxy Nexus plutôt que par les dépôts publics évite aussi les limitations de débit (erreurs HTTP 429) de ces dépôts. Pour qu'une dépendance hébergée sur un dépôt tiers soit disponible, demandez son ajout au support.

## Dépôts d'images de conteneurs: Harbor

Harbor est la registry d'images de conteneurs utilisé pour stocker, gérer et distribuer les images de conteneurs des différents clusters, ainsi que de les scanner pour détecter les vulnérabilités de sécurité.
Celui-ci est préconfiguré dans les templates GitLab CI et utilisable via l'exemple suivant :

```yaml
build_docker_back:
  variables:
    WORKING_DIR: server
    IMAGE_NAME: candilibv2-devops
    DOCKERFILE: Dockerfile-devops
    TAG: $CI_COMMIT_BRANCH
  stage: build-docker
  extends:
    - .kaniko:simple-build-push
```

Le catalogue fournit deux modèles de job : `.kaniko:simple-build-push` (une image, un tag, présenté ci-dessus) et `.kaniko:build-push` (plusieurs tags en une fois, via la variable `IMAGE_NAMES`, par exemple `nom:tag1 nom:tag2`). Kaniko construit les images sans démon Docker, ce qui convient à l'exécution dans les runners de la plateforme. **Kaniko est le seul outil de construction d'images validé sur la plateforme** ; les autres outils (BuildKit, Buildah, Docker-in-Docker, etc.) ne sont pas validés.

Il sera possible de définir différentes variables d'environnement dans GITLAB pour définir le TAG de l'image du conteneur, son nom et le path du Dockerfile:
 - IMAGE_NAME: Nom de l'image de conteneur qui sera push dans le registry Harbor
 - WORKING_DIR: Répertoire du projet contenant le Dockerfile (par défaut `.`, la racine du projet)
 - DOCKERFILE: Chemin du Dockerfile, relatif à `WORKING_DIR`
 - EXTRA_BUILD_ARGS / EXTRA_KANIKO_ARGS: arguments supplémentaires transmis à la construction (`--build-arg`) ou à Kaniko
 - TAG: Tag de l'image par default le nom de la branche sera utilisé, il est possible d'utiliser d'autres valeurs disponible dans [GitLab](https://docs.gitlab.com/ee/ci/variables/predefined_variables.html) comme le $CI_COMMIT_SHORT_SHA ou des valeurs personnaliées.

Les images seronts publiées (Push) sur l'url prédéfini de harbor ayant le format suivant :

`<REGISTRY_URL>/<SLUG_PROJET>/<IMAGE_NAME>/<TAG>`

Exemple: `harbor.dso.cpin.numerique-interieur.fr/mi-monprojet/monimage-backend:v2`

> *La signature des images est optionnelle : elle permet de garantir leur origine. Pour en savoir plus, consultez [la signature des images](/guide/images-sign).*

Harbor est également accessible aux utilisateurs afin de pouvoir vérifier les analyses de sécurité des images de conteneurs.
