Nous avons utilisé plusieurs API web :

- Pour la carte, nous avons utilisé l'API Highcharts. Cet API ne nécessite pas de token et permet l'utilisation de cartes interactives (maps/highmaps_continents.js).

- Les données affichées sur la carte ont été récupérées grâce à l'API RedList (redlist/heatmap_data.js). Nous n'avons pas réussi à faire le lien dynamique entre ces deux APIs pour afficher directement les données sur la carte au chargement de la page, donc nous avons mis ces données en dur au début du script highmaps_continents.js

- La liste des espèces en danger fournie en cliquant sur un pays est obtenue grâce à l'API RedList. Cette requête est dans la partie "plotOptions" du script maps/highmaps_continents.js

- Les informations affichées en cliquant sur une espèce sont obtenues grâce à l'API RedList (redlist/getinfospecies.js). 

- L'image de l'espèce affichée au clic sur le nom de l'espèce est obtenue grâce à l'API DBpedia (image_dbpedia/get_image.js).

Comme nous avons utilisé des requêtes Fetch et HTTP, il faut ouvrir l'index avec Mozilla Firefox pour que toutes les requêtes puissent se faire de façon correcte.

L'API RedList nécessite un token que nous avons incorporé aux différents scripts.
