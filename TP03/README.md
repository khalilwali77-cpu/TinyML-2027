# TP03 — Quantification et déploiement TinyML

J'ai repris mon réseau du TP02 (4 → 8 → 3, 67 paramètres). Je l'ai converti en INT8, je l'ai comparé au FP32, puis je l'ai fait tourner sur ma Nano 33 BLE Sense (originale, COM8). J'ai tout fait dans le notebook du prof.

## Fichiers rendus

| Fichier | Contenu |
|---|---|
| `tp03-quantification-deploiement.ipynb` | le notebook exécuté |
| `comparison.json` | FP32 contre INT8 sur s05 |
| `quant_study_summary.csv` et `quant_study.png` | étude des 7 réseaux |
| `release_manifest.json` | le manifeste de version |
| `logs/` | journal du rejeu et journaux du direct |
| `captures/` | mes captures d'écran |

## 0. Réglages

![](captures/01_reglages.png)
Je lance le notebook avec mes données `data/` du TP01.

![](captures/02_chargement_modele.png)
Mon modèle du TP02 est chargé : 67 paramètres.

## A. Quantification

![](captures/03_A1_taille_poids.png)
**A1.** Les poids et les biais vont dans la Flash. Les activations vont dans la SRAM.

![](captures/04_A2_codage_tableau.png)
![](captures/05_A2_codage_graphique.png)
**A2.** 0,0093 donne le code −57 et revient à 0. C'est un arrondi, pas une saturation.

![](captures/06_A3_calibration.png)
![](captures/07_A3_min_max.png)
**A3.** Mon échelle est 0,0192912 et mon zéro est −59. Pour [−0,5 ; 2,05] : s = 2,55/255 = 0,01 et z = −78.

![](captures/08_A4_conversion_int8.png)
![](captures/09_A4_ecart_echelle.png)
**A4.** Le fichier utilise FULLY_CONNECTED, SOFTMAX, int8 et int32. La carte doit connaître ces opérateurs, sinon le modèle ne tourne pas.

![](captures/10_A5_couches.png)
**A5.** 67 paramètres (40 + 27) et 56 multiplications par fenêtre (32 + 24).

## B. Calcul à la main

![](captures/11_B1_neurone_fp32.png)
**B1.** Avec un biais de −0,75 : 0,625 − 0,75 = −0,125, donc ReLU donne 0.

![](captures/12_B2_neurone_int8.png)
![](captures/13_B2_code_sortie.png)
**B2.** Biais −12, accumulateur −2, puis −1 + 5 = 4. ReLU donne le code 5, qui vaut 0.

![](captures/14_B3_fenetres_test.png)
![](captures/15_B3_reseau_a_la_main.png)
**B3.** On compare d'abord la couche cachée, car c'est le premier calcul. Mon calcul à la main donne 0 LSB d'écart avec LiteRT.

## C. FP32 contre INT8

![](captures/16_C1_comparaison.png)
![](captures/17_C1_graphiques.png)
**C1.** Accuracy 0,980 pour les deux, 100 % d'accord. Les deux se trompent sur la même fenêtre (`s05_impact_t02@1536`).

![](captures/18_C2_tailles.png)
**C2.** FP32 2064 octets, INT8 2192 octets. Le fichier FP32 dépasse ses paramètres de 1796 octets à cause de la structure du fichier.

![](captures/19_C3_bornes.png)
**C3.** 0 entrée saturée. Un code 127 ou −128 peut venir d'un arrondi, il faut regarder avant la limite.

![](captures/20_C4_tableau_reseaux.png)
![](captures/21_C4_graphiques.png)
![](captures/22_C4_reseau_4_64_3.png)
**C4.** Sur 7 réseaux : accord minimal 0,995 et perte maximale 0,005. On n'utilise pas s05 ici, car c'est le test final.

## D. Témoins et en-têtes

![](captures/23_D1_temoins.png)
![](captures/24_D1_signal_temoin.png)
![](captures/25_D1_tableau_temoins.png)
**D1.** Oui, le rejeu peut réussir sur une fenêtre mal classée, car il compare la carte à LiteRT, pas au vrai geste.

![](captures/26_D2_generation_entetes.png)
![](captures/27_D2_extraits_entetes.png)
**D2.** Le SHA-256 prouve seulement que le modèle est le bon. Le rejeu vérifie aussi le calcul C++ sur la carte.

![](captures/28_D3_cpp_python.png)
![](captures/29_D3_pytest.png)
**D3.** Le test C++ passe (1 passed, erreur 3,1e-06). Pour une fenêtre constante, la RMS vaut 0, donc on ne peut pas diviser.

## E. Sur la carte

![](captures/30_E3_carte_true.png)
![](captures/31_E3_port_com8.png)
La carte est trouvée sur COM8.

**E1.** Dans `snapshot_window`, la fenêtre est refusée si les temps ne croissent pas.
**E2.** Avec 512 octets au lieu de 788, `AllocateTensors` échoue.
**E3.** Ma carte est une V1 : il faut la bibliothèque LSM9DS1 (`REV = original`).

![](captures/32_E3_compilation.png)
La compilation a pris environ 20 min. Flash 183 824 octets, SRAM 61 792 octets.

![](captures/33_E4_rejeu.png)
**E4.** Rejeu accepté 8/8, même SHA-256. Si le SHA était différent, il faudrait recompiler et téléverser.

## F. Inférence en direct

![](captures/34_F1_fenetre.png)
**F1.** Fenêtre de 2,20 s, pas de 1,10 s, 50 % de recouvrement. Avec un pas de 64 : 75 % et une décision toutes les 0,55 s.

![](captures/35_F2_stationary.png)
Stationary : 17/17.

![](captures/36_F2_periodic_resume.png)
![](captures/37_F2_periodic_tableau.png)
Periodic : 17/17.

![](captures/38_F2_impact_resume.png)
![](captures/39_F2_impact_tableau.png)
Impact : 17/17.

**F2.** Un geste inconnu est quand même classé dans une des 3 classes, car le softmax fait toujours 1.

![](captures/40_F3_bilan.png)
**F3.** 130 µs / 1,1 s ≈ 0,012 % du temps.

## G. Livraison

![](captures/41_G_inventaire.png)
![](captures/42_G_manifeste.png)
**G.** Il faut livrer le modèle INT8, le manifeste, `comparison.json`, les témoins, les 3 en-têtes, le journal de rejeu, les journaux du direct et la sortie de compilation.

## Conclusion

L'INT8 ne change pas mes résultats (0,980). Sur un réseau aussi petit, le fichier ne devient pas plus petit. La carte calcule comme l'ordinateur (8/8) et reconnaît mes 3 gestes en direct (3 × 17/17).
