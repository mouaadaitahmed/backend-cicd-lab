# Rapport — Étude comparative des performances backend

## 1. Objectif

Comparer, à charge et données identiques, trois implémentations de la même API REST
produits : Spring Boot (Java 21), Express.js (Node.js) et Laravel (PHP 8.4),
toutes adossées à MySQL 8 dans Docker et testées avec Apache JMeter.

> État d'exécution : la campagne comparative Docker/JMeter n'a pas été exécutée
> dans l'environnement de préparation (Docker absent de la machine
> virtuelle ; les trois plans ont été chargés et exécutés en validation avec
> JMeter 5.6.3 contre l'API Laravel locale, mais les connexions TCP Java vers
> localhost sont bloquées dans cette machine, donc aucun échantillon valide
> n'en est issu). Les plans JMeter, les scripts et ce rapport sont prêts à lancer ;
> aucun chiffre ci-dessous n'est inventé. Les tableaux seront remplis à partir de
> `results/summary.md`, généré par `scripts/analyze-results.py` depuis les
> fichiers `.jtl` bruts de la campagne réelle.

## 2. Architectures comparées

| Aspect | Spring Boot | Express.js | Laravel |
|---|---|---|---|
| Runtime | JVM 21, threads servlet | Node.js, boucle d'événements | PHP-FPM 8.4 + nginx |
| Framework | Spring Boot 3.2, Spring Data JPA/Hibernate | Express 4, mysql2 (pool) | Laravel 13, Eloquent |
| Accès données | JPA, pool HikariCP | Requêtes SQL paramétrées, pool mysql2 | Eloquent, PDO MySQL |
| Port | 8080 | 3000 | 8000 (nginx) |
| Limites conteneur | 1 CPU, 512 Mio | 1 CPU, 512 Mio | 1 CPU, 512 Mio (+ nginx 0,5 CPU, 128 Mio) |

Points d'attention architecturaux à confronter aux mesures : coût de démarrage et
chauffe JIT côté JVM, modèle non bloquant mais mono-thread côté Node.js, coût par
requête du framework et nombre de workers PHP-FPM côté Laravel, et le rôle du
pool de connexions MySQL dans les trois cas.

## 3. Protocole équitable

- Même contrat CRUD : `GET /api/products`, `GET /api/products/{id}`,
  `POST /api/products`, `PUT /api/products/{id}`, `DELETE /api/products/{id}`.
- Même payload JSON : `name`, `description`, `price`, `stock`, `category_id`.
- Même pagination : `page` (à partir de 1) et `per_page` (20 par défaut).
- Même jeu de données : 5 catégories et 1000 produits déterministes
  (`database/benchmark/*.sql`, générés par `scripts/generate-dataset.py`),
  chargé dans trois bases distinctes du même serveur MySQL 8
  (`spring_db`, `product_db`, `ecommerce`) pour éviter les interférences
  d'écriture entre stacks tout en gardant le même moteur et les mêmes données.
- Mêmes limites de ressources Docker pour les trois conteneurs API.
- `BENCHMARK_MODE=true` uniquement dans le compose local : il désactive
  l'authentification du seul CRUD produits pour ne pas mesurer trois mécanismes
  d'authentification différents. Tous les autres endpoints restent protégés.
- Échauffement de 10 s avant chaque stack, puis runs séquentiels (jamais les
  trois stacks en charge en même temps), réinitialisation du jeu de données
  après chaque scénario d'écriture ou mixte.
- Même machine, mêmes plans JMeter, mêmes paramètres
  (`users`, `ramp`, `duration`, `think_ms`).

## 4. Environnement de mesure (à renseigner lors de la campagne)

| Élément | Valeur |
|---|---|
| Machine (CPU, RAM, OS) |  |
| Version Docker / Compose |  |
| Version Apache JMeter |  |
| Version MySQL | 8.0 (image `mysql:8.0`) |
| Durée par run | 60 s (défaut du script) |
| Montée en charge (ramp) | 10 s |
| Temps de réflexion | 0 ms |
| Date de la campagne |  |

## 5. Scénarios

- **Lecture** (`jmeter/product-read.jmx`) : liste paginée (page aléatoire 1-50,
  `per_page=20`) et détail produit (id tiré du CSV des 1000 produits).
- **Écriture** (`jmeter/product-write.jmx`) : cycle créer → modifier → supprimer
  avec nom unique par itération et extraction de l'id créé.
- **Mixte** (`jmeter/product-mixed.jmx`) : environ 70 % lecture, 20 % écriture,
  10 % lecture détail (contrôleurs de débit ; le cycle d'écriture compte
  3 requêtes, la proportion exacte se lit dans les résultats par label).

Chaque scénario est joué à 10, 50, 100 et 200 utilisateurs simultanés.

## 6. Métriques

Temps de réponse moyen, médiane, p90, p95, p99, min, max ; débit en
requêtes/seconde ; taux d'erreur ; CPU et RAM des conteneurs
(`docker stats` avant/après chaque run, captures dans `results/`).
L'analyse est automatisée : `python3 scripts/analyze-results.py`.

## 7. Résultats

À remplir après la campagne réelle, depuis `results/summary.md` et les captures
`docker stats`. Ne pas recopier de chiffres d'une autre machine.

### Scénario lecture (read)

| Utilisateurs | Stack | Moy. (ms) | Médiane (ms) | p95 (ms) | p99 (ms) | Débit (req/s) | Erreurs % | CPU % | RAM |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---|
| 10 | Spring Boot |  |  |  |  |  |  |  |  |
| 10 | Express.js |  |  |  |  |  |  |  |  |
| 10 | Laravel |  |  |  |  |  |  |  |  |
| 50 | Spring Boot |  |  |  |  |  |  |  |  |
| 50 | Express.js |  |  |  |  |  |  |  |  |
| 50 | Laravel |  |  |  |  |  |  |  |  |
| 100 | Spring Boot |  |  |  |  |  |  |  |  |
| 100 | Express.js |  |  |  |  |  |  |  |  |
| 100 | Laravel |  |  |  |  |  |  |  |  |
| 200 | Spring Boot |  |  |  |  |  |  |  |  |
| 200 | Express.js |  |  |  |  |  |  |  |  |
| 200 | Laravel |  |  |  |  |  |  |  |  |

### Scénario écriture (write)

| Utilisateurs | Stack | Moy. (ms) | Médiane (ms) | p95 (ms) | p99 (ms) | Débit (req/s) | Erreurs % | CPU % | RAM |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---|
| 10 | Spring Boot |  |  |  |  |  |  |  |  |
| 10 | Express.js |  |  |  |  |  |  |  |  |
| 10 | Laravel |  |  |  |  |  |  |  |  |
| 50 | Spring Boot |  |  |  |  |  |  |  |  |
| 50 | Express.js |  |  |  |  |  |  |  |  |
| 50 | Laravel |  |  |  |  |  |  |  |  |
| 100 | Spring Boot |  |  |  |  |  |  |  |  |
| 100 | Express.js |  |  |  |  |  |  |  |  |
| 100 | Laravel |  |  |  |  |  |  |  |  |
| 200 | Spring Boot |  |  |  |  |  |  |  |  |
| 200 | Express.js |  |  |  |  |  |  |  |  |
| 200 | Laravel |  |  |  |  |  |  |  |  |

### Scénario mixte (mixed)

| Utilisateurs | Stack | Moy. (ms) | Médiane (ms) | p95 (ms) | p99 (ms) | Débit (req/s) | Erreurs % | CPU % | RAM |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---|
| 10 | Spring Boot |  |  |  |  |  |  |  |  |
| 10 | Express.js |  |  |  |  |  |  |  |  |
| 10 | Laravel |  |  |  |  |  |  |  |  |
| 50 | Spring Boot |  |  |  |  |  |  |  |  |
| 50 | Express.js |  |  |  |  |  |  |  |  |
| 50 | Laravel |  |  |  |  |  |  |  |  |
| 100 | Spring Boot |  |  |  |  |  |  |  |  |
| 100 | Express.js |  |  |  |  |  |  |  |  |
| 100 | Laravel |  |  |  |  |  |  |  |  |
| 200 | Spring Boot |  |  |  |  |  |  |  |  |
| 200 | Express.js |  |  |  |  |  |  |  |  |
| 200 | Laravel |  |  |  |  |  |  |  |  |

## 8. Analyse

À rédiger à partir des mesures : évolution du p95/p99 et du débit entre 10 et
200 utilisateurs, point de saturation éventuel, part des erreurs, et lien avec
les architectures (threads JVM, boucle d'événements Node.js, workers PHP-FPM,
pool MySQL). Identifier le goulot dominant avant de conclure sur les frameworks :
base de données, pool de connexions, sérialisation JSON ou CPU applicatif.

## 9. Menaces à la validité

- Les trois bases partagent le même serveur MySQL et la même machine que JMeter :
  la contention CPU peut pénaliser le stack testé en dernier si la machine chauffe.
- Laravel passe par nginx + PHP-FPM (un conteneur de plus) ; Spring et Express
  servent HTTP directement.
- Les enveloppes de réponse diffèrent légèrement (DTO nu côté Spring,
  `success/data` côté Express, `message/data` côté Laravel) : la taille des
  réponses n'est pas strictement identique.
- Le mode benchmark retire l'authentification : les résultats ne disent rien du
  coût JWT/Sanctum en production.
- Un seul run par configuration : répéter chaque mesure au moins trois fois et
  rapporter la médiane pour des conclusions solides.
- Les limites Docker (`deploy.resources`) sont honorées par Compose selon la
  version et le mode d'exécution ; vérifier avec `docker stats` pendant la campagne.

## 10. Recommandations

- Rejouer la campagne sur une machine dédiée, JMeter sur une autre machine si possible.
- Ajouter un scénario avec authentification réelle pour mesurer le coût JWT/Sanctum.
- Tester l'effet de la taille des pools (HikariCP, mysql2, PHP-FPM `pm.max_children`).
- Ajouter des index et un cache de lecture, puis remesurer à protocole identique.

## 11. Conclusion

Conclusion conditionnelle, à formuler après la campagne : le stack le plus adapté
dépendra du profil dominant mesuré (lecture ou écriture), du p95 à 200
utilisateurs et du taux d'erreur, pas seulement du débit maximal. Aucun classement
n'est affirmé tant que les mesures réelles n'ont pas été produites sur la machine cible.
