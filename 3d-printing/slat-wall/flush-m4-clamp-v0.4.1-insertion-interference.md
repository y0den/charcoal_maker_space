# Slat-wall V0.4.1 captive shoes — failed insertion-path geometry review
Date: 2026-11-29
Status: **ASSEMBLY GEOMETRY BLOCKED — HOLD V0.4.1; DO NOT FORCE SHOES**

After physical user feedback that V0.4.1 screw guidance feels somewhat better but shoe installation is not apparent, independently reopened actual project artifacts and original parametric OpenSCAD source from the V0.4 ZIP. The planned shoe position has two guide fingers flanking the angled M4 screw at each station (15 mm guide center-center spacing). Flat shoe face goes toward wood, steel M2 washer toward screw, two PETG guide fingers toward the body, along same 45° screw-axis.

## New insertion-path CAD test (missing from initial QA)
Using original 3D printable body STL `STL/01_V04_PILOT_BODY.stl` and `REFERENCE/02_V04_PAD_ASSEMBLY_ORIENTATION_DO_NOT_PRINT.stl`, translated to y=+24 mm; CAD Boolean intersection (OpenSCAD CGAL) measured at axis offsets relative to nominal full insertion (negative moves shoe outward toward wood):
- offset -4 mm: **42.90 mm³** overlap; major intersections around two guide positions, including ~20.55 mm³ each side
- offset -2 mm: **0.925 mm³** overlap
- nominal 0 mm: **zero positive-volume overlap**
- offset +1 mm: 11.49 mm³ overlap (hard stop; do not force)

The prior review tested final position and short travel, **not installation sweep**. The model can appear correct when already assembled, but its intended straight push-in assembly intersects printed material on the way. Whether any alternate assembly path exists is not demonstrated. Do not force PETG fingers, and do not consider this physically viable on current evidence. The support-warning hotfix V0.4.1 only changed slicer support settings; it did not fix this design flaw.

## Required V0.4.2 correction
- Preserve physically confirmed V0.3 main body external fit and anti-rotation nut pockets.
- Redesign guide entrances and shoe fingers to create a measurable clearance **through the entire insertion path**, not only at installed location.
- Prefer a short tool-free side-loading dovetail/captive slider or externally accessible snap guidance that doesn't require large elastic deformation; consider alternative clamp-mounted washer carrier.
- Validate insertion (full sweep), retention, travel, washer installation, screw loading, stop points, snap strain and support-free print orientation; then physically test Plate 1 only.
- Keep V0.4/V0.4.1 files as failed/unverified test history; no modifications to approved masters.
