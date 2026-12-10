# 18 saisons de Premier League (2000-2018) : domicile, buts et arbitres

Mini-projet d'analyse de données en Python (pandas, matplotlib, seaborn), à partir des résultats de 6 840 matchs de Premier League anglaise, de la saison 2000-01 à la saison 2017-18.

## Questions étudiées

1. **L'avantage à domicile a-t-il diminué au fil des saisons ?**
2. **Le nombre moyen de buts par match a-t-il évolué ?**
3. **Les cartons jaunes et rouges varient-ils selon l'arbitre ?**

## Source des données

- **Jeu de données** : [English Premier League](https://www.kaggle.com/datasets/saife245/english-premier-league), par SAIF UDDIN, sur Kaggle (version 4, téléchargée en octobre 2026).
- **Licence** : Open Database License pour la base, Database Contents License pour le contenu. L'utilisation est autorisée en citant la source.
- **Contenu** : un fichier CSV par saison (date, équipes, score, résultat, arbitre, tirs, cartons…) et un fichier de classements finaux par équipe (`EPLStandings.csv`).
- **Accès** : les fichiers bruts sont inclus dans `data/raw/` (2,7 Mo au total). Pour les retélécharger, cliquer sur *Download* sur la page Kaggle, puis copier le contenu du dossier `Datasets/` dans `data/raw/`.

Les fichiers de `data/raw/` ne sont jamais modifiés : tout le nettoyage est fait par le code.

## Structure du dépôt

```
projet-kaggle/
├── data/
│   ├── raw/              fichiers d'origine (une saison par fichier, classements)
│   └── processed/        fichiers produits par les notebooks
├── notebooks/
│   ├── 01_exploration.ipynb
│   ├── 02_nettoyage.ipynb
│   └── 03_analyse.ipynb
├── src/
├── figures/              graphiques enregistrés par 03_analyse
├── requirements.txt
└── README.md
```

## Installation

Avec Python 3.9 ou plus récent :

```bash
git clone <url-du-depot>
cd projet-kaggle
python3 -m venv .venv
source .venv/bin/activate        # Windows : .venv\Scripts\activate
pip install -r requirements.txt
```

## Ordre d'exécution

Les notebooks s'exécutent dans l'ordre, chacun avec *Restart* puis *Run All*. Les chemins sont relatifs au dossier `notebooks/`.

| Notebook | Rôle | Produit |
|---|---|---|
| `01_exploration.ipynb` | Inspection des fichiers, conversion des dates (deux formats mélangés), choix des 18 saisons complètes, fusion | `data/processed/saisons_2000_2018.csv` |
| `02_nettoyage.ipynb` | Valeurs manquantes, doublons, noms d'arbitres (162 → 60), cartons, cohérence des résultats, noms d'équipes, colonnes calculées | `data/processed/saisons_propres.csv` |
| `03_analyse.ipynb` | Agrégations, jointure avec les classements, analyse par mois, réponses aux trois questions | `figures/*.png` |

## Principaux résultats

### 1. L'avantage à domicile n'a pas nettement diminué

Les équipes à domicile gagnent 46,8 % de leurs matchs de 2000-01 à 2008-09, et 46,1 % de 2009-10 à 2017-18 (tendance de −0,09 point par saison). La victoire à domicile reste toujours le résultat le plus fréquent.

![Résultats par saison](figures/02_resultats_par_saison.png)

La jointure avec les classements finaux montre que cet avantage dépend surtout du niveau de l'équipe : 71 % de victoires à domicile pour les équipes classées 1re à 4e, contre 26 % pour celles classées 18e à 20e.

![Victoires à domicile selon le classement](figures/03_victoires_domicile_par_niveau.png)

### 2. Le nombre de buts par match a légèrement augmenté

Il passe de 2,57 buts par match (2000-01 à 2008-09) à 2,74 (2009-10 à 2017-18). Par mois, mai est le plus prolifique (2,84 buts par match) et août le moins (2,55).

![Buts par saison](figures/04_buts_par_saison.png)

### 3. Le nombre de cartons varie nettement selon l'arbitre

Parmi les 36 arbitres ayant dirigé au moins 50 matchs, la moyenne va de 2,17 cartons jaunes par match (M Halsey) à 3,74 (M Riley). En comparant chaque match à la moyenne de sa saison, pour neutraliser l'évolution des cartons au fil des années, l'écart entre les extrêmes reste d'environ 1,6 jaune par match.

![Cartons jaunes par arbitre](figures/06_cartons_par_arbitre.png)

Les autres figures (distribution des buts, buts par mois) sont dans `figures/` et commentées dans `03_analyse.ipynb`.

## Principales décisions de nettoyage

- **Dates** : deux formats mélangés (`19/08/00` et `17/08/2002`), tous convertis en vraies dates.
- **Saisons** : 2018-19 (160 matchs) et 2019-20 (260 matchs) sont incomplètes et exclues. On garde 18 saisons complètes de 380 matchs.
- **Arbitres** : 162 écritures différentes pour 60 arbitres (« M Dean », « Mike Dean », « Dean, M. L »…), ramenées au format « initiale + nom ».
- **Équipes** : « Middlesboro » et « Middlesbrough » uniformisés (38 matchs).
- **Classements** : un doublon supprimé, une erreur de nom corrigée (Reading → QPR en 2014-15).

Chaque décision est justifiée et chiffrée dans `02_nettoyage.ipynb` et `03_analyse.ipynb`.

## Limites

- **Période** : 2000-01 à 2017-18 seulement. Les résultats ne disent rien des saisons plus récentes.
- **Classements** : le fichier s'arrête en 2015-16 et contient des erreurs. 798 matchs sans classement sont exclus de l'analyse par niveau.
- **Cartons** : un deuxième jaune transformé en rouge n'est pas compté comme jaune supplémentaire, ce qui sous-estime légèrement les jaunes.
- **Arbitres** : ils ne sont pas tirés au sort entre les matchs. Les arbitres expérimentés dirigent souvent les matchs les plus tendus. Les écarts observés sont des associations, pas des preuves de sévérité.
- **Noms d'arbitres** : deux homonymes ayant la même initiale seraient fusionnés.
