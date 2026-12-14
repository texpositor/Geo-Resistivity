# GeoRes: ESP32 Geophysics Resistivity Instrument & Android Controller

An open-hardware and open-source geophysics electrical resistivity meter designed for subsurface electrical resistivity imaging (ERT/soundings). The system consists of an **ESP32 microcontroller firmware** controlling high-voltage relay switching and high-precision ADCs, and a modern **Jetpack Compose Android application** for instrument control, real-time apparent resistivity computation, pseudosection plotting, and data logging.

---

## System Architecture Overview

```
[ Android App ]  <-- Bluetooth SPP ("GeoRes") -->  [ ESP32 Firmware ]
(Jetpack Compose)                                    ├── Relay Matrix (CH1-8, PWR, CNG)
 ├── Auto-Connect & Auto-Reconnect                   ├── ADS1115 Differential ADC (Voltage)
 ├── High-Voltage Red Safety Warning                 ├── INA228 Precision Monitor (Current)
 ├── Apparent Resistivity Calculation (ρa)           └── RLS Stabilization Detector
 └── Pseudosection Plot & MediaStore Logging
```

---

## 1. ESP32 Firmware (`ESP32/`)

The firmware is built with **PlatformIO** (C++/Arduino framework) for the ESP32. It manages non-blocking measurement state machines, differential voltage sampling, current monitoring, and multi-relay switching.

### 🔌 Hardware Components & Sensor Interface

* **ESP32 Microcontroller**: Controls relay switching, Bluetooth Classic SPP communication, and I2C sensors.
* **ADS1115 (16-bit Differential ADC)**: Measures differential voltage ($V_{MN}$) between potential electrodes $M$ and $N$ with microvolt resolution (`GAIN_FOUR` / $\pm 1.024\text{V}$ range).
* **INA228 (20-bit Precision Power Monitor)**: Measures current ($I$) injected into current electrodes $A$ and $B$ across a $1.0\,\Omega$ shunt resistor.
* **10-Relay Matrix**:
  * **CH1–CH8** (Relays 1–8): Multiplexes active electrode channels.
  * **RELAY_PWR** (Relay 9 / GPIO 4): Controls high-voltage power injection. Active HIGH.
  * **RELAY_CNG** (Relay 10 / GPIO 5): Reverses injection polarity to remove electrode polarization & self-potential (SP) bias.

### 📌 GPIO & Relay Pinout

| Relay Name | Pin Index | GPIO Pin | Active Logic | Description |
| :--- | :--- | :--- | :--- | :--- |
| **CH1** | 0 | `GPIO 32` | LOW = ON | Channel 1 Electrode Relay |
| **CH2** | 1 | `GPIO 33` | LOW = ON | Channel 2 Electrode Relay |
| **CH3** | 2 | `GPIO 25` | LOW = ON | Channel 3 Electrode Relay |
| **CH4** | 3 | `GPIO 26` | LOW = ON | Channel 4 Electrode Relay |
| **CH5** | 4 | `GPIO 27` | LOW = ON | Channel 5 Electrode Relay |
| **CH6** | 5 | `GPIO 14` | LOW = ON | Channel 6 Electrode Relay |
| **CH7** | 6 | `GPIO 15` | LOW = ON | Channel 7 Electrode Relay |
| **CH8** | 7 | `GPIO 2`  | LOW = ON | Channel 8 Electrode Relay |
| **RELAY_PWR** | 8 | `GPIO 4`  | HIGH = ON | High-Voltage Power Injection Relay |
| **RELAY_CNG** | 9 | `GPIO 5`  | HIGH = ON | Polarity Reversal Relay |

### 🔄 Dual-Polarity Measurement State Machine

To eliminate natural earth self-potential (SP) offsets and electrode polarization effects, every channel measurement runs a dual-phase cycle:
1. **FORWARD Phase**: `RELAY_CNG` OFF $\rightarrow$ `RELAY_PWR` ON. Voltage and current are sampled until stabilized, followed by multi-sample averaging (offsets 53ms to 97ms).
2. **REVERSE Phase**: `RELAY_PWR` OFF $\rightarrow$ `RELAY_CNG` ON $\rightarrow$ `RELAY_PWR` ON. Measurements are repeated with inverted injection polarity.
3. **Completion**: Relays turn off, and an `END` packet is transmitted to the Android app.

### 📈 Real-Time Voltage Stabilization (RLS)

Voltage stabilization is determined using a **Rolling Least Squares (RLS)** linear regression algorithm (`slope.cpp`). Voltage samples are taken every 1 second until the absolute rate of change ($\text{V/s}$) drops below the configured voltage window tolerance (default `0.002 V`).

### ⚡ Emergency Stop (`ALLOFF`) & Safety

Sending the `ALLOFF` command immediately:
* De-energizes all physical relay outputs (`RELAY_PWR`, `RELAY_CNG`, and `CH1-CH8`).
* Resets the measurement state machine to `IDLE` (`measCtx.phase = IDLE`).
* Resets cycle flags (`forwardDone = false`, `reverseDone = false`) to guarantee that the reverse measurement phase cannot re-energize high-voltage power.
* Emits hardware confirmation: `{"type":"END","msg":"Measurement cycle aborted by ALLOFF"}`.

### 📡 Bluetooth Command Protocol

Commands are ASCII strings sent via Bluetooth SPP or USB Serial (115200 baud):

| Command | Description | Example |
| :--- | :--- | :--- |
| `READ<ch>` | Starts dual-phase measurement on channel `<ch>` (1–8) | `READ1` |
| `ON<num>` | Manually turns ON relay `<num>` (1–10; 9 = PWR) | `ON9` |
| `OFF<num>` | Manually turns OFF relay `<num>` (1–10) | `OFF9` |
| `ALLOFF` | Emergency stop — turns OFF all relays & aborts cycle | `ALLOFF` |
| `JSON` | Requests instantaneous reading formatted in JSON | `JSON` |
| `SETTOL <v>`| Sets voltage stabilization window tolerance (V) | `SETTOL 0.002` |
| `STATUS` | Prints state of all 10 relays | `STATUS` |
| `HELP` | Prints command list | `HELP` |

### 🛠️ ESP32 Firmware Build & Upload

Using **PlatformIO**:
```bash
cd ESP32
pio run -e ResistivityMain --target upload
```

---

## 2. Android Controller Application (`Android/`)

The Android application is written in **Kotlin** using **Jetpack Compose**, **Material 3**, and **Coroutines / StateFlow**.

### ✨ Features

1. **Automatic Bluetooth Connection & Reconnection**:
   * Scans bonded Bluetooth devices and automatically connects to **`GeoRes`** upon launch.
   * Runs a background auto-reconnection loop every 3 seconds to silently re-establish connection if the ESP32 loses power or reboots.

2. **Emergency KILL Button with Hardware Confirmation**:
   * Replaces standard disconnect buttons with a prominent red **KILL** button.
   * Transmits `ALLOFF` to the ESP32 and holds the high-voltage warning state until the ESP32 emits hardware confirmation (`"Measurement cycle aborted by ALLOFF"` or `"All relays turned OFF"`).

3. **High-Voltage Visual Warning Signal**:
   * When `RELAY_PWR` is active (during channel `RUN` or manual PWR relay ON), the application background changes to dark warning red (`#8B0000`) and displays an active warning banner: **`⚡ HIGH VOLTAGE ACTIVE (RELAY PWR ON) ⚡`**.

4. **Real-Time Apparent Resistivity ($\rho_a$) Computation**:
   * Computes geometric factor $K$ and apparent resistivity $\rho_a$ ($\Omega\cdot\text{m}$) instantly upon receiving `DATA` packets:
     $$K = \pi \cdot \frac{(AB/2)^2 - (MN/2)^2}{MN}$$
     $$\rho_a = K \cdot \frac{V_{MN}}{I_{AB}}$$
   * Electrode spacing ($MN$, electrode interval $d$, offset) can be modified and saved via DataStore settings dialog.

5. **2D Pseudosection Plotting (`PlotScreen.kt`)**:
   * Renders apparent resistivity points ($\rho_a$ vs. half electrode spacing $AB/2$) on an interactive depth section plot.

6. **Automatic Document Logging**:
   * Logs raw JSON messages and measurement datasets to external storage (`/Documents/ResistivityData/res_data.json` & `res_log.json`) using the Android MediaStore API.

### 📱 Android Application Structure

```
app/src/main/java/me/speleologist/resistivity/
├── MainActivity.kt         # Entry Activity, Bluetooth permissions launcher & Navigation
├── MainViewModel.kt        # StateFlow UI state, Auto-connect loop & Apparent resistivity math
├── BluetoothService.kt     # RFCOMM Bluetooth SPP connection & non-blocking data loop
├── DashboardScreen.kt      # Material 3 UI: Channel chips, Live data, KILL button & Safety banner
├── PlotScreen.kt           # Apparent resistivity pseudosection plot screen
└── MeasurementData.kt      # Data models & kotlinx.serialization JSON structures
```

### 🛠️ Android Build & Installation

Requires **Android Studio (Ladybug / 2024.x or newer)** and **JDK 17+**:

```bash
cd Android
./gradlew app:assembleDebug
```

---

## 3. Hardware & Schematic (`KiCad/`)

The `KiCad/` directory contains complete KiCad project files (`ESP-Res.kicad_sch` & `ESP-Res.kicad_pcb`) for the instrument circuit board.

---

## 📜 License

Distributed under open-source software and hardware guidelines. See component license headers for third-party library details.
