[Русская версия](README.ru.md)
# Atorch B50 BLE to MQTT & Web Gateway (ESPHome / ESP32-S3)

Standalone **ESPHome** configuration for **ESP32-S3** that acts as a bidirectional Bluetooth Low Energy (BLE) gateway for the **Atorch B50** power meter (`B50_BLE`).

It exposes real-time measurements and device controls via a built-in **Web UI** (`web_server` v3) and **MQTT** with Home Assistant Auto-Discovery — without relying on external custom components or occupying ESPHome Bluetooth Proxy slots.

## Features
* **Full Telemetry:** Voltage (V), Current (A), Power (W), Temperature (°C), Energy (Wh), Capacity (mAh), and formatted Runtime (`dd hh:mm:ss`).
* **Smart Throttling:** Updates every 10–30s when idle to keep MQTT/HA databases clean, while immediately pushing sudden load changes (`delta` triggers).
* **Bidirectional Control (BLE Write):**
  * Reset Energy (`Wh`), Capacity (`mAh`), Runtime, or all counters sequentially.
  * Adjust display brightness and toggle the screen on/off remotely.
* **Connection Management:** Dedicated switch to disconnect the gateway so you can connect to the B50 from the official Android/Windows app anytime, plus Wi-Fi & BLE RSSI sensors.
* **Organized Web UI:** Entities are grouped and sorted into *Measurements*, *Connection*, *Counters*, and *Controls*.

## Protocol Notes (Atorch B50)
Unlike DC meters that use packet type `0x02`, the **Atorch B50 (`B50_BLE`)** advertises service UUID `0000ffe0-0000-1000-8000-00805f9b34fb` and streams 36-byte notifications on `0000ffe1-0000-1000-8000-00805f9b34fb` using **packet type `0x03`** (same layout as J7-C / UC96), with runtime encoded as separate `hours (2B)`, `minutes (1B)`, and `seconds (1B)` fields at bytes `23..26`.

## Quick Start
1. Copy `secrets.yaml.example` to `secrets.yaml` and fill in your Wi-Fi, MQTT broker, and B50 MAC address.
2. Compile and flash `atorch-b50-gateway.yaml` to an **ESP32-S3** using ESPHome (`esp-idf` framework).
3. Open `http://atorch-b50-gateway.local` in your browser or check **Settings → Devices & Services → MQTT** in Home Assistant.

> **Note:** The Atorch B50 supports only one active BLE connection at a time. Turn off the **BLE Connection** switch in the Web UI / HA whenever you want to pair the meter with your phone or PC.
