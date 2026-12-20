# Vehicle Properties — Load and Use

- Verified: 2026-12-20 (static read only, runtime not tested)
- Against: `GreenvilleVehicleProperties.lua` SHA-256 `7A465ECE6DF6…`, 258496 B, preset schema `version = 1`
- Status: permanent how-to

## Load (L82–87, 7141–7169)
1. Put `GreenvilleVehicleProperties.lua` and `MonoUI.lua` in the executor workspace.
2. `loadstring(readfile("MonoUI.lua"))()`
3. `loadstring(readfile("GreenvilleVehicleProperties.lua"))()(MonoUI)`
- Startup order: `CleanupStaleMonoUIHandlers` → `CreateInterface` → `ReadPresetsFile` → bind task. Window: `VEHICLE PROPERTIES`, width 620, hint `RIGHT CONTROL TO HIDE` (L92, L6835–6839).
- MonoUI resolution: passed arg → `_G.MonoUI` → `loadstring(readfile("MonoUI.lua"))()`; missing MonoUI logs `[!] [VehicleProperties] MonoUI is missing...` and returns (L95–112).

## Tabs (L6840–6842)
- **Vehicle**: car header + 3D viewport; Save/Restore Properties panel; property groups Paint/Interior/Plates/Rims/Brakes/Suspension/Dynamics/Friction/Condition/Motor/Other; buttons Stabilize High Speed, Refresh Values, Live Apply (Restart Chassis), Gear Ratio Builder, Final Drive Builder, Max Speed Builder, Downforce Assist, Wheel Lock 300+, Collision Filters, Unload (L6867–7003).
- **Drive**: Boost rows Strength (studs/s, default 10), Max speed mph (default 400), Duration s (default 0.75), Boost Axes X/Y/Z, Boost Key, Boost button; Fly rows Enable Fly, Movement `CFrame`/`Velocity`, Lerp Movement, Max fly speed mph (default 250), Fly Key (L253–307, L6631–6829).
- **Presets**: name input (max 40 chars), Save preset, search, preset rows (first 16 rendered) with Load/Rename/Auto/Delete, 3D preview (L3435–3617, L142, L3391–3402).

## Units and apply caveats
- Speed limits are speedometer mph; `SPEEDOMETER_MPH_PER_STUD = 0.559234` (L130–137). The dial reads a quarter of raw studs/s conversion (400 raw = 100 on dial).
- Paint, interior, brakes, rims, plate text apply immediately (L19–20, L1485–1505).
- `Dynamics_*`, `SuspensionTune_*`, `Motor.*` are read by A-Chassis at car init; they need re-enter/restart chassis (L20–23, L162, L1549–1553). Toast says so.
- Boost sums selected world-velocity axes and car directions (Forward/Backward/Right/Left), then normalizes; car directions allow boosting from rest (L48–57, L5356–5395, L5509–5517).
- Fly drives camera-relative W/A/S/D; CFrame mode anchors the seat and writes CFrame, Velocity mode writes `AssemblyLinearVelocity`; optional lerp (L51–53, L5701–5914).

## Check
- Load with MonoUI present: window opens; missing MonoUI prints `[!] [VehicleProperties] MonoUI is missing...`.
- Edit Paint, apply: car paint changes instantly. Edit Motor/Dynamics: toast/status says re-enter the car; re-enter and confirm the row value persisted in the chassis.
