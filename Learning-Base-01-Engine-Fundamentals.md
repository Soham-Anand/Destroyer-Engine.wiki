# 01 — Engine Fundamentals

> **In plain words:** an engine is a machine that burns fuel in a small closed room
> (cylinder) to push a piston, which turns a shaft. This file names the parts and the
> 4 steps (strokes) it repeats.

## 1. What is an Internal Combustion Engine (ICE)?

An ICE converts the **chemical energy** of a fuel into **mechanical work** by burning
the fuel *inside* the engine, in a closed or semi-closed chamber, and using the
pressure of the resulting hot gases to push a piston.

Two big families:

- **Spark-ignition (SI)** — petrol/gasoline/ethanol. Fuel + air mixed, ignited by a spark plug. Otto cycle.
- **Compression-ignition (CI)** — diesel. Air compressed until hot; fuel injected, auto-ignites. Diesel cycle.

Destroyer-Engine is an **ethanol (E100) SI** concept → Otto cycle.

## 2. The Four-Stroke Cycle (Otto)

A 4-stroke engine completes one thermodynamic cycle in **two crankshaft revolutions**
(720°). The four strokes:

| Stroke | Crank angle | What happens |
|--------|-------------|--------------|
| 1. Intake | 0°–180° | Piston descends, intake valve open, air-fuel mix enters |
| 2. Compression | 180°–360° | Both valves closed, piston ascends, mixture compressed |
| 3. Power (combustion) | 360°–540° | Spark near TDC, gases expand, piston descends |
| 4. Exhaust | 540°–720° | Exhaust valve open, piston ascends, burnt gas exits |

Key positions:
- **TDC** = Top Dead Center (piston highest).
- **BDC** = Bottom Dead Center (piston lowest).

## 3. Major Components

- **Cylinder block** — houses cylinders, coolant passages, crankshaft bearings.
- **Cylinder head** — contains valves, spark plugs, combustion chamber, intake/exhaust ports.
- **Piston** — transfers gas pressure to connecting rod; carries rings.
- **Piston rings** — compression ring(s) + oil control ring.
- **Connecting rod (conrod)** — links piston to crankshaft.
- **Crankshaft** — converts reciprocating motion to rotary; has counterweights.
- **Camshaft + valvetrain** — opens/closes valves at correct timing (chain/belt/gears).
- **Flywheel** — smooths torque pulses, aids starting.
- **Lubrication system** — oil pump, galleries, filter.
- **Cooling system** — coolant, water pump, radiator, thermostat.
- **Fuel system** — pump, injectors (port or direct), rail, ECU.
- **Intake/exhaust** — manifold, (turbo) intercooler, muffler.

## 4. Key Definitions

- **Bore (B)** — cylinder diameter.
- **Stroke (S)** — distance piston travels TDC→BDC.
- **Displacement (Vd)** — total volume swept by all pistons.
- **Compression ratio (CR)** — (Vc + Vs) / Vc, where Vc = clearance volume at TDC.
- **Firing order** — sequence of cylinder ignition (affects vibration/balance).
- **Redline** — maximum safe engine speed (rpm).
- **BMEP** — Brake Mean Effective Pressure, a measure of engine "goodness" independent of size.

## 5. 2-Stroke vs 4-Stroke (contrast)

2-stroke completes a cycle in one revolution; simpler, lighter, dirtier, less efficient at
part load. Destroyer-Engine targets 4-stroke for efficiency and emissions compatibility with
ethanol.

## 6. Ethanol (E100) Specifics

- Higher octane (~108 RON) → allows higher compression ratio / boost.
- Lower energy density than petrol (~21 vs ~34 MJ/L) → roughly 1.5× the fuel volume (and ~1.6× the mass) for the same energy.
- Hygroscopic → fuel system must be corrosion-resistant; elastomers ethanol-compatible.
- Cleaner combustion, lower CO/HC but different NOx behavior; cold-start needs enrichment.

## Further reading

- Heywood, *Internal Combustion Engine Fundamentals* (2nd ed.).
- Stone, *Introduction to Internal Combustion Engines*.