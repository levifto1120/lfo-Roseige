# lfo-Roseige

Roseige recoil control — scales the game's `FirstPerson.Recoil` camera values for every weapon so shots stay steady, with optional humanization so the compensation looks natural.

## Loadstring

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/levifto1120/lfo-Roseige/main/roseige.lua"))()
```

## Features

- Recoil Reduction slider: 0% (stock) to 100% (zero recoil)
- Humanization toggle + amount slider: traces a near-circular recoil loop (shots advance around a circle with slight angle/radius wobble) so the reduced pattern looks natural
- Scales up, right, roll, kickUp, kickRight on every weapon call
- Weapon-less probe calls pass through untouched
- Mouse unlocks while the menu is open and restores the game's cursor when closed
- Settings tab: save / load / delete / refresh configs, auto-load, unload button
- Discord footer button with invite copy
- Reload-safe: prefs carry across reloads, old wrappers go passthrough

## Controls

- RightShift — show / hide panel
- Top-right X — unloads the script
- Settings → Unload Script — unloads from the menu
