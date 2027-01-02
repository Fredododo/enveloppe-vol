# Enveloppe de vol — dérive en plaine

Page qui trace, pour un site de décollage et un jour donnés, l'enveloppe des trajectoires possibles d'un vol de
distance en parapente en plaine, avec une trajectoire médiane.

Outil d'aide à la préparation : **ne remplace ni le briefing météo ni le briefing aéronautique**.

## Principe

Le parapente dérive toute la journée dans le sens du vent : vitesse sol = vent local + vitesse de vol dans le sens
du vent. Une trajectoire est calculée par scénario, c'est-à-dire par combinaison de :

- modèle de prévision : Météo-France (AROME/ARPEGE), ICON, GFS, ECMWF ;
- hauteur de vol : liée au plafond (80 % de la couche limite) prévu à l'endroit et à l'heure où se trouve le pilote (vent à la
  moitié du plafond, aux deux tiers ou au plafond, ou vent moyen du sol au plafond), ou niveau de pression fixe (950 à 700 hPa,
  environ 500 à 3000 m) ;
- vitesse de vol ajoutée au vent : 0 à 20 km/h ;
- heure de décollage : lever du soleil + 2 h à + 7 h, repoussée tant que le plafond au-dessus du décollage
  (80 % de la couche limite, comme dans l'écran Potentiel) n'atteint pas le plafond mini saisi (600 m sol par défaut,
  0 pour l'ignorer). Un décollage dont le plafond mini n'est jamais atteint est écarté.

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

## Écran « Potentiel »

Troisième écran : carte de France du potentiel de vol pour le jour choisi, par maille d'environ 22 km (0,2° × 0,3°),
calculée avec le modèle GFS, le seul à fournir à la fois la hauteur de couche limite et le flux de chaleur du sol.
Les prévisions sont lues en 330 points environ, tous les 45 km (0,4° × 0,6°) : la France, plus deux rangées au-delà des
frontières belge, luxembourgeoise et allemande, pour que les vols qui sortent par le nord-est gardent une météo locale.
Elles sont ensuite interpolées (bilinéaire, vent en composantes) sur environ 1 300 mailles de 22 km : la carte est plus
lisse, sans requête de plus, mais n'en sait pas davantage que les points lus.

Heure par heure, sur la météo interpolée :

- **montée** : 0,86 + 0,17 × w* (en m/s), où w* = (g/T × hauteur de couche limite × flux de chaleur sensible / 1200)^(1/3)
  est la vitesse convective ;
- **base des cumulus** : 125 m par degré d'écart entre la température et le point de rosée à 2 m ;
- **plafond** : 80 % du sommet de la couche limite ; la base des cumulus ne sert qu'à indiquer « cu » ou « bleu » ;
- **heure où l'on peut décoller** : w* d'au moins 1,25 m/s, plafond au-dessus du mini saisi, moins de 0,3 mm de pluie ;
- **heure où le vol continue** : une fois en l'air, il suffit de petites montées, w* d'au moins 0,8 m/s et moins de
  0,3 mm de pluie, sans condition de plafond ; le vent
  en altitude ne limite pas ;
- **vent au sol** (10 m) : 30 km/h au plus pour décoller, 40 km/h au plus pour poser (le vol calculé s'arrête au
  dernier point où le posé est possible) ;
- **avance** : vent aux 2/3 du plafond (interpolé entre les niveaux de pression de 1000 à 700 hPa, au-dessus de
  l'altitude du terrain), plus l'avance dans la masse d'air = 38 km/h / (1 + 1,17 / montée)
  (transitions à finesse 9), multipliée par le rendement choisi (60 % par défaut) et réduite sous 1500 m de plafond. Cette vitesse air est
  rappelée sous la case du rendement (valeurs types, plage du jour, moyenne du vol de la maille choisie), dans la
  colonne « air » du détail, et peut être affichée sur la carte (« vitesse air moyenne »).

La **distance** d'une maille est celle d'un vol parti de cette maille et suivi le long de sa dérive : par pas d'une
demi-heure, le pilote avance sous le vent (aux 2/3 du plafond) avec la météo interpolée à sa position, jusqu'à la
première heure sans montée suffisante, puis finit par une glissade vent dans le dos depuis les 2/3 du dernier
plafond. Toutes les heures où l'on peut décoller sont essayées et la meilleure est gardée ;
la distance est la ligne droite du départ au posé. Le vol s'arrête au littoral (contour grossier, à une trentaine de
kilomètres près) ; à l'étranger, au-delà des mailles lues (deux rangées au nord-est, aucune côté Suisse, Italie et Espagne),
la dernière position connue continue de servir. La carte peut aussi
afficher la montée maximale ou le plafond maximal. Un clic sur une maille trace ce vol sur la carte et donne le détail heure par heure, le long
du vol puis sur place.

### Sites orientés au vent

La carte montre les sites FFVL dont une orientation est à moins de 30° de la provenance du vent prévu à 10 m (30 km/h
au plus) pendant au moins un créneau d'une heure, entre 9 h et une heure limite réglable par un curseur (13 h, heure
légale, par défaut : dernier créneau de 12 h à 13 h ; de 10 h à 19 h). C'est un critère de vent seul : la montée, le
plafond et la pluie n'y entrent pas. Points noirs
pour les décollages, violets pour les treuils ; au clic, le vent et les créneaux orientés au vent, et la maille du site est
sélectionnée. Le choix porte sur les sites de plaine et de moyenne montagne (champ `g` de `sites.json`), sur tous
les sites, ou sur aucun. Un curseur ne garde que les sites dont la maille atteint un potentiel mini (0 à 400 km, 100 km par défaut). Les sites interdits ou sans orientation connue ne sont pas montrés. Le vent est celui de
GFS interpolé à 22 km : il ignore les brises et les effets de relief.

### Calage

Les chiffres ci-dessous datent du calcul par maille isolée (météo du point de départ toute la journée), avant le
suivi de maille en maille ; les rapports carte / vol n'ont pas été recalculés depuis.

Les réglages viennent de la comparaison avec 180 vols de plaine de la saison 2025-2026 (meilleur vol de chaque jour et
de chaque région dans la liste de la CFD, sol à 350 m au plus, vol en ligne droite), dont 18 avec leur trace, rejoués
avec les prévisions GFS archivées par Open-Meteo :

- montée : la montée moyenne mesurée dans les thermiques (114 heures de vol) varie peu avec w*, de 1,1 m/s pour
  w* = 1,2 à 1,5 m/s pour w* = 3,3 ; l'écart médian au calcul passe de 0,43 à 0,15 m/s avec la droite retenue ;
- seuil : 94 % des heures réellement volées ont un w* d'au moins 1,25 m/s ;
- plafond : sur les 115 heures de vol des 18 traces, l'altitude maximale atteinte vaut 77 % de la hauteur de couche
  limite (79 % pour le maximum de chaque vol), d'où le facteur 80 %. La couche limite seule suit mieux les vols
  (corrélation 0,74) que la base des cumulus (0,65) ou que le plus bas des deux (0,70) : de mars à mai, les vols montent
  6 à 37 % au-dessus de la base calculée, qui n'est donc plus utilisée pour le plafond ;
- rendement : l'avance réelle dans la masse d'air vaut 50 % de l'avance théorique pour l'ensemble des meilleurs vols
  du jour, 58 % pour les vols de 150 km et plus. Sur 1375 vols de plaine des saisons 2024-2025 et 2025-2026
  (tous niveaux) : 0,40 pour un vol typique en aile A, B, C, 0,50 en aile D, CCC, 0,60 à 0,70 pour les plus rapides
  du jour ; d'où les libellés de la case « Rendement en vol ». Entre pilotes d'un même jour et d'une même zone,
  l'écart de vitesse air (3,5 km/h entre quartiles) ne dépend pas des conditions : le rendement reste donc un
  pourcentage fixe. La distance suppose toujours la durée de vol maximale, celle du meilleur d'un groupe.

La carte reste un potentiel : elle compte toutes les heures volables, alors que les meilleurs pilotes décollent en
médiane 1 h 30 après la première. Pour les vols de 150 km et plus, elle donne en médiane 1,3 fois la distance volée ;
pour l'ensemble des meilleurs vols du jour, 2 fois. Avec un plafond mini de 800 m au lieu de 600 m, le début du créneau
calculé se rapproche des décollages réels (écart médian de 0 h 40 pour les grands vols).

Estimation non calée sur des vols réels : elle sert à comparer des régions et des journées, pas à prédire un
kilométrage.

Le seuil de poursuite du vol (w* d'au moins 0,8 m/s) vient des 11 traces menées jusqu'à la fin des ascendances : les
heures à w* de 0,85 à 1,07 y sont volées en entier, et les vols se posent dans l'heure où w* tombe sous 0,8. Avec ce
seuil et la glissade finale, l'heure de posé calculée le long de la trace est juste en moyenne (écart moyen nul,
35 minutes d'écart absolu) ; avec le seuil de décollage de 1,25 m/s, elle tombait 30 minutes trop tôt. Tout seuil
entre 0,8 et 0,85 donne le même résultat, GFS passant presque sans transition de 1 à 0 en fin de journée.

## Fichiers

- `index.html` : toute l'application (HTML, CSS et JavaScript, carte Leaflet). Aucun serveur ni clé d'accès.
- `methode.html` : page « Hypothèses et calculs », liée depuis l'application ; à tenir à jour avec les réglages.
- `sites.json` : sites de décollage et de treuil de la FFVL (« Terrains de pratique de la FFVL », data.gouv.fr,
  Licence Ouverte v2). Fichier figé, à remplacer à la main quand la liste doit être rafraîchie. Champs : `n` nom,
  `v` commune, `cp`, `la`/`lo`, `z` altitude, `o` orientations, `t` (`T` = treuil seul), `s` statut (`A`
  autorisation requise, `I` interdit), `g` zone de vol de plaine ou de moyenne montagne (`P` plaine, `SO` plaine du
  Sud-Ouest, `MC` Massif central, `L` Languedoc et Roussillon, `V` Vosges, `J` Jura ; absent ailleurs). Les zones
  sont un classement maison par département, altitude et position, pas une donnée de la FFVL.

## Vent

Prévisions [Open-Meteo](https://open-meteo.com/) (CC BY 4.0), lues par le navigateur sur une grille fixe de 0,4° de
latitude et 0,6° de longitude (environ 45 km). Seuls les points de grille traversés par les trajectoires sont
demandés. Un niveau absent d'un modèle (ECMWF : 975, 950, 900 et 800 hPa) est interpolé entre les niveaux voisins.

Un jour passé de plus de 60 jours est lu dans l'archive des prévisions d'Open-Meteo (`historical-forecast-api`,
mêmes variables) : on peut rejouer une journée de vol ancienne sur les trois écrans, jusqu'au 15 septembre 2024 (avant, l'archive
GFS n'a pas la hauteur de couche limite). Ces réponses, qui ne changent
plus, sont gardées 30 jours.

Les réponses d'Open-Meteo sont gardées 3 heures dans le navigateur (IndexedDB) : refaire un calcul, changer d'écran
ou recharger la page ne redemande rien. « Relire les prévisions » vide ce cache. Si Open-Meteo refuse pour dépassement
de sa limite par minute, la page attend 65 s et recommence (deux fois au plus).

## Couche limite

Variable `boundary_layer_height` d'Open-Meteo (hauteur au-dessus du sol), prévue seulement par GFS et par ECMWF IFS
haute résolution. GFS et ECMWF prennent chacun la leur ; Météo-France et ICON prennent la moyenne des deux.
L'altitude visée (relief du point de grille + fraction du plafond, pris à 80 % de la couche limite) est convertie en niveau de pression
par l'atmosphère standard, puis le vent est interpolé entre les deux niveaux qui l'encadrent.

C'est la couche limite des modèles : elle approche le sommet des thermiques sans être le plafond utilisable.

## Lancer en local

```
python -m http.server 8000
```

puis ouvrir http://localhost:8000/ (l'ouverture du fichier par double-clic ne charge pas `sites.json`).

## Publier

GitHub Pages, branche `main`, dossier racine : la page est servie telle quelle.
