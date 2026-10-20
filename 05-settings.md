# 5. Paramètres

Accès depuis le Dashboard → bouton **SET**.

---

## Menu principal

| Option | Description |
|--------|-------------|
| **Callsign** | Votre indicatif APRS |
| **LoRa Profiles** | Choix du profil radio (fréquence, facteur d'étalement, taux de codage) |
| **Display** | Luminosité, économie d'énergie |
| **Sound** | Volume et types de bips |
| **Repeater** | Mode répéteur APRS |
| **GNSS** | Détails du fix en direct et fix 3D strict |
| **WiFi** | Connexion réseau |
| **Bluetooth** | Configuration BLE |
| **Web-Conf Mode** | Configuration avancée via navigateur |
| **Reboot** | Redémarrer l'appareil |
| **About** | Version du firmware |

---

## Callsign

Choississez votre indicatif APRS complet, avec le SSID si souhaité.

Exemples : `F4ABC`, `F4ABC-9`, `F4ABC-7`

Les SSID courants :
- `-9` : voiture
- `-8` : moto/cyclo
- `-7` : piéton
- `-1` à `-4` : station fixe

---

## LoRa Profiles

![LoRa Profiles](images/lora_profiles.png)

Liste les profils radio compatibles avec la bande de fréquence de la carte. Chaque ligne indique le nom du profil, la fréquence, le facteur d'étalement, le taux de codage et le débit qui en résulte. Le profil actif est surligné en vert.

Un appui sur un profil le sélectionne : la radio est reconfigurée aussitôt, et le choix est conservé après un redémarrage.

Profils par défaut :

| Profil | Fréquence | SF | CR |
|--------|-----------|----|----|
| EU/WORLD | 433,775 MHz | 12 | 4:5 |
| Poland | 434,855 MHz | 9 | 4:7 |
| UK | 439,9125 MHz | 12 | 4:5 |

Les profils s'ajoutent, se renomment et se modifient dans le Web-Conf (page **LoRa**) : fréquence, largeur de bande, facteur d'étalement, taux de codage et puissance.

---

## Display

| Paramètre | Description |
|-----------|-------------|
| **ECO Mode** | Éteint l'écran après inactivité |
| **ECO Timeout** | Délai avant extinction (2–15 s) |
| **Brightness** | Luminosité de l'écran (5–100%) |

> ECO Timeout et Brightness sont ajustables uniquement en mode débloqué (toggle actif).

### Verrouillage de l'écran (T-Deck, versions à partir du 24/09/2026)

Quand le mode ECO éteint l'écran, le T-Deck se **verrouille** : l'écran tactile
et le clavier sont ignorés, pour que l'appareil ne se réveille pas et n'envoie
rien par accident dans une poche ou un sac.

Pour déverrouiller : appuyer sur **Q**, puis sur **Espace** en moins d'une seconde.

Depuis la v2.11.2, un toucher ou n'importe quelle touche rallume l'écran 3 secondes
avec le rappel « Screen locked / Press Q then Space », puis il s'éteint de nouveau.
Seule la séquence le déverrouille. Le suivi, les balises, la réception LoRa et l'enregistrement GPX
continuent pendant le verrouillage.

---

## GNSS

![GNSS](images/gnss.png)

S'ouvre depuis ce menu ou par un appui sur l'indicateur GNSS de la barre de statut du dashboard.

Le haut de la page affiche le fix en direct, mis à jour chaque seconde :

- **Fix** et nombre de **satellites**
- **Lat / Lon** en degrés décimaux
- **Alt** en mètres et **Spd** en km/h
- **HDOP** et **Loc** (locator Maidenhead à 8 caractères)

Sans fix, elle affiche « No GNSS fix » et le nombre de satellites visibles.

En dessous, le réglage du récepteur :

| Paramètre | Description |
|-----------|-------------|
| **Strict 3D Fix (Mountain)** | Active la vérification PDOP (≤5.0) au lieu de HDOP pour les balises APRS. Nécessite au moins 6 satellites. |

### Critères de transmission

| Mode | Critère | Description |
|------|---------|-------------|
| **Normal (OFF)** | HDOP ≤ 5.0 | Précision horizontale seulement |
| **Strict 3D (ON)** | PDOP ≤ 5.0 | Précision 3D combinée (horizontal + vertical) |


> **Note** : Si le critère n'est pas satisfait, la balise est silencieusement sauté (SmartBeacon continue). Le mode PDOP garantit des altitudes précises en montagne, mais peut causer des délais en forêt/ville où le ciel est partiellement masqué.

---

## Sound

| Paramètre | Description |
|-----------|-------------|
| **Sound** | Active/désactive tous les sons |
| **Volume** | Volume général (0–100%) |

> Le réglage du volume de bip est signalé par un bip plus ou moins fort

---

## Repeater

Active le mode répéteur : le tracker retransmet tous les paquets APRS reçus.

> Consomme plus d'énergie. À utiliser uniquement si vous opérez un digi-répéteur.

---

## WiFi

| État | Description |
|------|-------------|
| **OFF (disabled)** | WiFi désactivé |
| **Connecting...** | Tentative de connexion en cours |
| **Connected** | Connecté, IP affichée |
| **Eco (retry)** | Mode éco, reconnexion périodique |

Une fois connecté, l'IP locale et le RSSI WiFi s'affichent.

> **WiFi et BLE ne peuvent pas fonctionner simultanément.** Activer l'un désactive l'autre.

---

## Bluetooth (BLE)

Permet la connexion d'une application mobile (ex: APRSDroid via BLE).

| État | Description |
|------|-------------|
| **OFF** | BLE désactivé |
| **ON (waiting)** | En attente de connexion |
| **Connected** | Client connecté |

> **WiFi et BLE ne peuvent pas fonctionner simultanément.** Activer l'un désactive l'autre.

---

## Web-Conf Mode

Lance un point d'accès WiFi pour la configuration avancée :

1. Activer **Web-Conf Mode**
2. Se connecter au WiFi `LoRa-Tracker-AP` (mot de passe : `1234567890`)
3. Ouvrir `http://192.168.4.1`
4. Configurer SmartBeacon, filtres APRS, commentaire de beacon, etc.
5. Sauvegarder puis **Reboot** sur le T-Deck

> **Note**: *En parallèle, le mode web-conf est accessible sur l'adresse IP du tracker si le wifi est activé*

## Reboot
> Redémarre le T-Deck
> **Note** : Pour éviter les redémarrage intempestifs par fausses manipulations, je conseille de retirer le bouton de reboot trop sensible sur la gauche du T-DECK Plus en ouvrant l'appareil (2 vis)

## About
> Version du firmware CA2RXU et de la version LVGL UI
> Taille du stockage de la carte SD en MB
