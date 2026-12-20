# Fix — Vehicle Properties Motor derived rows not updating after apply

- Verified: 2026-12-20 (static read only, runtime not tested)
- Against: `GreenvilleVehicleProperties.lua` SHA-256 `7A465ECE6DF6…`, 258496 B
- Status: fix

## Symptom
After applying a preset/motor tune, Max speed / Acceleration rows kept showing old values.

## Cause
Tune fields have no attribute changed signal; the 0.5 s poll only refreshes a row when `entry.value` differs from the tune. Applying a preset writes `entry.value`, so the widget was not told (L1039–1040, L1535–1543, L2605–2617).

## Fix
Motor apply refreshes derived rows and draws the widget directly; poll skips rows whose value matches; derived rows recomputed separately (L1063–1073, L1533–1545).

## Check
- Apply a preset with changed Horsepower/gearing; Max speed and Acceleration rows must change in the same frame as the apply, not after 0.5 s.
- Change the same field from the chassis side; row must update within ~0.5 s (poll).
