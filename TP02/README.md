# TP02 — Entraînement et évaluation du modèle

**Objectif :** reconnaître mes 3 gestes (stationary, periodic, impact) à partir des 4 caractéristiques du TP01, puis mesurer les performances sur une session réservée au test.

- Données : mes captures du TP01 (dossier `data/`), 255 fenêtres valides, 17 par geste et par session.
- Entraînement : sessions s01 à s04 (204 fenêtres). Test : session s05 (51 fenêtres).

## 1. De la donnée au modèle

### Étape 1 — Vérifier l'environnement

![Vérification TensorFlow](captures/01_verif_tensorflow.png)

TensorFlow 2.21.0 se charge bien. Les lignes WARNING et oneDNN sont des messages d'information.

### Étape 2 — Construire la table des caractéristiques

![Construction de la table](captures/02_build_features.png)

255 fenêtres, toutes valides. Chaque session a 17 fenêtres par geste : aucune case à 0, donc chaque session contient les trois gestes.

### Étape 3 — Contrôler les données avant d'entraîner

Le rapport qualité a été vérifié au TP01 (cadence ≈ 115 Hz, pas de lacunes). Ma première copie du dépôt n'avait pas encore `plot_tp01.py` : je l'ai récupéré depuis le dépôt du cours.

![Génération des figures](captures/03_plot_figures.png)

![Boîtes](figures/features_boites.png)

Periodic est bien séparé : son rms (≈ 0.4 g) est beaucoup plus grand que celui des autres gestes. Pour dominant_hz, stationary et impact se recouvrent beaucoup.

![Nuages](figures/features_nuages.png)

Les 3 gestes forment 3 groupes, mais quelques fenêtres stationary s'approchent des impact. Le modèle risque donc surtout de confondre stationary et impact.

### Étape 4 — Choisir la session de test

Session de test : **s05**, choisie avant l'entraînement. s01 à s04 servent à l'entraînement.

### Étape 5 — Lancer l'entraînement

```sh
uv run python -m tinyml2027.train_motion --test-session s05
```

![Entraînement sans export](captures/04_entrainement_sans_export.png)

Premier essai : les scores s'affichent, mais le programme s'arrête sans message après `TEST dense`, pendant l'export du modèle. Aucun fichier n'est créé à part `model.keras`. J'ai refait une copie à jour du dépôt (`git clone` + `./scripts/setup.sh`), sans changement. Avec le réglage `TINYML_VERBOSE=1`, prévu dans le code, le programme va jusqu'au bout :

```sh
TINYML_VERBOSE=1 uv run python -m tinyml2027.train_motion --test-session s05
```

![Entraînement et matrice de confusion](captures/05_entrainement_matrice_confusion.png)

Contrôle : la première ligne liste seulement s01 à s04, s05 n'y est pas. Les scores sont identiques à ceux du premier essai. La matrice de confusion et `artefacts : artifacts\motion` s'affichent à la fin.

### Étape 6 — Vérifier les fichiers produits

![Fichiers produits](captures/06_verif_fichiers.png)

Les 8 fichiers attendus sont présents dans `artifacts/motion/`.

### Variante — Suivre l'entraînement dans Jupyter

J'ai aussi exécuté le notebook `tp02-entrainement.ipynb`. Il se termine par « Le notebook et la commande donnent le même modèle ».

![Courbes validation](figures/04_courbes_validation_s04.png)

Entraînement sur s01 à s03, validation sur s04. La perte d'entraînement descend jusqu'à 10⁻⁴. La perte de validation est minimale vers l'époque 10, puis remonte doucement : c'est un début de surapprentissage. L'accuracy de validation reste à 0.980. Le réseau a 67 paramètres.

![Courbes entraînement final](figures/05_courbes_entrainement_final.png)

Entraînement final sur s01 à s04 : la perte baisse régulièrement et l'accuracy atteint 1.0.

## 2. Vérifier le prétraitement

![Standardisation](figures/03_pretraitement_standardisation.png)

Entrées dans l'ordre : log10(rms + 1e-6), crest_factor, dominant_hz, log10(band_power + 1e-12). Après la standardisation, les 4 entrées sont centrées autour de 0 avec une étendue proche. Dans `preprocessing.json`, `fitted_on_sessions` contient seulement s01 à s04 : la session de test n'a pas servi.

## 3. Comparer les modèles en validation croisée (macro-F1)

| Modèle | s01 | s02 | s03 | s04 | Moyenne |
|---|---|---|---|---|---|
| dummy | 0.167 | 0.167 | 0.167 | 0.167 | 0.167 |
| logistic | 0.98 | 1.0 | 0.92 | 0.98 | 0.970 |
| dense | 0.961 | 1.0 | 0.759 | 0.98 | 0.925 |

Le pli le plus faible est s03 (0.759 pour le réseau). Dans cette session, les tapotements ont un crest_factor bas (3.6 à 4.3), proche de stationary (≈ 3).

## 4. Interpréter le test

| Modèle | Accuracy | Macro-F1 |
|---|---|---|
| dummy | 0.333 | 0.167 |
| logistic | 0.980 | 0.980 |
| dense | 0.980 | 0.980 |

![Matrice de confusion](figures/06_matrice_confusion_s05.png)

Le réseau classe bien 50 fenêtres sur 51. La seule erreur : 1 fenêtre impact prédite stationary. C'est la confusion attendue d'après les graphiques.

## Questions

**1.** Deux fenêtres voisines partagent la moitié de leurs mesures. Si on mélange au hasard, le modèle a déjà vu une partie des mesures du test. Le score serait trop beau. C'est pour ça qu'on garde toute la session s05 pour le test.

**2.** Chez moi, les deux ont le même score sur s05 (0.980). On garde le réseau car le TP03 sert à le convertir en INT8 et à le faire tourner sur la carte. Pour choisir le modèle à mettre sur la carte, je comparerais les erreurs par geste, les scores sur plusieurs sessions, la mémoire utilisée et le temps de calcul.

**3.** Les 51 fenêtres viennent d'une seule session, la mienne. Elles se recouvrent, donc ce ne sont pas 51 essais indépendants. On ne peut pas dire que ça marchera aussi bien avec une autre personne, une autre table ou une Rev2. Il faudrait le tester.

**4.** Moyenne de crest_factor : 4.3907 (écart-type 3.1051). Première fenêtre de test : crest_factor = 3.74875.

- Avec la bonne moyenne : (3.74875 − 4.3907) / 3.1051 ≈ −0.21
- Avec une moyenne à 0 : 3.74875 / 3.1051 ≈ 1.21

L'entrée est décalée d'environ +1.4. Le réseau reçoit une mauvaise valeur et peut se tromper de geste. Il faut donc le même prétraitement sur l'ordinateur et sur la carte.

## Fichiers rendus

- `metrics.json` : scores de validation croisée et de test
- `test_predictions.csv` : prédictions du réseau sur s05
- `figures/` : les figures des caractéristiques, du prétraitement, des courbes et de la matrice
- `captures/` : les captures du terminal
