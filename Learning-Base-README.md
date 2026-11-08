# Learning — Destroyer-Engine Knowledge Base

This directory collects the **engineering knowledge, theory, calculations, and references**
needed to understand both this repository and the broader field of internal combustion
engine (ICE) design. It is intentionally written as a *lesson*: start at `01` and work
forward, or jump to the topic you need.

> Convention used throughout: every number is tagged as **[defined]**, **[estimated]**,
> **[calculated]**, **[simulated]**, or **[measured]** so the source of a value is never
> ambiguous (see the project's Engineering Principles).

## Contents

| # | File | Topic |
|---|------|-------|
| 00 | `00-Start-Here.md` | Overview, reading path, vocabulary, units |
| 01 | `01-Engine-Fundamentals.md` | What an ICE is, 4-stroke cycle, major components |
| 02 | `02-Thermodynamics-and-Cycles.md` | Otto / Diesel cycles, efficiency, air-fuel, emissions |
| 03 | `03-Engine-Calculations.md` | Displacement, compression ratio, power, torque, BSFC, thermal |
| 04 | `04-Materials-and-Manufacturing.md` | Material choices, trade-offs, manufacturing notes |
| 05 | `05-Thermal-Management.md` | Cooling, heat rejection, oil, intake air, turbo |
| 06 | `06-CAD-and-Design-Process.md` | Parametric CAD workflow, tolerances, BOM, drawings |
| 07 | `07-Research-Papers-and-References.md` | Papers, books, standards, online resources |
| — | `cheat-sheet.md` | One-page formula reference |
| — | `worked-examples.md` | Full numeric walkthroughs |
| — | `common-mistakes.md` | Frequent pitfalls and fixes |
| — | `../Calculations/calculations.py` | Reusable Python formulas + worked examples |
| — | `glossary.md` | Terminology quick reference |
| — | `exercises.md` | Practice problems with hints |

## How to use

1. Read `01` → `03` for the physics and math.
2. Use `../Calculations/calculations.py` to plug in candidate bore/stroke/compression values.
3. Cross-check material and thermal limits in `04` / `05`.
4. When a value becomes "real" (calculated/simulated/measured), update the
   Engineering Constraints table in the root `README.md` and tag it accordingly.

## Status

All content here is **[estimated]** / **[defined]** educational material. Nothing has been
measured on hardware yet — the engine is in the conceptual development stage.