# Muse Custom Skills

Bộ sưu tập 40 custom skill đang dùng với Muse, tổng kết ngày 2026-12-23. Mỗi skill nằm trong một thư mục riêng gồm `SKILL.md` (quy trình) và `skill.yaml` (tên, tiêu đề, mô tả); một số skill có thêm tài liệu tham chiếu. Bạn có thể đọc từng skill theo bảng dưới đây.

Nguyên tắc chung: skill bên ngoài chỉ được thích ứng sau khi đọc kỹ tài liệu, kiểm tra nguồn, giấy phép, quyền truy cập và chi phí, rồi viết lại bằng lời riêng cho Muse. Script, CLI, asset và lịch chạy tự động của upstream không được cài kèm trừ khi ghi rõ trong từng skill.

## Skill tự xây dựng cho công việc hằng ngày (9)

Hình thành từ công việc thật: đóng gói và ký APK Android, việt hóa Ren'Py, công cụ Termux, giao file lớn một file, push GitHub dưới giới hạn GitHub App, kiểm chứng web app, dọn bộ nhớ và hiển thị giới hạn/chi phí.

| Skill | Mô tả |
|---|---|
| `android_apk_repack_verification` | Verify an Android localization or repack from launch contract through final-package QA, markup render path and added dialog control rendering checks, observable diagnostics and a staged device test before delivery. |
| `android_pkcs12_signing` | Diagnose a failed Android release signing run when the keystore is PKCS12, checking the decoded keystore and the store password before changing the workflow. |
| `github_push_limited_app` | Push local code to the user's GitHub repositories when the GitHub App blocks repo creation, workflow files, bulk pushes and large or binary files, using the snapshot push for text files and browser upload for the rest. |
| `large_single_file_delivery` | Deliver a large file as one unsplit file under its original name, choosing the host and its verification steps before a long upload starts. |
| `renpy_localization_qa` | Localize a RenPy game and verify every text surface, font, layout, runtime wrapper, mod menu value and best choice hint against the real game data, the exact engine version and an old save before delivery. |
| `surface_limits_costs_actions` | Show every cap, cost, prerequisite and working action for an interactive build or game feature before the user tries to use it. |
| `termux_shell_portability` | Build, install and update shell tools on Termux without stale copies, unsupported flags, symlinked storage, cached paths or Android scoped storage breaking the tool on the device. |
| `verify_web_artifact_builds` | Verify a built, updated or externally deployed web app in a live browser at phone and desktop widths, including dispatch of the newest unsaved form input, a sweep of every rendered image after an image or route change, the deployed cross service path exercised from the real origin after a domain or backend change, and reference fidelity when rebuilding an existing interface, before telling the user it is done. |
| `workspace_memory_cleanup` | Diagnose a memory full report by separating disk, RAM and quota, then clean up the workspace in exact user chosen tiers with honest reclaimable space estimates. |

## Skill bên ngoài thích ứng ngày 2026-12-19 (6)

Thích ứng an toàn, viết lại bằng lời riêng, từ vercel-labs/skills (MIT), shuo4476-ship-it/muse-active-learning và Chisiki1/muse-agent-operations-kit (MIT, chỉ Phase 0/1), Rick-newbit/memory-curator. Không cài CLI, script kiểm tra hay lịch chạy tự động của upstream.

| Skill | Mô tả |
|---|---|
| `find_skills` | Discover an installable agent skill for a capability, vet its source, license, permissions and cost, and adapt it into Muse custom skills when the user approves. |
| `muse_active_learning` | Recover when a task is blocked, results do not match, or the next step would lower the standard, cost money or need more user input, by checking confirmed methods before searching outside. |
| `memory_curator` | Organize, classify and retire long-term memory by the scene in which it will be needed again, with evidence-based expiry and user confirmation before any deletion. |
| `verify_before_reporting` | Check a finished result against the last confirmed scope with evidence linked to real files, live endpoints or measurements before claiming it is done. |
| `defect_discovery` | Find defects systematically by enumerating the population from the target structure and evidence, instead of sampling from the triggering incident. |
| `defect_fixing_verification_loop` | Prepare, fix and finally check defects in separated phases with a frozen population, material specification and pass definition fixed before any change. |

## Skill làm game thích ứng ngày 2026-12-20 (24)

Thích ứng chọn lọc từ gamedev-skills/awesome-gamedev-agent-skills commit 4a1a306 (Apache-2.0). Không cài Skills CLI, plugin, script, asset hay 58 skill upstream còn lại; gamedev_router ghi cách đọc các skill chưa cài theo nhu cầu.

| Skill | Mô tả |
|---|---|
| `gamedev_router` | Detect the engine and intent behind any game development request (make a game, fix a jump, HUD, save system, playtest) and route it to the right installed gamedev skill, reading uninstalled upstream skills on demand from the pinned commit. |
| `game_loop` | Turn a short game idea into a playable build, then replay, tune and polish it within an effort budget (Quick Play 3, Arcade 8 default, Overdrive 16, Insane 32, Ultra only with an explicit user limit) before handing over a tested game. |
| `prototype_fast` | Build a quick throwaway greybox prototype to answer whether one mechanic is fun, or scope a pitch vertical slice, then record a keep, kill or retune decision against written signals and a timebox. |
| `web_game_playtest` | Prove a browser game works by driving real keys, clicks, taps and drags in the running build, asserting before/after state, inspecting screenshots at phone and desktop widths, and reading console and network errors. |
| `phaser_core` | Build and debug Phaser 4.3 games (keeping pinned Phaser 3.90 projects on their version): game config, scene lifecycle, loader, scene transitions, registry data, HUD scenes and Phaser 3 to 4 migration traps. |
| `threejs_scene_setup` | Set up and debug a three.js r187 game scene (keeping pinned versions): import maps, scene, camera and renderer, animation loop with clamped delta, resize handling, OrbitControls, pixel-ratio budget and WebGPU choice. |
| `game_visuals` | Turn plain-language requests about a game's look — rainy, sparkly, cinematic, wet reflections, plastic-looking surfaces — into lighting, material, particle and rendering choices verified in the real build on the target device. |
| `create_game_assets` | Plan, generate or source, normalise and validate consistent game art — sprites, pixel art, tilesets, icons, textures — with style guides, technical QA and licence/provenance records for every shipped file. |
| `game_feel` | Add proportionate juice to working mechanics — trauma-based screen shake, hit-stop, eased tweens, squash and stretch, flash and knockback — when hits, jumps or pickups feel flat, weightless or not punchy. |
| `game_ui_ux` | Design a game's HUD and menu flow with anchors, one scaling policy, safe areas, gamepad focus, screen stacks and event-driven updates, fixing UI that clips, overlaps or strands players across resolutions and devices. |
| `input_systems` | Build engine-neutral input architecture with named actions, radial stick deadzones, buffered presses, device-aware prompts and rebinding with conflict checks, fixing drifting sticks, layout-wrong WASD and dropped presses. |
| `camera_systems` | Build game camera rigs — 2D follow with deadzone and look-ahead, third-person orbit with collision, first-person look, split-screen — fixing jitter, snapping, wall clipping and cameras showing outside the level. |
| `level_design` | Design and block out game levels from measured player metrics, with room-graph gating, soft-lock reachability checks and pacing beats. Use when laying out a level or metroidvania gates, or players get lost or a key sits behind its own door. |
| `procedural_gen` | Build seeded, deterministic procedural generators for dungeons, caves, noise terrain and loot tables, validated by connectivity checks and seed sweeps. Use for a dungeon generator, wave function collapse, Perlin terrain, or seeds that must reproduce the same map. |
| `dialogue_systems` | Implement branching dialogue with Ink, Yarn Spinner or a JSON graph, including choices, conditions, variables and localization line IDs. Use for conversation trees, .ink or .yarn files, bark triggers, or dialogue dead ends. |
| `save_systems` | Design crash-safe game save/load with plain-data snapshots, atomic writes, slots, autosave and versioned migration of old saves. Use for save/load or a continue button, or saves that corrupt after a crash or break after a patch. |
| `performance_optimization` | Find and fix game frame-rate problems by measurement, separating CPU-bound from GPU-bound frames before applying draw-call, pooling or allocation fixes. Use for low FPS, stutter, first-use hitches, or requests to optimize or profile a game. |
| `visual_novel` | Build visual novels and choice-driven stories in Ren'Py or any engine, covering routes, endings, save-anywhere, backlog, skip-read-only and typewriter text. Use for a VN or dating sim, loads at the wrong line, skip running through unread text, or an unreachable ending. |
| `platformer` | Design and tune 2D platformer jumping — coyote time, jump buffering, variable height, wall jumps, gap and checkpoint sizing — and verify jump feel with tick-level edge-case tests. |
| `rpg` | Design RPG stats with a modifier stack, XP curves from minutes-per-level targets, damage formulas, equipment rarity and affixes, and quests, verified by a per-level balance table. |
| `puzzle` | Design match-3, Sokoban, sliding, merge and unique-solution logic puzzles with a pure board model, exact undo including RNG state, and solver-checked solvable levels ordered by measured difficulty. |
| `card_game` | Design card games and deckbuilders — zones with a one-zone invariant, one effect interpreter, trigger stack or queue, seeded Fisher-Yates shuffles, power budgets and reward loops — verified by bot and shuffle tests. |
| `unity_csharp_scripting` | Write and fix Unity 6.7/6.3 LTS C# MonoBehaviour scripts — lifecycle, serialized fields, .meta/GUID discipline, coroutines and Awaitable, GC spikes — and prove them with batch compile and EditMode/PlayMode tests. |
| `unreal_cpp_gameplay` | Write Unreal Engine 5.9 C++ gameplay code — UCLASS/UPROPERTY reflection, Gameplay Framework placement, GC-safe TObjectPtr members, Build.cs dependencies — and verify with command-line builds and headless automation tests. |

## Skill nhân vật pixel thích ứng ngày 2026-12-23 (1)

Thích ứng từ cayden970207/nb3-pixel-character-craft commit 519beae (V3; giấy phép kép CC0-1.0 cho asset/mannequin và MIT cho code/tài liệu, phần starter chưa xác nhận giấy phép). Không cài script Python, ảnh starter/mannequin/sample hay viewer của upstream.

| Skill | Mô tả |
|---|---|
| `nb3_pixel_character_craft` | Create true-pixel 2D character and quadruped-pet sprite sheets (iso8, topdown4, side2, quad_iso8) with pilot gate, generation budget, auto-mirroring, native-pitch extraction, gait QC and engine import settings. |

## Ghi chú

- Mô tả trong bảng lấy nguyên từ `skill.yaml` của từng skill để tránh lệch với nội dung thật.
- Các con số chất lượng do upstream công bố được ghi là tuyên bố của tác giả khi chưa kiểm chứng độc lập.
- File khóa ghi tạm của hệ thống (`.write-lock`) không thuộc bộ skill và không được đưa lên kho lưu trữ.
