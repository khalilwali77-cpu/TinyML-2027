# TP03 — Quantification INT8 et déploiement sur la Nano 33 BLE Sense

**Objectif :** prendre mon réseau du TP02, le convertir en INT8, vérifier qu'il prend les mêmes décisions que le FP32, puis le faire tourner sur la carte, d'abord en rejeu puis en direct sur mes 3 gestes.

- Réseau : 4 entrées → 8 neurones ReLU → 3 sorties softmax (67 paramètres).
- Données : mes captures du TP01 (`data/`). Calibration et entraînement sur s01 à s04, test sur **s05** (51 fenêtres).
- Tout le TP est fait dans le notebook du prof `tp03-quantification-deploiement.ipynb`, avec la carte branchée.

## Carte et versions

| Élément | Valeur |
|---|---|
| Carte | Nano 33 BLE Sense **originale** (IMU LSM9DS1), `REV = original`, port COM8 |
| Firmware | `infer_nano 0.1.0` |
| Version du modèle | `motion-local` |
| Empreinte SHA-256 du modèle INT8 | `2d25359ab1155e1eb2d44bb76953ac33b6c2223bf3c2335ed1cf62ed439a5e0e` |
| Ressources | Flash 183 824 octets (18 %), SRAM 61 792 octets (23 %), arena 788 / 4096 octets |

## Fichiers rendus

| Fichier | Contenu |
|---|---|
| `tp03-quantification-deploiement.ipynb` | le notebook exécuté (parties 0 à G) |
| `comparison.json` | FP32 contre INT8 sur s05 |
| `quant_study_summary.csv`, `quant_study.png` | étude des 7 réseaux |
| `release_manifest.json` | manifeste de version (empreinte, paramètres INT8, tolérances) |
| `logs/replay-….txt` | journal du rejeu sur la carte |
| `logs/live-….txt` | journaux du direct (stationary, periodic, impact) |
| `captures/` | mes captures d'écran |

## Résumé des résultats

| Mesure | Résultat |
|---|---|
| Accuracy FP32 / INT8 sur s05 | 0,980 / 0,980 |
| Même décision FP32 et INT8 | 100 % (51/51) |
| Calcul à la main contre LiteRT | 0 LSB d'écart |
| Étude des 7 réseaux | accord minimal 0,995, perte maximale 0,005 |
| Test C++ sur PC | 1 passed |
| Rejeu sur la carte | 8/8 |
| Direct sur la carte | 17/17 pour chacun des 3 gestes |

---

## Partie 0 — Préparation

### Étape 1 — Réglages du notebook

![Réglages](captures/01_reglages.png)

Le notebook trouve bien la racine du dépôt et mon dossier `data/`. Je l'ai lancé avec `TINYML_VERBOSE=1`, comme au TP02.

### Étape 2 — Charger mon modèle du TP02

![Chargement du modèle](captures/02_chargement_modele.png)

C'est bien mon modèle : 67 paramètres (40 dans la couche cachée, 27 dans la couche de sortie).

---

## Partie A — Comprendre la quantification

### A1 — Où vont le modèle et les calculs

![Taille des poids](captures/03_A1_taille_poids.png)

En FP32, les poids prennent 4 fois plus de place qu'en INT8 (224 octets contre 56).

> **Réponse A1.** Les poids et les biais sont rangés dans la **Flash**, avec le programme. Les activations (résultats intermédiaires) sont dans la **SRAM**, car elles changent à chaque fenêtre.

### A2 — Coder un nombre en INT8

![Tableau de codage](captures/04_A2_codage_tableau.png)

![Graphique de codage](captures/05_A2_codage_graphique.png)

Un nombre réel devient un entier entre −128 et 127. On le retrouve à un petit arrondi près.

> **Réponse A2.** 0,0093 donne le code −57 et revient à 0. Ce n'est pas une saturation : la valeur est plus petite qu'un demi-cran, donc elle est arrondie.

### A3 — Calibration de l'entrée

![Calibration](captures/06_A3_calibration.png)

![Min et max](captures/07_A3_min_max.png)

La calibration utilise les 204 fenêtres de s01 à s04. Le minimum est −1,3319 et le maximum 3,5874. J'obtiens une échelle **s = 0,0192912** et un zéro **z = −59**.

> **Réponse A3.** Pour l'intervalle [−0,5 ; 2,05] : s = 2,55 / 255 = **0,01** et z = round(−128 + 0,5/0,01) = **−78**.

### A4 — Conversion du modèle en INT8

![Conversion INT8](captures/08_A4_conversion_int8.png)

![Écart d'échelle](captures/09_A4_ecart_echelle.png)

La conversion marche. L'échelle trouvée par LiteRT est presque la même que celle que j'ai calculée.

> **Réponse A4.** Le fichier utilise les opérateurs FULLY_CONNECTED et SOFTMAX, avec des types int8 et int32. La bibliothèque de la carte doit connaître ces opérateurs, sinon elle ne peut pas exécuter le modèle.

### A5 — Les couches du modèle

![Couches](captures/10_A5_couches.png)

> **Réponse A5.** 67 paramètres (40 + 27) et 56 multiplications-accumulations par fenêtre (32 + 24).

---

## Partie B — Faire le calcul INT8 à la main

### B1 — Un neurone en FP32

![Neurone FP32](captures/11_B1_neurone_fp32.png)

> **Réponse B1.** Avec un biais de −0,75 : 0,625 − 0,75 = −0,125. C'est négatif, donc la ReLU donne **0**.

### B2 — Le même neurone en INT8

![Neurone INT8](captures/12_B2_neurone_int8.png)

![Code de sortie](captures/13_B2_code_sortie.png)

> **Réponse B2.** Le biais devient le code −12 et l'accumulateur vaut −2. Après la remise à l'échelle : −1 + 5 = 4. La ReLU ne peut pas descendre sous le zéro de sortie, donc on obtient le code **5**, qui vaut 0.

### B3 — Tout le réseau à la main

![Fenêtres de test](captures/14_B3_fenetres_test.png)

![Réseau à la main](captures/15_B3_reseau_a_la_main.png)

Mon calcul à la main donne exactement les mêmes codes que LiteRT : **0 LSB** d'écart.

> **Réponse B3.** Si un écart apparaît, on regarde d'abord les accumulateurs de la couche cachée, car c'est le premier calcul après l'entrée.

---

## Partie C — Comparer FP32 et INT8

### C1 — Les décisions sur s05

![Comparaison](captures/16_C1_comparaison.png)

![Graphiques](captures/17_C1_graphiques.png)

Les deux modèles ont la même accuracy (**0,980**) et prennent la même décision sur les 51 fenêtres. Le plus grand écart de score est 0,0119, soit 3 crans de 1/256.

> **Réponse C1.** Chez moi, les deux modèles se trompent ensemble sur une seule fenêtre : `s05_impact_t02@1536`.

### C2 — La taille des fichiers

![Tailles](captures/18_C2_tailles.png)

FP32 : **2064 octets**. INT8 : **2192 octets**. Le fichier INT8 est un peu plus gros, car le réseau est très petit et le fichier stocke en plus les échelles et les zéros.

> **Réponse C2.** Le fichier FP32 dépasse la taille de ses paramètres de 2064 − 268 = 1796 octets. Ce surplus vient de la structure du fichier.

### C3 — Les bornes

![Bornes](captures/19_C3_bornes.png)

Aucune entrée n'est saturée chez moi.

> **Réponse C3.** Un code 127 ou −128 peut venir d'un simple arrondi. Pour savoir s'il y a un vrai écrêtage, il faut regarder la valeur avant la limite.

### C4 — Étude sur 7 réseaux

![Tableau des réseaux](captures/20_C4_tableau_reseaux.png)

![Résumé](captures/21_C4_graphiques.png)

![Réseau 4-64-3](captures/22_C4_reseau_4_64_3.png)

![Étude des 7 réseaux](quant_study.png)

28 couples FP32/INT8 (7 réseaux × 4 plis). L'accord minimal est **0,995** et la perte maximale **0,005**. Le fichier INT8 devient plus petit à partir de 16 neurones cachés (4-64-3 : −27 %).

> **Réponse C4.** On n'utilise pas s05 dans cette étude, car c'est le test final. Sinon, le résultat final serait trop optimiste.

---

## Partie D — Préparer le déploiement

### D1 — Les fenêtres témoins

![Témoins](captures/23_D1_temoins.png)

![Signal d'un témoin](captures/24_D1_signal_temoin.png)

![Tableau des témoins](captures/25_D1_tableau_temoins.png)

8 fenêtres témoins sont choisies pour vérifier la carte plus tard.

> **Réponse D1.** Oui, le rejeu peut réussir sur une fenêtre mal classée, car il compare la carte à LiteRT et pas au vrai geste.

### D2 — Les en-têtes du firmware

![Génération des en-têtes](captures/26_D2_generation_entetes.png)

![Extraits des en-têtes](captures/27_D2_extraits_entetes.png)

Le modèle est transformé en fichiers `.h` pour le firmware, avec son empreinte SHA-256.

> **Réponse D2.** Le SHA prouve seulement que c'est le bon fichier de modèle. Le rejeu vérifie en plus les caractéristiques en C++, la normalisation et le calcul sur la carte.

### D3 — Test du C++ sur le PC

![C++ contre Python](captures/28_D3_cpp_python.png)

![Pytest](captures/29_D3_pytest.png)

Le C++ donne les mêmes caractéristiques que Python (erreur max 3,1e-06), et le test passe : **1 passed**.

> **Réponse D3.** Pour une fenêtre constante, la RMS vaut 0, donc on ne peut pas diviser par elle. On vérifie seulement que les deux côtés donnent 0.

---

## Partie E — Sur la carte

### Brancher la carte

![Carte activée](captures/30_E3_carte_true.png)

![Port COM8](captures/31_E3_port_com8.png)

La carte est trouvée sur **COM8**.

### Compiler et téléverser

![Compilation](captures/32_E3_compilation.png)

La première compilation a pris environ 20 minutes, car la bibliothèque TFLM est compilée entièrement. Flash : 183 824 octets. SRAM : 61 792 octets.

> **Réponse E1.** Dans `snapshot_window`, la fenêtre est refusée si les temps ne croissent pas ou si un intervalle est trop grand.
>
> **Réponse E2.** Avec 512 octets au lieu des 788 nécessaires, `AllocateTensors` échoue et le modèle ne démarre pas.
>
> **Réponse E3.** Ma carte est une V1 avec le LSM9DS1 : il faut la bibliothèque Arduino_LSM9DS1 (`REV = original`).

### Le rejeu

![Rejeu](captures/33_E4_rejeu.png)

**Rejeu accepté 8/8.** La carte donne les mêmes codes que LiteRT (0 LSB) et le SHA-256 est le même.

> **Réponse E4.** Si le SHA était différent, la carte aurait un autre modèle. Il faudrait recompiler et téléverser à nouveau.

---

## Partie F — Inférence en direct

### F1 — La fenêtre glissante

![Fenêtre](captures/34_F1_fenetre.png)

Fenêtre de 2,20 s, pas de 1,10 s, soit 50 % de recouvrement.

> **Réponse F1.** Avec un pas de 64 échantillons : 75 % de recouvrement et une décision toutes les 0,55 s.

### F2 — Mes 3 gestes en direct (20 s chacun)

**Stationary**

![Stationary](captures/35_F2_stationary.png)

**Periodic**

![Periodic résumé](captures/36_F2_periodic_resume.png)

![Periodic tableau](captures/37_F2_periodic_tableau.png)

**Impact**

![Impact résumé](captures/38_F2_impact_resume.png)

![Impact tableau](captures/39_F2_impact_tableau.png)

| Geste | Fenêtres | Correctes | Score moyen | feat_us | invoke_us |
|---|---|---|---|---|---|
| stationary | 17 | 17 | 1,00 | 613–662 | 90–118 |
| periodic | 17 | 17 | 1,00 | 615–661 | 90–118 |
| impact | 17 | 17 | 1,00 | 633–662 | 90–116 |

Les 3 gestes sont reconnus à chaque fenêtre.

> **Réponse F2.** Un geste inconnu sera quand même classé dans une des 3 classes, car le softmax fait toujours une somme de 1. Un score élevé ne prouve donc pas que le geste est connu.

### F3 — Bilan

![Bilan](captures/40_F3_bilan.png)

> **Réponse F3.** Le calcul prend environ 130 µs toutes les 1,1 s, soit ≈ **0,012 %** du temps.

---

## Partie G — Livraison

![Inventaire](captures/41_G_inventaire.png)

![Manifeste](captures/42_G_manifeste.png)

> **Réponse G.** Il faut livrer le modèle INT8, le manifeste, `comparison.json`, les témoins, les 3 en-têtes, le journal de rejeu, les journaux du direct et la sortie de compilation.

---

## Conclusion

La conversion INT8 ne change pas les décisions de mon modèle (0,980 dans les deux cas). Sur un réseau aussi petit, elle ne rend pas le fichier plus petit. Elle devient utile pour des réseaux plus grands. La carte calcule exactement comme l'ordinateur (rejeu 8/8) et reconnaît mes 3 gestes en direct (3 × 17/17), avec un calcul très court.
