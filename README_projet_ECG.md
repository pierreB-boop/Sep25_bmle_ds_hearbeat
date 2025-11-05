# Projet ECG - Classification de Signaux Cardiaques

Ce projet vise à développer un modèle de deep learning capable de classifier des signaux ECG en battements normaux ou pathologiques, en utilisant des techniques de transfer learning.

## 👥 Équipe projet
Projet réalisé dans le cadre de la formation Data Scientist / ML Engineer par :

- Prénom 1 NOM (GitHub: @user1)
- Prénom 2 NOM (GitHub: @user2)
- Prénom 3 NOM (GitHub: @user3)
- Prénom 4 NOM (GitHub: @user4)

## 🧠 Objectifs techniques
- Analyse de signaux ECG bruts (1D, 125 Hz, 188 points)
- Classification de battements cardiaques
- Utilisation de deep learning (CNN 1D, LSTM…)
- Pré-entraînement non supervisé (autoencodeur, contrastive learning)
- Fine-tuning supervisé (normal vs pathologique)

## 🗂 Structure du projet
```
├── data/            # Données brutes et prétraitées
├── notebooks/       # EDA, modèles ML, DL
├── scripts/         # Code Python structuré
├── models/          # Modèles sauvegardés
├── results/         # Graphiques, rapports
├── README.md        # Ce fichier
├── requirements.txt # Librairies nécessaires
└── .gitignore       # Fichiers à exclure
```

## 🚀 Lancer le projet

### 1. Cloner le dépôt
```bash
git clone https://github.com/ton-org/projet-ecg.git
cd projet-ecg
```

### 2. Installer les dépendances
```bash
pip install -r requirements.txt
```

## 🔬 Pipeline de travail

1. Import & visualisation des signaux ECG
2. Prétraitement & normalisation
3. Modèles ML (baseline supervisée)
4. Modèles DL (CNN, LSTM)
5. Pré-entraînement non supervisé (autoencodeur)
6. Fine-tuning supervisé (classification binaire)
7. Évaluation, interprétation, soutenance

## 📄 Licence

Projet réalisé dans un cadre éducatif. Ne pas utiliser à des fins médicales réelles.
