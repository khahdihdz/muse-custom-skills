# NB3 Pixel Character Craft: True-Pixel Character Sprite Sheets

Adapted for Muse on 2026-12-23, in Muse's own wording, from
`cayden970207/nb3-pixel-character-craft` commit
`519beae0b306bdc26e19b371b8ad16fd8456d641` (V3, v3.0.0), after Blake
approved the adapted safe installation. Dual licence upstream: art assets
and mannequins CC0-1.0, code and documentation MIT. Note the upstream
`LICENSE` file names `mannequins/` and `samples/` under CC0 while its
README also claims `starters/`; treat starter licensing as unconfirmed.

Deliberately NOT installed: upstream Python tools, starter/mannequin/sample
images, and the HTML viewer. Nothing was cloned, copied or run from the
repository; only its documentation was read as text. Upstream quality
figures (chroma leak, clipping, head stability) are the author's claims,
unverified here.

## Muse limits — state these before generating

- Muse has no Nano Banana 3. Generation runs through Muse's own image
  tool (Mode A) or a web relay where Blake generates in Gemini/Flow/AI
  Studio from prepared references and prompts and drops results into
  `raw/` (Mode B). Exact card aspect/size control differs from NB3, so
  every sheet needs the extraction and QC pass below; never promise the
  upstream leak/clip numbers.
- No bundled starters or mannequins exist locally. Build the pose/style
  reference for the job (procedural silhouette rig drawn with ordinary
  image tools, a verified earlier sprite as style master, or Blake's own
  character image), or ask Blake to supply one. Record provenance and
  licence of every reference actually used.
- Surface the generation budget before spending: pilot 2 calls, full
  cycles below. Confirm scope when the request is broad instead of
  guessing perspective, archetype, starting point and animation scope.

## Modes and archetypes

| Mode | Use | Canonical dirs generated | Mirrored |
|---|---|---|---|
| `iso8` | humanoid isometric 8-dir | S, SE, E, NE, N (5) | NW, W, SW |
| `topdown4` | humanoid top-down 4-dir | S, E, N (3) | W from E |
| `side2` | side-scroller chibi, L/R | R (1) | L from R |
| `quad_iso8` | 4-legged pet/creature 8-dir | S, SE, E, NE, N (5) | NW, W, SW |

| Archetype | Modes | Cell | Character height | Proportions |
|---|---|---|---|---|
| `chibi_32` | iso8, topdown4 | 32×32 | 22–28px | ~1.8 heads |
| `cozy_48` | iso8, topdown4 | 48×48 | 33–39px | ~2.2 heads |
| `studio_64` | iso8, topdown4 | 64×64 | 54–59px | ~2.7 heads |
| `heroic_128` | iso8, topdown4 | 128×128 | 85–91px | ~3.7 heads |
| `side_chibi_64` | side2 | 64×64 | 54–58px | ~1.8 heads |
| `quad_pet_64` | quad_iso8 | 64×64 | 31–44px | parametric morph |

Generation budget (image calls, design reference `ref1` included where
noted): pilot = 2 (ref1 + 1 direction); side2 full cycle = 1 + ref1;
topdown4 walk/run/idle = 3; iso8 or quad_iso8 walk/run/idle = 5; one
everyday NPC action = 1–2. Mirroring the remaining directions is what
saves roughly a third of the calls — only mirror when the design is
symmetric enough (no one-sided props, text or asymmetric markings that
must stay put; flag those before generating).

## Workflow

1. Confirm the four choices when unspecified: mode, archetype/species,
   starting point (style reference vs Blake's own image), animation scope
   (pilot, walk, walk+run+idle, side2 jump, NPC actions).
2. Work in the project workspace, never inside the skill folder:
   `pixel_chars/<char_id>/{raw,strips,out}`. References are read-only
   inputs; outputs and metadata land in `out/`.
3. Lock `ref1`, the single character design image, and get Blake's OK on
   it before any direction batch. For a roster, reuse one verified sprite
   as the style master for every later character to stop style drift.
4. Pilot gate: generate one canonical direction (SE for iso8/quad_iso8,
   S for topdown4, R for side2) as an 8-frame (4-frame for side2/actions)
   strip on a flat chroma background, extract it, and show the animated
   result before generating the rest. A failed pilot costs 2 calls, not
   the whole set.
5. Batch the remaining canonical directions with identical locks: same
   palette, proportions, outline weight, light direction and cell pitch.
   Back directions (N, NE, NW) must show the back of hair/clothing with
   zero eyes or face — say so explicitly in every back-view prompt.
6. Extract deterministically with ordinary image tools (Pillow/NumPy
   written for the job): detect the strip layout, slice on the fixed
   native slot pitch rather than per-frame bounding boxes (bounding-box
   recentring invents wobble), key out the chroma colour including
   enclosed gaps between limbs, despill edge fringes, and quantise to
   the true pixel grid with nearest-neighbour. Pink/magenta chroma needs
   care around pink subjects — pick a key colour absent from the design.
7. Assemble uniform square cells, auto-mirror the missing directions,
   and emit metadata: cell size, row order, frame count, foot baseline,
   recommended FPS, source calls and provenance.
8. QC before delivery (next section), then import-check in the target
   engine or a local preview at native scale and integer zoom.

## Craft rules

- Virtual-pixel blocks: generate large (each final pixel backed by many
  source pixels, roughly 10× or more) and downscale to the grid; never
  generate at final sprite size and call it pixel art. Blended colours
  and off-grid pixels mean pseudo pixel art — quantise and re-check.
- Face budget by archetype: `chibi_32`/`cozy_48` get simple dark vertical
  eyes, optional blush, no sclera/brows/mouth. `studio_64` gets jewel
  2×3 coloured eyes with a 1px catchlight, soft coloured outlines, no
  mouth line or heavy brows. `heroic_128` can carry full anime eyes,
  brows and subtle expression. `side_chibi_64` gets porcelain skin, rosy
  blush, glossy hair highlight band, tiny 1–2px closed dot mouth and a
  crisp 1px pure-black outer outline.
- side2 gait: passing frames sit 1px higher, stride frames 1px lower —
  never frozen flat, never a 3px limp. Both hands must protrude visibly
  outside hair/clothing on stride frames so long hair or hoodies cannot
  swallow a hand for one frame.
- iso8/topdown4 gait: keep the spine alive (no rigid head freeze on
  `studio_64`/`heroic_128`; reserve head locking for oversized hats on
  small archetypes or side2 hair shimmer), feet plant on heel strike
  without floating, horizontal head position stays stable with only a
  gentle 1–2px vertical bob, and long robes must stay readable.
- Quadrupeds: fit the rig to the species before generating — head/body
  ratio, body length and chubbiness, leg length, muzzle, ears and tail
  differ between cat, dog, pig and fox, and a pet variant differs from
  the farm animal. Walk is a 4-beat lateral gait; front legs bear weight
  straight with a forward-bent lifting wrist, hind legs extend
  digitigrade. Grey pose-coding in a reference is pose information only,
  never fur colour.
- Everyday NPC actions (`studio_64`, 4-frame loops: sleep, nap, chat,
  argue, cheer, tea toast, eating, snack, surprised, sigh, bow, wave,
  stretch, clap): keep furniture and scene props out of the sprite so it
  Y-sorts behind tables and chairs; handheld items only where the action
  needs one (cup, bowl, skewer).

## QC checklist

- Exact cell size, frame count and row order; usable alpha with no
  chroma fringe over light and dark backgrounds; no clipped hair, tails
  or props at cell edges.
- Head/eye horizontal stability across frames, foot planting on heel
  strikes, symmetric 1px bounce on side2, no single-frame hand or
  accessory flashes, back views truly faceless.
- Palette held across directions and roster; outline weight consistent;
  silhouette readable at native size in motion over a real background.
- Animated preview shown to Blake (GIF or in-engine) before calling a
  sheet done; state which checks were visual vs measured.

## Engine import

Uniform square cells, nearest-neighbour filtering, shared foot baseline
`foot_y` (px from cell top): `chibi_32` 27, `cozy_48` 40, `studio_64`
58, `heroic_128` 110, `side_chibi_64` 59. Row order: topdown4
S/E/N/W; iso8 S/SE/E/NE/N/NW/W/SW; side2 R/L; actions SE/SW (2-dir) or
SE/SW/NE/NW (4-dir). Playback: walk 8–10 FPS, run 11–13, idle 5–7,
actions 4–6, side2 walk ~5.55 FPS (180ms/frame), side2 run 8–9, side2
idle/jump 4–6 (jump not looped), quad walk ~8.7 FPS (115ms/frame).

- Godot 4: default texture filter Nearest, Y-sort on the parent,
  Hframes/Vframes per sheet, centre offset shifted so the node origin
  sits between the feet (`-(foot_y - cell/2)`).
- Unity: Sprite (2D and UI), Multiple mode, point filtering, no
  compression, slice by cell size, custom pivot Y = `(cell - foot_y) /
  cell`.
- Phaser 3 / Canvas: pixel-art rendering on, spritesheet frame size =
  cell, origin `(0.5, foot_y / cell)`, animations per row order above.
- RPG Maker MZ/MV: native format is 3×4, so use an 8-frame movement
  plugin or pick frames F1/F3/F5 with rows reordered to
  Down/Left/Right/Up.

## Related skills

- `create_game_assets` for general asset pipelines, manifests and
  licensing records; `game_visuals` for scene matching; `phaser_core`
  and engine skills for import in a specific project.
