# Progress — Vehicle Properties Vehicle Detection Fix

- Date: 2026-12-20
- Verified: 2026-12-20 (live in place 891852901 via Roblox MCP)
- Status: DONE (local car binds; trailer/collision paths live-untested)
- Against: `GreenvilleVehicleProperties.lua` SHA-256 `68040A84712E…`, 265064 B

## Live observations
- `Workspace._SessionVehicles` exists; `Workspace.SessionVehicles` does not.
- Owner folders are per-player `Folder`s (e.g. `lIiliilIilIiilii88AH`, `pgkhyr33`, `Twar…`); the local owner folder held one `Model` `4437_eecf36e` with `CarID` 4437, `DriveSeat`, `Wheels`, `Body`, `Misc`, `A-Chassis Tune`.
- `Workspace._SessionTrailers` held only owners `PA5TI23` and `pgkhyr33`; no local trailer folder this session.
- Deployed updated file to executor workspace; SHA-256 matches repo file (`68040A84712E…`, 265064 B).
- Executed via Roblox MCP: `loadstring(readfile("GreenvilleVehicleProperties.lua"))(getgenv().MonoUI)` returned window table, `visible = true`.
- Window header read "1996 Globe City", "Globe · Beater · ID 4437", "91 properties · 4437" — local car bound and properties collected.

## Remaining limits
- Trailer binding via `_SessionTrailers/<Owner>/<Model>` and legacy `<Owner>` was not live-tested (no local trailer present).
- Collision `Classify` for another player's vehicle and for `_SessionTrailers` models was not independently live-tested.
- Legacy `SessionVehicles/<Player>-Car` fallback remains in code but was not live-tested.
- If an owner has multiple vehicle models under one folder, selection prefers the model with local humanoid in `DriveSeat`, else the first model with `DriveSeat`, else the first model.

## Check
- Re-run in a live server while seated in an owned car: window header shows the car name and `CarID`, not the spawn prompt.
- With a trailer spawned: enable Fly and confirm the trailer follows the car; `_SessionTrailers/<Player>/<Model>` must be resolved by `Fly.FindTrailer`.
- Tick Collision Filters "Vehicles" near another owner's car: other car parts go non-colliding; local car parts remain untouched; untick restores.
