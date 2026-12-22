# Set Up and Debug a three.js Scene

Adapted for Muse on 2026-12-20 from threejs-scene-setup in gamedev-skills/awesome-gamedev-agent-skills commit 4a1a306 (Apache-2.0); upstream scripts/assets were not installed.

## When to use

- Bootstrapping a three.js game or 3D scene, fixing a black or blank canvas, making the canvas responsive, setting up the render loop, adding OrbitControls, or choosing between WebGL and WebGPU renderers.
- Signals: `three` in `package.json`, an import of `three`, a module-specifier resolution error, or nothing animating.
- Not for: GLB model loading and animation, materials/lighting/shadows depth, or React Three Fiber, whose canvas component owns the renderer and loop. For 2D games use `phaser_core`.

## Workflow

1. Read the installed `three` version from `package.json`, the lockfile or the import map first. New projects target **three.js r187**; an existing project keeps its pinned release unless the user asks to upgrade, because addons, defaults and deprecations move every release.
2. Resolve `three` and `three/addons/` through a bundler or an import map; addons live under `three/addons/...` and that map entry must end with a slash.
3. Create the scene, a perspective camera moved back from the origin, and the renderer with antialiasing and a capped pixel ratio (start around 1.25-1.5 and profile on target hardware; a cap of 2 does nothing on a 2x phone screen).
4. Prove the pipeline with an unlit mesh such as `MeshNormalMaterial` before switching to lit materials and lights, so camera and framing problems are not confused with lighting problems.
5. Drive everything from `renderer.setAnimationLoop` with a timer and a clamped delta in seconds, so motion is frame-rate independent and a hidden tab cannot produce a huge or negative step. Keep game state in plain objects and copy it onto meshes each frame; meshes stay a view, and state can be saved and tested without a GPU.
6. Handle resize by updating camera aspect, refreshing the projection matrix and resizing the renderer. Add OrbitControls during development, updating it every frame when damping is on.
7. Stay on the WebGL renderer by default. Choose the WebGPU renderer only for node materials or compute shaders, initialise it before direct rendering, and expect custom GLSL shader materials and effect-composer passes to need porting.

## Patterns worth keeping

- Group related meshes under a parent object for shared transforms, and dispose geometries, materials and textures when a level unloads so GPU memory does not grow across restarts.
- For a mostly static scene, render on demand after state changes instead of looping continuously, and request an explicit frame after a context restore.
- Keep an orthographic camera option in mind for 2.5D presentation; the same scene, loop and resize discipline applies.

## Gotchas

- Module specifier `three` cannot resolve: there is no import map or bundler, or the addons entry is missing its trailing slash.
- Black canvas with no errors: the camera sits inside or behind the object, or a lit material has no light. Move the camera back and retest with an unlit material.
- Stretched view after resize: the renderer resized but camera aspect and projection matrix did not.
- Slow or hot on phones: full device pixel ratio draws up to four times the pixels; cap it and offer a resolution setting, surfacing the cost before the user enables high settings.
- Simulation freezes or jumps after the tab returns: clamp the delta and sample the timer consistently; older clock APIs are deprecated in recent releases.
- Old tutorials use a global script build or the removed examples/js path; use ES modules with an import map or bundler.
- Canvas goes black after a GPU reset or many tabs: the WebGL context was lost. The renderer rebuilds its own state on restore, but code holding raw GL objects may not recover; test context loss and restore explicitly.

## Verification

- Build or type-check passes with type definitions matching the installed three version.
- In a real browser, confirm the frame counter advances with nonzero draw calls, inspect screenshots at phone and desktop widths, and check console and page errors with `web_game_playtest`. An advancing frame counter alone does not prove textures and effects survived; look at the pixels.
- After a context-loss/restore cycle, confirm the scene still shows. Keep Vietnamese overlay text readable and controls from covering the scene; a harness pass is not a phone or live pass.

## Related skills

- `camera_systems` for follow, orbit and first-person design, `performance_optimization` when profiling shows GPU or CPU bounds, `game_visuals` for look direction, `web_game_playtest` for exercising the running build.
