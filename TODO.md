# TODO documentation

Modifications identifiées lors de l'audit de la documentation (22/12/2026) et **non réalisées**. Le plan complet est dans `Claude outputs/audit-documentation-cpin.md` (ignoré par git).

## Partie administration (reportée)

- [ ] `docs/administration/organisations.md` : supprimer la page (organisations supprimées depuis la v9) et son entrée dans `docs/.vitepress/sidebar.json`.
- [ ] `docs/administration/introduction.md` : retirer Organisations et Quotas ; ajouter Rôles, Jetons, Chaînes de service, Réglages système ; corriger « Jounaux » (aussi dans `sidebar.json`).
- [ ] `docs/administration/environnements.md` : retirer les quotas (intro, étape 2, mise à jour). L'image `environnement_creation.png` reste en l'état (décision : références OVH acceptables côté administration, mais elle montre encore les quotas).
- [ ] `docs/administration/plugins.md` : indiquer que depuis la console 9.29.0 le backend ne charge plus de plugins externes ; remplacer « Mes services » par « Services externes » (ligne 17).
- [ ] `docs/administration/zones.md` et `environnements.md` : le texte dit `formation-app` alors que les captures montrent `formation-ovh`. Aligner texte et captures.

## Guide d'installation (conservé en l'état)

- [ ] `docs/installation/` décrit `install.yaml`, absent du `socle` (remplacé par `install-gitops.yaml`). Écarts : cluster d'administration avec Vault et Argo CD requis, Kubernetes supporté (pas seulement OpenShift), Kubed retiré, versions d'images anciennes, références Bitnami (`configuration.md`, `installation.md`, `versions.md`). Référence : `https://github.com/cloud-pi-native/socle/blob/main/INSTALL.md` et `versions.md`.
- [ ] Ancres cassées : `configuration.md:196`, `installation.md:5, 27`, `versions.md:19, 22`, `uninstallation.md:56`.

## Changelog

- [ ] `docs/guide/changelog.md` : s'arrête à la v9 (février 2025). Compléter jusqu'à la dernière version, ou renvoyer vers `CHANGELOGS/` du dépôt `console`. Versions à couvrir à définir.

## Section 2 (contradictions) : points restant à vérifier

- [ ] `docs/guide/secrets-vault.md:21` : le cubbyhole est dit « commun à tous les projets ». Il est privé à chaque jeton (garder la consigne de ne pas l'utiliser).
- [ ] `docs/guide/secrets-vault.md:156` : `<organisation>-<nom du projet>` devient le slug du projet ; `mi-vaultdemo` ne correspond pas à `mi-demovault`.
- [ ] `docs/guide/best-practices.md:249` : les flux sont laissés au projet, alors que des règles Kyverno automatiques autorisent déjà le même namespace, l'ingress, le logging et le monitoring (`agreement/kyverno.md`).
- [ ] `docs/guide/best-practices.md:47` vs `docs/platform/compatibility.md:10` : préciser « racine en lecture seule, écriture par volume monté ».
- [ ] `docs/agreement/labels-list.md` duplique la section labels de `best-practices.md` et n'est pas dans le menu : garder une seule source.
- [ ] `docs/guide/images-sign.md:95` : l'image `bitnami/cosign:2.4.1-debian-12-r0` n'est plus disponible en tag versionné sur `docker.io/bitnami` (depuis le 28/08/2025).
- [ ] `docs/agreement/mocks.md` : page obsolète (« A mettre à jour » dans la page), retirée du menu ; bouchon MinIO à remplacer (voir « Divers »).

## Section 4 : formation (autres dépôts, manuel)

- [ ] `formation-cpin-repo-applicatif`, `deploiement`, `gestion-secret`, `harbor-trivy`, `observabilite` : lien mort `formation-cpin-repo-applicatif/tree/tuto` dans les README (branche inexistante, utiliser `main`).
- [ ] `formation-cpin-harbor-trivy/README.md:51` : le tag annoncé est `tuto`, celui du TP est `main`.
- [ ] `formation-cpin-deploiement/templates/secret.yaml` : mot de passe en base64, donc lisible. L'annoncer comme volontaire et temporaire, ou le chiffrer.
- [ ] `formation-cpin-deploiement` : le chart n'a pas les labels `app`, `env`, `tier` exigés par Kyverno en production.
- [ ] `formation-cpin-gestion-secret/sops/img/cle-sops-clusters.png` : ancien domaine en `.com`.
- [ ] PDF « Formation technique v0.3 » : p. 31 `.gitlab-ci-dso.yaml` → `.yml` ; p. 44 annotation ou label `exposition` à confirmer ; p. 74 certification par formulaire Google, le site renvoie vers une démarche simplifiée.

## Autres dépôts (section 1.6, manuel)

- [ ] `helm-projects-mocks` : `Chart.yaml` (nom `dso-chart-ovh`, description), `README.md:3`, `values.yaml:257` (`env: ovh`).
- [ ] `exemples_ServiceTeam` : `.sops.yaml`, `secrets/sops/` (dossiers et fichiers `ovh`), `sso/keycloak/values.yaml:1`.

## Section 5 : reste

- [ ] `docs/guide/logs/loki.md` : vérifier la relecture des définitions de labels.
- [ ] `docs/agreement/faq.md` : vérifier la phrase tronquée signalée vers la ligne ~117. (Les sections PostgreSQL via opérateur, logs et métriques sont maintenant remplies.)

## Analyse des tickets support : points en attente de réponse

ArgoCD :
- [ ] Synchronisation automatique : `docs/guide/environments-management.md` (section « Synchronisation ArgoCD ») dit qu'on peut la désactiver, alors que le support indique qu'elle est imposée sur la nouvelle gestion des applications (tickets #650, #656) et que `docs/guide/deployment-with-argo.md` dit que le script de migration l'active. Confirmer le comportement réel par version, puis harmoniser.
- [ ] Tableau des actions ArgoCD autorisées sur un déploiement v2 et sur un déploiement historique (édition de ressource, scale, restart, pause/resume, création de job, suppression de pod, logs) pour `docs/guide/rbac/argocd.md`. À confirmer avec l'équipe socle (ticket #1389).
- [ ] FAQ : astuce du CronJob suspendu pour les opérations ponctuelles en l'absence de `kubectl` (ticket #524), à ajouter si souhaité.

Opérateurs (page `docs/platform/operators.md`) :
- [ ] Valider la liste des opérateurs et services réellement fournis aux projets (CloudNativePG et plugin Barman Cloud, opérateur SOPS, Vault Secrets Operator, cert-manager, Strimzi, KEDA ?, PGEdge ?, trust-manager ?) et si cela varie entre cluster mutualisé et cluster dédié. Les tickets citent aussi PGEdge (#1421, #1422) et KEDA, sans statut clair d'offre.
- [ ] Préciser la politique de cert-manager : `Issuer` namespacé autorisé, `ClusterIssuer` refusé (ticket #1281) ; HTTPS automatique et classe d'ingress par défaut (ticket #569).
- [ ] Compléter l'exemple CloudNativePG de la FAQ : `ObjectStore` complet, `ScheduledBackup`, limite connue de la politique de rétention (`retentionPolicy`) sur certains stockages S3 (tickets #535, #559). Valider l'exemple avec la version réellement installée.
- [ ] Où retrouver la version d'un opérateur côté projet (dashboard Trivy Operator, ticket #1468) : confirmer.

Observabilité :
- [ ] Rétention : `docs/agreement/observability.md` annonce 6 mois pour les logs et 1 an (prod) pour les métriques. Un ticket de 2024 parlait de 7 jours glissants (ancienne solution Kibana) et le ticket #1266 (octobre 2026) évoque une saturation du stockage S3 de Loki et un « sujet rétention / limite de débit » en suspens. Confirmer les durées réelles (logs, métriques prod et hors prod) et les limites de débit.
- [ ] Contrainte sur le nom d'un environnement pour l'observabilité (« pas de tiret », ticket #105 de 2024) : toujours valable ? Et prérequis d'activation (environnement vide pour initialiser les composants).
- [ ] PodMonitor / ServiceMonitor : labels et sélecteurs attendus pour que la collecte fonctionne (ticket #1180) ; ServiceMonitor ou VMServiceScrape qui reste en `Progressing` dans ArgoCD (tickets #1417 et #1418, en attente).
- [ ] Métriques uniquement sur les environnements de type production sur le cluster de formation (ticket #567) : comportement voulu ? Dashboards de sécurité par défaut absents (ticket #570).
- [ ] Alertes `PrometheusRule` non visibles dans Grafana (tickets #889, #1157) : retirer la mention de l'anomalie dans `docs/guide/alerting.md` quand elle sera corrigée. Idem pour l'envoi d'e-mails si un SMTP est configuré (ticket #1159).
- [ ] `docs/guide/rbac/grafana.md` : section de dépannage (erreur 400 avec le double rôle lecture seule et lecture-écriture, « You don't have permission to access this tenant », effet du reprovisionnement qui réapplique les droits) : à confirmer avec le correctif de la console 9.28.
- [ ] Dynatrace : INTERNE tant que l'offre n'est pas publique.

Stockage et sauvegardes :
- [ ] Fenêtre de sauvegarde nocturne (2 h à 4 h, confirmée) : préciser si possible le fuseau horaire et la liste exacte des services touchés (le ticket #1111 cite le registry et le coffre de secrets). Rédiger la procédure de restauration dans `docs/agreement/exploitation.md` (section « Sauvegarde et restauration »).
- [ ] Confirmer que les volumes persistants sont bien en `ReadWriteOnce` par défaut et lister les classes de stockage disponibles.

CI et build d'images :
- [ ] Limite de requêtes Docker Hub (erreur 429) : comment un projet doit-il récupérer ses images de base (projet proxy-cache Harbor ? variable injectée ?). Le modèle Kaniko du catalogue ne configure pas de miroir. À documenter dans `docs/services/artefacts.md` une fois confirmé.
- [ ] Limites des runners : valeurs actuelles de mémoire par job, durée de conservation des artefacts (le support cite environ 30 min pour le secret `read_secret`), et possibilité de surcharger la mémoire (`KUBERNETES_MEMORY_LIMIT`). À documenter dans `docs/services/gitlab.md` (section « Limites et bonnes pratiques de build »).
- [ ] Erreur 504 au push d'images volumineuses : cause et piste à documenter dans `docs/guide/troubleshooting.md` (tableau « Pipeline en échec »).
- [ ] Concurrence des builds : le support a déjà recommandé de limiter à 2 builds en parallèle (ticket #64), à confirmer.
- [ ] Faire retirer ou documenter le modèle `.buildkit:build-push` du catalogue `gitlab-ci-catalog`, alors que seul Kaniko est validé.

## Section 6 : sujets manquants

- [ ] Nouvelle page « PAX et MI : les différences » (PDF de formation p. 72) : S3 (service Gen2 au MI, S3 externe ou MinIO sur PAX), sortie réseau (proxy/INES au MI, directe sur PAX), certificats des domaines internes et CDS propres au MI, Passage2 et INES absents de PAX, Kubernetes proche d'OpenShift sur PAX avec des différences de sécurité, un déploiement réussi sur PAX ne garantit pas un déploiement identique au MI.
- [ ] Page « Exposer son application » créée (`docs/guide/expose-application.md`) sans les détails internes (CDS, FIP, contrôleur d'ingress, différences entre plateformes). À compléter plus tard si souhaité : wildcard DNS par cluster (onglet Clusters), valeurs du label `exposition` à publier par type de cluster, exemple de sidecar mTLS. Les détails internes sont dans `doc_interne`.
- [ ] Glossaire : définir CDS et INES (développés à fournir). NP (Non Protégé) et DR (Diffusion Restreinte) sont définis dans `agreement/introduction.md`.
- [ ] Zones : harmoniser « Usuelle », « NP », « NR », « Défaut » et « DSO ».
- [ ] `docs/guide/secrets-management.md:7` : « SecNumCloud MIOM » alors que le PDF (p. 7) parle de « garanties équivalentes ».
- [ ] Contenus vides : `docs/platform/roadmap.md` ; « À COMPLÉTER » dans `docs/certification/certification.md:21, 49`.
- [ ] `docs/platform/compatibility.md` : deux sections « Prérequis techniques ».
- [ ] `docs/services/gitlab.md:94` présente `infra-apps` comme le dépôt d'infrastructure du projet ; la formation le dit inutilisé.

## Section 7 : images inutilisées (liens et coquilles faits)

- [ ] 28 images ne sont référencées par aucune page (vérifié avec `git grep` sur le nom de fichier). Le dossier `guide/kibana/` (9 fichiers) est déjà supprimé. Reste à supprimer après validation :
  - `docs/public/img/guide/kibana_authorize_access.png`
  - `docs/public/img/guide/kibana_login_openshift.png`
  - `docs/public/img/tuto/2tuto-acces-services.png`
  - `docs/public/img/tuto/2tuto-commander-projet.png`
  - `docs/public/img/tuto/2tuto-creer-projet-termine.png`
  - `docs/public/img/tuto/2tuto-creer-projet.png`
  - `docs/public/img/tuto/3tuto-depots-ajouter-gitlab-ci.png`
  - `docs/public/img/tuto/3tuto-depots-ajouter-ok.png`
  - `docs/public/img/tuto/3tuto-environnement.png`
  - `docs/public/img/tuto/4argocd-app-details.png`
  - `docs/public/img/tuto/4argocd.png`
  - `docs/public/img/tuto/etat-services.png`
  - `docs/public/img/guide/roles/membres.png`
  - `docs/public/img/guide/roles/recap_membres_projet.png`
  - `docs/public/img/iam/console-home.png`
  - `docs/public/img/iam/gitlab-group-members.png`
  - `docs/public/img/environnement/create-env.png`
  - `docs/public/img/guide/grafana_dashboard_submenu.png`
  - `docs/public/img/guide/services/configuration-plugins.png`
  - `docs/public/img/team/permission-environnement.png`
  - `docs/public/img/agreement/acces_services_observabilité.png`
  - `docs/public/img/gitlab.svg`
  - `docs/public/img/sonarqube.svg`
  - `docs/public/img/vault.svg`
  - Partie administration, à traiter avec l'administration : `docs/public/img/console_admin/cluster_liste.png`, `docs/public/img/console_admin/quota_creation.png`, `docs/public/img/environnement/quota-env.png`
- [ ] Coquille « Jounaux » restante, côté administration : `docs/.vitepress/sidebar.json:305` et `docs/administration/introduction.md:14`.
- [ ] Images à refaire, laissées en l'état : `onboarding-process.png`, `cluster-env.png`, `mocks-argo.png` (références OVH).

## Harbor : points en attente de réponse

- [ ] Génération automatique du SBOM dans Harbor (ticket #629) : confirmer si activée, puis le documenter.
- [ ] Proxy cache Harbor (ticket #634) : confirmer s'il est proposé aux projets (et comment) pour contourner la limite Docker Hub.
- [ ] Rétention des images : confirmer la règle par défaut (nombre de tags conservés par dépôt) avant de la documenter.
- [ ] Procédure officielle de demande d'un robot Harbor en pull pour un usage externe (#216, #1186).
- [ ] Vérifier la section « Dépannage » de `docs/services/artefacts.md` (reprovisionnement pour régénérer secrets et robots) avec l'équipe d'exploitation.

## Divers : points en attente de réponse

- [ ] Import / export de projets GitLab (tickets #360, #363, #366) : les demandes passaient par l'octroi du rôle Maintainer avec droit d'import. Confirmer la procédure actuelle (RBAC ≥ 9.29.0, limite de taille) avant de la documenter.
- [ ] HPA : confirmer que le metrics-server est disponible sur tous les clusters (y compris dédiés) avant d'affirmer que l'HPA fonctionne partout (tickets #185, #223).
- [ ] Garage remplace MinIO (dépôt `cpin-serviceteam-garage`) : relire `docs/agreement/mocks.md` (section « Bucket S3 » réécrite d'après le README ; endpoint exact, path-style, taille du PVC et prérequis Kyverno/quotas non documentés dans le dépôt), retirer le bouchon MinIO du chart `helm-projects-mocks`, mettre à jour le chart `mock-data-tooling-minio` cité dans `docs/guide/tutorials.md`, et la page encore marquée « A mettre à jour » (références Passage2 à revoir).
- [ ] Export de configuration d'un Keycloak déployé par un projet (`kc.sh export`, ticket #706) : pas de solution documentée, à étudier.

## Contrôles finaux

```bash
git grep -n -i -I ovh -- docs README.md
git grep -n -I 'numerique-interieur\.com' -- docs        # seul support.dev doit rester
git grep -n 'console/reader' -- docs
npx vitepress build docs                                  # signale les liens internes morts, pas les ancres
# Lancer depuis un terminal dont le chemin commence par « C:\ » en majuscule : avec « c:\ » le build échoue (erreur 'imports').
# `pnpm run build` échoue actuellement (« packages field missing or empty » : pnpm-workspace.yaml).
```
