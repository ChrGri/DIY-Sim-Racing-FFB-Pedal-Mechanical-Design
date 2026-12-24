# 🖥️ Control PCB V8

The control PCB of one pedal. It holds the ESP32-S3 mini, the ADS1220 load cell ADC and the SP3232 RS232 module. The PCB has no power circuit: the servo is supplied directly from the [hardware brake resistor module](https://github.com/ChrGri/Diy_Hardware_BrakeResistor), the PCB is powered via USB-C.

<img src="PCB_V8_3D.png" width="100%">

> [!IMPORTANT]
> Solder a 10 kOhm pull-up resistor (R3) between `VCC` and `RXD` of the SP3232 module (TTL side). It is not part of the Gerber files. See [SP3232 pull-up](../../Soldering_V8/SP3232_PullUp.md).

## 📁 Files

| File | Content |
| :--- | :--- |
| [DiyFfbPedalPcbV8.zip](DiyFfbPedalPcbV8.zip) | Gerber files, see [PCB order](../../PcbOrder) |
| [wiring_diagram.svg](wiring_diagram.svg) | Wiring diagram |
| [PCB_V8_3D.png](PCB_V8_3D.png) | 3D render |
| [DiyFfbPedalPcbV8.step](DiyFfbPedalPcbV8.step) | 3D model (STEP) of the assembled PCB, e.g. for enclosure design |

## 🔌 Screw Terminals

From left to right, as printed on the PCB:

| Terminal | Pins | Connects to |
| :--- | :--- | :--- |
| Load cell | `+` `−` `G` `G` `5V` | S+, S−, E−, shield, E+ of the load cell |
| RS232 | `RX` `GND` `TX` | servo RS232 TX, GND, RX (RX and TX crossed) |
| Servo | `P+` `P−` `D+` `D−` `A+` `A−` | servo PUL+, PUL−, DIR+, DIR−, ALM+, ALM− |
| Expansion | `D4` `D17` `D18` `3V3` `GND` `5V` | optional, not needed for the pedal |

## 📐 Wiring Diagram

<img src="wiring_diagram.svg" width="100%">

The assembly guide can be found [here](../../Soldering_V8), the wiring guide [here](../Wiring_Guide.md).
