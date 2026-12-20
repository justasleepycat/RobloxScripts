# GreenvilleTests — Profiles, Usage, and Reading Results

- Verified: 2026-12-20 (static read only, runtime not tested)
- Against: `GreenvilleTests.lua` SHA-256 `A44D1B75581B…`, 42856 B
- Status: permanent how-to

## Usage (L4–22, L1434–1472)
- Console-only; no ScreenGui, no gethui. Load as script.
- `GreenvilleTests.Run("arithmetic")` | `Run("probe")` | `Run("self")` | `Run("reach", "PlayerName"|abbrev)`.
- Wrappers: `GreenvilleTests.Arithmetic()`, `.Probe()`, `.Self()`, `.Reach(target)`. Published to `getgenv()`/`_G`.
- `Run` returns true only if all tests returned truthy; unknown profile logs error and returns false.
- Auto-run: `AUTO_RUN = { "arithmetic", "probe" }` run unattended at load; `self` and `reach` stay manual because they move your car / fire at others.

## Profiles
- **arithmetic** (pure math, L300–525): float32 magnitude ceiling vs `sqrt(FLT_MAX/3)`; comparison inversion at `inf` for `InteriorStreaming.lua` and `OriginalRender.lua`; cell-scan non-advancing loop (bounded by `CELL_PROBE_LIMIT=4096`); bucket aliasing at `2e17` vs `2e17+1e9`; `math.max` nan wait delay.
- **probe** (read-only DataModel, L528–825): 25 named remotes under `ReplicatedStorage.Remote` (including `RPSpeedCheck`, `Mismatch`, `Impact`, `PoliceTicket`) + `GvOS` children; `SeatInstances` counts/locked/foreign; own car `Wheels` constraints (`HingeConstraint`/`CylindricalConstraint` expected for `#AV`); ownership via `ReceiveAge==0` and `Anchored==false`; streaming tags `RenderInterior_LOADED`, `RenderInterior`, `RenderObject`; RenderObjects count.
- **reach** (opt-in at others, L849–1181): `CarControl:FireServer(name,"Toggle","Head")` attribute diff; car remotes `FlipEv`, `bSmoke`, `CrashFXEvent`, `ConvertibleEvent`, `Repair`; `SeatEV:FireServer(seat)` on locked foreign seat; `LockEV:InvokeServer({Type="EjectUser", Seat=occupied})`; `Arrest:InvokeServer(player,"ToJail")` checks target moved >100 studs in 1.5 s.
- **self** (own car, L1185–1339): wheel motor authority (`AngularVelocity=1e6`, `MotorMaxTorque=math.huge`, expects `DriveSeat.AssemblyLinearVelocity > 50` in 0.5 s); wheel physical properties `PhysicalProperties.new(0.7,0.3,1,0,100)`, checks Elasticity readback, restores originals.

## Reading results
- `LogCheck(name, ok, detail)`; `nil` ok is INFO. Errors inside a test are pcall-caught and logged as FAIL "raised:" (L1416–1421).
- `ResolvePlayer` accepts Player, `"__self"`, exact name, or substring abbreviation. `RequireForeignPlayer` refuses self.

## Check
- Run `GreenvilleTests.Run("arithmetic")` at load: each check prints INFO/FAIL; overall return true. `Run("probe")` requires a spawned character and own car; missing own car/info is reported, not necessarily failure.
- `Run("self")`: NOTE — the self block is commented out of `PROFILES` (L1356–1359), so `Run("self")` reports "unknown profile"; check this before relying on the self profile.
