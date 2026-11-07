# 7. Dépannage

---

## L'écran reste noir au démarrage

- Maintenir le bouton latéral enfoncé 2 secondes
- Si aucune réaction : recharger la batterie (brancher USB)
- Si le problème persiste : reflasher le firmware via le Web Flasher

---

## L'écran reste noir après le mode ECO, le tactile ne répond pas (T-Deck)

C'est le verrouillage de l'écran, pas un blocage. Depuis les versions du
24/09/2026, le T-Deck se verrouille quand le mode ECO éteint l'écran. Depuis la v2.11.2, un
toucher ou une touche affiche 3 secondes le rappel « Screen locked / Press Q then Space ».

- Appuyer sur **Q**, puis sur **Espace** en moins d'une seconde
- Si rien ne se passe, recommencer : les deux touches doivent s'enchaîner vite
- Pour ne plus avoir de verrouillage, désactiver **Settings → Display → ECO Mode**

Si la séquence ne déverrouille jamais l'appareil, c'est un vrai blocage : relever
la version affichée dans **Settings → About** et la signaler.

---

## Le GPS ne trouve pas de fix

- Se placer à l'extérieur, à découvert
- Attendre 1–2 minutes (cold start)
- Vérifier l'indicateur HDOP sur le dashboard (doit afficher `+` ou `-`)
- Un `X` signifie un signal trop faible

---

## Pas de paquets LoRa reçus

1. Vérifier la fréquence dans **Settings → LoRa Frequency** (433.775 MHz pour l'Europe) et surtout la vitesse **Settings → LoRa Speed**
2. S'assurer que l'antenne est bien vissée
3. Vérifier qu'il y a des stations actives dans votre zone sur [aprs.fi](https://aprs.fi)

---

## La carte est grise / sans tuiles

Depuis la v2.11.3, quand aucune carte hors ligne n'est trouvée, la carte affiche « No offline map on the SD card » avec les deux emplacements attendus : `/LoRa_Tracker/VectMaps/REGION/` pour les cartes vectorielles et `/LoRa_Tracker/Maps/REGION/z/x/y.png` pour les tuiles raster.

- La carte SD n'est pas insérée ou non reconnue
- Les tuiles ne sont pas au bon emplacement (voir [SD Card](06-sd-card.md))
- Vérifier que la carte SD est formatée en FAT32
- Rebooter après avoir inséré la SD

---

## Le Bluetooth ne démarre pas

- S'assurer que le WiFi est désactivé (WiFi et BLE sont mutuellement exclusifs)
- Rebooter et réessayer
- Si l'erreur persiste, c'est une contrainte mémoire —

> Sur ESP32-S3, WiFi et BLE partagent la même DRAM interne. Il n'est pas possible de les activer simultanément.

---



---

## Les messages ne sont pas sauvegardés

- Vérifier que la carte SD est présente et reconnue
- Sans SD card, les messages sont perdus au reboot

---

## L'appareil redémarre tout seul

- Mémoire insuffisante lors d'une opération lourde : rebooter et éviter WiFi + Carte simultanément
- Consulter les logs série (115200 baud) via le cable USB C ou les system.log sur la carte SD pour identifier la cause

---

## Réinitialisation complète

Pour effacer toute la configuration :

1. Reflasher avec l'option **Erase device** cochée dans le Web Flasher
2. OU supprimer `config.json` de la carte SD

---

## Obtenir de l'aide

- Issues GitHub : [moricef/LoRa_APRS_Tracker](https://github.com/moricef/LoRa_APRS_Tracker/issues)
- Forum APRS francophone : [f5len.org](https://www.f5len.org)
- Telegram groupe [APRS LoRa](https://t.me/aprs_lora)
