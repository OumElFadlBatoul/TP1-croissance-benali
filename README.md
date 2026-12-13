# TP1-croissance-benali
Analyse de la croissance bactérienne en fonction de la température
TP 1 — Croissance bactérienne et température


Auteur : [Benali Oum elfadl] — Master [Biochimieappliquées], [Université d'oran Mohammed Boudiaf]
Objectif
Étudier l'effet de la température (30 °C / 37 °C) sur la croissance de trois souches bactériennes : E. coli, S. aureus et P. aeruginosa.
Données
Le fichier data/raw/croissance.csv contient les variables suivantes :
souche : souche bactérienne étudiée.
temperature (°C) : température d'incubation.
replicat : numéro de répétition expérimentale.
temps_h (h) : temps de mesure en heures.
DO600 : densité optique mesurée à 600 nm.
Reproduire l'analyse
conda env create -f environment.yml
conda activate tp1
jupyter lab
Ouvrir ensuite le notebook notebooks/analyse_croissance.ipynb.
Licence
Code : MIT — Données : CC-BY 4.0
