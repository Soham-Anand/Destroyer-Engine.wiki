# 05 — Thermal Management

> **In plain words:** about a third of fuel energy becomes heat that must be removed.
> This file covers coolant, oil, and intake-air cooling paths.

## 1. Heat Sources

- Combustion: ~1/3 of fuel energy becomes work, ~1/3 exhaust, ~1/3 coolant/oil/radiation.
- Friction, pumping, accessory drives add heat.

## 2. Coolant Loop

- Coolant: 50/50 ethylene glycol water (or propylene glycol); boiling point elevated.
- Flow: water pump → block → head → radiator → pump. Thermostat controls bypass.
- Target metal temps: cylinder head < 200°C; block < 120°C; coolant 80–95°C operating.
- Ethanol combustion may run cooler EGT but different heat distribution.

## 3. Heat Rejection Estimation

```
Q_coolant = ṁ_coolant · cp · ΔT
```
Size radiator by Q and ΔT_air, with fan airflow. Include safety margin.

## 4. Oil Cooling

- Oil temp target 90–110°C.
- Oil cooler (air or coolant-to-oil) for turbo/high load.
- Oil also cools pistons via squirters (turbo).

## 5. Intake Air / Intercooler (turbo)

- Compressed air heats up; intercooler reduces charge temp → density ↑, knock ↓.
- Target charge temp < 50–60°C for performance.

## 6. Turbo Considerations (Destroyer-01(T))

- Turbo adds heat to exhaust and intake; EGT limits (turbine ~950°C max for petrol, ethanol maybe similar).
- Oil/water-cooled turbo bearings.
- Wastegate / boost control.

## 7. Fan & Airflow

- Radiator fan CFM, shroud, ram air at speed.
- Vehicle speed affects cooling; design for low-speed/high-load (worst case).

## 8. Measurement

- Thermocouples, coolant temp sensor, oil temp, EGT, charge temp.
- All thermal results should be tagged [simulated]/[measured] with conditions.