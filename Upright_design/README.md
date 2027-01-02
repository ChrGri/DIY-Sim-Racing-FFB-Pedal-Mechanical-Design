# Upright pedal (concept)

> [!WARNING]
> Concept, not built or tested yet. The strength figures are hand calculations, not FEA.

Servo and rail stand vertically behind the pedal, and a short load cell link pushes the sled down. The pedal arm is one printed part with 10 mm deep triangular pockets on both sides and a closed core. The faceplate, the side guards and the TPE adapters that damp vibration at both ends of the link are unchanged parts of the current design. An optional heel rest is screwed to the arm and moves with it.

| At rest, with a size EU 46 shoe | Fully pressed |
| --- | --- |
| <img src="Images/side_rest.png" width="400"> | <img src="Images/side_pressed.png" width="400"> |
| <img src="Images/iso_front.png" width="400"> | <img src="Images/iso_rear.png" width="400"> |

The TPE adapters are teal in the pictures.

## Comparison with the current design

| | Current (V3) | Upright |
| --- | --- | --- |
| Length with heel rest / without | 472 mm / – | **341 / 246 mm** |
| Height | 251 mm | 363 mm |
| Width of the frame / over the side guards | | 86 / 120 mm |
| Foot travel 187 mm above the pivot / sled travel | 55 / 60 mm | 54 / 59 mm |
| Foot force per sled force, start → end | 1.12 → 1.01 | 1.39 → 0.92 |
| Foot force at full press, iSV57T-130S, continuous / peak | 514 / 1542 N | 467 / 1400 N |
| Same with iSV57T-180S | 685 / 2056 N | 622 / 1867 N |

Servo figures: 0.45 Nm (130S) and 0.6 Nm (180S), peak = 3 × continuous, 5 mm pitch, 90 % efficiency.

## Heel rest

There are two shapes, as in the current design. Both use the same four M5×25 screws at the bottom of the arm, so print the one you like:

| [Wide](STL/HeelRest.stl), 92 mm inside at mid height | [Tight contour](STL/HeelRestTightContour.stl), 72 mm inside |
| --- | --- |
| <img src="Images/iso_front.png" width="400"> | <img src="Images/heel_rest_tight.png" width="400"> |
| Open cradle with a flat floor. Reaches 112 mm in front of the pivot. | The heel is held from the back and the sides. The cup has the 36 mm corner radius of `HeelRestTightContour` of the current design, its back is parallel to the arm. Reaches 97 mm in front of the pivot, the pedal is then 326 mm long. |

Both clear the rig by 4 mm at rest and rise when the pedal is pressed. The floor is 6 mm and the rear wall 8 mm thick, the honeycomb on the outside is 2 mm deep. Both print without supports, and the layers run along the main bending load. Standing on it with 800 N, 50 mm in front of the arm, gives about 10 MPa in the wide cradle and 525 N per upper screw.

With a size EU 46 shoe the toes reach about 22 mm above the faceplate with the heel rest. Without it, with the heel on the rig, it is about 10 mm.

## Mounting to the rig

The pedal is held by two slotted angle brackets per side, like the current design. They are screwed into the side plates from the outside with M6 screws. The holes sit 15 mm above the rig, the same height as the side slot of a 30 mm profile. The brackets rest on the raised lines and the rings around the holes, the hexagons are 2 mm deep recesses.

There is a hole every 20 mm, 53 to 233 mm behind the front edge of the side plate. Between 73 and 173 mm the screws go into the bracket block behind the plate, at 53 mm into the cross brace and at 233 mm into the rail carrier: use M6×30. The holes at 193 and 213 mm only go through the 12.5 mm plate, use M6×16 there. The lengths suit brackets about 3 mm thick.

For cross profiles 160 mm apart, use the holes at 73 and 233 mm. The rear end of the frame then sits on the rear profile, where the pedal presses down, and both screws go deep into the plastic. Each front bracket has to hold about 0.95 kN upwards at 1800 N foot force. The holes at 53 and 213 mm also fit, but the rear screw only has the 12.5 mm plate.

## Bearings and shafts

All joints use 5×16×5 mm bearings (625-2RS), the size found in most V-slot gantry wheels, two per wheel. Measure yours first: some small wheels use 5×10×4 mm bearings (MR105), which do not fit.

The static rating of a 625-2RS is only 440 to 670 N depending on the maker, so each joint shares the load between three bearings.

| Load per bearing, fully pressed | 466 N (47.5 kg) foot force | 1300 N | 1800 N (180 kg) |
| --- | --- | --- | --- |
| Link, both ends | 180 N | 490 N | 680 N |
| Pivot, press 40 mm off to the side | 180 N | 510 N | 710 N |

At 1300 N the cheapest bearings are slightly over their static rating, at 1800 N all of them are. They will not break at once, but they can get dents and run rough.

The pivot runs on one M5×80 cylinder head screw with a nut. It goes through the side plate, a steel sleeve, a shim, three bearings and a shim on each side, and through the middle lug of the cross brace. The nut clamps the sleeves, shims and inner bearing rings together. With the screw pulled out and the upper TPE adapters unscrewed, the arm comes out without removing the side plates. The sleeves stand 2.5 mm out of the plates and keep the arm clear of them. The gap between the lug and the arm is 2 mm per side.

Use a screw of grade 10.9 or 12.9 with a smooth shank of about 58 mm. Hardware stores often only sell 8.8 or stainless A2-70. An 8.8 screw reaches its limit at about 1050 N with the foot 40 mm off, a stainless one earlier. The bearings on the nut side sit partly on the thread. Calculated bending stress there at 1800 N: about 380 MPa with the foot centred, about 1100 MPa with the foot 40 mm off towards the nut, which is more than a 10.9 screw can take. 1500 N that far off is about the limit. On the shank side it is about 630 MPa.

The link joints run on smooth 5 mm shafts of hardened steel (precision shaft or dowel pin), with no thread in the bending zone. At 1800 N their bending stress is about 950 MPa. Two printed caps each hold them, pressed on and secured with a drop of glue. Steel sleeves with 8 mm outer and 5 mm inner diameter adapt them to the TPE adapters.

## Height of the link joint on the arm

The link pushes at an angle, so its line of action meets the faceplate higher than the joint itself. Largest bending moment in the arm at 1300 N, fully pressed:

| Foot force acts at (above the pivot) | Joint at 192 mm (this design) | Joint at 224 mm |
| --- | --- | --- |
| 187 mm, ball of the foot | 25 Nm | 59 Nm |
| 205 mm | 5 Nm | 48 Nm |
| 224 mm, centre of the faceplate | 20 Nm | 28 Nm |
| 250 mm, toes | 53 Nm | 12 Nm |

## Loads at 1800 N (180 kg) foot force

| Location | Load | Stress or margin |
| --- | --- | --- |
| Link | 2.0 kN | |
| Rail, pushed to the rear | 1.3 kN at rest, 0.6 kN fully pressed | Five M5×80 screws between the side plates and the rail carrier, about 410 N each for the whole link force at 1800 N, 14 MPa bearing pressure in the side plate |
| Side plates, rear lower corner | 2.5 kN for both plates | about 3 MPa compression, buckling at about 17 MPa |
| Arm, press 40 mm off to the side | 72 Nm torsion | |

The sloped free edge of the side plates is in tension and cannot buckle, the compressed rear edge is supported by the rail carrier. The values are for PETG with a stiffness of 2 GPa.

The servo limits the force as well: 1400 N peak with the 130S and 1867 N with the 180S, fully pressed.

The off-centre press is the critical case for the printed arm. Test it with low force first and increase it in steps.

## Pedal kinematic settings

| Config field | Value |
| --- | --- |
| `lengthPedal_a` (link) | 109 |
| `lengthPedal_b` (pivot to link joint) | 196 |
| `lengthPedal_c_horizontal` (along the rail) | **-100** |
| `lengthPedal_c_vertical` (across the rail) | 160 |
| `lengthPedal_d` | 0 |

The exact value for `d` is -9, but the SimHub plugin resets negative values to 60. With 0, the force at the foot is about 5 % higher than displayed.

> [!IMPORTANT]
> The firmware currently rejects `c_horizontal` below 50 (plausibility check in `ESP32/src/Main.cpp`). The kinematic formulas themselves work with the negative value.

## Printed parts

All parts fit a 256 × 256 mm bed. Suggested material: PETG-CF or stronger with at least 5 walls, TPE 83A for the adapters.

| Part | Orientation |
| --- | --- |
| [Pedal arm](STL/PedalArm.stl) | on its side, rotated 45° on the bed; supports in the pivot gap and the adapter pocket, the triangular pockets need none. The web between the two TPE adapters keeps 3 mm clearance to the load cell link |
| [Left](STL/SidePlate_left.stl) and [right side plate](STL/SidePlate_right.stl) | flat inner face down (246 × 179 mm), hexagons and screw recesses up, no supports. 12.5 mm thick, so all screw heads and nuts are sunk |
| [Bracket block](STL/BracketBlock.stl), one part from side to side | floor side down, no supports |
| [Cross brace](STL/CrossBrace.stl) | floor side down |
| [Heel rest](STL/HeelRest.stl) or [heel rest, tight contour](STL/HeelRestTightContour.stl) (optional) | floor side down, no supports |
| [Rail carrier](STL/RailCarrier.stl) | rear face down |
| 2 × [spacer](STL/SpacerTube.stl) | lying on one flat side; the end with the wider hole goes to the screw head |
| 4 × [shaft cap](STL/ShaftCap.stl) | closed side down |
| 2 × [load cell link](STL/LoadCellLink.stl) | flat, open side of the screw seat up, no supports |

The bearing seats are 16.05 mm. Print a test ring first.

Unchanged parts of the current design:

- [Faceplate](../MechanicalDesign_11_20215/Build/STL/Faceplate/Faceplate.stl) and 2 × [side guard](../MechanicalDesign_11_20215/Build/STL/Faceplate/SideGuard.stl)
- 2 × [upper TPE adapter](../MechanicalDesign_11_20215/Build/STL/UpperLoadcellArmAdapter/8mmUpperAdapter%20v4.stl)
- 2 × [lower TPE adapter](../MechanicalDesign_11_20215/Build/STL/LowerLoadcellArmAdapter/8mmLowerAdapter_v3.stl) (left and right in one file)

## Bought parts

[Schraubenliste.pdf](Schraubenliste.pdf) (German) shows every screw, nut and washer in real size and where it goes.

The pedal needs no threaded inserts, and nuts only on the eight M5×80 screws that go from side plate to side plate. All other screws cut their own thread into the plastic, as in the faceplate of the current design. Hole diameters: 4.7 mm for M5, 5.6 mm for M6. The two M8 screws go into the metal thread of the load cell. Stop turning as soon as a screw is firm, or the thread will strip.

| Part | Quantity |
| --- | --- |
| Servo, LKN60/KK60 rail, coupler, DYLY-107 load cell | as in the current design |
| 625-2RS bearing | 12 |
| Hardened steel shaft 5 mm, 55 mm long (link joints) | 2 |
| Steel sleeve 8 × 5 × 15 mm (link joints) | 4 |
| Steel sleeve 8 × 5 × 8 mm (pivot, in the side plates) | 2 |
| M5 washer, 10 × 5.3 × 1 mm (under the heads of the M5×80 8, as shims at the pivot 4) | 12 |
| M8×16 cylinder head screw (link to load cell) | 2 |
| M5×80 cylinder head screw (rail carrier 5, spacers 2, pivot 1; the pivot one in grade 10.9 or 12.9) | 8 |
| M5 nut, 4 mm high (for the M5×80) | 8 |
| M5×45 cylinder head screw (upper holes of the upper TPE adapters, through the arm into the faceplate) | 2 |
| M5×30 cylinder head screw (lower holes of the upper TPE adapters 2, top of the faceplate 2) | 4 |
| M5×25 cylinder head screw (lower TPE adapters to sled 4, heel rest 4) | 8 |
| M5×20 cylinder head screw (side plates to cross brace 4, side plates to bracket block 8) | 12 |
| M5×20 countersunk screw (side guards, as in the current design) | 6 |
| M5×16 cylinder head screw (rail to rail carrier) | 4 |
| M4×16 cylinder head screw (servo) | 4 |
| M6×30 or M6×16 cylinder head screw with washer (brackets, see above) | 4 |
| Slotted angle bracket | 4 |

<img src="Images/loadcell_link.png" width="400">

Load cell link: turn both M8×16 screws loosely into the load cell, then slide the two printed links over them from the side. Tighten the screws with a 6 mm hex key through the hole in the bearing seat, and press in the bearings afterwards. The bearings cover the hole.

Assemble the link and the sled joint before the side plates, they cover the lower shaft. All screws in the side plates have cylinder heads, and heads and nuts are fully sunk. The M5×80 screws go from one side plate to the other, with their heads alternating between the sides. In the rail carrier and the spacers they also cut a thread into the far end. Put a washer under each head. The nuts sit without a washer in 5.5 mm deep hexagonal pockets that keep them from turning, so you only need a 4 mm hex key. M5×70 without a nut also works for the rail carrier and the spacers, but not for the pivot. They alone hold the rail carrier against the side plates, about 410 N per screw at 1800 N foot force, so tighten all five. The PCB case, cable routing and rail cover are not designed yet.

In the CAD model the sled overlaps the motor block by 3 mm at rest. The usable travel may be about 56 mm instead of 59 mm, measure it on your rail.

CAD: [SolidCraft](CAD/UprightPedal.sc), [STEP](CAD/UprightPedal.step). The tight heel rest is the hidden body "Fersenauflage eng" in the SolidCraft file and a [separate STEP file](CAD/HeelRestTightContour.step).

## Other variants

- [Arm made of 2020 extrusions](Variant_A1_2020_arm/README.md)
- [Lever block low on the arm](Variant_B_lever/), lower foot force
