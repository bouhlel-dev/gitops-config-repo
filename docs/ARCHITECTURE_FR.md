# Architecture du projet GitOps

Ce document explique le fonctionnement complet du projet GitOps en français.

Le projet sépare le **code de l’application** du **déploiement Kubernetes** :

- `gitops-app-repo` contient le code FastAPI, les tests, le Dockerfile et le pipeline CI.
- `gitops-config-repo` contient les manifestes Kubernetes, les objets Argo CD, les overlays Kustomize et la configuration de monitoring.

## Principe GitOps

Dans ce projet, Git est la source de vérité.

Cela signifie que l’état souhaité du cluster Kubernetes est décrit dans le dépôt `gitops-config-repo`. Lorsqu’un changement est mergé dans ce dépôt, Argo CD détecte la différence entre Git et le cluster, puis synchronise le cluster avec l’état défini dans Git.

Ainsi, aucune personne ne déploie manuellement l’application avec `kubectl`. Le déploiement est automatisé, traçable et reproductible.

## Flux de déploiement

```mermaid
flowchart LR
    A[Développeur] --> B[gitops-app-repo]
    B --> C[GitHub Actions CI]
    C --> D[Lint et tests]
    C --> E[Build Docker]
    C --> F[Scan Trivy]
    C --> G[Publication GHCR]
    C --> H[Signature Cosign]
    C --> I[Pull Request config-repo]
    I --> J[Merge de la Pull Request]
    J --> K[Argo CD]
    K --> L[Cluster kind Kubernetes]
    L --> M[Argo Rollouts]
    M --> N[Prometheus]
    N --> O[Grafana]
    N --> P[Analyse du canary]
    P --> Q[Rollback automatique]
```

## Étapes détaillées

### 1. Modification du code

Un développeur modifie le code de l’application dans `gitops-app-repo`, puis pousse ses modifications sur la branche `main`.

### 2. Exécution de la CI

GitHub Actions lance automatiquement le pipeline CI.

Le pipeline exécute :

- `ruff format --check`
- `ruff check`
- `pytest`

Les tests sont exécutés dans la même image Python de base que celle utilisée pour construire l’image de production.

### 3. Construction de l’image Docker

Si les tests passent, GitHub Actions construit une image Docker.

Le tag de l’image est le SHA court du commit Git :

```text
ghcr.io/bouhlel-dev/gitops-demo:<commit-sha>
```

Cela permet de relier chaque image à un commit précis.

### 4. Analyse de sécurité

L’image est analysée avec Trivy.

Le pipeline échoue si l’image contient une vulnérabilité de niveau HIGH ou CRITICAL qui possède un correctif disponible.

### 5. Publication sur GHCR

L’image validée est publiée sur GitHub Container Registry :

```text
ghcr.io/bouhlel-dev/gitops-demo
```

### 6. Signature de l’image

L’image est signée avec Cosign en mode keyless.

La signature utilise l’identité du workflow GitHub Actions, grâce à un token OIDC temporaire. Il n’y a donc pas de clé privée stockée dans un secret.

### 7. Promotion vers le dépôt de configuration

La CI met à jour le tag de l’image dans `gitops-config-repo` avec Kustomize.

Ensuite, elle vérifie que le nouveau tag apparaît bien dans les rendus des overlays `dev` et `prod`, puis elle crée une Pull Request.

Le merge de cette Pull Request constitue l’autorisation de déploiement.

### 8. Synchronisation par Argo CD

Argo CD surveille le dépôt `gitops-config-repo`.

Lorsqu’un nouveau commit est mergé, Argo CD compare l’état désiré dans Git avec l’état réel du cluster Kubernetes, puis applique les changements nécessaires.

### 9. Déploiement canary

Argo Rollouts déploie la nouvelle version progressivement :

```text
10% → 30% → 60% → 100%
```

À chaque étape, une partie du trafic est envoyée vers la nouvelle version, appelée canary.

### 10. Analyse Prometheus

Prometheus mesure les métriques du canary.

Deux conditions doivent être respectées :

| Condition | Seuil |
|---|---|
| Taux de succès | Au moins 99% |
| Latence p95 | Inférieure à 0,5 seconde |

Si une condition échoue, Argo Rollouts arrête le déploiement et effectue un rollback automatique.

## Rollback

Le rollback est réalisé dans Git.

Pour revenir à une version précédente, il suffit de revert le commit qui a modifié le tag de l’image dans `gitops-config-repo`. Argo CD détecte ensuite le changement et redéploie l’ancienne version.

Le rollback n’est pas effectué manuellement avec `kubectl rollout undo`, car Git doit rester la source de vérité.

## Sécurité

Le projet applique plusieurs mécanismes de sécurité :

- Analyse des vulnérabilités avec Trivy.
- Signature des images avec Cosign.
- Vérification de la signature avec l’identité du workflow GitHub Actions.
- Possibilité de refuser les images non signées avec Kyverno.
- Secrets stockés dans GitHub Actions ou Kubernetes Secrets, jamais en clair dans Git.

## Environnements

Le projet utilise deux overlays Kustomize :

| Environnement | Réplicas | URL |
|---|---:|---|
| dev | 10 | `gitops-demo.local` |
| prod | 20 | `gitops-demo-prod.local` |

Les deux environnements utilisent le même tag d’image, défini dans le dossier `apps/gitops-demo/base`.
