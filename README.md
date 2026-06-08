# Capteur-de-distance-WiFi-Arduino-UNO-ESP32# Capteur de distance WiFi — Arduino UNO + ESP32

Mesure de distance par ultrasons avec affichage OLED et visualisation en temps réel via page web WiFi.

---

## Matériel nécessaire

| Composant | Quantité |
|---|---|
| Arduino UNO | 1 |
| ESP32 WROOM-32 | 1 |
| Capteur HC-SR04 | 1 |
| Écran OLED SSD1306 128x64 | 1 |
| Résistances 4.7kΩ (optionnel) | 2 |
| Câbles Dupont | ~10 |
| 2x câbles USB | 2 |

---

## Connexions

### OLED SSD1306 → Arduino
| OLED | Arduino |
|---|---|
| VCC | 5V |
| GND | GND |
| SDA | A4 |
| SCL | A5 |

### HC-SR04 → Arduino
| HC-SR04 | Arduino |
|---|---|
| VCC | 5V |
| GND | GND |
| TRIG | D9 |
| ECHO | D10 |

### Arduino → ESP32
| Arduino | ESP32 |
|---|---|
| TX (D1) | GPIO16 (RX2) |
| GND | GND |

> ⚠️ L'ESP32 est alimenté séparément via son propre port USB. Pas de VCC entre les deux cartes.

---

## Architecture du projet

```
HC-SR04 → Arduino → OLED (affichage local)
                  ↓
               UART TX
                  ↓
              ESP32 → Page web WiFi
```

- **Arduino** : mesure la distance et affiche sur l'OLED
- **ESP32** : reçoit la distance via UART et la publie en WiFi

---

## Communication

### I2C — Arduino ↔ OLED
Protocole à 2 fils (SDA + SCL). L'Arduino envoie les données d'affichage toutes les 500ms.

### UART — Arduino → ESP32
- Baud rate : `115200`
- Format : `DIST:42.5\n`
- Sens unique : Arduino envoie, ESP32 reçoit

### WiFi — ESP32 → Navigateur
L'ESP32 héberge un serveur web sur le port 80. La page se rafraîchit automatiquement chaque seconde.

---

## Installation

### Bibliothèques Arduino à installer
Dans l'IDE Arduino → Gestionnaire de bibliothèques :
- `Adafruit SSD1306`
- `Adafruit GFX`

### Bibliothèques ESP32 à installer
- `WiFi.h` (incluse avec le board ESP32)
- `WebServer.h` (incluse avec le board ESP32)

### Ajouter le board ESP32
Dans l'IDE Arduino → Préférences → URL gestionnaire :
```
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
```

---

## Configuration

Dans le code ESP32, modifier :
```cpp
const char* ssid = "TON_WIFI";
const char* password = "TON_MOT_DE_PASSE";
```

---

## Utilisation

1. Flasher le code Arduino sur l'Arduino UNO
2. Flasher le code ESP32 sur l'ESP32
3. Brancher les deux cartes via USB
4. Ouvrir le moniteur série de l'ESP32 pour récupérer son adresse IP
5. Ouvrir un navigateur et entrer l'adresse IP
6. La distance s'affiche et se met à jour en temps réel

---

## Schéma KiCad

Symboles utilisés :
- `Arduino_UNO_R3` → bibliothèque MCU_Module
- `ESP32-WROOM-32` → bibliothèque RF_Module
- `SSD1306` → bibliothèque Display_OLED
- `HC-SR04` → bibliothèque Sensor_Proximity

---

## Dépannage

| Problème | Cause probable | Solution |
|---|---|---|
| OLED n'affiche rien | Mauvaise adresse I2C | Vérifier que l'adresse est `0x3C` |
| Distance = 0 | ECHO mal branché | Vérifier D10 |
| ESP32 reçoit du charabia | Baud rate différent | Mettre `115200` des deux côtés |
| Page web inaccessible | WiFi non connecté | Vérifier SSID et mot de passe |
| ESP32 plante ou chauffe | 5V sur GPIO 3.3V | Ajouter diviseur R3 1kΩ + R4 2kΩ |
