# Create Game Assets: Consistent, Licensed, Engine-Ready Art

Adapted for Muse on 2026-12-20 from create-game-assets in gamedev-skills/awesome-gamedev-agent-skills commit 4a1a306 (Apache-2.0); upstream scripts/assets were not installed.

Plan, generate or source, normalise and validate a coherent set of sprites, tiles, icons, textures or models. A generated image is a draft inside a pipeline, never proof that an asset is ready to ship.

## When to use

- Defining or refreshing art direction, or producing a family of assets that must match.
- AI-generating game art, fixing fake transparency, or auditing generated/licensed
  content before release (including store AI-content disclosure).
- Not for engine import settings, animating sprites, UI layout (game_ui_ux), sound,
  or runtime texture-memory budgets (performance_optimization).

## Workflow

1. Inspect before inventing: existing screenshots, sprites, fonts, import settings,
   camera framing, target resolution and naming. Preserve a coherent existing style
   and project version unless a redesign is requested.
2. Lock the technical frame in writing: engine, 2D/3D, view, native display size,
   asset dimensions, world scale, transparency, palette, filtering, frame counts,
   texture budget and platforms. For vector/Canvas/procedural art keep palette, shape
   rules and provenance in source, and keep hit areas stable while elements animate.
3. Define the visual system with concrete properties — shape language, silhouette
   priority, value structure, palette roles, materials, light direction, detail
   density, edge treatment, motion character — not a living artist's name.
4. Keep an asset manifest listing every asset, state, variant, size, pivot, collision
   role, source, licence and approval status; separate production art from greybox.
   Surface any cost (paid generation, asset packs) and limits before spending.
5. Approve one representative hero asset or style board at actual game scale against
   a gameplay background before producing the full set.
6. Produce families from the approved reference, holding palette, view, proportions,
   lighting, outline and texture density invariant; small coherent batches beat
   unrelated one-off prompts. For edits, state what changes and what stays fixed.
   Prompt blocks: role/purpose, subject, view, art direction, game-scale read,
   technical output, locks, exclusions (text, labels, mockup frames, signatures).
7. Normalise deterministically with ordinary image tools: crop, size, anchor, slice,
   name, compress, verify alpha. Never trust generated grids, transparency, seams,
   pivots, topology or dimensions without inspection.
8. Import with deliberate engine settings (filtering, mipmaps, pixels-per-unit,
   colour space, compression, slicing, collision), then validate in context.
9. Record provenance per shipped file: source URL/tool, licence or generation note,
   edit history and restrictions, kept with the manifest through atlases and renames.

## Gotchas

- Fake transparency: a painted checkerboard or flat backdrop instead of alpha; check
  the alpha channel itself, and cut out with a real matte. Edge halos need colour
  bleed into transparent pixels, checked over a contrasting background.
- Pseudo pixel art has blended colours and off-grid pixels: downscale to the true
  grid with nearest-neighbour, quantise to the palette, use nearest filtering, no
  mipmaps, integer camera scale.
- Generated sprite sheets drift per cell; re-slice onto a fixed canvas with one
  shared anchor. Edit each batch from the approved seed, not the last output, to
  stop character drift. Pad/extrude tiles 1–2 px against atlas bleeding and test a
  3×3 repeat. Keep block-compressed textures at multiples of 4 (powers of two where
  mipmaps are needed); only colour textures are sRGB, never normal/data maps.
- Generated text and logos come out as near-letters: keep text code-native, which
  also keeps Vietnamese UI text exact, uncut and non-overlapping.

## Verification

- Check exact size/frame count, usable alpha, stable pivots, colour space, seams,
  silhouette and state changes at native resolution, in motion, over real
  backgrounds, in the real build at phone and desktop widths.
- Approval needs technical checks plus in-engine or native-scale inspection; state
  which device checks remain if hardware was unavailable, and confirm every shipped
  file has recorded provenance compatible with the project.

## Related skills

- game_visuals for matching scene lighting; game_ui_ux for layout and readability;
  game_feel for presentation once source art fits; engine import skills for the
  target engine.
