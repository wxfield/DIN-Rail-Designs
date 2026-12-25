# LP90 v4.9 assembly guide

The LP90 puts a Libre Computer AML-S905X-CC V1 (Le Potato) on a 35 mm DIN rail. The clamp locks to the deck with two slide-in keys. Each port cover has a finished outer face and a spring carrier. The two pieces print flat, then join with heat-staked pins. All three covers can be serviced without removing the board.

[Printable guide](../Assembly/LP90-v4.9-Assembly.pdf) · [Download the two print jobs](http://100.79.179.78:30008/wxfield/DIN-Rail-Designs/releases/download/v4.9/LP90-v4.9-X1C-PLA.zip) · [SolidCraft model](../CAD/LP90-v4.9.sc) · [Exploded model](../CAD/LP90-v4.9-Exploded.sc) · [STEP](../CAD/LP90-v4.9.step)

![Exploded SolidCraft assembly showing the pane, surround, hood, port pairs, deck and screws](01-Exploded.png)

## 1. Gather hardware and identify the parts

| Quantity | Hardware | Location |
| ---: | --- | --- |
| 5 | Plain M3 × 0.5 hex nuts, 5.5 mm across flats and 2.4 mm thick | Four in hood 02 at the print pause and one in guide 15 during assembly |
| 4 | Fully threaded M3 × 35 mm button-head screws | From the DIN side through deck 01 into the hood |
| 1 | M3 × 12 mm flat-point socket set screw | Sliding jaw adjuster |
| 4 | M2.5 × 6 mm screws | Board pads with 2.1 mm pilots. Check actual depth before tightening. |

Have a flat support and a clean flat soldering-iron tip ready for the covers. Use plain nuts without flanges or locking collars. Check the hardware against the pockets before printing. The deck measures 90 × 71 mm. Allow 62 mm overall height with the pane, plus clearance for the outside legs, cables and adjuster.

![Orthographic views of the rear IR opening, HDMI side, USB front, DIN clamp, window and opposite side](02-Orthographic.png)

## 2. Print the two plates

The sliced files use a Bambu Lab X1 Carbon, 0.4 mm nozzle, Textured PEI Plate and Generic PLA. Check the printer, plate, filament slot and Preview before starting. Both plates use a 0.20 mm first layer, four walls and 25% gyroid, with no supports, raft or brim. Leave the thin features on the parts intact.

| Print in order | Contents | Layers after the first | PLA | Slicer estimate |
| --- | --- | ---: | ---: | ---: |
| [01 Structure](../Print/01-Structure-X1C-PLA.gcode.3mf) | Eight parts, including hood and DIN clamp | 0.20 mm | 62.67 g | 2 h 41 min plus pause |
| [02 Port covers](../Print/02-Port-covers-X1C-PLA.gcode.3mf) | Three matched A/B pairs | 0.08 mm | 12.90 g | 1 h 29 min |

**The plate number and the part number are different.** Part 02 is the hood, printed on plate 01. It sits at the front left. Keep each row of plate 02 together, with spring carrier A on the left and face B on the right. The side pair is nearest the front of the bed.

![Bed maps with four amber nut pockets on plate 01 and three paired rows on plate 02](00-Plates.png)

For other equipment, use the oriented [STLs](http://100.79.179.78:30008/wxfield/DIN-Rail-Designs/src/tag/v4.9/Print/STL) or [editable projects](http://100.79.179.78:30008/wxfield/DIN-Rail-Designs/src/tag/v4.9/Print/Editable) and slice for the actual machine. Check the last fully open pocket layer in Preview. A change in layer height, orientation or profile may change the pause layer.

## 3. Drop four nuts into hood 02

**Plate 01 already pauses once, after layer 47 finishes at 9.40 mm and before the first extrusion on layer 48.** The slicer can show the pause on layer 48. Do not add a duplicate.

![Roof-down hood at the pause, with four nuts and an enlarged view of a single hex pocket](03-Hood-nuts.png)

1. Wait for the toolhead to park. Keep the build plate in place.
2. Lower one nut flat into each of the four open hex pockets. The threaded holes point straight up. **Keep the fifth nut aside.**
3. Check all four nuts sit flat below the printed rim. If any nut rocks or protrudes, stop and correct the fit before resuming.
4. Remove tools and loose hardware. Resume the print. Layer 48 begins closing the pockets.

[Open the hood exactly at the pause in SolidCraft](../CAD/Hood-at-pause.sc)

## 4. Capture the fifth nut and build the DIN clamp

![The fifth nut stands on edge in the guide, aligned with the horizontal screw. The carrier keys enter above the deck.](04-DIN-guide.png)

1. Hold guide 15 open side up. Stand nut 5 on one flat and drop it into the slot. Its thread runs **horizontally**, in line with the screw. Start the M3 × 12 adjuster from the outside by hand. Leave its tip clear.
2. Put one-dot jaw 05 in the guide with the step facing deck 01 and the fork toward the adjuster. Fit fixed hook 14 and the loaded guide into the deck from the DIN side. The deck closes the nut slot.
3. From the board side, slide hook key 16 and guide key 17 outwards from the centre until both arms on each key latch. Check each keeper is seated before fitting the board.
4. Try a loose rail. Engage the fixed hook, slide the jaw against the other lip and advance the screw gently to contact. Stop if the guide flexes. To release, support the case, back out the screw and retract the jaw by hand. The screw pushes only.

[Guide nut detail](../CAD/Guide-nut-installation.sc) · [Exploded carrier](../CAD/Carrier-exploded.sc)

## 5. Mount the board and window

![SolidCraft views of the V1 board above the mounting pads, and the six-hook window above the hood](05-Board-window.png)

1. With power disconnected, lower the board onto all four pads. Face USB and Ethernet toward 11 and HDMI toward 06. Start all four board screws before tightening lightly. Check the board rests flat.
2. With hood 02 still off the deck, press surround 03 evenly into the roof. Look underneath and verify all six shoulders have returned under the ledges. Stop if a spring binds or turns white.
3. Lower the hood squarely. Insert the four M3 × 35 screws from the DIN side and tighten gradually in a diagonal sequence. If a screw bottoms out early, check the nut and screw length. Keep the clear pane off until the dry fit is complete.

## 6. Heat-stake the three covers

The two pins belong to face B. The four moving clips belong to carrier A. Match the printed numbers and use both halves from v4.9 for each cover. Earlier locating pins and sockets do not match every new hole.

![Inside views showing both pins on the side, front and rear, followed by sections through an unformed pin, a flat tip and a finished head](06-Heat-staking.png)

1. Work off the enclosure, away from electronics. Support the finished face flat, outside down. Press A over the two pins. Check the seam and port openings. Each 2.2 mm pin should project about 0.48 mm through its 2.6 mm hole.
2. Hold the halves flush. Briefly touch the exposed end with a clean, flat iron tip and spread it over the edge of the hole. Keep heat off the springs. Let the joint cool under light pressure before moving it. Repeat for the other pin.
3. Aim for a low, continuous head about 3.2 mm across and 0.2 mm high. The clearance check allowed up to 3.4 mm across and 0.35 mm high. Verify both heads overlap their holes and all four clips return freely. No adhesive is needed between A and B.

## 7. Fit, test and service the covers

![Front, HDMI side and rear of the assembled case](07-Finished.png)

Press each cover squarely into the opening from outside, pushing on the fixed rim. Check the upper shoulders and lower catches have seated, then check for rocking. Give the supported case a light tap over a bench. Try the actual cables and card. The rear IR opening retains its original width and bottom edge and extends 2 mm upward. Test the remote before and after fitting the clear film.

**To remove a cover**, disconnect power and cables. Support the case and loosen all four hood screws evenly. Hold the covers down on the deck and lift the hood about 1.2 mm to free the upper hooks. Ease the selected rim straight out as the lower ramps flex. Avoid prying on the heat-staked joint. Remove the covers before lifting the hood away completely.

## 8. Finish the sheet parts

Use the [six DXF patterns](http://100.79.179.78:30008/wxfield/DIN-Rail-Designs/src/tag/v4.9/Print/Sheets) in millimetres. Fit the screens inside at the vents, keeping the spring slots free. Apply USB film 07 and rear film 08 outside. Check plug clearance, access to the card and IR operation. Bond clear pane 04 to the surround last. The pane is 41 × 66 × 1.5 mm.

The notch in rear screen 13 clears the taller IR opening. Looking from **inside** with the vents up, the 6.0 × 0.8 mm notch goes on the lower edge, centred 17.14 mm from the right side. Existing mesh can be trimmed to match.

## What was checked

The original one-dot jaw gripped the test rail and the hood nut insertion worked in PLA. A separate window coupon survived 25+ clip cycles. The revised front and side pairs were printed and fitted successfully. The revised rear IR alignment and a full build from the two release jobs still need a physical check.

SolidCraft found no interference among the 30 enclosure bodies. The imported reference board had incomplete geometry for part 1101 and a small area discrepancy for USB00_1. Check the actual board before closing up. There is no tested vibration, thermal, load or ingress rating.
