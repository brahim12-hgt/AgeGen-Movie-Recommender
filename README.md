# 🎬 AgeGen — Recommandation de films basée sur l'estimation de l'âge et du genre

[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://agegen.streamlit.app/)
![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Streamlit](https://img.shields.io/badge/UI-Streamlit-FF4B4B)
![PyTorch](https://img.shields.io/badge/DL-PyTorch%20%2F%20Transformers-EE4C2C)
![License](https://img.shields.io/badge/License-MIT-green)

> **Projet de Fin d'Études — Licence d'Excellence en Intelligence Artificielle**
> Université Hassan II de Casablanca · Faculté des Sciences Ben M'Sick · Département de Mathématiques et Informatique
> Encadrante : Pr. Yman Chemlal

**🌐 Démo en ligne : <https://agegen.streamlit.app/>**

---

## 📌 Présentation

**AgeGen** est une application web qui estime l'**âge** (tranche d'âge) et le **genre** d'une personne à partir d'une photo de son visage, puis propose une sélection de **films et séries** adaptés à ce profil démographique.

Le projet explore l'intersection entre **reconnaissance faciale** et **systèmes de recommandation**, avec une attention particulière à l'**équité algorithmique** : le modèle utilisé est entraîné sur **FairFace**, un jeu de données équilibré en ethnies, genres et tranches d'âge.

## ✨ Fonctionnalités

- 📤 Téléversement d'une image (`jpg`, `png`, `jpeg`) **ou** 📷 capture via la caméra
- 🧠 Estimation de la tranche d'âge et du genre (modèles FairFace)
- 🍿 Recommandations de films/séries affichées sous forme de cartes (affiche, type, genre, public cible)
- 🗂️ Base de recommandations modifiable : import d'un nouveau fichier CSV depuis la barre latérale

## 🧱 Architecture

```
Image (upload / caméra)
        │
        ▼
Prétraitement (AutoImageProcessor : redimensionnement + normalisation)
        │
        ├──► Modèle âge    : dima806/fairface_age_image_detection
        └──► Modèle genre  : dima806/fairface_gender_image_detection
                     │
                     ▼
     Filtrage de recom.csv (age_group == âge ET gender == genre)
                     │
                     ▼
          Cartes de recommandation (Streamlit)
```

Détails dans [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## 📁 Structure du dépôt

```
AgeGen/
├── app.py                 # Application Streamlit (UI + inférence + recommandation)
├── recom.csv              # Base de 70 films/séries (name, type, genre, age_group, gender, image)
├── requirements.txt       # Dépendances Python
├── .devcontainer/         # Configuration GitHub Codespaces / VS Code
├── docs/
│   ├── ARCHITECTURE.md    # Architecture et flux de données
│   ├── DATASET.md         # Données : FairFace, UTKFace, recom.csv
│   ├── RESULTATS.md       # Résultats et évaluation (rapport PFE)
│   └── ETHIQUE.md         # Biais, équité, vie privée
├── LICENSE
└── README.md
```

## 🚀 Installation et lancement

```bash
# 1. Cloner le dépôt
git clone https://github.com/<votre-utilisateur>/AgeGen.git
cd AgeGen

# 2. (Recommandé) Environnement virtuel
python -m venv venv
source venv/bin/activate        # Windows : venv\Scripts\activate

# 3. Installer les dépendances
pip install -r requirements.txt

# 4. Lancer l'application
streamlit run app.py
```

L'application est disponible sur <http://localhost:8501>.
> ℹ️ Au premier lancement, les modèles Hugging Face (~quelques centaines de Mo) sont téléchargés : une connexion Internet est nécessaire.

**GitHub Codespaces** : le dossier `.devcontainer/` lance automatiquement l'application.

## 🗃️ Format de `recom.csv`

| Colonne | Description | Exemple |
|---|---|---|
| `name` | Titre | `Frozen` |
| `type` | `movie` ou `series` | `movie` |
| `genre` | Genre cinématographique | `Animation` |
| `age_group` | `0-2`, `3-9`, `10-19`, `20-29`, `30-39`, `40-49`, `50-59`, `60-69`, `more than 70` | `10-19` |
| `gender` | `male` ou `female` | `female` |
| `image` | URL de l'affiche | `https://...` |

## 📊 Résultats principaux

| Tâche | Modèle de référence (avant) | FairFace (après) |
|---|---|---|
| **Genre** | Accuracy validation 68,6 % (surapprentissage) | **Accuracy 93,42 %**, F1 ≈ 93 % |
| **Âge** | MAE ≈ 14,7 ans | Classification par tranches (F1 > 75 % pour 0-9 ans) |

Points faibles identifiés : adolescents (rappel 43,3 %) et seniors > 70 ans (rappel 18,9 %, seulement 111 échantillons de test). Voir [`docs/RESULTATS.md`](docs/RESULTATS.md).

## 🛠️ Technologies

Python · Streamlit · PyTorch · Hugging Face Transformers · Pandas · Pillow · TensorFlow/Keras (modèle de référence) · Scikit-learn · Matplotlib/Seaborn · Google Colab · Kaggle

## ⚖️ Éthique et vie privée

Les images sont traitées en mémoire pour l'inférence et **ne sont pas stockées** par l'application. L'estimation de l'âge et du genre reste approximative et peut comporter des erreurs ; elle ne doit pas être utilisée pour des décisions importantes. Voir [`docs/ETHIQUE.md`](docs/ETHIQUE.md).

## 🔭 Perspectives

- Moteur de recommandation hybride (filtrage collaboratif + basé contenu) sur un jeu de données type MovieLens
- Prise en compte de l'humeur/émotion
- Suréchantillonnage et *focal loss* pour les classes rares (> 70 ans)
- Audit d'équité par sous-groupes (ethnies, âges)
- Détection de visage avant inférence

## 📚 Références

- Kärkkäinen & Joo, *FairFace: Face Attribute Dataset for Balanced Race, Gender, and Age*, arXiv:1908.04913
- Rothe et al., *Deep EXpectation of Real and Apparent Age from a Single Image*, IJCV 2018
- Howard et al., *MobileNets*, arXiv:1704.04861
- UTKFace : <https://www.kaggle.com/datasets/jangedoo/utkface-new>
- Modèles Hugging Face : `dima806/fairface_age_image_detection`, `dima806/fairface_gender_image_detection`

## 👤 Auteur

**[Prénom NOM]** — Licence d'Excellence en IA, Université Hassan II de Casablanca
📧 [email] · 🔗 [LinkedIn / GitHub]

## 📄 Licence

Distribué sous licence MIT — voir [`LICENSE`](LICENSE).

## ☁️ Déployer sur Streamlit Community Cloud

1. Poussez le projet sur GitHub (dépôt public).
2. Allez sur <https://share.streamlit.io> et connectez-vous avec GitHub.
3. **Create app** → *Deploy a public app from GitHub*.
4. Dépôt : `<votre-utilisateur>/AgeGen` · Branche : `main` · Fichier principal : `app.py`.
5. (Optionnel) *Advanced settings* → Python 3.11 · choisissez une sous-URL personnalisée.
6. **Deploy**. Le premier démarrage est long (installation de PyTorch + téléchargement des modèles).
