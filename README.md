# Unsloth LLM Benchmark Prompts

A curated collection of challenging prompts used to evaluate the code generation, 3D graphics, physics simulation, and software architecture capabilities of Large Language Models (especially locally run / Unsloth-quantized models).

> Inspired by [karminski/awesome-llm-benchmark-prompts](https://github.com/karminski/awesome-llm-benchmark-prompts).

## Benchmark Scenarios

| Prompt | Description | Capabilities Tested |
|--------|-------------|---------------------|
| [fig-003-cybernetic-newtons-cradle](./prompts/prompt-fig-003-cybernetic-newtons-cradle.md) | Interactive 3D "Cybernetic Newton's Cradle & Gravity Reactor" with pendulum physics, bloom post-processing, and `lil-gui` controls (Three.js + Cannon-es) | ![](https://img.shields.io/badge/3D-Three.js-61DAFB?style=flat-square) ![](https://img.shields.io/badge/Physics-Cannon--es-FF6B35?style=flat-square) ![](https://img.shields.io/badge/Constraints-Pendulum-FF6B35?style=flat-square) ![](https://img.shields.io/badge/PostFX-UnrealBloom-9333EA?style=flat-square) ![](https://img.shields.io/badge/UI-lil--gui-5865F2?style=flat-square) ![](https://img.shields.io/badge/Architecture-Modular_ES-2EA043?style=flat-square) |
| [fig-004-wipeout-ag-racing](./prompts/prompt-fig-004-wipeout-ag-racing.md) | Playable 1995 PS1 "wipEout" 3D anti-gravity racer with 3 selectable circuits, procedural nearest-filter textures, true 3D Newtonian hover/air-brake physics, PSX vertex-jitter shader, 138 BPM Web Audio synth, and Designers Republic SVG HUD/minimap (Three.js + GSAP + Web Audio) | ![](https://img.shields.io/badge/3D-Three.js-61DAFB?style=flat-square) ![](https://img.shields.io/badge/Curve-CatmullRom3D-2EA043?style=flat-square) ![](https://img.shields.io/badge/Physics-3D_Newtonian_Hover-FF6B35?style=flat-square) ![](https://img.shields.io/badge/Shader-PSX_Vertex_Jitter-1B1F23?style=flat-square) ![](https://img.shields.io/badge/Audio-Web_Audio_138BPM-FF6B35?style=flat-square) ![](https://img.shields.io/badge/PostFX-UnrealBloom_GSAP-9333EA?style=flat-square) ![](https://img.shields.io/badge/UI-SVG_HUD_Minimap-5865F2?style=flat-square) ![](https://img.shields.io/badge/Architecture-Modular_ES-2EA043?style=flat-square) |
| [fig-005-cyberpunk-synth-core](./prompts/prompt-fig-005-cyberpunk-synth-core.md) | Interactive 3D "Cyberpunk Procedural Synthesizer & Audio-Reactive Core" with Web Audio 16-step sequencer, custom GLSL noise shader, 64-bar FFT halo, and `GSAP` beat choreography (Three.js + Web Audio + GSAP) | ![](https://img.shields.io/badge/3D-Three.js-61DAFB?style=flat-square) ![](https://img.shields.io/badge/Audio-Web_Audio_API-FF6B35?style=flat-square) ![](https://img.shields.io/badge/Shader-Custom_GLSL-1B1F23?style=flat-square) ![](https://img.shields.io/badge/Motion-GSAP_Beats-9333EA?style=flat-square) ![](https://img.shields.io/badge/PostFX-UnrealBloom-9333EA?style=flat-square) ![](https://img.shields.io/badge/UI-HUD_lil--gui-5865F2?style=flat-square) ![](https://img.shields.io/badge/Architecture-Modular_ES-2EA043?style=flat-square) |

## Usage

Each prompt lives in [`prompts/`](./prompts/) as a standalone Markdown file, preserved verbatim as used in live model evaluations (including local directory targets, `AGENTS.md` constraints, and local vendor import-map paths).

To test a model, copy the prompt from any file in [`prompts/`](./prompts/) and run it against your model or coding agent.

## License

[MIT](./LICENSE)
