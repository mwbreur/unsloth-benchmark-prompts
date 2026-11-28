Cybernetic Newton's Cradle & Gravity Reactor (`fig-003`)
--------------------------------------------------------

Create an interactive 3D "Cybernetic Newton's Cradle & Gravity Reactor" web app inside `./fig-003/` (which syncs to `https://portal.mwbreur.eu/unsloth/fig-003/`).

Follow all rules in AGENTS.md strictly:
- Split the project into clean, modular ES files under 350 lines each: `index.html`, `config.js`, `physics.js`, `scene.js`, and `main.js`.
- Use ONLY our local `/unsloth/vendor/` modules via the import map (`three`, `three/addons/controls/OrbitControls.js`, `three/addons/postprocessing/EffectComposer.js`, `three/addons/postprocessing/RenderPass.js`, `three/addons/postprocessing/UnrealBloomPass.js`, `three/addons/postprocessing/OutputPass.js`, `cannon-es`, and `lil-gui`). Never use external CDNs.

Scene & Features:
1. Build a glowing cybernetic frame suspending 5 metallic spheres on constraints/pendulums in `cannon-es`, plus a central glowing energy core underneath that pulses when spheres collide.
2. Add post-processing bloom (`EffectComposer` + `UnrealBloomPass` + `OutputPass`) so collision sparks and neon edges glow against a dark grid floor.
3. Add a `lil-gui` control panel with:
   - "Launch End Sphere" button (applies impulse to swing the first sphere)
   - "Drop Chaos Cube" button (spawns a glowing physics cube above the cradle that smashes into the swinging spheres)
   - Sliders for `Bloom Strength`, `Restitution (Bounciness)`, and `Gravity`.
4. Include `OrbitControls` with damping and an inline SVG favicon.
