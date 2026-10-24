# 03 — Engine Calculations

> **In plain words:** these formulas connect bore/stroke/rpm to displacement, power,
> torque, and fuel use. Plug numbers into `../Calculations/calculations.py` instead of
> doing them by hand.

All formulas below are in SI units unless noted. Use `../Calculations/calculations.py` for numeric work.

## 1. Displacement

Single cylinder swept volume:
```
Vs = π/4 · B² · S          (m³)
```
Total displacement:
```
Vd = Vs · n_cyl            (m³)   or in cc: Vd_cc = Vd · 1e6
```

## 2. Compression Ratio

```
CR = (Vs + Vc) / Vc = 1 + Vs/Vc
```
where Vc = clearance volume at TDC (combustion chamber + gasket + deck height volume).

## 3. Power

Indicated power:
```
IP = (P_imep · Vd · N) / (2 · 60)    for 4-stroke (W), N in rpm
```
(P_imep in Pa; factor 2 because one power stroke per 2 revs.)

Brake power:
```
BP = IP · η_m
```
Also BP = 2π · T · N / 60  (T in N·m).

## 4. Torque

```
T = BP · 60 / (2π · N)
```

## 5. BMEP

```
BMEP = BP · 2 · 60 / (Vd · N)    (Pa)   for 4-stroke
```
Typical SI BMEP: 8–12 bar NA; 15–25 bar turbo.

## 6. Fuel Consumption

Mass flow rate of fuel:
```
ṁ_f = BP / (η_b · LHV)          (kg/s)
```
BSFC (brake specific fuel consumption):
```
BSFC = ṁ_f / BP   (kg/J in SI)
BSFC (g/kWh) = ṁ_f(kg/s) · 3.6×10^6 / BP(W)   — lower is better
```
Typical SI BSFC: 250–300 g/kWh.

## 7. Volumetric Efficiency

```
η_v = (actual air mass flow) / (ρ_air · Vd · N / (2·60))
```

## 8. Thermal / Heat Rejection (rough)

Heat input rate Q_in = ṁ_f · LHV.
Brake work W_b = BP.
Rejected heat ≈ Q_in − W_b, split among:
- coolant (block/head)
- oil
- exhaust
- radiation/convection

Rule of thumb: ~30% of fuel energy → coolant+oil, ~30% → exhaust, ~35% → work, ~5% → radiation (very rough, engine-dependent).

## 9. Piston Speed

Mean piston speed:
```
V_p_mean = 2 · S · N / 60   (m/s)
```
Limit ~15–20 m/s for durability.

## 10. Bearing Loads / Forces (intro)

Peak cylinder pressure P_max (bar) × piston area = gas force on piston.
Conrod force, crankpin bearing load, main bearing load follow from geometry and inertia.
Detailed FEA later in Simulation/.

## 11. Unit Conversions

- 1 bar = 1e5 Pa
- 1 hp = 745.7 W
- 1 lb-ft = 1.3558 N·m
- 1 in = 0.0254 m

## Tagging

Every computed value in this project must note its inputs' status (measured/calculated/estimated).