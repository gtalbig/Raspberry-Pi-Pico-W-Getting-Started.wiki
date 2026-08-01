# Blinking the Onboard LED

[Home](Home) › Blinking the Onboard LED

Write and run a short MicroPython program that flashes the **onboard LED** on and off once per second — the first sign the board is running code you wrote.

![Blink timing diagram: the LED is on for 0.5 seconds, then off for 0.5 seconds, repeating in a steady one-second cycle](https://github.com/gtalbig/Raspberry-Pi-Pico-W-Getting-Started/blob/main/blink-pattern.png)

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

<img width="100" height="100" alt="image" src="https://github.com/user-attachments/assets/47ac13f7-71f7-41a2-ad54-ed3055c76672" />

2. **Type the program** exactly as shown:

```python
   from machine import Pin
   from time import sleep

   led = Pin("LED", Pin.OUT)   # onboard LED

   while True:
       led.value(1)
       time.sleep(1)
       led.value(0)
       time.sleep(1)
```

3. Click **Save**, choose **Raspberry Pi Pico**, and name the file **`main.py`**.

<img width="290" height="323" alt="image" src="https://github.com/user-attachments/assets/47d5b8f9-de8b-428d-bbb9-aeb834efee9a" />

4. Click the green **Run** button (or press **F5**).

<img width="323" height="290" alt="image" src="https://github.com/user-attachments/assets/ad264754-dbb7-408b-a079-c83b07450070" />

5. To stop the program, click the red **Stop** button.

> [!TIP]
> Prefer not to type it? Download [`blink.py`](https://github.com/gtalbig/Raspberry-Pi-Pico-W-Getting-Started/blob/main/blink.py) and save its contents as `main.py`.

---

## Result

The small green onboard LED blinks steadily — on for half a second, off for half a second — until you press **Stop**. Because you saved it as `main.py`, it will also run automatically whenever the board is powered, even without a computer attached.


https://github.com/user-attachments/assets/a6560a7c-8401-4259-b841-541bb4277812



---

## Take It Further

Change both `sleep(1)` values to `sleep(0.1)` and run again. The LED now flashes about five times per second. Adjusting a single number and watching the hardware respond is the core loop of physical computing.

---

**Continue:** [[Connecting to Wi-Fi]] · [[Installing MicroPython]] · [[Pinout and Specifications]]