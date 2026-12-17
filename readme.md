Prédiction du Churn Client

Ce projet réalise une analyse exploratoire et statistique, puis entraîne et calibre un modèle de machine learning (HistGradientBoostingClassifier) pour estimer la probabilité de résiliation (Churn = 1) de chaque client.

Structure du projet

data/ : jeux de données (train.csv, test.csv, data_descriptions.csv)

churn_prediction.ipynb : notebook principal exécutable de bout en bout (EDA, modélisation, calibration, interprétabilité et export)

predictions.csv : prédictions générées à partir de data/test.csv (6 000 lignes hors en-tête, colonnes CustomerID et predicted_probability)

requirements.txt : dépendances Python nécessaires à l'exécution

note_de_synthese.md (ou .pdf) : note de synthèse (1 page maximum) à destination d'un public non technique

Installation de l'environnement

1. Cloner le dépôt (ou extraire l'archive .zip)

git clone <https://github.com/kadluc005/customer-churn-prediction>

cd <customer-churn-prediction>


2. Créer et activer un environnement virtuel

Avec Python standard :

python -m venv .venv


Windows :

.venv\Scripts\Activate.ps1



Linux / macOS :

source .venv/bin/activate


3. Installer les dépendances

pip install -r requirements.txt


(Ou avec uv : uv pip install -r requirements.txt)

Exécution du projet

Lancer Jupyter Notebook :

jupyter notebook final_complet-v2.ipynb


Dans l'interface Jupyter, exécuter toutes les cellules de bout en bout : Kernel → Restart & Run All.

Le fichier predictions.csv est généré et vérifié automatiquement à la racine du projet (6 000 lignes, colonnes CustomerID et predicted_probability, valeurs comprises entre 0 et 1).