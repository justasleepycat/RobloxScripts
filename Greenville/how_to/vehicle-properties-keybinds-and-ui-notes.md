# Vehicle Properties — Keybinds, Binds, and Collision Panel

- Verified: 2026-12-20 (static read only, runtime not tested)
- Against: `GreenvilleVehicleProperties.lua` SHA-256 `7A465ECE6DF6…`, 258496 B
- Status: permanent how-to

## Keybind options (L309–355)
- `None`; `F1..F18` (only keys the enum exposes — F16–F18 appear if the client exposes them); `Keypad0-9`, `KeypadPlus/Minus/Divide/Multiply/Period/Enter/Equals`, `NumLock`; `Wheel Forward`/`Wheel Backward` via `LocalPlayer:GetMouse()`.
- Mouse side buttons (Button4/5) and F16–F18 are not exposed by this client; wheel forward/back are the only mouse binds (L309–323).
- Keybinds are matched in `InputBegan` and ignored while a TextBox is focused (L5943–5960); wheel bindings connect `DriveMouse.WheelForward/WheelBackward` (L5924–5941, L7051–7062).

## Wheel bind behavior
- Boost key runs `StartBoost`; Fly key toggles `SetFly` (L5943–5960). Boost requires DriveSeat not in Fly, not already boosting, nonzero axes (L5478–5515); stops at MaxSpeedMph (L5456) and "Boost finished" when duration expires (L5472).
- Fly requires DriveSeat; stops any active Boost; anchors seat per mode; resets camera/mouse on disable (L5701–5831). Fly freezes captured CFrames 1.5 s on enable (L5641) and captures trailer offset from seat to trailer pivot (L5590–5603).

## Collision Filters
- 8 categories: Players, Vehicles, Trees, Streetlights, Fences, Railings, Street signs, Poles (L4929–4938).
- Client-only, only while ticked; original `CanCollide` per part remembered and restored on untick/unload/car change (L4924–4927). Re-asserted every PreSimulation frame because intervals miss fast players (L4924–4927).
- Bounded scan `GetPartBoundsInRadius(center, 1200)` + `DescendantAdded` + watchdog rescan 1.0 s; whole-map scan was slow and looked dead in Greenville (L5200–5215, L5263). List height clamp 140–260 (L6157).

## Check
- Bind Boost to a key, focus a textbox, press key: Boost must not fire; defocus and press again: Boost starts and status shows "Boost finished" at duration.
- Tick Trees near trees and drive through: no collision with trees only; untick restores original `CanCollide` (verify prop's value).
