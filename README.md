# Smart Sunflower: Hybrid Dual-Axis Solar Tracking & Monitoring System

An automated dual-axis solar tracker that follows the sun throughout the day and reports its performance to a live web dashboard. It combines an astronomical sun-position algorithm with LDR-based light feedback, runs on an ESP32, and streams data to Firebase.

**Result:** about **39% net energy gain** over a fixed panel in testing, with the motors' own energy consumption already subtracted.

[Live Demo](https://drive.google.com/drive/folders/1gQQ8Sg6I3bYgopBDXj6zy13k6zwJLi_1?usp=sharing)

---

## The Problem

Fixed solar panels cannot follow the sun's movement, so they lose a large share of the energy available during the day. This matters most for institutions that rely on large-scale solar installations.

## Our Solution

Smart Sunflower orients a PV panel on two axes (azimuth and elevation) to keep it facing the sun. A web dashboard gives real-time monitoring, remote manual control, and system logs.

---

## Key Features

- **Dual-axis tracking:** azimuth (rotation) and elevation (tilt)
- **Hybrid control logic:** NOAA sun-position algorithm combined with LDR feedback
- **Sleep strategy:** the system moves only at set intervals to limit motor energy use
- **Real-time monitoring:** live data sent to Firebase and shown on the dashboard
- **Remote manual control:** override the automatic mode from the web interface

---

## How It Works

The panel orientation is adjusted mechanically **every 12 minutes** during daylight.

1. The sun's azimuth is calculated with the NOAA solar position algorithm.
2. Four LDRs measure light intensity in real time.
3. The ESP32 processes both inputs and decides the optimal orientation.
4. The servo motors adjust azimuth and elevation to follow the sun.
5. Data is sent to Firebase and displayed on the dashboard.

---

## Hardware

- ESP32 microcontroller
- 4x LDR light sensors
- Servo motors (azimuth and elevation)
- Solar panel (PV module)
- Power system: battery, charge controller, voltage regulator
- Accelerometer and magnetometer for orientation sensing

## Software Stack

- Embedded C++ (Arduino framework on ESP32)
- NOAA solar position algorithm
- Firebase (real-time data)
- Web dashboard (HTML / CSS / JavaScript)

---

## Dashboard

The web dashboard has four pages:

| Page | Purpose |
|---|---|
| **Dashboard** | Live monitoring of PV output and system status |
| **Analytics** | Energy output charts and performance trends |
| **Controls** | Manual control of azimuth and elevation, Auto/Manual mode |
| **System Logs** | Event and status history |

