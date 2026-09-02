# 6. Préparation de la carte SD

La carte SD est optionnelle mais fortement recommandée pour les cartes et la persistance des données.

**Format requis : FAT32**

---

## Structure des dossiers

```
/LoRa_Tracker/
├── stats.json                  ← Statistiques liaison et par station
├── frames.log                  ← Journal des trames reçues
├── system.log                  ← Journal de l'appareil (contexte crash/debug)
├── Maps/                       ← Tuiles raster (JPEG/PNG)
│   └── REGION/
│       └── 8/                  ← niveau de zoom, nombre seul (pas de préfixe « Z »)
│           └── X/
│               └── Y.jpg       ← ou Y.png
├── VectMaps/                   ← Tuiles vectorielles (NAV)
│   └── REGION/
│       ├── Z9.nav
│       ├── Z10.nav
│       └── Z17_0.nav           ← les packs scindés ont un suffixe _N
├── fonts/                      ← Polices VLW pour les labels des cartes vectorielles
│   ├── OpenSans-Bold-12.vlw
│   └── OpenSans-Bold-14.vlw
├── Symbols/                    ← Icônes APRS
│   ├── primary/
│   └── alternate/
├── Contacts/
│   └── contacts.json
├── Messages/                   ← Historique des messages APRS
├── trace/
│   └── trace_session.bin       ← trace GPS personnelle
└── gpx/                        ← Traces enregistrées
    └── track_AAAA-MM-JJ_HHMM.gpx
```

> La casse compte : `Maps`, `VectMaps`, `Symbols`, `Contacts`, `Messages` avec une majuscule, et `fonts`, `trace`, `gpx` en minuscules, exactement comme ci-dessus.
>
> La configuration de l'appareil n'est **pas** sur la carte SD : elle réside dans la flash interne de l'ESP32 (SPIFFS) et se modifie via la Web Config.

---

## Tuiles raster (JPEG/PNG)

Les tuiles raster sont des images OpenStreetMap standard (format XYZ/TMS). Elles s'affichent pour les niveaux de zoom faibles (Z6 à Z8).

### Méthode 1 : Interface graphique avec MOBAC (Mobile Atlas Creator)
C'est la méthode la plus simple. Utilisez **[MOBAC](https://mobac.sourceforge.io/)** :

1. Lancer MOBAC et sélectionner la source : **OpenStreetMap Mapnik**
2. Sélectionner la zone géographique souhaitée sur la carte avec la souris
3. Cocher les niveaux de zoom : **6, 7, 8** si vous envisagez l'utilisation des tuiles vectorielles et ajoutez **10, 12, 14** si vous utilsez exclusivement les tuiles raster (bitmap/image)
4. Choisir le format de sortie : **OSMTracker tile storage**
5. Cliquer sur **Create atlas**
6. Copier le contenu du dossier généré vers la carte SD : `/LoRa_Tracker/Maps/VOTRE_REGION/`

Pour les heureux utilisateurs Linux, vous pouvez vous servir du programme de copie de masse de **JGauchia masscopy** situé dans `tools/mass_copy/`

### Méthode 2 : Ligne de commande avec Python (Avancée)
Le code source du projet inclut un script prêt à l'emploi. Nécessite Python installé sur votre machine.

Ouvrez un terminal dans le dossier du code source :
```bash
cd tools/
# Télécharger les tuiles pour l'Île-de-France (niveaux 6, 7, 8)
python download_tiles.py --region IDF --zoom 6,7,8

# Voir la liste des régions préconfigurées (France)
python download_tiles.py --list
```
*Le script créera un dossier `output_dir/` qu'il suffira de copier sur votre carte SD.*

### Nommage des fichiers
```
/LoRa_Tracker/Maps/FRANCE/8/X/Y.jpg

Le niveau de zoom est un nombre seul — 8, pas Z8. Le PNG est essayé en premier, puis le JPG.
```

---

## Tuiles vectorielles (NAV)

Les tuiles NAV offrent un rendu plus détaillé à haut zoom (Z9+). Elles sont issues du travail de JGauchia [IceNav-v3](https://github.com/jgauchia/IceNav-v3).

### Génération
Les fichiers `.nav` se génèrent depuis des données OpenStreetMap avec l'outil de conversion [Tile-Generator](https://github.com/moricef/Tile-Generator/tree/devel_pack).
```
/LoRa_Tracker/VectMaps/FRANCE_SUD/Z9.nav
/LoRa_Tracker/VectMaps/FRANCE_SUD/Z10.nav
...
/LoRa_Tracker/VectMaps/FRANCE_SUD/Z15.nav
```

> Un seul fichier `.nav` par niveau de zoom et par région.

---

## Fonts ou Polices

Le dossier `fonts` est nécessaire pour afficher les labels des lieux et cours d'eau sur les tuiles vectorielles.

Téléchargement : **[fonts.zip](https://github.com/moricef/LoRa_APRS_Tracker/releases/download/sdcard-assets/fonts.zip)**

Décompressez-le dans le dossier `LoRa_Tracker/` à la racine de la carte SD, pour obtenir `/LoRa_Tracker/fonts/`.

---

## Symbols APRS

Le dossier `Symbols` est nécessaire pour afficher les icônes APRS sur la carte.

Téléchargement : **[Symbols.zip](https://github.com/moricef/LoRa_APRS_Tracker/releases/download/sdcard-assets/Symbols.zip)**

Décompressez-le dans le dossier `LoRa_Tracker/` à la racine de la carte SD, pour obtenir `/LoRa_Tracker/Symbols/`.

Les symboles proviennent du projet [aprs-symbols](https://github.com/hessu/aprs-symbols).

---

## Sans carte SD

Le tracker fonctionne sans SD card avec des fonctionnalités réduites :

| Fonction | Sans SD |
|----------|---------|
| Carte raster | Fond gris uniquement |
| Carte vectorielle | Non disponible |
| Symboles APRS sur carte | Cercles rouges |
| Messages | Non persistants (perdus au reboot) |
| Stats stations | Non persistantes |
| Traces GPX | Non disponibles |
| Configuration | Sauvegardée en flash interne |
