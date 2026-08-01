# Working with MicroPython

[Home](Home) › Working with MicroPython

**MicroPython** is a compact version of the Python programming language, rebuilt to run on microcontrollers like the Pico W. You write ordinary-looking Python; it runs directly on the chip, controlling pins, timers, and the wireless module.

## On This Page
- [Why MicroPython](#why-micropython)
- [The Two Special Files](#the-two-special-files)
- [From Keystroke to Hardware](#from-keystroke-to-hardware)
- [MicroPython vs. C/C++](#micropython-vs-cc)
- [The main.py Rule](#the-mainpy-rule)
- [A One-Line Example](#a-one-line-example)

---

## Why MicroPython

Standard Python needs a full computer and operating system. MicroPython strips the language down so the essentials fit in the Pico W's limited memory, then adds hardware-specific modules — most importantly **`machine`**, which gives your code direct control of pins, buses, and the onboard LED.

You typically write and test code with a free editor called **Thonny**, which talks to the board over USB and gives you a live prompt (the **REPL**) for trying commands one line at a time. Because MicroPython is interpreted, there is no long compile step: change a line, press run, and see the effect almost instantly.

---

## The Two Special Files

Two filenames have reserved meaning on the board:

| File | When it runs |
|------|--------------|
| **`boot.py`** | First, immediately at power-on — used for one-time setup |
| **`main.py`** | Right after `boot.py` — this is where your program lives |

Everything else is an ordinary module you import when you need it.

---

## From Keystroke to Hardware

From writing a line to seeing a result:

![How code runs: you type Python in Thonny, it is sent over USB to the board, MicroPython on the RP2040 interprets it, the chip acts on pins and Wi-Fi, and the result is printed back to Thonny's REPL](https://raw.githubusercontent.com/gtalbig/Raspberry-Pi-Pico-W-Getting-Started/main/images/code-flow.png)

---

## MicroPython vs. C/C++

The Pico W accepts two main languages. This guide uses MicroPython.

| Aspect | MicroPython | C / C++ |
|--------|:-----------:|:-------:|
| Ease of learning | ⭐⭐⭐⭐⭐ | ⭐⭐ |
| Setup effort | Low | Higher |
| Run speed | Good | Fastest |
| Feedback loop | Instant (interpreted) | Compile, then flash |
| Best for | Prototypes and IoT | Performance-critical work |

---

## The main.py Rule

**Save your main program as `main.py`.** The board automatically runs a file with that exact name at start-up. Name it anything else and your program will not run on its own once the board is unplugged from your computer — a small detail that causes a lot of confusion the first time.

---

## A One-Line Example

Turning the onboard LED on is a single, readable line of MicroPython:

```python
from machine import Pin
Pin("LED", Pin.OUT).on()   # onboard LED on
```

The `machine` module reaches straight into the hardware, and `"LED"` names the onboard light. You will run a complete blinking version of this in [[Blinking the Onboard LED]].

---

**Continue:** [[Installing MicroPython]] — put MicroPython on the board · [[Meet the Pico W]] · [[Pinout and Specifications]]