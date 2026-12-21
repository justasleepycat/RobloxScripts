# Fix — Vehicle Properties vehicle detection after session layout change

- Verified: 2026-12-20 (live in place 891852901 via Roblox MCP)
- Against: `GreenvilleVehicleProperties.lua` SHA-256 `68040A84712E…`, 265064 B
- Status: fix

## Symptom
The editor bound no car and logged "No vehicle is spawned for <Player> - waiting for one". The window opened but showed no vehicle properties. Collision classification never recognised session vehicles, and trailer lookup could not find trailers.

## Cause
The script only resolved legacy `Workspace.SessionVehicles/<Player>-Car` (L5057, L6450) and waited for `Workspace.SessionVehicles` at startup (L7146). The live game no longer has `Workspace.SessionVehicles`; owned vehicles live at `Workspace._SessionVehicles/<Owner>/<Model>` and trailers at `Workspace._SessionTrailers/<Owner>/<Model>` (live: `Workspace._SessionVehicles.lIiliilIilIiilii88AH.4437_eecf36e`, `CarID` 4437, `DriveSeat`, `Wheels`, `A-Chassis Tune`; `Workspace.SessionVehicles` absent).

## Fix
- Added discovery helpers (L532–653): `FindSessionRoot`, `FindVehicleRoot` (`_SessionVehicles` or `SessionVehicles`), `FindTrailerRoot` (`_SessionTrailers` or `SessionTrailers`), case-insensitive `FindOwnerFolder`, `VehicleModelOwner` for both nested `<Root>/<Owner>/<Model>` and legacy direct models, `FindSeatedVehicleModel`, `FindOwnedVehicleModel` (prefers the model whose `DriveSeat` holds the local humanoid, then any model with `DriveSeat`), `FindOwnedTrailer`, `ResolveLocalVehicle` (owner folder first, seated-model fallback).
- `BindVehicle` (L6631–6636) now binds `ResolveLocalVehicle()`.
- `Collision.Classify` (L5184–5205) resolves both roots and excludes the local car and local owner's models from the Vehicles category using `VehicleModelOwner`; other owners' models classify as "Vehicles".
- `Fly.FindTrailer` (L5721–5723) uses `FindOwnedTrailer(FindTrailerRoot(), Player.Name)`.
- Added `State.bindPending` (L205), `ScheduleBind` (L6576), `IsLocalVehicleEvent` (L6594) and `AttachVehicleWatchers` (L6616) to rebind when the local owner's models appear or leave under either root.
- Startup task (L7329–7384): waits up to 30 s for `_SessionVehicles`/`SessionVehicles` while watching `Workspace.ChildAdded`; attaches watchers to the vehicle root and trailer root; watches later root creation; logs `Watching vehicle root '<path>'`.

## Check
- Execute in a live Greenville server with `Workspace._SessionVehicles/<Player>/<Model>` present: window opens and the header shows the car name, trim and `CarID`; previously it showed "Spawn a vehicle to edit its properties".
- Live run 2026-12-20: window visible; header read "1996 Globe City", "Globe · Beater · ID 4437", "91 properties · 4437" from `Workspace._SessionVehicles.lIiliilIilIiilii88AH.4437_eecf36e`.
- Spawn or attach a trailer under `_SessionTrailers/<Player>/<Model>` and enable Fly: trailer follows the car. Not live-tested (local player had no trailer folder in this session; `_SessionTrailers` held only `PA5TI23` and `pgkhyr33`).
- Tick Collision Filters "Vehicles" near another owner's car: its parts stop colliding while the local car is untouched. Not independently live-tested.
- Legacy `SessionVehicles/<Player>-Car` remains supported by the same helpers; not separately live-tested.
