# Vehicle Properties — Builders, Measurement, and Verification

- Verified: 2026-12-20 (static read only, runtime not tested)
- Against: `GreenvilleVehicleProperties.lua` SHA-256 `7A465ECE6DF6…`, 258496 B
- Status: permanent how-to

## Builders
- **Gear Ratio Builder** (L3707–3913): modes "Generate ratios" / "Solve final drive"; defaults forward count 6 (if <2 detected), first ratio 3.5, FinalDrive 3.5, FDMult 1, redline 6000, wheel diameter 2.5, target current top or 200. Clamps gear count 2–12; rejects non-positive targets, first gear ≤ top ratio, invalid final drive. Apply writes `Ratios`, `FinalDrive`, `FDMult`.
- **Max Speed Builder** (L4250–4464): target mph, diameter 2.5, redline 6000, FinalDrive 3.5; acceleration target = measured or 5 s; `required = baseline.Horsepower * baseline.Time / max(targetSeconds, 1)`; writes `Horsepower`.
- **Acceleration measure** (L4176–4230): requires rest speed ≤5 studs/s; `mph = velocity.Magnitude * 0.56818181818181812`; completes ≥60 mph; timeout 20 s; UI updates 0.15 s.
- Derived rows (read-only): `Motor.MaxSpeed` "Max speed (speedometer mph)" and `Motor.Acceleration` "Acceleration (0-60 ideal, s)" — labeled lower bound with no losses/traction/shifting (L1008–1010, L2679–2703).

## Refresh and Live Apply
- **Refresh Values** (L6049–6080): re-reads every row from live car and tune without changing either; rebuilds list if attributes changed. Use when rows look stale.
- **Live Apply (Restart Chassis)** (L940, L4486–4569): restores saved state without injecting shift keys or forcing gears (avoids last-gear crash); errors if no car/DriveSeat, CarClient missing, pause fail, restore fail.

## Check
- Run acceleration measure on flat ground from rest: row must complete with a time; if car starts >5 studs/s log `[!]` and no measure.
- Accept 0-60 result, run Max Speed builder with target 200: `Horsepower` changes and derived rows update; then re-enter car and re-run measure to see if target reached (lower bound).
- Change an attribute outside the editor, press Refresh Values: rows update without toasts of apply.
