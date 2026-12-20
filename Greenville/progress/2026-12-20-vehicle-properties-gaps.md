# Progress — Vehicle Properties Known Gaps

- Date: 2026-12-20
- Verified: 2026-12-20 (static read only; no runtime test)
- Status: OPEN (static read only; no runtime test)
- Against: `GreenvilleVehicleProperties.lua` SHA-256 `7A465ECE6DF6…`, 258496 B

## Gaps observed
- Two different speed constants: `SPEEDOMETER_MPH_PER_STUD = 0.559234` (L130–137, used by Boost/Fly/Downforce/WheelLock) vs `SPEED_FACTOR = 0.56818181818181812` (L1005, L3632, L4202, used by ComputeMaxSpeed/builders/measure). Reason not stated; verify which matches the dial.
- Header comment says client-side local only; server owns real car and changes are lost on respawn (L90–91). Verify which groups survive a respawn.
- `ApplyDriveSettings` ignores invalid entries silently (non-positive numbers, unknown keybind/mode, non-boolean lerp) (L412–451) — confirm intended.
- Tune poll 0.5 s may miss a chassis write that happens faster (L1039–1040). Watch a fast-changing tune field.
- Preset search renders only first 16 matches (L142); confirm limit is intentional.
- `Unload` path and rebuild when `MonoUI` missing: script returns early, leaving nothing loaded (L107–112).

## Next check
- Measure the in-game dial at a known speed and compare against both conversion constants; record which one is right, then update the note.

## Check
- Re-run the static checks and the live test named above; update Status and date. If the file hash changed, re-read the note first.
