# Météo TV — fichiers de mise à jour

Le téléviseur lit `update.json` toutes les 6 h (et au démarrage) :
- `webVersion` plus grand → le nouvel `index.html` est installé automatiquement (sans confirmation).
- `versionCode` plus grand → « Nouvelle version disponible » ; Réglages ⚙ › Mises à jour › Installer.

Pour publier : remplacer les fichiers ici, puis augmenter les numéros dans `update.json`.
