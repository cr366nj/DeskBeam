# DeskBeam

**A smart desk lamp with adjustable lighting, ambient light sensing, and built-in USB charging.**

[Overview](#overview) · [Features](#features) · [Hardware](#hardware) · [Design](#design) · [Prototypes](#prototypes) · [Authors](#authors)

## Overview

DeskBeam is a compact, energy-efficient desk lamp built for modern workspaces. Users adjust brightness and color temperature through a touch interface, while an ambient light sensor tunes the output as daylight changes. An integrated USB hub keeps devices powered and reduces cable clutter.

## Features

- **Touch control** for brightness and color temperature
- **Automatic adjustment** based on ambient light
- **Multi-port USB charging** built into the lamp
- **Compact, energy-efficient design**

## Project Status

| Milestone | Status |
|---|---|
| Proof of concept | Complete |
| 3D render | Complete |
| Component selection | Complete |
| Schematic | Complete |
| PCB design | Complete |

## Repository Structure

| Directory | Contents |
|---|---|
| [`hardware/`](./hardware) | Schematics and PCB design |
| [`firmware/`](./firmware) | Embedded firmware |
| [`docs/`](./docs) | Documentation and datasheets |

## Hardware

| Function | Part (datasheet) |
|---|---|
| Microcontroller | [ESP32-WROOM-32E](https://documentation.espressif.com/esp32-wroom-32e_esp32-wroom-32ue_datasheet_en.pdf) |
| Ambient light sensing | [VEML7700 Ambient Light Sensor](https://www.vishay.com/docs/84286/veml7700.pdf) |
| Temperature and humidity sensing | [AHT40 Temperature & Humidity Sensor](https://www.scribd.com/document/889704953/AHT40-datasheet-May-2024) |
| Motion detection | [EKMC1603112 Motion Sensor](https://industrial.panasonic.com/cdbs/www-data/pdf/EWA0000/bltn_eng_ekmc160711_ast-ind-247328.pdf) |
| Real-time clock | [DS3231MZ - RTC](https://www.analog.com/media/en/technical-documentation/data-sheets/ds3231m.pdf) |
| Touch input | [AT42QT1070 - Capacitive Touch Controller](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-9596-AT42-QTouch-BSW-AT42QT1070_Datasheet.pdf) |
| Step-down voltage regulator | [TPS62A02](https://www.ti.com/lit/ds/symlink/tps62a02a.pdf?HQS=TI-null-null-alldatasheets-df-pf-SEP-wwe&ts=1797479410385&ref_url=https%253A%252F%252Fwww.alldatasheet.com%252F) |
| LED driver | [AL8861 LED driver](https://www.diodes.com/assets/Datasheets/AL8861.pdf) |

<details>
<summary>Proof-of-concept components</summary>

- ESP32-S3 DevKitC-1 Development Board
- VEML7700 Ambient Light Sensor Breakout Board
- AHT20/AHT21 Temperature & Humidity Sensor Breakout Board
- DS3231 RTC Module (ZS-042, AT24C32)
- TTP223 Capacitive Touch Sensor Module
- PIR Motion Sensor Module
- HiLetgo ILI9341 2.8-inch SPI TFT Display Module
- 24V-to-5V DC-DC Voltage Regulator Module
- RGB LED Module
- Active Buzzer Module

</details>

## Design

### 3D Render

<img src="https://github.com/user-attachments/assets/9e9f8fb7-fd69-41b9-9bb5-6a6e76c84700" alt="DeskBeam prototype 3D render" width="700">

### Schematic

<img src="https://github.com/user-attachments/assets/113a78ae-ca1b-4ded-bcfe-3e7e91bb1821" alt="DeskBeam schematic" width="100%">

### PCB Layout

<img src="https://github.com/user-attachments/assets/30be4d88-0b9e-4105-a21a-a2723760c468" alt="DeskBeam PCB layout" width="100%">

## Prototypes

<details>
<summary>Proof-of-concept photos</summary>

<table>
  <tr>
    <td width="25%"><img src="https://github.com/user-attachments/assets/f388346f-d811-400e-adfe-f7151ab21a58" alt="Proof of concept, photo 1" width="100%"></td>
    <td width="25%"><img src="https://github.com/user-attachments/assets/303cc7da-1bf4-4dc9-80bd-b7915699f433" alt="Proof of concept, photo 2" width="100%"></td>
    <td width="25%"><img src="https://github.com/user-attachments/assets/3fb6691f-a595-439b-8b66-afd6977d90fa" alt="Proof of concept, photo 3" width="100%"></td>
    <td width="25%"><img src="https://github.com/user-attachments/assets/72b669da-24e3-4558-8a13-c359f30b28d9" alt="Proof of concept, photo 4" width="100%"></td>
  </tr>
  <tr>
    <td width="25%"><img src="https://github.com/user-attachments/assets/e58798b7-0268-4880-ade4-39a92977300e" alt="Proof of concept, photo 5" width="100%"></td>
    <td width="25%"><img src="https://github.com/user-attachments/assets/e02886e7-16ac-4f83-8656-9d8548dd2dc1" alt="Proof of concept, photo 6" width="100%"></td>
    <td width="25%"><img src="https://github.com/user-attachments/assets/168c4aef-a481-4dc5-93b2-f46a7a19a7d7" alt="Proof of concept, photo 7" width="100%"></td>
    <td width="25%"><img src="https://github.com/user-attachments/assets/f100e0b9-4c7f-4a8a-81b3-c3cb900f5fa4" alt="Proof of concept, photo 8" width="100%"></td>
  </tr>
</table>

</details>

<details>
<summary>Proof-of-concept schematic</summary>

<img src="https://github.com/user-attachments/assets/040d20d2-d688-49b7-899c-ad7592536067" alt="Proof-of-concept schematic" width="100%">

</details>

## Authors

- Bryan Carpio-Bonilla
- Christian Reyes
- Gustavo Gonzalez
