# Unsloth LLM Benchmark Prompts

A curated collection of challenging prompts used to evaluate the code generation, 3D graphics, physics simulation, and software architecture capabilities of Large Language Models (especially locally run / Unsloth-quantized models).

> Inspired by [karminski/awesome-llm-benchmark-prompts](https://github.com/karminski/awesome-llm-benchmark-prompts).

## Base Environment & `AGENTS.md` Rules

All benchmark prompts in this repository are evaluated inside a shared sandbox/deployment environment governed by **[`AGENTS.md`](./AGENTS.md)**. Models are expected to follow its rules strictly alongside each prompt:

- **Live Auto-Sync Deployment:** Projects saved into a named subfolder (e.g. `./fig-004/`) automatically sync via `unsloth-websync.service` to `/home/michiel/web-projects/` (SSHFS mount to the homelab web server) and go live at `https://portal.mwbreur.eu/unsloth/<subfolder>/`.
- **Local Vendor Modules Only (No CDNs):** Pre-installed under `/unsloth/vendor/` (`three` r187 + `addons/`, `cannon-es`, `lil-gui`, `gsap`) and loaded via a strict `<script type="importmap">`.
- **Modern Three.js r187 APIs:** `THREE.Timer` (no deprecated `THREE.Clock`), `THREE.SRGBColorSpace`, and `OutputPass` at the end of `EffectComposer` chains.
- **Strict Modularity & Completeness:** Every ES module kept under **350 lines**, written completely top-to-bottom with inline SVG favicons and no infinite retry loops.

See the full base instruction file in **[`AGENTS.md`](./AGENTS.md)**.

## Benchmark Scenarios

| Prompt | Description | Capabilities Tested |
|--------|-------------|---------------------|
| [fig-003-cybernetic-newtons-cradle](./prompts/prompt-fig-003-cybernetic-newtons-cradle.md) | Interactive 3D "Cybernetic Newton's Cradle & Gravity Reactor" with pendulum physics, bloom post-processing, and `lil-gui` controls (Three.js + Cannon-es) | ![](https://img.shields.io/badge/3D-Three.js-61DAFB?style=flat-square) ![](https://img.shields.io/badge/Physics-Cannon--es-FF6B35?style=flat-square) ![](https://img.shields.io/badge/Constraints-Pendulum-FF6B35?style=flat-square) ![](https://img.shields.io/badge/PostFX-UnrealBloom-9333EA?style=flat-square) ![](https://img.shields.io/badge/UI-lil--gui-5865F2?style=flat-square) ![](https://img.shields.io/badge/Architecture-Modular_ES-2EA043?style=flat-square) |
| [fig-004-wipeout-ag-racing](./prompts/prompt-fig-004-wipeout-ag-racing.md) | Playable 1995 PS1 "wipEout" 3D anti-gravity racer with 3 selectable circuits, procedural nearest-filter textures, true 3D Newtonian hover/air-brake physics, PSX vertex-jitter shader, 138 BPM Web Audio synth, and Designers Republic SVG HUD/minimap (Three.js + GSAP + Web Audio) | ![](https://img.shields.io/badge/3D-Three.js-61DAFB?style=flat-square) ![](https://img.shields.io/badge/Curve-CatmullRom3D-2EA043?style=flat-square) ![](https://img.shields.io/badge/Physics-3D_Newtonian_Hover-FF6B35?style=flat-square) ![](https://img.shields.io/badge/Shader-PSX_Vertex_Jitter-1B1F23?style=flat-square) ![](https://img.shields.io/badge/Audio-Web_Audio_138BPM-FF6B35?style=flat-square) ![](https://img.shields.io/badge/PostFX-UnrealBloom_GSAP-9333EA?style=flat-square) ![](https://img.shields.io/badge/UI-SVG_HUD_Minimap-5865F2?style=flat-square) ![](https://img.shields.io/badge/Architecture-Modular_ES-2EA043?style=flat-square) |
| [fig-005-cyberpunk-synth-core](./prompts/prompt-fig-005-cyberpunk-synth-core.md) | Interactive 3D "Cyberpunk Procedural Synthesizer & Audio-Reactive Core" with Web Audio 16-step sequencer, custom GLSL noise shader, 64-bar FFT halo, and `GSAP` beat choreography (Three.js + Web Audio + GSAP) | ![](https://img.shields.io/badge/3D-Three.js-61DAFB?style=flat-square) ![](https://img.shields.io/badge/Audio-Web_Audio_API-FF6B35?style=flat-square) ![](https://img.shields.io/badge/Shader-Custom_GLSL-1B1F23?style=flat-square) ![](https://img.shields.io/badge/Motion-GSAP_Beats-9333EA?style=flat-square) ![](https://img.shields.io/badge/PostFX-UnrealBloom-9333EA?style=flat-square) ![](https://img.shields.io/badge/UI-HUD_lil--gui-5865F2?style=flat-square) ![](https://img.shields.io/badge/Architecture-Modular_ES-2EA043?style=flat-square) |
| [webgpu-gargantua-black-hole](./prompts/prompt-webgpu-gargantua-black-hole.md) | Real-time movie-grade relativistic black hole simulation (Interstellar Gargantua) with Kerr geodesic raymarching, Lense-Thirring frame-dragging, 3D volumetric Beer-Lambert accretion disk, Doppler beaming, and 5-mip Kawase HDR bloom + ACES tone mapping (WebGPU + WGSL) | ![](https://img.shields.io/badge/GPU-WebGPU_WGSL-1B1F23?style=flat-square) ![](https://img.shields.io/badge/Physics-Kerr_Geodesics-FF6B35?style=flat-square) ![](https://img.shields.io/badge/Rendering-Volumetric_Raymarch-2EA043?style=flat-square) ![](https://img.shields.io/badge/Optics-Doppler_Beaming-FF6B35?style=flat-square) ![](https://img.shields.io/badge/PostFX-Kawase_HDR_ACES-9333EA?style=flat-square) ![](https://img.shields.io/badge/Sampling-2x2_RGSS_IGN-61DAFB?style=flat-square) |

## Usage

Each prompt lives in [`prompts/`](./prompts/) as a standalone Markdown file, preserved verbatim as used in live model evaluations (including local directory targets, `AGENTS.md` constraints, and local vendor import-map paths).

To test a model, copy the prompt from any file in [`prompts/`](./prompts/) and run it against your model or coding agent.

## Security

Please see [SECURITY.md](SECURITY.md) for private vulnerability reporting and safe-testing guidance.

## License

[MIT](./LICENSE)
