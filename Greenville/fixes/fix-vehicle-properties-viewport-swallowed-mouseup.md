# Fix — Vehicle Properties viewport drag sticking after swallowed mouse-up

- Verified: 2026-12-20 (static read only, runtime not tested)
- Against: `GreenvilleVehicleProperties.lua` SHA-256 `7A465ECE6DF6…`, 258496 B
- Status: fix

## Symptom
A mouse-up swallowed by a button left the 3D preview spinning/dragging stuck.

## Cause
Drag state relied on the release event (L7013–7021).

## Fix
Each frame checks whether `MouseButton1` is still pressed; if not, the drag ends, so a swallowed release cannot stick. The spin loop reads the same pointer state, so dragging anywhere freezes the 10°/s spin until release (L217–218, L7007–7045).

## Check
- Start dragging the preview, release over a button that swallows the event. Next frame the spin resumes; no continued drag.
- While holding drag: spin paused; after release: auto-spin resumes at ~10°/s.
