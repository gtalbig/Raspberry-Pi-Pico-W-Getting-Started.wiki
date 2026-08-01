# Connecting to Wi-Fi

[Home](Home) › Connecting to Wi-Fi

Connect the Pico W to a **2.4 GHz Wi-Fi network** and confirm the connection by printing the board's IP address. This is what unlocks the "W" in Pico W.

![Wi-Fi connection sequence: activate the Wi-Fi radio, send the network name and password, wait while the board connects, then print the assigned IP address](https://github.com/gtalbig/Raspberry-Pi-Pico-W-Getting-Started/blob/main/images/wifi-flow.png)

*Figure 1. What the connection code does, step by step.*

## On This Page
- [Before You Begin](#before-you-begin)
- [Steps](#steps)
- [Result](#result)
- [Take It Further](#take-it-further)

---

## Before You Begin

Make sure you have:

- [ ] Completed [[Blinking the Onboard LED]]
- [ ] The name (**SSID**) and **password** of your Wi-Fi network
- [ ] A network on the **2.4 GHz** band

> [!WARNING]
> The Pico W connects to **2.4 GHz networks only**. If your router advertises separate 2.4 GHz and 5 GHz names, use the 2.4 GHz one.

---

## Steps

1. In Thonny, open a **new file** (click the **New** icon).

    <img width="128" height="128" alt="image" src="https://github.com/user-attachments/assets/e5c66685-f381-40f4-8616-f216491dbd54" />

2. **Type the program**, replacing the two placeholder values with your own network details:

    ```python
       import network
       from time import sleep

       wlan = network.WLAN(network.STA_IF)
       wlan.active(True)
       wlan.connect("YOUR_NETWORK_NAME", "YOUR_PASSWORD")

       while not wlan.isconnected():
           print("Connecting...")
           sleep(0.5)

       print("Connected. IP address:", wlan.ifconfig()[0])
    ```

3. Save the file to the board (any name is fine for testing).

    <img width="600" height="107" alt="image" src="https://github.com/user-attachments/assets/9cfdd75d-1a12-410d-83fa-fb628cd73886" />

4. Click **Run** (**F5**).

    <img width="600" height="107" alt="image" src="https://github.com/user-attachments/assets/d7566ff1-1978-44f0-85ca-37a1c6829163" />

5. Watch the **Shell** panel while the board connects.

> [!TIP]
> A ready-made version is available as [`wifi_connect.py`](https://github.com/gtalbig/Raspberry-Pi-Pico-W-Getting-Started/blob/main/files/wifi_connect.py).

---

## Result

After a few "Waiting for connection…" lines, the Shell prints the board's address on your network:

```text
Waiting for connection...
Waiting for connection...
Connected to YOUR_NETWORK_NAME
Network configuration: (X.X.X.X)
```
<img width="1024" height="300" alt="image" src="https://github.com/user-attachments/assets/33b69ede-d0e0-4bc7-8656-4b2a758490a0" />

The Pico W is now on your Wi-Fi network and ready for internet-connected projects.

> [!CAUTION]
> For real projects, avoid hard-coding your password directly in `main.py`. Keep credentials in a separate file so they are not shared by accident when you share code.

---

## Take It Further

Combine this with the previous program: once `wlan.isconnected()` becomes true, flash the onboard LED three times. The board then gives a visible "I'm online" signal with no computer attached — the foundation of a standalone IoT device.

---

**Continue:** [[Pinout and Specifications]] · [[Blinking the Onboard LED]] · [[Meet the Pico W]]