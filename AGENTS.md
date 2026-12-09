# Project Instructions

## Delivery and verification
- Keep each generated project in its own clearly named subfolder.
- Include a concise README with setup, controls, dependencies, and known limitations.
- Verify projects by inspecting the complete source and running available checks. If browser automation or a runtime is unavailable, state that limitation rather than assuming the project works.
- Do not invent deployment URLs or claim that a project is live unless that has been independently verified.
- If a local preview or deployment environment is documented for a task, follow its instructions without copying private machine details into repository files.

## Dependencies and Three.js
- Prefer the dependency versions and local vendor assets explicitly provided by the task environment.
- Do not download or duplicate vendor libraries when the environment already provides them.
- Do not use external CDNs when a task requires local dependencies.
- Use current APIs for the dependency version actually provided; do not assume an API version without checking.
- For Three.js projects, keep imports consistent with the supplied runtime and include the appropriate output/tone-mapping pass when using post-processing.

## Project structure and maintainability
- Keep source files focused and reasonably sized. Split complex scenes, physics, shaders, and application logic into modules.
- Write complete files; do not leave placeholder implementations or truncated source.
- Avoid unbounded retry loops. After repeated failures, stop and report the exact blocker.
- Include measurable acceptance criteria for visual, interaction, and performance requirements where practical.

## Lessons learned
- Match physics impulses and constraints to the actual geometry and axis orientation. Verify the direction of motion in the running scene rather than relying on assumptions.
