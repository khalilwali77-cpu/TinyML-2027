# Rapport qualité TP01

Généré par `python -m tinyml2027.build_features`. Fenêtres de 256 échantillons, pas de 128, axe ax_g.

## Enregistrements

| recording_id | session_id | condition | source | echantillons | fs_mesuree_hz | lacunes | fenetres | fenetres_valides | retenu |
|---|---|---|---|---|---|---|---|---|---|
| s01_stationary_t01 | s01 | stationary | hardware | 2306 | 115 | 0 | 17 | 17 | oui |
| s01_periodic_t01 | s01 | periodic | hardware | 2306 | 115 | 0 | 17 | 17 | oui |
| s01_impact_t01 | s01 | impact | hardware | 2306 | 115 | 0 | 17 | 17 | oui |
| s02_stationary_t01 | nan | nan | nan | nan | nan | nan | nan | nan | non (refusé à l'acquisition) |
| s02_stationary_t02 | s02 | stationary | hardware | 2306 | 115 | 0 | 17 | 17 | oui |
| s02_periodic_t01 | s02 | periodic | hardware | 2306 | 114.9 | 0 | 17 | 17 | oui |
| s02_impact_t01 | s02 | impact | hardware | 2306 | 114.9 | 0 | 17 | 17 | oui |
| s03_stationary_t01 | s03 | stationary | hardware | 2306 | 115 | 0 | 17 | 17 | oui |
| s03_periodic_t01 | s03 | periodic | hardware | 2307 | 115 | 0 | 17 | 17 | oui |
| s03_impact_t01 | s03 | impact | hardware | 2306 | 115 | 0 | 17 | 17 | oui |
| s04_stationary_t01 | s04 | stationary | hardware | 2305 | 115 | 0 | 17 | 17 | oui |
| s04_periodic_t01 | s04 | periodic | hardware | 2305 | 115 | 0 | 17 | 17 | oui |
| s04_impact_t01 | s04 | impact | hardware | 2305 | 115 | 0 | 17 | 17 | oui |
| s05_stationary_t01 | s05 | stationary | hardware | 2306 | 114.9 | 0 | 17 | 17 | oui |
| s05_periodic_t01 | nan | nan | nan | nan | nan | nan | nan | nan | non (refusé à l'acquisition) |
| s05_periodic_t02 | nan | nan | nan | nan | nan | nan | nan | nan | non (refusé à l'acquisition) |
| s05_periodic_t03 | s05 | periodic | hardware | 2305 | 114.9 | 0 | 17 | 17 | oui |
| s05_impact_t01 | nan | nan | nan | nan | nan | nan | nan | nan | non (refusé à l'acquisition) |
| s05_impact_t02 | s05 | impact | hardware | 2307 | 115 | 0 | 17 | 17 | oui |

## Fenêtres valides par session et condition

| session_id | impact | periodic | stationary |
|---|---|---|---|
| s01 | 17 | 17 | 17 |
| s02 | 17 | 17 | 17 |
| s03 | 17 | 17 | 17 |
| s04 | 17 | 17 | 17 |
| s05 | 17 | 17 | 17 |

## Médianes des caractéristiques par condition (fenêtres valides)

| condition | rms_g | crest_factor | dominant_hz | band_power_g2 |
|---|---|---|---|---|
| impact | 0.007423 | 7.481 | 8.985 | 5.561e-06 |
| periodic | 0.4293 | 1.913 | 1.348 | 0.1803 |
| stationary | 0.0005691 | 3.017 | 7.189 | 6.164e-08 |

Fenêtres invalides écartées : 0. Fenêtres à pic spectral ambigu : 0. Fenêtres à RMS nulle : 0.

