# PCB V8 Assembly

The V8 PCB is the control board of one pedal. It carries no power circuit:
* **Servo supply:** The servo is supplied directly from the external [hardware brake resistor module](https://github.com/ChrGri/Diy_Hardware_BrakeResistor). The 36 V servo supply never passes through the PCB.
* **PCB supply:** The PCB is powered (5 V) and connected to the PC via the USB-C port of the ESP32-S3 mini.

| Mounted on the pedal (top) | Mounted on the pedal (side) |
| :---: | :---: |
| <img src="img/pcb_v8_mounted_top.jpg" width="100%"> | <img src="img/pcb_v8_mounted_side.jpg" width="100%"> |

Feel free to inspect these images whenever you are unsure. The silkscreen on the PCB also shows the orientation of the modules and the label of every screw terminal. <br>
<img src="../Wiring/PcbV8/PCB_V8_3D.png" width="100%">

* **🔧 Tools:** soldering iron, side cutters, wire stripper, small screwdriver, optionally a crimping tool for the wire ferrules. I like [TS80](https://s.click.aliexpress.com/e/_olD6hiU) and [TS101](https://s.click.aliexpress.com/e/_opJpOtW) soldering irons.
* **💡 Soldering tips:** can be found [here](https://www.youtube.com/watch?v=DfC5FBsud7o).
* **📷 Photos:** Some photos below have been taken from an older PCB, but the steps apply similarly to the V8 PCB.

## 📦 Parts
The PCB gerber files can be found [here](../Wiring/PcbV8/DiyFfbPedalPcbV8.zip), see [PCB order](../PcbOrder) on how to order them.

| Part | Info | Quantity |
| ------------- | ------------- | ------------- |
| Control PCB V8 | Ordered from JLCPCB | 1 per pedal |
| ESP32 S3 mini | U13 | 1 per pedal |
| ADS1220 | load cell ADC | 1 per pedal |
| SP3232 / MAX3232 module | TTL ↔ RS232, for servo communication | 1 per pedal |
| 100 Ohm resistor | R1 and R2 of the RC filter | 2 per pedal |
| 10 kOhm resistor | R3, pull-up on the SP3232 input, see [why](SP3232_PullUp.md) | 1 per pedal |
| Ceramic capacitor 104 (100 nF) | C1 of the RC filter | 1 per pedal |
| 2.54 mm pitch screw terminals | 5 pin load cell, 3 pin RS232, 6 pin PUL/DIR/ALM (can be combined from 2 and 3 pin blocks) | 1 set per pedal |
| Pin header | for the modules | |
| Wire (AWG 30) | servo control and RS232 wires | ~1 m |
| Wire ferrules | for the screw terminals, optional | 9 per pedal |
| Hardware brake resistor module | see [Diy_Hardware_BrakeResistor](https://github.com/ChrGri/Diy_Hardware_BrakeResistor) | 1 per rig |

See the [electronics BOM](../BOM/Electronics/README.md) for links.

## 🛠️ Build Guide

> [!NOTE]
> New: a 10 kOhm pull-up resistor (R3) on the SP3232 module, see [step 1](#pull-up-resistor-r3) and [why it is needed](SP3232_PullUp.md).

### 1️⃣ SP3232 Assembly
Slice off a 3 and a 4 pin header from the header row and put them on the PCB.

Place the SP3232 module on the header pins next.

At first, the top pins have been soldered, afterwards the bottom pins were soldered.

#### Pull-Up Resistor (R3)
Solder a 10 kOhm resistor between the outer pins of the 4 pin row (TTL side) of the SP3232 module:
* **Left pin:** `VCC` (3.3 V)
* **Right pin:** `RXD` (ESP32 TX)

Bend the leads so that the resistor lies flat on the module, above the two middle pins. The leads must not touch the two middle pins (`GND`, `TXD`). The resistor has no polarity.

| Render (R3) | Soldered |
| :---: | :---: |
| <img src="img/sp3232_pullup/render_r3_detail.png" width="100%"> | <img src="img/sp3232_pullup/sp3232_pullup_soldered.jpg" width="100%"> |

> [!IMPORTANT]
> Without this resistor, the servo can start with its red ALM LED on (permanent alarm) when it is switched on at the same time as the ESP32. See [SP3232 pull-up: motivation and measurements](SP3232_PullUp.md).

### 2️⃣ ADS1220 Assembly
> [!WARNING]
> **Check the module before soldering it.** Some batches of these ADS1220 modules have a layout fault: `SCLK` is shorted to `DGND` behind the 24 Ohm series resistor, which makes SPI communication impossible. The pedal log then shows `ADS1220 not found!` with a register read-back of all `0x00`.
>
> With the module unpowered, measure the resistance between the `SCLK` and `DGND` pins:
> - **Megaohm range:** module is fine
> - **About 24 Ohm or less:** faulty module, don't use it. If several modules from the same order show this, order replacements from a different seller and measure them too.

Correct length pin headers came with the ADS1220. Place them on the PCB.

The ADS1220 was placed on the pins next. Match the pin labels on the module with the silkscreen (AIN0 … AGND on the side facing the screw terminals).

At first, the top pins have been soldered, afterwards the bottom pins were soldered.

#### Removing the SMD Resistors
In order to allow proper function, both onboard 0 Ohm SMD resistors of the ADS1220 module have to be removed <br>
<img src="img/ads1220.png" width="400">

It was easily done by heating up the sides of the resistor quickly.

> [!WARNING]
> If not removed, loadcell reading noise is increased because digital and analog GND are not separated, and the ESP can be damaged because 5 V and 3.3 V are shorted.

### 3️⃣ RC Filter
Put the two 100 Ohm resistors through the holes R1 and R2 and solder them. After soldering, remove excessive wire from the PCB. Resistors don't have a polarity, therefore orientation is arbitrary.

Put the 104 (100 nF) ceramic capacitor through the holes of C1 and solder it. After soldering, remove excessive wire from the PCB. The capacitor doesn't have a polarity, therefore orientation is arbitrary.

<img src="img/rc_filter.JPG" width="400">

### 4️⃣ ESP32-S3 Mini
Solder two rows of pin headers to the PCB and place the ESP32-S3 mini on top of them. The USB-C port has to face the outer edge of the PCB, as shown on the silkscreen and in the images above, so the USB cable can be plugged in after mounting.

At first, solder a single pin on each side and check that the module sits flat, then solder the remaining pins.

> [!TIP]
> Use female pin headers on the PCB if you want the ESP32-S3 mini to be easily removable.

### 5️⃣ Screw Terminals
Solder the 2.54 mm screw terminals to the PCB. Make sure the wire inlets face outwards, so the wires can be attached properly. From left to right:

| Terminal | Pins | Purpose |
| ------------- | ------------- | ------------- |
| Load cell | `+` `−` `G` `G` `5V` | load cell signal, GND / shield and excitation |
| RS232 | `RX` `GND` `TX` | servo debug port |
| Servo | `P+` `P−` `D+` `D−` `A+` `A−` | servo pulse, direction and alarm |
| Expansion | `D4` `D17` `D18` `3V3` `GND` `5V` | optional, not needed for the pedal |

If you don't have 5 or 6 pin terminals, combine 2 and 3 pin blocks.

### 6️⃣ Next Steps
The PCB is ready. Do not connect anything yet:
1. **Mechanics:** Build the pedal as described in the [mechanical assembly](../MechanicalDesign_11_20215/Build/Build_Instructions.md). The PCB is mounted on the rail cover in [step 12](../MechanicalDesign_11_20215/Build/Build_Instructions.md#attach-pcb), or in the optional driver cover in [step 15](../MechanicalDesign_11_20215/Build/Build_Instructions.md#driver-cover).
2. **Wiring:** Connect the load cell, the servo and the power supply as described in the [wiring guide](../Wiring/Wiring_Guide.md). It also shows the order for the first power up.
