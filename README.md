# Projet GAVE — Déploiement d'une application e-commerce scalable sur GCP

> **Cours** : ING3 – ICC – Cloud Infrastructures (2026–2027)  
> **Sujet** : Assignment Brief 1 – *Scalable Web Application Deployment*  
> **Projet GCP** : `gave-64` (région **`europe-west9`** – Paris, France)\
> **Membres** : Capblancq Sylvain - Grille Lina - Lahon-Lahitte Loris - Lesbarrères Emma - Marco Oihana 

---

## 1. Présentation & URLs publiques

**GAVE** est une application web e-commerce deux-tiers dédiée au matériel de sports d'eaux vives (kayak, rafting, canoë, sécurité), conçue pour être **scalable**, **sécurisée** et **maîtrisée en coûts** sur Google Cloud Platform.

| Composant | URL publique (HTTPS) | Technologie / Hébergement |
|---|---|---|
| **Frontend (domaine custom)** | https://gave-shopping.cloud.run | Cloud Run Domain Mapping → `gave-frontend` (`europe-west9`) |
| **Frontend (Cloud Run direct)** | https://gave-frontend-190425491239.europe-west9.run.app | Flutter Web SPA servie par Nginx sur **Cloud Run** (`europe-west9`) |
| **Backend API (Cloud Run)** | https://gave-backend-190425491239.europe-west9.run.app | Node.js / Express + TypeScript + Prisma ORM sur **Cloud Run** (`europe-west9`) |
| **Healthcheck API** | https://gave-backend-190425491239.europe-west9.run.app/health | Vérifie en direct la connectivité **Cloud SQL** et **Cloud Storage** |

> **Note pour l'évaluation :** afin de maîtriser les coûts GCP, l'instance Cloud SQL (`gave-bdd-dev`) est mise en pause hors période d'évaluation (les services Cloud Run restent en *scale-to-zero* sans coût). Voir la [procédure de redémarrage](#mise-en-pause--redémarrage-pour-lévaluation) en section 7 pour la relancer en un clic.

### Fonctionnalités implémentées
- **Catalogue public** : consultation des articles et filtrage par catégorie, recherche desktop et mobile, détail produit avec stock en temps réel.
- **Authentification & RBAC** : inscription/connexion Email + Mot de passe et **Google Sign-In** via **Firebase Authentication**, synchronisation profil en base (`POST /api/users/sync`), rôles `user` et `admin`.
- **Panier & Commandes** : panier persistant en base PostgreSQL, passage de commande transactionnel avec **décrémentation atomique du stock** (protection contre les *race conditions* / surventes), historique des commandes.
- **Administration** : création d'articles avec upload direct d'images vers **Cloud Storage** (URLs signées V4), gestion et suivi des statuts de commandes (`pending` → `delivered`, horodatage `validated_at`).

---

## 2. Architecture & Sécurité

### 2.1 Architecture applicative (GCP `europe-west9`)

![Architecture GCP du projet GAVE](diagrams/architecture.png)

L'ensemble des ressources compute et persistance est colocalisé dans la région **`europe-west9` (Paris)** afin de minimiser la latence SQL et d'éviter tout trafic réseau inter-régions :

- **Tier Présentation (`gave-frontend`)** : conteneur Nginx léger servant le build release Flutter Web. L'URL de l'API est injectée dynamiquement au démarrage du conteneur via `/config.json` (template Nginx + variable d'environnement Cloud Run `API_URL`), sans rien coder en dur dans le bundle JS.
- **Tier Métier (`gave-backend`)** : API REST Express/TypeScript sans état (*stateless*), connectée à Cloud SQL via le socket Unix sécurisé `/cloudsql/gave-64:europe-west9:gave-bdd-dev`.
- **Tier Données & Stockage** :
  - **Cloud SQL PostgreSQL (`gave-bdd-dev`)** : persistance relationnelle gérée avec Prisma ORM et migrations SQL versionnées.
  - **Cloud Storage (`images_gave`)** : stockage des images produits avec accès par **URLs signées V4** (upload `PUT` direct depuis le navigateur, lecture `GET` mise en cache côté backend).

### 2.2 Sécurité des connexions (zéro secret en dur)
- **Secret Manager** : `DATABASE_URL` et `FIREBASE_PRIVATE_KEY` sont stockés exclusivement dans Google Secret Manager et injectés à l'exécution par Cloud Run (`--update-secrets`). Aucun fichier `.env` ni clé privée n'existe dans les dépôts Git.
- **Principe du moindre privilège (IAM)** : le backend s'exécute sous un Service Account dédié **`gave-backend-sa@gave-64.iam.gserviceaccount.com`** (en remplacement du compte Compute Engine par défaut qui possédait `roles/editor`), disposant uniquement de :
  - `roles/cloudsql.client` (connexion socket Cloud SQL)
  - `roles/secretmanager.secretAccessor` (lecture des secrets)
  - `roles/storage.objectAdmin` + `roles/storage.legacyBucketReader` **scopés uniquement au bucket `gs://images_gave`**
  - `roles/iam.serviceAccountTokenCreator` sur lui-même (signature d'URLs V4 sans fichier de clé JSON)
- **Authentification JWT & CORS** : chaque route protégée vérifie le jeton Firebase ID Token (`Authorization: Bearer <token>`) via Firebase Admin SDK ; le backend et le bucket GCS n'autorisent via CORS que les origines explicites du frontend.

---

## 3. Schéma de base de données & données d'exemple

![Schéma relationnel PostgreSQL](diagrams/database_schema.png)

- Le schéma complet est défini dans `gave_backend/prisma/schema.prisma` et versionné dans `gave_backend/prisma/migrations/` :
  - `20261024130745_init` : création des 6 tables (`categories`, `articles`, `users`, `carts`, `cart_items`, `orders`), contraintes PK/FK/UNIQUE et enums (`user_role`, `order_status`).
  - `20261030000000_drop_category_status` : suppression de l'enum inutilisé.
  - `20261128090900_add_indexes` : ajout idempotent des 4 index sur les clés étrangères fréquemment requêtées (`articles.category_id`, `carts.user_id`, `cart_items.cart_id`, `orders.user_id`).
- **Données d'exemple (seed)** : le script de peuplement (catégories et articles eaux vives) est fourni dans `gave_backend/` et peut être appliqué après les migrations :
  ```bash
  # Application des migrations
  npx prisma migrate deploy

  # Chargement des données d'exemple (selon le script SQL ou TS)
  psql "$DATABASE_URL" -f seed.sql
  ```

---

## 4. Pipeline CI/CD

![Pipeline CI/CD Cloud Build vers Cloud Run](diagrams/cicd.png)

Chaque `git push` sur la branche `main` de `gave_backend` ou `gave_shopping` déclenche automatiquement un trigger **Cloud Build** exécutant le `cloudbuild.yaml` du dépôt :
1. Construction de l'image Docker multi-stage (`node:22-slim` pour le back, `flutter:stable` → `nginx:alpine` pour le front).
2. Publication dans **Artifact Registry** (`europe-west9-docker.pkg.dev/gave-64/gave-repo/`) avec tags `$COMMIT_SHA` et `latest`.
3. Déploiement managé sur **Cloud Run (`europe-west9`)** avec les paramètres d'autoscaling, variables d'environnement et secrets.

Les migrations Prisma sont volontairement **découplées du démarrage du conteneur** (`prisma migrate deploy` lancé séparément) pour garantir des *cold starts* rapides et éviter qu'une migration ne bloque l'ouverture du port `8080`.

---

## 5. Guide de déploiement étape par étape

### Étape 1 — Prérequis & projet GCP
```bash
gcloud config set project gave-64
gcloud services enable run.googleapis.com cloudbuild.googleapis.com \
  artifactregistry.googleapis.com sqladmin.googleapis.com \
  secretmanager.googleapis.com iamcredentials.googleapis.com
```

### Étape 2 — Artifact Registry (`europe-west9`)
```bash
gcloud artifacts repositories create gave-repo \
  --repository-format=docker \
  --location=europe-west9 \
  --description="Gave Docker images (Paris)"
```

### Étape 3 — Cloud SQL PostgreSQL (`gave-bdd-dev`)
1. Créer une instance PostgreSQL 16 dans `europe-west9` avec **Automatic Storage Increase** activé.
2. Créer la base de données et l'utilisateur applicatif.
3. Appliquer les migrations (`npx prisma migrate deploy`) et les données d'exemple via Cloud SQL Auth Proxy ou un Cloud Run Job.

### Étape 4 — Cloud Storage (`images_gave`) & CORS
```bash
gcloud storage buckets create gs://images_gave --location=europe-west9
gcloud storage buckets update gs://images_gave --cors-file=cors.json
```
*(Le fichier `cors.json` autorise `GET` public et `PUT` depuis `https://gave-shopping.cloud.run` et `https://gave-frontend-190425491239.europe-west9.run.app`.)*

### Étape 5 — Secret Manager
Créer les deux secrets sans jamais les versionner dans Git :
- `DATABASE_URL` : `postgresql://USER:PASS@localhost/DB?host=/cloudsql/gave-64:europe-west9:gave-bdd-dev`
- `FIREBASE_PRIVATE_KEY` : clé privée du compte de service Firebase Admin SDK.

### Étape 6 — Service Account dédié (`gave-backend-sa`)
```bash
SA_EMAIL="gave-backend-sa@gave-64.iam.gserviceaccount.com"

gcloud iam service-accounts create gave-backend-sa \
  --display-name="Gave Backend Cloud Run Runtime SA"

gcloud projects add-iam-policy-binding gave-64 \
  --member="serviceAccount:${SA_EMAIL}" --role="roles/cloudsql.client"

gcloud projects add-iam-policy-binding gave-64 \
  --member="serviceAccount:${SA_EMAIL}" --role="roles/secretmanager.secretAccessor"

gcloud storage buckets add-iam-policy-binding gs://images_gave \
  --member="serviceAccount:${SA_EMAIL}" --role="roles/storage.objectAdmin"

gcloud storage buckets add-iam-policy-binding gs://images_gave \
  --member="serviceAccount:${SA_EMAIL}" --role="roles/storage.legacyBucketReader"

gcloud iam service-accounts add-iam-policy-binding "${SA_EMAIL}" \
  --member="serviceAccount:${SA_EMAIL}" --role="roles/iam.serviceAccountTokenCreator"

gcloud iam service-accounts add-iam-policy-binding "${SA_EMAIL}" \
  --member="serviceAccount:190425491239-compute@developer.gserviceaccount.com" \
  --role="roles/iam.serviceAccountUser"
```

### Étape 7 — Firebase Authentication
1. Activer les fournisseurs **Email/Password** et **Google** dans Firebase Console.
2. Ajouter les domaines du frontend (`gave-shopping.cloud.run`, `gave-frontend-190425491239.europe-west9.run.app`) dans **Authentication → Settings → Authorized domains**.

### Étape 8 — Déploiement Cloud Build → Cloud Run & vérification
Connecter les dépôts GitHub `gave_backend` et `gave_shopping` à Cloud Build (triggers sur push `main` pointant sur `cloudbuild.yaml`), puis vérifier :
```bash
# Santé backend (Cloud SQL + GCS)
curl -s https://gave-backend-190425491239.europe-west9.run.app/health

# Configuration injectée côté frontend
curl -s https://gave-frontend-190425491239.europe-west9.run.app/config.json

# En-tête CORS
curl -sI -H "Origin: https://gave-frontend-190425491239.europe-west9.run.app" \
  https://gave-backend-190425491239.europe-west9.run.app/api/categories | grep -i access-control
```

---

## 6. Scalabilité, Optimisations & Observabilité

### 6.1 Dimensionnement & protection de la base de données
| Paramètre | `gave-frontend` (Nginx) | `gave-backend` (Express) | Justification |
|---|---|---|---|
| **Instances min / max** | `0` / `5` | `0` / `8` | *Scale-to-zero* hors trafic (coût nul) + plafond anti-dérive |
| **Concurrence** | `80` req/instance | `50` req/instance | Adapté aux fichiers statiques (Nginx) vs I/O Node.js |
| **CPU / Mémoire** | `1 vCPU` / `512 MiB` | `1 vCPU` / `512 MiB` | `--cpu-throttling` activé (+ `--cpu-boost` au démarrage du back) |
| **Pool PostgreSQL (`DB_POOL_MAX`)** | — | `5` connexions/instance | **Budget max = `8 × 5 = 40` connexions**, sous le `max_connections` Cloud SQL |

### 6.2 Optimisations applicatives
- **Élimination du N+1 sur les images** : `GET /api/articles` renvoie directement les URLs signées V4 avec un **cache mémoire côté backend** (TTL 55 min pour une URL valable 60 min), ramenant le chargement du catalogue de $N+2$ requêtes à **2 requêtes**.
- **Caching & compression Nginx** (`gave_shopping/nginx.conf`) : compression `gzip`, `no-store`/`no-cache` sur `index.html` et scripts Flutter non hashés, cache long `immutable` (`max-age=31536000`) sur les assets statiques.
- **Index PostgreSQL** : 4 index dédiés sur les clés étrangères (`articles.category_id`, `carts.user_id`, `cart_items.cart_id`, `orders.user_id`).

### 6.3 Tests de charge (`k6`) & Cloud Monitoring
 
Quatre scénarios `k6` sont fournis dans `gave_backend/loadtest/` :
 
- `k6-load.js` : routes publiques, montée de 10 à 200 req/s (14 min) ;
- `k6-stress.js` : routes publiques, montée jusqu'à un pic paramétrable avec `PEAK` (13 min) ;
- `k6-private.js` : routes **authentifiées** (jeton Firebase), première version du scénario : compte et article tirés au hasard à chaque itération, toute réponse non 2xx comptée comme une erreur. Pic paramétrable avec `PEAK` en itérations/s (13 min) ;
- `k6-private-custom.js` : même scénario, **version finale** : paire (compte, article) fixe par utilisateur virtuel et réponses métier normales (409, 404) comptées à part. C'est la version utilisée pour les tests 4 et 5.
#### Scénarios
 
**Routes publiques** (`k6-load.js`, `k6-stress.js`) : `/api/articles` (50 %), `/api/categories` (30 %), `/health` (10 %) et `/` (10 %). Seuils : moins de 1 à 2 % d'erreurs et p95 inférieur à 800 à 1000 ms.
 
**Routes privées** (`k6-private-custom.js`) : 10 comptes de test Firebase se connectent une seule fois (`setup()`), puis chaque utilisateur virtuel garde une paire fixe (compte, article) pour éviter les collisions de panier. Répartition d'une itération :
 
| Part | Requêtes |
|---|---|
| 17 % | cycle d'écriture : `POST /api/cart/items`, `PUT /api/cart/items/:id`, `DELETE /api/cart/items/:id` |
| 30 % | `GET /api/cart` |
| 15 % | `GET /api/users/me` |
| 15 % | `GET /api/orders` |
| 23 % | `GET /api/articles` |
 
Une itération représente 1 à 3 requêtes HTTP. Les **réponses métier normales** (409 « stock insuffisant », 404 « ligne de panier introuvable » après une suppression concurrente) ne sont pas comptées comme des erreurs : elles sont suivies à part (`expected_409_stock`, `expected_404_notfound`). Toute autre réponse (5xx, 401, 403...) reste une vraie erreur. Seuils : `errors` < 1 %, `write_errors` < 2 %, p95 < 1500 ms.
 
La première version (`k6-private.js`) a la même répartition de requêtes, mais elle tire le compte et l'article au hasard à chaque itération et compte toute réponse non 2xx comme une erreur (seuils : `errors` < 2 %, `write_errors` < 5 %, p95 < 1500 ms).
 
#### Lancement
 
Les tests sont lancés depuis Cloud Shell (le résumé est sauvegardé avec `tee`) :
 
```bash
# Routes publiques
docker run --rm -i \
  -e BASE_URL=https://gave-backend-190425491239.europe-west9.run.app \
  -e PEAK=800 \
  grafana/k6 run - < gave_backend/loadtest/k6-stress.js
 
# Routes privées, version finale (comptes de test Firebase)
docker run --rm -i \
  -e BASE_URL=https://gave-backend-190425491239.europe-west9.run.app \
  -e WEB_API_KEY="$WEB_API_KEY" \
  -e TEST_USERS="test1@test.fr:MOTDEPASSE,test2@test.fr:MOTDEPASSE" \
  -e PEAK=300 \
  grafana/k6 run - < gave_backend/loadtest/k6-private-custom.js 2>&1 | tee resultat-k6-300.txt
```
 
#### Configuration testée
 
Cloud Run avec concurrency 50, `min-instances` 0, `max-instances` 8 (plafond de service **et** de révision), 1 vCPU, 512 MiB, CPU boost activé, pool de connexions Prisma/PostgreSQL de 5 connexions par instance (`DB_POOL_MAX=5`), Cloud SQL PostgreSQL (`gave-bdd-dev`).
 
Les tests sur routes publiques (tests 1 et 2) ont été réalisés le 19 novembre, avant la migration du service vers `europe-west9` : Cloud Run était alors en `europe-west1`, Cloud SQL en `europe-west9`. Les tests sur routes privées (tests 3 à 5) ont été réalisés le 29 novembre, avec Cloud Run et Cloud SQL tous deux en `europe-west9`.
 
#### Métriques suivies (Cloud Monitoring, `service_name = gave-backend`)
 
* `run.googleapis.com/container/instance_count` : montée en charge puis scale-in vers 0
* `run.googleapis.com/request_count` et `request_latencies` (p50 / p95 / p99)
* `run.googleapis.com/container/cpu/utilizations` et `memory/utilizations`
* `cloudsql.googleapis.com/database/postgresql/num_backends` et `database/cpu/utilization`
---
 
#### Résultats : routes publiques
 
| Mesure | Test 1 (200 req/s) | Test 2 (800 req/s) |
|---|---|---|
| Requêtes envoyées | 93 299 | 366 299 |
| Erreurs | 0 % | 0 % |
| Latence moyenne / médiane (k6) | 21 ms / 18 ms | 21 ms / 17 ms |
| Latence p95 (k6) | 46 ms | 44 ms |
| Instances actives (max) | 1 | 4 |
| CPU Cloud Run (pic) | environ 57 % | environ 88 % pendant la montée, environ 56 % ensuite |
| Mémoire Cloud Run (pic) | environ 27 % | environ 36 % |
| Connexions Cloud SQL (pic) | 5 | 20 |
| CPU Cloud SQL (pic) | environ 12 % | environ 24 % |
 
#### Captures : routes publiques
 
**Figure 1 : Requêtes par seconde**
 
![Requêtes par seconde](graphics/public_routes/01-requetes-par-seconde.png)
 
Les deux tests sont visibles : le test 1 monte à environ 200 req/s (vers 22h55–23h10), le test 2 à environ 800 req/s (vers 23h35–23h50), pic tenu pendant environ 4 minutes. Toutes les réponses sont en code 200.
 
**Figure 2 : Instances Cloud Run actives et inactives**
 
![Instances actives](graphics/public_routes/02-instances.png)
 
Pendant le test 1, une seule instance est active. Pendant le test 2, le nombre d'instances actives passe de 1 à 2, puis à 4, au rythme de la montée en charge. Après la fin de la charge, elles passent à l'état *idle* puis retombent à 0 environ 15 minutes plus tard (scale-in avec `min-instances = 0`).
 
**Figure 3 : Latence des requêtes (p50 / p95 / p99)**
 
![Latence](graphics/public_routes/03-latence.png)
 
La latence reste stable quand le débit est multiplié par 4 : p50 d'environ 10 à 15 ms, p95 d'environ 40 à 45 ms. Les valeurs élevées à gauche (environ 800 ms) correspondent à des démarrages à froid avec très peu de trafic avant le test 1. Les pics de p99 (environ 250 ms) au début du test 2 coïncident avec l'ajout d'instances.
 
**Figure 4 : CPU Cloud Run**
 
![CPU Cloud Run](graphics/public_routes/04-cpu-cloud-run.png)
 
Le CPU monte à environ 57 % avec une instance (test 1). Pendant le test 2, il atteint environ 88 % pendant la montée, puis retombe autour de 56 % une fois les instances supplémentaires démarrées. Les trous entre les deux tests correspondent à l'absence d'instance, donc de données.
 
**Figure 5 : Mémoire Cloud Run**
 
![Mémoire Cloud Run](graphics/public_routes/05-memoire-cloud-run.png)
 
La mémoire reste entre 25 et 36 % des 512 MiB, sans dérive : le CPU est la ressource limitante, pas la mémoire.
 
**Figure 6 : Connexions Cloud SQL**
 
![Connexions Cloud SQL](graphics/public_routes/06-connexions-cloud-sql.png)
 
Le nombre de connexions suit le nombre d'instances : environ 5 pour 1 instance (test 1), 20 pour 4 instances (test 2), soit `instances × 5` connexions par pool.
 
**Figure 7 : CPU Cloud SQL**
 
![CPU Cloud SQL](graphics/public_routes/07-cpu-cloud-sql.png)
 
Le CPU de la base atteint environ 12 % (test 1) puis environ 24 % (test 2) : Cloud SQL est loin de la saturation sur ces routes.
 
**Figure 8 : Résumé `k6` du test 1 (200 req/s)**
 
![Résumé k6 test 1](graphics/public_routes/08-k6-test1.png)
 
93 299 requêtes, 0 % d'erreurs, p95 de 46 ms.
 
**Figure 9 : Résumé `k6` du test 2 (800 req/s)**
 
![Résumé k6 test 2](graphics/public_routes/09-k6-test2.png)
 
366 299 requêtes, 0 % d'erreurs, p95 de 43,5 ms, et aucune itération abandonnée : le générateur de charge n'a pas été saturé.
 
---
 
#### Résultats : routes privées (authentifiées)
 
| Mesure | Test 3 (pic 100 it/s) | Test 4 (pic 300 it/s) | Test 5 (pic 800 it/s) |
|---|---|---|---|
| Script | `k6-private.js` | `k6-private-custom.js` | `k6-private-custom.js` |
| Seuils `k6` | 3 sur 3 validés | 4 sur 4 validés | 2 sur 4 échoués (`errors`, p95) |
| Itérations / requêtes | 48 599 / 63 810 | 138 599 / 183 550 | 342 495 / 442 912 |
| Débit moyen (req/s) | 82 | 234 (pic d'environ 350) | 545 (pic d'environ 850 tous codes confondus) |
| Vraies erreurs | 1,30 % (voir note) | 0,01 % (24 sur 183 527) | 1,89 % (8 394 sur 442 889) |
| Erreurs d'écriture réelles | 4,60 % (voir note) | 0,03 % (24 sur 68 612) | 1,41 % (2 246 sur 158 750) |
| Réponses métier normales (409 / 404) | non comptées séparément | 1 196 / 491 | 6 134 / 13 957 |
| Latence moyenne / médiane (k6) | 30 ms / 22 ms | 46 ms / 27 ms | 1,45 s / 81 ms |
| Latence p95 (k6) | 41 ms | 226 ms | 1,55 s |
| Latence maximale (k6) | 1,13 s | 2,38 s | 1 min (délai maximal de k6) |
| Latence p95 côté serveur (Cloud Monitoring) | environ 35 ms (p99 inférieur à 60 ms) | environ 35 ms | environ 340 ms (p99 environ 530 ms) |
| Instances actives (max) | 1 sur 8 | 5 sur 8 | **8 sur 8 (plafond atteint)** |
| CPU Cloud Run (pic) | environ 47 % | environ 56 % | environ 68 % |
| Mémoire Cloud Run (pic) | environ 29 % | environ 31 % | environ 39 % |
| Connexions Cloud SQL (pic) | 5 | 20 à 21 | **40 (= 8 x 5, pool saturé)** |
| CPU Cloud SQL (pic) | environ 21 % | environ 49 % | **100 % (saturé)** |
| Itérations abandonnées (`dropped_iterations`) | 0 | 0 | 20 932 |
 
*Note test 3 : première version du script (`k6-private.js`), dans laquelle chaque itération choisissait un compte et un article au hasard et où les réponses métier (409, 404) étaient comptées comme erreurs. Les échecs d'ajout au panier (718 sur 8 312) viennent probablement de collisions entre utilisateurs virtuels sur un même panier ; cette cause n'a pas été vérifiée en détail. Le script `k6-private-custom.js` a ensuite été écrit (paire compte/article fixe par utilisateur virtuel, erreurs métier comptées à part), d'où la différence avec le test 4.*
 
#### Captures : test 3 (routes privées, pic 100 it/s)
 
**Figure 10 : Requêtes par seconde**
 
![Requêtes par seconde (test 3)](graphics/private_routes_100/01-requetes-par-seconde.png)
 
Pic d'environ 98 req/s en code 200 et d'environ 17 req/s en code 204 (suppressions), soit environ 115 req/s au total. Les codes 401, 404 et 409 sont presque invisibles ; les 401 viennent probablement de vérifications manuelles sans jeton, faites avant le test.
 
**Figure 11 : Instances Cloud Run actives et inactives**
 
![Instances actives (test 3)](graphics/private_routes_100/02-instances.png)
 
Une seule instance sert tout le trafic (maximum de 1 sur 8). Après la fin de la charge (vers 19h47), elle passe à l'état *idle* puis disparaît vers 20h02, soit environ 15 minutes plus tard.
 
**Figure 12 : Latence côté serveur (p50 / p95 / p99)**
 
![Latence (test 3)](graphics/private_routes_100/03-latence.png)
 
Pendant la charge, les latences restent de l'ordre de quelques dizaines de millisecondes. Le pic d'environ 950 ms vers 19h30 précède le test : il correspond à des démarrages à froid lors de vérifications manuelles du service.
 
**Figure 13 : CPU Cloud Run**
 
![CPU Cloud Run (test 3)](graphics/private_routes_100/04-cpu-cloud-run.png)
 
Pic d'environ 47 % avec une seule instance.
 
**Figure 14 : Mémoire Cloud Run**
 
![Mémoire Cloud Run (test 3)](graphics/private_routes_100/05-memoire-cloud-run.png)
 
Entre 25 et 29 % des 512 MiB pendant le test (environ 16 % avant, instance en démarrage).
 
**Figure 15 : Connexions Cloud SQL**
 
![Connexions Cloud SQL (test 3)](graphics/private_routes_100/06-connexions-cloud-sql.png)
 
Les connexions montent progressivement de 2 à 5 (pool d'une instance, plafonné à 5) puis reviennent à 2.
 
**Figure 16 : CPU Cloud SQL**
 
![CPU Cloud SQL (test 3)](graphics/private_routes_100/07-cpu-cloud-sql.png)
 
Pic d'environ 21 %, contre environ 5 % au repos.
 
**Figure 17 : Résumé `k6` du test 3 (pic 100 it/s)**
 
![Résumé k6 test 3](graphics/private_routes_100/08-k6-test3.png)
 
48 599 itérations, 63 810 requêtes, 1,30 % d'erreurs (première version du script), p95 de 41 ms.
 
#### Captures : test 4 (routes privées, pic 300 it/s)
 
**Figure 18 : Requêtes par seconde**
 
![Requêtes par seconde (privé)](graphics/private_routes_300/01-requetes-par-seconde.png)
 
Pic d'environ 300 req/s en code 200 et d'environ 50 req/s en code 204 (suppressions de lignes de panier). Les codes 201, 404 et 409 sont presque invisibles.
 
**Figure 19 : Instances Cloud Run actives et inactives**
 
![Instances actives (privé)](graphics/private_routes_300/02-instances.png)
 
Le nombre d'instances actives passe de 1 à 5 pendant la montée, puis oscille entre 4 et 5 sur le palier. Après la fin de la charge (vers 23h13), les instances passent à l'état *idle* et retombent à 0 vers 23h28 : le scale-in complet prend environ 15 minutes.
 
**Figure 20 : Latence côté serveur (p50 / p95 / p99)**
 
![Latence (privé)](graphics/private_routes_300/03-latence.png)
 
p50 d'environ 15 ms et p95 d'environ 35 ms, stables. Le p99 monte à environ 145 ms vers 23h06, pendant l'ajout d'instances, puis redescend.
 
**Figure 21 : CPU Cloud Run**
 
![CPU Cloud Run (privé)](graphics/private_routes_300/04-cpu-cloud-run.png)
 
Pic d'environ 58 %, puis plateau autour de 48 % une fois 4 à 5 instances en place : les instances ne sont pas saturées.
 
**Figure 22 : Mémoire Cloud Run**
 
![Mémoire Cloud Run (privé)](graphics/private_routes_300/05-memoire-cloud-run.png)
 
Entre 28 et 31 % des 512 MiB, sans dérive.
 
**Figure 23 : Connexions Cloud SQL**
 
![Connexions Cloud SQL (privé)](graphics/private_routes_300/06-connexions-cloud-sql.png)
 
20 à 21 connexions au pic, soit environ 4 connexions par instance pour 5 instances (pool plafonné à 5 par instance), plus quelques connexions système au repos.
 
**Figure 24 : CPU Cloud SQL**
 
![CPU Cloud SQL (privé)](graphics/private_routes_300/07-cpu-cloud-sql.png)
 
Pic d'environ 49 %, contre environ 24 % sur les routes publiques à 800 req/s : les routes privées sollicitent davantage la base.
 
**Figure 25 : Résumé `k6` du test 4 (pic 300 it/s)**
 
![Résumé k6 test 4](graphics/private_routes_300/08-k6-test4.png)
 
138 599 itérations, 183 550 requêtes, 24 vraies erreurs, aucune itération abandonnée.
 
#### Captures : test 5 (routes privées, pic 800 it/s)
 
*Les petites variations visibles avant 23h55 (instances, CPU) correspondent à un lancement interrompu du test (arrêté à 22 %) ; le test 5 proprement dit commence vers 23h55 et se termine vers 00h08.*
 
**Figure 26 : Requêtes par seconde**
 
![Requêtes par seconde (test 5)](graphics/private_routes_800/01-requetes-par-seconde.png)
 
Le débit en code 200 monte à environ 700 req/s (environ 850 req/s tous codes confondus) et reste à ce niveau environ 8 minutes (vers 00h00–00h08). On observe aussi environ 80 req/s de codes 204 (suppressions), environ 45 req/s de codes 404, environ 15 req/s de codes 409 (réponses métier)et environ 0.2 req/s de codes 500.
 
**Figure 27 : Instances Cloud Run actives et inactives**
 
![Instances actives (test 5)](graphics/private_routes_800/02-instances.png)
 
Le nombre d'instances actives passe de 2 à 8 entre 23h57 et 00h00, puis reste à **8 instances actives** jusqu'à environ 00h09 : le plafond configuré est atteint. À la fin de la charge, les instances passent à l'état *idle*.
 
**Figure 28 : Latence côté serveur (p50 / p95 / p99)**
 
![Latence (test 5)](graphics/private_routes_800/03-latence.png)
 
Pendant le palier, le p50 reste autour de 60 ms, mais le p95 monte jusqu'à environ 340 ms et le p99 jusqu'à environ 530 ms, contre environ 35 ms et 145 ms au test 4.
 
**Figure 29 : CPU Cloud Run**
 
![CPU Cloud Run (test 5)](graphics/private_routes_800/04-cpu-cloud-run.png)
 
Le CPU oscille entre 55 et 68 % avec 8 instances : Cloud Run n'est pas saturé.
 
**Figure 30 : Mémoire Cloud Run**
 
![Mémoire Cloud Run (test 5)](graphics/private_routes_800/05-memoire-cloud-run.png)
 
Entre 36 et 39 % des 512 MiB, sans dérive.
 
**Figure 31 : Connexions Cloud SQL**
 
![Connexions Cloud SQL (test 5)](graphics/private_routes_800/06-connexions-cloud-sql.png)
 
Les connexions atteignent **40**, soit 8 instances x 5 connexions : tous les pools sont pleins.
 
**Figure 32 : CPU Cloud SQL**
 
![CPU Cloud SQL (test 5)](graphics/private_routes_800/07-cpu-cloud-sql.png)
 
Le CPU de la base monte progressivement avec la charge et reste à **100 % pendant environ 6 minutes** (vers 00h02–00h08) : Cloud SQL est saturé.
 
**Figure 33 : Résumé `k6` du test 5 (pic 800 it/s)**
 
![Résumé k6 test 5](graphics/private_routes_800/08-k6-test5.png)
 
342 495 itérations, 442 912 requêtes, 20 932 itérations abandonnées, 2 seuils sur 4 échoués.
 
---
 
#### Analyse
 
**Routes publiques**
 
- **Autoscaling horizontal** : à 200 req/s, une seule instance suffit (CPU à environ 57 %). À 800 req/s, Cloud Run passe de 1 à 4 instances au rythme de la montée en charge, et le CPU par instance retombe autour de 56 % une fois les instances ajoutées.
- **Latence stable** : le p95 reste d'environ 45 ms quand le débit est multiplié par 4. Les pics de p99 (environ 250 ms) coïncident avec le démarrage de nouvelles instances.
- **Ressources** : la mémoire reste sous 36 % des 512 MiB et le CPU de Cloud SQL sous 25 % : le CPU de Cloud Run est la ressource limitante sur ces routes.
- **Capacité estimée** : environ 200 req/s par instance, soit une capacité théorique d'environ 1600 req/s à 8 instances. Cette valeur est une extrapolation, pas une mesure.
**Routes privées**
 
- **Les lectures privées sont aussi rapides que les routes publiques** à faible charge : à 100 it/s, le p95 est de 41 ms. La vérification du jeton Firebase n'ajoute pas de coût visible.
- **La base devient le point sensible.** À 300 it/s (environ 350 req/s au pic), le CPU de Cloud SQL atteint environ 49 %, soit le double de celui observé à 800 req/s sur les routes publiques, alors que le CPU de Cloud Run reste autour de 50 %. Le test 5 a confirmé cette tendance : à 800 it/s, le CPU de Cloud SQL sature à 100 %.
- **Progression avec la charge** : de 100 à 300 puis 800 it/s, le pic de CPU de Cloud SQL passe d'environ 21 % à 49 % puis 100 %, le nombre d'instances actives de 1 à 5 puis 8, et les connexions Cloud SQL de 5 à 20 puis 40.
- **Latence mesurée par k6 vs côté serveur** : le p95 k6 du test 4 (226 ms) est nettement supérieur au p95 côté serveur (environ 35 ms). L'écart inclut le trajet réseau depuis Cloud Shell et, probablement, l'attente de démarrage de nouvelles instances quand la charge monte plus vite que l'autoscaling (hypothèse non vérifiée, cohérente avec le maximum de 2,38 s).
- **Nombre d'instances** : 5 instances sur 8 ont été mobilisées. Le plafond configuré (8, au niveau du service et de la révision) n'a pas été atteint : l'autoscaler n'a pas jugé nécessaire d'en ajouter, le CPU étant sous le seuil de déclenchement.
- **Protection de la base** : les connexions suivent le nombre d'instances (20 à 21 pour 5 instances). Avec 8 instances, le maximum serait d'environ 40 connexions, qui doit rester inférieur à `max_connections`.
- **Défaut de concurrence détecté** : sur les 24 vraies erreurs du test 4, seules 2 ont été journalisées (échantillonnage) : deux `404 Ressource introuvable` sur `POST /api/cart/items`. La cause probable est une course lecture-puis-écriture non atomique dans cette route (ligne trouvée par `findFirst`, puis supprimée par une autre requête avant l'`update`). Une correction possible est un `upsert` transactionnel avec une contrainte d'unicité `(cartId, articleId)`.
- **Scale-in** : après la fin de la charge, les instances passent à l'état *idle*, puis retombent à 0 environ 15 minutes plus tard (`min-instances = 0`).
- **Cold start** : la révision déployée est déclarée saine en environ 1,4 s, ce qui limite l'impact des démarrages à froid.
**Test 5 (pic 800 it/s) : saturation**
 
- **Limite atteinte** : Cloud Run a mobilisé ses 8 instances (plafond configuré), les 40 connexions autorisées par les pools (8 x 5) ont été utilisées et le CPU de Cloud SQL est resté à 100 % pendant environ 6 minutes, alors que le CPU de Cloud Run n'a pas dépassé environ 68 %. Le facteur limitant est donc la **base de données**, et non la capacité de calcul de Cloud Run.
- **Dégradation de la latence** : côté serveur, le p95 monte à environ 340 ms et le p99 à environ 530 ms. Côté `k6`, la latence moyenne est de 1,45 s, le p95 de 1,55 s et le maximum de 1 minute (délai maximal par défaut de `k6`), pour une médiane qui reste à 81 ms : une minorité de requêtes attend très longtemps.
- **Débit effectif inférieur à la consigne** : 421 itérations/s en moyenne pour un pic visé de 800, avec 20 932 itérations abandonnées. Les 2 000 utilisateurs virtuels disponibles ont été utilisés : quand les réponses ralentissent, `k6` a besoin de davantage d'utilisateurs virtuels pour tenir le débit.
- **Erreurs** : 1,89 % de vraies erreurs (8 394), soit 6 148 lectures qui n'ont pas répondu 200 et 2 246 écritures en échec ; des requêtes sans réponse (statut 0) apparaissent dans les journaux de `k6`, ce qui est cohérent avec des délais dépassés. Les seuils `errors` et p95 sont échoués, `http_req_failed` et `write_errors` restent validés.
- **Plafond de requêtes simultanées** : avec 8 instances x 50 requêtes simultanées, Cloud Run traite au plus 400 requêtes en parallèle. Avec une latence moyenne d'environ 1,45 s et un débit moyen d'environ 545 req/s, on estime environ 790 requêtes en vol (débit x latence), au-delà de ce plafond : les requêtes supplémentaires sont mises en file d'attente. Cette estimation peut expliquer en partie l'écart entre la latence serveur et celle mesurée par `k6`.
- **Conclusion** : la capacité utile des routes privées se situe entre 300 it/s (aucune dégradation, p95 serveur d'environ 35 ms) et 800 it/s (saturation de Cloud SQL). Pistes d'amélioration, non testées : palier Cloud SQL supérieur (CPU et mémoire), index supplémentaires au-delà des quatre index déjà posés sur les clés étrangères (`@@index` dans `schema.prisma`), réduction du nombre de requêtes SQL par appel (par exemple `getOrCreateActiveCart` et la récupération de l'utilisateur à chaque requête), mise en cache des lectures du catalogue.
- **Coût des tests** : le coût de Cloud SQL dépend du temps pendant lequel l'instance est allumée, et non de la charge appliquée (voir la section 7).
#### Limites
 
- Le générateur de charge est unique (Cloud Shell, une seule région) : au-delà de quelques centaines de req/s, il peut devenir le facteur limitant. Le champ `dropped_iterations` de `k6` permet de le détecter (valeur nulle sur les tests 1 à 4).
- Les tests ont été réalisés avec 10 comptes de test et au plus 20 articles : le jeu de données est petit, et les écritures de panier ne couvrent pas tout le parcours d'achat (la création de commandes n'est pas incluse par défaut dans le scénario).
- Les réponses métier normales (409 et 404) ne sont pas comptées comme des erreurs dans les tests 4 et 5 ; elles restent chiffrées à part dans le résumé.
- Les tests publics (1 et 2, 19 novembre) ont été faits avant la migration d'ajout des index (`20261128090900_add_indexes`, datée du 28 novembre) et avec Cloud Run en `europe-west1` ; les tests privés (3 à 5, 29 novembre) avec Cloud Run et Cloud SQL en `europe-west9`. Les deux séries ne sont donc pas strictement comparables.
- Le plafond de 8 instances n'a été atteint qu'au test 5 (routes privées, 800 it/s) ; sur les routes publiques (4 instances au pic de 800 req/s), la capacité au-delà (environ 1600 req/s à 8 instances) reste une extrapolation.
- Au test 5, le nombre d'utilisateurs virtuels (jusqu'à 2 000) a dépassé le nombre de paires (compte, article) disponibles (10 comptes x 20 articles = 200) : l'unicité des paires n'est plus garantie, ce qui explique en partie le grand nombre de réponses 404 et 409 attendues (13 957 et 6 134).
- Le test 5 a été précédé d'un lancement interrompu à 22 % ; sa charge apparaît dans les graphiques avant 23h55.
 
---

## 7. Gestion des ressources & procédure de nettoyage (Cleanup)

### Bonnes pratiques appliquées
- **Scale-to-zero** (`--min-instances 0`) et `--cpu-throttling` sur les deux services Cloud Run (coût nul hors trafic, réveil automatique à la première requête).
- Plafonnement strict de `--max-instances` (`5` et `8`).
- Suppression des anciens services `europe-west1` et des triggers Cloud Build inutilisés.
- Arrêt de l'instance Cloud SQL (`gave-bdd-dev`) hors périodes de développement/évaluation pour interrompre la facturation compute (CPU/RAM).

### Mise en pause & redémarrage pour l'évaluation
Le compte correcteur dispose des rôles `roles/viewer` (inspection du projet) et `roles/cloudsql.editor` (démarrage/arrêt de l'instance Cloud SQL uniquement, sans droit de suppression).

- **Redémarrer la base avant les tests** :
  - **Console GCP** : projet `gave-64` → **SQL** → `gave-bdd-dev` → cliquer sur **Start** (attendre ~1 à 2 min que le statut passe à *Runnable*).
  - **Ou via Cloud Shell / CLI** :
    ```bash
    gcloud sql instances patch gave-bdd-dev \
      --project=gave-64 \
      --activation-policy=ALWAYS
    ```
- **Vérifier que l'application est prête** (Cloud Run se réveille automatiquement) :
  ```bash
  curl -s https://gave-backend-190425491239.europe-west9.run.app/health
  ```
- **Remettre en pause après l'évaluation** :
  - **Console GCP** : **SQL** → `gave-bdd-dev` → **Stop**
  - **Ou via CLI** :
    ```bash
    gcloud sql instances patch gave-bdd-dev \
      --project=gave-64 \
      --activation-policy=NEVER
    ```

### Coûts observés

#### Coût par service (Billing → Reports, regroupé par service)
 
| Service | Coût | Part du total | Rôle dans le projet |
|---|---|---|---|
| Cloud SQL | 13,14 $ | 95,2 % | Instance PostgreSQL `gave-bdd-dev`, facturée selon le temps d'activité de l'instance |
| Persistent Disk | 0,46 $ | 3,3 % | Stockage disque |
| Cloud Run | 0,13 $ | 0,9 % | `gave-backend` et `gave-frontend`, facturés à l'usage (requêtes et temps de traitement) |
| Artifact Registry | 0,03 $ | 0,2 % | Stockage des images Docker (`gave-repo`) |
| Compute Engine | 0,02 $ | 0,1 % | Montant négligeable |
| Network Analyzer | 0,01 $ | 0,1 % | Outil de diagnostic réseau, montant négligeable |
| Network Topology | 0,01 $ | 0,1 % | Outil de diagnostic réseau, montant négligeable |
| Performance Dashboards | 0,00 $ | 0 % | Montant négligeable |
| Cloud Storage | 0,00 $ | 0 % | Bucket `images_gave` |
| **Total** | **13,80 $** | **100 %** | |

#### Coût Cloud SQL
Relevé du coût **Cloud SQL** (Billing → Reports, mois de novembre, filtré sur le produit Cloud SQL) :

![Coût journalier de Cloud SQL](graphics/costs/cloud-sql-cout-journalier.png)

| Jour | Coût Cloud SQL (environ) | Activité |
|---|---|---|
| 18 novembre | 1,35 $ | Premiers déploiements |
| 19 novembre | 2,60 $ | Tests de charge sur routes publiques (tests 1 et 2) |
| 20 au 27 novembre | 0,34 $ par jour | Instance arrêtée : coût de fond (stockage), d'après la lecture du graphique |
| 28 novembre | 3,64 $ | Migration vers `europe-west9`, ajout des index |
| 29 novembre | 2,78 $ | Tests de charge sur routes privées (tests 3 à 5) |
| **Total Cloud SQL** | **13, 14 $** | |

Lectures :

- **Cloud SQL est le principal poste de coût observé** : il est facturé tant que l'instance est allumée, quelle que soit la charge. Les tests de charge n'ont presque rien ajouté en eux-mêmes ; les jours de tests (19 et 29 novembre) sont chers parce que l'instance était allumée pendant la journée.
- **L'arrêt de l'instance hors des périodes de travail** (`--activation-policy=NEVER`) fait tomber le coût à environ 0,34 $ par jour (20 au 27 novembre) : c'est la mesure d'économie la plus efficace.
- **Cloud Run** est facturé à la requête, avec *scale-to-zero* : aucune instance n'est facturée en l'absence de trafic.
- Coût des autres services (Cloud Run, Artifact Registry, Cloud Build, Secret Manager, Logging) : _à compléter avec Billing → Reports, regroupé par service_.
- Coût total du projet sur la période : **13.30 $**.

### Nettoyage complet en fin de projet
```bash
# 1. Supprimer les services Cloud Run
gcloud run services delete gave-backend --region=europe-west9 --quiet
gcloud run services delete gave-frontend --region=europe-west9 --quiet

# 2. Supprimer l'instance Cloud SQL
gcloud sql instances delete gave-bdd-dev --quiet

# 3. Supprimer les images Artifact Registry
gcloud artifacts repositories delete gave-repo --location=europe-west9 --quiet

# 4. Supprimer le bucket Cloud Storage (et son contenu)
gcloud storage rm -r gs://images_gave

# 5. Supprimer les secrets Secret Manager et le Service Account dédié
gcloud secrets delete DATABASE_URL --quiet
gcloud secrets delete FIREBASE_PRIVATE_KEY --quiet
gcloud iam service-accounts delete gave-backend-sa@gave-64.iam.gserviceaccount.com --quiet
```

---

## 8. Innovations réalisées
- **Authentification complète** : Firebase Auth (Email/Password + Google OAuth) + contrôle d'accès par rôle (`user` / `admin`) côté API et UI.
- **Stockage sécurisé par URLs signées V4** avec upload direct navigateur → GCS et cache mémoire côté backend.
- **CI/CD automatisé** via Cloud Build + Artifact Registry avec injection dynamique d'environnement (`config.json` Nginx).
- **Robustesse transactionnelle** : décrémentation atomique du stock dans `POST /api/orders` contre les accès concurrents.
- **Validation de scalabilité** : scripts de tests de charge `k6` + observabilité Cloud Monitoring.
