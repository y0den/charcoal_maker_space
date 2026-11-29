# Flush M4 Clamp V0.4.1 — Bambu floating-regions support settings
Date: 2026-11-28
Status: **UNSLICED, UNPRINTED HOTFIX CANDIDATE — Bambu Studio user verification required**

User supplied first Bambu Studio slice screenshot of V0.4 Plate 1. Slicer warns: `It seems object V0.4 SPARE replaceable shoe 2 has floating regions. Please re-orient the object or enable support generation.` Other three shoes are geometry-identical. Source CAD inspection shows unsupported shoe finger areas first appearing around Z=2.4 mm from print bed (pad oriented with wood contact face on plate); original 3MF deliberately had support disabled. Thus mesh watertightness was not enough; must correct support handling.

## V0.4.1 3MF hotfix
- New filename: `Charcoal_Slat_Wall_TEST_V0_4_1_Shoe_Tree_Support_Pilot_X1C.3mf`
- **ALL 16 underlying object meshes byte-identical** to V0.4; no verified fit, nut pocket, or geometry altered.
- Changes to Bambu project settings: global `enable_support=1`, `support_type=tree(auto)`, `support_on_build_plate_only=1`, threshold 35 degrees. Four Plate 1 replacement shoes (object IDs 4,6,30,32) have corresponding per-object support overrides; clamp pilot body (object ID 2) explicitly disables supports.
- Original V0.3 body and Plates 2/3 remain unchanged and are on HOLD.
- ZIP archive CRC and XML/JSON integrity checked; **Bambu Studio slicing not run** (unavailable in tool environment).

## Slicing gate
1. Open V0.4.1 in Bambu Studio, select correct X1C 0.4 mm + PETG filament/profile; reslice Plate 1.
2. Confirm warning disappears, and tree support visibly reaches both finger undersides on each shoe, without filling M4 screw/nut pockets or the metal washer gate.
3. If floating warnings persist or tiny snap features are unprintable, **do not print**. Revise shoe orientation/geometry instead of treating support flag as proof.
4. Remove support carefully after test print; no printed PETG fit or mechanical strength is verified.
