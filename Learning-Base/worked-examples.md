# Worked Examples

## Example A — 2.0 L 4-cylinder (86 × 86 mm)

Given: B = 86 mm, S = 86 mm, n = 4, Vc = 45 cc/cyl, BMEP = 10 bar @ 5000 rpm.

1. **Displacement**
   - Vs per cylinder = π/4 · (0.086 m)² · 0.086 m ≈ 0.0004996 m³ ≈ 499.6 cc; total ≈ 1998 cc. [calculated]
2. **Compression ratio** = (499.6 + 45)/45 ≈ 12.1.
3. **Otto efficiency (ideal)** = 1 − 1/12.1^0.4 ≈ 63% (real brake η ≈ 30–35%).
4. **Brake power** = 10e5 Pa · 0.001998 m³ · 5000 / 120 ≈ 83.3 kW (112 hp).
5. **Torque** = 83300·60/(2π·5000) ≈ 159 N·m.
6. **Mean piston speed** = 2·0.086·5000/60 ≈ 14.3 m/s (within 15–20 limit).
7. **Fuel flow** (η_b=0.32, LHV=26.8 MJ/kg) ≈ 0.0097 kg/s = 35 kg/h.
8. **BSFC** ≈ 420 g/kWh.

## Example B — quick mental check

- 100 hp ≈ 74.6 kW. At 300 g/kWh BSFC → fuel ≈ 0.0224 kg/s ≈ 80 kg/h. Reasonable for a small engine at full load.

## How to reproduce

Run `python3 ../Calculations/calculations.py` or import the module.