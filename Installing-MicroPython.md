# Installing MicroPython

[Home](Home) › Installing MicroPython

Install the **MicroPython firmware** onto a new Pico W so it can run Python programs. You do this once per board.

![The flashing flow at a glance: hold BOOTSEL and plug in USB, the board mounts as the RPI-RP2 drive, Thonny installs MicroPython, and the board reboots into MicroPython](https://github.com/gtalbig/Raspberry-Pi-Pico-W-Getting-Started/blob/main/images/install-flow.png)

*Figure 1. The four stages of flashing MicroPython. The detailed steps are below.*

## On This Page
- [Before You Begin](#before-you-begin)
- [Steps](#steps)
- [Result](#result)
- [Verify It Worked](#verify-it-worked)

---

## Before You Begin

Make sure you have:

- [ ] A Raspberry Pi Pico W board
- [ ] A **micro-USB data cable** (some cheap cables are charge-only — these will not work)
- [ ] A computer running Windows, macOS, or Linux
- [ ] **[Thonny](https://thonny.org)** installed — the free editor used to flash the firmware
- [ ] Read: [[Working with MicroPython]]

> [!IMPORTANT]
> If the board is not detected in a later step, the cable is the most likely cause. Swap to a known data cable before troubleshooting anything else.

---

## Steps

1. **Unplug** the Pico W from your computer.

2. **Press and hold** the **BOOTSEL** button on the board — see *Figure 1* on [[Meet the Pico W]].

3. While still holding BOOTSEL, **plug the board into USB**. It mounts as a USB drive named **`RPI-RP2`**. Release the button.

    <img src="https://github.com/gtalbig/Raspberry-Pi-Pico-W-Getting-Started/blob/main/images/screenshot-rpi-rp2-drive.webp" alt="Screenshot: the RPI-RP2 drive appearing in the file manager" width="520">

    *Figure 2. The board appears as an RPI-RP2 drive.*

4. **Open Thonny's interpreter settings** via **Tools → Options → Interpreter**. Choose **Raspberry Pi Pico / MicroPython** as the interpreter, then click **Install or update firmware**.

    <img src="https://github.com/gtalbig/Raspberry-Pi-Pico-W-Getting-Started/blob/main/images/screenshot-thonny-menu.webp" alt="Screenshot: Thonny's Interpreter options tab with the firmware install link" width="520">

    *Figure 3. The Interpreter tab in Thonny's options, with the firmware install link.*

5. In the dialog, select **Raspberry Pi Pico W** as the variant, then click **Install**. Wait for the progress bar to finish.

    <img src="https://github.com/gtalbig/Raspberry-Pi-Pico-W-Getting-Started/blob/main/images/screenshot-install-dialog.webp" alt="Screenshot: the Install MicroPython dialog with the Pico W variant selected" width="520">

    *Figure 4. Selecting the Pico W variant, then installing.*

6. When Thonny reports it is done, the board **reboots automatically** into MicroPython.

> [!TIP]
> Thonny downloads the correct firmware for you — there is no need to hunt for a `.uf2` file manually.

---

## Result

The `RPI-RP2` drive disappears and Thonny's **Shell** panel shows a MicroPython prompt:

```text
MicroPython v1.x.x on ...; Raspberry Pi Pico W with RP2040
Type "help()" for more information.
>>>
```

The board now runs MicroPython and is ready for its first program.

![Screenshot: the Thonny Shell showing the MicroPython prompt](https://github.com/gtalbig/Raspberry-Pi-Pico-W-Getting-Started/blob/main/images/screenshot-shell-prompt.webp)

*Figure 5. The MicroPython prompt in Thonny's Shell after a successful install.*

---

## Verify It Worked

Type this at the `>>>` prompt and press Enter:

```python
print("Hello from the Pico W")
```

If the board echoes `Hello from the Pico W` back into the Shell, the firmware is installed correctly.

---

**Continue:** [[Blinking the Onboard LED]] · [[Working with MicroPython]] · [[Pinout and Specifications]]