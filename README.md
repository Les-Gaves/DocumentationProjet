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
- **Données d'exemple (seed)** : le script de peuplement (catégories et articles eaux vives) est fourni dans `gave_backend/prisma/` et peut être appliqué après les migrations :
  ```bash
  # Application des migrations
  npx prisma migrate deploy

  # Chargement des données d'exemple (selon le script SQL ou TS)
  psql "$DATABASE_URL" -f prisma/seed.sql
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

Deux scénarios `k6` sont fournis dans `gave_backend/loadtest/` :

- `k6-load.js` : montée de 10 à 200 req/s (14 min) ;
- `k6-stress.js` : montée jusqu'à un pic paramétrable avec `PEAK` (13 min).

Les deux scénarios visent les routes publiques de l'API : `/api/articles` (50 %), `/api/categories` (30 %), `/health` (10 %) et `/` (10 %). Seuils de validation : moins de 1 à 2 % d'erreurs et p95 inférieur à 800 à 1000 ms.

Les tests sont lancés depuis Cloud Shell :

```bash
# Test 1 : jusqu'à 200 req/s
docker run --rm -i \
  -e BASE_URL=https://gave-backend-190425491239.europe-west1.run.app \
  grafana/k6 run - < gave_backend/loadtest/k6-load.js

# Test 2 : pic à 800 req/s
docker run --rm -i \
  -e BASE_URL=https://gave-backend-190425491239.europe-west1.run.app \
  -e PEAK=800 \
  grafana/k6 run - < gave_backend/loadtest/k6-stress.js
```

**Configuration testée** : Cloud Run avec concurrency 50, `min-instances` 0, `max-instances` 8, 1 vCPU, 512 MiB, et `connection_limit=5` côté Prisma.

#### Métriques suivies (Cloud Monitoring, `service_name = gave-backend`)

* `run.googleapis.com/container/instance_count` : montée en charge puis scale-in vers 0
* `run.googleapis.com/request_count` et `request_latencies` (p50 / p95 / p99)
* `run.googleapis.com/container/cpu/utilizations` et `memory/utilizations`
* `cloudsql.googleapis.com/database/postgresql/num_backends` et `database/cpu/utilization`

#### Résultats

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

#### Captures Cloud Monitoring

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

Le nombre de connexions suit le nombre d'instances : environ 5 pour 1 instance (test 1), 20 pour 4 instances (test 2), soit `instances × connection_limit (5)`. Avec 8 instances, le maximum serait de 40.

**Figure 7 : CPU Cloud SQL**

![CPU Cloud SQL](graphics/public_routes/07-cpu-cloud-sql.png)

Le CPU de la base atteint environ 12 % (test 1) puis environ 24 % (test 2) : Cloud SQL est loin de la saturation.

**Figure 8 : Résumé `k6` du test 1 (200 req/s)**

![Résumé k6 test 1](graphics/public_routes/08-k6-test1.png)

93 299 requêtes, 0 % d'erreurs, p95 de 46 ms.

**Figure 9 : Résumé `k6` du test 2 (800 req/s)**

![Résumé k6 test 2](graphics/public_routes/09-k6-test2.png)

366 299 requêtes, 0 % d'erreurs, p95 de 43,5 ms, et aucune itération abandonnée : le générateur de charge n'a pas été saturé.
#### Analyse

- **Autoscaling horizontal** : à 200 req/s, une seule instance suffit (CPU à environ 57 %). À 800 req/s, Cloud Run passe de 1 à 4 instances au rythme de la montée en charge, et le CPU par instance retombe autour de 56 % une fois les instances ajoutées. Le plafond de 8 instances n'a pas été atteint.
- **Latence stable** : le p95 reste d'environ 45 ms quand le débit est multiplié par 4. Les pics de p99 (environ 250 ms) coïncident avec le démarrage de nouvelles instances (cold starts).
- **Protection de la base** : le nombre de connexions Cloud SQL suit le nombre d'instances (4 instances × `connection_limit=5` = 20). Avec 8 instances, on resterait à 40 connexions au maximum, ce qui doit rester inférieur à `max_connections`. Le CPU de Cloud SQL reste sous 25 %.
- **Ressources** : la mémoire reste sous 36 % des 512 MiB, sans dérive. Le CPU est donc la ressource limitante.
- **Scale-in** : après la fin de la charge, les instances passent à l'état *idle*, puis retombent à 0 environ 15 minutes plus tard (`min-instances = 0`).
- **Capacité estimée** : environ 200 req/s par instance, soit une capacité théorique d'environ 1600 req/s à 8 instances. Cette valeur est une extrapolation, pas une mesure.

#### Limites

- Seules des routes publiques en lecture ont été testées. Les routes authentifiées et les écritures (panier, commandes), plus lourdes pour la base, ne sont pas couvertes.
- Le générateur de charge est unique (Cloud Shell, une seule région) : au-delà de quelques centaines de req/s, il peut devenir le facteur limitant.
- La saturation de Cloud Run (erreurs 429/503) n'a pas été atteinte, donc la limite réelle de l'API n'est pas mesurée.
- Cloud Run (`europe-west1`) et Cloud SQL (`europe-west9`) sont dans deux régions différentes, ce qui ajoute une latence réseau à chaque requête SQL.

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
