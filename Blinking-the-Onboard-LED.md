# Blinking the Onboard LED

[Home](Home) › Blinking the Onboard LED

Write and run a short MicroPython program that flashes the **onboard LED** on and off once per second — the first sign the board is running code you wrote.

![Blink timing diagram: the LED is on for 0.5 seconds, then off for 0.5 seconds, repeating in a steady one-second cycle](https://github.com/gtalbig/Raspberry-Pi-Pico-W-Getting-Started/blob/main/images/blink-pattern.png)

*Figure 1. The blink pattern — on for half a second, off for half a second, repeating.*

## On This Page
- [Before You Begin](#before-you-begin)
- [Steps](#steps)
- [Result](#result)
- [Take It Further](#take-it-further)

---

## Before You Begin

Make sure you have:

- [ ] Completed [[Installing MicroPython]]
- [ ] The Pico W connected via USB
- [ ] Thonny open, with the MicroPython (Pico) interpreter selected

> [!WARNING]
> Use the name `"LED"` — **not** `Pin(25)`. On the Pico W the onboard LED is wired through the wireless chip, so `Pin(25)` does nothing. See *The Onboard LED* on [[Meet the Pico W]].

---

## Steps

1. In Thonny, open a **new file** (click the **New** icon).

    <img width="128" height="128" alt="image" src="https://github.com/user-attachments/assets/e5c66685-f381-40f4-8616-f216491dbd54" />

2. **Type the program** exactly as shown:

    ```python
       from machine import Pin
       import time

       led = Pin("LED", Pin.OUT)   # onboard LED

       while True:
           led.value(1)
           time.sleep(1)
           led.value(0)
           time.sleep(1)
    ```

3. Click **Save**, choose **Raspberry Pi Pico**, and name the file **`main.py`**.

    <img width="600" height="107" alt="image" src="https://github.com/user-attachments/assets/9cfdd75d-1a12-410d-83fa-fb628cd73886" />

4. Click the green **Run** button (or press **F5**).

    <img width="600" height="107" alt="image" src="https://github.com/user-attachments/assets/d7566ff1-1978-44f0-85ca-37a1c6829163" />

5. To stop the program, click the red **Stop** button.

> [!TIP]
> Prefer not to type it? Download [`blink.py`](https://github.com/gtalbig/Raspberry-Pi-Pico-W-Getting-Started/blob/main/files/blink.py) and save its contents as `main.py`.

---

## Result

The small green onboard LED blinks steadily — on for half a second, off for half a second — until you press **Stop**. Because you saved it as `main.py`, it will also run automatically whenever the board is powered, even without a computer attached.


https://github.com/user-attachments/assets/a6560a7c-8401-4259-b841-541bb4277812



---

## Take It Further

Change both sleep(1) values to sleep(0.1) and execute the code again. The LED will now flash approximately five times per second. This quick feedback loop—modifying a single value and instantly observing the hardware's response—is fundamental to physical computing.

---

**Continue:** [[Connecting to Wi-Fi]] · [[Installing MicroPython]] · [[Pinout and Specifications]]