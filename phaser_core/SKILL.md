# Set Up and Debug a Phaser Game Core

Adapted for Muse on 2026-12-20 from phaser-core in gamedev-skills/awesome-gamedev-agent-skills commit 4a1a306 (Apache-2.0); upstream scripts/assets were not installed.

## When to use

- Starting a Phaser game, structuring scenes, loading assets, wiring cameras, passing data between scenes, or porting Phaser 3 code to Phaser 4.
- Signals: `phaser` in `package.json`, an import of Phaser, classes extending `Phaser.Scene`, a black screen, assets undefined in `create`, or a HUD scene drawn behind the game.
- Not for: bodies, colliders and movement physics, Matter.js, or engine-neutral menu and HUD design (`game_ui_ux`; load it alongside for UI work). For 3D use `threejs_scene_setup`.

## Workflow

1. Read the installed major from `package.json` and the lockfile first. New projects target **Phaser 4.3**; an existing project keeps its pinned version, including 3.90, unless the user asks for a migration. Phaser 3 and 4 share the scene model but not the renderer, so a v3 snippet can run and still look wrong in v4.
2. Keep rules out of scenes: state such as score, turns, inventory and AI lives in plain modules with no Phaser import. A scene reads that state, draws it and sends input actions back, so rules run under plain Node tests and a restart is just new state.
3. Create one game from a config: renderer type `Phaser.AUTO`, a parent element, width and height, a scale mode such as FIT with auto-centering, and a scene array. The first scene, and any marked active, starts on boot; later scenes draw on top.
4. Give each screen its own scene subclass with a unique key: reset run state in `init()`, queue assets in `preload()`, build objects in `create()`, step in `update(time, delta)` with delta in milliseconds.
5. Move between screens with the right verb: `start` replaces, `launch` runs in parallel (HUD), `run` wakes or resumes, `switch` sleeps one and starts another, `pause` keeps drawing, `sleep` stops both. Share data through the registry or scene events, seed registry keys before subscribers read them, and remove registry listeners on shutdown so they do not stack across restarts.
6. Choose where UI lives: a parallel HUD scene for score and health, HTML over the canvas for text-heavy menus and settings (needs a DOM container in the config). Keep Vietnamese text fully visible and controls clear of the play area; surface caps, costs and actions before use.

## Patterns worth keeping

- Boot scene loads shared assets and shows progress; menu, play and game-over scenes stay separate, each resetting its own run state in `init()`.
- Camera follow uses bounds plus a lerped follow; when migrating versions, recheck follow smoothing at different refresh rates instead of adding custom compensation.
- Set the loader base URL before queueing files, because it is snapshotted when each file is queued; wait for scene readiness rather than sleeping through preload.
- Establish a registry key's first value before any HUD subscribes, and render the current value when the HUD opens, even if the game loaded a nonzero score.

## Gotchas

- Assets are undefined in `create`: they were not queued in `preload`, the key is wrong, or the file 404s and Phaser draws its missing-texture placeholder. Check the console network errors first.
- State leaks across a restart because fields were set in the constructor; scene instances are reused, so reset in `init()` and clear collections on shutdown.
- The HUD is hidden or underneath: `start` stopped the gameplay scene, or a second `launch` restarted the HUD. Guard with an active check and bring the HUD to top if it was listed first.
- Scene state read right after `start` or `launch` is stale; scene operations queue and run at the next game step.
- Phaser 3 renderer code breaks in 4: old pre/post FX, bitmap masks, custom pipelines and `Mesh` are gone or became filters and lighting calls; port against the v4 migration guide instead of copying renderer internals. Pixel art needs `pixelArt: true`, and a black screen with no error usually means no scene started or the canvas has no size.
- Two canvases after hot reload mean a second game instance ran while the first was alive; keep one instance and destroy it on unmount.

## Verification

- Build or type-check passes, rule modules pass their Node tests, and the actual build runs in a browser with no page errors or failed requests.
- Wait for gameplay readiness, then prove input changes play with `web_game_playtest`: move the player, earn a point from a nonzero starting score, restart twice, and confirm the HUD resets and updates once per change. Inspect a screenshot at phone and desktop widths; keep test globals out of the public build.

## Related skills

- `game_ui_ux` for HUD and menu layout, `input_systems` for rebindable multi-device input, `platformer`, `puzzle` and `card_game` for genre structure on Phaser, `web_game_playtest` for repeatable browser runs.
