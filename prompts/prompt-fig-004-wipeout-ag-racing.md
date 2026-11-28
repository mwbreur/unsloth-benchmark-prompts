WipEout-Inspired 3D Anti-Gravity Racing Game (`fig-004`)
--------------------------------------------------------

Create a playable 3D anti-gravity futuristic racing game inspired by the classic PlayStation 1 game "WipEout" inside `./fig-004/` (which syncs to `https://portal.mwbreur.eu/unsloth/fig-004/`).

Follow all rules in AGENTS.md strictly:
- Split the project into clean, modular ES files under 350 lines each: `index.html`, `config.js`, `track.js`, `ship.js`, `effects.js`, and `main.js`.
- Use ONLY our local `/unsloth/vendor/` modules via the import map (`three`, `three/addons/postprocessing/EffectComposer.js`, `three/addons/postprocessing/RenderPass.js`, `three/addons/postprocessing/UnrealBloomPass.js`, `three/addons/postprocessing/OutputPass.js`, `lil-gui`, and `gsap`). Never use external CDNs, and never create a local `vendor/` folder.
- Use `THREE.Timer` (never `THREE.Clock`) and include an inline SVG `<link rel="icon">` in `index.html`.

Game & Technical Requirements:
1. **Closed-Loop Elevated Track (`track.js`):**
   - Build a sweeping 3D closed-loop circuit using `THREE.CatmullRomCurve3` with banked turns, elevation changes, glowing side barrier rails, a dark metallic track surface with chevron markings, and 6 glowing cyan/orange **Speed Boost Pads** embedded along the track.
   - Surround the track with a retro-futuristic PS1-inspired skyline (glowing wireframe monoliths, distant floating rings, and volumetric-style light towers).
2. **Anti-Gravity Hover Physics & Controls (`ship.js`):**
   - Build a sharp, low-poly triangulated anti-gravity race craft with twin glowing thruster exhausts and Banking/Pitching visual tilt.
   - Implement custom track-relative hover physics (smooth spring hover height above the track spline, lateral drift/air-brake physics, wall-scrape sparks + speed penalty when hitting the track barriers, and instant velocity surge + `GSAP` FOV kick when crossing a boost pad).
   - Controls: `W / Up` = Thrust, `S / Down` = Brake, `A / D` or `Left / Right` = Steer, `Q / E` = Left/Right Air-Brakes (sharp cornering), `R` = Reset craft to track.
   - Add 2 autonomous AI rival anti-gravity ships racing along the same spline at varying lateral offsets.
3. **Post-Processing & Dynamic Camera (`effects.js` & `main.js`):**
   - Use `EffectComposer` + `RenderPass` + `UnrealBloomPass` + `OutputPass` so thruster plumes, boost chevrons, and barrier neon lines glow vividly.
   - Smooth spring chase camera that lags slightly on tight turns and widens its `fov` dynamically with speed (`GSAP` / smooth interpolation), plus a toggle (`C` key) for First-Person Cockpit/Nose cam.
   - Particle trail / speed-lines effect at high velocity.
4. **PS1-Style Minimalist HUD & `lil-gui` (`index.html` & `main.js`):**
   - Crisp angular WipEout-style HUD showing `SPEED (KM/H)`, `LAP 1/3`, `LAP TIME`, `BEST LAP`, and a `BOOST` indicator.
   - Floating `lil-gui` panel to tweak `Top Speed`, `Hover Stiffness`, `Air-Brake Grip`, and `Bloom Strength`, plus a `Reset Race` button.

---

## Upgrade Path (Phase 2 — Authentic 1995 PS1 Edition)

Upgrade our existing game in `./fig-004/` so it looks, sounds, and handles much closer to the original 1995 PlayStation 1 "WipEout", while keeping all files under 350 lines and following AGENTS.md strictly:

1. **Authentic PS1 Visual Mode & Track Polish (`track.js`, `effects.js`, `main.js`):**
   - Add a `PS1 Retro Mode` toggle in `lil-gui` (ON by default) that renders at a crisp low internal resolution (`640x480` scaled to fullscreen with CSS `image-rendering: pixelated`), disables anti-aliasing, uses `flatShading: true` vertex-lit low-poly geometry, and adds classic PS1 horizon distance fog (`THREE.Fog`).
   - Add a floating Start/Finish gantry arch with holographic lights, trackside chevron billboards, and distinct blue `SPEED` chevrons + red/gold `WEAPON` pads (`X` grid) embedded in the track.

2. **Craft Select, Weapons & Heavier WipEout Physics (`ship.js`, `config.js`):**
   - Add 4 classic-inspired team liveries/stats selectable before race start or in `lil-gui` (Agile Blue/Yellow, Balanced Red/White, Heavy Purple/Gold, High-Speed White/Blue).
   - Add a `SHIELD` energy bar (`0–100%`) that drains on wall scrapes (with metallic spark bursts) and recharges when passing through the pit lane / start gantry.
   - Driving over a `WEAPON` pad grants a random pickup (`ROCKET`, `TURBO`, or `SHIELD`), fired with `Space` (rockets fly forward along the track spline and slow down rival ships on hit).

3. **The Designers Republic-Inspired Vector HUD & Minimap (`index.html`, `main.js`):**
   - Upgrade the HUD to a bold 90s geometric vector layout with a curved SVG speed/thrust arc, `SHIELD` bar, `POSITION 1/3`, `LAP 1/3`, active weapon badge, and a live 2D SVG top-down **Track Minimap** plotting the spline and moving dots for player + AI rivals.

4. **Procedural 138 BPM Techno Soundtrack & Turbine Engine (`audio.js`):**
   - Add a new `< 350`-line `audio.js` module using the native Web Audio API (unlocked on first keypress/click) with a velocity-pitched anti-gravity engine hum, wall-scrape noise, weapon fire SFX, and a toggleable 138 BPM 90s acid/breakbeat synth loop.
