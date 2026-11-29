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
Des scénarios `k6` sont disponibles dans `gave_backend/loadtest/` (`k6-load.js` jusqu'à 200 req/s, `k6-stress.js` paramétrable) :
```bash
docker run --rm -i \
  -e BASE_URL=https://gave-backend-190425491239.europe-west9.run.app \
  grafana/k6 run - < gave_backend/loadtest/k6-load.js
```
Métriques suivies dans **Cloud Monitoring** (`service_name = gave-backend`) :
- `run.googleapis.com/container/instance_count` (montée en charge puis *scale-in* vers 0)
- `run.googleapis.com/request_count` & `request_latencies` (p50 / p95 / p99)
- `run.googleapis.com/container/cpu/utilizations` & `memory/utilizations`
- `cloudsql.googleapis.com/database/postgresql/num_backends` & `database/cpu/utilization`

*(Insérer ici les captures d'écran du dashboard Cloud Monitoring et le résumé de sortie `k6` après exécution sur `europe-west9`.)*

---

## 7. Gestion des ressources & procédure de nettoyage (Cleanup)

### Bonnes pratiques appliquées
- **Scale-to-zero** (`--min-instances 0`) et `--cpu-throttling` sur les deux services Cloud Run.
- Plafonnement strict de `--max-instances` (`5` et `8`).
- Suppression des anciens services `europe-west1` et des triggers Cloud Build inutilisés.
- Arrêt de l'instance Cloud SQL hors périodes de développement/démo :
  ```bash
  # Mettre en pause Cloud SQL (évite la facturation compute)
  gcloud sql instances patch gave-bdd-dev --activation-policy=NEVER

  # Redémarrer avant une démo ou l'évaluation
  gcloud sql instances patch gave-bdd-dev --activation-policy=ALWAYS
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
