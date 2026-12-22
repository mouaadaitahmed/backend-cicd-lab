# Spring API - Documentation OpenAPI, tests et Docker

API REST Spring Boot (produits, catégories, commandes) sécurisée par Spring Security et JWT, documentée avec springdoc-openapi et conteneurisée. Fait partie du monorepo du Lab 12, voir le README à la racine.

## Contenu

- Java 21, Spring Boot 3.2, Spring Data JPA, MySQL
- Authentification JWT, rôles USER / MANAGER / ADMIN, inscription avec rôle USER imposé
- Documentation OpenAPI : annotations `@Tag` et `@Operation`, schéma `bearerAuth`
- Administrateur et données de démonstration seedés au démarrage si la base est vide
- Tests JUnit + MockMvc sur base H2 en mémoire

## Lancer

Avec Docker, depuis la racine du monorepo : `docker compose up --build spring-api mysql`

En local (MySQL requis, base `spring_db`) :

```bash
SPRING_DATASOURCE_USERNAME=root \
SPRING_DATASOURCE_PASSWORD=... \
JWT_SECRET=un-secret-long-et-aleatoire \
mvn spring-boot:run
```

## Documentation

- Swagger UI : http://localhost:8080/swagger-ui.html
- Spécification : http://localhost:8080/v3/api-docs

## Endpoints

| Méthode | Route | Accès |
| --- | --- | --- |
| GET | `/health` | Public |
| POST | `/api/auth/register` | Public, rôle USER imposé |
| POST | `/api/auth/login` | Public |
| POST | `/api/auth/refresh` | Jeton valide |
| GET | `/api/products`, `/api/products/search`, `/api/products/{id}` | USER, MANAGER, ADMIN |
| POST | `/api/products` | MANAGER, ADMIN |
| PUT, DELETE | `/api/products/{id}` | ADMIN |
| GET | `/api/categories`, `/api/categories/{id}`, `/api/categories/{id}/products` | Authentifié |
| POST, PUT, DELETE | `/api/categories...` | ADMIN |
| GET, POST, DELETE | `/api/orders...` | Authentifié |

Pagination produits : `GET /api/products?page=1&per_page=20` (`page` commence à 1, `page=0` accepté pour la première page ; `per_page` par défaut 20, borné entre 1 et 100, alias `size` et `limit` ; tri par `id` croissant par défaut, paramètre `sort`).

Corps produit (création et mise à jour) : `{"name": "...", "description": "...", "price": 10.0, "stock": 5, "category_id": 1}`. `description` est optionnelle, `stock` vaut 0 par défaut, et `categoryId` est accepté en entrée à la place de `category_id` (la réponse utilise toujours `category_id`).

Mode benchmark : avec `BENCHMARK_MODE=true`, les routes `/api/products` et `/api/products/**` sont publiques (toutes méthodes) pour les tests de charge JMeter ; les autres routes gardent l'authentification JWT. À ne pas activer hors benchmark.

Compte de démonstration : `admin` / `Admin123!` (variables `APP_ADMIN_USERNAME`, `APP_ADMIN_PASSWORD`).

## Tests

```bash
mvn test
```

## Configuration

Variables lues dans `application.properties` : `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`, `SPRING_JPA_DDL_AUTO` (`update` par défaut, passer à `validate` quand le schéma est figé), `JWT_SECRET`, `JWT_EXPIRATION_MS`, `APP_SEED_ENABLED`, `BENCHMARK_MODE` (`false` par défaut).
