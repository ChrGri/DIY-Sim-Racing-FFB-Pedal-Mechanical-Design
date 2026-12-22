# 🔧 Build Instructions — 3D Printed FFB Pedal

Step-by-step assembly of the 3D printed pedal, from the loose parts to the finished pedal. Each step adds one group of parts, and the renders show exactly where every screw and nut goes.

<p align="center">
  <img src="Images/render/hero.jpg" alt="Finished 3D printed FFB pedal, seen from the foot side" width="100%">
</p>

The pictures come from the CAD assembly. Exploded views show the order in which the parts go together, and section views show how a screw seats inside the parts. Photos of a real build follow at the end of the steps. They show an earlier version of the side guards and the rail covers and will be replaced. Purchase links are in the [mechanical BOM](../../BOM/Mechanics/README.md).

> [!NOTE]
> This guide is provided exclusively for scientific and educational purposes. It is not intended for commercial use. Building and using the device is at your own risk. No warranty is given for accuracy, completeness, or safety; illegal or dangerous applications are expressly not intended or recommended.

---

## 💡 Overview & Design Choices

### Motivation
Originally, I built my DIY FFB pedal from metal parts. After using it for some time, I became curious whether I could create a mechanical design that is mostly 3D‑printed while remaining rigid enough to withstand the heavy loads occurring in sim racing. Furthermore, I wanted to reduce the component weight, aiming for a positive impact on pedal response time. This repository documents that journey.

The 3D‑printed design has been in use since 07/2024 and shows no signs of wear in my setup.

### Problem
Metal is typically much stronger than plastic, and FDM 3D‑printed parts are generally weaker than injection‑molded counterparts.

### Solution
Create a mechanical design that takes into account the weaknesses of FDM 3D‑printed pedal parts and reinforces typical weak points:
* **Load cell joint height:** To minimize torsional forces on the vertical pedal arms during activation, the upper load cell joint is positioned at a similar height as the center of the pedal faceplate. A deeper analysis of the pedal kinematics can be found [here](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/wiki/Pedal-kinematic).
* **Wide pedal arm:** The pedal arm has additional width to reduce flex when force is applied off‑center.
* **3060 base plate:** A 3060 aluminum extrusion allows direct screw‑on attachment of the linear rail guide and flexible mounting to the sim rig.

A statics and FEA analysis of the pedal arm (support forces, bending moment, stress plots and safety factors) is available [here](https://chrgri.github.io/DIY-Sim-Racing-FFB-Pedal-Mechanical-Design/pedal-arm-analysis.html). The source file is [docs/pedal-arm-analysis.html](../../docs/pedal-arm-analysis.html).

### What is New in This Version

| Rail cover in one part | Heel rest | Side guards |
| :---: | :---: | :---: |
| <img src="Images/render/cover.jpg" alt="Rail cover with honeycomb on the sides and the top" width="100%"> | <img src="Images/render/heel.jpg" alt="Heel rest with curved floor and back" width="100%"> | <img src="Images/render/guard.jpg" alt="Side guard with honeycomb and flush screws" width="100%"> |
| Prints flat and folds around the rail. It covers the sides and the top. | Curved floor and back with large inner radii. Optional part. | Honeycomb on the outside, M5 countersunk screws with flush heads. |

The honeycomb cells have sloped walls and print without support. Above the coupler the cells in the rail cover are open, so the coupler stays visible.

<p align="center">
  <img src="Images/render/explode.jpg" alt="Exploded view of the pedal" width="100%">
</p>

---

## 📁 Design Files

| Path | Content |
| :--- | :--- |
| [`CAD/DiyPedalAssemblyV3_BuildManual.sc`](CAD/DiyPedalAssemblyV3_BuildManual.sc) | SolidCraft assembly used for the renders in this guide, including all screws and nuts |
| [`CAD/DiyPedalAssemblyV3_dilatation.step`](CAD/DiyPedalAssemblyV3_dilatation.step) | STEP export of this assembly for other CAD programs, without the PCB (see [PCB V8 STEP](../../Wiring/PcbV8/DiyFfbPedalPcbV8.step)) |
| [`CAD/RailCladding_fold.sc`](CAD/RailCladding_fold.sc), [`.step`](CAD/RailCladding_fold.step) | Rail cover, flat as printed |
| [`CAD/HeelRest.sc`](CAD/HeelRest.sc), [`.step`](CAD/HeelRest.step) | Heel rest |
| [`CAD/HeelRestSpacer.sc`](CAD/HeelRestSpacer.sc), [`.step`](CAD/HeelRestSpacer.step) | Heel rest spacer, 10 mm (thickness is the parameter `HS_thickness`) |
| [`CAD/PsuCover_print.sc`](CAD/PsuCover_print.sc), [`.step`](CAD/PsuCover_print.step) | PSU cover, the three parts flat as printed |
| [`CAD/PsuCover_assembly.sc`](CAD/PsuCover_assembly.sc) | PSU cover folded on the PSU, with the PSU, the extrusion and the PSU holders as placeholders |
| [`LRS_Holder.f3d`](../../CAD/PSU/LRS_Holder.f3d) | PSU holder (Fusion) |
| [`CAD/DriverCoverPcb.sc`](CAD/DriverCoverPcb.sc), [`.step`](CAD/DriverCoverPcb.step) | Servo driver cover with PCB V8 bay: top part, motor bracket and lid, in the position on the servo |
| [`STL/`](STL/) | All printed parts, sorted into one folder per part |

---

## 🧭 Layout

* **Base:** one 3060 aluminium extrusion, 400 mm long. It lies flat with the 60 mm side up.
* **Linear rail:** a KK60 rail on a printed adapter plate at the rear of the extrusion.
* **Rail cover:** one printed part, folded around the rail.
* **Servo:** an iSV57T on the front of the rail, connected to the spindle with a coupler.
* **Pedal arm:** turns on two screw bearings at the front of the extrusion.
* **Faceplate:** screwed to the top of the pedal arm, with a side guard on each side.
* **Heel rest (optional):** screwed to the front of the pedal arm, below the faceplate. It supports the heel and makes the pedal arm stiffer against twisting.
* **Load cell arm:** a DYLY-107 load cell between two printed arm halves, with two 608 bearings at each end. It connects the pedal arm to the sled of the rail.
* **Load cell arm adapters:** four parts printed from TPE hold the M8 rods of the load cell arm. They absorb noise and vibration.

> [!TIP]
> "Front" in this guide is the end of the extrusion with the pedal arm. "Rear" is the opposite end. In the renders, **yellow** parts are printed from PETG‑CF, **teal** parts are printed from TPE, **red** parts are spring nuts and **steel** parts are screws, rods and washers. The screws and nuts are simplified models. The studio pictures at the top use black and yellow as an example. Print the parts in any color you like.

---

## 🖨️ Printed Parts

| Part | File | Material | Qty |
| :--- | :--- | :--- | :---: |
| Pedal arm | [`PedalArm.stl`](STL/PedalArm/PedalArm.stl) | PETG‑CF | 1 |
| Faceplate | [`Faceplate.stl`](STL/Faceplate/Faceplate.stl) | PETG‑CF | 1 |
| Side guard | [`SideGuard.stl`](STL/Faceplate/SideGuard.stl) | PETG‑CF | 2 |
| Load cell arm, front | [`Loadcell-Arm-Front.stl`](STL/LoadcellArm/Loadcell-Arm-Front.stl) | PETG‑CF | 1 |
| Load cell arm, back | [`Loadcell-Arm-Back.stl`](STL/LoadcellArm/Loadcell-Arm-Back.stl) | PETG‑CF | 1 |
| Rail adapter plate | [`JKK60_to_3060_adapter.stl`](STL/3060_adapter/JKK60_to_3060_adapter.stl) | PETG‑CF | 1 |
| Rail cover (one part, folded) | [`RailCladding_fold.stl`](STL/RailCover/RailCladding_fold.stl) | PETG‑CF | 1 |
| Extrusion end cover | [`3060_cover.stl`](STL/3060EndCover/3060_cover.stl) | PETG‑CF | 2 |
| Upper load cell arm adapter | [`8mmUpperAdapter v4.stl`](STL/UpperLoadcellArmAdapter/8mmUpperAdapter%20v4.stl) | TPE 83A | 2 |
| Lower load cell arm adapter (left + right, both in one file) | [`8mmLowerAdapter_v3.stl`](STL/LowerLoadcellArmAdapter/8mmLowerAdapter_v3.stl) | TPE 83A | 2 |
| PCB spacer | [`PCBSpacer.stl`](STL/RailCover/PCBSpacer.stl) | PETG‑CF | 2 |
| Heel rest (optional) | [`HeelRest.stl`](STL/HeelRest/HeelRest.stl) | PETG‑CF | 1 |
| Heel rest spacer (optional, stack to move the heel rest forward) | [`HeelRestSpacer.stl`](STL/HeelRest/HeelRestSpacer.stl) | PETG | as needed |
| PCB V8 case | [`PCB_Case_V8.stl`](../../CAD/JKK_rail_chris/PCB_Case_V8.stl) | PETG‑CF | 1 |
| Foldable PSU cover, U part (optional, one per PSU) | [`PsuCover_U_flat.stl`](STL/PsuCover/PsuCover_U_flat.stl) | PETG | 1 |
| Foldable PSU cover, terminal end (optional) | [`PsuCover_TerminalEnd_flat.stl`](STL/PsuCover/PsuCover_TerminalEnd_flat.stl) | PETG | 1 |
| Foldable PSU cover, fan end (optional) | [`PsuCover_FanEnd_flat.stl`](STL/PsuCover/PsuCover_FanEnd_flat.stl) | PETG | 1 |
| PSU holder (optional, two per PSU) | [`LRS_Holder.stl`](STL/PsuCover/LRS_Holder.stl) | PETG | 2 |
| Driver cover with PCB bay, top part (optional, replaces PCB V8 case and PCB spacers) | [`DriverCoverPcbTop.stl`](STL/DriverCover/DriverCoverPcbTop.stl) | PETG‑CF | 1 |
| Driver cover, motor bracket (optional) | [`DriverCoverMotorBracket.stl`](STL/DriverCover/DriverCoverMotorBracket.stl) | PETG‑CF | 1 |
| Driver cover, lid (optional) | [`DriverCoverPcbLid.stl`](STL/DriverCover/DriverCoverPcbLid.stl) | PETG‑CF | 1 |
| Driver cover, lid labels (optional, white; print together with the lid as a second color, for example with an AMS) | [`DriverCoverPcbLidText.stl`](STL/DriverCover/DriverCoverPcbLidText.stl) | PETG or PLA, white | 1 |

---

<a id="print-settings"></a>
## 🖨️ Print Settings
| Material | Used for | Settings |
| :--- | :--- | :--- |
| [PETG‑CF](https://link.amazon/B04hdXFsW) | all parts except the load cell arm adapters. The carbon fiber particles make the parts very stiff, and PETG provides good layer bonding while offering better heat resistance than PLA. | 10 perimeters, 10 top/bottom layers, 20% infill, 270 °C hotend, 70 °C bed |
| [TPE 83A](https://amzn.to/4oZeoHs) | load cell arm adapters. Absorbs system noise and vibration. | 4 perimeters, 0 top/bottom layers, 90% infill, 250 °C hotend, 70 °C bed |

---

## 🔩 Screws, Nuts and Hardware

<p align="center">
  <img src="Images/build/fasteners.png" alt="Screws and nuts from left to right: M5x20 countersunk, M5x20, M5x25, M5x30, M5x40, M4x16, 3.5x30, 3.5x20, M2.5x6, M5 spring nut, M6 spring nut" width="100%">
</p>

From left to right in the picture:

| Part | Qty | Step |
| :--- | :---: | :--- |
| M5×20 countersunk screw | 6 | Step 5 |
| M5×20 cylinder head screw | 4 | Step 3 |
| M5×25 cylinder head screw | 4 | Step 10 |
| M5×30 cylinder head screw | 2 | Step 6 |
| M5×40 cylinder head screw | 4 | Step 7 |
| M4×16 cylinder head screw | 4 | Step 2 |
| Screw 3.5×30 | 6 | Step 4 |
| Screw 3.5×20 | 2 | Step 4 |
| M2.5×6 countersunk screw | 4 | Step 9 |
| 3030 M5 spring ball nut | 4 | Step 3 |
| 3030 M6 spring ball nut | 2 | Step 8 |

Also needed:

| Part | Qty | Step |
| :--- | :---: | :--- |
| M8×16 cylinder head screw | 2 | Step 1 |
| M8×45 threaded rod | 2 | Step 1 |
| 608‑ZZ bearing | 4 | Step 1 |
| PTFE tape | 1 | Step 1 |
| Screw bearing JS695-13-5C3L8M6 | 2 | Step 8 |
| M6×12×1.6 flat washer | 2 | Step 8 |
| M3×15 cylinder head screw | 2 | Step 12 |

---

## 🧰 Before You Start

* **Print all parts first.** The settings are in [Print Settings](#print-settings).
* **Spring ball nuts:** a small sprung ball holds the nut in place in the slot, so it does not slide while you fit the part. Slide the nut in from the end of the extrusion.
* **Self-cut threads:** the faceplate has Ø 4.7 mm holes without a thread. The M5 screws cut their own thread into the plastic. Stop turning as soon as the screw is firm, or the thread will strip.
* **Tools:** hex keys for M4, M5 and M8 screws, screwdrivers that match the M2.5 countersunk screws and the 3.5 mm screws (the drive depends on the screws you buy), a countersink, a vice or a flat piece of wood to press in the bearings.

---

<a id="loadcell-arm-assembly"></a>
## Step 1 — Load Cell Arm

<img src="Images/build/step01a.png" alt="Step 1: load cell arm exploded view" width="49%"> <img src="Images/build/step01b.png" alt="Step 1: finished load cell arm" width="49%">

| Parts | Qty |
| :--- | :---: |
| DYLY-107 load cell | 1 |
| `Loadcell-Arm-Front` (printed) | 1 |
| `Loadcell-Arm-Back` (printed) | 1 |
| M8×16 cylinder head screw | 2 |
| 608‑ZZ bearing | 4 |
| M8×45 threaded rod | 2 |
| PTFE tape | 1 |

1. Put the load cell between the two arm halves.
2. Reach through the window in each arm and push one M8×16 screw through the end of the arm. Screw it into the load cell.
3. Press two 608 bearings into the round end of each arm, one from each side, until they stop on the shoulder inside. The bearings sit flush with the sides of the arm.
4. Wrap each M8 rod with PTFE tape where it will sit in the bearings. This removes the play between rod and bearings.
5. Push one rod through the two bearings at each end. Centre the rod in the arm, so about 14.5 mm stick out on each side.

**Real build:**

<img src="Images/DSC00228.JPG" alt="Step 1: real build" width="49%">

---

<a id="mount-isv57-servo-to-rail"></a>
<a id="attach-8mm-to-8mm-coupler-to-servo"></a>
<a id="attach-servo-to-rail"></a>
## Step 2 — Servo and Rail

<img src="Images/build/step02a.png" alt="Step 2: coupler on the servo shaft" width="49%"> <img src="Images/build/step02b.png" alt="Step 2: servo and rail exploded view" width="49%">

| Parts | Qty |
| :--- | :---: |
| iSV57T-130S servo | 1 |
| KK60 linear rail (brake: JKK60-5-C-150-A1-F4-M, throttle: JKK60-10-P-150-A1-F4-C-M) | 1 |
| 8 mm to 8 mm coupler | 1 |
| M4×16 cylinder head screw | 4 |
| Permanent marker (for example Edding) | 1 |
| Caliper | 1 |

> [!TIP]
> Servo, rail and coupler are also available as a [hardware bundle from StepperOnline](https://www.omc-stepperonline.com/de/hardware-paket-fuer-diy-aktivpedal-von-chris-empfohlen-von-l-atelier-mit-isv57t-130s-lkn60-23dl060-060-st-rc07-act-pdl?tracking=6721c5865911c).

### Coupler Position and Centring

The order below lets the motor line up with the spindle before anything is fully tightened. This keeps side load off the coupler and the bearings.

<img src="Images/DSC00213.JPG" alt="Coupler on the motor shaft with a caliper set to the 5.5 mm spacing" width="49%"> <img src="Images/DSC00215.JPG" alt="Hex key reaching the coupler clamp screw through the window of the rail" width="49%">

1. **Coupler on the motor (left photo):** wipe any oil off the motor shaft and the spindle end. Slide the coupler onto the motor shaft. The target spacing between the motor flange and the coupler is about **5.5 mm**. Check it with a caliper, then tighten the motor-side clamp screw. Hold the hub you are clamping, not the thin centre section of the coupler.
2. **Mark 1:** make the first marker line now (see [Mark the Coupler](#mark-the-coupler)). The motor side cannot be reached once the motor is mounted.
3. **Align the clamp screw:** turn the motor shaft so that the spindle-side clamp screw will point up through the window of the rail, as in the right photo.
4. **Motor to rail (right picture at the top of this step):** push the spindle into the free end of the coupler and bring the servo flange against the rail flange. The centring collar of the motor sits in the recess of the rail flange.
5. **Screw in lightly:** put the four M4×16 screws through the corner holes of the servo flange, from the motor side, and screw them into the rail flange. Only turn them in until they touch, so the motor can still move a little.
6. **Clamp the spindle:** tighten the spindle-side clamp screw through the window.
7. **Let the motor settle:** turn the coupler by hand through a few full turns.
8. **Tighten the motor:** tighten the M4×16 screws crosswise in small steps, and turn the coupler between the steps. If it gets harder to turn after a step, loosen the screws and repeat from point 7.
9. **Check:** turn the coupler by hand. The sled must move along the full rail without binding.
10. **Mark 2:** make the second marker line through the window.

> [!NOTE]
> The coupler in the CAD renders is about 6 mm shorter than the 35 mm coupler in the photos. Use the photo as the reference for the position.

### Mark the Coupler

Marker lines show later whether the coupler has slipped on a shaft. A slipping coupler can show up as a pedal position that drifts over time. Make one straight line across each joint: from the coupler hub, over its end face, onto the shaft.

<img src="Images/build/step02d.png" alt="Two marker lines: coupler to motor shaft and coupler to spindle" width="49%"> <img src="Images/build/step02e.png" alt="The line on the spindle no longer meets the line on the coupler" width="49%">

* **Left picture:** correct. Each line runs across the joint without a step.
* **Right picture:** the spindle has slipped in the coupler, so the two parts of the line no longer meet.

<img src="Images/build/step02f.png" alt="Mark 2 visible through the window of the rail, mark 1 hidden behind the flange" width="60%">

To check the coupler later (with the [rail cover](#rail-side-covers) mounted, look through the honeycomb in its top):

1. Turn the spindle until mark 2 appears in the window, and check that the line is straight.
2. Mark 1 is hidden behind the flange. If mark 2 is fine but the pedal position still drifts, take the motor off and check mark 1.
3. If a line has a step, take the rail cover off, loosen the clamp screw, align the line, and tighten the clamp screw again.

---

<a id="mount-rail-to-3060-profile"></a>
## Step 3 — Rail to 3060 Extrusion

<img src="Images/build/step03a.png" alt="Step 3: rail, adapter plate and nuts exploded view" width="49%"> <img src="Images/build/step03b.png" alt="Step 3: rail mounted on the extrusion" width="49%">

| Parts | Qty |
| :--- | :---: |
| 3060 extrusion, 400 mm | 1 |
| `JKK60_to_3060_adapter` (printed) | 1 |
| 3030 M5 spring ball nut | 4 |
| M5×20 cylinder head screw | 4 |

The stack from bottom to top is **extrusion → nut → adapter plate → rail → screw**.

1. Slide four M5 nuts into the two slots on the 60 mm side of the extrusion, two in each slot. Measured from the front end of the extrusion, the nut centres sit at 250 mm and 350 mm.
2. Lay the adapter plate on the extrusion and put the rail on the plate. The servo points towards the front end.
3. Turn the coupler by hand until the sled sits in the middle of the rail. The four mounting holes are in the rail floor, and this position keeps the sled clear of all of them.
4. Drop an M5×20 screw into each counterbored hole in the rail. It passes through the rail floor and the plate into the nut.
5. Tighten all four screws crosswise.

<p align="center">
  <img src="Images/build/step03c.png" alt="Step 3: section through the rail mounting screws" width="70%">
</p>

The section shows the correct seating: the screw head rests inside the rail, and the nut sits in the T-slot with its ball facing the slot opening.

**Real build:**

<img src="Images/DSC00216.JPG" alt="Step 3: real build" width="49%"> <img src="Images/DSC00218.JPG" alt="Step 3: real build" width="49%">

---

<a id="prepare-pedal-arm"></a>
## Step 4 — Prepare the Pedal Arm

<img src="Images/build/step04a.png" alt="Step 4: screws across the layers of the pedal arm" width="60%">

| Parts | Qty |
| :--- | :---: |
| `PedalArm` (printed) | 1 |
| Screw 3.5×30 | 6 |
| Screw 3.5×20 | 2 |
| Countersink | 1 |

The screws run across the print layers to increase the strength of the arm. Its legs have four Ø 2.7 mm pilot holes each, on the side that faces the foot.

1. Countersink all eight pilot holes.
2. Screw the two **3.5×20** screws into the lowest pair of holes, next to the pivot holes.
3. Screw the six **3.5×30** screws into the other holes.

The heads end flush with the surface and the tips end at the back of the arm. If you use the [heel rest](#heel-rest), four of the 3.5×30 screws are used again in step 13.

**Real build:**

<img src="Images/DSC00221.JPG" alt="Step 4: real build" width="49%"> <img src="Images/DSC00223.JPG" alt="Step 4: real build" width="49%">

---

<a id="side-guards"></a>
## Step 5 — Side Guards

<img src="Images/build/step05a.png" alt="Step 5: side guards and screws exploded view" width="60%">

| Parts | Qty |
| :--- | :---: |
| `Faceplate` (printed) | 1 |
| `SideGuard` (printed) | 2 |
| M5×20 countersunk screw | 6 |

1. Hold one side guard against each side of the faceplate, with the countersinks facing outwards. Both guards are the same part.
2. Screw three M5×20 countersunk screws through each guard into the faceplate. The screws cut their own thread, so stop as soon as they are firm and the heads sit flush.

**Real build** (with the earlier side guards and cylinder head screws):

<img src="Images/DSC00224.JPG" alt="Step 5: real build" width="49%"> <img src="Images/DSC00225.JPG" alt="Step 5: real build" width="49%">

---

<a id="faceplate-to-pedal-arm"></a>
## Step 6 — Faceplate to Pedal Arm

<img src="Images/build/step06a.png" alt="Step 6: faceplate and M5x30 screws, seen from the rear" width="60%">

| Parts | Qty |
| :--- | :---: |
| Faceplate with side guards (from Step 5) | 1 |
| Pedal arm (from Step 4) | 1 |
| M5×30 cylinder head screw | 2 |

1. Hold the faceplate against the front of the pedal arm.
2. From the rear, push one M5×30 screw into each of the two outer counterbored holes. These are the holes below the square opening.
3. Screw them into the faceplate until they are firm.

The four inner holes of the faceplate stay empty for now. The screws of the next step use them.

**Real build:**

<img src="Images/DSC00226.JPG" alt="Step 6: real build" width="49%"> <img src="Images/DSC00227.JPG" alt="Step 6: real build" width="49%">

---

<a id="loadcell-to-pedal-arm"></a>
## Step 7 — Load Cell Arm to Pedal Arm

<img src="Images/build/step07a.png" alt="Step 7: load cell arm and upper adapters exploded view" width="60%">

| Parts | Qty |
| :--- | :---: |
| Load cell arm (from Step 1) | 1 |
| `8mmUpperAdapter` (TPE, printed) | 2 |
| M5×40 cylinder head screw | 4 |

Both adapters are the same part. The second one is turned by 180°.

1. Push one upper adapter onto each side of the upper M8 rod of the load cell arm, on the end with the "DIY FFB Pedal" lettering. The rod goes into the Ø 7.7 mm hole of the adapter.
2. Hold both adapters against the back of the pedal arm. The load cell arm points to the rear.
3. Push the four M5×40 screws through the adapters and the pedal arm. The heads rest in the counterbores of the adapters.
4. Screw them into the faceplate until they are firm.

**Real build:**

<img src="Images/DSC00229.JPG" alt="Step 7: real build" width="49%"> <img src="Images/DSC00232.JPG" alt="Step 7: real build" width="49%">

---

<a id="attach-pedal-arm-to-3060-extrusion"></a>
## Step 8 — Pedal Arm to Extrusion

<img src="Images/build/step08a.png" alt="Step 8: screw bearing from the outside, washer and nut from the inside of the pedal arm" width="49%"> <img src="Images/build/step08b.png" alt="Step 8: top view section through the pivot" width="49%">

| Parts | Qty |
| :--- | :---: |
| Screw bearing JS695-13-5C3L8M6 | 2 |
| M6×12×1.6 flat washer | 2 |
| 3030 M6 spring ball nut | 2 |

The stack from the outside to the inside is **screw bearing → pedal arm → washer → nut** (left picture). The right picture shows the finished pivot, seen from above with the nuts in the side slots of the extrusion.

> [!IMPORTANT]
> Fit all pivot parts to the pedal arm **before** you slide it onto the extrusion. Once the arm is on the extrusion, the washers and nuts can no longer be reached.

1. Push one screw bearing into the hole of each leg from the outside. Its thread points to the inside of the arm.
2. Put one washer onto each thread.
3. Turn one M6 nut onto each thread by a few turns only. Leave a gap between washer and nut, so the edges of the slot fit in between.
4. Turn the nuts so that they line up with the side slots of the extrusion.
5. Slide the arm onto the front end of the extrusion, with the nuts running into the side slots (picture below).
6. Move the arm until the center of the pivot is about 19 mm from the front end of the extrusion.
7. Tighten both sides evenly. The pedal arm must swing freely without side play.

<img src="Images/build/step08c.png" alt="Step 8: pedal arm with screw bearings, washers and nuts in front of the extrusion" width="60%">

**Real build:**

<img src="Images/DSC00233.JPG" alt="Step 8: real build" width="32%"> <img src="Images/DSC00234.JPG" alt="Step 8: real build" width="32%"> <img src="Images/DSC00237.JPG" alt="Step 8: real build" width="32%">

---

<a id="rail-side-covers"></a>
## Step 9 — Rail Cover

<img src="Images/build/step09a.png" alt="Step 9: folded rail cover above the rail, with M2.5 screws" width="49%"> <img src="Images/render/flat.jpg" alt="Step 9: rail cover as printed, flat with the honeycomb facing up" width="49%">

| Parts | Qty |
| :--- | :---: |
| `RailCladding_fold` (printed) | 1 |
| M2.5×6 countersunk screw | 4 |

> [!IMPORTANT]
> * Fit the cover **before** the load cell arm is mounted on the sled in [step 10](#loadcell-arm-to-sled). It goes over the sled from above.
> * The coupler stays visible through the honeycomb in the top, but it can no longer be reached. Check that the coupler is tight, both [marks](#mark-the-coupler) are drawn and the sled sits in the middle of the rail.

The cover is printed flat as one part, with the honeycomb facing up (right picture). It needs a print bed of at least 220 × 165 mm. The two grooves on the underside are the hinges.

1. Fold both sides down along the grooves, away from the honeycomb, until they are at 90° to the top. Bend slowly, the hinge is only 0.4 mm thick. If the material is brittle, warm the hinge first.
2. Put the cover over the rail from above. The sled sits in the large opening.
3. Screw two M2.5×6 countersunk screws through each side into the threaded holes in the side of the rail.

**Real build** (with the earlier two-part side covers):

<img src="Images/DSC00241.JPG" alt="Step 9: real build" width="49%"> <img src="Images/DSC00242.JPG" alt="Step 9: real build" width="49%">

---

<a id="loadcell-arm-to-sled"></a>
## Step 10 — Load Cell Arm to Sled

<img src="Images/build/step10a.png" alt="Step 10: lower adapters and M5x25 screws above the sled, with the rail cover in place" width="60%">

| Parts | Qty |
| :--- | :---: |
| `8mmLowerAdapter` (TPE, printed) | 2 |
| M5×25 cylinder head screw | 4 |

1. Push one lower adapter onto each side of the lower M8 rod of the load cell arm. The two adapters are mirrored: the raised ring points to the bearing, and the curved slots sit in line with the load cell arm, one towards the arm and one on the far side of the rod.
2. Swing the pedal arm until the adapters are above the sled, in the opening of the rail cover.
3. Put the adapters on the sled. Each adapter sits on two threaded holes of the sled.
4. Drop the four M5×25 screws into the adapters and screw them into the sled. The heads rest in the pockets in the top of the adapters.
5. Push the pedal slowly by hand. The sled and the spindle move along, so this takes some force. The pedal must move over the full travel without binding.

**Real build:**

<img src="Images/DSC00238.JPG" alt="Step 10: real build" width="49%"> <img src="Images/DSC00240.JPG" alt="Step 10: real build" width="49%">

---

<a id="attach-3060-cover"></a>
## Step 11 — Extrusion End Covers

<img src="Images/build/step11a.png" alt="Step 11: both end covers in front of the extrusion" width="60%">

| Parts | Qty |
| :--- | :---: |
| `3060_cover` (printed) | 2 |

Push one cover onto each end of the extrusion.

---

<a id="attach-pcb"></a>
## Step 12 — PCB

<img src="Images/build/step12a.png" alt="Step 12: spacers, PCB V8 and case in front of the rail cover" width="49%"> <img src="Images/render/pcb.jpg" alt="Step 12: PCB V8 case mounted on the rail cover" width="49%">

| Parts | Qty |
| :--- | :---: |
| `PCBSpacer` (printed) | 2 |
| PCB V8 case (printed) | 1 |
| M3×15 cylinder head screw | 2 |

The PCB V8 is mounted on the side of the rail cover with the PCB spacer. The electronics assembly is described in the [PCB V8 guide](../../Soldering_V8).

The PCB V8 case covers the PCB on the rail. It has slots for screwdriver access to the screw terminals, an opening for the USB port and a hole for the status LED. The CAD model can be found [here](../../CAD/JKK_rail_chris/KK60_Cover_PCB_V8.solidcraft) ([STEP](../../CAD/JKK_rail_chris/PCB_Case_V8.step)).

<img src="../../Soldering_V8/img/pcb_v8_mounted_top.jpg" alt="Step 12: PCB V8 mounted on the rail" width="49%">

---

<a id="heel-rest"></a>
## Step 13 — Heel Rest (Optional)

<img src="Images/build/step13a.png" alt="Step 13: heel rest and four screws in front of the pedal arm" width="49%"> <img src="Images/build/step13b.png" alt="Step 13: finished pedal with heel rest" width="49%">

| Parts | Qty |
| :--- | :---: |
| `HeelRest` (printed) | 1 |
| Screw 3.5×30 (from Step 4) | 4 |

The heel rest is screwed to the two middle pairs of holes in the legs of the pedal arm. It uses the screws that are already there.

It has two advantages:

* **Comfort:** the curved floor and back support the heel.
* **Less twisting:** the heel rest connects the two legs of the pedal arm, so the arm twists less when you press the faceplate off-center. A finite element comparison of the CAD parts gives about 40 % more torsional stiffness (calculated, not measured).

1. Check that the front extrusion end cover from step 11 is in place. It cannot be fitted later.
2. Remove the four 3.5×30 screws below the opening of the pedal arm. The upper pair and the two 3.5×20 screws at the bottom stay in.
3. Hold the heel rest against the front of the pedal arm. The end of the extrusion sits in the pocket at the back of the heel rest.
4. Put the four screws through the round openings inside the heel rest and screw them into the same holes until they are firm.
5. Move the pedal by hand over the full travel. The heel rest must not touch the extrusion.

---

<a id="psu-cover"></a>
## Step 14 — Foldable Honeycomb PSU Cover (Optional)

<img src="Images/psu/psu_hero.jpg" alt="Finished foldable PSU cover on the rig, with the fan behind the open honeycomb" width="100%">

| Parts | Qty |
| :--- | :---: |
| `PsuCover_U_flat` (printed) | 1 |
| `PsuCover_TerminalEnd_flat` (printed) | 1 |
| `PsuCover_FanEnd_flat` (printed) | 1 |
| [`LRS_Holder`](STL/PsuCover/LRS_Holder.stl) (printed) | 2 |
| M4×8 countersunk screw (ISO 10642), for the cover | 4 |
| M4×8 screw, for the holders | 4 |
| M5×15 screw with nut for the extrusion slot, for the holders | 2 |
| M16×1.5 cable gland (for cables 4.5–10 mm) | 1 |

The cover prints flat and folds around the PSU. It closes the Mean Well LRS-350 (215 × 115 × 30 mm) on the front, top, bottom and both ends. The back stays open for the two [PSU holders](STL/PsuCover/LRS_Holder.stl), which hang the PSU on the side of a 4040 or 4080 extrusion. The honeycomb is open above the fan, at the vent slots and at the fan end. Around the 230 V terminals it is closed, and the terminal end has its own back wall.

All three parts print with the honeycomb facing up and need no support. The U part folds on two thin hinges like the rail cover, the terminal end on one. The U part needs a print bed of at least 250 × 198 mm.

> [!WARNING]
> * The PSU runs on 230 V mains. Pull the mains plug before you work on it and wait a few minutes until the green LED is off. If you are not sure about mains wiring, ask an electrician.
> * The printed cover protects against touching the terminals, but it is not tested insulation. Always connect the protective earth and never open the cover while the PSU is plugged in.

### Fold the Cover

<img src="Images/psu/psu_01_parts.jpg" alt="PSU, fan end, U part and terminal end, flat as printed" width="49%"> <img src="Images/psu/psu_02_fold.jpg" alt="U part and terminal end folded, honeycomb on the outside" width="49%">

1. Fold both sides of the U part up by 90°, with the honeycomb on the outside. Fold the terminal end into an L.
2. Put the fan end into the U part, at the end with the round group of open honeycombs for the fan. The tongues go into the slots of the U part.

<img src="Images/psu/psu_03_fan_end.jpg" alt="Fan end locked into the folded U part" width="60%">

### Wire the PSU

Two cables go through the terminal end: the mains cable, and the DC cable to the [hardware brake resistor module](https://github.com/ChrGri/Diy_Hardware_BrakeResistor). Thread both **before** you connect them.

<img src="Images/psu/psu_04_thread.jpg" alt="Mains cable threaded through the round hole of the terminal end" width="49%"> <img src="Images/psu/psu_05_mains.jpg" alt="Mains cable connected to L, N and earth" width="49%">

3. Screw the two PSU holders to the back of the PSU, each with two M4×8 screws. The end with the larger M5 hole sticks out over the side of the PSU.
4. Set the input voltage switch on the side of the PSU to your mains voltage (230 V in Europe).
5. Screw the cable gland into the round hole and thread the mains cable through it. The photos show the cable without the gland. Do not leave it out: it keeps a pull on the cable away from the terminals.
6. Thread the DC cable through the slot next to it. It is not connected yet in the two photos above.
7. Connect both cables:

<img src="Images/psu/psu_06_wiring.jpg" alt="PSU terminals: brown and blue wire of the DC cable on +V and -V, mains cable on earth, N and L" width="100%">

| Cable | Wire | PSU terminal | Goes to |
| :--- | :--- | :--- | :--- |
| Mains | brown | `L` | mains plug |
| Mains | blue | `N` | mains plug |
| Mains | green/yellow | ⏚ (earth) | mains plug |
| DC | brown | `+V` | SR5100 diode, then `DC IN +` of the brake resistor module |
| DC | blue | `−V` | `DC IN −` of the brake resistor module |

8. Tighten the gland, then pull lightly on every wire. No wire may come loose, and no bare strand may stick out of a terminal.

> [!IMPORTANT]
> * The DC cable uses the same wire colours as the mains cable. Check twice that it sits on `+V` and `−V`, not on `L` and `N`.
> * The servo is not connected to the PSU directly. Its supply comes from the `DC IN` terminals of the brake resistor module, see the [wiring diagram](../../Wiring/PcbV8/wiring_diagram.svg).

### Close the Cover

<img src="Images/psu/psu_07_insert.jpg" alt="PSU in the cover, seen from the back with the two PSU holders" width="49%"> <img src="Images/psu/psu_08_exits.jpg" alt="Terminal end: mains cable through the round hole, DC cable through the slot" width="49%">

9. Lay the PSU with its front into the U part. The fan sits behind the round group of open honeycombs.
10. Push the terminal end into place. Its tongues go into the slots of the U part, the dovetails of its back wall into the notches at the back edge.
11. Screw the four M4×8 countersunk screws through the top and bottom into the side threads of the PSU. They hold the cover and lock both ends. The photo shows cap head screws. Countersunk screws sit flush.
12. Check the input voltage switch once more through the honeycomb.

<img src="Images/psu/psu_09_screws.jpg" alt="Side of the cover with two M4 screws and the input voltage switch behind the honeycomb" width="60%">

13. Screw the holders to the extrusion with the M5×15 screws and connect the DC cable to the brake resistor module.

---

<a id="driver-cover"></a>
## Step 15 — Driver Cover with PCB Bay (Optional)

<img src="Images/pcb_cover/pcb_cover_hero.jpg" alt="Pedal on the rig with the driver cover: servo driver and PCB V8 under one lid on top of the motor" width="100%">

| Parts | Qty |
| :--- | :---: |
| [`DriverCoverPcbTop`](STL/DriverCover/DriverCoverPcbTop.stl) (printed) | 1 |
| [`DriverCoverMotorBracket`](STL/DriverCover/DriverCoverMotorBracket.stl) (printed) | 1 |
| [`DriverCoverPcbLid`](STL/DriverCover/DriverCoverPcbLid.stl) (printed) | 1 |
| M3×16 countersunk screw (ISO 10642) | 1 |
| M3×10 countersunk screw (ISO 10642) | 1 |
| Thin stranded wire, for the servo signals | 9 pieces |

The printed cover replaces the plastic cover and the lid of the servo driver. It has the same shape as the original cover, only longer, and the PCB V8 sits in the front part on top of the motor. The wires between the servo and the PCB stay inside the cover. With this cover the PCB V8 case and the PCB spacers from step 12 are not needed.

The cover is printed in three parts:

* **Top part:** prints with the floor on the bed. Only the two ledges that carry the lid may need support.
* **Motor bracket:** prints with its front face on the bed.
* **Lid:** prints with the top face on the bed. The pin names are engraved 0.5 mm deep into the top face, so they print on the bed without support.

> [!WARNING]
> * Switch off the 36 V supply and unplug the servo and the USB cable before you open the servo driver. Wait a few minutes until all LEDs are off.
> * Soldering on the servo driver is at your own risk and may void its warranty. If you do not want to solder, use the plugs of the servo and lead the cables from outside through the slots in the side wall to the PCB.

### Prepare the PCB V8

Solder the PCB V8 as described in the [PCB V8 guide](../../Soldering_V8). The expansion terminal is not needed for the pedal and can stay empty.

<img src="Images/pcb_cover/pcb_cover_01_pcb_top.jpg" alt="Top side of the finished PCB V8, expansion terminal left empty" width="49%"> <img src="Images/pcb_cover/pcb_cover_02_pcb_back.jpg" alt="Back of the PCB V8 with the note to flash the software before connecting 36 V" width="49%">

> [!IMPORTANT]
> Flash the firmware over USB **before** you connect the 36 V supply for the first time. The same note is printed on the back of the PCB.

### Wire the Servo Driver to the PCB

1. Remove the plastic cover and the lid of the servo driver. Keep all screws.
2. Pull the green driver board with the connectors out of its sockets on the motor.
3. Solder nine wires to the back of the board: three to the pins of the RS232 connector and six to the pins of the signal connector. Make them long enough that both boards can lie next to each other as in the photos below. Cut the ends short and check that no solder joint touches the next one.

<img src="Images/pcb_cover/pcb_cover_03_solder.jpg" alt="Back of the servo driver board with three RS232 wires and six signal wires soldered to the connector pins" width="60%">

4. Connect the other ends to the screw terminals of the PCB:

<img src="Images/pcb_cover/pcb_cover_04_terminals.jpg" alt="PCB V8 with the RS232 wires and the six servo signal wires in the screw terminals" width="100%">

| PCB terminal | Servo pin | Wire in the photos |
| :--- | :--- | :--- |
| `RX` | RS232 TX | green |
| `GND` | RS232 GND | red |
| `TX` | RS232 RX | blue |
| `P+` | PUL+ | green |
| `P−` | PUL− | black |
| `D+` | DIR+ | blue |
| `D−` | DIR− | red |
| `A+` | ALM+ | green |
| `A−` | ALM− | black |

RX and TX are crossed. In the photo of the back, the RS232 pins from top to bottom are 5V (empty), TX, GND, RX and NC (empty). The signal pins from top to bottom are PUL+, PUL−, DIR+, DIR−, ALM+ and ALM−.

> [!IMPORTANT]
> Some colours are used more than once, and red is **GND** on the RS232 connector. Check every wire with a multimeter from the servo connector to the PCB terminal before you switch on the supply.

### Insert the Boards

<img src="Images/pcb_cover/pcb_cover_05_wired.jpg" alt="Servo driver board and PCB V8 connected with nine wires" width="49%"> <img src="Images/pcb_cover/pcb_cover_06_insert.jpg" alt="Both boards in the top part, with the wires in the bay next to the terminals" width="49%">

5. Put both boards into the top part. The pins of the driver board stick out at the open end. The rear mounting hole of the PCB goes onto the pin, the front hole lies on the dome.
6. Lay the wires under the PCB and into the space next to the screw terminals. They must not stick out over the side walls.

### Mount the Cover and Connect the Load Cell

7. Slide the motor bracket over the cables through the slot in its bottom bar, fit it at the back of the motor and screw it in with the original screws.
8. Put the top part on the motor. Push the pins of the driver board straight into their sockets, without bending them.
9. Screw the top part in with the two original screws at the ends of the rails.
10. Lead the load cell cable from outside through the side slot next to the load cell terminal and connect it:

<img src="Images/pcb_cover/pcb_cover_07_loadcell.jpg" alt="Open cover on the motor with the load cell wires in the load cell terminal" width="100%">

| PCB terminal | Load cell wire | Colour in the photo |
| :--- | :--- | :--- |
| `+` | S+ (signal +) | green |
| `−` | S− (signal −) | white |
| `G` | shield | yellow |
| `G` | E− (excitation −) | black |
| `5V` | E+ (excitation +) | red |

The wire colours differ between load cells. Check the label or the datasheet of your load cell.

### Close the Cover

<img src="Images/pcb_cover/pcb_cover_08_lid.jpg" alt="Closed cover, the load cell cable leaves through the side slot and is tied up in a coil" width="49%"> <img src="Images/pcb_cover/pcb_cover_09_side.jpg" alt="Finished pedal from the side with the closed cover on top of the motor" width="49%">

11. If you held the PCB with a screw in the front dome while wiring, as in the photo above, remove it.
12. Put the lid on. The cut-outs fit over the connectors of the driver.
13. Screw the M3×16 screw through the lid and the PCB into the front dome. Screw the M3×10 screw into the rear dome. The photos show other screw heads. Countersunk screws sit flush.
14. Coil up the rest of the load cell cable and fix it with a cable tie. Move the pedal by hand over the full travel: the cable must not be pulled or pinched.

### Plug In

<img src="Images/pcb_cover/pcb_cover_10_plugged.jpg" alt="Cover with the 36 V plug in the servo, the USB-C cable at the front and the green status LED" width="100%">

15. Plug the 36 V cable from the [hardware brake resistor module](https://github.com/ChrGri/Diy_Hardware_BrakeResistor) into the servo. Check the polarity against the lid: `36V` and `GND`.
16. Plug the USB-C cable in through the opening at the front. For the first start, follow the order under "Mounting and Power Up" in the [PCB V8 guide](../../Soldering_V8/README.md).

The lid shows the pin names of the PCB terminals and of the servo connectors, as printed on the PCB and the servo. The two small holes next to them give access to the `BOOT` and `RST` buttons of the ESP32: press them with a toothpick or a paper clip. The window between them shows the status LED.

---

The mechanical build is finished. Continue with the [electronics assembly](../../Soldering_V8) and the [software setup](../../FinalizingSoftware/README.md).
