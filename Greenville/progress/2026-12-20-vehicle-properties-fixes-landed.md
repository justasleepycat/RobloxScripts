# Progress — Vehicle Properties Fixes Recorded (from source comments)

- Date: 2026-12-20
- Verified: 2026-12-20 (static read only; no runtime test)
- Status: DONE (static read only; fixes already present in source, not runtime re-tested)
- Against: `GreenvilleVehicleProperties.lua` SHA-256 `7A465ECE6DF6…`, 258496 B

## Fixes recorded in source
- Motor derived rows stale after preset apply → direct widget refresh + derived recompute (L1533–1545).
- Stale RightControl blur handler after reload → `CleanupStaleMonoUIHandlers` (L571–606).
- Zero-delay Watchdog rejection → direct PreSimulation for zero delay (L532–535).
- Swallowed mouse-up drag stick → per-frame button check (L7013–7021).
- Whole-map collision scan slow/dead → bounded radius 1200 + DescendantAdded + watchdog (L5200–5215).
- Gear/final-drive builder invalid inputs → validation + build-before-apply (L3805–3903).
- Live Apply avoids last-gear crash → no shift-key injection / forced gear (L940, L4486–4569).
- Stale collision state restored on untick/unload/car change (L4924–4927); per-category logs (L5300–5318).

## Check
- Each fix note in `../fixes/` carries its own Check. Run the five quick ones (reload handler, zero-delay Boost, viewport drag, collision tick, gear builder invalid input) in a live client and mark verified.
