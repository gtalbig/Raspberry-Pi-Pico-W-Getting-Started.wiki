# Meet the Pico W

[Home](Home) › Meet the Pico W

The **Raspberry Pi Pico W** is a low-cost microcontroller board built around the **RP2040** chip, with **2.4 GHz Wi-Fi and Bluetooth** on board. It is made for physical-computing projects — reading sensors, driving motors, blinking LEDs, and sending data over a network — and is programmed most often in **MicroPython** or C/C++.

## On This Page
- [What It Is](#what-it-is)
- [On the Board](#on-the-board)
- [How It Compares](#how-it-compares)
- [The Onboard LED](#the-onboard-led)
- [Powering It Safely](#powering-it-safely)
- [The Boot Sequence](#the-boot-sequence)
- [A Real Project](#a-real-project)

---

## What It Is

A **microcontroller** is a tiny, self-contained computer on a single chip. Unlike a Raspberry Pi single-board computer, it has no operating system and no display — it runs one program directly, in a tight loop, the moment it powers on.

The Pico W pairs the RP2040 microcontroller with the **Infineon CYW43439** wireless module. That pairing makes it a natural fit for **Internet-of-Things (IoT)** projects: a battery-friendly board that can sense the physical world and report results over Wi-Fi with no additional hardware.

Because it is inexpensive, well-documented, and programmable in an approachable language, the Pico W turns up everywhere from classrooms to commercial prototypes.

---

## On the Board

![Anatomy of the Pico W board, labelling the micro-USB port, wireless module, BOOTSEL button, GPIO pins, RP2040 chip, onboard LED, and castellated edge](https://github.com/gtalbig/Raspberry-Pi-Pico-W-Getting-Started/blob/main/raspberry_pi_pico_advanced_kit.jpg)

*Figure 1. Physical layout of the Raspberry Pi Pico. The Pico W shares this layout and adds an onboard 2.4 GHz Wi-Fi + Bluetooth module.*

| Component | Purpose |
|-----------|---------|
| **RP2040 MCU** | Dual-core 32-bit Arm Cortex-M0+, 264 KB SRAM, up to 133 MHz — runs your program |
| **2 MB Quad-SPI flash** | Stores the MicroPython firmware and your program files |
| **USB Micro-B port** | Power and data connection to your computer |
| **Boot selection (BOOTSEL) button** | Puts the board into firmware-flashing mode |
| **Programmable LED** | Built-in status light used in your first program |
| **Built-in temperature sensor** | 12-bit on-chip sensor you can read from your code |
| **Castellated edges** | SMT-friendly edges for soldering the board onto a carrier |
| **0.1″ spacing pads** | Breadboard-friendly pin spacing |

---

## How It Compares

Where the Pico W sits among common Raspberry Pi boards:

| Board | Category | Wireless | Runs an OS? | Typical use |
|-------|----------|:--------:|:-----------:|-------------|
| **Pico** | Microcontroller | ❌ | No | Simple physical computing |
| **Pico W** | Microcontroller | ✅ Wi-Fi + BT | No | Connected IoT projects |
| **Pico 2 W** | Microcontroller | ✅ Wi-Fi + BT | No | Faster IoT projects |
| **Raspberry Pi 5** | Single-board computer | ✅ Wi-Fi + BT | Yes (Linux) | Desktop-class computing |

> [!IMPORTANT]
> The Pico W is a **microcontroller**, not a mini-PC. If your project needs a screen, a keyboard, or an operating system, reach for a single-board computer instead.

---

## The Onboard LED

> [!WARNING]
> On the Pico W, the onboard LED is **not** on a fixed GPIO number. It is wired through the wireless chip, so in code you address it by the name `"LED"` — never `Pin(25)`, which is correct only on the non-wireless Pico. This single difference is the most common early mistake for anyone moving over from the original Pico.

You will use this LED in your first program, so it is worth remembering now: refer to it as `"LED"`, and it will work regardless of firmware version.

---

## Powering It Safely

**Match your power source to the pin.** Supply 3.3 V sensors from the **3V3** pin, and never feed more than 5.5 V into **VSYS**. The RP2040's GPIO pins use **3.3 V logic** and are *not* 5 V tolerant — a 5 V signal wired straight to a pin can permanently damage the board.

---

## The Boot Sequence

What happens, in order, each time the board receives power:

![Boot sequence: power applied, then a BOOTSEL check — if held, the board appears as an RPI-RP2 USB drive ready to flash; if not, the RP2040 loads firmware, runs main.py automatically, and loops until power is removed](https://github.com/gtalbig/Raspberry-Pi-Pico-W-Getting-Started/blob/main/boot-sequence.png)

---

## A Real Project

A **weather-station node** shows the board at its best. A temperature-and-humidity sensor connects to the GPIO pins, and the board runs from a USB battery. A short MicroPython program reads the sensor every minute and — over the onboard Wi-Fi — posts the readings to a web dashboard. No extra network hardware is required: sensing and connectivity live on the same board. It is exactly the kind of build the rest of this guide prepares you for.

<img width="750" height="500" alt="raspberry-pi-pico-w-weather-station-mobile-app" src="https://github.com/user-attachments/assets/51399b66-b117-454e-a2a5-fa6c34a93c98" />


---

**Continue:** [[Working with MicroPython]] — how your code actually runs · [[Installing MicroPython]] · [[Pinout and Specifications]]