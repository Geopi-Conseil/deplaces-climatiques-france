# Déplacés climatiques en France (2020-2026)

Carte interactive recensant les épisodes climatiques (feux de forêt, inondations, tempêtes) ayant entraîné l'évacuation de plus de 10 personnes en France, de 2020 à 2026.

**33 événements documentés, ~332 000 personnes évacuées ou déplacées**, dont le méga-feu de Gironde de juillet 2026 (220 000 évacués, le plus important recensé à ce jour).

## Voir la carte

Ouvrir `index.html` dans un navigateur, ou activer GitHub Pages sur ce dépôt (Settings > Pages > Deploy from branch `main` / dossier racine) pour la publier en ligne.

## Contenu

- `index.html` : carte Leaflet autonome (aucune dépendance externe hors CDN Leaflet/Chart.js), avec filtre par année, tableau de bord et fond de carte CartoDB Voyager.
- `data/events.json` : les 33 événements (date, commune, département, type d'aléa, nombre d'évacués, description, source).
- `data/departements.geojson` : limites des départements français (simplifiées, topologie préservée).

## Méthodologie

Chaque événement a été recherché et vérifié individuellement (date de publication des sources, cohérence géographique/temporelle) pour éviter les erreurs d'attribution d'année fréquentes sur les événements récurrents (feux de forêt notamment). Les sources privilégient les communiqués officiels (préfectures, .gouv.fr) et Wikipédia ; certains événements restent sourcés par des médias faute de communiqué officiel disponible.

Les points sont centrés sur le centroïde officiel (geo.api.gouv.fr) de la commune citée en premier dans le nom de l'événement. Lorsqu'un même épisode a touché deux communes avec des bilans d'évacués distincts et documentés séparément (ex. La Teste-de-Buch / Landiras en 2022, Gironde / Landes en 2026), les deux foyers sont représentés par des points distincts plutôt que fusionnés en un seul total.

Ce recensement n'a pas de valeur exhaustive : il documente les cas identifiables via recherche web, et reste probablement incomplet.

## Licence des données

Limites administratives : [France GeoJSON](https://github.com/gregoiredavid/france-geojson) (Etalab / Licence Ouverte).
