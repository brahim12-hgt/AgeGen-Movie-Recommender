# Architecture du système

## Vue d'ensemble

Le système comporte quatre modules :

| Module | Rôle | Implémentation |
|---|---|---|
| Entrée & prétraitement | Récupère l'image, la redimensionne et la normalise | `st.file_uploader` / `st.camera_input` + `AutoImageProcessor` |
| Prédiction âge/genre | Estime la tranche d'âge et le genre | Deux classifieurs FairFace (Hugging Face / PyTorch) |
| Moteur de recommandation | Sélectionne les films correspondant au profil | Filtrage Pandas sur `recom.csv` |
| Interface | Affichage des résultats et des cartes | Streamlit + HTML/CSS embarqué |

## Cas d'utilisation (UML)

Acteur : **Utilisateur** → Téléverser/capturer une image → Recevoir l'âge et le genre estimés → Obtenir des recommandations.

## Flux de données (DFD)

1. Image fournie via l'interface Streamlit
2. Prétraitement (`AutoImageProcessor`)
3. Inférence (`torch.no_grad()`, `argmax` des logits, `id2label`)
4. Filtrage : `data[(gender == genre) & (age_group == âge)]`
5. Rendu des cartes (`streamlit.components.v1.html`)

## Choix techniques

- **Transfer learning** : réutilisation de modèles FairFace pré-entraînés plutôt qu'un CNN entraîné de zéro (le modèle de référence initial souffrait de surapprentissage et d'une MAE de ~14,7 ans).
- **Streamlit** : prototypage rapide, widgets natifs (upload, caméra), déploiement simple sur Streamlit Community Cloud.
- **`st.cache_resource`** : les modèles ne sont chargés qu'une fois.

## Modèle de référence (phase initiale du PFE)

CNN inspiré d'AlexNet (TensorFlow/Keras) entraîné sur UTKFace (âge, régression) et Gender Classification Dataset (genre, binaire). Ses limites ont motivé l'adoption de FairFace.

## État actuel du moteur de recommandation

La recommandation est une **recommandation par règles démographiques** (âge × genre). Le filtrage collaboratif et le filtrage basé sur le contenu décrits dans le rapport constituent la **cible** du projet et une perspective d'évolution.
