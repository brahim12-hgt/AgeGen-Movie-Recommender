# Données

## Jeux de données du rapport

| Jeu de données | Contenu | Usage |
|---|---|---|
| [UTKFace](https://www.kaggle.com/datasets/jangedoo/utkface-new) | > 20 000 visages, âge 0–116, genre, ethnicité | Entraînement du modèle de référence (âge/genre) |
| [Gender Classification Dataset](https://www.kaggle.com/datasets/cashutosh/gender-classification-dataset) | ~23 000 images par classe (homme/femme) | Modèle de référence (genre) |
| [FairFace](https://arxiv.org/abs/1908.04913) | Visages équilibrés (ethnies, genres, âges) | Pré-entraînement des modèles finaux |

Ces jeux de données **ne sont pas inclus** dans le dépôt (taille/licences) ; téléchargez-les depuis les liens ci-dessus.

## Analyse exploratoire (EDA)

- Âges : majorité entre 25 et 30 ans (> 4 000 individus), forte présence des 15–25 ans ; peu de seniors.
- Genre : légère majorité d'hommes (~12 000) contre ~11 000 femmes.
- Déséquilibre des tranches d'âge (ex. 5 026 échantillons pour 20–29 ans vs 111 pour > 70 ans).

## `recom.csv`

70 titres : 36 films, 34 séries ; 39 « male », 31 « female » ; 9 tranches d'âge (de 5 à 13 titres par tranche).
Les valeurs de `age_group` et `gender` doivent correspondre exactement aux étiquettes renvoyées par les modèles (`0-2`, `3-9`, …, `more than 70` ; `male`/`female`).
