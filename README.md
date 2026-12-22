# MTH1W — Mathématiques, 9e année (cours décloisonné)

Cours complet en français : notes de cours, devoirs et révisions, en version élève et version enseignante.
Séquence inspirée de Kyle Jensen (jensenmath.ca), traduite et adaptée par Mme Bernatchez (mmebernatchez.ca).

- `uniteN/N.k_notes.tex`, `N.k_devoir.tex`, `N.R_revision.tex` : une seule source LaTeX par document.
  `\ifenseignant` (ou `\rep`, `\blanc`, `\rouge`) affiche les réponses en rouge dans la version enseignante.
- Les graphiques sont faits en pgfplots, directement dans les fichiers `.tex`.
- `./build.sh unite1` compile une unité ; `./build.sh` compile tout. Les PDF vont dans `pdf/` et les zips dans `dist/`.
- Une GitHub Action recompile les PDF à chaque modification.

Libre d'utilisation et de modification pour l'enseignement. Merci de garder la mention de la source.
