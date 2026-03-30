# 5. Settings

Access from Dashboard → **SET** button.

---

## Main Menu

| Option | Description |
|--------|-------------|
| **Display** | Screen brightness, power saving |
| **Sound** | Master volume and sounds toggle |
| **Repeater** | APRS repeater mode |
| **GPS** | GPS receiver settings (Strict 3D fix) |
| **WiFi** | Network connection |
| **Bluetooth** | BLE configuration |
| **Web-Conf Mode** | Advanced configuration via web browser |
| **Reboot** | Restart the device |
| **About** | Firmware version and storage info |

---

## Display

| Parameter | Description |
|-----------|-------------|
| **ECO Mode** | Turns off the screen after inactivity |
| **ECO Timeout** | Delay before screen turns off (2–15 min) |
| **Brightness** | Screen brightness (5–100%) |

> ECO Timeout and Brightness are only adjustable when ECO Mode is enabled (toggle active).

---

## GPS

GPS receiver settings.

| Parameter | Description |
|-----------|-------------|
| **Strict 3D Fix (Mountain)** | Enables PDOP (≤5.0) instead of HDOP checking for APRS beacons. Requires at least 6 satellites. |

### Transmission Criteria

| Mode | Criterion | Description |
|------|-----------|-------------|
| **Normal (OFF)** | HDOP ≤ 5.0 | Horizontal accuracy only |
| **Strict 3D (ON)** | PDOP ≤ 5.0 | Combined 3D accuracy (horizontal + vertical) |

> The yellow GPS 3D icon on the dashboard indicates this mode is enabled.

> **Note**: If the criterion is not met, the beacon is silently skipped (SmartBeacon continues). PDOP mode ensures accurate altitudes in mountainous terrain, but may cause transmission delays in forest/city environments where the sky is partially obscured.

---

## Sound

| Parameter | Description |
|-----------|-------------|
| **Sound** | Enable/disable all sounds |
| **Volume** | Master volume (0–100%) |

> Adjusting the volume plays a test beep reflecting the new level.

---

## Repeater

Enables repeater mode: the tracker retransmits all received APRS packets.

> Uses more power. Only enable this if you intend to operate a digi-repeater.

---

## WiFi

| State | Description |
|-------|-------------|
| **OFF (disabled)** | WiFi disabled |
| **Connecting...** | Connection attempt in progress |
| **Connected** | Connected, IP shown |
| **Eco (retry)** | Eco mode, periodic reconnection |

Once connected, the local IP and WiFi RSSI are displayed.

> **WiFi and BLE cannot operate simultaneously.** Enabling one disables the other.

---

## Bluetooth (BLE)

Allows connecting a mobile app (e.g., APRSDroid via BLE).

| State | Description |
|-------|-------------|
| **OFF** | BLE disabled |
| **ON (waiting)** | Waiting for connection |
| **Connected** | Client connected |

> **WiFi and BLE cannot operate simultaneously.** Enabling one disables the other.

---

## Web-Conf Mode

Launches a WiFi access point for advanced configuration:

1. Enable **Web-Conf Mode**
2. Connect to the WiFi network `LoRa-Tracker-AP` (password: `1234567890`)
3. Open `http://192.168.4.1`
4. Configure Callsign, LoRa frequency & speed, SmartBeacon, APRS filters, beacon comment, etc.
5. Save, then **Reboot** the T-Deck

---

## Reboot
Restarts the T-Deck.

> **Note**: To prevent accidental reboots due to mishandling, I recommend physically removing the overly sensitive reset button on the left side of the T-DECK Plus by opening the device (2 screws).

---

## About
- Firmware version (CA2RXU) and LVGL UI version
- SD card storage size in MB
