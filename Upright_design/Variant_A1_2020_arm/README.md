# Upright pedal (concept)

> [!WARNING]
> Concept, not built or tested yet. The strength figures are hand calculations, not FEA.

Servo and rail stand vertically behind the pedal, and a short load cell link pushes the sled down. The pedal arm is made of two 2020 extrusions, the rest is 3D printed.

| At rest | Fully pressed |
| --- | --- |
| <img src="Images/side_rest.png" width="400"> | <img src="Images/side_pressed.png" width="400"> |

## Comparison with the current design

| | Current (V3) | Upright |
| --- | --- | --- |
| Length incl. heel rest | 472 mm | **302 mm** |
| Height | 251 mm | 365 mm |
| Foot travel at 187 mm / sled travel | 55 mm / 60 mm | 55 mm / 58 mm |
| Foot force per sled force, start → end | 1.12 → 1.01 | 1.45 → 0.85 |
| Foot force at full press, iSV57T-130S, continuous / peak | 514 / 1542 N | 435 / 1304 N |
| Same with iSV57T-180S | 685 / 2056 N | 580 / 1739 N |
| Link force per foot force, max | 1.05 | 1.23 |

Servo figures: 0.45 Nm (130S) and 0.6 Nm (180S), peak = 3 × continuous, 5 mm pitch, 90 % efficiency.

## Loads at 1300 N foot force, fully pressed

| Location | Load | Result |
| --- | --- | --- |
| 2020 arms, centred press | 1053 N at the pivot | 3 MPa, almost no bending |
| 2020 arms, press 50 mm above or below the centre | 65 Nm over both arms | 45 MPa |
| 2020 arms, press 40 mm off to the side | 52 Nm torsion | 56 to 130 MPa |
| Link pin M8 | 1599 N | 161 MPa |
| Printed lugs of the link | 1599 N | 8 MPa bearing pressure |
| Pivot hole in the side plate, 40 mm off to the side | 1340 N | 19 MPa bearing pressure |
| Front floor screws | tipping | about 750 N for the pair |

The 2020 section in the CAD has W = 748 mm³. Light profiles have less.

## Pedal kinematic settings

| Config field | Value |
| --- | --- |
| `lengthPedal_a` (link) | 95 |
| `lengthPedal_b` (pivot to link joint) | 177 |
| `lengthPedal_c_horizontal` (along the rail) | **-102** |
| `lengthPedal_c_vertical` (across the rail) | 145 |
| `lengthPedal_d` | 10 |

> [!IMPORTANT]
> The firmware currently rejects `c_horizontal` below 50 (plausibility check in `ESP32/src/Main.cpp`). The kinematic formulas themselves work with the negative value.

## Parts

Printed in PETG-CF: [left](STL/SidePlate_left.stl) and [right side plate](STL/SidePlate_right.stl) (251.5 × 171 mm, needs a 256 mm bed), [rail carrier](STL/RailCarrier.stl), [arm foot](STL/ArmFoot.stl), [arm head](STL/ArmHead.stl), [sled fork](STL/SledFork.stl), [heel rest](STL/HeelRest.stl). The faceplate and side guards are the existing ones.

| Bought part | Quantity |
| --- | --- |
| Servo, LKN60/KK60 rail, coupler, DYLY-107 load cell | as in the current design |
| 2020 extrusion, 213 mm, cross-drilled 5.3 mm as in the CAD | 2 |
| Rod end M8 male, 42 mm from eye to thread end | 2 |
| M8 nut, for locking the rod ends | 2 |
| 608-ZZ bearing | 4 |
| M8×110 screw + nut (pivot) | 1 |
| M8×50 screw + nut (link) | 2 |
| M5×30 screw (arm foot and head 8, faceplate 4) | 12 |
| M5×25 screw (side plates) | 12 |
| M5×20 screw (rail) | 4 |
| M5×16 screw + washer (sled fork) | 4 |
| M5 nut | 24 |
| M6 screws for mounting to the rig | 6 |

Small screws are not modelled. The PCB case, cable routing and rail cover are not designed yet.

CAD: [SolidCraft](CAD/UprightPedal.sc), [STEP](CAD/UprightPedal.step)
