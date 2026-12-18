# LUMENFALL: A Living Signal

A self-contained browser sci-fi action adventure prototype. No build step, framework, external assets, analytics, or network requests are required.

## Run
Download and Open `index.html` in a modern desktop browser, or serve this folder locally:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Controls
- WASD / arrow keys: move
- Mouse: aim
- Left click: fire
- Space: dash
- Q: Nova pulse
- E: interact with nearby terminals or pickups

## Design notes
- Original setting, protagonist, enemies, and companion character.
- Canvas rendering with a capped device-pixel ratio, delta-time movement, particles, parallax-like layered scenery, camera tracking, hit feedback, and responsive layout.
- Playstyle signals (combat, exploration, curiosity, and care) adjust the companion-link score and are saved in localStorage on the device.
- No account, telemetry, third-party scripts, or network calls.

This is a playable vertical slice, not a full-length commercial game. The current chapter ends after decoding the origin beacon. The mobile layout is responsive, but full virtual joystick movement is not implemented yet.
