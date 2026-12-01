# Compte rendu TP01

## Question 1 : 
Le programme utilise seulement l'axe x. L'axe x va dans le sens du câble. Quand je glisse dans ce sens, c'est la courbe x qui bouge beaucoup, et y reste presque plate (voir figure). Si je glissais sur le côté, c'est y qui bougerait, et le programme ne verrait presque rien.

![signaux](signaux_s01.png)


## Question 2 :
D'après les médianes de mon quality_report.md (tableau ci-dessous) :
- Glissement : le rms est fort (0,43), et le rythme est d'environ 1,35 Hz. Sur la figure(Q1), on voit une vague régulière.
- Tapotement contre immobile : le crest factor vaut 7,5 contre 3, donc il y a des pics. Le rms est aussi plus grand (0,0074 contre 0,0006).

Extrait de quality_report.md :

| Geste | rms (g) | crest factor | dominant (Hz) |
|---|---|---|---|
| periodic | 0.4293 | 1.913 | 1.348 |
| impact | 0.007423 | 7.481 | 8.985 |
| stationary | 0.0005691 | 3.017 | 7.189 |

## Question 3 : 
Sur une courbe, les points sont reliés par des traits. Si une mesure manque, ou si le temps saute ou recule, on ne le voit pas. Le contrôle qualité vérifie chaque ligne : le numéro, le temps et les valeurs.

Extrait de quality_report.md :
255 fenêtres valides sur 255. La vitesse mesurée est d'environ 115 Hz, au lieu des 119 Hz annoncés.
