# Le qubit, à la main

Page interactive en français pour comprendre l'informatique quantique en manipulant, sans prérequis.

## Contenu

- **Sphère de Bloch interactive** : portes H, X, Y, Z, S, T animées comme des rotations, curseurs θ et φ, mesure avec effondrement et statistiques sur 100 copies.
- **Circuit à deux qubits animé** : placement libre des portes (dont CNOT), lecture colonne par colonne, amplitudes complexes avec cadran de phase, 1000 mesures simulées.
- **Une sphère par qubit** : montre l'intrication (flèche nulle sur une paire de Bell) et l'effet du bruit.
- **Bruit du matériel** : curseur d'erreur par porte, avec des valeurs proches des processeurs IBM Heron.
- **Algorithme de Grover** sur 4 cases : amplitudes signées étape par étape, oracle et diffusion, tableau de passage à l'échelle.
- **Export Qiskit** : chaque circuit et Grover génèrent le code Python correspondant.
- **Exemples guidés** : superposition, interférence (H·H), phase cachée (H·Z·H), paire de Bell, état anti-corrélé.

## Lancer

Ouvrir `index.html` dans un navigateur. Aucune dépendance : un seul fichier HTML, CSS et JavaScript.

Pour la publier avec GitHub Pages : *Settings → Pages → Deploy from a branch → `main` / root*.

## Technique

Simulation exacte du vecteur d'état (nombres complexes) en JavaScript pur, rendu de la sphère sur `<canvas>` avec projection orthographique.

## Aller plus loin

- [IBM Quantum Composer](https://quantum.ibm.com/composer)
- [Qiskit](https://www.ibm.com/quantum/qiskit)
