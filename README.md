<p align="center">
  <img src="./assets/readme-hero.svg" width="100%" alt="victims-under-avalanche — Project Banner" />
</p>

# Victims Under Avalanche — Detection Prototype

## Detailed Summary

Multi-module avalanche victim detection prototype pairing a **Wokwi/Arduino victim node** (`VICTIM/sketch.ino`, `diagram.json`), a **drone IMU module** (`IMU FOR DRONE/`), and **MATLAB signal processing** (`main.m`).

## Architecture / Flow Diagram

```mermaid
flowchart LR
  VIC["Victim Beacon (VICTIM/sketch.ino)"] --> DRONE["Drone IMU Module (IMU FOR DRONE/)"]
  DRONE --> MAT["MATLAB Processing (main.m)"]
  MAT --> LOC["Detection / Analysis Output"]
```

## Process Flow

```mermaid
flowchart TD
  A["1. Simulate victim node circuit via Wokwi (diagram.json / sketch.ino)"] --> B["2. Capture motion/IMU data on drone module"]
  B --> C["3. Run MATLAB script (main.m) to process telemetry"]
```

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Embedded / Sim** | C++ / Arduino (`sketch.ino`), Wokwi (`diagram.json`, `wokwi-project.txt`) |
| **Processing** | MATLAB (`main.m`) |
