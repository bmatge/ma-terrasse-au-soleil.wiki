# Sun Stats — Blog Data Pipeline

Pipeline pour calculer les statistiques d'ensoleillement des terrasses parisiennes et alimenter les articles de blog.

## Vue d'ensemble

```
horizon_profiles (FLOAT[360])  +  pysolar (position solaire)
        │                              │
        └──────────┬───────────────────┘
                   ▼
        compute_sun_stats.py  ← dates en paramètre
                   │
                   ▼
          table sun_stats (terrasse_id, date, heure, soleil)
                   │
                   ▼
         blog_stats_queries.sql  ← :target_date
                   │
                   ├──→ Stats éditoriales (KPIs, palmarès)
                   ├──→ CSV exports
                   └──→ Visualisations
```

## Pré-requis

Les profils horizon doivent être calculés avant de lancer le pipeline :

```bash
make compute   # calcule horizon_profiles pour toutes les terrasses
```

## Utilisation

### 1. Calculer les stats pour des dates données

```bash
# Pâques 2026
make sun-stats DATES="2026-04-05 2026-04-06"

# Canicule été 2026
make sun-stats DATES="2026-07-15 2026-08-01"
```

Le script affiche un résumé en fin d'exécution :
- Nombre de terrasses analysées
- % au soleil global
- Nombre de "refuges canicule" (terrasses 100% ombre 12h–16h)

### 2. Exporter en CSV

```bash
make sun-stats-csv DATES="2026-04-05 2026-04-06"
```

Crée un fichier par date dans `data/exports/sun_stats_YYYY-MM-DD.csv`.

### 3. Recalculer une date

```bash
make sun-stats-clear DATES="2026-04-05"
make sun-stats DATES="2026-04-05"
```

### 4. Lancer les requêtes SQL

```bash
make db-shell
```

Puis copier-coller depuis [`data/blog_stats_queries.sql`](../blob/main/data/blog_stats_queries.sql) en remplaçant `:target_date` par la date voulue (ex: `'2026-04-05'`).

## Table `sun_stats`

| Colonne | Type | Description |
|---------|------|-------------|
| `terrasse_id` | INT (PK, FK) | Référence vers `terrasses.id` |
| `date` | DATE (PK) | Date du calcul |
| `heure` | INT (PK) | Heure (7 à 21) |
| `sun_altitude` | FLOAT | Altitude du soleil en degrés |
| `sun_azimuth` | FLOAT | Azimut du soleil en degrés |
| `soleil` | BOOLEAN | `TRUE` = au soleil, `FALSE` = à l'ombre bâtiment |

**Index** : `(date)`, `(date, heure)`

## Requêtes disponibles

Le fichier [`data/blog_stats_queries.sql`](../blob/main/data/blog_stats_queries.sql) contient toutes les requêtes, paramétrées par `:target_date`.

### Module 1 — KPIs globaux

| Requête | Description | Usage blog |
|---------|-------------|------------|
| Q1-A | Nombre total de terrasses indexées | Stat card intro |
| Q1-B | Distribution par arrondissement | Bar chart horizontal |
| Q1-C | Ratio soleil/ombre sur la date | Stat card intro |
| Q1-D | Terrasses < 2h de soleil | Stat choc |

### Module 2 — Palmarès ☀️

| Requête | Description | Usage blog |
|---------|-------------|------------|
| Q2-A | Top 10 les plus ensoleillées | Liste + lien profil |
| Q2-B | Flop 10 (les plus à l'ombre) | Angle "quand il fait 38°C" |
| Q2-C | Arrondissement champion soleil | Choroplèthe |
| Q2-D | Arrondissement champion ombre | Choroplèthe inversée |

### Module 2bis — Palmarès 🌿 canicule

| Requête | Description | Usage blog |
|---------|-------------|------------|
| Q2-E | Top 10 terrasses 100% ombre 12h–16h | "Où se réfugier quand Paris fond" |
| Q2-F | Terrasses mixtes (soleil matin / ombre après-midi) | "Le meilleur des deux mondes" |

### Module 3 — Anatomie des terrasses

| Requête | Description | Usage blog |
|---------|-------------|------------|
| Q3-A | Superficie min/max/médiane/moyenne | Stat fun |
| Q3-A bis | Top 3 plus grandes terrasses | Anecdote |
| Q3-B | Distribution des superficies (buckets) | Donut chart |
| Q3-C | Répartition par typologie | Donut chart |

### Module 4 — Temporalité solaire

| Requête | Description | Usage blog |
|---------|-------------|------------|
| Q4-A | Terrasses au soleil par heure | Line chart (courbe horaire) |
| Q4-B | Heure de pointe | "Le créneau d'or" |
| Q4-C | Comparaison multi-dates | 2 courbes superposées |

### Module 5 — Géographie et urbanisme

| Requête | Description | Usage blog |
|---------|-------------|------------|
| Q5-A | Corrélation hauteur bâtiments / ensoleillement | Scatter/bar chart |
| Q5-B | Rue la plus ensoleillée | Top 10 |
| Q5-C | Rue la plus ombragée | Top 10 (angle canicule) |

## Visualisations prévues

| # | Type | Source | Format |
|---|------|--------|--------|
| VIZ-1 | Bar chart horizontal — terrasses par arrondissement | Q1-B | 680×500 |
| VIZ-2 | Donut chart — distribution superficies | Q3-B | 400×400 |
| VIZ-3 | Line chart — terrasses au soleil par heure | Q4-A | 680×300 |
| VIZ-4 | Choroplèthe Paris — ensoleillement par arrondissement | Q2-C | 680×600 |
| VIZ-5 | Heatmap — soleil par heure (multi-dates) | Q4-C | 680×400 |

## Deux angles éditoriaux

Le même pipeline sert deux articles :

### Article 1 — "Paris en terrasse à Pâques" ☀️
- Dates : 5-6 avril 2026
- Focus : terrasses ensoleillées, créneau d'or, arrondissement champion
- Ton : positif, guide pratique

### Article 2 — "Canicule : les terrasses refuges" 🌿
- Dates : mi-juillet / début août 2026
- Focus : terrasses à l'ombre 12h-16h, terrasses mixtes, rues ombragées
- Ton : utilitaire, survie urbaine

## Fichiers

| Fichier | Rôle |
|---------|------|
| [`data/compute_sun_stats.py`](../blob/main/data/compute_sun_stats.py) | Script de calcul (paramétrable par date) |
| [`data/blog_stats_queries.sql`](../blob/main/data/blog_stats_queries.sql) | Requêtes SQL pour les stats blog |
| `data/exports/` | CSV exportés (gitignored) |
