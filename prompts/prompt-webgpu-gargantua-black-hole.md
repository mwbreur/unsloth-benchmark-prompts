Relativistic Black Hole Simulation — Gargantua (WebGPU & WGSL)
--------------------------------------------------------------

Build a real-time, interactive, movie-grade relativistic black hole simulation (inspired by Kip Thorne's Interstellar Gargantua render) using WebGPU and WGSL, complete with interactive camera controls and a multi-pass HDR bloom pipeline.

1. Architecture & WebGPU Pipeline (bh_webgpu.js)

• Full-Screen Triangle Rendering: Render a single full-screen triangle via @vertex fn vs_full(@builtin(vertex_index) vi: u32) -> @builtin(position) vec4<f32>. Never declare vs_full twice in the same shader module.
• Strict WGSL Uniform Alignment: Pack the Params uniform buffer (@group(0) @binding(0)) using 16-byte aligned vec4<f32> blocks matching a JS Float32Array byte-for-byte (resolution.xy, time, mass, spin, camera_yaw, camera_pitch, camera_dist, exposure).
• WebGPU Validation & Safe Fallback: Wrap adapter/device/shader creation in try/catch and device.pushErrorScope('validation'), check shaderModule.getCompilationInfo(), and log any error clearly to the console. Do not include startup copyTextureToBuffer readback probes.
• Multi-Pass HDR & Bloom Chain:
	1. Render the raymarcher into an rgba16float HDR offscreen texture (devicePixelRatio capped at 1.5x–2.0x).
	2. Run a 5-mip progressive downsample/upsample Kawase bloom pyramid.
	3. Run a final composite + ACES filmic tone mapping pass that combines HDR scene + bloom + a subtle horizontal anamorphic lens streak for pixels above 3.5 luminance.
	4. WGSL Control-Flow Rule: Inside any conditional branch (such as the anamorphic luminance threshold if), always use textureSampleLevel(tex, samp, uv, 0.0) instead of textureSample() so WGSL uniform control-flow validation never fails.
• Interactive Controls:
	• Mouse / Touch Drag: Smoothly orbit camera yaw and pitch with damping (flip vertical uv.y = -uv.y so WebGPU top-left fragCoord renders right-side up, with default grazing pitch ~5° above the equatorial plane and default camera distance ~15.5 * R_s so the full top and bottom lensed arches frame cleanly on load).
	• Scroll Wheel: Zoom camera distance smoothly.
	• Hotkeys & HUD: +/- for Black Hole Mass, Space to pause/resume, R to reset camera, plus on-canvas controls for Mass, Spin (0.0–0.99), and Exposure.

2. Relativistic Physics & Shader (bh_blackhole.wgsl)

• 2x2 Sub-Pixel Supersampling (RGSS) + IGN Ray-Start Jitter:
	• Trace 4 rotated-grid sub-pixel rays per pixel AND apply Interleaved Gradient Noise (IGN) ray-start jitter (let jitter = fract(52.9829189 * fract(dot(fragCoord.xy, vec2<f32>(0.06711056, 0.00583715)))); pos += dir * dt * jitter;) before the raymarching loop so grazing volumetric slab boundaries dissolve into smooth volumetric gas without dotted stair-stepping.
• Kerr Geodesic Raymarching & Frame-Dragging:
	• Step rays adaptively (dt_min = 0.012 near r < 2.5 R_s, dt_max = 0.045 in the far field, ~260–320 max steps) with gravitational bending acc = -1.5 * h2 * pos / pow(r2, 2.5).
	• Add Lense-Thirring frame-dragging driven by spin (a): apply azimuthal drag omega_drag = 2.0 * a / (r * r * r + a * a * r + 2.0 * a * a) so high spin asymmetrically flattens the left side of the black hole shadow into the iconic D-shaped Gargantua silhouette and pulls the ISCO (r_isco) inward.
	• Terminate rays crossing r < R_horizon as pure black (vec3(0.0)).
• True 3D Volumetric Accretion Slab (Beer-Lambert Radiative Transfer):
	• Model a flared 3D volumetric disk from r_isco out to 12.0 * R_s with height disk_height(r) = 0.03 + 0.055 * pow(max(r - r_isco, 0.0), 0.75) and smooth vertical feathering smoothstep(disk_height, disk_height * 0.35, abs(pos.y)) so there are zero hard geometric boundary creases.
	• Sample 3D Keplerian spiral-sheared FBM turbulence (theta_sheared = atan2(z, x) + 5.5 / sqrt(r) - time * spin * pow(r, -1.5)) with 5–6 octaves and dark concentric dust absorption lanes.
	• Integrate volumetric emission + Beer-Lambert self-absorption (transmittance *= exp(-sigma_a * density * step_len)) across every disk pass without stopping on the first hit. Boost emission (~1.5x) for secondary/tertiary lensed crossings (winding_angle > PI * 0.8) so the lower lensed arch glows vibrantly beneath the shadow.
• Relativistic Doppler Beaming, Gravitational Redshift & Blackbody Palette:
	• Compute local orbital velocity tangent v_orb and shift intensity + temperature via g = sqrt(max(0.05, 1.0 - 1.0 / r)) / (gamma * (1.0 - beta * cos_theta)).
	• Map temperature to a high-dynamic-range blackbody ramp: blinding blue-white/white-gold (vec3(1.0, 0.97, 0.90), HDR luminance 3.0–6.0) on the Doppler-boosted approaching left side, transitioning through luminous golden-amber (vec3(1.0, 0.72, 0.34)) to deep burnt orange-crimson (vec3(0.75, 0.25, 0.08)) at the outer wings.
• Higher-Order Photon Sub-Rings & Anti-Aliased Starfield:
	• Allow rays to wind up to 2.5 revolutions around the photon sphere (r ≈ 1.5 R_s) to resolve nested secondary/tertiary photon sub-rings, attenuating high-frequency FBM octaves at grazing radii (smoothstep(1.6, 3.0, r)) so the inner ring is silky-smooth with zero pixel speckle.
	• For escaped rays, render a procedural multi-layered starfield using circular Gaussian/Airy-disk angular distance falloff (exp(-d * d * 180.0)) and blackbody star colors (never square grid cells), naturally stretched into Einstein rings near the photon sphere.
