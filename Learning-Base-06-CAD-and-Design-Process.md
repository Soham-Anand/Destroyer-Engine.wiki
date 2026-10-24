# 06 — CAD and Design Process

> **In plain words:** build parts with formulas (parameters) so changing bore/stroke
> updates everything; check parts don't collide; then make drawings.

## 1. Parametric Modeling

- Dimensions driven by parameters (bore, stroke, CR, etc.) so changing a constraint
  updates the model.
- Use equations/variables in CAD; avoid "magic numbers".

## 2. Component Modeling Order (suggested)

1. Crankshaft (defines stroke, main/crankpin journals).
2. Piston + conrod (defines compression height, deck height).
3. Cylinder block (bore, deck height, coolant passages).
4. Cylinder head (combustion chamber volume → CR).
5. Valvetrain (valve sizes, cam).
6. Assembly & interference check.
7. Drawings + BOM.

## 3. Tolerances & Fits

- Piston-to-bore clearance (thermal expansion).
- Bearing clearances (oil film).
- Valve lash, cam timing.
- Use ISO fit classes (H7/g6 etc.).

## 4. Interference & Motion Checks

- Check piston-to-valve clearance at overlap.
- Conrod-to-block clearance.
- Valve-to-piston at TDC.

## 5. Drawings

- Orthographic views, sections, GD&T where needed.
- BOM with part numbers, materials, quantities.

## 6. File Organization

- `CAD/Components/` per part.
- `CAD/Assemblies/` top-level.
- `CAD/Drawings/` 2D.

## 7. Blender (this project)

Blender is being used as the visualization/CAD-ish tool via MCP. For production
engineering, prefer parametric CAD (Fusion 360, SolidWorks, FreeCAD). Blender
models here are conceptual/illustrative.