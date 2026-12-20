# Vehicle Properties — Presets, Files, and Drive Config

- Verified: 2026-12-20 (static read only, runtime not tested)
- Against: `GreenvilleVehicleProperties.lua` SHA-256 `7A465ECE6DF6…`, 258496 B
- Status: permanent how-to

## Files (L35–36, L139–141, L1983–2012)
- Presets + drive config: `GreenvilleVehicleProperties.presets.json` in executor workspace.
- Schema v2: `{ version = 1, drive = CaptureDriveSettings(), presets = State.presets }`; legacy bare array accepted.
- Preset fields: `id, name, carId, carName, trim, autoLoad, savedAt, values, drive` (L1907–1917).
- Value tags: `n` number, `s` string, `b` boolean, `c` Color3 `{r,g,b}`, `e` EnumType+Name, `t` table (L1799–1867).
- Drive config: `{ boost={strength,maxSpeedMph,duration,axes,keybind}, fly={maxSpeedMph,mode,lerp,keybind} }` (L395–409).
- No file API (`readfile`/`writefile`) → presets live for the session only and log `[!]` (L1962–1964, L1995–1997).

## Behavior
- Presets are per car (`carId`); only the current car's presets show; search is case-insensitive substring on name (L3391–3402).
- One AUTO-LOAD preset per car is enforced even in a hand-edited file; auto-load fires once per car instance (`State.autoLoadedCar`) (L1922–1932, L2105–2110).
- Applying a preset releases textbox focus first, applies all non-readonly values silently, then toasts "re-enter for chassis values" when chassis-read keys exist (L2051–2103).
- Rename: non-empty ≤40 chars, case-insensitive unique per car. Delete needs second "Confirm" click (L3093–3104, L3362–3376).

## Check
- Save a preset, rejoin, verify `GreenvilleVehicleProperties.presets.json` contains it under the car's `carId`; mark AUTO and re-enter the car: values apply once.
- Hand-edit the file to two autoLoad presets for one car; on load only one must remain active. Corrupt JSON: log `[!]` invalid JSON and session-only presets still work.
