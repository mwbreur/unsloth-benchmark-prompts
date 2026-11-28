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
