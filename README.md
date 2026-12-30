# Estimer le prix de vente d'un logement en France

<p align="center">
  <img src="reports/Page_de_presentation_rapport.png" alt="Page de présentation du rapport" width="450">
</p>

Projet final du cours « Algorithmes distribués pour le Big Data » (Master 2 Big Data, Université Paris 8).
Maxime BRONNY, n° 19009314.

## Problématique

Peut-on estimer le prix de vente d'une maison ou d'un appartement à partir de sa surface, de son type et de sa localisation ?

- Tâche : régression.
- Données : Demandes de valeurs foncières (DVF) géolocalisées, années 2022 à 2024, environ 12 millions de lignes et 2,1 Go de CSV.
- Indicateur principal : MAE en euros, complétée par la RMSE et le R².
- Méthodes : deux baselines (prix médian, prix moyen), régression linéaire, forêt aléatoire et GBT. Les trois méthodes sont réglées avec `TrainValidationSplit`.

Tout le projet est dans le notebook [notebooks/IED-M2-AlgoBigData-Notebook-Maxime BRONNY-19009314.ipynb](notebooks/IED-M2-AlgoBigData-Notebook-Maxime%20BRONNY-19009314.ipynb), enregistré avec ses sorties : il se lit directement sur GitHub, sans rien installer.

## Résultats

Résultats sur le jeu de test (471 843 logements), avec PySpark 4.3.0 en mode local sur 16 cœurs :

| Méthode | MAE (euros) | RMSE (euros) | R² |
|---|---|---|---|
| Baseline (prix médian) | 122 758 | 204 921 | -0,070 |
| Baseline (prix moyen) | 130 642 | 198 099 | 0,000 |
| Régression linéaire réglée | 84 067 | 147 667 | 0,444 |
| Forêt aléatoire réglée | 67 924 | 116 566 | 0,654 |
| GBT réglé | 59 320 | 100 649 | 0,742 |

Le modèle retenu est le GBT réglé. Il est enregistré dans `models/gbt_prix_immobilier`.

Le détail est dans le [rapport](reports/BRONNY_Maxime_Rapport.pdf) et dans le [diaporama de présentation](reports/BRONNY_Maxime_Presentation.pdf).

![MAE de chaque méthode sur le jeu de test](reports/figures/comparaison_mae.png)

## Organisation

```
IED-M2-AlgoBigData-Prix-Immobilier-Spark/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── raw/            fichiers DVF à télécharger (csv.gz)
│   └── processed/      logements nettoyés, au format Parquet
├── notebooks/
│   └── IED-M2-AlgoBigData-Notebook-Maxime BRONNY-19009314.ipynb
│                       tout le projet, de la lecture à l'évaluation
├── models/             meilleur modèle enregistré
└── reports/
    ├── BRONNY_Maxime_Rapport.pdf        rapport du projet (20 pages)
    ├── BRONNY_Maxime_Presentation.pdf   diaporama de présentation (13 diapositives)
    ├── Page_de_presentation_rapport.png
    └── figures/        graphiques produits par le notebook
```

## Données à télécharger

Les données ne sont pas dans le dépôt git (voir `.gitignore`) : les dossiers `data/raw` et `data/processed` sont vides au départ. Les fichiers se téléchargent sur data.gouv.fr (Demandes de valeurs foncières géolocalisées, Etalab, Licence Ouverte 2.0) :
https://files.data.gouv.fr/geo-dvf/latest/csv/

Pour chacune des années 2022, 2023 et 2024, télécharger le fichier `full.csv.gz` du dossier de l'année et le placer dans `data/raw` sous le nom suivant, sans le décompresser :

| Année | Fichier à télécharger | Nom dans `data/raw` | Taille |
|---|---|---|---|
| 2022 | `2022/full.csv.gz` | `dvf_2022.csv.gz` | 123 Mo |
| 2023 | `2023/full.csv.gz` | `dvf_2023.csv.gz` | 101 Mo |
| 2024 | `2024/full.csv.gz` | `dvf_2024.csv.gz` | 93 Mo |

## Relancer le projet

Prérequis : Python 3.11 ou plus (exigé par PySpark 4.3.0) et Java 17 ou 21. Le notebook réserve 8 Go de mémoire à Spark.

Après avoir cloné le dépôt, se placer à sa racine :

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

jupyter notebook "notebooks/IED-M2-AlgoBigData-Notebook-Maxime BRONNY-19009314.ipynb"
```

Dans Jupyter, lancer toutes les cellules dans l'ordre. Le notebook écrit le Parquet dans `data/processed`, les figures dans `reports/figures` et le modèle dans `models`. L'exécution complète prend environ 8 minutes 30 sur un ordinateur portable à 16 cœurs.

Deux choses varient un peu d'une exécution à l'autre : les durées affichées, et l'échantillon de réglage (378 325 logements dans l'exécution fournie), donc les MAE de validation. Les résultats sur le jeu de test sont restés identiques.
