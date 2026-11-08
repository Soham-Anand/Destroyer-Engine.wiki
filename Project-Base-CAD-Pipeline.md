# CAD Pipeline — Destroyer-Engine

## Pipeline
Concept → parametric model → component parts → assembly → interference check → 2D drawings → BOM.

## Folders (in repository)
- `CAD/Components/` — individual part models.
- `CAD/Assemblies/` — top-level assemblies.
- `CAD/Drawings/` — 2D drawings.

## Rules
- Model parametrically (dimensions driven by constraints).
- Run interference and motion checks before drawings.
- Tag model status (concept / draft / released).

## Cross-references
- Learning: `Learning/06-CAD-and-Design-Process.md`.