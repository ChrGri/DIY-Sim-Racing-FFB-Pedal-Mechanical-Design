# 🔌 Wiring and First Start

Do this step last, after the [PCB V8 is soldered](../Soldering_V8), the [hardware brake resistor module](https://github.com/ChrGri/Diy_Hardware_BrakeResistor) is built and the [mechanics are assembled](../MechanicalDesign_11_20215/Build/Build_Instructions.md).

> [!WARNING]
> Only work on the wiring when the power supply and USB-C are unplugged.

Where the PCB sits depends on your build:
* **PCB on the rail cover:** the PCB V8 is in its case on the side of the rail cover ([step 14, option A](../MechanicalDesign_11_20215/Build/Build_Instructions.md#pcb-on-rail-cover)). Wire it as described below.
* **PCB in the driver cover:** the PCB V8 sits next to the servo driver under one lid ([step 14, option B](../MechanicalDesign_11_20215/Build/Build_Instructions.md#driver-cover)). The servo signal and RS232 wires are soldered directly to the driver board there. The pin assignment is the same as below.

## 📐 Wiring Diagram
The complete wiring is shown below <br>
<img src="PcbV8/wiring_diagram.svg" width="100%">

## 1️⃣ Load Cell
Connect the DYLY-107 load cell to the load cell terminal:

| Load cell wire | PCB terminal |
| ------------- | ------------- |
| E+ (excitation +) | `5V` |
| E− (excitation −) | `G` |
| Shield | `G` (second one) |
| S+ (signal +) | `+` |
| S− (signal −) | `−` |

> [!NOTE]
> The wire colours differ between load cells, check the label or datasheet of your load cell. If the force reading is inverted, swap `+` and `−`.

## 2️⃣ Servo Control Signals
Cut 6 AWG 30 wires (3 red/black pairs) to length and connect them to the servo terminal. Wire ferrules make the connection more reliable. On the other end, connect the servo control plug:

| PCB terminal | iSV57T |
| ------------- | ------------- |
| `P+` | PUL+ |
| `P−` | PUL− |
| `D+` | DIR+ |
| `D−` | DIR− |
| `A+` | ALM+ |
| `A−` | ALM− |

## 3️⃣ Servo RS232
Connect 3 AWG 30 wires to the RS232 terminal and to the servo debug port connector. RX and TX are crossed:

| PCB terminal | iSV57T RS232 |
| ------------- | ------------- |
| `RX` | TX |
| `GND` | GND |
| `TX` | RX |

## 4️⃣ Servo Power
The servo is powered directly from the [hardware brake resistor module](https://github.com/ChrGri/Diy_Hardware_BrakeResistor): PSU → SR5100 → DC IN of the MOSFET board → servo +Vdc / GND. Further pedals are connected in parallel to the same DC IN terminals. Follow the build guide in that repository.

If you use the optional honeycomb PSU cover, the mains and DC wiring of the PSU is shown in [step 13](../MechanicalDesign_11_20215/Build/Build_Instructions.md#psu-cover).

## 5️⃣ First Power Up
Power up the pedal in this order:
1. **Flash the firmware:** Connect only the USB-C cable to the PC and flash the firmware, see [software finalization](../FinalizingSoftware). The servo supply stays switched off.
2. **Unplug USB-C.**
3. **Switch on the servo supply:** Switch on the power supply of the brake resistor module.
4. **Plug in USB-C again:** The pedal connects to the servo.
5. **SimHub setting:** In the SimHub plugin, set **Regen handling** to **"Hardware brake resistor circuit only"**.

---

## ⚠️ Safety

> [!WARNING]
> - **PSU voltage:** Keep the PSU at ≤ 37 V. Above the zener threshold of the brake resistor module, the brake resistor stays switched on permanently.
> - **Polarity:** Check the polarity of all plugs, wires and screw terminals before switching on the power supply.
> - **Unplugged:** Only work on the wiring when the power supply and USB-C are unplugged.
> - **Moving pedal:** The pedal can move unexpectedly when powered. Keep your hands and feet away during the first start.
