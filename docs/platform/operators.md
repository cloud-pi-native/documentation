# Opérateurs et ressources du cluster

Un **opérateur** Kubernetes est un composant qui gère automatiquement un type de service (base de données, bus de messages, certificats, secrets…) à partir de ressources déclaratives, appelées *CRD* (par exemple `Cluster` pour CloudNativePG ou `SopsSecret` pour SOPS).

## Principe

- Les opérateurs sont **installés, mis à jour et exploités par l'équipe de la plateforme**. Un projet ne peut pas installer lui-même un opérateur.
- Un opérateur est installé **au niveau du cluster** : son installation ou sa montée de version concerne tous les projets du cluster. Elles sont donc planifiées et coordonnées, ce qui demande des délais.
- Les ressources qui s'appliquent à **l'ensemble du cluster** (CRD, `ClusterRole`, `ClusterRoleBinding`, `ClusterIssuer`…) ne peuvent pas être créées par un projet. Vos projets peuvent créer des ressources limitées à leur namespace (par exemple `Role`, `RoleBinding`, `Issuer`).
- Les opérateurs disponibles et leur version **peuvent différer d'un cluster à l'autre** (cluster mutualisé ou dédié, plateforme).

## Opérateurs et services courants

| Besoin | Opérateur / service | Pour en savoir plus |
| --- | --- | --- |
| Base de données PostgreSQL | CloudNativePG (avec le plugin Barman Cloud pour les sauvegardes vers un stockage S3) | [FAQ](/agreement/faq#comment-deployer-une-base-postgresql-via-un-operateur) |
| Secrets chiffrés dans Git | Opérateur SOPS (`SopsSecret`) | [Gestion des secrets avec SOPS](/guide/secrets-management) |
| Secrets stockés dans Vault | Vault Secrets Operator (`VaultStaticSecret`) | [Gestion des secrets avec Vault](/guide/secrets-vault) |
| Certificats | cert-manager | À demander au support selon le besoin |
| Bus de messages Kafka | Strimzi | À demander au support selon le cluster |

> Cette liste donne les opérateurs les plus utilisés. Pour savoir ce qui est installé sur le cluster de votre environnement, ou connaître la version d'un opérateur, consultez le [dashboard Trivy Operator](/guide/dashboardsecurite) dans Grafana ou demandez-le au support.

## Erreurs courantes

- **`no matches for kind …`** ou **`could not find <groupe>/<ressource>`** dans ArgoCD (par exemple `SopsSecret` ou `barmancloud.cnpg.io/ObjectStore`) : l'opérateur, ou l'un de ses composants (comme le plugin Barman Cloud), n'est pas installé sur le cluster cible. Ouvrez un ticket en indiquant le cluster, l'opérateur et la ressource concernée.
- **L'opérateur « ne fait rien »** (le champ `status` de la ressource reste vide) : vérifiez que l'opérateur est bien installé sur le cluster et qu'il surveille le namespace de votre projet.
- **Création d'une ressource à l'échelle du cluster refusée** : ces ressources sont réservées à la plateforme. Utilisez l'équivalent limité au namespace (par exemple un `Issuer` plutôt qu'un `ClusterIssuer`) ou ouvrez un ticket pour exposer votre besoin.

## Demander un opérateur ou une évolution

Ouvrez un ticket auprès de la Service Team (voir [Accompagnement](/agreement/support)) en précisant :

- le **cluster** et l'**environnement** concernés ;
- l'**opérateur** et la **version** souhaités, et ce qu'il doit permettre ;
- la **justification** et l'échéance.

La demande est instruite par l'équipe de la plateforme, puis planifiée. Quelques règles :

- un opérateur dont la version présente des vulnérabilités connues n'est pas installé ;
- sur un **cluster mutualisé**, l'ajout d'un opérateur tiers qui ne fait pas partie de l'offre n'est pas accepté sans validation préalable, car il concerne tous les projets du cluster ;
- une demande d'évolution du socle peut aussi être proposée en ouvrant une issue sur le dépôt de la plateforme (voir [Contribuer](/contribution/contribute)).
