# Engineering Constraints — Destroyer-01

Placeholders to be replaced by calculated, simulated, or measured values.

## Performance
- Max power: TBD
- Max torque: TBD
- Redline: TBD (mean piston speed limit ~15–20 m/s)
- BMEP target: TBD (SI NA ~8–12 bar; turbo ~15–25 bar)

## Combustion
- Compression ratio: TBD (ethanol allows ~12–13 NA) [estimated]
- Knock margin: TBD
- Air-fuel ratio: stoichiometric ~9.0:1 for E100 [defined]

## Thermal
- Coolant operating temperature: 80–95°C [estimated]
- Head metal temperature < 200°C; block < 120°C [estimated]
- Heat rejection: TBD (radiator sized from Q = ṁ·cp·ΔT)

## Mechanical
- Bearing loads: TBD (FEA in Simulation/)
- Fatigue life: TBD

## How constraints are set
1. Start from the Learning Base (`Learning/03`, `Learning/05`).
2. Run `Calculations/calculations.py` for candidate values.
3. Validate with simulation; tag results [simulated]/[measured].

## Cross-references
- Learning: `Learning/03-Engine-Calculations.md`, `Learning/05-Thermal-Management.md`.
- Wiki: `Project-Base/Simulation-Plan.md`.