# BLE passenger estimation
## Purpose
The goal is to use a raspberry pi pico 2w and its bluetooth module to check how
many bluetooth devices are nearby. This information will be used to estimate how
many people are nearby and derived from this, how full an MRT carriage is.

## Project-Structure
```bash
├── freeRTOS_basics
│   └── "freeRTOS code, not used for project"
├── micropython
│   └── ble_scanner.py
├── MQTT_and_display
│   └── "MQTT server and visualization of data on a laptop"
└── README.md
```