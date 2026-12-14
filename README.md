# Pharmaceutical Sales Data Analysis

## Description

Ce projet consiste à analyser les ventes pharmaceutiques à l'aide de Python afin d'identifier les tendances de vente, les catégories de médicaments les plus vendues et les variations mensuelles.

## Objectifs

- Calculer les quantités totales vendues par catégorie ATC.
- Identifier les catégories les plus vendues sur différentes périodes.
- Analyser les ventes durant l'année 2017.
- Comparer les moyennes quotidiennes de vente.
- Étudier la saisonnalité des ventes de la catégorie R03.

## Technologies utilisées

- Python 3
- Pandas
- Matplotlib
- Google Colab
- Jupyter Notebook

## Dataset

Source : [Pharma Sales Data – Kaggle](https://www.kaggle.com/datasets/milanzdravkovic/pharma-sales-data)

Fichier utilisé : `salesdaily.csv`.

## Structure du projet

```text
Analysing-pharmaceutical-sales-data/
│
├── data/
│   └── salesdaily.csv
│
├── notebooks/
│   └── analyse_ventes_pharmaceutiques.ipynb
│
├── .gitignore
└── README.md
```

## Résultats principaux

- La catégorie N02BE possède le volume total de ventes le plus élevé.
- N02BE est également la catégorie la plus vendue en 2017.
- N02BE présente la moyenne quotidienne de ventes la plus élevée.
- Les ventes de R03 varient selon les mois, avec une moyenne particulièrement élevée en décembre.

## Limitation

Le dataset contient des catégories ATC, mais pas les noms commerciaux individuels des médicaments. Il n'est donc pas possible de classer les marques avec les données disponibles.

## Réalisation

Projet réalisé dans le cadre de mon apprentissage de l'analyse de données avec Python.