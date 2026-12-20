# Progress — GreenvilleTests & PoC Gaps

- Date: 2026-12-20
- Verified: 2026-12-20 (static read only; no runtime test)
- Status: OPEN (static read only; no runtime test)
- Against: `GreenvilleTests.lua` SHA-256 `A44D1B75581B…`, 42856 B; PoCs as named

## Gaps observed
- `GreenvilleTests`: `self` profile commented out of `PROFILES` (L1356–1359) though documented; header says "Returns the table" (L18) but file returns nothing (no top-level return).
- `GreenvilleTests` self-profile cleanup zeroes wheel velocity/torque instead of restoring originals (L1260–1274) — state change on own car only.
- `GreenvilleTests` reach tests fire real remotes at other players (`SeatEV`, `LockEV`, `Arrest`, `CarControl`) — opt-in only; some verify only visually (`bSmoke`, `CrashFXEvent`).
- `PoC Sahara Delivery` `GetNode` iterates `pairs(data.ActiveLocations)` — order not guaranteed; picks arbitrary node (L73–90).
- `PoC Anti-Cheat Disable` "still alive after every trigger" is a claim; `Verify` reports state (L201–246).
- `PoC Client Crash` trigger values are author-measured; run `Verify()`/`Threshold()` on the current CPU.
- `PoC Avatar Scale Clamp` caps (Height 0.80–1.05 etc.) are author-claimed measured results (L19–34).
- `PoC Avatar Manager` remote `Apply` ownership claim is a comment; server behavior untested.

## Next check
- Run `GreenvilleTests.Run("arithmetic")` in a live client and record pass/fail; then `Run("probe")` on a spawned car; update notes with real values.

## Check
- Re-run the static checks and the live test named above; update Status and date. If the file hash changed, re-read the note first.
