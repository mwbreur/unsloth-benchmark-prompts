Cyberpunk Procedural Synthesizer & Audio-Reactive Core (`fig-005`)
------------------------------------------------------------------

Create an interactive 3D "Cyberpunk Procedural Synthesizer & Audio-Reactive Core" web app inside `./fig-005/` (which syncs to `https://portal.mwbreur.eu/unsloth/fig-005/`).

Follow all rules in AGENTS.md strictly:
- Split the project into clean, modular ES files under 350 lines each: `index.html`, `config.js`, `audio.js`, `shaders.js`, `scene.js`, and `main.js`.
- Use ONLY our local `/unsloth/vendor/` modules via the import map (`three`, `three/addons/controls/OrbitControls.js`, `three/addons/postprocessing/EffectComposer.js`, `three/addons/postprocessing/RenderPass.js`, `three/addons/postprocessing/UnrealBloomPass.js`, `three/addons/postprocessing/OutputPass.js`, `lil-gui`, and `gsap`). Never use external CDNs, and never create a local `vendor/` folder.
- Use `THREE.Timer` (never `THREE.Clock`) and include an inline SVG `<link rel="icon">` in `index.html`.

Technical & Creative Requirements:
1. **Zero-Asset Procedural Web Audio Synthesizer (`audio.js`):**
   - Build a self-contained browser synthesizer using the native Web Audio API (`AudioContext`, `OscillatorNode`, `BiquadFilterNode`, `GainNode`, and `AnalyserNode` with `fftSize = 512`)—no external MP3/WAV files.
   - Include a 16-step sequencer playing a dark synthwave bassline, punchy kick/snare synthesis, and arpeggiated lead, unlocked cleanly on the user's first click (`Start Audio` overlay button).
   - Expose smoothed `bass`, `mid`, `treble`, and raw FFT frequency data each frame.
2. **Custom GLSL Audio-Reactive Shaders (`shaders.js`):**
   - Write a custom `THREE.ShaderMaterial` (vertex + fragment shader) for a central high-subdivision icosahedron core whose vertices displace along normals using 3D simplex/sinusoidal noise driven by `uBass` and `uTime`, shifting colors dynamically with `uMid` and `uTreble`.
   - Add an outer instanced/ring frequency equalizer (`64` glowing bars arranged in a 360-degree halo around the core) reacting to live FFT bins.
3. **Post-Processing & Camera Choreography (`scene.js` & `main.js`):**
   - Use `EffectComposer` + `RenderPass` + `UnrealBloomPass` + `OutputPass` so the deformed core, frequency halo, and reflective grid floor glow intensely on bass hits.
   - Use `GSAP` to trigger subtle camera punch-ins or ring rotations on every 4th beat (downbeat), alongside `OrbitControls` with damping.
4. **Controls & HUD (`index.html` & `main.js`):**
   - Minimalist translucent synth HUD showing `BPM`, `STEP 1–16`, and audio state, plus a `lil-gui` panel with sliders for `BPM (80–160)`, `Filter Cutoff`, `Reactivity`, `Bloom Strength`, and `Mute / Unmute` + `Randomize Pattern` buttons.
