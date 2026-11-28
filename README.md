# Radio Map
Application web et modulaire permettant de rechercher, localiser et écouter des stations de radio du monde entier en direct, avec sauvegarde des favoris en JSON.

## Démo en ligne
[Ouvrir Radio Map](https://nadd999-radio-map.static.hf.space)

## API utilisée
Radio Browser API (gratuite, sans clé) — https://api.radio-browser.info

## Architecture (3 modules)
- `api.py` : requêtes HTTP (`requests.get`) et gestion des erreurs réseau
- `donnees.py` : lecture et sauvegarde JSON dans `favoris.json` (`try/except FileNotFoundError`)
- `produit.py` : serveur Flask reliant les modules à l’interface web
