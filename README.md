## Hi there 👋
# 🤖 EliteRobotique

**EliteRobotique** est une bibliothèque Arduino éducative pour **ESP32**, destinée aux **clubs de robotique (10–17 ans)**.  
Elle simplifie le pilotage de robots (communication, moteurs, capteurs) avec une API claire et sécurisée.

---

## ✨ Fonctionnalités (v1.0)

### 🕹️ Communication
- **ESP-NOW** (sans Wi-Fi, faible latence)
- Manette ↔ Robot
- **Fail-safe** : arrêt automatique si le signal est perdu

### ⚙️ Actionneurs
- **L298N** (2 moteurs DC)
- Vitesse normalisée **-100 .. 100**
- Limitation de puissance (mode débutant)
- **LED** statut (connecté / déconnecté)
- **Bouton** avec anti-rebond

### 📡 Capteurs
- **HC-SR04** (distance en cm)
- **DHT11** (température / humidité)

### 🧠 API pédagogique
- Façades simples :
  - `EliteRemote` → manette
  - `EliteRobot` → robot
- Programmation non bloquante via `update()`
- Pas de `delay()` dans la bibliothèque

---

## 📁 Structure


EliteRobotique/
├─ library.properties
├─ README.md
├─ LICENSE
├─ EliteRobotique_PINS.txt
│
├─ src/
│ ├─ EliteRobotique.h / .cpp
│ ├─ core/EliteTypes.h
│ ├─ comm/EliteEspNow.h / .cpp
│ ├─ motor/EliteMotorL298N.h / .cpp
│ ├─ io/EliteLED.h / .cpp
│ ├─ io/EliteButton.h / .cpp
│ └─ sensors/
│ ├─ EliteUltrasonic.h / .cpp
│ └─ EliteDHT11.h / .cpp
│
└─ examples/
├─ 01_Remote_EspNow_Joystick
├─ 02_Robot_L298N_EspNow
├─ 03_Robot_Ultrasonic_Stop
└─ 04_DHT11_Read
