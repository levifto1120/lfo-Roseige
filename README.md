# lfo-Roseige

Roseige utility - recoil control, no spread, ESP, aimbot, and freecam.

## Loadstring

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/levifto1120/lfo-Roseige/main/roseige.lua"))()
```

## Features

- Aim tab: Aimbot with Aim Key (click the row, then press any key or mouse button - Escape cancels), Target Bone (Head locks the real visible head part via the HN attribute / Neck joint, never the invisible decoy or a guessed blend; Torso aims mid-chest), FOV Radius, Smoothness, Reaction Delay, Vischeck (aimbot only: on = only locks enemies with clear line of sight to the chosen bone; off = can aim through walls), FOV Circle, Target Tracer (color / thickness) - teammate players are skipped when TeamId attributes differ
- ESP tab: Boxes, Names, Health Bars, Distance, Tracers, Max Distance, ESP Color, Box / Tracer Thickness - shows every fog-of-war streamed enemy through walls (vischeck is aimbot-only; live player characters never block the sight ray)
- Recoil tab: Recoil Control toggle + Recoil Reduction slider (0% stock to 100% zero recoil), No Spread toggle (zeros the per-weapon crosshair spread values in FirstPerson.Data that drive ShotLine.direction, plus per-attachment crosshair copies; restored on disable / cleanup)
- Camera tab: Freecam toggle + Freecam Key (click the row, then press any key or mouse button to toggle Freecam; default None) + Freecam Speed slider (mouse look, WASD/Space/E/Ctrl/Q flight)
- Settings tab: Config Name, Auto Load, Saved Configs dropdown, Save / Load / Delete / Refresh, Unload Script
- Discord footer button (Discord invite copy / status)
- Mouse unlocks while the menu is open and restores the game's cursor when closed
- Reload-safe: prefs carry across reloads, old wrappers go passthrough

## Controls

- RightShift - show / hide panel
- Top-right X - unloads the script
- Settings -> Unload Script - unloads from the menu
