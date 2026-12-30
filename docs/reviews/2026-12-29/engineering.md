# djembe-B | Head retention before committing steel

**Hold ring manufacture and loading.** For the 12 × 24 in drum, first ask whether the bare hoops provide a geometric stop even if the intervening soft stack loses thickness. Require strictly positive steel overlap at worst dimensions before relying on that mechanism. This is a necessary screen for a steel stop. It cannot establish loaded retention.

## Radial section and tolerances • F04, F10

From the STEP assembly 1.1 and 1.21, use half the X span for outer radius and half the Z span for wire radius. Both wires have radius 3.175 mm. Crown outer radius 168.375 gives bore radius 162.025. Flesh outer radius is 161.775. The two source circles independently give the same dimensions from center radii 165.20 and 158.60 mm.

Overlap = flesh OD/2 − crown ID/2 = **−0.250 mm**. With parallel concentric rigid circles, translation through the flesh hoop plane leaves radial clearance. Rounded shop IDs give (12.24 + 0.50 − 12.76) × 25.4/2 = −0.254 mm. Agreement to 0.004 mm reflects rounding. Equal bore and OD is the zero-reserve limit. Steps 8 and 10 allow four readings spanning 1/16 in around the mean. Illustrative symmetric diameter deviations of ±1/32 in on each hoop, opposing at one axis, shift local overlap by ±0.794 mm, giving −1.044 to +0.544 mm. This is a sensitivity case, neither a complete ovality bound nor a prediction of passage for noncircular hoops.

The wrap alone reduces bore radius to 161.30 mm and restores 0.475 mm nominal overlap with bare flesh steel. The modeled skin roll extends to 162.775 mm. At the drawn heights the centers differ by 12.35 mm vertically. Passage requires motion and compression. Static clearance of steel therefore does **not** predict actual slip. An alternative pair must preserve installation clearance for wet material and hitches as well as retention. First compare tolerance sections and actual finished hoop dimensions, then seek qualified review of a representative folded rim through wet, dry and asymmetric states with measured travel and slip.

## Straight returns • F03

Check the response's 30.7 T axial estimate to its displayed precision before using it for demand accounting. Read lower and upper center radii r = 108.24 and R = 165.20 mm at z = 365.76 and 581.31 mm (1.23 and 1.21). Sixteen staggered returns give a = 11.25°. For a lower return, x outward, y tangential and h upward in mm,

    x = R cos(a) − r = 53.786
    y = R sin(a) = 32.229
    h = 215.55
    L = sqrt(x² + y² + h²) = 224.485
    F = ((T1 + T2)x, (T1 − T2)y, (T1 + T2)h) / L

With T in N, equal legs sum to 32hT/L = 30.726T N axially across the drum. Opposite end reactions balance this internal demand. In the vertical limit the factor is 32. Holding heights and radii fixed, offsets of 0° and 22.5° give 30.938 and 30.124. One illustrative unequal dry return at T and 0.5T gives (0.359, 0.072, 1.440)T N. The tangential component persists locally. With both legs between zero and T, axial demand per return is bounded by 1.9204T and absolute tangential demand by 0.1436T for these directions. T itself is unknown. Real endpoints move, and diamonds change directions. A scale on the tail or transverse deflection on one straight span cannot bound every return without calibration. Require qualified assessment of loaded contacts, unequal strand measurements and failure margins before any loading. No operating limit follows.

## Claim grades

Scores in order are model_fit, input_quality, verification, reproducibility, validation, uncertainty, applicability.

| B quantity | Acceptance | Grade | Scores | Main limitation and next evidence |
|---|---|---|---|---|
| Bare concentric steel stop before fabrication | Not met | E3 | 3,3,3,3,0,2,3 | Recomputed from geometry and rounded plan. Same design provenance, no independent shop metrology. Measure full profiles after finishing. |
| Straight axial multiplier before sizing | Met at one decimal | E3 | 2,3,3,3,0,2,2 | Independent replay differs by +0.026. Verify actual endpoints and leg forces through drying and weave. |
| Loaded retention and allowable strand force | Undetermined | E0 | 0,0,0,0,0,0,0 | No measured capacities or qualified loaded seat model. |

## Replay

From the export, with the review work directory denoted by W, ran Python 3.12.3 with OCP 7.8.1.1 from the supplied environment. Its default launcher selected Python 3.14, so the matching 3.12 interpreter loaded the installed packages. The local reviewer geometry helper uses the OCP 7 TDF_LabelSequence spelling. Commands below use P for that interpreter. No design code executed.

    "$P" "$W/check.py"
    "$P" -u "$W/test.py"
    "$P" -u "$W/pairs.py"
    "$P" "$W/mathcheck.py"

Use assembly world mm and part-local X radial, Z axial for the stave. Compare reference sheet Y to Z. The engineering manifest screen found no simulation manifest.json. The reviewer checksum screen verified 48 entries. Input SHA-256 values follow, with full source mappings in review.json.
    caf5b56d46856cfd57def5083b10f6c9026a6297c1ea51cd76d433709b81df9b  step/stave_djembe_rev_B.step
    6f450f383b9e121f49aafab1c9406e46d064fb8b9dc0d690cb1773553c260fba  source/crown_ring.part.txt
    3e5cbe4fbb17b1336189cfe7ee123b651013deaad3397ea2278cee77e56d9717  source/flesh_ring.part.txt
    8b50e3fdc261fbfb8e341d75e371a4d4708bcad5a66b118478c257e8accd98d6  source/bottom_ring.part.txt
    6fa3636121968513cb6c1c66a47b85fcf6c1dc422fc7568073bfc4b4fbb595eb  source/crown_wrap.part.txt
    b1d1a2fd40f23baa0ef5043fbf101a2acb0cf024162367563052a6d5a83b841a  build-plan.md
    d88cbca1ea57a7857e6fa3bfe2ba52ad884438efefa0ddfd6c793eee60df8446  findings-response.md

For the associated ledger, the exact distance run reached the lower hitch (1.2 to 1.41 gap 0.234 mm) before the expensive handle calculation was interrupted. F06 uses a separate completed mesh sample via "$P" -u "$W/mesh.py". Vertex distances can overstate clearance. No continuous swing or loaded seat was verified.
