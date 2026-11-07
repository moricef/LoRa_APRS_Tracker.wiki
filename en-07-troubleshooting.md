# 7. Troubleshooting

---

## Screen stays black on startup

- Hold the side button for 2 seconds
- If no response: charge the battery (plug in USB)
- If the issue persists: reflash the firmware via the Web Flasher

---

## Screen stays black after ECO Mode, touch does nothing (T-Deck)

This is the screen lock, not a freeze. Since the 2026-09-24 builds, the T-Deck
locks when ECO Mode turns the screen off. From v2.11.2, a touch or a key shows
the reminder "Screen locked / Press Q then Space" for 3 seconds.

- Press **Q**, then **Space** within one second
- If nothing happens, try again: the two keys must follow each other quickly
- To avoid the lock altogether, turn off **Settings → Display → ECO Mode**

If the sequence never unlocks the device, it is a real freeze: note the version
shown in **Settings → About** and report it.

---

## GPS cannot get a fix

- Go outdoors, in an open area
- Wait 1–2 minutes (cold start)
- Check the HDOP indicator on the dashboard (should show `+` or `-`)
- An `X` means the signal is too weak

---

## No LoRa packets received

1. Check the frequency in **Settings → LoRa Frequency** (e.g., 433.775 MHz for Europe) and more importantly the speed in **Settings → LoRa Speed**
2. Make sure the antenna is properly attached
3. Check that there are active stations in your area on [aprs.fi](https://aprs.fi)

---

## Map is grey / no tiles

From v2.11.3, when no offline map is found, the map shows "No offline map on the SD card" with the two expected locations: `/LoRa_Tracker/VectMaps/REGION/` for vector maps and `/LoRa_Tracker/Maps/REGION/z/x/y.png` for raster tiles.

- SD card not inserted or not recognized
- Tiles not in the correct location (see [SD Card](en-06-sd-card.md))
- Check that the SD card is formatted as FAT32
- Reboot after inserting the SD card

---

## Bluetooth won't start

- Make sure WiFi is disabled (WiFi and BLE are mutually exclusive)
- Reboot and try again
- If the error persists, it is a memory constraint — 

> On the ESP32-S3, WiFi and BLE share the same internal DRAM. They cannot be active at the same time.

---

## Messages are not saved

- Check that the SD card is present and recognized
- Without an SD card, messages are lost on reboot

---

## Device reboots on its own

- Insufficient memory during a heavy operation: reboot and avoid using WiFi + Map at the same time
- Check the serial logs (115200 baud) via the USB C cable or the `system.log` file on the SD card to identify the cause

---

## Full Reset

To erase all configuration:

1. Reflash with the **Erase device** option checked in the Web Flasher
2. OR delete `config.json` from the SD card

---

## Getting Help

- GitHub Issues: [moricef/LoRa_APRS_Tracker](https://github.com/moricef/LoRa_APRS_Tracker/issues)
- French APRS forum: [f5len.org](https://www.f5len.org)
- Telegram group: [APRS LoRa](https://t.me/aprs_lora)
