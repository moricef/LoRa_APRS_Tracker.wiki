# 2. Dashboard

L'écran principal s'affiche au démarrage et montre toutes les informations en temps réel.

![Dashboard](images/dashboard.png)

---

## Barre de statut (haut)

| Élément | Description |
|---------|-------------|
| **GNSS** | Nombre de satellites, en gris sans fix et en vert avec un fix. **Un appui ouvre la page GNSS** (position, altitude, vitesse, HDOP, locator). |
| **Symbole APRS** | Icône du profil de balise actif |
| **Date/Heure** | Format JJ/MM HH:MM (heure GPS) |
| **WiFi** | Icône verte quand connecté |
| **Bluetooth** | Icône verte quand un client BLE est connecté |
| **Batterie** | Icône et pourcentage, colorés selon le niveau (vert >50%, orange 20–50%, rouge <20%) |

---

## Zone centrale

### LoRa
Le profil LoRa actif : nom, fréquence, largeur de bande, facteur d'étalement et taux de codage (ex : `EU/WORLD`, `433.7750 MHz BW125 SF12 CR4/5`).

### Dernières stations reçues
Les réceptions les plus récentes (jusqu'à 15, faire défiler pour les voir toutes) :

| Colonne | Description |
|---------|-------------|
| **SOURCE** | Station qui a émis le paquet |
| **RSSI** | Niveau du signal en dBm |
| **SNR** | Rapport signal/bruit en dB |
| **RF-TX** | Station réellement entendue sur l'air : la source elle-même, ou le digipeater qui l'a relayée |

Les lignes vertes ont été reçues en direct, les lignes orange via un digipeater (mêmes couleurs que l'écran Frames).

---

## Boutons d'action (bas)

| Bouton | Couleur | Action |
|--------|---------|--------|
| **BCN** | Rouge | Envoyer une balise APRS immédiatement (si qualité GPS suffisante : ≥6 satellites et HDOP ≤5.0) |
| **MSG** | Bleu | Ouvrir la messagerie (une pastille rouge signale les messages non lus) |
| **FRM** | Gris | Ouvrir les trames reçues et les statistiques de liaison |
| **MAP** | Vert | Ouvrir la carte |
| **SET** | Violet | Ouvrir les paramètres |

---

## Balise automatique

Le tracker envoie des balises automatiquement en utilisant la logique **SmartBeacon** :
- Plus fréquentes quand vous vous déplacez vite
- Moins fréquentes à l'arrêt
- **Conditions GPS** : nécessite au moins 6 satellites et HDOP ≤5.0 (ou PDOP ≤5.0 en mode 3D strict)

Le bouton **BCN** permet d'envoyer une balise manuelle à tout moment, sous les mêmes conditions de qualité GPS.