# 6. SD Card Setup

The SD card is optional but strongly recommended for maps and data persistence.

**Required format: FAT32**

---

## Folder Structure

```
/LoRa_Tracker/
├── stats.json                  ← Link and per-station statistics
├── frames.log                  ← Received frames log
├── system.log                  ← Device log (crash/debug context)
├── Maps/                       ← Raster tiles (JPEG/PNG)
│   └── REGION/
│       └── 8/                  ← zoom level, plain number (no "Z" prefix)
│           └── X/
│               └── Y.jpg       ← or Y.png
├── VectMaps/                   ← Vector tiles (NAV)
│   └── REGION/
│       ├── Z9.nav
│       ├── Z10.nav
│       └── Z17_0.nav           ← split packs get a _N suffix
├── fonts/                      ← VLW fonts for vector map labels
│   ├── OpenSans-Bold-12.vlw
│   └── OpenSans-Bold-14.vlw
├── Symbols/                    ← APRS icons
│   ├── primary/
│   └── alternate/
├── Contacts/
│   └── contacts.json
├── Messages/                   ← APRS message history
├── trace/
│   └── trace_session.bin       ← own GPS trace
└── gpx/                        ← recorded tracks
    └── track_YYYY-MM-DD_HHMM.gpx
```

> The folder names are case-sensitive on some tools: use `Maps`, `VectMaps`, `Symbols`, `Contacts`, `Messages` capitalised, and `fonts`, `trace`, `gpx` in lower case, exactly as above.
>
> Device configuration is **not** stored on the SD card — it lives in the ESP32 internal flash (SPIFFS) and is edited through the Web Config.

---

## Raster Tiles (JPEG/PNG)

Raster tiles are standard OpenStreetMap images (XYZ/TMS format). They are displayed for lower zoom levels (Z6 to Z8).

### Method 1: Graphical Interface with MOBAC (Mobile Atlas Creator)
This is the easiest method. Use **[MOBAC](https://mobac.sourceforge.io/)**:

1. Launch MOBAC and select map source: **OpenStreetMap Mapnik**
2. Select the desired geographic area on the map with your mouse
3. Check zoom levels: **6, 7, 8** if you plan to use vector tiles, and add **10, 12, 14** if you exclusively use raster tiles (bitmap/image)
4. Set atlas format: **OSMTracker tile storage**
5. Click **Create atlas**
6. Copy the generated folder contents to the SD card: `/LoRa_Tracker/Maps/YOUR_REGION/`

For lucky Linux users, you can use the mass copy program from **JGauchia (masscopy)** located in `tools/mass_copy/`.

### Method 2: Command Line with Python (Advanced)
The project source code includes a ready-to-use script. Requires Python installed on your machine.

Open a terminal in the source code folder:
```bash
cd tools/
# Download tiles for a custom bounding box (min_lon, min_lat, max_lon, max_lat)
python download_tiles.py --region MY_AREA --bbox 1.4,48.1,3.6,49.2 --zoom 6,7,8
```
*The script will create an `output_dir/` folder that you simply copy to your SD card.*

### File Naming
```
/LoRa_Tracker/Maps/FRANCE/8/X/Y.jpg

The zoom level is a plain number — 8, not Z8. PNG is tried first, then JPG.
```

---

## Vector Tiles (NAV)

NAV tiles offer more detailed rendering at high zoom (Z9+). They are based on the work of JGauchia [IceNav-v3](https://github.com/jgauchia/IceNav-v3).

### Generation
`.nav` files are generated from OpenStreetMap data using the conversion tool [Tile-Generator](https://github.com/moricef/Tile-Generator/tree/devel_pack).

```
/LoRa_Tracker/VectMaps/FRANCE_SOUTH/Z9.nav
/LoRa_Tracker/VectMaps/FRANCE_SOUTH/Z10.nav
...
/LoRa_Tracker/VectMaps/FRANCE_SOUTH/Z15.nav
```

> One `.nav` file per zoom level per region.

---

## Fonts

The `fonts` folder is required to display place and waterway labels on vector tiles.

Download: **[fonts.zip](https://github.com/moricef/LoRa_APRS_Tracker/releases/download/sdcard-assets/fonts.zip)**

Unzip it into the `LoRa_Tracker/` folder at the root of the SD card, so you end up with `/LoRa_Tracker/fonts/`.

---

## APRS Symbols

The `Symbols` folder is required to display APRS icons on the map.

Download: **[Symbols.zip](https://github.com/moricef/LoRa_APRS_Tracker/releases/download/sdcard-assets/Symbols.zip)**

Unzip it into the `LoRa_Tracker/` folder at the root of the SD card, so you end up with `/LoRa_Tracker/Symbols/`.

Symbols originate from the [aprs-symbols](https://github.com/hessu/aprs-symbols) project.

---

## Without SD Card

The tracker works without an SD card with reduced functionality:

| Feature | Without SD |
|---------|-----------|
| Raster map | Grey background only |
| Vector map | Not available |
| APRS symbols on map | Red circles |
| Messages | Not persistent (lost on reboot) |
| Station stats | Not persistent |
| GPX tracks | Not available |
| Configuration | Saved in internal flash |
