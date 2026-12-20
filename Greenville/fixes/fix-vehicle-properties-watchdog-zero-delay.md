# Fix — Vehicle Properties zero-delay loops (Boost/Fly/Viewport)

- Verified: 2026-12-20 (static read only, runtime not tested)
- Against: `GreenvilleVehicleProperties.lua` SHA-256 `7A465ECE6DF6…`, 258496 B
- Status: fix

## Symptom
`IntervalWatchdog.Every(name, 0, cb)` rejected (IsValidDelay requires > 0), so zero-delay per-frame loops would not start via the Watchdog.

## Cause
Watchdog requires a positive delay (L533–535).

## Fix
`GreenvilleZeroDelayInterval` connects `RunService.PreSimulation` directly for literal zero-delay loops (L532–535, L555); every other frame callback uses `GreenvilleFrameInterval`, which prefers `Watchdog.Every(name, 1/60, cb)` and falls back to `PreSimulation` when Watchdog is unavailable (L538–569).

## Check
- Start Boost/Fly: per-frame movement advances smoothly; if Watchdog is loaded, it still caps callbacks to once per frame.
- With Watchdog unavailable, log `[!]` watchdog load failure and Boost/Fly still run on the PreSimulation fallback.
