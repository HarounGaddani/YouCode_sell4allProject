# Analyse de données avec Pandas – Sell4All

## Description

Ce projet a été réalisé dans le cadre d'un exercice d'apprentissage de Python et de la bibliothèque Pandas.

L'objectif est d'analyser un fichier CSV contenant des informations sur les clients de Sell4All, d'effectuer plusieurs traitements statistiques, de nettoyer les données et d'exporter un nouveau fichier CSV contenant uniquement les données utiles.

---

## Objectifs

Le projet répond aux objectifs suivants :

- Lire un fichier CSV avec Pandas.
- Afficher les cinq premières lignes du jeu de données.
- Afficher un résumé technique des données.
- Identifier les types de données présents dans le fichier.
- Expliquer les notions de « non-null » et les types de données.
- Calculer la moyenne et la médiane des colonnes :
  - Age
  - Customer spendings
- Calculer la médiane de l'âge pour chaque pays.
- Générer un graphique à barres représentant les dépenses moyennes des clients par pays.
- Nettoyer les données en :
  - supprimant les clients ayant dépensé moins de 10 € ;
  - supprimant les lignes dupliquées.
- Générer un nouveau fichier CSV contenant uniquement les colonnes :
  - Country
  - Age
  - Gender
  - Customer spendings

---

## Technologies utilisées

- Python 3
- Pandas
- Matplotlib
- Jupyter Notebook

---

## Structure du projet

```
Sell4All_Pandas/
│
├── sell4all_pandas.ipynb
├── README.md
├── dataset-sell4all.csv
├── datasell_nettoyees_sell4all.csv
│
└── images/
    └── char(bar).png
```

---

## Fonctionnalités réalisées

- Lecture du fichier CSV.
- Affichage des cinq premières lignes.
- Résumé technique du jeu de données.
- Analyse des types de données.
- Calcul de la moyenne et de la médiane.
- Calcul de la médiane de l'âge par pays.
- Création d'un graphique à barres.
- Suppression des clients ayant dépensé moins de 10 €.
- Suppression des doublons.
- Export des données nettoyées dans un nouveau fichier CSV.

---

## Installation

Installer les bibliothèques nécessaires :

```bash
pip install pandas matplotlib
```

Ou, si un fichier `requirements.txt` est ajouté :

```bash
pip install -r requirements.txt
```

---

## Exécution

1. Ouvrir le notebook `sell4all_pandas.ipynb`.
2. Exécuter les cellules dans l'ordre.
3. Le programme effectue automatiquement :
   - l'analyse des données ;
   - les calculs statistiques ;
   - la visualisation graphique ;
   - le nettoyage des données ;
   - la création du fichier CSV nettoyé.

---

## Résultat

À la fin de l'exécution, un nouveau fichier est généré :

```
datasell_nettoyees_sell4all.csv
```

Ce fichier contient uniquement les colonnes suivantes :

- Country
- Age
- Gender
- Customer spendings

Les données exportées sont nettoyées :
- des clients ayant dépensé moins de 10 € ;
- des lignes dupliquées.

---

## Aperçu

Le projet génère un graphique à barres représentant les dépenses moyennes des clients par pays.

![Graphique des dépenses par pays](images%20(results)/char%20(bar).png)

---

## Auteur

Haroun Gaddani

Projet réalisé dans le cadre de la formation YouCode pour l'apprentissage de Python et de la bibliothèque Pandas.