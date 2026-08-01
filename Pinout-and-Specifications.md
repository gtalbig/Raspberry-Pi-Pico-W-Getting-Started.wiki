# Pinout and Specifications

[Home](Home) › Pinout and Specifications

A quick-reference page for the technical details you'll return to while building — specifications, the full pinout, safe electrical limits, and the modules you'll import.

![Key specs at a glance: 133 MHz clock, 264 KB SRAM, 2 MB flash, 26 GPIO pins, and 2.4 GHz Wi-Fi plus Bluetooth](https://github.com/gtalbig/Raspberry-Pi-Pico-W-Getting-Started/blob/main/specs-strip.png)

## On This Page
## On This Page
- [Board Specifications](#board-specifications)
- [Pinout Diagram](#pinout-diagram)
- [Pin Categories](#pin-categories)
- [Key Pins](#key-pins)
- [Electrical Limits](#electrical-limits)
- [MicroPython Modules](#micropython-modules)

---

## Board Specifications

| Specification | Value |
|---------------|-------|
| **Microcontroller** | RP2040 (dual-core Arm Cortex-M0+) |
| **Clock speed** | 133 MHz |
| **SRAM** | 264 KB |
| **Flash storage** | 2 MB (onboard) |
| **Wireless** | 2.4 GHz Wi-Fi 802.11n + Bluetooth 5.2 |
| **Wireless chip** | Infineon CYW43439 |
| **GPIO pins** | 26 exposed (of 40 on the header) |
| **Analog inputs (ADC)** | 3 (12-bit) |
| **Interfaces** | 2 × UART, 2 × SPI, 2 × I²C, 16 × PWM |
| **Operating voltage** | 3.3 V logic |
| **Input voltage (VSYS)** | 1.8 – 5.5 V |
| **Dimensions** | 51 × 21 mm |

---

## Pinout Diagram

![Labelled pinout of the Raspberry Pi Pico W showing the top rows of the pin header, colour-coded by function](https://github.com/gtalbig/Raspberry-Pi-Pico-W-Getting-Started/blob/main/Raspberry_pi_pico_w_pinout.png)

*Figure 1. Pico W pin header (top rows shown). Colours indicate pin function — see the [pin categories](#pin-categories) table below.*

---

## Pin Categories

The pinout above is colour-coded. Each physical pin's main type is shown by its colour:

| Colour | Pin type | Examples |
|--------|----------|----------|
| 🟢 **Green** | GPIO — general-purpose digital I/O | GP0–GP28 |
| 🟢 **Dark green** | ADC — analog input | GP26–GP28 (ADC0–2) · ADC_VREF · AGND |
| 🔴 **Red** | Power | VBUS · VSYS |
| 🩷 **Pink** | Power / system control | 3V3(OUT) · 3V3_EN · RUN |
| ⚫ **Black** | Ground | GND |


## Key Pins

The pins you'll reach for most often:

| Pin | Physical # | Use |
|-----|:----------:|-----|
| **3V3** | 36 | 3.3 V regulated output for sensors |
| **VSYS** | 39 | Main system power input (1.8–5.5 V) |
| **VBUS** | 40 | 5 V from the USB connection |
| **GND** | multiple | Common ground (several along both edges) |
| **GP0 / GP1** | 1 / 2 | Default UART0 TX / RX |
| **GP26 / GP27 / GP28** | 31 / 32 / 34 | Analog inputs (ADC) |
| **"LED"** | *(internal)* | Onboard LED — addressed by name, not number |

---

## Electrical Limits

> [!CAUTION]
> Exceeding these values can permanently damage the board. When in doubt, stay well inside them.

| Limit | Value |
|-------|-------|
| GPIO logic level | **3.3 V** (⚠️ not 5 V tolerant) |
| Max current **per** GPIO pin | ~12 mA |
| Recommended total GPIO current | ≤ 50 mA combined |
| VSYS input range | 1.8 – 5.5 V |
| 3V3 output | 3.3 V (limited current — not for motors) |

![Voltage safe-range gauge: VSYS input is safe from 1.8 to 5.5 volts, above 5.5 volts risks damage, and GPIO logic runs at 3.3 volts and is not 5 volt tolerant](https://raw.githubusercontent.com/gtalbig/Raspberry-Pi-Pico-W-Getting-Started/main/images/voltage-range.png)

---

## MicroPython Modules

| Import | Used for | First appears in |
|--------|----------|------------------|
| `machine` | Pins, ADC, PWM, buses | [[Blinking the Onboard LED]] |
| `time` | Delays and timing | [[Blinking the Onboard LED]] |
| `network` | Wi-Fi connection | [[Connecting to Wi-Fi]] |
| `urequests` | Fetching and sending web data | Beyond this guide |

---

**Related:** [[Meet the Pico W]] · [[Connecting to Wi-Fi]] · [Download the one-page PDF reference](https://github.com/gtalbig/Raspberry-Pi-Pico-W-Getting-Started/raw/main/files/Pico-W-Quick-Reference.pdf)