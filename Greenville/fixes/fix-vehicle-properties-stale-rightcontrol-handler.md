# Fix — Vehicle Properties RightControl toggling a dead blur plate after reload

- Verified: 2026-12-20 (static read only, runtime not tested)
- Against: `GreenvilleVehicleProperties.lua` SHA-256 `7A465ECE6DF6…`, 258496 B
- Status: fix

## Symptom
Reloading the script without Unload left the old GUI gone but a surviving RightControl handler toggled a dead plate's backdrop blur on the next key press.

## Cause
A MonoUI window installs one RightControl handler; reload without Unload does not clear it (L571–606).

## Fix
`CleanupStaleMonoUIHandlers` runs at startup: scans `getconnections`/`debug.getupvalue` and disconnects any stale RightControl handler so only the current instance owns the key.

## Check
- Execute script, reload it without pressing Unload, press RightControl: the new window hides/shows once; no error and no blur toggle on any old plate.
- After Unload then RightControl: nothing toggles.
