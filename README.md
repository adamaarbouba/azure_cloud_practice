# Azure Cloud Practice — Prévision de la consommation électrique (PJME)

Pipeline end-to-end de données et de Machine Learning sur **Microsoft Azure** pour la prévision horaire de la consommation électrique à partir du jeu de données `PJME_hourly.csv`.

## Structure du dépôt

- [notebook/practice.ipynb](notebook/practice.ipynb) — **Phase 1** : Exploration, nettoyage, feature engineering (`Hour`, `DayOfWeek`, `Month`, `Year`, `IsWeekend`, `lag_24`, `lag_168`, `roll_24`), séparation chronologique 80 % / 20 %, entraînement (`LinearRegression`), comparaison à la référence `lag_24` et analyse des résidus.
- [data/pjme-hourly.csv](data/pjme-hourly.csv) — Jeu de données source (`145 366` relevés horaires, `2002-01-01` → `2018-08-03`).
- [Rapport_Projet_Azure.docx](Rapport_Projet_Azure.docx) — **Rapport technique** complet couvrant l'architecture Azure (Data Factory, ADLS Gen2 Medallion, Azure ML Designer, Key Vault, Application Insights), les résultats d'évaluation, les limites du modèle et la gouvernance.

## Architecture Azure (Phase 2)

| Service | Ressource | Rôle |
| :--- | :--- | :--- |
| **Azure Data Factory** | `factoryadam1` | Pipeline `pipelineadamcopy` (`copy_source_to_raw`) vers `raw/YYYY/MM/DD/` |
| **Azure Data Lake Storage Gen2** | `adamstorageacc1` | Couches Medallion (`source`, `raw`, `silver`, `gold`) + `models` (accès `Private`) |
| **Azure Machine Learning** | `workspaceadam1` | Pipeline `pjme-medallion` (nettoyage, features, split 80/20, entraînement, scoring, évaluation) |
| **Azure Key Vault** | `keyvualtadam1` | Stockage sécurisé des secrets et clés d'accès |
| **Application Insights** | `insighadam1` | Observabilité et journalisation |

## Résultats (Phase 1 — Split chronologique 80 % / 20 %)

Jeu de données nettoyé : `145 224` observations (`116 179` entraînement / `29 045` test).

| Modèle | MAE (MW) | RMSE (MW) | R² | MAPE (%) |
| :--- | :---: | :---: | :---: | :---: |
| **Baseline (`lag_24`)** | 2 184,27 | 3 009,02 | 0,7851 | 6,93 % |
| **Régression linéaire** | **1 837,41** | **2 448,84** | **0,8577** | **5,82 %** |
