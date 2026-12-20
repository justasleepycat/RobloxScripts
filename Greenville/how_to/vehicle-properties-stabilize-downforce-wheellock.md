# Vehicle Properties — Stabilize, Downforce, Wheel Lock

- Verified: 2026-12-20 (static read only, runtime not tested)
- Against: `GreenvilleVehicleProperties.lua` SHA-256 `7A465ECE6DF6…`, 258496 B
- Status: permanent how-to

## Stabilize High Speed (L5962–6018)
- Sets suspension Height `min(0.30, limit)` (fallback limits Height 0.32, camber 10, offsets 0.3; replaced by `DataModule.SuspensionLimits` if present — L1152–1173).
- Camber −3; stiffMult 1.1666667; front/rear damping 1.45; AWD, traction, ABS on; BrakeBias −1; SteerAngle 0.7; SteerTorque 0.9; SteerDamp 1.3; SteerDecay 1.0.
- Friction: dryroad 1.0, wetroad 0.6, drydirt 0.45, wetdirt 0.35, drygrass 0.45, wetgrass 0.3; WeightDist 50; weight clamp [5500, 6500]; CGHeight capped at 0.5.
- Prefers "Racing Slick" tire then Track/Sport/All-Season (`WheelFX.TireTextures`), if available.
- Enables Downforce Assist + Wheel Lock 300+ (L6038–6039). Does not touch gearing or redline; logs error "No high-speed properties matched this vehicle" if nothing matched (L6034–6036).

## Downforce (L4658–4666)
- Pressure = clamp((speedMph/320)^2, 0, 2.5); active at speedMph ≥ 70; force = mass * Gravity * 0.6 * pressure.
- Re-asserts `UseLocalValues=true`, friction DryRoad 1.0 / WetRoad 0.6 every 1 s because the server can replace them.

## Wheel Lock (L248–250, L4794–4906)
- Lock at ≥300 mph, unlock below 295 mph, 1.5 s cooldown to stop flapping; links re-disabled on 0.5 s recheck.
- Wheels FL/FR/RL/RR get an axle-aligned hinge (ActuatorType None, limits disabled, axle = seat RightVector) holding position/steer/camber while free to roll; suspension/steering links released, internal wheel links kept.
- Logs per-category collision disable/restore and all-disabled/all-restored (L5300–5318).

## Check
- Apply Stabilize, re-enter car, run at >70 mph: log/status must show downforce active and friction re-asserted; above 300 mph hinges created (inspect wheels for 4 `HingeConstraint` named by lock), below 295 removed and links restored.
- Disable: downforce/wheel-lock loops stop and log `[i]`.
