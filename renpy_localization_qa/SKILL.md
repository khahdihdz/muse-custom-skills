# Localize and QA RenPy Games

## Inventory every text surface before you translate

- Extract every translatable string before you translate, keeping dialogue, menu choices and interface strings as separate counts.

- Record the exact engine version, game version and source files each string came from and keep speaker and line context with every string.

- Check whether the game already ships a partial or official translation for the target language and reuse or reconcile it instead of silently mixing two inconsistent translations.

- Build a pronoun and glossary table before translating at scale and apply it consistently across dialogue, menus and interface text.

- Treat the translation folder as only one surface. Also inventory Say blocks by their real identifier, menu choice captions, screen literals, interface strings whose old and new text match, and exact hardcoded strings in screens and labels.

- Inventory display text held in Python data and runtime code, including skills, perks, items, enemy and companion descriptions, shop and battle log templates, notifications and values assigned directly in labels.

- Trace values that are initialized once or reassigned outside the translation system, such as weekday, week and time of day variables. A translated assignment does not fix a base language value already stored in an old save, so map or migrate the stored value on load or at display time.

- Inventory text baked into images before the first delivery, including help pages, maps, location icons, signs and banners. Localize it through the language-specific image mechanism where the game supports one so other languages stay unchanged.

- Classify every inventoried string as translated or kept with a reason such as a proper name, a number, a format string, a comparison key the logic depends on or an internal key that never displays. Never change a string the code compares against without changing every comparison with it.

## Run string QA before you claim coverage

- Compare source and translation string by string for text tags in braces, variables in brackets, formatting codes and placeholders and fix every mismatch before delivery.

- Scan the translated corpus for literal backslash escape text and slash n text that should render as a line break because a string can pass tag checks and still show escape text on screen.

- Check newline count parity between each source string and its translation and investigate every string where the counts differ.

- Scan every inventoried surface for leftover source language, empty translations and unchanged strings, including abbreviations and short labels in data tables and generated text that a dialogue-centred scan misses.

## Audit every font and layout the target language reaches

- Enumerate every style and font property reachable while the target language is active, including choice button variants, custom buttons, credits, phone and message screens, handwritten text, headings, body text and decorative fonts. Checking the main dialogue font alone misses the style that still points at a font without the target diacritics.

- Verify the cmap of each of those fonts against every character the translated text uses, including diacritics, arrows, stars, check marks and other symbols the interface draws. Report the exact covered and missing counts.

- Check for source language text that can still reach the screen through a runtime variable or an old save. Translate it at its source where you can and where a leak cannot be ruled out use a merged fallback font that renders it readably instead of as tofu boxes, without claiming the leak itself is fixed.

- Check translated length against the real frame on every dense screen, including tabs, cards, shop grids, profile columns and choice buttons. A screen variant can raise the font size and push a tab or title onto a second line or over the next element.

- Reduce the font size or shorten the label only where text overflows, overlaps or is cut and keep the screens that already fit readable. Do not shrink every screen to fix one card.

- Screenshot the dense screens with the longest translated strings at the game resolution before delivery and look for overlap, cut edges and tofu boxes in the images themselves, not only in metric checks.

## Keep runtime wrappers out of the save

- Never store an original function or a wrapper in a store variable such as a `_vi_orig_*` name from a `translate python` block. Store values changed after init are written into the save, so pickling the original function fails on save and a load or restart that restores the store deletes the variable while the wrapped function still points at the wrapper.

- Install wrappers for functions such as notify, choice text or confirmation helpers at a late init priority such as `init 999`, outside the translation block, and keep each original in a closure or other non-store state.

- Register an `after_load_callbacks` handler that reinstalls each wrapper and reapplies language defaults after an old save loads and make installation idempotent so a wrapper never wraps itself.

- Preserve the original behaviour of every wrapped function apart from the display text you localize. A wrapper around an unlock or confirmation check must not change what the check accepts.

- Exercise the save path in the harness before delivery by loading an old save, triggering each wrapped function, saving, pickling the store roots, loading again and saving again. A harness that never saves cannot catch this class of crash.

## Fit mod menus to the game data

- Read the real caps, starting values, defaults and unlock conditions from the game scripts before you write any mod menu action.

- Search for exact value checks in scene conditions because setting a value to its maximum can skip a scene that triggers only at one exact value.

- Offer exact value buttons where the game checks for an exact value and label each button with the value it sets.

- Check which routes, flags and gallery entries default on or off and do not present a no op toggle as an unlock.

- Keep the menu button small, semi-transparent, draggable and parked in genuinely empty space for the main menu, dialogue, choices and dense screens. Close the panel when a game choice appears and reset any saved button position when you change the default spot.

- Test each menu action against the real game state and confirm the value changed to the intended amount and that a save and reload keep the intended state.

## Ground best choice hints and guard the choice screen

- Inventory every choice group before marking any of them, and ground each hint in the branch code behind the choice or in walkthrough data the game itself ships, such as affection changes, route kept or lost, unlocks and jumps to gated scenes. Report marked, unmarked and tied counts, and leave equal or neutral choices unmarked instead of inventing a best one.

- Label a marked choice with its concrete consequence, such as the character and amount gained or the scene it leads to, and put the hint toggle in the mod panel so the player can turn hints off.

- Key each hint by a stable script position such as filename, line number and caption text. Do not key it by a runtime label or current node API unless you have verified that API exists in the exact engine version the game shipped with.

- Wrap hint lookup and caption decoration so any failure returns the plain caption and the choice screen still renders. A hint is an aid and must never crash the game.

- Exercise a real choice screen in the harness on the exact engine version, with one marked choice, one unmarked choice and the toggle off, and assert or screenshot the captions that actually render. Calling the caption helper in isolation does not prove the screen path works.

## Compile, run and report honestly

- Recompile with the exact engine version the game shipped with and run the engine lint or compile step on the translated files.

- Verify every engine function and attribute your added code calls against that exact engine version by inspecting the module in that version. Compiling or linting does not prove an attribute exists when that code runs.

- Run the game with the translation active and screenshot the main menu, dialogue, quick menu, choices, preferences and save screen to confirm text renders with real line breaks and no escape text.

- Use an old save in that run when one exists, or simulate its stored values, so stored base language text is checked on the screens where it displays.

- Report exact delivered counts for translated and kept strings per surface rather than a rounded coverage claim, plus QA checks passed, baked assets localized and kept, files changed and the delivered file size and hash when you ship a package.

- State plainly what was verified locally and what still needs a test on the target device and give the user a short checklist that names the screens and save actions to test. A harness pass is not a phone pass.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Keep the translation table, the per-surface inventory and the QA report as deliverables beside the package so the user can audit coverage without unpacking the game.

- When the user sends a screenshot of a defect, fix that screen and then rerun the same audit across every screen that shares its font, style or string source instead of fixing only the pictured spot.
