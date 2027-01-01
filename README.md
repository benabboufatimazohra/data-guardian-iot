<p align="center">
  <img src="docs/banner.svg" alt="DataGuardian: cloud-free monitoring for server rooms" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-app-3C83F6?logo=flutter&logoColor=white&labelColor=101722" alt="Flutter app">
  <img src="https://img.shields.io/badge/ESP8266-firmware-F97316?logo=espressif&logoColor=white&labelColor=101722" alt="ESP8266 firmware">
  <img src="https://img.shields.io/badge/SQLite-local%20storage-38BDF8?logo=sqlite&logoColor=white&labelColor=101722" alt="SQLite local storage">
  <img src="https://img.shields.io/badge/Android-supported-10B981?logo=android&logoColor=white&labelColor=101722" alt="Android supported">
</p>

## 🛡️ What is DataGuardian?

A server room can overheat or flood while nobody is there. DataGuardian watches it with a small ESP8266 board that measures **temperature**, **humidity** and **water leaks**, and a Flutter app that shows the readings and sends alerts.

The board also calculates a **risk score** and says in words what caused it. Everything runs on the local Wi-Fi network: no cloud and no subscription.

## 📸 Screenshots

| Dashboard | Alerts | Alert history | Export |
|:---:|:---:|:---:|:---:|
| <img src="docs/screenshots/dashboard.png" width="200" alt="Dashboard screen"> | <img src="docs/screenshots/alerts.jpg" width="200" alt="Alerts screen"> | <img src="docs/screenshots/history.jpg" width="200" alt="Alert history screen"> | <img src="docs/screenshots/export.png" width="200" alt="Export screen"> |

## ✨ Features

| | Feature | Details |
|:---:|---|---|
| 📊 | **Live dashboard** | New readings every 2 seconds, with the connection status |
| 🧠 | **Explained risk score** | A score from 0 to 1, with the reasons behind it |
| 🔔 | **Phone notifications** | At most one per minute for each type of alert |
| ✅ | **Self-resolving alerts** | An alert closes when the reading returns to normal |
| 🕒 | **Alert history** | Last 24 hours, 7 days or 30 days |
| 📄 | **Excel and PDF reports** | Created on the phone and ready to share |
| 👥 | **Two roles** | Admins manage users and devices; managers (`responsable`) are assigned a device |

## 🏗️ Architecture

```mermaid
flowchart TB
    subgraph HW["🔌 Sensors"]
        DHT["DHT11<br/>temperature + humidity"]
        WATER["Water sensor<br/>leak: yes / no"]
    end

    subgraph ESP["📡 ESP8266 firmware"]
        XAI["Risk engine<br/>last 5 readings, score, reason"]
        API["Web server<br/>port 80, JSON"]
    end

    subgraph APP["📱 Flutter app"]
        POLL["EspService<br/>asks for data every 2 s"]
        DASH["Live dashboard"]
        ALERT["AlertService<br/>checks the limits"]
        NOTIF["Phone notifications"]
        DB[("SQLite<br/>users, devices, alerts")]
        HIST["Alerts + history"]
        EXPORT["Excel / PDF reports"]
    end

    DHT --> XAI
    WATER --> XAI
    XAI --> API
    API -->|"Wi-Fi: GET /data"| POLL
    POLL --> DASH
    POLL --> ALERT
    ALERT --> NOTIF
    ALERT --> DB
    DB --> HIST
    DB --> EXPORT

    classDef sensor fill:#F97316,stroke:#C2570C,color:#101722
    classDef board fill:#3C83F6,stroke:#1D5FD0,color:#101722
    classDef app fill:#1A2332,stroke:#38BDF8,color:#F1F5F9
    classDef danger fill:#EF4444,stroke:#B91C1C,color:#101722
    classDef data fill:#10B981,stroke:#0B815A,color:#101722

    class DHT,WATER sensor
    class XAI,API board
    class POLL,DASH,HIST app
    class ALERT,NOTIF danger
    class DB,EXPORT data

    style HW fill:#101722,stroke:#F97316,color:#F1F5F9
    style ESP fill:#101722,stroke:#3C83F6,color:#F1F5F9
    style APP fill:#101722,stroke:#38BDF8,color:#F1F5F9
    linkStyle default stroke:#94A3B8,stroke-width:2px
```

🟠 sensors · 🔵 ESP8266 · ⚫ app · 🔴 alerts · 🟢 storage and reports

Live readings are only displayed. The app saves alerts, not every measurement.

<details>
<summary><b>Code layout</b></summary>

| Path | Role |
|---|---|
| `datagard.ino` | ESP8266 firmware: sensors, risk score, web server |
| `lib/config/` | Board address and polling interval |
| `lib/services/` | Polling, alerts, notifications, login, export |
| `lib/database/` | SQLite tables and queries |
| `lib/models/` | Data classes |
| `lib/screens/` | The app's 8 screens |
| `lib/theme/` | Colors, text styles and spacing |
| `lib/widgets/` | Shared interface components |

</details>

## 🧠 How the risk score works

The ESP8266 keeps the last 5 readings and combines four factors:

| Factor | Weight | What it looks at |
|---|:---:|---|
| 🌡️ Temperature | **40%** | How far it is above 32 °C |
| 💧 Humidity | **20%** | Air that is too dry or too humid |
| 🚨 Water | **20%** | Whether a leak is detected |
| 📈 Trend | **20%** | How fast the temperature is rising |

| Score | Level |
|:---:|---|
| below 0.40 | 🟢 `ok` |
| 0.40 to 0.69 | 🟠 `warning` |
| 0.70 and above | 🔴 `critique` (critical) |

The score is a weighted formula, not a trained model, so every result can be traced back to its causes. The board writes its explanations in French.

### Alert limits

The board and the app each check the readings against their own limits. The app's limits trigger the notifications.

| Measurement | ESP8266 | App |
|---|:---:|:---:|
| Temperature: warning | 32 °C | 30 °C |
| Temperature: critical | 38 °C | 35 °C |
| Humidity: too low | 20% | 20% |
| Humidity: too high | 80% | 80% |
| Water leak | detected | detected |

## 🔌 Hardware and wiring

| Part | ESP8266 pin | Role |
|---|:---:|---|
| ESP8266 (NodeMCU) | – | Reads the sensors and serves the data |
| DHT11 | **D4** (GPIO2) | Temperature and humidity |
| Water sensor | **D5** (GPIO14) | Leak detection, digital output |

<p align="center">
  <img src="docs/hardware.jpg" width="260" alt="The real circuit: ESP8266, DHT11 and water sensor on a breadboard">
</p>

### Board addresses

| Request | Answer |
|---|---|
| `GET /` | Simple web page with the current state |
| `GET /data` | Readings, alerts and risk score (JSON) |
| `GET /xai` | Risk score and explanation only (JSON) |
| `GET /health` | Checks that the board is responding |

## 🚀 Getting started

**You need:** the hardware above, the Arduino IDE, Flutter with Dart 3.11.1 or newer, and an Android phone on the same Wi-Fi network as the board.

Clone the project:

```bash
git clone https://github.com/benabboufatimazohra/data-guardian-iot.git
cd data-guardian-iot
```

### 1. Flash the ESP8266

1. In the Arduino IDE, install the **ESP8266** boards and these libraries: **DHT sensor library**, **Adafruit Unified Sensor** and **ArduinoJson 6.x**.
2. Copy `secrets.example.h` to `secrets.h` and enter your Wi-Fi name and password. Git ignores `secrets.h`, so it stays on your computer.
3. Open `datagard.ino`, choose **NodeMCU 1.0** and upload.
4. Open the Serial Monitor at **115200** baud and note the IP address.

### 2. Run the app

```bash
flutter pub get
flutter run
```

Sign in with the demo account, then enter the board's address on the dashboard, for example `http://192.168.1.104`.

| Email | Password |
|---|---|
| `admin@dataguardian.com` | `Admin@1234` |

> [!WARNING]
> This is a student project. The demo password is public and the board sends its data over plain HTTP without a login, so use it only on a network you trust.

## 📚 Learn more

- 📘 [Project report (PDF, in French)](RAPPORT/Rapport-PFA.pdf)
- 🏗️ [Detailed architecture (in French)](readmefile/ARCHITECTURE.md): some values, such as the polling interval, are older than the code
