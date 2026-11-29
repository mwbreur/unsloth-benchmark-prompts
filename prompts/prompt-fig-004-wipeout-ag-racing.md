WipEout (1995 PS1) 3D Anti-Gravity Racing Game (`fig-004`)
----------------------------------------------------------

Create a playable 3D anti-gravity futuristic racing game authentically inspired by the 1995 PlayStation 1 classic "wipEout" inside `./fig-004/` (which syncs to `https://portal.mwbreur.eu/unsloth/fig-004/`).

Follow all rules in AGENTS.md strictly:
- Split the project into clean, modular ES files under 350 lines each: `index.html`, `config.js`, `tracks-data.js`, `textures.js`, `track.js`, `ship-models.js`, `ship.js`, `effects.js`, `audio.js`, `menu.js`, and `main.js`.
- Use ONLY our local `/unsloth/vendor/` modules via the import map (`three`, `three/addons/postprocessing/EffectComposer.js`, `three/addons/postprocessing/RenderPass.js`, `three/addons/postprocessing/UnrealBloomPass.js`, `three/addons/postprocessing/OutputPass.js`, `lil-gui`, and `gsap`). Never use external CDNs, and never create a local `vendor/` folder.
- Use `THREE.Timer` (never `THREE.Clock`), include an inline SVG `<link rel="icon">` in `index.html`, and output the clickable live URL (`https://portal.mwbreur.eu/unsloth/fig-004/`) in your final response.

Game, Physics & Visual Architecture:

1. **Three Selectable 1995 PSX Circuits (`tracks-data.js`, `textures.js`, `track.js`):**
   - Generate crisp low-res (`64x64` / `128x128`) procedural `<canvas>` textures with `THREE.NearestFilter` (no mipmap blur) for segmented concrete/asphalt track tiles, painted edge curbs, pixelated blue `>>` Speed Boost pads, red/gold `X` Weapon Grid pads, faceted canyon cliffs, vaulted tunnel walls, checkered start gantry, and 90s sponsor billboards (`FEISAR`, `AG-SYS`, `QIREX`, `AURICOM`).
   - Define 3 closed-loop `THREE.CatmullRomCurve3` circuits (`7x–8x` ship wingspan wide) with banked turns, elevation jumps, and matching sky/horizon fog (`THREE.Fog`):
     1) **ALTIMA VII:** Bright daylight alpine canyon with high-speed S-curves and jump crests.
     2) **KARBONIS V:** Sunset orange red-mesa desert with tight hairpins and frequent weapon pads.
     3) **SILVERSTREAM:** Deep twilight cyber circuit with corkscrew drops and glowing trusses.
   - Build left and right barrier walls directly from the exact outer edge vertices of the sampled road cross-sections (`edgeL`, `edgeR` extruded vertically along `up`) so walls align 100% flush with the road edges with zero clipping.

2. **Iconic 1995 PS1 Craft Models & True 3D Newtonian Hover Physics (`ship-models.js`, `ship.js`, `config.js`):**
   - Build faceted (`flatShading: true`) multi-part 1995 PS1 craft with tinted canopies, dorsal fins, glowing twin thruster cones, and animated left/right air-brake flaps:
     - **Twin-Prong Forked Hull** (`FEISAR` blue/yellow, `AG-SYSTEMS` red/white).
     - **Needle-Delta Spear Hull** (`QIREX` purple/gold, `AURICOM` white/blue).
   - Implement **true 3D world position & velocity (`pos`, `vel`)** physics (not spline-locked rails):
     - `W / Up` = Thrust along nose forward vector, `S / Down` = Brake/Reverse, `A / Left` = Turn LEFT, `D / Right` = Turn RIGHT, `Q` = Left Air-Brake, `E` = Right Air-Brake, `Space` = Fire Weapon, `R` = Reset to track, `C` = Toggle Chase / Cockpit camera.
     - Query the nearest point on the track spline below the craft: apply a vertical anti-gravity hover spring + damper (`hoverHeight`) over the track, and real downward gravity when launching off crests/jumps so the craft catches air and compresses on landing.
     - Retain sideways velocity momentum for true aerodynamic drift; holding `Q` or `E` applies sharp yaw turn torque, asymmetric lateral air-brake drag, and visibly flares the matching air-brake flap.
     - Wall collisions slide smoothly along the barrier normal with sparks and `SHIELD` drain (`0–100%`, recharged at the start gantry).
     - Weapon pads grant `ROCKET`, `TURBO`, or `SHIELD` pickups; rockets fly forward along the track and slow down the 2 AI rival ships on hit.

3. **1995 PSX Vertex-Jitter Shader, Post-Processing & Procedural 138 BPM Audio (`effects.js`, `audio.js`):**
   - Add a `PS1 Retro Mode` toggle in `lil-gui` (ON by default) that renders at a crisp low internal resolution (`640x480` scaled fullscreen with CSS `image-rendering: pixelated`), uses `material.onBeforeCompile` clip-space vertex snapping (`160x120` grid) for authentic 1995 PS1 polygon wobble, and routes post-processing through `EffectComposer` + `RenderPass` + `UnrealBloomPass` + `OutputPass` with `GSAP` FOV speed kicks on boost pads.
   - Build a self-contained Web Audio API synthesizer (`audio.js`, unlocked on first user interaction, toggleable with `M`) with velocity-pitched turbine engine hum, wall-scrape noise, weapon SFX, and a 138 BPM 90s acid/breakbeat synth soundtrack.

4. **The Designers Republic Vector HUD, Start Menu & `lil-gui` (`index.html`, `menu.js`, `main.js`):**
   - Launch into a 90s geometric PS1 Start Overlay (`Esc` to reopen anytime) to pick **Track**, **Team Craft**, and **Launch Race**.
   - Display a crisp angular vector HUD with curved SVG speed/thrust arc (`KM/H`), `SHIELD` bar, `POSITION 1/3`, `LAP 1/3`, `LAP TIME`, `BEST LAP`, active `WEAPON` badge, and a live 2D SVG top-down **Track Minimap** plotting the circuit and moving dots for player + AI rivals, plus a `lil-gui` tuning panel.
