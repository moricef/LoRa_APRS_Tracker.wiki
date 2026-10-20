# 2. Dashboard

The main screen is displayed at startup and shows all real-time information.

![Dashboard](images/dashboard.png)

---

## Status Bar (top)

| Element | Description |
|---------|-------------|
| **GNSS** | Satellite count, grey without a fix and green with a fix. **Tap it to open the GNSS page** (position, altitude, speed, HDOP, locator). |
| **APRS Symbol** | Icon of the active beacon profile |
| **Date/Time** | Format DD/MM HH:MM (GPS time) |
| **WiFi** | Green icon when connected |
| **Bluetooth** | Green icon when a BLE client is connected |
| **Battery** | Icon and percentage, coloured by level (green >50%, orange 20–50%, red <20%) |

---

## Center Area

### LoRa
The active LoRa profile: name, frequency, bandwidth, spreading factor and coding rate (e.g. `EU/WORLD`, `433.7750 MHz BW125 SF12 CR4/5`).

### Last Received Stations
The most recent receptions (up to 15, scroll to see them all):

| Column | Description |
|--------|-------------|
| **SOURCE** | Station that sent the packet |
| **RSSI** | Signal level in dBm |
| **SNR** | Signal-to-noise ratio in dB |
| **RF-TX** | Station actually heard on the air: the source itself, or the digipeater that relayed it |

Green lines were heard directly, orange lines through a digipeater (same colours as the Frames screen).

---

## Action Buttons (bottom)

| Button | Color | Action |
|--------|-------|--------|
| **BCN** | Red | Send an APRS beacon immediately (if GPS quality sufficient: ≥6 satellites and HDOP ≤5.0) |
| **MSG** | Blue | Open messaging (a red badge shows unread messages) |
| **FRM** | Grey | Open received frames and link statistics |
| **MAP** | Green | Open the map |
| **SET** | Purple | Open settings |

---

## Automatic Beacon

The tracker sends beacons automatically using **SmartBeacon** logic:
- More frequent when moving fast
- Less frequent when stationary
- **GPS requirements**: at least 6 satellites and HDOP ≤5.0 (or PDOP ≤5.0 in strict 3D mode)

The **BCN** button allows sending a manual beacon at any time, under the same GPS quality conditions.
