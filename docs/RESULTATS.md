# Résultats et évaluation

## Avant amélioration (modèle de référence)

**Genre** (réseau de neurones simple)

| Métrique | Train | Validation |
|---|---|---|
| Accuracy | 0,8646 | 0,6855 |
| Precision | 0,9728 | 0,8202 |
| Recall | 0,8700 | 0,5299 |
| AUC | 0,9399 | 0,7951 |
| Loss | 0,6779 | 1,0276 |

→ Surapprentissage net (écart train/validation, rappel de 0,53).

**Âge** (régression) : Loss 14,54 · MAE 14,7 ans · MSE 342,95 (RMSE ≈ 18,5 ans).

## Après amélioration (FairFace)

**Genre** : accuracy **93,42 %**, F1 ≈ 93 %.

| Classe | Précision | Rappel |
|---|---|---|
| Femme | 96,31 % | 90,51 % |
| Homme | 91,88 % | 96,02 % |

**Âge (classification par tranches)**

| Tranche | Observation |
|---|---|
| 0–9 ans | F1 > 75 % |
| 10–19 ans | Rappel 43,26 % (confusion avec 20–29) |
| 20–29 ans | Rappel 72,21 % (5 026 échantillons) |
| 30–59 ans | Scores ≈ 50 % (tranches proches difficiles à distinguer) |
| > 70 ans | Rappel 18,92 % (111 échantillons seulement) |

## Limites

Déséquilibre des classes, confusion entre tranches adjacentes, erreurs plus fréquentes sur les femmes (~9,5 % mal classées).

## Pistes d'amélioration

Suréchantillonnage des classes rares, focal loss, recalibrage des seuils par sous-groupe, annotation plus fine, augmentation ciblée (GAN).
