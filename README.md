# Centrales électriques du monde : puissance, combustible et hydraulique en Afrique

**Auteur :** Bienvenu Makedika (travail seul) · Statistiques exploratoires · décembre 2026

**Jeu de données :** `centrales` ([fiche](catalogue/centrales/FICHE.md))

## Question

Deux questions de départ : (1) la puissance d'une centrale électrique est-elle différente selon son combustible ? (2) la part de l'hydraulique est-elle plus forte en Afrique que dans le reste du monde ?

## Jeu de données

Global Power Plant Database (World Resources Institute, avec Google, KTH, Enipedia et le Global Energy Observatory), licence CC BY 4.0. Une ligne = une centrale électrique. 34 936 lignes dans 167 pays, toutes conservées après la préparation. Le fichier a été extrait et préparé pour le cours par Thiago Lefebure (11 colonnes sur 36).

## Reproduire l'analyse

```bash
git clone https://github.com/bmakedika/stats-exploratoires-Bienvenu.git
cd stats-exploratoires-Bienvenu
pip install -r requirements.txt
jupyter lab notebooks/analyse.ipynb
```

Puis, dans Jupyter : *Noyau → Redémarrer et tout exécuter*.

## Résultats clés

1. **La puissance diffère nettement selon le combustible** : médiane de 600 MW pour le charbon contre 5,8 MW pour le solaire ; ANOVA : F = 1 331, p < 0,001, η² = 0,186 (effet fort). Le test de Kruskal-Wallis va dans le même sens (H = 10 267, p < 0,001).
2. **L'hydraulique est plus présente en Afrique** : 25,8 % des centrales contre 20,4 % dans le reste du monde (khi-deux : p = 0,00093), mais V de Cramér = 0,018 : association très faible, pratiquement négligeable.
3. **Les centrales récentes sont plutôt plus petites** : corrélation de Spearman ρ = −0,262 entre l'année de mise en service et la puissance (sur les 17 447 centrales datées), alors que la corrélation de Pearson est quasi nulle (r = −0,014).

![Puissance installée selon le combustible](figures/p4_puissance_combustible.png)

*Lecture : le charbon a la puissance médiane la plus élevée, le solaire la plus faible ; l'échelle verticale est logarithmique.*

## Limites

- L'année de mise en service manque pour 50,1 % des centrales, et la production 2019 pour 72,4 % (elle n'existe que pour les États-Unis).
- La base est une compilation non aléatoire publiée en 2021 : elle décrit les centrales recensées, pas nécessairement tout le parc réel. L'Afrique n'a que 631 centrales (1,8 % des lignes).
- Les tests montrent des associations, pas des causes ; l'ANOVA est à interpréter avec prudence (distribution très asymétrique, variances inégales) et ne dit pas quels combustibles diffèrent.

## Répartition du travail

Projet réalisé seul.

## Usage de l'IA

J'ai utilisé **Claude** (Anthropic), assistant IA, pendant tout le projet. Voici ce que je lui ai demandé et ce que j'en ai fait :
- **Comprendre** les notions du cours (types de variables, Q-Q plot, ANOVA, khi-deux, taille d'effet, variable confondante).
- **Organiser le travail** : plan des 7 parties, workflow Git (branches, Draft PR, fusion).
- **Code** : Claude m'a fourni le code des deux tests de la partie 5 (ANOVA, Kruskal-Wallis, khi-deux) et plusieurs corrections de code (conversion en catégories, graphique en échelle logarithmique, affichage des tableaux avec `display`).
- **Relecture** : Claude a relu mon notebook, vérifié mes chiffres et signalé des erreurs, que j'ai corrigées (par exemple l'effectif analysé du test 2, 34 936 et non 34 932).
- **Interprétations :** Claude m'a donné les chiffres des tests, des repères (taille d'effet) et des questions pour guider mes conclusions ; **[À CONFIRMER PAR VOUS : indiquez ce que vous avez rédigé vous-même et ce que l'IA a reformulé ou corrigé dans les conclusions]**.

## Sources

- Données : Global Energy Observatory, Google, KTH Royal Institute of Technology in Stockholm, Enipedia, World Resources Institute. *Global Power Plant Database*, 2021. https://github.com/wri/global-power-plant-database. Licence CC BY 4.0.
- Code : tests de la partie 5 fournis par Claude (assistant IA) ; le reste vient du modèle du cours.
