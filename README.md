<div align="center">

![NPK 7-in-1 Soil Sensor Banner](docs/images/banner.png)

# 🌱 NPK 7-in-1 Soil Sensor (Arduino + RS485 Modbus RTU)

### Smart-Agriculture Multi-Parameter Soil Telemetry: Moisture, Temperature, EC, pH, Nitrogen (N), Phosphorus (P) & Potassium (K)

[![Arduino](https://img.shields.io/badge/Platform-Arduino%20Uno-00979D?style=for-the-badge&logo=arduino&logoColor=white)](https://www.arduino.cc/)
[![Protocol](https://img.shields.io/badge/Protocol-RS485%20Modbus%20RTU-F59E0B?style=for-the-badge)](#)
[![Baud](https://img.shields.io/badge/Baud%20Rate-4800%20bps-6366F1?style=for-the-badge)](#)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-10B981?style=for-the-badge)](LICENSE)

[Overview](#-overview) • [Flowchart](#-modbus-rtu-communication-flow) • [Wiring](#-wiring--pinout) • [Modbus Registers](#-modbus-rtu-query-frames) • [Quick Start](#-installation--usage) • [Author](#-author--license)

</div>

---

## 🎯 Overview

This smart-agriculture project interfaces an **Arduino Uno** with a waterproof **7-in-1 RS485 Soil Sensor** over **Modbus RTU (4800 baud)** to monitor 7 key soil health metrics in real time:

1. **Soil Moisture (`%`)**
2. **Soil Temperature (`°C`)**
3. **Electrical Conductivity — EC (`µS/cm`)**
4. **Soil pH (`pH`)**
5. **Nitrogen — N (`mg/kg`)**
6. **Phosphorus — P (`mg/kg`)**
7. **Potassium — K (`mg/kg`)**

---

## 🗺️ Modbus RTU Communication Flow

```mermaid
flowchart LR
    UNO["🔵 Arduino Uno<br/>(NPK_7_in_1.ino • 4800 baud)"] -->|"DE/RE HIGH (TX)<br/>8-Byte Modbus Frame"| RS["⚡ MAX485 RS485<br/>Transceiver"]
    RS -->|"Differential A / B"| PROBE["🌱 7-in-1 Soil Probe<br/>(Slave ID 0x01)"]
    PROBE -->|"Register Response"| RS
    RS -->|"DE/RE LOW (RX)<br/>SoftwareSerial D2/D3"| UNO
    UNO -->|"Formatted Telemetry"| MON["💻 Serial Monitor<br/>Moisture • Temp • EC • pH • N • P • K"]
```

---

## 🔌 Wiring & Pinout

![Circuit Diagram](aa.png)

### Arduino Uno ↔ MAX485 RS485 Module (Matches `NPK_7_in_1.ino`)

| Arduino Uno Pin | MAX485 Module Pin | Purpose |
|---|---|---|
| **D2** | **RO** (Receiver Out) | `SoftwareSerial` RX |
| **D3** | **DI** (Driver In) | `SoftwareSerial` TX |
| **D6** | **DE** (Driver Enable) | Transmit enable (`#define DE 6`) |
| **D7** | **RE** (Receiver Enable) | Receive enable (`#define RE 7`) |
| **5V / GND** | **VCC / GND** | Module power *(connect sensor A→A, B→B, plus external 5–12 V power per sensor rating)* |

---

## 📡 Modbus RTU Query Frames (`4800 8N1`, Slave `0x01`)

| Parameter | Register | Modbus RTU Frame (Hex) | Scale / Unit |
|---|---|---|---|
| **Moisture** | `0x0000` | `01 03 00 00 00 01 84 0A` | `× 0.1 %` |
| **Temperature** | `0x0001` | `01 03 00 01 00 01 D5 CA` | `× 0.1 °C` |
| **Conductivity (EC)** | `0x0002` | `01 03 00 02 00 01 25 CA` | `µS/cm` |
| **pH** | `0x0003` | `01 03 00 03 00 01 74 0A` | `× 0.1 pH` |
| **Nitrogen (N)** | `0x0004` | `01 03 00 04 00 01 C5 CB` | `mg/kg` |
| **Phosphorus (P)** | `0x0005` | `01 03 00 05 00 01 94 0B` | `mg/kg` |
| **Potassium (K)** | `0x0006` | `01 03 00 06 00 01 64 0B` | `mg/kg` |

---

## 🚀 Installation & Usage

1. Wire the Arduino Uno, MAX485 transceiver, and 7-in-1 soil probe according to the diagram and table above.
2. Open `NPK_7_in_1.ino` in the **Arduino IDE** and upload it to your **Arduino Uno**.
3. Open **Serial Monitor** at **`4800` baud** to view live soil readings.

### Troubleshooting
- **Readings all `0` or `255`**: Swap RS485 `A` and `B` wires and verify common `GND` between sensor power and Arduino.
- **Garbled text in Serial Monitor**: Make sure Serial Monitor baud rate is set to **`4800`** (matching `Serial.begin(4800)`).

---

## 👤 Author & License

- **Author**: **Dr. Mohammed Salameh** — GitHub [@momar82](https://github.com/momar82) · 📧 `m.omar82@gmail.com`
- **License**: Released under the [GNU General Public License v3.0 (GPL-3.0)](LICENSE).
