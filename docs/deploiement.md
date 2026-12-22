# Déploiement

## itch.io

Le jeu est fait de fichiers statiques, sans serveur : itch.io les héberge. `python tools/build_itch.py` construit
`dist/arcadepipe-itch.zip` : les fichiers du jeu, avec le numéro de version (`3.<nombre de commits>`).

1. Sur itch.io, dans le projet de type *HTML* (`https://pazpop.itch.io/arcadepipe`), déposer l'archive et cocher
   *This file will be played in the browser*.
2. Dimensions de l'affichage : 960 × 540 (le jeu est en 16:9), avec le bouton plein écran.

Jusqu'au commit `4e1743b`, le jeu avait un serveur (FastAPI, SQLite, Docker) et un classement commun : c'est la
version à reprendre pour voir comment c'était fait.

Le kit presse (`frontend/press/`) et les textes des pages itch.io et YouTube
([`descriptions-itch-youtube.html`](descriptions-itch-youtube.html)) restent dans le dépôt : ils ne sont pas dans
l'archive.

## Dépendances

Pas de CI : les tests se lancent à la main (voir `.claude/CLAUDE.md`, « Tests à lancer »), ainsi que `npm audit`
dans `frontend/` et `e2e/` de temps en temps.

- `overrides` de `frontend/package.json` force `minimatch` en version 11 (GHSA-g3hv-75wg-m249), qu'ESLint ne demande pas
  encore : à retirer dès qu'il la demande.
