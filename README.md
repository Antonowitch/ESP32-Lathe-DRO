# ESP32 Lathe DRO – Digital Readout for up to 4 Axes

**English** | [Deutsch](README.de.md)

A digital readout (DRO) for the lathe, built around an **ESP32 DevKit V1**. It reads up to four
linear scales (glass scales or magnetic tape) and shows the positions on **any touch device** –
phone or tablet – through a web page served by the ESP32's own Wi-Fi access point. No app, no
internet connection, no display hardware needed.

![Finished DRO in its case at the lathe](images/dro_case_closed.jpg)

🎥 **Video (German, English subtitles):** [https://www.youtube.com/watch?v=9dQxbsSbBd4](https://www.youtube.com/watch?v=9dQxbsSbBd4)

🛠️ **Building and printing the case (German):** [https://www.youtube.com/watch?v=JSoUT4cyio0](https://www.youtube.com/watch?v=JSoUT4cyio0)

📺 Channel: [Anton CNC on YouTube](https://www.youtube.com/@boessi)

Firmware version: **v1.0**

---

## Contents

- [Features](#features)
- [What's in this repository](#whats-in-this-repository)
- [Hardware](#hardware)
- [Wiring](#wiring)
- [What can I connect?](#what-can-i-connect)
- [Flashing the firmware (no Arduino IDE needed)](#flashing-the-firmware-no-arduino-ide-needed)
- [First start](#first-start)
- [Operation](#operation)
- [How it works](#how-it-works)
- [Building the firmware yourself](#building-the-firmware-yourself)
- [Testing for lost steps](#testing-for-lost-steps)
- [License and disclaimer](#license-and-disclaimer)

---

## Features

- **2, 3 or 4 axes** (X, Z, U, W), selectable in the settings
- **Hardware counting:** the ESP32's pulse counter (PCNT) decodes the A/B quadrature signals in
  silicon, 4× evaluation of every edge – no lost steps from busy software, 0 % CPU load for counting
- Default **200 pulses/mm (5 µm scales)**, presets for 1 µm, any custom value per axis
- **10 tools (T1–T10)** with their own offsets; T1 is the master/reference tool
- **ABS / INC per axis** – e.g. Z in chain-dimension mode while X stays absolute
- **Radius / diameter** mode for the cross slide
- **Compound slide helper** for taper and thread turning (angle → ΔX / ΔZ)
- **mm or inch** display
- **SAVE** stores offsets, active tool and scale positions permanently (NVS flash)
- **Connection indicator:** green/red dot, "CONNECTION LOST" banner, warning tone
- Responsive web UI for phones (portrait) and iPads; can be installed as a home-screen app

> The long-press buttons (SAVE, settings gear, 2X/3X/4X, axis direction) are made for touch
> screens. Use a phone or tablet – a mouse cannot do the long press.

![Web interface on an iPad (landscape) with three axes](images/webui_ipad.png)

*Main display: iPad in landscape. Below: the same interface on a phone.*

<p align="center">
  <img src="images/webui_portrait.png" alt="Web interface on a phone, portrait" width="16%">
  <img src="images/webui_landscape.png" alt="Web interface on a phone, landscape" width="80%">
</p>


---

## What's in this repository

| Folder | Content |
|---|---|
| [`firmware/ESP32_Lathe_DRO/`](firmware/ESP32_Lathe_DRO/) | Arduino source code (`.ino`) |
| [`firmware/bin/`](firmware/bin/) | Ready-to-flash binaries (see [Flashing](#flashing-the-firmware-no-arduino-ide-needed)) |
| [`hardware/kicad/`](hardware/kicad/) | **Recommended PCB** – KiCad 10 project and [schematic as PDF](hardware/kicad/DRO_schematic.pdf) |
| [`hardware/kicad/fabrication/`](hardware/kicad/fabrication/) | Gerber, BOM and pick-and-place files for JLCPCB, [ordering notes](hardware/kicad/fabrication/ORDERING.md) |
| [`hardware/fusion-legacy/`](hardware/fusion-legacy/) | First PCB version from Fusion – **without pull-up resistors and without the on/off switch terminal**, see its [README](hardware/fusion-legacy/README.md) |
| [`case/`](case/) | Case: Fusion design [`DRO_Gehaeuse.f3d`](case/DRO_Gehaeuse.f3d) (housing, lid, aluminium plate, PCB model, CAM setup), case and lid for SolidCraft [`DroGehaeuse.sc`](case/DroGehaeuse.sc), 3D-print files (STL and 3MF) and the aluminium plate for the Sub-D connectors (DXF, STEP, STL) |
| [`docs/diagram/`](docs/diagram/) | System diagram (Excalidraw source and SVG) |
| [`images/`](images/) | Photos and renderings |

---

## Hardware

![KiCad PCB with ESP32, on/off switch and a test cable](images/pcb_kicad_top.jpg)

### Parts

- **PCB** from [`hardware/kicad/`](hardware/kicad/), 130 × 80 mm, 2 layers. JLCPCB can assemble the
  SMD parts on the bottom side (U1, U2, R1–R8, C1, C2); everything else is through-hole and easy to
  solder by hand. Details and part numbers: [ORDERING.md](hardware/kicad/fabrication/ORDERING.md).
- **ESP32 DevKit V1, 30 pins** (ESP32-WROOM-32). The antenna points outward over the board edge.
  ⚠️ The DevKit V1 exists with 30, 36 and 38 pins. The PCB fits **only the 30-pin version**
  (15 pins per side, 25.4 mm row spacing) – on the 36- and 38-pin boards the GPIOs are in other
  positions. Count the pins before you buy.
- **Linear scales** with 5 V TTL quadrature output (A/B), e.g. glass scales or magnetic tape
  readers, up to four.
- **5 V power supply** with a **5.5 × 2.1 mm barrel plug, center positive** (≥ 2 A recommended) and an **on/off switch** for the case.
  I use a Mean Well GST18A05-P1J (5 V, 3 A). The PCB has a DC-005 barrel jack for 5.5 × 2.1 mm plugs; 5.5 × 2.5 mm plugs are too loose on it.
- **Sub-D 9 (DB9) panel connectors** for the scales, cables to the JST-XH sockets on the PCB.
- **Case:** [`case/Gehaeuse.stl`](case/Gehaeuse.stl) and [`case/Deckel.stl`](case/Deckel.stl)
  (also as 3MF); the lid without text is [`case/Deckel_ohne_Schrift.stl`](case/Deckel_ohne_Schrift.stl) (also as 3MF).
  The editable Fusion design is [`case/DRO_Gehaeuse.f3d`](case/DRO_Gehaeuse.f3d);
  [`case/DRO_Gehaeuse_Deckel.f3d`](case/DRO_Gehaeuse_Deckel.f3d) contains only case and lid (no PCB model, no CAM setup); the text on the lid can be suppressed in the timeline.
  For [SolidCraft](https://github.com/tangency-labs/solidcraft), case and lid are available as [`case/DroGehaeuse.sc`](case/DroGehaeuse.sc), with history and parameters ([picture](#case-in-solidcraft-and-fusion)).
  How the case is built and printed: [video](https://www.youtube.com/watch?v=JSoUT4cyio0).
- **Aluminium plate** that holds the Sub-D connectors, 135.6 × 14.8 × 2.45 mm in the model:
  [`case/Alublech.dxf`](case/Alublech.dxf) as a 2D outline for cutting (seen from outside), plus [`Alublech.step`](case/Alublech.step) and
  [`Alublech.stl`](case/Alublech.stl).

#### Parts list

| Part | Qty | Type / value | LCSC |
|---|---|---|---|
| PCB | 1 | KiCad Gerber, 130 × 80 mm, 2 layers | – |
| R1–R8 | 8 | 10 kΩ 1 % 0805 (assembled by JLCPCB) | C17414 |
| C1, C2 | 2 | 100 nF X7R 0805 (assembled by JLCPCB) | C49678 |
| U1, U2 | 2 | SN74LVC14ADR, SOIC-14 (assembled by JLCPCB) | C133541 |
| U3 | 1 | ESP32 DevKit V1, **30 pins** (ESP32-WROOM-32) | – |
| – | 2 | Female header 1 × 15, 2.54 mm pitch (for U3, recommended) | – |
| J1, J2, J3, J5 | 4 | JST B5B-XH-A, 5 pins | C157991 |
| – | up to 4 | JST-XH housing XHP-5 + crimp contacts SXH-001T-P0.6 (cable to the Sub-D connector) | – |
| J4 | 1 | DC-005 barrel jack for 5.5 × 2.1 mm plugs (e.g. XKB DC-005-5A-2.0) | C381116 |
| J6, J7 | 2 | Screw terminal, 3 pins, 5.08 mm (TE 282837-3) | C589616 |
| J8, J9 | 2 | Screw terminal, 4 pins, 5.08 mm (TE 282837-4) | C5172818 |
| J10 | 1 | Screw terminal, 2 pins, 5.08 mm (TE 282837-2) | C592976 |
| – | 1 | On/off switch for the case (at J10; without a switch fit a wire bridge) | – |
| – | up to 4 | Sub-D 9 (DB9) panel connector for the scales | – |
| – | 1 | Power supply 5 V, ≥ 2 A, 5.5 × 2.1 mm barrel plug, center positive (e.g. Mean Well GST18A05-P1J) | – |
| – | 1 | 3D-printed case and lid ([`case/`](case/)) | – |
| – | 8 | M3 × 8 screw for the PCB (or M2 screw with threaded insert and washer) | – |
| – | 1 | Aluminium plate holding the Sub-D connectors, 135.6 × 14.8 × 2.45 mm ([`case/Alublech.dxf`](case/Alublech.dxf)) | – |

JLCPCB assembles R, C and U1/U2 on the bottom side; you solder everything else yourself.
Ordering at JLCPCB and upload hints: [ORDERING.md](hardware/kicad/fabrication/ORDERING.md).

![Case open with PCB and connectors](images/dro_case_open.jpg)

### Mounting the PCB in the case

The PCB (3.3 mm holes) sits on eight standoffs in the case. The holes in the standoffs are 2.5 mm
wide and 7 mm deep.

- **Simple:** Drive M3 screws (e.g. M3 × 8) straight into the plastic and secure them with a little glue.
- **Better:** Use M2 heat-set threaded inserts, so you can remove and refit the PCB as often as you like.
  Common inserts (3.6 mm outer diameter) need a 3.2 mm hole. The standoffs are 6 mm in diameter,
  which leaves a 1.4 mm wall. Either drill the holes out or change them in the CAD model: dimension `d22` in
  Fusion ([`case/DRO_Gehaeuse_Deckel.f3d`](case/DRO_Gehaeuse_Deckel.f3d)), parameter `traeger_loch_d` in
  SolidCraft ([`case/DroGehaeuse.sc`](case/DroGehaeuse.sc)).
  Use washers under the M2 screws.

### Case in SolidCraft and Fusion

![The case in SolidCraft (left) and in Fusion (right)](images/case_solidcraft_fusion.png)

The same case in SolidCraft (left) and in Fusion (right). The SolidCraft file is a rebuild with identical
dimensions, but it contains no PCB, aluminium plate or CAM setup.

### The PCB in short

- **J1 / J2 / J3 / J5** (JST-XH, 5 pins): scale inputs X / Z / U / W
- **R1–R8** (10 kΩ to +5 V): pull-ups on every A/B line, so an unplugged input does not float
  and produce phantom counts
- **U1, U2** (SN74LVC14A): Schmitt-trigger inverters at 3.3 V with 5 V tolerant inputs – they turn
  slow, noisy edges into clean square waves and shift 5 V down to 3.3 V for the ESP32. The
  inversion does no harm because both tracks are inverted alike.
- **J4** barrel jack 5 V → **J10** on/off switch → +5 V → ESP32 VIN
- **J6–J9** screw terminals: spare GPIOs, +5 V, +3.3 V and GND for future extensions

![PCB bottom with the SMD parts assembled by JLCPCB](images/pcb_kicad_bottom.jpg)

<p align="center">
  <img src="images/pcb_3d_top.jpg" alt="KiCad 3D view, top" width="49%">
  <img src="images/pcb_3d_bottom.jpg" alt="KiCad 3D view, bottom" width="49%">
</p>

[![Schematic](images/schematic.svg)](hardware/kicad/DRO_schematic.pdf)

*Schematic – click for the PDF.*

---

## Wiring

### Scale → Sub-D 9 (as wired in the case)

| Sub-D pin | Signal |
|---|---|
| 2 | GND |
| 4 | GND (shield) |
| 6 | Channel A |
| 7 | +5 V supply for the scale |
| 8 | Channel B |

Pinouts of scales differ between manufacturers – **always check your scale's datasheet** and
measure before connecting. Swapping A and B only inverts the counting direction (which can also be
changed in the settings).

![Sub-D sockets in the case](images/dro_subd_sockets.jpg)

### Sub-D → JST-XH on the PCB

| JST pin | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Signal | B | GND | +5 V | GND | A |

The same wiring for all four sockets (J1, J2, J3, J5). The D-sub numbers are mirrored on the solder
side – most sockets have them embossed next to the solder cups.

![Wiring JST-XH to D-sub 9: pin 1 → 8, 2 → 2, 3 → 7, 4 → 4, 5 → 6](images/wiring_jst_subd_en.svg)

![Wiring of a Sub-D socket](images/dro_wiring_subd.jpg)

### Axes → ESP32 inputs

| Axis | Socket | Channel A | Channel B |
|---|---|---|---|
| X | J1 | GPIO 32 | GPIO 33 |
| Z | J2 | GPIO 25 | GPIO 26 |
| U | J3 | GPIO 27 | GPIO 14 |
| W | J5 | GPIO 19 | GPIO 18 |

### Spare terminals

| Terminal | Pins |
|---|---|
| J6 | GPIO 23, GND, +5 V |
| J7 | GPIO 4, GPIO 17, GPIO 5 |
| J8 | +3.3 V, GND, GPIO 21, GPIO 22 |
| J9 | +5 V, +3.3 V, GND, GND |
| J10 | on/off switch (between barrel jack and +5 V) |

Pins are listed starting with pin 1. **Note for boards made from the Gerber files up to December 2026:**
the silkscreen labels for pins 2 and 3 of J7 are swapped. Pin 2 is GPIO 17 (TX2) and pin 3 is GPIO 5,
even though the silkscreen shows it the other way round. The current Gerber files are corrected.

---

## What can I connect?

Each axis takes a scale or encoder with two square-wave signals A and B shifted by 90°, powered from
5 V.

- Behind every socket sits an SN74LVC14A Schmitt trigger at 3.3 V. It detects high at 2.0 V at the
  latest and low below 0.6 V at the earliest, and its inputs tolerate up to 5.5 V
  ([TI datasheet](https://www.ti.com/lit/ds/symlink/sn74lvc14a.pdf), sections 6.3 and 6.7).
- The board powers the encoder with **5 V** (Sub-D pin 7). Encoders that need at least 8 V will not
  run on it.
- **Board V1** (first version from Fusion, [`hardware/fusion-legacy/`](hardware/fusion-legacy/)) has
  no pull-up resistors. **Board V2** (KiCad, [`hardware/kicad/`](hardware/kicad/)) has 10 kΩ to +5 V
  on every A/B line (R1–R8).
- Only A and B are used. A **reference or index pulse** (Z, R, reference mark on a glass scale) is
  ignored: leave that wire unconnected, insulate its end and set the zero point on the display by hand.

### Which output works?

| Encoder output | without pull-up (board V1) | with 10 kΩ pull-up (board V2) | Fix if it does not work |
|---|---|---|---|
| TTL / push-pull, 5 V (e.g. glass scale, magnetic tape reader) | ✅ | ✅ | – |
| NPN open collector (powered from 5 V) | ❌ no high level, counts unreliably | ✅ | V1: 10 kΩ inside the Sub-D plug from pin 6 and from pin 8 to pin 7 (+5 V), see [Pull-ups for board V1](#pull-ups-for-board-v1) |
| 5 V line driver / RS422 (A+, A−, B+, B−) | ✅ A+ and B+ only | ✅ A+ and B+ only | for long cables or noise: AM26C32 differential receiver with 120 Ω, see [RS422](#rs422-a-a-b-b) |
| PNP output (powered from 5 V) | ❌ no low level | ❌ the pull-up keeps the input high all the time | V1: 10 kΩ from pin 6 and from pin 8 to pin 2 (GND). V2: use an encoder with NPN or TTL output |
| HTL or anything that needs 8–24 V (voltage output, push-pull, line driver) | ❌ | ❌ | use an encoder with 5 V TTL or NPN output. Powered from 8–24 V the output **destroys** U1/U2 |
| 1 Vpp sine (analogue) | ❌ | ❌ | put an interpolation unit with TTL output in front |

![TTL/push-pull output on the DRO board](images/input_push_pull_en.svg)

### Tested and checked devices

| Device | Output | V1 | V2 | Status |
|---|---|---|---|---|
| [SINO KA35 glass scale, 5 µm](https://de.aliexpress.com/item/1005008273962334.html) | TTL 5 V, Sub-D 9 | ✅ | ✅ | tested on both boards |
| [HYMSEANN MSR5000 magnetic tape reader, 5 µm](https://de.aliexpress.com/item/1005002970111637.html) | TTL 5 V, Sub-D 9 (pin 9 = R, not used) | ✅ | ✅ | tested on both boards |
| [Fictory rotary encoder 600 PPR](https://www.amazon.de/dp/B08H185VTT) (label: E38S6G5-600B-G24N) | NPN open collector, 5–24 V | ⚠️ | ✅ | tested on V2 (480 pulses/mm, 5 mm leadscrew); V1 only with pull-ups, from the datasheet |
| [Cloweit ZSP3806](https://de.aliexpress.com/item/1005001779290691.html), variant "NPN collector" (code letter C) | NPN open collector | ⚠️ | ✅ | from the datasheet |
| Cloweit ZSP3806, variant "5V DIRVE" (code letter L) | 5 V line driver, 8 wires | ✅ | ✅ | from the datasheet |
| Cloweit ZSP3806, variants "8-24V …" (code letters E, F, T) | output swings up to the supply voltage | ❌ | ❌ | not suitable |

The tested glass scale and magnetic tape reader had the same Sub-D pinout as the DRO (see
[Wiring](#wiring)) and plugged straight in.

> [!WARNING]
> **Always check the pinout before connecting**, even for a device listed here. The pinout can
> differ between manufacturers and versions. Swapping +5 V and GND can destroy the encoder or the
> board.

### Connecting a rotary encoder

<p align="center">
  <img src="images/rotary_encoder_600ppr.jpg" alt="Tested 600 PPR rotary encoder, type E38S6G5-600B-G24N, NPN, 5–24 V" width="35%">
</p>

Rotary encoders usually come with loose wires. The DRO socket needs a Sub-D 9 plug:

| Wire (Fictory, Cloweit) | Signal | Sub-D pin |
|---|---|---|
| red | +5 V | 7 |
| black | GND | 2 |
| green | A | 6 |
| white | B | 8 |
| shield, if present | shield | 4 |
| yellow (Z), with 8 wires also brown, grey, orange (A−, B−, Z−) | not used | leave unconnected, insulate the end |

In the settings (hold **⚙** for 0.8 s), under "Linear Scale Resolutions", set the axis to
**Custom…**, enter the pulses per mm and save with **SAVE RESOLUTIONS**:

**pulses/mm = 4 × PPR ÷ leadscrew pitch in mm**

Example from the test: 600 PPR on a leadscrew with 5 mm pitch gives 4 × 600 ÷ 5 = 480. One revolution
then reads 5 mm. Unlike a scale on the carriage, an encoder on the leadscrew does not see the leadscrew's backlash.

### Pull-ups for board V1

![NPN open-collector output on the DRO board](images/input_open_collector_en.svg)

An open collector only pulls the line to GND. The high level comes from a resistor to +5 V. Board V2
already has these resistors (R1–R8). For board V1 solder one 10 kΩ resistor inside the Sub-D plug
from pin 6 (A) and one from pin 8 (B) to pin 7 (+5 V).

### RS422: A+, A−, B+, B−

A− carries the same signal as A+, only inverted. An RS422 receiver evaluates the difference A+ minus
A−. Noise that couples into the twisted pair hits both wires equally and cancels out in the
subtraction, and so does a ground offset between encoder and display. That is why RS422 encoders
cope with long cables, even next to motors and VFDs.

The DRO board has no differential receiver. There are two ways:

1. **Simple:** A+ to Sub-D pin 6, B+ to pin 8. Leave A− and B− unconnected: do not connect them
   anywhere, **not even to GND** (that would short a driver output), and insulate the bare ends so
   they touch nothing. A typical 5 V line driver delivers at least 2.5 V high
   and at most 0.5 V low even under load (AM26LS31,
   [TI datasheet](https://www.ti.com/lit/ds/symlink/am26ls31.pdf), section 5.5). That is enough for
   the 74LVC14 thresholds. The noise immunity of RS422 is lost, so this only suits short cables that
   are not routed next to motors or VFDs.
2. **Proper:** a differential receiver such as the AM26C32 (four channels, 5 V,
   [TI datasheet](https://www.ti.com/lit/ds/symlink/am26c32.pdf)) with 120 Ω between A+ and A− and
   between B+ and B−, for example as a small adapter board between encoder and Sub-D socket.

Both ways work on board V1 and V2: line driver and receiver drive the line high and low themselves,
the V2 pull-ups do no harm. Neither way has been tested on the DRO yet.

![RS422 encoder on the DRO board: simple and with a differential receiver](images/input_rs422_en.svg)

---

## Flashing the firmware (no Arduino IDE needed)

You need a Windows PC, a USB cable (data, not charge-only) and the ESP32 DevKit.

### 1. Download the tools

- **Flash Download Tool** from Espressif:
  [espressif.com → Support → Download → Other Tools → "Flash Download Tools"](https://www.espressif.com/en/support/download/other-tools)
  ([user guide](https://docs.espressif.com/projects/esp-test-tools/en/latest/esp32/production_stage/tools/flash_download_tool.html)).
  Unzip it and start `flash_download_tool_*.exe` – no installation needed.
- **USB driver**, if Windows shows no COM port for the board. Look at the small chip next to the
  USB socket:
  - CP2102 / CP210x → [Silicon Labs CP210x VCP driver](https://www.silabs.com/developer-tools/usb-to-uart-bridge-vcp-drivers)
  - CH340 → [WCH CH341SER driver](https://www.wch.cn/downloads/CH341SER_EXE.html)
- **The firmware:** [`firmware/bin/ESP32_Lathe_DRO_v1.0_merged.bin`](firmware/bin/ESP32_Lathe_DRO_v1.0_merged.bin)
  (on GitHub: open the file, then "Download raw file").

### 2. Flash

1. **Disconnect the 5 V power supply** of the DRO and connect the ESP32 to the PC by USB.
   In the Device Manager, note the COM port (e.g. COM3).
2. Start the Flash Download Tool. In the first dialog choose
   **ChipType: ESP32, WorkMode: Develop, LoadMode: UART** → OK.
3. Set everything as in the picture below:
   1. First line of the **SPIDownload** tab: tick the box, select
      `ESP32_Lathe_DRO_v1.0_merged.bin` with "…" and enter the address **`0x0`**.
      All other lines stay unticked.
   2. **SPI SPEED: 40MHz, SPI MODE: DIO**, leave "DoNotChgBin" ticked.
   3. Select the **COM port**, **BAUD: 921600** (if it fails: 115200).
   4. For the very first flash, click **ERASE** once and wait for "FINISH". This clears the whole
      flash, including previously saved settings.
   5. Click **START** and wait until the panel shows **"FINISH"**.
4. Press **EN** on the ESP32 (or unplug and replug USB) to restart it. Done.

![Flash Download Tool settings](images/flash_tool_settings.png)

<details>
<summary>Alternative: four single files instead of the merged file</summary>

| File | Address |
|---|---|
| `bootloader.bin` | `0x1000` |
| `partitions.bin` | `0x8000` |
| `boot_app0.bin` | `0xe000` |
| `ESP32_Lathe_DRO_v1.0_app.bin` | `0x10000` |

</details>

<details>
<summary>Alternative for Linux / macOS: esptool</summary>

```
pip install esptool
esptool.py --chip esp32 --port /dev/ttyUSB0 write_flash 0x0 ESP32_Lathe_DRO_v1.0_merged.bin
```

</details>

---

## First start

1. Switch the DRO on and connect your phone or tablet to the Wi-Fi network
   **`AntonCNC_ESP32-DRO`**, password **`12345678`**.
   It is a good idea to change the password: it is set in the source code (`password` near the
   top of the `.ino`), so this requires building the firmware yourself.
2. Open **http://192.168.4.1** in Chrome (Android) or Safari (iPad). Portrait orientation works
   best on phones.
3. Install it as an app: browser menu → **"Add to Home screen" / "Install app"**. Then start the
   DRO from the new icon – it opens full-screen without browser bars.
4. Keep the screen awake: set the display timeout to the maximum (or Android developer options →
   "Stay awake" while charging). Optional: Android "App pinning" or iPadOS "Guided Access".
5. Open the settings (**press and hold the gear ⚙ for 0.8 s**) and set
   the number of axes, the counting direction of each axis and the scale resolution.

---

## Operation

| Action | How |
|---|---|
| Select tool | Tap **T1 … T10** in the bottom bar. T1 is the reference tool: in ABS mode all other tools are stored relative to T1 – touch off T1 again after a reboot. |
| Zero an axis | Red **Z** next to the axis → confirm with **YES** (only for the active tool) |
| Enter a value | Orange **I** → numpad (with +/-) → **SET** |
| ABS / INC | Tap the **axis letter**: green = ABS, yellow = INC, per axis |
| Radius / diameter | **R / D** on the X row – D shows the diameter (×2) |
| Compound slide helper | **∠** on the U row – angle, raw U, resulting ΔX/ΔZ and combined X/Z. Not saved (resets on reload). |
| Save | Press and hold **SAVE** for about 1 s until the tone – stores offsets, active tool, ABS/INC state and the scale positions |
| Settings | Press and hold **⚙** for 0.8 s: mm/inch, number of axes (hold 1 s), axis direction (hold 0.8 s), scale resolution (5 µm / 1 µm / custom, **SAVE RESOLUTIONS**) |
| Connection lost | Red dot and banner "CONNECTION LOST" → tap the banner to reload. There is intentionally no silent auto-reconnect. |

---

## How it works

![System diagram](docs/diagram/ESP32_Dual_Core_Diagramm.svg)

- **Why an ESP32?** A 5 µm scale gives 200 counts per mm – at 50 mm/s that is 10,000 counts per
  second per axis. An Arduino Uno has only two interrupt pins (eight would be needed) and no Wi-Fi;
  an ESP8266 has one core and no hardware counter. The ESP32 has **hardware pulse counters (PCNT)**
  and **two cores**.
- **Core 1** runs the math: it reads the counters, applies tool offsets, diameter mode etc. and
  writes the positions into shared memory, protected by a mutex.
- **Core 0** runs the Wi-Fi access point, the web server and the WebSocket that sends the positions
  to the browser (max. 20 Hz, only on change, plus a heartbeat every second for the connection
  indicator).
- The PCNT counters are 16 bit. At ±30,000 counts (= 150 mm at 5 µm) a high-priority interrupt
  moves the count into a 32-bit total – the range is practically unlimited.
- A hardware glitch filter ignores pulses shorter than 1.25 µs.
- Scale resolution, direction, unit and number of axes are stored in NVS flash.

The diagram source can be opened and edited on [excalidraw.com](https://excalidraw.com)
([`docs/diagram/ESP32_Dual_Core_Diagramm.excalidraw`](docs/diagram/ESP32_Dual_Core_Diagramm.excalidraw)).

---

## Building the firmware yourself

Use **exactly these versions** – the Arduino IDE (2.x) is fine:

| Component | Version |
|---|---|
| Board package **esp32 by Espressif Systems** | **2.0.14** – do **not** use 3.x: it removes the legacy PCNT driver used here and makes AsyncTCP unstable |
| [AsyncTCP](https://github.com/dvarrel/AsyncTCP) | 1.1.4 |
| [ESPAsyncWebServer](https://github.com/lacamera/ESPAsyncWebServer) | 3.1.0 |

Board: **ESP32 Dev Module**, flash 4 MB, partition scheme "Default 4MB with spiffs".
Open [`firmware/ESP32_Lathe_DRO/ESP32_Lathe_DRO.ino`](firmware/ESP32_Lathe_DRO/ESP32_Lathe_DRO.ino),
compile and upload. The header of the `.ino` contains the full technical documentation.

---

## Testing for lost steps

Move the axis against a fixed stop or a dial indicator and zero it. Then crank the axis quickly more
than 200 mm away (this triggers a counter overflow at 150 mm) and back to the same stop. The
display must show 0.00 again.

---

## License and disclaimer

- Firmware (`firmware/`): [MIT License](LICENSE)
- Hardware, case, diagram and images (`hardware/`, `case/`, `docs/`, `images/`):
  [CC BY-SA 4.0](LICENSE-hardware)

This project is provided "as is", without any warranty. The author is not liable for any damage,
malfunction or other consequences of its use. It is meant for hobby and experimental use on machine
tools – observe proper safety precautions, and verify wiring, signal levels and machine operation
yourself at all times.

Made by **Anton CNC** – [YouTube](https://www.youtube.com/@boessi)
