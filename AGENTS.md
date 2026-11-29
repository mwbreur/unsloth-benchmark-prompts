# Deployment & Architecture Facts (Do Not Re-Diagnose)
- `/home/michiel/web-projects` on the host (`192.168.1.8`) is an active SSHFS mount pointing directly to `/home/user/homelab-portal/unsloth/` on the web server (`192.168.1.2`), served live at `https://portal.mwbreur.eu/unsloth/`.
- You cannot see `/home/michiel/web-projects` from inside your sandbox jail, and your headless browser may be blocked by Cloudflare bot protection—do NOT assume the web server is broken or 404ing.
- No headless browser or Node.js exists in the sandbox, and `browser_snapshot` does not execute JS; verify projects statically by reviewing your files.
- Always save projects inside a named subfolder in your current working directory (e.g., `./fig-004/`). `unsloth-websync.service` automatically syncs that exact subfolder to `/home/michiel/web-projects/` with `755`/`644` permissions within 1 second, and is live at `https://portal.mwbreur.eu/unsloth/<subfolder>/`. Always include the direct clickable live URL (e.g., `https://portal.mwbreur.eu/unsloth/fig-004/`) in your final response.

# Three.js r187 & Local Vendor Rules
- **DO NOT download or create a `vendor/` folder:** `/unsloth/vendor/` is already pre-installed on the live webserver (`192.168.1.2`) with the full Three.js `r187` build and complete `examples/jsm/` (`addons/`) tree. Never run `curl`, `wget`, or `npm install` to fetch Three.js, `cannon-es`, `lil-gui`, or `gsap`.
- Always include an inline SVG `<link rel="icon">` in `index.html`.
- Never use external CDNs (`jsdelivr`, `unpkg`, etc.). Always include this exact `<script type="importmap">` in `index.html`:
```html
<script type="importmap">
{
  "imports": {
    "three": "/unsloth/vendor/three.module.js",
    "three/addons/": "/unsloth/vendor/addons/",
    "cannon-es": "/unsloth/vendor/cannon-es.module.js",
    "lil-gui": "/unsloth/vendor/lil-gui.module.js",
    "gsap": "/unsloth/vendor/gsap.module.js"
  }
}
</script>
```
- **Current Three.js r187 APIs:**
  - **Timing (`THREE.Timer`):** `THREE.Clock` is deprecated in r183+. Always use `const timer = new THREE.Timer();`, call `timer.update(timestamp)` once per frame (`rAF` timestamp; falls back to `performance.now()`), and query `timer.getDelta()` / `timer.getElapsed()`.
  - **Color Management:** Use `renderer.outputColorSpace = THREE.SRGBColorSpace;` and `texture.colorSpace = THREE.SRGBColorSpace;` (never `outputEncoding` or `sRGBEncoding`).
  - **Post-Processing:** Always end `EffectComposer` chains with `import { OutputPass } from 'three/addons/postprocessing/OutputPass.js';` (`composer.addPass(new OutputPass())`) for proper tone mapping and sRGB output.
- **Modular Files (< 350 lines per file):** Never put more than 350 lines of code in a single file. For complex 3D, physics, or shader projects, always split into small focused ES modules (e.g., `index.html`, `config.js`, `physics.js`, `scene.js`, `main.js`).
- **Complete Files Only:** Always write the complete file from top to bottom—never truncate or leave placeholder comments.
- **No Infinite Retry Loops:** If a file or verification step fails twice in a row, stop immediately and summarize the exact issue instead of rewriting files repeatedly.

# Lessons Learned
- **Impulse axis must match the geometry:** When spheres or objects are arranged along the X-axis, launching with a Z impulse makes them swing front-to-back instead of sideways into neighbors. Always verify which axis objects are arranged along before picking an impulse or constraint axis.
