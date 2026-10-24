# Cheat Sheet — Engine Formulas (SI)

## Geometry
- Swept volume (1 cyl): `Vs = π/4 · B² · S`  (m³)
- Displacement: `Vd = Vs · n_cyl`  (m³)  → cc = Vd × 1e6
- Compression ratio: `CR = (Vs + Vc) / Vc`

## Power & Torque (4-stroke)
- Indicated power: `IP = P_imep · Vd · N / 120`  (W)
- Brake power: `BP = IP · η_m`  (W)  =  `2π · T · N / 60`
- Torque: `T = BP · 60 / (2π · N)`  (N·m)
- BMEP: `BMEP = BP · 120 / (Vd · N)`  (Pa)

## Fuel
- Fuel mass flow: `ṁ_f = BP / (η_b · LHV)`  (kg/s)
- BSFC: `ṁ_f/BP` (kg/J)  →  g/kWh = `ṁ_f·3.6e6 / BP`

## Motion
- Mean piston speed: `Vp = 2 · S · N / 60`  (m/s)

## Thermodynamics
- Otto efficiency (ideal): `η = 1 − 1 / CR^(γ−1)`  (γ≈1.4)

## Volumetric
- `η_v = actual air mass flow / (ρ_air · Vd · N / 120)`

## Conversions
- 1 bar = 1e5 Pa · 1 hp = 745.7 W · 1 lb-ft = 1.3558 N·m · 1 in = 0.0254 m
- 1 L = 0.001 m³ · 1 cc = 1e-6 m³