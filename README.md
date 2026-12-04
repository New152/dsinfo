# Radio Map
Application web et modulaire permettant de rechercher, localiser et écouter des stations de radio du monde entier en direct, avec sauvegarde des favoris en JSON.

## Déploiement en ligne — Hugging Face Spaces
Le site est déployé et hébergé publiquement sur Hugging Face Spaces :
https://nadd999-radio-map.static.hf.space

## API utilisée
Radio Browser API (gratuite, sans clé) — https://api.radio-browser.info

## Architecture (3 modules)
- `api.py` : requêtes HTTP (`requests.get`) et gestion des erreurs réseau
- `donnees.py` : lecture et sauvegarde JSON dans `favoris.json` (`try/except FileNotFoundError`)
- `produit.py` : serveur Flask reliant les modules à l’interface web
