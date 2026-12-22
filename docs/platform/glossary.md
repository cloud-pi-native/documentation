# Glossaire

| Nom           | Description                                                                                                    |
| ------------- | -------------------------------------------------------------------------------------------------------------- |
| Argocd        | Service de déploiement automatique (GitOps)                                                                    |
| Chaîne primaire   | Socle d'intégration à la main des développeurs (côté équipe projet, accessible depuis Internet) |
| Chaîne secondaire | Chaîne côté infrastructure étatique : elle récupère le code (synchronisation « tirée »), le recompile, automatise les déploiements, mesure la qualité du code et conduit des audits automatisés à chaque build/déploiement |
| Console       | Application web permettant de consommer la plateforme (en quelque sorte le cerveau)                            |
| CPiN          | Cloud π Native, nom du produit et de la plateforme ; la console s'appelle « Console CPiN »                     |
| DSO           | DSO pour DevSecOps est le nom communément utilisé par les équipes Cloud Pi Native pour parler de la plateforme |
| Dépôt externe | Dépôt de code sur lequel travaillent les utilisateurs au quotidien                                             |
| Dépôt interne | Dépôt de code interne de la plateforme vers lequel est cloné le dépôt externe                                  |
| GitLab        | Service d'hébergement de code source et service de CI/CD                                                       |
| Gitops        | Système de déploiement via l'observation de code source dans un dépôt                                          |
| Harbor        | Service d'hébergement d'image de conteneur                                                                     |
| Hexaforge     | Produit sur lequel repose l'offre de services Cloud π Native du Ministère de l'Intérieur                       |
| Keycloak      | Fournisseur d'identité (IdP) central de la plateforme, utilisé par tous les outils en OIDC                     |
| Kyverno       | Moteur de politiques appliquant des règles (labels, sécurité) sur les ressources Kubernetes des clusters       |
| MI / MIOM     | Ministère de l'Intérieur et des Outre-mer                                                                      |
| Nexus         | Service d'hébergement d'artefacts (ex: lib npm)                                                                |
| Passage2      | Service d'authentification unique (SSO) du ministère              |
| PAX           | Plateforme d'accélération : environnement Cloud π Native hébergé sur un cloud public, accessible depuis Internet et non relié aux réseaux interministériels. Il permet d'anticiper les premiers tests avant le déploiement au ministère |
| RIE           | Réseau interministériel de l'État                                                                              |
| Services externes | Services DSO accessibles hors de la console (GitLab, Vault, Grafana, Harbor, ArgoCD, SonarQube, etc.), depuis l'onglet **Services externes** d'un projet |
| Sonarqube     | Service d'analyse de la qualité de code                                                                        |
| SOPS          | Outil de chiffrement de secrets, permettant de versionner un secret chiffré dans Git                           |
| Trivy         | Service d'analyse de CVE dans les images de conteneur                                                          |
| Vault         | Service d'hébergement de secrets                                                                               |
