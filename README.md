# Lab 13 - Pipeline CI/CD pour Applications Backend avec GitHub Actions

[![Spring CI](https://github.com/mouaadaitahmed/backend-cicd-lab/actions/workflows/spring-ci.yml/badge.svg)](https://github.com/mouaadaitahmed/backend-cicd-lab/actions/workflows/spring-ci.yml)
[![Express CI](https://github.com/mouaadaitahmed/backend-cicd-lab/actions/workflows/express-ci.yml/badge.svg)](https://github.com/mouaadaitahmed/backend-cicd-lab/actions/workflows/express-ci.yml)
[![Laravel CI](https://github.com/mouaadaitahmed/backend-cicd-lab/actions/workflows/laravel-ci.yml/badge.svg)](https://github.com/mouaadaitahmed/backend-cicd-lab/actions/workflows/laravel-ci.yml)
[![Docker Build](https://github.com/mouaadaitahmed/backend-cicd-lab/actions/workflows/docker-build.yml/badge.svg)](https://github.com/mouaadaitahmed/backend-cicd-lab/actions/workflows/docker-build.yml)
[![Security](https://github.com/mouaadaitahmed/backend-cicd-lab/actions/workflows/security.yml/badge.svg)](https://github.com/mouaadaitahmed/backend-cicd-lab/actions/workflows/security.yml)

## Contenu

Monorepo CI/CD des trois API produits des labs précédents :

- `spring-api/` : Spring Boot 3.2, Java 21, Spring Security/JWT, OpenAPI.
- `express-api/` : Node.js 20, Express, JWT, OpenAPI.
- `laravel-api/` : Laravel 13, PHP 8.3+, Sanctum, OpenAPI, PHP-FPM + Nginx.
- `docker-compose.yml` : les trois API et MySQL 8 en local.
- `.github/workflows/` : intégration continue, publication Docker, déploiement et sécurité.
- `postman/` : collections et environnements des trois API.
- `jmeter/` et `scripts/` : plans de charge du Lab 12 et script de retour arrière.

Le mode benchmark reste désactivé par défaut (`BENCHMARK_MODE=false`). Il ne doit être activé que localement pour les mesures du Lab 12, jamais en CI/CD ni en production.

## Architecture

```text
push / pull request
        |
        +-- Spring CI   : Maven verify, JUnit, JaCoCo
        +-- Express CI  : npm ci, ESLint, Jest + couverture
        +-- Laravel CI  : Composer, Pint, migrations MySQL, PHPUnit
        +-- Security    : Trivy, Gitleaks, revue des dépendances
        |
push sur main / tag v*.*.*
        |
        +-- Docker Build : images GHCR spring, express, laravel, laravel-nginx
                |
                +-- CD : environnement production, approbation manuelle,
                         simulation par défaut, SSH seulement sur demande
```

Chaque workflow CI ne se déclenche que lorsque les fichiers de sa stack changent. Les permissions sont limitées au minimum : lecture du code pour la CI, écriture des packages uniquement pour la publication des images.

## Pipelines

| Workflow | Déclenchement | Étapes principales | Artefacts |
| --- | --- | --- | --- |
| `spring-ci.yml` | `spring-api/**` | Java 21 Temurin, cache Maven, `mvn -B verify` | rapports Surefire, couverture JaCoCo |
| `express-ci.yml` | `express-api/**` | Node 20, cache npm, `npm ci`, ESLint, Jest avec couverture | rapport de couverture |
| `laravel-ci.yml` | `laravel-api/**` | PHP 8.3, cache Composer, MySQL 8 de service, Pint, migrations, PHPUnit | journaux Laravel |
| `docker-build.yml` | `main`, tags `v*.*.*`, manuel | Buildx, matrice des 4 images, cache de couches, publication GHCR, scan Trivy | images Docker |
| `cd.yml` | manuel ou après Docker Build réussi sur `main` | approbation de l'environnement `production`, vérification des images, simulation ou SSH | aucun |
| `security.yml` | push, pull request, hebdomadaire, manuel | Trivy fichiers/configurations/secrets, Gitleaks, revue des dépendances | aucun |

Dependabot surveille chaque semaine Maven, npm, Composer, les images Docker de base et les actions GitHub.

## Images GHCR

Le workflow Docker publie :

```text
ghcr.io/mouaadaitahmed/backend-cicd-lab-spring
ghcr.io/mouaadaitahmed/backend-cicd-lab-express
ghcr.io/mouaadaitahmed/backend-cicd-lab-laravel
ghcr.io/mouaadaitahmed/backend-cicd-lab-laravel-nginx
```

Étiquettes générées : `latest` sur la branche principale, `sha-<commit>` pour chaque publication, et la version sémantique (`1.2.3`, `1.2`) pour les tags Git `v1.2.3`. L'étiquette `sha-...` est celle à utiliser pour un retour arrière précis.

## Secrets et variables

Aucun secret réel n'est versionné. Les valeurs de `.env.example` sont des valeurs de développement local uniquement.

| Nom | Type | Usage |
| --- | --- | --- |
| `GITHUB_TOKEN` | fourni par GitHub | connexion GHCR et publication des images |
| `DB_PASSWORD` | secret du dépôt | mot de passe MySQL de la CI Laravel ; repli `root` si absent |
| `JWT_SECRET` | secret du dépôt / environnement | signature des jetons Spring et Express en déploiement réel |
| `APP_KEY` | secret d'environnement | clé de chiffrement Laravel en déploiement réel |
| `DEPLOY_HOST` | secret d'environnement | serveur cible du mode SSH |
| `DEPLOY_USER` | secret d'environnement | utilisateur SSH du serveur cible |
| `DEPLOY_SSH_KEY` | secret d'environnement | clé privée SSH de déploiement |
| `DEPLOY_PATH` | secret d'environnement | dossier du projet sur le serveur cible |

## Déploiement

Le CD est protégé par l'environnement GitHub `production` : configurer des relecteurs requis dans les réglages du dépôt pour exiger une approbation manuelle avant chaque déploiement.

Par défaut, le mode est **simulation** : le workflow vérifie la configuration Compose et la présence des quatre images GHCR, puis affiche les commandes prévues sans modifier aucune machine.

Le mode **ssh** ne s'exécute que s'il est choisi explicitement lors d'un lancement manuel et si les quatre secrets `DEPLOY_*` sont définis. Il se connecte au serveur, récupère les images, redémarre la stack Compose et contrôle les trois API :

```bash
curl -fsS http://localhost:8080/api/products
curl -fsS http://localhost:3000/health
curl -fsS http://localhost:8000/api/products
```

## Retour arrière

Relancer le workflow CD avec `image_tag=sha-<ancien commit>`, ou directement sur le serveur :

```bash
./scripts/rollback.sh sha-<ancien commit>
```

Le script récupère les anciennes images, redémarre la stack et relance les contrôles de santé. Les migrations de base de données ne sont pas annulées automatiquement : vérifier leur compatibilité avant un retour arrière.

## Lancement local

Prérequis : Docker avec Compose, ou Java 21 + Maven, Node 20 et PHP 8.3+ avec Composer pour lancer chaque stack séparément.

```bash
cp .env.example .env
docker compose up -d --build
docker compose ps
```

| Service | URL locale | Documentation |
| --- | --- | --- |
| Spring | http://localhost:8080 | http://localhost:8080/swagger-ui.html |
| Express | http://localhost:3000 | http://localhost:3000/api-docs |
| Laravel | http://localhost:8000 | http://localhost:8000/api/documentation |
| MySQL | localhost:3306 | bases `spring_db`, `product_db`, `ecommerce` |

## Commandes locales équivalentes à la CI

```bash
cd spring-api && mvn -B verify
cd express-api && npm ci && npm run lint && npm test -- --coverage
cd laravel-api && composer install && vendor/bin/pint --test && php artisan test
```

## Sécurité

- Permissions GitHub Actions au plus juste, concurrence limitée par workflow et par environnement.
- Actions officielles ou reconnues, épinglées par version majeure.
- Scans Trivy des images et du dépôt, recherche de secrets Gitleaks, revue des dépendances sur les pull requests.
- Mises à jour Dependabot hebdomadaires pour les trois stacks, Docker et les actions.
- Aucun déploiement réel sans approbation manuelle et choix explicite du mode SSH.
