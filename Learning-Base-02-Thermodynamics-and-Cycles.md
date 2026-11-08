# 02 — Thermodynamics and Cycles

> **In plain words:** this file explains *why* squeezing air (higher compression) gives
> more efficiency, and the simple formula for the best-case (ideal) efficiency. Real
> engines are worse than this best case.

## 1. Ideal Otto Cycle (air-standard)

Assumptions: air as ideal gas, constant specific heats, reversible processes, no heat loss,
no pumping/friction losses. Real engines depart from this — treat as an upper bound.

States (per unit mass):
- 1→2: isentropic compression (V1→V2)
- 2→3: constant-volume heat addition (combustion)
- 3→4: isentropic expansion (power)
- 4→1: constant-volume heat rejection

Compression ratio r = V1/V2 = Vc_total/Vc (clearance).

```mermaid
flowchart LR
  A[1 Intake] --> B[2 Compression]
  B --> C[3 Combustion/Expansion]
  C --> D[4 Exhaust]
  D --> A
```

Thermal efficiency:
```
η_Otto = 1 - 1 / r^(γ-1)
```
where γ = cp/cv ≈ 1.4 for air. Higher r → higher η, but limited by knock.

## 2. Real-Engine Corrections

- **Volumetric efficiency** η_v: how much air actually enters vs. ideal displacement.
- **Thermal efficiency** (brake) η_b = (brake power) / (fuel energy rate).
- **Mechanical efficiency** η_m = brake power / indicated power.
- **Indicated efficiency** η_i = indicated power / fuel energy.

Typical SI brake thermal efficiency: 25–35% NA; 30–40% with turbo + DI + Atkinson.

## 3. Air-Fuel Ratio

- Stoichiometric petrol: ~14.7:1 by mass.
- Ethanol E100 stoichiometric: ~9.0:1 by mass (less air per kg fuel, more fuel per kg air).
- Lean burn improves efficiency but risks misfire; rich protects components (cooling, turbo).

Equivalence ratio φ = (A/F)_stoich / (A/F)_actual. φ=1 stoich; φ<1 lean; φ>1 rich.

## 4. Combustion & Knock

- **Knock (detonation)**: end-gas auto-ignites before flame front arrives → pressure spikes, damage.
- Limits: compression ratio, boost, ignition timing, fuel octane, charge temperature.
- Ethanol's high octane allows CR ~12–13 (NA) or moderate boost.

## 5. Diesel Cycle (contrast)

Compression ratio higher (14–20), no throttle (quantity control), higher efficiency but
NOx/particulates. Not Destroyer-Engine's path, but useful reference.

## 6. Atkinson / Miller Cycles

Late intake valve closing reduces effective compression → higher expansion ratio → better
efficiency at cost of peak power. Common in hybrids. Turbo variant may use Miller.

## 7. Emissions

- Regulated: CO, HC, NOx, PM, evaporative.
- Ethanol reduces CO/HC; NOx depends on temperature; PM low for SI.
- Aftertreatment: 3-way catalyst (SI), EGR for NOx.

## References

- Heywood, Ch. 2–6 (thermodynamics, combustion).
- Pulkrabek, *Engineering Fundamentals of the Internal Combustion Engine*.