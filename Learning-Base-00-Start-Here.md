# 00 — Start Here (Read This First)

Welcome! This folder teaches the basics of **internal combustion engines (ICE)** and the
math behind them. No prior engine knowledge assumed.

## How to read

1. `00` (this file) → overview & vocabulary.
2. `01` → what an engine is and its parts.
3. `02` → the physics (cycles, efficiency).
4. `03` → the formulas (with `../Calculations/calculations.py`).
5. `04` → materials.
6. `05` → cooling.
7. `06` → CAD/design process.
8. `07` → books/papers to go deeper.
9. `cheat-sheet.md` → quick formula reference.
10. `worked-examples.md` → full numeric walkthroughs.
11. `common-mistakes.md` → pitfalls to avoid.

## The big picture (one paragraph)

An engine burns fuel inside a cylinder. The hot gas pushes a piston down; the piston
turns a crankshaft; the crankshaft turns the wheels (via a transmission). A 4-stroke
engine does this in four steps: **intake → compress → burn/expand → exhaust**, taking
two full turns of the crankshaft.

## Key idea: trade-offs

Everything in engine design is a trade-off:
- More power ↔ more heat ↔ more cooling needed.
- Higher compression ↔ more efficiency ↔ risk of knock (engine damage).
- Lighter materials ↔ more expensive and harder to machine.

## Vocabulary you'll see often

| Word | Plain meaning |
|------|---------------|
| Bore | cylinder diameter |
| Stroke | how far the piston travels |
| Displacement | total volume all pistons sweep |
| TDC/BDC | top/bottom of piston travel |
| CR | compression ratio (how much air is squeezed) |
| BMEP | "engine goodness" number; higher = better |
| BSFC | fuel used per unit power; lower = better |
| Knock | bad explosion that can break the engine |

## Units cheat (SI)

- Length: m (millimetres are common: 1 mm = 0.001 m)
- Volume: m³ (1 L = 0.001 m³; 1 cc = 1 cm³ = 1e-6 m³)
- Pressure: Pa (1 bar = 100,000 Pa)
- Power: W (1 kW = 1000 W; 1 hp ≈ 746 W)
- Torque: N·m
- Speed: rpm (revolutions per minute)

## Tagging rule

Every number in this project is tagged: **[defined]** (chosen), **[estimated]** (guess),
**[calculated]** (from formulas), **[simulated]** (computer model), or **[measured]**
(real test). This keeps us honest.

## If you get stuck

- Re-read `00` and `glossary.md`.
- Try the exercises in `exercises.md` with `../Calculations/calculations.py`.
- Ask: "what is the simplest version of this?"