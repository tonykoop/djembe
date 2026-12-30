# Stave djembe, revision B: response to the review

Nothing here has been built, loaded or spun. All figures come from the model, from published machine data where a source is named, or from hand calculation. No finding is closed: each one waits for the retest. "Provisional" marks a figure that is an estimate, not a tested limit.

**Files.** `build-plan.md`, `step/` (whole drum, plus one of each part), `reference/` (rough stave, sawing pattern and turning gauge, which belong to the jig set), `source/`, `files.sha256`. All STEP files were opened in a separate CAD kernel and passed its validity check. The whole-drum file holds 78 solids. The handle is 3 solids and the neck collar 2, since each is several ropes.

## Answers from the owner

| Question | Answer used |
|---|---|
| Lathe | Grizzly G0766, 22 in swing, 42 in between centers |
| Stave bevels | The CNC bevel carrier in the jig set |
| Already in hand | 3/16 in rope, rope puller and goat skin. No rating, size, thickness, origin or treatment was given, so the plan starts by checking them |
| Handle | Shoulder strap and hanging as well as hand carrying |

## One row for each finding

| ID | Verdict | What changed | Parts or steps | Still open |
|---|---|---|---|---|
| F01 | Agree | At the rim the old template missed the inner corner by 0.487 mm, and it was short everywhere above 16.3 in. The staves now use the jig set's pattern, whose inside line is 0.985 x finished inside radius - 0.08 in. Laid over each other as solids, the drawn blank leaves at least 0.064 in at the inner corners and 0.058 in at the middle of the outside. That overlay also caught a second fault: the foot's inside curled in over the last 1/4 in, up to 2.4 mm beyond the blank. The foot's inside now keeps its flare to the end. What still falls outside the blank is 0.009 cm3 of slivers along the two glue faces, which share the same planes. Both bevels are cut at one height, zeroed on the drum's axis. The rim round is now 9.525 mm (3/8 in) in the model and the steps | Staves, skin, steps 3 to 6, 18 and 19 | Measure saw drift (1/32 in is allowed) on nine trial staves, then the closed bore |
| F02 | Agree on revision A. Partly out of date: the steps had already moved to 16 in swing and 30 in centers | The turning setup is now the jig set's stepped plugs, 3/4 in through rod, pinned head nut and 6 in faceplate. Parting on the lathe is gone: scribe 1/16 in deep, then saw by hand off the lathe, since the waste ends are what hold the shell. See "Lathe stack" below | Steps 2, 18, 19 | Runout, balance, drive and speed. Start at about 100 rpm. The 300 rpm ceiling is provisional. A qualified turner must check it before power |
| F03 | Agree | The steps now stop at hand-snug (about 10 lb a strand) until a load test is passed. A scale goes in line with the puller, for the tail only. 50 lb a strand is a provisional ceiling only. Added checks after drying and each lap, and how to let the drum down. The "whole pull" claim about the weld is gone. See "Tuning load" below | Steps 1, 27 to 29 | Everything the finding asks for: tested limits of rope, hitch, skin, hoops, welds, seat and glued shell |
| F04 | Agree on the fold. The missing skin on the list was already fixed | See "Head fit" below. Both head rings are larger, the skin is drawn with its tail standing up inside the crown ring, and the skin grows from 18 to at least 21 in | Flesh ring, crown ring and wrap, skin, top hitches, steps 1, 24 to 26 | Rim mock-up with real wet and dry skin |
| F05 | Agree | The nominal gap is unchanged at 4.68 mm (0.18 in). The foot's largest allowed size drops from 7.90 to 7.80 in, so the least drawn gap rises from 2.78 to 4.05 mm. The slide check now comes after lacquer and wrapping: a 1/8 in rod must pass all round, and the foot wall must stay at least 1/2 in, measured 1 in up | Staves, main assembly, steps 12, 20, 22 | Gauge the real foot and ring |
| F06 | Agree about the handle. Agree that the lacing and lower-loop contacts are expected | The handle's lower end left the bottom ring. It now ties to its own two-turn collar round the neck, 24.9 mm from the nearest lower hitch. Its upper eye sits between two crown hitches, about 12 mm clear of both. The old 1.5 mm overlap is gone. A strap or hook clips to the loops at the two ends only. The steps now tie the lower loops with figure-eight knots, though the model still draws a whipped eye | Handle, new neck collar, steps 30, 31 | Carrying, strap and hanging are on hold until the load test in step 31. Its 60 lb is provisional |
| F08 | Agree | Boards, blocks and pitch are listed below. The halves are now glued round the jig set's formers, so no strap pulls on an open half. Seven strap heights are given, with 6 ft straps | Buy list, steps 4, 5, 13 to 17 | Real yield, dry fit and roundness |
| F07 | Agree | The display now reads "Air in the shell, estimate only: about 96 Hz. Not a tuning target". The steps ask for even taps at 16 places, within the load limit | Try it, step 29 | Tap test on a finished drum |
| F09 | Agree | Rods are cut 4 in long, rolled, then cut through the overlap. Each ring gets a size and roundness check after welding. The rope goes from 125 to 150 ft | Steps 7 to 12, buy list | Finished ring sizes, welds and rope use |

## Lathe stack (F02)

| Item | Needs | Machine |
|---|---|---|
| Length from the spindle shoulder to the end of the rod | 33.05 in, plus the live center | 42 in between centers [1] |
| Widest spinning part, the head plug's flange | 13.2 in | 22 in over the bed, 18 in over the tool rest base [1] |
| Rough shell, corner to corner | 12.35 in | the same |
| Radial room over the tool rest base | 2.4 in at the flange | 9 in radius |
| Spindle thread | A 1 1/4 in x 8 TPI faceplate | 1 1/4 in x 8 TPI, right hand [1] |
| Tailstock | An MT2 live center | MT2 [1] |
| Slowest speed | About 100 rpm | 100 to 1200 rpm in the low range [1] |

The live center's own length is not measured. The jig set draws its faceplate with a 1 1/8 in bore, which does not match this spindle.

**CNC router (affects F01).** The carrier needs the bit to lift 6 in above the bed and still cut at 4 3/4 in. The maker's sheet for the PRS5 Alpha 96-60 lists 8 in of plunge [2]. It gives no clearance under the gantry, so the lift is **unverified** and must be measured with the bit fitted.

[1] Grizzly, G0766 product page: https://www.grizzly.com/products/g0766
[2] ShopBot, PRS5 Alpha specification sheet, December 2024: https://shopbottools.com/wp-content/uploads/2024/12/PRS5AlphaSpecSheet_DEC2024.pdf

## Head fit (F04)

| Radial room, mm | Revision A | Revision B |
|---|---|---|
| Flesh ring bore to shell, bare | 2.03 | 3.03 |
| The same, with one 1.5 mm wet skin | 0.53 | 1.53 |
| Wrapped crown bore to shell | 6.10 | 8.90 |
| The same, less two 1.0 mm skins and one 4.76 mm rope | -0.66 | 2.14 |
| The same, less two 1.5 mm skins and one 4.76 mm rope | -1.66 | 1.14 |

So revision A could not have fitted the crown hitches over a folded tail without squashing the rope. Bare inside sizes are now 12.24 in (flesh) and 12.76 in (crown).

Skin needed, before stretch: 189.7 mm from the center to the flesh ring, 17.8 round it and 20 up to the trim line make 227.6 mm in radius, or about 17.9 in across. An 18 in skin leaves nothing to grip. Adding 25 mm of grip and 13 mm for off-center laying gives 20.9 in, so the plan asks for 21 in.

## Tuning load (F03)

- With the new crown ring, straight spans between ring centers rise 215.6 mm and shift 62.7 mm. 32 strands at tension T give about 30.7 T along the drum. The reviewer had 30.8 T.
- The provisional 50 lb a strand is therefore about 1,540 lb in total. It comes from the earlier estimate of 1,570 lb for the whole head. That estimate left out welds, hitches, skin, seams and local bending.
- The bottom ring does not sit on wood. It bears through the ropes of 16 hitches, so its support is 16 patches, not a full hoop. The loaded seat has not been worked out.
- **Test:** on a guarded rig, pull one lower return in the real rope round a spare ring on glued shell stock until something first slips, cuts, bends or opens. Repeat for the skin fold and for each welded hoop. Test a top loop too, with the crown ring, flesh ring and folded skin. Each loop carries two strands, so the provisional limit per strand is one sixth of the lowest loop result, never over 50 lb. The straight pull stops at half of that, since the weave adds tension.
- **Open, and new in revision B:** making the crown ring larger for F04 leaves its steel only about 0.01 in larger in radius than the flesh ring's outside (6.38 against 6.37 in). In revision A it was smaller (6.27 against 6.33 in), so the steel itself could not pass. Now the hitch rope, skin and cloth between the rings must hold it. Retest this with F03 and F04 on the top-loop sample.
- A woven strand is about 15% longer than a straight one in the model (9.2 against 8 in), so weaving could raise the pull well past the straight reading. A scale on the tail cannot show that. The steps now use a sideways weight test on a laced strand.

## Block layout (F08)

| Item | Figure |
|---|---|
| Boards, planed to 2 3/8 in | Zebrawood and sapele 27 x 7 in each, walnut and cherry 54 x 7 in each |
| Blocks | Six, 26 1/2 x 6 in, giving 3 zebrawood, 3 sapele, 6 walnut, 6 cherry. No spares |
| Pattern span and pitch | 3.587 in, three staves at 1 1/8 in pitch: 5.84 in of the 6 in |
| Thickest place along the pitch | 0.924 in at 15.5 in up, leaving 0.20 in for kerf |
| Width needed at the rough rim | 2.145 in of the 2.375 in |
| Strap heights above the finished foot | 0.8, 4.5, 9, 13, 16.25, 19.5 and 23.5 in |
| Rough perimeter at the head | 38.6 in |
| Trial half shell | A gap over 0.04 in at the rim fails |

## Drum sizes and jigs that the findings also affect

Only read and measured here. **Neither the family nor the jig set has been changed.** The "large" drum in the family is still the same as revision A.

| ID | 9 x 18 in | 10 x 20 in | 12 x 24 in (family copy) | Jig set |
|---|---|---|---|---|
| F01 | Yes: its own template leaves 0.07 mm at the inner corner, so nothing for drift | Yes: cuts in by 0.10 mm | Yes: cuts in by 0.49 mm | No: its patterns already carry the allowance. Router lift is unverified |
| F01, foot lip found here | Yes: the staves are drawn with the same inward curl at the foot | Yes, the same | Yes, the same: up to 2.4 mm beyond the jig set's blank | No: the drum should change, not the pattern |
| F02 | Yes: its steps still use 1/2 in rod plugs and near-parting. Sweep 9.3 in | Yes. Sweep 10.3 in | Yes. Sweep 12.35 in | Partly: the plugs fit this lathe by the published figures. The faceplate is drawn with a 1 1/8 in bore, not 1 1/4 in x 8 TPI. Its under 500 rpm limit has no tested basis |
| F03 | Yes: 24 strands, no measured limit | Yes: 28 strands | Yes: 32 strands | No |
| F04 | Yes: crown room is -0.66 mm with two skins and the rope. Skin listed as 15 in, needs about 18 | Yes: -0.66 mm. Listed as 16 in, needs about 19 | Yes: -0.66 mm. Listed as 18 in, needs 21 | Yes: ring steps still give 12.16 and 12.54 in for the 12 in drum, and the form's head tiers match those |
| F05 | Check after lacquer is missing. Drawn gap about 5.3 mm | The same. About 5.1 mm | The same. 4.68 mm | No |
| F06 | Yes: handle is 0.8 mm from a lower hitch, and is tied to the bottom ring | Yes: 0.7 mm | Yes: 0.7 mm | No |
| F08 | Yes: open halves are pulled round with band clamps, no stations | Yes | Yes, and it planes 10/4 to 2 1/4 in, while the jigs need 2 3/8 in | No: it supplies the formers and strap heights |
| F07 | Yes: bass figures read as results | Yes | Yes | No |
| F09 | Partly: rods are already cut 4 in long, but there is no size check after welding | The same | The same | Partly: it measures the inside, but gives no roundness limit |
