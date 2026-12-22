# Express API - Documentation OpenAPI, tests et Docker

API REST Express (produits et catégories) avec authentification JWT et rôles user/admin, documentée avec OpenAPI et conteneurisée. Fait partie du monorepo du Lab 11, voir le README à la racine.

## Contenu

- Node.js 20, Express 4, mysql2, bcrypt, jsonwebtoken
- Spécification `openapi.yaml` (OpenAPI 3.0.3) servie par swagger-ui-express, assemblée par swagger-jsdoc et yamljs
- Recherche, filtres, tri et pagination sur les produits (`page` et `per_page`, alias `limit` et `size`, 20 par défaut, 100 maximum), création produit + catégorie en transaction
- Mode benchmark optionnel pour les tests de performance du Lab 12
- Tests Jest + Supertest avec couche base de données simulée

## Lancer

Avec Docker, depuis la racine du monorepo : `docker compose up --build express-api mysql`

En local (MySQL requis, base `product_db`, schéma `database/schema.sql` et données `database/seed.sql`) :

```bash
cp .env.example .env
npm install
npm start
```

## Documentation

- Swagger UI : http://localhost:3000/api-docs
- Spécification : http://localhost:3000/api-docs.json
- Santé : http://localhost:3000/health

## Endpoints

| Méthode | Route | Accès |
| --- | --- | --- |
| POST | `/api/auth/register`, `/api/auth/login`, `/api/auth/refresh` | Public |
| GET, DELETE | `/api/auth/me` | Authentifié |
| GET | `/api/products`, `/api/products/{id}` | Public |
| POST | `/api/products`, `/api/products/with-category` | Authentifié |
| PUT, PATCH, DELETE | `/api/products/{id}` | admin |
| GET | `/api/categories`, `/api/categories/{id}` | Public |
| POST | `/api/categories` | Authentifié |
| PUT, PATCH, DELETE | `/api/categories/{id}` | admin |

Compte de démonstration seedé : `admin@example.com` / `Admin123!`.

La liste des produits se pagine avec `GET /api/products?page=1&per_page=20` (`limit` et `size` sont acceptés comme alias de `per_page`). La réponse contient `pagination.page`, `pagination.per_page`, `pagination.limit` (alias de `per_page`), `pagination.total` et `pagination.totalPages`.

## Mode benchmark

Avec `BENCHMARK_MODE=true`, l'authentification est désactivée uniquement pour le CRUD produit : `POST /api/products` ainsi que `PUT`, `PATCH` et `DELETE /api/products/{id}` fonctionnent sans jeton (les `GET` produits sont déjà publics). Toutes les autres routes gardent leur accès habituel, y compris `POST /api/products/with-category`, les catégories et l'authentification. Sans cette variable, ou avec une autre valeur, les accès du tableau ci-dessus s'appliquent. Ce mode sert aux tests de charge, à ne pas activer en production.

## Tests

```bash
npm test
```
