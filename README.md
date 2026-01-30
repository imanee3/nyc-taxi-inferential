# NYC Yellow Taxi — EDA & Statistiques inférentielles (Sample 1%)

## Description
Ce repository contient un notebook d’EDA et d’analyses statistiques inférentielles sur un **échantillon (1%)** des courses NYC Yellow Taxi.
L’objectif est de comprendre le dataset, nettoyer les données principales et produire des indicateurs (moyennes, proportions) avec **intervalles de confiance (95%)**, ainsi que des visualisations temporelles et géographiques.

---

## Données
- Fichier : `sample.csv`
- Chemin utilisé dans le notebook :
  - `/Volumes/workspace/default/nyc_taxi_data/sample_1pct/sample.csv`

---

## Librairies utilisées
- `pandas`, `numpy`
- `matplotlib`
- `scipy` (`stats`, `ttest_ind`)

---

## Contenu du notebook (EDA + Inférence)

### 1) Chargement & inspection
- Lecture du sample (`pd.read_csv`)
- Vérification dimensions (`shape`), aperçu (`head`)
- Analyse des valeurs manquantes (`isnull().sum()`)

### 2) Analyse exploratoire ciblée
Analyse des distributions (value_counts) pour :
- `passenger_count`
- `RatecodeID`
- `store_and_fwd_flag`
- `congestion_surcharge`
- `airport_fee`

Contrôle cohérence temporelle :
- Comptage des lignes où `tpep_pickup_datetime > tpep_dropoff_datetime`

### 3) Nettoyage des données (sample)
- `passenger_count` : imputation par **médiane**
- `RatecodeID` : imputation par **mode**
- `store_and_fwd_flag` : imputation par `"N"`
- `congestion_surcharge` : imputation par `0`
- `airport_fee` : fusion avec `Airport_fee` puis imputation par `0`
- Suppression de la colonne dupliquée : `Airport_fee`
- Conversion des dates pickup/dropoff en `datetime`
- Correction des inversions pickup/dropoff par **swap** si pickup > dropoff
- Vérification post-nettoyage : `isnull().sum()`

### 4) Statistiques inférentielles (IC 95%)
Calcul d’intervalles de confiance (95%) via quantile normal (z) pour :
- **Prix moyen d’une course** (`fare_amount`)
- **Distance moyenne** (`trip_distance`)
- **Durée moyenne** (`duration_min`) calculée à partir des datetimes
- **Proportion de courses avec tip > 0**

### 5) Analyse temporelle
Création de variables :
- `hour` (heure)
- `day_of_week` (jour)
- `week` (semaine ISO)

Calcul :
- Proportions de courses par heure + IC (95%)

Visualisations :
- Distribution des courses par **heure** (bar)
- Distribution des courses par **jour de semaine** (bar)
- Distribution des courses par **semaine** (line)

### 6) Analyse géographique (zones)
Calculs sur le sample :
- Top 10 zones **pickup** (PULocationID) avec **fare moyen** le plus élevé
- Top 10 zones **dropoff** (DOLocationID) avec **fare moyen** le plus élevé
- Top 10 zones pickup les plus fréquentes (proportions)

Graphiques :
- Bar charts sur les top zones (pickup / dropoff)
- Bar chart top 10 pickup par proportion

### 7) Outliers
- Courses chères : `fare_amount > 200`
  - moyenne + IC (95%) sur ce sous-ensemble
- Courses longues : `trip_distance > 30`
  - moyenne + IC (95%) sur ce sous-ensemble

### 8) Tips & paiement
- `tip_ratio = tip_amount / fare_amount`
- Ratio moyen tip/fare par type de paiement (filtré sur payment_type ∈ {1,2} et fare_amount > 0)
- Test statistique :
  - **Welch t-test** (`ttest_ind(..., equal_var=False)`) entre tip_ratio :
    - `payment_type == 1` (Credit Card)
    - `payment_type == 2` (Cash)

---

## Exécution
1. Ouvrir le notebook (Databricks ou local)
2. Vérifier le chemin `sample_path`
3. Exécuter les cellules dans l’ordre

---

## Sorties produites
- Tableaux d’IC 95% (fare, distance, durée, proportion tip>0, proportions par heure)
- Graphiques temporels (heure / jour / semaine)
- Graphiques top zones (pickup / dropoff) + top proportions pickup
- Résultat du Welch t-test (t-statistic, p-value)
