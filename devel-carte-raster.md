# Version devel 2.13.0+dev : carte raster

Cette page décrit la carte de la version de développement 2.13.0+dev, installée depuis la page **Development** du Webflasher. Pour la version stable, voir [3. Carte](03-map) et [6. Carte SD](06-sd-card).

![Carte raster avec halos d'activité](images/map_raster_halo.png)

---

## Ce qui change

- Les cartes vectorielles (dossier `VectMaps`, fichiers NPK) ne sont plus lues. La carte n'affiche que des tuiles raster (images PNG ou JPEG au format OpenStreetMap).
- Une région peut tenir dans une seule archive PMTiles.
- Les tuiles manquantes peuvent être téléchargées par Wi-Fi.
- Chaque station entendue est entourée d'un halo de couleur qui indique son activité.
- Le Wi-Fi se coupe tout seul quand il ne sert plus.

---

## D'où viennent les tuiles

Pour chaque case de la carte, le tracker cherche la tuile dans cet ordre :

1. dans l'archive PMTiles de la région : `/LoRa_Tracker/Maps/REGION/REGION.pmtiles` ;
2. dans les dossiers de la région : `/LoRa_Tracker/Maps/REGION/z/x/y.png` (ou `.jpg`) ;
3. parmi les tuiles déjà téléchargées : `/LoRa_Tracker/Maps/Online/z/x/y.png` ;
4. en la téléchargeant, si le Wi-Fi est connecté.

L'archive doit porter exactement le même nom que son dossier. Par exemple `Maps/France_Sud/France_Sud.pmtiles` est trouvée, mais `Maps/France-Sud/France_Sud.pmtiles` ne l'est pas.

Avec une archive, tous les niveaux de zoom qu'elle contient sont disponibles (par exemple Z4 à Z17). Sans archive, les niveaux sont 6, 7, 8, 10, 12 et 14.

---

## Téléchargement des tuiles par Wi-Fi

- Le Wi-Fi est coupé au démarrage. Il faut l'activer dans **Setup → WiFi** pour télécharger des tuiles.
- Une tuile téléchargée s'affiche tout de suite, puis elle est enregistrée sur la carte SD dans `/LoRa_Tracker/Maps/Online`. Elle reste ensuite disponible sans Wi-Fi.
- L'adresse du serveur se règle dans la configuration web, bloc **Display**, champ « Map tiles over Wi-Fi ». Par défaut, c'est le serveur d'OpenStreetMap : `https://tile.openstreetmap.org/{z}/{x}/{y}.png`. Vider ce champ désactive le téléchargement.
- Une carte SD neuve suffit : le dossier `Online` est créé au premier téléchargement.

---

## Halos d'activité

Chaque station entendue par radio est entourée d'un halo de couleur. La couleur indique combien de paquets de position ont été reçus de cette station depuis la mise en marche du tracker :

| Couleur | Paquets reçus |
|:-:|:-:|
| Bleu | 1 |
| Cyan | environ 3 |
| Vert | environ 7 |
| Jaune | environ 20 |
| Rouge | 50 ou plus |

- Un halo rouge correspond à une station entendue souvent, par exemple un digipeater ou un iGate fixe à portée. Un halo bleu correspond à une station entendue une seule fois.
- Le halo n'indique ni la force du signal ni la distance.
- Les petits points bleu pâle marquent les positions précédentes des stations mobiles.
- Quand deux halos se recouvrent, c'est la couleur de la station la plus active qui s'affiche.
- Les compteurs repartent de zéro à chaque mise en marche : juste après le démarrage, tous les halos sont bleus.
- Le halo fait 30 pixels de rayon jusqu'au zoom 10, 35 pixels au zoom 11 et 40 pixels à partir du zoom 12.
- On peut le désactiver dans la configuration web, bloc **Display**, case « Activity heat layer on the map ».

L'idée et la gamme de couleurs viennent du projet [platy-aprs](https://github.com/oumike/platy-aprs) de Michael A. Cojocari.

---

## Coupure automatique du Wi-Fi

Pour ne pas vider la batterie si on oublie de couper le Wi-Fi, il s'éteint tout seul :

- au bout de **5 minutes** sans réseau, par exemple quand on s'éloigne de la maison ;
- au bout de **15 minutes** sans utilisation, c'est-à-dire quand la carte est fermée, qu'aucune page de la configuration web n'a été ouverte et qu'aucune connexion APRS-IS n'est active.

Les deux délais se règlent dans la configuration web, sous le mot de passe du point d'accès (« WiFi off after no network » et « WiFi off when unused »). La valeur 0 désactive la coupure. Le point d'accès de configuration n'est jamais coupé.

---

## Position de départ de la carte

Sans position GPS, la carte s'ouvre sur la dernière position connue, puis, à défaut, sur la première station entendue qui a une position. Avec une archive PMTiles, elle s'ouvre sinon sur le centre de l'archive.

---

## Problèmes connus

- Sur certaines cartes SD, une partie des écritures de tuiles échoue (message `SD write failed` dans le journal). La tuile reste affichée, mais elle n'est pas gardée pour une utilisation hors ligne et sera téléchargée de nouveau plus tard.
- Si l'écran **Setup → WiFi** est ouvert au moment d'une coupure automatique, son interrupteur reste sur « activé » jusqu'à ce qu'on rouvre l'écran.
