# Crimson ASCII Eye — Interactive Web Version

A gothic crimson ASCII eye that follows your cursor: 3D spherical gaze, spring damping,
pupil constriction, anatomical eyelids, natural blinking and glitch pulses.

Open `index.html` in any browser (F11 for fullscreen) — no build, no dependencies, no network calls.

## Controls

| Input | Action |
|---|---|
| Move mouse | the eye follows |
| Left click | blink + focus glitch pulse |
| `Space` | blink |
| `G` | glitch pulse |
| `F` | fullscreen |
| `H` | parameter panel |
| `R` | reset parameters |
| Wheel | eye size |

## URL parameters

```
index.html?detail=240&eye=0.72&accent=9e1419&glitch=1&grain=1&blink=8&sens=1&speed=0.55&soft=0&code=0&sound=1&panel=1
```

`detail` (120–420) is the only real performance lever: 150 ≈ 75 fps, 240 ≈ 27 fps,
300 ≈ 21 fps, 420 ≈ 9 fps on an RTX 5060 laptop at a 1252×804 window.
The panel header shows the live frame rate.

## Credits & license

Based on [Deathmetal-1/crimson-ascii-eye](https://github.com/Deathmetal-1/crimson-ascii-eye) (MIT),
whose prototype is *Eye - Crimson* by @larpmde. MIT — see `LICENSE`. The original authorship
stays with its authors; this copy adds a URL/panel parameter layer and a few fixes.
