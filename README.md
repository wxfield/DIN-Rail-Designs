# LP90 v4.9 · Le Potato DIN rail enclosure

A modular enclosure for the Libre Computer AML-S905X-CC V1 on 35 mm DIN rail. A screw-adjustable jaw grips the rail. The board sits on four pads under a vented hood with a snap-in window. The three port covers print flat and clip in after heat-staking.

[Download the X1 Carbon print kit](http://100.79.179.78:30008/wxfield/DIN-Rail-Designs/releases/download/v4.9/LP90-v4.9-X1C-PLA.zip) · [Assembly wiki](http://100.79.179.78:30008/wxfield/DIN-Rail-Designs/wiki) · [Printable guide](Assembly/LP90-v4.9-Assembly.pdf) · [Illustrated instructions](Assembly/Guide.md)

![Two views of the assembled LP90](Assembly/07-Finished.png)

## Print two plates

The kit includes two sliced jobs, the five-page assembly guide and six DXF sheet patterns. Use the sliced files with an X1 Carbon, 0.4 mm nozzle, Textured PEI Plate and Generic PLA. Confirm your setup in Preview. Both plates print without supports, raft or brim.

| Job | Parts | PLA | Estimated time |
| --- | --- | ---: | ---: |
| [01 Structure](Print/01-Structure-X1C-PLA.gcode.3mf) | Deck, hood, window surround and DIN hardware | 62.67 g | 2 h 41 min plus pause |
| [02 Port covers](Print/02-Port-covers-X1C-PLA.gcode.3mf) | Side, front and rear in matched pairs | 12.90 g | 1 h 29 min |

**Five plain M3 nuts.** When job 01 parks after layer 47, put one nut in each of the four hood pockets before layer 48 starts. Keep the fifth for the DIN guide. Job 02 has no pause. The [plate map](Assembly/00-Plates.png) identifies every part.

[Editable Bambu Studio projects](Print/Editable) · [14 bed-oriented STLs](Print/STL) · [Glazing, films and screens](Print/Sheets)

## Explore in SolidCraft

[Assembled model with drawing](CAD/LP90-v4.9.sc) · [Exploded enclosure](CAD/LP90-v4.9-Exploded.sc) · [Exploded carrier](CAD/Carrier-exploded.sc) · [Six-view A3 drawing](CAD/LP90-v4.9-Orthographic.svg) · [STEP](CAD/LP90-v4.9.step)

![Exploded enclosure with port pairs and captive hardware](Assembly/01-Exploded.png)

The CAD files include simplified fastener envelopes. The board appears in the assembly illustrations as a placement reference. The printable geometry is in Print/STL.

## Build status

v4.9 combines the R4.6 one-dot jaw, M3 hood and tapered window clips with the R4.8 split covers. It keeps the successful front and side fit, adds the taller rear IR opening to the release and replaces the original supported covers in the print plan. The revised rear and a complete run of these two jobs still need physical confirmation.

[Verification data](Checks/verification.json) · [SHA-256 file manifest](SHA256SUMS)
