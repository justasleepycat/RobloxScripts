# Fix — Vehicle Properties collision filter scanning the whole map

- Verified: 2026-12-20 (static read only, runtime not tested)
- Against: `GreenvilleVehicleProperties.lua` SHA-256 `7A465ECE6DF6…`, 258496 B
- Status: fix

## Symptom
Collision filter appeared dead in Greenville and slowed the client.

## Cause
Scanning the whole map was slow enough to miss parts (L5200–5215).

## Fix
Bounded spatial query `GetPartBoundsInRadius(center, 1200)` plus `DescendantAdded` and a 1.0 s Watchdog rescan; `ListSize` 260; filter re-asserted every PreSimulation frame for fast players/vehicles (L4924–4927, L4939, L5200–5215, L5263).

## Check
- Tick a category near objects within ~1200 studs: collision with those parts stops while ticked; untick restores original `CanCollide`.
- Drive fast toward a freshly streamed-in tagged part while ticked: it must be filtered before contact; log shows per-category disabled/restored lines.
