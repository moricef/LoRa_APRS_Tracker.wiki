# Development build 2.13.0+dev: raster map

This page describes the map of development build 2.13.0+dev, installed from the **Development** page of the Web Flasher. For the stable build, see [3. Map](en-03-map) and [6. SD Card Setup](en-06-sd-card).

![Raster map with activity halos](images/map_raster_halo.png)

---

## What changes

- Vector maps (`VectMaps` folder, NPK files) are no longer read. The map shows raster tiles only (PNG or JPEG images in OpenStreetMap layout).
- A whole region can fit in a single PMTiles archive.
- Missing tiles can be downloaded over Wi-Fi.
- Each heard station gets a coloured halo showing its activity.
- Wi-Fi switches itself off when it is no longer used.

---

## Where tiles come from

For each square of the map, the tracker looks for the tile in this order:

1. in the region's PMTiles archive: `/LoRa_Tracker/Maps/REGION/REGION.pmtiles`;
2. in the region's folders: `/LoRa_Tracker/Maps/REGION/z/x/y.png` (or `.jpg`);
3. among tiles already downloaded: `/LoRa_Tracker/Maps/Online/z/x/y.png`;
4. by downloading it, if Wi-Fi is connected.

The archive must have exactly the same name as its folder. For example `Maps/France_Sud/France_Sud.pmtiles` is found, but `Maps/France-Sud/France_Sud.pmtiles` is not.

With an archive, every zoom level it contains is available (for example Z4 to Z17). Without an archive, the zoom levels are 6, 7, 8, 10, 12 and 14.

---

## Downloading tiles over Wi-Fi

- Wi-Fi is off at boot. Turn it on in **Setup → WiFi** to download tiles.
- A downloaded tile is shown at once, then saved on the SD card in `/LoRa_Tracker/Maps/Online`. It stays available without Wi-Fi afterwards.
- The server address is set in the web configuration, **Display** block, field "Map tiles over Wi-Fi". The default is the OpenStreetMap server: `https://tile.openstreetmap.org/{z}/{x}/{y}.png`. Emptying the field disables downloads.
- A blank SD card is enough: the `Online` folder is created at the first download.

---

## Activity halos

Each station heard on the radio is drawn with a coloured halo. The colour tells how many position packets were received from that station since the tracker was switched on:

| Colour | Packets heard |
|:-:|:-:|
| Blue | 1 |
| Cyan | about 3 |
| Green | about 7 |
| Yellow | about 20 |
| Red | 50 or more |

- A red halo is a station heard often, for example a fixed digipeater or iGate in range. A blue halo is a station heard once.
- The halo does not show signal strength or distance.
- Small pale blue dots mark the earlier positions of moving stations.
- Where two halos overlap, the colour of the more active station is shown.
- The counters start again at zero at each power-on: just after boot, all halos are blue.
- The halo radius is 30 pixels up to zoom 10, 35 pixels at zoom 11 and 40 pixels from zoom 12.
- It can be switched off in the web configuration, **Display** block, box "Activity heat layer on the map".

The idea and colour ramp come from the [platy-aprs](https://github.com/oumike/platy-aprs) project by Michael A. Cojocari.

---

## Automatic Wi-Fi switch-off

So that a forgotten Wi-Fi does not drain the battery, it switches itself off:

- after **5 minutes** without a network, for example when you leave home;
- after **15 minutes** unused, that is when the map is closed, no web configuration page has been opened and no APRS-IS connection is active.

Both delays are set in the web configuration, under the access point password ("WiFi off after no network" and "WiFi off when unused"). The value 0 disables the switch-off. The configuration access point is never switched off.

---

## Map start position

Without a GPS position, the map opens on the last known position, otherwise on the first heard station with a position. With a PMTiles archive, it otherwise opens on the centre of the archive.

---

## Known issues

- On some SD cards, part of the tile writes fail (`SD write failed` in the log). The tile stays on screen, but it is not kept for offline use and will be downloaded again later.
- If the **Setup → WiFi** screen is open when Wi-Fi switches itself off, its switch stays on "enabled" until the screen is opened again.
