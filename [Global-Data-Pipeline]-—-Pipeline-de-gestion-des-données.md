# Pipeline de gestion des données

> Guide complet : acquisition, import, enrichissement, calculs d'ensoleillement et mises à jour.

---

## Table des matières

1. [Vue d'ensemble](#1--vue-densemble)
2. [Sources de données](#2--sources-de-données)
3. [Prérequis & Infrastructure](#3--prérequis--infrastructure)
4. [Phase 1 — Téléchargement](#4--phase-1--téléchargement)
5. [Phase 2 — Import en base](#5--phase-2--import-en-base)
6. [Phase 3 — Enrichissement](#6--phase-3--enrichissement)
7. [Phase 4 — Calcul des profils d'horizon](#7--phase-4--calcul-des-profils-dhorizon)
8. [Phase 5 — Calcul des stats solaires](#8--phase-5--calcul-des-stats-solaires)
9. [Phase 6 — Validation](#9--phase-6--validation)
10. [Pipeline complet (tout-en-un)](#10--pipeline-complet-tout-en-un)
11. [Mises à jour périodiques](#11--mises-à-jour-périodiques)
12. [Sauvegarde & Restauration](#12--sauvegarde--restauration)
13. [Schéma de la base de données](#13--schéma-de-la-base-de-données)
14. [Algorithmes & Constantes](#14--algorithmes--constantes)
15. [Requêtes SQL pour le blog](#15--requêtes-sql-pour-le-blog)
16. [Résumé des commandes Make](#16--résumé-des-commandes-make)
17. [Variables d'environnement](#17--variables-denvironnement)
18. [Arborescence des fichiers data](#18--arborescence-des-fichiers-data)

---

## 1 — Vue d'ensemble

```
┌─────────────────────────────────────────────────────────────────────┐
│                      TÉLÉCHARGEMENT                                │
│  BD TOPO (bâtiments 3D Paris)     Terrasses Paris (Open Data)      │
│  download_bdtopo.sh               download_terrasses.sh            │
└──────────────┬─────────────────────────────┬────────────────────────┘
               │                             │
               ▼                             ▼
┌─────────────────────────────────────────────────────────────────────┐
│                         IMPORT                                     │
│  import_batiments.py              import_terrasses.py              │
│  GPKG → reproject → 2D → INSERT  GeoJSON → filter → dedup → INSERT│
└──────────────┬─────────────────────────────┬────────────────────────┘
               │                             │
               ▼                             ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      ENRICHISSEMENT                                │
│  enrich_osm_sirene.py (OSM + SIRENE, APIs gratuites)              │
│  enrich_price_levels.py (Google Places, optionnel)                 │
└──────────────────────────┬──────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────────┐
│               CALCUL DES PROFILS D'HORIZON                        │
│  compute_horizon_profiles.py (multiprocessing)                    │
│  Pour chaque terrasse : bâtiments à 200m → profil 360°           │
└──────────────────────────┬──────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────────┐
│              CALCUL DES STATS SOLAIRES (blog)                     │
│  compute_sun_stats.py                                             │
│  Profil horizon + position du soleil → soleil oui/non par heure   │
└──────────────────────────┬──────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      API / FRONTEND                                │
│  GET /terrasses/{id}/timeline    GET /terrasses/nearby             │
│  Blog: requêtes SQL sur sun_stats                                 │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 2 — Sources de données

### 2.1 BD TOPO IGN — Bâtiments 3D de Paris

| Champ | Valeur |
|-------|--------|
| **Source** | Géoplateforme (IGN) |
| **URL** | `https://data.geopf.fr/telechargement/download/BDTOPO/BDTOPO_3-5_TOUSTHEMES_GPKG_LAMB93_D075_2025-12-15/` |
| **Format** | GeoPackage (.gpkg) dans une archive 7z (~200 Mo) |
| **Projection** | Lambert-93 (EPSG:2154) — **reprojeté en WGS84 à l'import** |
| **Couche utilisée** | `batiment` — polygones avec hauteur en mètres |
| **Fréquence de mise à jour** | Trimestrielle (IGN) |
| **Licence** | Licence ouverte Etalab 2.0 |

### 2.2 Terrasses autorisées — Paris Open Data

| Champ | Valeur |
|-------|--------|
| **Source** | opendata.paris.fr |
| **URL** | `https://opendata.paris.fr/api/explore/v2.1/catalog/datasets/terrasses-autorisations/exports/geojson?limit=-1` |
| **Format** | GeoJSON (géométrie Point) |
| **Filtre appliqué** | `typologie == "TERRASSE OUVERTE"` uniquement |
| **Champs clés** | `nom_enseigne`, `adresse`, `arrondissement`, `siret`, `longueur`, `largeur`, `typologie` |
| **Fréquence de mise à jour** | Mensuelle environ |
| **Licence** | Licence ODbL |

### 2.3 OpenStreetMap — Bars, cafés, restaurants

| Champ | Valeur |
|-------|--------|
| **Source** | Overpass API |
| **Périmètre** | Paris intra-muros |
| **Types** | `amenity=bar`, `pub`, `cafe`, `restaurant` |
| **Usage** | Enrichissement (horaires, cuisine, outdoor_seating) + import de bars sans terrasse déclarée |
| **Cache local** | `data/raw/osm_paris_pois.json` |

### 2.4 SIRENE — Registre des entreprises

| Champ | Valeur |
|-------|--------|
| **Source** | API Recherche Entreprises (`recherche-entreprises.api.gouv.fr`) |
| **Usage** | Nom commercial (enseigne), état administratif, code NAF |
| **Rate limit** | 7 req/s (on se limite à ~5 req/s) |
| **Clé API** | Aucune requise |

### 2.5 Google Places (optionnel)

| Champ | Valeur |
|-------|--------|
| **Usage** | Niveau de prix, notes, téléphone, site web |
| **Variable** | `GOOGLE_PLACES_KEY` |
| **Coût** | Payant (utilisation limitée) |

### 2.6 Open-Meteo — Météo

| Champ | Valeur |
|-------|--------|
| **Usage** | Prévisions météo (couverture nuageuse, température) |
| **Clé API** | Aucune requise |
| **Cache** | Redis + PostgreSQL (`meteo_cache`) |

---

## 3 — Prérequis & Infrastructure

### Services Docker

```bash
# Démarrer l'infrastructure
docker compose up -d --build
```

| Service | Image | Rôle |
|---------|-------|------|
| **db** | `postgis/postgis:16-3.4` | PostgreSQL 16 + PostGIS + pg_trgm |
| **redis** | `redis:7-alpine` | Cache météo |
| **backend** | Custom (Python 3.12) | FastAPI + scripts data |
| **frontend** | Custom (Node 18) | React + Vite |

### Extensions PostgreSQL

Initialisées automatiquement via `infra/init-db.sql` :

```sql
CREATE EXTENSION IF NOT EXISTS postgis;     -- données spatiales
CREATE EXTENSION IF NOT EXISTS pg_trgm;     -- recherche floue par trigrammes
```

### Outils requis sur la machine hôte

- Docker & Docker Compose
- `7z` (p7zip) — pour décompresser BD TOPO
- `curl` — pour les téléchargements
- `make` — pour les raccourcis

---

## 4 — Phase 1 : Téléchargement

### Tout télécharger d'un coup

```bash
make download
```

### Opérations unitaires

#### 4.1 BD TOPO (bâtiments)

```bash
cd data && bash download_bdtopo.sh
```

**Ce que fait le script :**
1. Télécharge l'archive 7z depuis data.geopf.fr (~200 Mo)
2. Extrait le GeoPackage dans `data/raw/bdtopo_d075/`

**Fichier produit :** `data/raw/bdtopo_d075/*.gpkg`

#### 4.2 Terrasses Paris

```bash
cd data && bash download_terrasses.sh
```

**Ce que fait le script :**
1. Appelle l'API Paris Open Data (export GeoJSON complet)
2. Sauvegarde dans `data/raw/terrasses_paris.geojson`

**Fichier produit :** `data/raw/terrasses_paris.geojson`

---

## 5 — Phase 2 : Import en base

### Prérequis

Les migrations Alembic doivent être appliquées avant l'import :

```bash
make migrate
# Équivaut à : docker compose exec backend alembic upgrade head
```

### Tout importer d'un coup

```bash
make import
# Applique les migrations puis importe bâtiments + terrasses
```

### Opérations unitaires

#### 5.1 Import des bâtiments

```bash
docker compose exec backend python /app/data/import_batiments.py
```

**Étapes du script :**
1. Lit la couche `batiment` du GeoPackage (geopandas)
2. **Filtre** : conserve uniquement `hauteur > 0`
3. **Renomme** : `altitude_minimale_sol` → `altitude_sol`
4. **Reprojette** : EPSG:2154 (Lambert-93) → EPSG:4326 (WGS84)
5. **Supprime la dimension Z** : géométries 3D → 2D
6. **Éclate les MultiPolygons** en Polygons simples
7. **INSERT** en masse dans la table `batiments`

**Table cible :** `batiments` (~170 000 bâtiments parisiens)

#### 5.2 Import des terrasses

```bash
docker compose exec backend python /app/data/import_terrasses.py
```

**Étapes du script :**
1. Lit le GeoJSON `data/raw/terrasses_paris.geojson`
2. **Filtre** : conserve uniquement `typologie == "TERRASSE OUVERTE"`
3. **Déduplique** par couple `(siret, adresse)`
4. Extrait les coordonnées (Point)
5. **INSERT** dans la table `terrasses` avec `source='paris_opendata'`

**Table cible :** `terrasses` (~4 000 terrasses ouvertes)

---

## 6 — Phase 3 : Enrichissement

### Enrichissement OSM + SIRENE (gratuit)

```bash
make enrich
# Équivaut à : docker compose exec backend python -m data.enrich_osm_sirene
```

**Étapes du script `enrich_osm_sirene.py` :**

1. **Téléchargement OSM** — Requête Overpass API pour tous les bars/pubs/cafés/restaurants dans Paris
2. **Enrichissement depuis OSM** :
   - Matching par SIRET (exact)
   - Puis matching par nom flou (rapidfuzz, seuil > 80%) + proximité spatiale (< 50 m)
   - Champs ajoutés : `opening_hours`, `cuisine`, `outdoor_seating`, `osm_id`
   - **Ne remplace jamais** les données existantes
3. **Enrichissement depuis SIRENE** :
   - Lookup par numéro SIRET via l'API Recherche Entreprises
   - Champs ajoutés : `enseigne_sirene`, `etat_administratif`, `code_naf`
   - Renseigne `nom_commercial` si vide
4. **Import de nouveaux bars OSM** :
   - Insère les bars/pubs OSM sans terrasse déclarée
   - Déduplique par proximité (< 5 m = même lieu)
   - `source='osm'` pour traçabilité

**Options :**
```bash
# Ré-enrichir toutes les terrasses (même déjà enrichies)
docker compose exec backend python -m data.enrich_osm_sirene --force

# Sauter l'import de nouveaux bars OSM
docker compose exec backend python -m data.enrich_osm_sirene --skip-osm-import

# Limiter les appels SIRENE
docker compose exec backend python -m data.enrich_osm_sirene --limit 500
```

### Enrichissement Google Places (optionnel, payant)

```bash
# Niveau de prix, notes, téléphone, site web
docker compose exec backend python -m data.enrich_price_levels --limit 100

# Backfill des noms commerciaux manquants
docker compose exec backend python -m data.backfill_nom_commercial --limit 500
```

**Requiert** la variable `GOOGLE_PLACES_KEY`.

---

## 7 — Phase 4 : Calcul des profils d'horizon

C'est l'étape la plus gourmande en CPU. Elle calcule pour chaque terrasse un profil à 360° des obstacles (bâtiments) qui bloquent le soleil.

```bash
make compute
# Équivaut à : docker compose exec backend python /app/data/compute_horizon_profiles.py
```

### Algorithme

Pour chaque terrasse sans profil existant :
1. Requête PostGIS : tous les bâtiments dans un rayon de **200 m**
2. Pour chaque bâtiment :
   - Conversion des coordonnées du polygone en mètres (depuis l'observateur)
   - Calcul de l'azimut et de l'angle d'élévation de chaque arête
   - Mise à jour du tableau `FLOAT[360]` avec l'élévation max par degré d'azimut
3. Stockage du profil dans `horizon_profiles`

### Options

```bash
# Spécifier le nombre de workers parallèles
docker compose exec backend python /app/data/compute_horizon_profiles.py --workers 4

# Taille des batchs (sauvegarde tous les N profils)
docker compose exec backend python /app/data/compute_horizon_profiles.py --batch-size 200

# Recalculer TOUS les profils (supprime les existants)
docker compose exec backend python /app/data/compute_horizon_profiles.py --force
```

### Performance

- ~40–100 terrasses/seconde (machine 8 cœurs)
- ~5–10 minutes pour ~4 000 terrasses
- Utilise `multiprocessing` (parallélisation CPU)

---

## 8 — Phase 5 : Calcul des stats solaires

Calcule pour chaque terrasse et chaque heure (7h–21h) si le soleil est visible, en croisant le profil d'horizon avec la position du soleil (pysolar).

### Calculer pour des dates données

```bash
make sun-stats DATES="2026-04-05 2026-04-06"
```

### Exporter en CSV

```bash
make sun-stats-csv DATES="2026-04-05"
# Produit : data/exports/sun_stats_2026-04-05.csv
```

### Recalculer (supprimer + recalculer)

```bash
make sun-stats-clear DATES="2026-04-05"
```

### Algorithme

Pour chaque combinaison `(terrasse, date, heure)` :
1. `get_sun_position(lat, lon, datetime)` → `(altitude, azimut)` via pysolar
2. `is_sunny(profil_horizon, altitude, azimut)` → `True/False`
   - Le soleil est visible si `altitude_soleil > profil[azimut]`
3. INSERT dans `sun_stats`

### Options avancées

```bash
docker compose exec backend python /app/data/compute_sun_stats.py \
    --clear \           # supprime les données existantes pour ces dates
    --export-csv \      # exporte aussi en CSV
    --batch-size 500 \  # sauvegarde tous les 500 terrasses
    2026-04-05 2026-04-06
```

### Performance

- ~40 terrasses/seconde
- ~2 minutes pour ~4 000 terrasses × 1 date

---

## 9 — Phase 6 : Validation

```bash
make validate
# Équivaut à : docker compose exec backend python /app/data/validate_data.py
```

**Vérifications :**
- Nombre de lignes dans chaque table (batiments, terrasses, horizon_profiles, meteo_cache)
- Statistiques de hauteur des bâtiments (min, avg, max)
- Bounding box des données géographiques
- Top 5 des arrondissements par nombre de terrasses

### Analyse rapide d'ensoleillement (sans écriture en base)

```bash
docker compose exec backend python /app/data/top_sunshine.py --date 2026-04-05 --limit 20
```

Affiche le classement des terrasses les plus ensoleillées (~1 seconde, pas de table `sun_stats` requise).

---

## 10 — Pipeline complet (tout-en-un)

### Setup initial (première installation)

```bash
# 1. Démarrer les services
docker compose up -d --build

# 2. Télécharger les données brutes
make download

# 3. Migrer + importer + valider
make import
make validate

# 4. Enrichir
make enrich

# 5. Calculer les profils d'horizon
make compute

# 6. (Optionnel) Calculer les stats solaires pour le blog
make sun-stats DATES="2026-04-05"
```

### Reset complet (repartir de zéro)

```bash
# Supprime les volumes Docker (base de données incluse)
make clean

# Puis refaire le setup initial
docker compose up -d --build
make download
make import
make enrich
make compute
```

---

## 11 — Mises à jour périodiques

> **`make update` est la seule commande à lancer régulièrement.** Elle suffit à récupérer les dernières terrasses déclarées, faire tous les rapprochements (OSM, SIRENE) et calculer les profils d'horizon pour que chaque nouvel établissement soit immédiatement opérationnel sur la timeline et la carte.
>
> **Fréquence recommandée :** hebdomadaire ou mensuelle.

### Pipeline de mise à jour automatique

```bash
make update
# Équivaut à : docker compose exec backend python -m data.update_pipeline
```

**Ce que fait `update_pipeline.py` (dans l'ordre) :**

| Étape | Action | Résultat |
|-------|--------|----------|
| 1 | Télécharge le GeoJSON terrasses à jour depuis Paris Open Data | Données fraîches |
| 2 | **Sync terrasses** : UPSERT des nouvelles, mise à jour des champs mutables, marquage `etat_administratif='F'` pour les supprimées | Nouvelles terrasses en base |
| 3 | Télécharge les POIs OSM (Overpass API) | Cache OSM local mis à jour |
| 4 | Enrichit depuis OSM (matching SIRET puis proximité) | Horaires, cuisine, outdoor_seating |
| 5 | Enrichit depuis SIRENE (noms commerciaux) | Nom commercial, état administratif |
| 6 | Importe les nouveaux bars OSM sans terrasse déclarée | Bars supplémentaires |
| 7 | Calcule les profils d'horizon **uniquement pour les nouvelles terrasses** | Profils 360° prêts → timeline fonctionnelle |

A la fin de `make update`, **toutes les nouvelles terrasses sont entièrement opérationnelles** : elles apparaissent sur la carte, leur timeline d'ensoleillement est calculable en temps réel, et leurs métadonnées (nom, horaires, type de cuisine…) sont renseignées.

**Options :**
```bash
# Sauter le re-téléchargement (utiliser le fichier local)
docker compose exec backend python -m data.update_pipeline --skip-download

# Sauter le calcul des profils d'horizon
docker compose exec backend python -m data.update_pipeline --skip-horizons

# Forcer le ré-enrichissement de toutes les terrasses
docker compose exec backend python -m data.update_pipeline --force
```

**Fréquence recommandée :** hebdomadaire ou mensuelle.

### Ce qui n'est PAS dans `make update`

- Les **bâtiments** (BD TOPO) ne changent que trimestriellement → à réimporter manuellement après chaque nouvelle version de la BD TOPO
- Les **stats solaires** (`sun_stats`) sont calculées à la demande pour des dates spécifiques → `make sun-stats`
- L'enrichissement **Google Places** (payant) → `python -m data.enrich_price_levels`

---

## 12 — Sauvegarde & Restauration

### Sauvegarde

```bash
make db-backup
# Produit : backup_terrasses_YYYYMMDD_HHMM.dump (format pg_dump binaire)
```

### Restauration

```bash
# Restaurer un backup
docker compose exec -T db pg_restore -U terrasse -d terrasse_soleil --clean < backup_terrasses_20260322_1400.dump
```

### Accès direct à PostgreSQL

```bash
make db-shell
# Ouvre un shell psql interactif
```

---

## 13 — Schéma de la base de données

### Table `batiments`

```sql
id              INT PRIMARY KEY
geometry        POLYGON (WGS84, index spatial GiST)
hauteur         FLOAT          -- hauteur du bâtiment en mètres
altitude_sol    FLOAT          -- altitude du sol (optionnel)
```

### Table `terrasses`

```sql
id                  INT PRIMARY KEY
nom                 TEXT NOT NULL       -- nom de l'établissement
adresse             TEXT                -- adresse postale
arrondissement      VARCHAR(5)          -- "75001" à "75020"
geometry            POINT (WGS84)       -- coordonnées de la terrasse
typologie           VARCHAR(50)         -- "TERRASSE OUVERTE", etc.
siret               VARCHAR(20)         -- n° SIRET (indexé)
longueur            FLOAT               -- longueur en mètres
largeur             FLOAT               -- largeur en mètres
source              VARCHAR(30)         -- "paris_opendata" ou "osm"
created_at          DATETIME

-- Enrichissement Google Places
price_level         INT                 -- 0 (gratuit) à 4 ($$$$)
google_place_id     VARCHAR(300)
place_type          VARCHAR(50)
rating              FLOAT
user_rating_count   INT
phone               VARCHAR(100)
website             VARCHAR(500)
google_maps_uri     VARCHAR(500)
nom_commercial      VARCHAR(300)        -- nom d'affichage préféré

-- Enrichissement OSM
osm_id              BIGINT (indexé)
opening_hours       TEXT
cuisine             TEXT
outdoor_seating     BOOLEAN

-- Enrichissement SIRENE
enseigne_sirene     VARCHAR(300)
etat_administratif  VARCHAR(2)          -- "A" (actif) ou "F" (fermé)
code_naf            VARCHAR(10)

-- Traçabilité enrichissement
enrichment_source   VARCHAR(50)         -- "osm", "sirene", "google"...
enrichment_date     DATETIME
```

### Table `horizon_profiles`

```sql
terrasse_id     INT PRIMARY KEY (FK → terrasses ON DELETE CASCADE)
profile         FLOAT[360]      -- angle d'élévation max par degré d'azimut
computed_at     DATETIME
```

### Table `meteo_cache`

```sql
id              INT PRIMARY KEY
lat_grid        FLOAT           -- latitude arrondie à la grille
lon_grid        FLOAT           -- longitude arrondie à la grille
date            DATE
hourly_data     JSONB           -- données météo par heure
fetched_at      DATETIME
UNIQUE (lat_grid, lon_grid, date)
```

### Table `sun_stats` (créée dynamiquement)

```sql
terrasse_id     INT (FK → terrasses ON DELETE CASCADE)
date            DATE
heure           INT             -- 7 à 21
sun_altitude    FLOAT           -- degrés au-dessus de l'horizon
sun_azimuth     FLOAT           -- 0°=N, 90°=E, 180°=S, 270°=O
soleil          BOOLEAN         -- true si la terrasse reçoit le soleil
PRIMARY KEY (terrasse_id, date, heure)
-- Index : (date), (date, heure)
```

### Migrations Alembic

Les migrations sont dans `backend/alembic/versions/` :

| Migration | Description |
|-----------|-------------|
| `001_initial_schema` | Tables batiments, terrasses, horizon_profiles, meteo_cache |
| `002_add_price_level` | Colonnes price_level, google_place_id |
| `003_add_google_place_details` | Colonnes place_type, rating, phone, website, google_maps_uri |
| `004_add_nom_commercial` | Colonne nom_commercial |
| `005_add_osm_sirene_fields` | Champs OSM + SIRENE + traçabilité enrichissement |
| `006_widen_phone_column` | Élargissement phone VARCHAR(30) → VARCHAR(100) |

---

## 14 — Algorithmes & Constantes

### Calcul du profil d'horizon

Le profil d'horizon est un tableau de 360 valeurs (une par degré d'azimut) représentant l'angle d'élévation maximal des obstacles.

**Constantes clés :**

| Constante | Valeur | Fichier |
|-----------|--------|---------|
| `OBSERVER_HEIGHT_M` | 1.5 m | `shadow.py` |
| `BUILDING_SEARCH_RADIUS_M` | 200 m | `shadow.py` |
| `M_PER_DEG_LAT` | 111 320 m | `shadow.py` |
| `M_PER_DEG_LON_PARIS` | ~73 603 m | `shadow.py` |

**Convention d'azimut :** 0° = Nord, 90° = Est, 180° = Sud, 270° = Ouest (sens horaire).

**Convention d'élévation :** 0° = horizon, 90° = zénith.

**Algorithme simplifié :**
```
Pour chaque bâtiment dans un rayon de 200 m :
  Pour chaque arête du polygone :
    Calculer la distance horizontale (en mètres)
    Calculer l'azimut depuis l'observateur
    Calculer l'angle d'élévation = atan2(hauteur_bâtiment - 1.5, distance)
    Mettre à jour profile[azimut] = max(profile[azimut], élévation)
```

### Détermination soleil/ombre

```python
def is_sunny(profile, sun_altitude, sun_azimuth):
    return sun_altitude > profile[round(sun_azimuth) % 360]
```

### Position du soleil

- Bibliothèque : **pysolar**
- Entrée : `(latitude, longitude, datetime UTC)`
- Sortie : `(altitude en degrés, azimut en degrés)`

### Matching OSM

| Méthode | Critère | Priorité |
|---------|---------|----------|
| SIRET exact | Même numéro SIRET | 1 (meilleur) |
| Nom flou + proximité | Score rapidfuzz > 80% ET distance < 50 m | 2 |
| Proximité seule | Distance < 50 m | 3 |

### Constantes de rate limiting

| API | Limite | Délai appliqué |
|-----|--------|----------------|
| Overpass (OSM) | timeout 120s | — |
| SIRENE | 7 req/s | 0.2s entre requêtes |
| Google Places | selon quota | 0.2s entre requêtes |

---

## 15 — Requêtes SQL pour le blog

Le fichier `data/blog_stats_queries.sql` contient toutes les requêtes d'analyse éditoriale. Paramètre : remplacer `:target_date` par la date ciblée.

### Module 1 — KPIs globaux

| Requête | Description |
|---------|-------------|
| Q1-A | Nombre total de terrasses (avec/sans profil d'horizon) |
| Q1-B | Distribution par arrondissement |
| Q1-C | Répartition soleil/ombre sur une date |
| Q1-D | Terrasses "défavorisées" (< 2h de soleil) |

### Module 2 — Palmarès soleil

| Requête | Description |
|---------|-------------|
| Q2-A | Top 10 terrasses les plus ensoleillées |
| Q2-B | Flop 10 (les plus à l'ombre = refuge canicule) |
| Q2-C | Arrondissement champion soleil |
| Q2-D | Arrondissement champion ombre |
| Q2-E | Top 10 terrasses 100% à l'ombre 12h–16h (canicule) |
| Q2-F | Terrasses "mixtes" (soleil matin, ombre après-midi) |

### Module 3 — Anatomie des terrasses

| Requête | Description |
|---------|-------------|
| Q3-A | Superficie (min, max, médiane, moyenne) |
| Q3-A bis | Top 3 plus grandes terrasses |
| Q3-B | Distribution des superficies par tranche |
| Q3-C | Répartition par typologie |

### Module 4 — Temporalité solaire

| Requête | Description |
|---------|-------------|
| Q4-A | Terrasses au soleil par heure de la journée |
| Q4-B | Heure de pointe (créneau d'or) |
| Q4-C | Comparaison multi-dates |

### Module 5 — Géographie et urbanisme

| Requête | Description |
|---------|-------------|
| Q5-A | Corrélation hauteur des bâtiments / ensoleillement |
| Q5-B | Rue la plus ensoleillée (min. 3 terrasses) |
| Q5-C | Rue la plus ombragée |

---

## 16 — Résumé des commandes Make

### Opérations unitaires

| Commande | Description | Durée estimée |
|----------|-------------|---------------|
| `make download` | Télécharge BD TOPO + terrasses | ~5 min |
| `make migrate` | Applique les migrations Alembic | ~2 sec |
| `make import` | Importe bâtiments + terrasses (lance migrate) | ~3 min |
| `make validate` | Vérifie la cohérence des données | ~2 sec |
| `make enrich` | Enrichit via OSM + SIRENE | ~5 min |
| `make compute` | Calcule les profils d'horizon | ~5–10 min |
| `make sun-stats DATES="..."` | Calcule les stats solaires | ~2 min/date |
| `make sun-stats-csv DATES="..."` | Exporte les stats en CSV | ~2 min/date |
| `make sun-stats-clear DATES="..."` | Supprime + recalcule les stats | ~2 min/date |

### Opérations globales

| Commande | Description | Quand l'utiliser |
|----------|-------------|------------------|
| `make update` | Pipeline complet : télécharge + sync + enrichit + profils | Mise à jour hebdo/mensuelle |
| `make import` | Réimport complet (bâtiments + terrasses) | Après une nouvelle version BD TOPO |
| `make clean` | Supprime tout (volumes Docker inclus) | Reset complet |

### Utilitaires

| Commande | Description |
|----------|-------------|
| `make db-backup` | Sauvegarde PostgreSQL (format binaire) |
| `make db-shell` | Shell psql interactif |
| `make dev` | Lance l'environnement de dev |
| `make prod` | Lance l'environnement de production |

---

## 17 — Variables d'environnement

### Requises pour les scripts data

| Variable | Valeur par défaut | Usage |
|----------|-------------------|-------|
| `DATABASE_URL_SYNC` | `postgresql://terrasse:devpassword@localhost:5432/terrasse_soleil` | Connexion synchrone (scripts d'import/calcul) |

### Optionnelles

| Variable | Usage |
|----------|-------|
| `GOOGLE_PLACES_KEY` | API Google Places (enrichissement prix/notes) |
| `GOOGLE_STREETVIEW_KEY` | API Google Street View (visualisation) |

### Docker uniquement

| Variable | Usage |
|----------|-------|
| `DATABASE_URL` | Connexion async (FastAPI backend, driver asyncpg) |
| `REDIS_URL` | Connexion Redis (cache météo) |
| `DB_PASSWORD` | Override du mot de passe PostgreSQL |
| `LOG_LEVEL` | Niveau de log Python (debug/info/warning) |

---

## 18 — Arborescence des fichiers data

```
data/
├── download_bdtopo.sh              # Téléchargement BD TOPO IGN
├── download_terrasses.sh           # Téléchargement terrasses Paris
├── import_batiments.py             # Import bâtiments (GPKG → PostGIS)
├── import_terrasses.py             # Import terrasses (GeoJSON → PostGIS)
├── compute_horizon_profiles.py     # Calcul profils d'horizon (multiprocessing)
├── compute_sun_stats.py            # Calcul stats solaires par heure
├── enrich_osm_sirene.py            # Enrichissement OSM + SIRENE
├── enrich_price_levels.py          # Enrichissement Google Places
├── backfill_nom_commercial.py      # Backfill noms commerciaux Google
├── update_pipeline.py              # Pipeline de mise à jour complet
├── validate_data.py                # Validation des données
├── top_sunshine.py                 # Classement rapide ensoleillement
├── blog_stats_queries.sql          # Requêtes SQL pour le blog
├── raw/                            # Données brutes téléchargées
│   ├── bdtopo_d075/                #   └─ GeoPackage BD TOPO
│   ├── terrasses_paris.geojson     #   └─ GeoJSON terrasses
│   └── osm_paris_pois.json         #   └─ Cache POIs OSM
└── exports/                        # Exports générés
    └── sun_stats_YYYY-MM-DD.csv    #   └─ Stats solaires CSV

backend/
├── alembic/versions/               # Migrations de schéma
├── app/
│   ├── models/                     # Modèles SQLAlchemy (Terrasse, Batiment...)
│   ├── services/
│   │   ├── shadow.py               # Calcul profil horizon + is_sunny()
│   │   ├── sun.py                  # Position du soleil (pysolar)
│   │   ├── osm.py                  # Intégration Overpass API
│   │   └── sirene.py               # Intégration API SIRENE
│   ├── config.py                   # Configuration (env vars)
│   └── database.py                 # Engine SQLAlchemy async
```
