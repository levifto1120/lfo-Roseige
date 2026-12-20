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
- Misc tab: Third Person toggle, Camera X / Y / Z offset sliders, Third Person Crosshair toggle
- Third person shows your original player body and hides the first-person viewmodel; everything restores when switched off
- Crosshair draws in the center of the screen while third person is on
- Mouse unlocks while the menu is open and restores the game's cursor when closed
- Settings tab: save / load / delete / refresh configs, auto-load, unload button
- Discord footer button with invite copy
- Reload-safe: prefs carry across reloads, old wrappers go passthrough

## Controls

- RightShift — show / hide panel
- Top-right X — unloads the script
- Settings → Unload Script — unloads from the menu
