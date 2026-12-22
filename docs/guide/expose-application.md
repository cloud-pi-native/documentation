# Exposer son application

Cette page explique comment rendre une application accessible depuis l'extérieur de son namespace (Internet, réseau interministériel, etc.), et que vérifier quand une URL ne répond pas.

## Principe

L'exposition d'une application se déclare dans votre dépôt d'infrastructure avec une ressource `Ingress`, déployée par ArgoCD dans le namespace de votre environnement (voir [Déploiement de votre application](/guide/deployment-with-argo)).

Les éléments suivants sont fixés lors de la **demande d'hébergement** (voir [Accompagnement](/agreement/support)) :

- le type d'exposition de chaque environnement (Internet, réseau interministériel, etc.) ;
- le **nom de domaine** de chaque environnement et les certificats associés.

L'`Ingress` ne fait que relier ce nom de domaine à votre `Service` : l'exposition effective dépend de la configuration prévue pour votre cluster.

## Exemple d'Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: mon-application
  labels:
    app: mon-application
    env: dev
    tier: frontend
    exposition: internet # voir « Le label exposition » ci-dessous
spec:
  rules:
    - host: mon-application.exemple.fr # nom de domaine communiqué pour l'environnement
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: mon-application
                port:
                  number: 8080
```

Utilisez `pathType: Prefix` (ou `Exact`) pour déclarer vos chemins. Les labels `app`, `env` et `tier` sont exigés sur toutes les ressources par les [règles Kyverno](/agreement/kyverno).

## Le label `exposition`

Le label `exposition` d'un `Ingress` indique **par quel point d'entrée** l'application est exposée.

- Sa valeur doit correspondre à l'exposition prévue pour votre environnement dans la demande d'hébergement.
- Elle dépend aussi du cluster sur lequel vous déployez : tous les clusters ne proposent pas tous les types d'exposition. Par exemple, `exposition: internet` ne fonctionne que si le cluster dispose d'un point d'entrée depuis Internet ; sur un cluster qui n'en dispose pas, l'URL ne répondra pas.
- Si le label est absent, c'est l'exposition par défaut du cluster qui s'applique. Si une exposition par défaut vous convient, vous pouvez donc retirer le label.
- Un label qui ne correspond pas à l'exposition du cluster est une cause fréquente d'URL qui ne répond pas.

En cas de doute sur la valeur à utiliser pour votre cluster, demandez-la au support.

## Règles à respecter

- **Un projet, un namespace par environnement.** Un même nom de domaine ne peut pas être partagé entre plusieurs namespaces (par exemple avec des chemins différents) : la route est alors refusée (`HostAlreadyClaimed`). Regroupez les `Ingress` qui partagent un nom de domaine dans le même namespace, ou utilisez un nom de domaine distinct par namespace.
- **N'utilisez pas de `Service` de type `LoadBalancer`.** C'est une pratique interdite sur la plateforme : l'exposition passe uniquement par un `Ingress`. Un tel service consomme des ressources réseau limitées du cluster et peut bloquer le déploiement de votre environnement.
- **Authentification par certificat client (mTLS).** Le point d'entrée d'un cluster mutualisé est partagé entre tous ses projets : il n'est pas possible de restreindre un échange mTLS à un seul pod de votre application. Si vous avez ce besoin, il doit être géré dans votre application (par exemple avec un proxy en *sidecar*) ; contactez le support pour en discuter.
- **Contrôle de disponibilité.** Les équipements en amont de la plateforme peuvent vérifier la disponibilité de votre URL en interrogeant la racine `/` (requête `HEAD`). Si votre application répond par une erreur sur `/`, l'URL peut être considérée comme indisponible : faites en sorte que `/` réponde normalement (code 2xx ou 3xx).
- **Redirections** (par exemple de `/` vers une page d'accueil) : gérez-les dans votre application.

## Mon URL ne répond pas

| Symptôme | Vérifications |
| --- | --- |
| `503` alors que l'application est `Healthy` dans ArgoCD | Le service n'a aucun pod prêt derrière lui : vérifiez dans ArgoCD que le déploiement n'est pas à 0 réplica et que les pods sont prêts (voir [Dépannage](/guide/troubleshooting#application-inaccessible-502-503)). |
| La route est refusée (`HostAlreadyClaimed`) | Le nom de domaine est déjà utilisé dans un autre namespace, par exemple un ancien environnement qui n'a pas été supprimé : voir les règles ci-dessus. |
| Timeout, ou l'URL ne répond pas alors que l'application fonctionne | Vérifiez que le label `exposition` correspond au type d'exposition de votre cluster et que le nom de domaine est celui prévu pour l'environnement. |
| Le problème persiste | Ouvrez un ticket en précisant l'URL, l'environnement, le cluster, l'heure du test et le résultat obtenu (message d'erreur ou code HTTP). |
