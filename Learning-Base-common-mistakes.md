# Common Mistakes (and how to avoid them)

1. **Mixing units** — using mm in a formula that expects m. Convert first (mm → m by ÷1000).
2. **Forgetting the 4-stroke factor** — power/torque formulas need ÷120 (or ×2 in denominator), not ÷60.
3. **BSFC units** — kg/J is tiny; use g/kWh for sanity (typical SI 250–300 g/kWh).
4. **Otto efficiency ≠ real efficiency** — ideal Otto ignores losses; real brake η is ~25–35%.
5. **Compression ratio uses clearance volume** — not just cylinder volume; include chamber + gasket + deck.
6. **Mean vs peak piston speed** — formulas give mean; peaks are higher and matter for stress.
7. **Ethanol fuel flow** — needs ~1.5× the volume of petrol for the same energy; injectors/pump must size up.
8. **Tagging** — don't present an estimate as a measurement; always tag values.