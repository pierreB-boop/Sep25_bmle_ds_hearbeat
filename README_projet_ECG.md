# Projet ECG - Classification de Signaux Cardiaques

Ce projet vise à développer un modèle de deep learning capable de classifier des signaux ECG en battements normaux ou pathologiques, en utilisant des techniques de transfer learning.

## Équipe projet
Projet réalisé dans le cadre de la formation Data Scientist / ML Engineer par :

- Pierre Barbetti (GitHub: @user1)
- Raphaël Da Silva (GitHub: @user2)
- Martine Mateus (GitHub: @user3)
- Laurent Piacentile (GitHub: @user4)

## Objectifs techniques
- Analyse de signaux ECG bruts (1D, 125 Hz, 188 points)
- Classification de battements cardiaques
- Utilisation de deep learning (CNN 1D, LSTM…)

## Structure du projet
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


### 1. Cloner le dépôt
```bash
git clone https://github.com/ton-org/projet-ecg.git
cd projet-ecg
```

### 2. Installer les dépendances
```bash
pip install -r requirements.txt
```

## 📄 Licence

Projet réalisé dans un cadre éducatif. Ne pas utiliser à des fins médicales réelles.
