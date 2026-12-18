# Enveloppe de vol — dérive en plaine

Page qui trace, pour un site de décollage et un jour donnés, l'enveloppe des trajectoires possibles d'un vol de
distance en parapente en plaine, avec une trajectoire médiane.

Outil d'aide à la préparation : **ne remplace ni le briefing météo ni le briefing aéronautique**.

## Principe

Le parapente dérive toute la journée dans le sens du vent : vitesse sol = vent local + vitesse de vol dans le sens
du vent. Une trajectoire est calculée par scénario, c'est-à-dire par combinaison de :

- modèle de prévision : Météo-France (AROME/ARPEGE), ICON, GFS, ECMWF ;
- hauteur de vol : niveau de pression où le vent est pris (950 à 700 hPa, environ 500 à 3000 m) ;
- vitesse de vol ajoutée au vent : 0 à 20 km/h ;
- heure de décollage : lever du soleil + 2 h à + 7 h.

Le vol se termine à une heure réglable avant le coucher du soleil (2 h par défaut). Le calcul avance par pas de
5 min ; le vent est interpolé dans l'espace et dans le temps le long de la trajectoire, donc il suit l'évolution
horaire de la prévision à l'endroit où se trouve le pilote.

Résultat sur la carte :

- **enveloppe** : contour de toutes les trajectoires, vu du décollage ;
- **zone centrale** : même contour pour la moitié des scénarios la plus proche de la médiane ;
- **trajectoire médiane** : position médiane des scénarios à la même fraction de leur vol ;
- points de posé et trajectoires, colorés selon le modèle, la hauteur, la vitesse ou l'heure de décollage.

Limites : ni relief, ni plafond, ni espaces aériens, ni arrêt des thermiques.

## Fichiers

- `index.html` : toute l'application (HTML, CSS et JavaScript, carte Leaflet). Aucun serveur ni clé d'accès.
- `sites.json` : sites de décollage et de treuil de la FFVL (« Terrains de pratique de la FFVL », data.gouv.fr,
  Licence Ouverte v2). Fichier figé, à remplacer à la main quand la liste doit être rafraîchie. Champs : `n` nom,
  `v` commune, `cp`, `la`/`lo`, `z` altitude, `o` orientations, `t` (`T` = treuil seul), `s` statut (`A`
  autorisation requise, `I` interdit).

## Vent

Prévisions [Open-Meteo](https://open-meteo.com/) (CC BY 4.0), lues par le navigateur sur une grille fixe de 0,4° de
latitude et 0,6° de longitude (environ 45 km). Seuls les points de grille traversés par les trajectoires sont
demandés. ECMWF ne fournit pas les niveaux 900 et 800 hPa : ils sont interpolés entre les niveaux voisins.

## Lancer en local

```
python -m http.server 8000
```

puis ouvrir http://localhost:8000/ (l'ouverture du fichier par double-clic ne charge pas `sites.json`).

## Publier

GitHub Pages, branche `main`, dossier racine : la page est servie telle quelle.
