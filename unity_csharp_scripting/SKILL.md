# Unity C# Gameplay Scripting

Adapted for Muse on 2026-12-20 from unity-csharp-scripting in gamedev-skills/awesome-gamedev-agent-skills commit 4a1a306 (Apache-2.0); upstream scripts/assets were not installed.

Write correct Unity gameplay C# (C# 9 on .NET Standard 2.1), keep `.meta` files and GUIDs intact, and prove compilation and behaviour from a terminal or connected Editor. Baselines: Unity 6.7 LTS (6000.7) for new projects, 6.3 LTS (6000.3) supported for existing ones — but always read the project's pinned version first and keep it unless migration is requested.

## When to use

- Authoring or fixing a `MonoBehaviour`: lifecycle callbacks, component references, serialized fields, coroutines, `async` with `Awaitable`, per-frame allocations and GC spikes.
- Creating, moving, renaming or deleting scripts and assets from the file system; missing-script and GUID problems.
- Compiling or testing a Unity project from terminal or CI. Project evidence: `Assets/`, `ProjectSettings/`, `*.cs` files.
- Not for rigidbody/collision response, input actions, shared data assets, Animator parameters or player builds — those belong to neighbouring Unity skills (fetch on demand if not installed).

## Workflow

1. Read versions before choosing APIs: `ProjectSettings/ProjectVersion.txt` for the Editor, `Packages/manifest.json` for packages, `*.asmdef` files for which assembly a new script lands in. On any other Unity 6 version, verify uncertain APIs in that version's official docs; never guess an API, offset or layout from another build.
2. Pick the callback by purpose: `Awake` caches own components, `OnEnable`/`OnDisable` subscribe and unsubscribe, `Start` wires things depending on other objects' `Awake`, `FixedUpdate` is physics, `LateUpdate` follows movement such as cameras. Read input in `Update`, apply forces in `FixedUpdate`.
3. Expose tunables as `[SerializeField] private`, with `Range` where useful; a plain nested class needs `[System.Serializable]` to appear. When renaming a serialized field, add `[FormerlySerializedAs("old")]` or every scene and prefab loses its saved value.
4. Move every file together with its `.meta`: the GUID inside is the asset identity, and a regenerated `.meta` turns references into "Missing script". A brand-new file needs no `.meta`; Unity writes one on import. Keep each `MonoBehaviour` or `ScriptableObject` class in a file of the same name.
5. Cache stable component references in `Awake`; avoid repeated `GetComponent` and allocations in hot paths. Reuse wait objects in coroutines, keep a handle so a loop can be stopped exactly in `OnDisable`, and reuse lists with `Clear()` after checking nobody retains the old contents.
6. For `async`, pass `destroyCancellationToken` to `Awaitable` waits so work stops when the object is destroyed, and await each `Awaitable` instance only once because they are pooled.
7. Check the project statically before compiling: duplicate or malformed GUIDs, files moved without `.meta`, missing script references, class/file name mismatch. A clean file check never proves compilation.
8. Compile through a connected Editor console or batch-mode import and look for `error CS` diagnostics; then prove behaviour with EditMode tests for logic and PlayMode tests for anything needing frames. Keep Vietnamese UI strings fully visible in prefabs and scenes, never cut or covered, and surface caps/costs/actions the script enforces.

## Gotchas

- `?.`, `??` and `is null` on a destroyed Unity object skip Unity's overloaded equality and see a live reference. Use `if (target)` or `target == null` for `UnityEngine.Object` types.
- Renamed serialized field wipes saved values without `[FormerlySerializedAs]`.
- Physics in `Update` jitters and depends on frame rate; input polled in `FixedUpdate` misses or repeats presses.
- Order among `Awake` calls (and among `Start` calls) is undefined without Script Execution Order; do cross-object wiring in `Start`. The first `Update` can run in the same frame as `Start`.
- `SetActive(false)` kills coroutines; `enabled = false` on the component does not. Restart loops in `OnEnable`.
- Obsolete find APIs: use `FindAnyObjectByType` and `FindObjectsByType<T>()` on current versions, and cache results — all variants scan the scene.
- Static fields and events can carry values between Play runs when domain reload is off (default for new projects from 6.6); reset them at subsystem registration. Existing projects keep their old setting when upgraded.
- Regular hitches: profile a development player, compare a normal frame with a hitch frame, and inspect `GC.Alloc` stacks across preceding frames before blaming the collector.

## Verification

- Static check passes with no GUID, `.meta` or missing-script errors; batch compile or Editor console shows no `error CS` in touched files.
- EditMode/PlayMode tests for the changed behaviour pass, and the expected tests actually ran — a wrong filter runs nothing and still looks clean.
- Report exactly which checks ran in the real Editor/build and say plainly what was not run in-editor or on device; never present uncompiled code as working in-game.

## Related skills

- `platformer` for jump tuning on top of Unity physics, `input_systems` for action-based input design, `save_systems` for persisted data, `performance_optimization` for GC and frame hitches, `game_ui_ux` for HUD wiring.
