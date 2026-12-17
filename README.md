# Atelier DVC — README complété

Compléter les commandes au fur et à mesure de l’atelier. Une commande
correctement complétée doit s’exécuter sans erreur dans le terminal.

## 1. Environnement

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Ou avec [uv](https://docs.astral.sh/uv/) (crée `.venv` et installe les versions de `uv.lock`) :

```bash
uv sync
source .venv/bin/activate   # ou préfixer les commandes par `uv run`
```

Vérifier :

```bash
dvc version
kaggle --version
```

## 2. Dataset

```bash
mkdir -p data/raw
kaggle datasets download -d blastchar/telco-customer-churn -p data/raw --unzip
mv data/raw/WA_Fn-UseC_-Telco-Customer-Churn.csv data/raw/telco-churn.csv
```

Vérifier :

```bash
wc -l data/raw/telco-churn.csv
head -n 5 data/raw/telco-churn.csv
```

## 3. Exécution sans DVC

```bash
python src/prepare.py
python src/train.py
python src/evaluate.py
cat metrics.json
```

## 4. Mise sous DVC

### Étape 2 — Initialiser DVC

```bash
git init
dvc init
git add .dvc/ .dvcignore
git commit -m "chore: initialise DVC"
```

### Étape 3 — Configurer le remote

```bash
mkdir -p /tmp/dvc-storage
dvc remote add -d local /tmp/dvc-storage
dvc remote list
```

### Étape 4 — Versionner le dataset

```bash
dvc add data/raw/telco-churn.csv
git add data/raw/telco-churn.csv.dvc data/raw/.gitignore
git commit -m "data: versionne le dataset Telco"
dvc push
```

Vérification :

```bash
dvc status
cat data/raw/telco-churn.csv.dvc
```

### Étape 5 — Versionner le premier modèle

```bash
python src/prepare.py
python src/train.py
dvc add models/model.pkl
git add models/model.pkl.dvc models/.gitignore
git commit -m "model: versionne le premier modèle"
dvc push
```

### Étape 6 — Passer au pipeline

Avant de déclarer models/model.pkl comme sortie de l’étape train, retirer son
suivi par dvc add :

```bash
dvc remove models/model.pkl.dvc
```

Puis créer dvc.yaml à partir de l’exemple :

```bash
cp dvc.yaml.example dvc.yaml
```

Dans dvc.yaml, compléter les trois étapes. Pour chaque étape, indiquer :

Étape prepare :

- la commande : cmd: python src/prepare.py
- les dépendances : deps: [src/prepare.py, data/raw/telco-churn.csv]
- les paramètres utilisés : params: [prepare.test_size, prepare.random_state]
- les sorties : outs: [data/processed]

Étape train :

- la commande : cmd: python src/train.py
- les dépendances : deps: [src/train.py, data/processed/train.csv]
- les paramètres utilisés : params: [train.n_estimators, train.max_depth, train.random_state]
- les sorties : outs: [models/model.pkl]

Étape evaluate :

- la commande : cmd: python src/evaluate.py
- les dépendances : deps: [src/evaluate.py, models/model.pkl, data/processed/test.csv]
- les paramètres utilisés : aucun
- les sorties : metrics: [metrics.json] (cache: false) et plots: [reports/confusion_matrix.png]

Exécuter le pipeline :

```bash
dvc repro
dvc metrics show
git add dvc.yaml dvc.lock metrics.json data/.gitignore models/.gitignore reports/.gitignore
git commit -m "pipeline: premier run DVC"
```

### Étape 7 — Démontrer la reproductibilité

Modifier train.n_estimators dans params.yaml, par exemple 200 → 400, puis :

```bash
dvc repro
dvc metrics diff
```

Observer : quelle étape est rejouée ? laquelle ne l’est pas ? pourquoi ?

- Rejouées : train, car son paramètre train.n_estimators a changé, puis
  evaluate, car elle dépend de models/model.pkl, qui a changé.
- Non rejouée : prepare, car ni son code, ni ses données, ni ses paramètres
  n’ont changé. DVC le constate en comparant les hashs avec dvc.lock.

## 5. Commandes DVC essentielles

- dvc init : initialise DVC dans le dépôt Git (crée .dvc/ et .dvcignore)
- dvc remote add : déclare un stockage distant ; -d le définit par défaut
- dvc remote list : affiche les remotes configurés et leur emplacement
- dvc add : place un fichier ou dossier sous suivi DVC (cache + fichier .dvc)
- dvc remove : arrête le suivi d’un fichier .dvc ou supprime une étape du pipeline
- dvc push : envoie les fichiers du cache local vers le remote
- dvc pull : récupère les fichiers depuis le remote vers le cache et le projet
- dvc status : signale ce qui a changé dans les données ou le pipeline
- dvc repro : exécute le pipeline en ne rejouant que les étapes modifiées
- dvc dag : affiche le graphe des dépendances entre les étapes
- dvc metrics show : affiche les métriques actuelles
- dvc metrics diff : compare les métriques actuelles à celles du dernier commit

## 6. Dépannage — à compléter quand l’erreur survient

Noter ici les erreurs rencontrées et la solution appliquée. Ne pas anticiper :
les erreurs font partie de l’apprentissage.

- Erreur : ________________________________________________
  Contexte : ________________________________________________
  Cause : ________________________________________________
  Solution : ________________________________________________

- Erreur : ________________________________________________
  Contexte : ________________________________________________
  Cause : ________________________________________________
  Solution : ________________________________________________

## 7. Journal de bord

- Version de DVC : à relever avec `dvc version`
- Version du client Kaggle : à relever avec `kaggle --version`
- Date de téléchargement du dataset : à compléter
- Nombre de lignes et de colonnes du CSV : 7043 lignes (hors en-tête) et 21 colonnes, à confirmer avec `wc -l`
- Remote configuré (nom, chemin) : local, /tmp/dvc-storage
- Hash DVC du dataset : champ md5 de data/raw/telco-churn.csv.dvc
- Hash DVC du modèle, ou étape qui le produit : étape train (hash dans dvc.lock)
- Commande unique de reproduction du pipeline : dvc repro
- Métrique principale retenue : à compléter selon metrics.json (F1 conseillé, car les classes sont déséquilibrées)
- Paramètre modifié pour la démonstration : train.n_estimators (200 → 400)
- Étape rejouée après modification : train, puis evaluate
- Étape non rejouée après modification : prepare