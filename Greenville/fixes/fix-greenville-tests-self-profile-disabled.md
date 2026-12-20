# Fix — GreenvilleTests `Run("self")` reports unknown profile

- Verified: 2026-12-20 (static read only, runtime not tested)
- Against: `GreenvilleTests.lua` SHA-256 `A44D1B75581B…`, 42856 B
- Status: fix (behavior confirmed by static read)

## Symptom
`GreenvilleTests.Run("self")` fails with "unknown profile", even though the header documents `self`.

## Cause
The `self` entries are commented out of `PROFILES` (L1356–1359), so the profile is not registered. Header L18 also claims a top-level `return GreenvilleTests`, but the file publishes to `getgenv()`/`_G` instead (L1455–1472).

## Fix
No code fix applied (read-only pass). Workaround: call `GreenvilleTests.Self()`? No — it also routes through `Run("self")` and hits the same missing profile. To run self checks, uncomment the entries at L1356–1359, or rely on `arithmetic`/`probe` only.
Flag the stale header lines when editing.

## Check
- `print(GreenvilleTests.Run("self"))` currently returns false and logs the unknown-profile error. After uncommenting L1356–1359, `Run("self")` executes wheel motor authority and physical properties tests.
