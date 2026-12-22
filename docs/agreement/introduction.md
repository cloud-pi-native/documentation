# L'offre Cloud Pi Native

La Direction de la Transformation Numérique du Ministère de l'Intérieur et des Outre-mer propose une offre de services autours de plusieurs instances de la plateforme *(PAX / Cloud π)* à destination des *administrations* ou des *entreprises de services numériques* travaillant pour leur compte.
Cette offre de services est une implémentation du produit *Hexaforge* pour le Ministère de l'intérieur ainsi qu'un accompagment dédié aux spécificités des infrastructures ministériel.

> __:warning: Attention, les seuls bénéficiaires de cette offre managée sont les administrations ou leurs ESN partenaires.

Vous pouvez consulter [la documentation détaillée](https://github.com/cloud-pi-native/embarquement-autoformation) du processus d'embarquement sur cette offre.

**Votre point de contact** : dtnum-brm-contacts@interieur.gouv.fr

## Introduction

Avec l’adoption de la doctrine « Cloud au centre », le gouvernement français fait du Cloud un prérequis pour tout nouveau projet numérique au sein de l’État ou refonte substantielle de l’architecture applicative existante.

**Objectif** : Accélérer la transformation numérique au bénéfice des usagers et dans le strict respect de la cybersécurité et de la protection des données des citoyens et des entreprises.

L'offre *interministérielle* Cloud π Native, offre les services d'une plateforme *DevSecOps* complète afin de suivre le cycle de vie complet de son projet.
La philosophie de l'offre est de créer une chaîne collaborative étendue entre l'équipe de développement et l'hébergement, qui s'appuient sur :
* Un socle d'intégration à la main des développeurs, appelé chaine primaire.
* Un service côté infrastructure étatique effectuant la recompilation du code et l'automatisation des déploiement, appelé chaîne secondaire.

La chaîne secondaire a également la charge de mesurer la qualité du code et la conduite d'audits automatisés à chaque build/déploiement contribuant à l'homologation en continu de l'application.

L'usage de standards industriels largement distribués tel que kubernetes, Gitops et la sécabilité de l'offre, permettent un transfert facilité depuis et vers d'autres solutions d'hébergement kubernetes telles que les Clouds Publics.

Lorsque que l'équipe projet est prête avec une première base de code fonctionnelle, il est possible de l'intégrer sur l'offre Cloud π Native.

Vous trouverez le détail de cette offre [ici](https://cloud-pi-native.fr/platform/introduction.html)

Le cadre interministériel d'utilisaton de l'offre est disponible à l'emplacement suivant : <https://github.com/cloud-pi-native/cct-cloud-native>

Dés que les [prérequis](https://cloud-pi-native.fr/agreement/support.html) sont présents, la souscription à l'offre Cloud π Native est possible en suivant les étapes suivantes :
 - Contacter l’adresse suivante pour faire une demande: dtnum-brm-contacts@interieur.gouv.fr
 - Après acceptation de la demande, l'équipe [Accompagnement](https://cloud-pi-native.fr/agreement/introduction.html#accompagnement) prendra contact avec vous pour la phase d'accompagnement.

Enfin, le déploiement s'effectue sur différentes cibles d'hébergement possibles :

**Vision d'ensemble de l'offre de services:**

![vision](/img/global-vision.png)

Comme mentionné dans le schèma, l'offre de services comprend si vous le souhaitez l'infrastructure hébergeant vos applicatifs.
Cette infrastructure peut-être :
 - Un socle Kubernetes/Openshift mutualisé dans la zone "Non Protégé" (NP) du ministère de l'Intérieur.
 - Un socle Kubernetes/Openshift dédié dans la zone "Non Protégé" (NP) ou la zone "Diffusion Restreinte (DR) du ministère de l'intérieur.
 - Un socle Kubernetes directement gérés par l'équipe projet.

Le choix de la cible est au cas par cas et fait lors des premières phases d'échange.

## Accompagnement

Comme mentionné plus haut, à la souscription de l'offre Cloud π Native, une équipe accompagnement sera le vis-à-vis du projet et assurera :
- Un [accompagnement](/agreement/support) rapproché aux projets pour que l'utilisation de l'offre se réalise dans des conditions optimales.
- Le parcours technique d'embarquement sur l'offre Cloud π Native qui s'articule sur trois niveaux :
  * Démarche autonome (Kit d'autoformation, tutoriels, etc. )
  * Démarche d'accompagnement à l'initialisation ( "Service Team" )
  * Formation et certification d'acteurs externes

Les ressources d'accompagnement étant limitées, l'embarquement est conditionné à des prérequis techniques et ou organisationnels [prérequis](/platform/compatibility) pour embarquer sur l'offre Cloud π Native de façon sereine et optimale.

Typiquement, l'équipe doit être dans un parcours de montée en compétences à l'agilité et à la conteneurisation/Kubernetes.

## Embarquement technique

Un parcours technique d'apprentissage permettant de valider les prérequis et d'intégrer les bonnes pratiques permet à nos clients d'appréhender l'offre Cloud π Native.

![parcours_apprentissage](/img/learning-process.png)

- Étape 1 : [Matrice de compétences](/platform/skills-matrix) Des technologies à connaître pour utiliser l'offre Cloud π Native
- Étape 2 : vérification de l'éligibilité de son application avec le modèle Cloud Native Application [prérequis](/platform/compatibility) technique liée à l'offre. Les équipes Cloud π Native [accompagnent](/agreement/support) les équipes projets sur cette étape afin d'apporter conseils et qualification des architectures et maturité technique des équipes.
- Étape 3 : prise de connaissance des [bonnes pratiques](/guide/best-practices) et expérimentation avec une série de tutoriels [tutoriels](/guide/tutorials) afin de faire ses premiers pas avec l'offre
- Étape 4 : [Embarquement](/guide/get-started) de l'application sur l'offre
- Étape 5 : félicitations ! Vous êtes maintenant un utilisateur de la plateforme Cloud π Native et votre application peut passer en production via les principes d'[exploitation et observabilité](/agreement/exploitation) de vos projets.

Pour la prise en main de la console et des outils, un parcours de formation en six travaux pratiques est proposé. Il est à suivre dans cet ordre (détail dans les [tutoriels](/guide/tutorials#parcours-de-formation)) :

1. [Gestion de projet](https://github.com/cloud-pi-native/formation-cpin-gestion-projet)
2. [Dépôt applicatif](https://github.com/cloud-pi-native/formation-cpin-repo-applicatif)
3. [Harbor et Trivy](https://github.com/cloud-pi-native/formation-cpin-harbor-trivy)
4. [Déploiement](https://github.com/cloud-pi-native/formation-cpin-deploiement)
5. [Gestion des secrets](https://github.com/cloud-pi-native/formation-cpin-gestion-secret)
6. [Observabilité](https://github.com/cloud-pi-native/formation-cpin-observabilite)

À tout moment, vous pouvez consulter la [documentation détaillée](/platform/introduction) de la plateforme Cloud π Native, son architecture et les services proposés.

Enfin notre [FAQ](/agreement/faq) permet de lister les questions fréquentes de nos clients, et des exemples pour réaliser des bouchons (S3, SMTP, ...).

## Contact

Pour toute information ou demande, veuillez nous contacter à l'adresse suivante : <dtnum-brm-contacts@interieur.gouv.fr>. Nous vous recontacterons au plus vite dès la réception du mail.
Si vous faites déjà parti des beta testeurs et que vous souhaitez poser des questions ou avoir de l'accompagnement, veuillez nous contacter directement via le serveur Mattermost prévu à cet effet (si vous n'avez pas été ajouté au serveur Mattermost, veuillez contacter l'adresse mail précédente).
