# Enveloppe de vol — dérive en plaine

Page qui trace, pour un site de décollage et un jour donnés, l'enveloppe des trajectoires possibles d'un vol de
distance en parapente en plaine, avec une trajectoire médiane.

Outil d'aide à la préparation : **ne remplace ni le briefing météo ni le briefing aéronautique**.

## Principe

Le parapente dérive toute la journée dans le sens du vent : vitesse sol = vent local + vitesse de vol dans le sens
du vent. Une trajectoire est calculée par scénario, c'est-à-dire par combinaison de :

- modèle de prévision : Météo-France (AROME/ARPEGE), ICON, GFS, ECMWF ;
- hauteur de vol : liée à la couche limite prévue à l'endroit et à l'heure où se trouve le pilote (vent moyen du
  sol au sommet, vent à la moitié ou aux deux tiers de sa hauteur), ou niveau de pression fixe (950 à 700 hPa,
  environ 500 à 3000 m) ;
- vitesse de vol ajoutée au vent : 0 à 20 km/h ;
- heure de décollage : lever du soleil + 2 h à + 7 h, repoussée tant que la couche limite au-dessus du décollage
  n'atteint pas un seuil (600 m sol par défaut, 0 pour l'ignorer). Un décollage dont le seuil n'est jamais atteint
  est écarté.

Le vol se termine au coucher du soleil par défaut, ou 1 à 4 h avant. Le calcul avance par pas de
5 min ; le vent est interpolé dans l'espace et dans le temps le long de la trajectoire, donc il suit l'évolution
horaire de la prévision à l'endroit où se trouve le pilote.

Résultat sur la carte :

- **enveloppe** : contour de toutes les trajectoires, vu du décollage ;
- **zone centrale** : même contour pour la moitié des scénarios la plus proche de la médiane ;
- **trajectoire médiane** (une seule courbe en pointillé) : position médiane des scénarios à la même fraction de
  leur vol ; au-delà du posé médian, elle est prolongée par le cap médian des scénarios qui vont plus loin, à chaque
  distance, tant qu'il en reste au moins 10 %, puis tout droit dans la direction moyenne de la médiane (cap
  décollage → posé médian) jusqu'au bord de l'enveloppe ; le tracé entier est lissé d'un seul tenant ;
- points de posé et trajectoires, colorés selon le modèle, la hauteur, la vitesse ou l'heure de décollage.

Limites : ni relief, ni plafond, ni espaces aériens, ni arrêt des thermiques.

## Écran « Zone d'attaque »

Second écran de la page : quel bord de l'ombre d'un nuage attaquer pour y chercher le thermique.

- Calcul : différence = vent au nuage − vent au sol (en vecteurs). Vue depuis l'air au sol, l'ombre avance dans
  cette direction : c'est le bord à attaquer (secteur rouge) ; le bord opposé est à éviter (secteur noir). En
  dessous de 3 km/h de différence, aucun bord n'est privilégié.
- Données : vent au nuage = vent prévu au sommet de la couche limite ; vent au sol = vent prévu à 10 m ; au-dessus
  du décollage choisi, heure par heure du lever au coucher du soleil, pour chacun des quatre modèles.
- Dessin dans le repère du pilote, dos au vent du nuage (12 h = sens où va le nuage), avec le nord indiqué ; le
  résultat est donné en heure d'horloge et en cap géographique.

## Fichiers

- `index.html` : toute l'application (HTML, CSS et JavaScript, carte Leaflet). Aucun serveur ni clé d'accès.
- `sites.json` : sites de décollage et de treuil de la FFVL (« Terrains de pratique de la FFVL », data.gouv.fr,
  Licence Ouverte v2). Fichier figé, à remplacer à la main quand la liste doit être rafraîchie. Champs : `n` nom,
  `v` commune, `cp`, `la`/`lo`, `z` altitude, `o` orientations, `t` (`T` = treuil seul), `s` statut (`A`
  autorisation requise, `I` interdit).

## Vent

Prévisions [Open-Meteo](https://open-meteo.com/) (CC BY 4.0), lues par le navigateur sur une grille fixe de 0,4° de
latitude et 0,6° de longitude (environ 45 km). Seuls les points de grille traversés par les trajectoires sont
demandés. Un niveau absent d'un modèle (ECMWF : 975, 950, 900 et 800 hPa) est interpolé entre les niveaux voisins.

## Couche limite

Variable `boundary_layer_height` d'Open-Meteo (hauteur au-dessus du sol), prévue seulement par GFS et par ECMWF IFS
haute résolution. GFS et ECMWF prennent chacun la leur ; Météo-France et ICON prennent la moyenne des deux.
L'altitude visée (relief du point de grille + fraction de la couche limite) est convertie en niveau de pression
par l'atmosphère standard, puis le vent est interpolé entre les deux niveaux qui l'encadrent. Le « vent moyen »
est la moyenne de cinq hauteurs réparties du sol au sommet.

C'est la couche limite des modèles : elle approche le sommet des thermiques sans être le plafond utilisable.

## Lancer en local

```
python -m http.server 8000
```

puis ouvrir http://localhost:8000/ (l'ouverture du fichier par double-clic ne charge pas `sites.json`).

## Publier

GitHub Pages, branche `main`, dossier racine : la page est servie telle quelle.
