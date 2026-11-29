# Charcoal Slat Wall — M4 Mechanical Clamp V0.4 PETG Pilot
Date: 2026-11-28
Status: **CAD-REVIEWED EXPERIMENTAL PILOT — PHYSICAL PRINT, WASHER FIT, AND BAMBU STUDIO SLICING NOT VERIFIED**

## Physical results carried forward from V0.3
- V0.3 clamp body fit is reported good.
- V0.3 hex-nut pocket retains M4 nut sufficiently for screw adjustment.
- Problems to fix: screw wobble and nearly impossible-to-handle free pressure pads.
- Final intended clamp material is PETG; original V0.3 model and prior rollback remain intact.

## Changes in V0.4 — pilot body on Plate 1 ONLY
- Exact original exterior envelope retained at 58.10 × 94.00 × 15.55 mm; nut anti-rotation geometry preserved as baseline.
- M4 screw-shaft guide Ø4.24 mm (nominal M4 screw Ø4.0), added 3.18 mm extended guide sleeve.
- Removable PETG pressure shoe cartridge using two Ø2.90 mm guide fingers, Ø3.34 passages, small retention bumps, and a travel-relief pocket.
- Screw-contact wear surface uses **M2 DIN125A STEEL flat washer Ø5.0 OD × Ø2.2 ID × 0.30 mm thick**, loaded through a small side gate; screw tip contacts steel rather than PETG.
- Plate 1 has 1 clamp body plus 4 new shoes (2 installed plus 2 spares).
- Plates 2 and 3 retain V0.3 baseline reach bridge / miter bodies and old pads; both are explicitly ON HOLD and are NOT V0.4 upgrades.
- Single Bambu Studio-compatible X1C three-plate 3MF produced, plus STL/parametric OpenSCAD/QA source archive.

## Digital QA and important limitations
- 3MF archive integrity passed; 16 mesh objects; each watertight, consistent and one connected solid; Plate 1 objects don't overlap and lie on bed (z-min zero).
- Digital collision sweeps with the new pad at representative screw-axis travel positions -0.2, -0.9, -1.4, -1.8 mm found no positive-volume intersections. Binding appears as travel approaches -2.0 mm, so don't force.
- Print geometry / small retaining collar / PETG snap-on fingers / M2 steel washer fit **not physically tested**. Check the Bambu Studio slice carefully.
- The project intentionally **retains original Generic PLA filament profile** because no user's PETG/AMS spool calibration was available. **Select the proper PETG profile and reslice** before printing.
- Never claim Bambu Studio successfully sliced, the printed clamp holds, or ceiling lengths are self-supporting until user confirms.
- Test Plate 1 only with two M4×20 screws + two M4 hex nuts + two M2 STEEL DIN125A washers. Stop if washer pops out, rods fail, nut spins, screw binds, or fir marks.

## Next feedback requested
1. Does the M2 washer slide into the shoe and remain seated?
2. Do the two guide fingers enter and snap into the corresponding holes without cracking?
3. Do the shoes slide while the screws advance without wobble or binding?
4. Do pads clamp fir without marking at real slat widths?
5. Does the entire clamp sit flush against the wall and release easily?

Do not advance Plates 2 and 3 until physical pilot passes.
