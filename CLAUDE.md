# Atelier 3D

> Contexte à lire si besoin (pas plus) : `../_claude/prof-techno.md`, `../_claude/regles-code.md`, `../_claude/verification.md` (avant de finir). Le README est un long historique : n'en lire que la section utile.

Modélisation 3D pour collégiens, plus simple que Tinkercad, avec l'assistant Pixel. Export STL / OBJ.

- Dépôt : Anlito/atelier-3d ; en ligne : https://anlito.github.io/atelier-3d/
- Fichiers : `js/main.js` (vue 3D, export), `js/shapes.js` (formes, booléens three-bvh-csg), `js/silhouette.js`, `js/help.js` (aides, perçages, composants, projets guidés), `js/icons.js`.
- Projets guidés liés aux autres projets (théâtre d'ombre, Simon, robot, escape game) : garder la cohérence des noms.
- Images demandées à ChatGPT : `demande-visuels-chatgpt.md`.

## Tester
`node serve.mjs` puis http://localhost:8765 (aperçu déclaré dans `.claude/launch.json`).

## État (Thomas, 10/12/2026)
- **Encore en test** : Thomas veut l'améliorer avant de le généraliser en classe (Tinkercad reste l'alternative). Lui demander les points à corriger avant de coder.
