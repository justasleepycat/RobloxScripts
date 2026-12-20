# Fix — Vehicle Properties gear/final-drive builders rejecting invalid input

- Verified: 2026-12-20 (static read only, runtime not tested)
- Against: `GreenvilleVehicleProperties.lua` SHA-256 `7A465ECE6DF6…`, 258496 B
- Status: fix

## Symptom
Bad inputs in the builders produced NaN/zero ratios or silently did nothing; measure/build ordering could apply nothing.

## Cause
No validation of targets/ratios/gear count and no "Build before Apply" state (L3805–3833, L3846–3903).

## Fix
Validation: non-positive target/diameter/redline/final drive/mult rejected; gear count outside 2–12 rejected; first gear ≤ top ratio rejected; invalid final drive rejected; "Build before Apply" logged when Apply is pressed without a build. Builder defaults: forward count 6, first ratio 3.5, FinalDrive 3.5, FDMult 1, redline 6000, diameter 2.5, target current top or 200; modes "Generate ratios" / "Solve final drive" (L3707–3913).

## Check
- Enter gear count 1 or 13 → `[!]` error, no apply. Enter first ratio ≤ top ratio → error.
- Build then Apply: `Ratios`/`FinalDrive`/`FDMult` change; Apply without build logs "Build before Apply".
