# lfo-Roseige

Roseige recoil control — scales the game's `FirstPerson.Recoil` camera values for every weapon so shots stay steady.

## Loadstring

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/levifto1120/lfo-Roseige/main/roseige.lua"))()
```

## Features

- Recoil Reduction slider: 0% (stock) to 100% (zero recoil)
- Scales up, right, roll, kickUp, kickRight on every weapon call
- Weapon-less probe calls pass through untouched
- Toggle to disable without unloading
- WindUI panel, toggle key RightShift
- Reload-safe: prefs carry across reloads, old wrappers go passthrough

## Controls

- RightShift — show / hide panel
- Enabled toggle
- Recoil Reduction slider 0–100 (default 100)
