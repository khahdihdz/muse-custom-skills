# Verify Android APK Repacks Before Delivery

## Prove the launch and install contract

- Record the package name, version, minimum and target Android versions, supported ABIs, signer and exact entries changed before you build the delivery package.

- Compare the final manifest against the source manifest for activities, services, receivers, providers, permissions and native libraries, and explain every added or removed component.

- Trace each added interface from its manifest entry point through initialization to the first visible control, and treat a stub, missing caller or missing permission as a failed build rather than a device issue.

- State whether the package installs over the previous build while keeping data, requires uninstalling first, or needs a separate rollback package, and keep the previous working version intact.

- Report a signature, integrity or login block as a launch failure with the exact evidence you have, and do not present static localization checks as proof that the app will open.

## Verify content in the final signed package

- Re-extract the final signed APK and verify the delivered strings, resources and assets there instead of trusting the intermediate build folder.

- Report exact translated, unchanged and intentionally kept counts with reasons, plus placeholder, tag, format and newline mismatch counts.

- Classify strings by how the app uses them before replacing them, and keep server comparison values, keys, code identifiers, paths and regular expressions unchanged unless runtime evidence proves they are display text.

- Check that every delivered font covers the target language characters used by the text, and name any other script or screen that loses glyph coverage because of a font replacement.

- Trace how each localized value actually renders before you keep source markup in it. Markup that the source script engine processes can leak raw when the same text is substituted through an i18n language pack whose mechanism converts only specific tags, so follow the convention a shipped language pack uses for the same keys rather than the source markup.

- Scan the translated corpus for every engine markup token type present, such as custom emphasis markup, macros, links and HTML spans, with a count per type, and convert each one to the form the i18n renderer handles. Tag parity with the source is not sufficient, because identical markup can still render raw, and check for unclosed tags the conversion leaves behind.

- Render or screenshot one dialogue or screen containing each markup type present and confirm no raw token is visible. A corpus scan alone does not prove the render path.

- Inventory text baked into images and layout that depends on runtime anchors, parent scale or scrolling, because string metrics alone cannot prove that text fits on screen.

- Verify zip alignment and signature schemes on the final file, then report its exact size, SHA-256 and changed versus identical entry counts.

## Make added interface render and stay observable

- Prove which window layer will show added controls above the app surface, remembering that a normal activity view can be hidden by a Unity SurfaceView even when a toast appears.

- Give added controls a proven window layer with a fallback path and a watchdog that reattaches them when the host activity or surface changes.

- Never swallow initialization, attach or action errors, and surface each failure through a visible status message and a retrievable log.

- Separate the diagnostic states for code loaded, control attached and action ready, so one success toast cannot hide a missing button or an unusable action.

- Verify that the construction API for each added dialog or panel actually renders every control it declares, because some builder combinations are mutually exclusive. An Android `AlertDialog` built with both `setMessage()` and `setItems()` shows only the message and never the item list, so use a custom view with real buttons when a dialog needs both explanatory text and actions, and check the final source or bytecode for the builder calls and a listener on each control.

- Place a floating added control clear of the host app top bar, search icon and side action column by default, and check its default position against a screenshot of the actual host screen rather than assuming a corner is free.

- When a device screenshot shows added controls missing, test the construction semantics before settling on a content or layout explanation such as long text pushing controls off screen. Do not ship a fix that only shortens the text without proving the controls can render at all, and log the dialog opening and each control click so the next report distinguishes controls that never rendered from controls that rendered but were not tapped.

- Mirror diagnostics to a user retrievable location such as `Download/gamelog` when the user requests it, writing on open, before and after each action, and whenever new entries appear.

- Validate every native pointer against readable memory ranges and expected class identity before dereferencing, reading, writing or invoking through it, because metadata presence does not prove a live object is valid.

- Revalidate object identity on each use, bound every count and traversal, and turn invalid state into a logged no op instead of a crash.

## Stage the device test and report honestly

- Separate localization only changes from added interface or native changes when possible, so a device failure can be attributed to one layer.

- Give the user an exact test order covering install path, first launch, language selection, diagnostic status, one low risk action, save and reopen behavior, and rollback.

- Ask for the exact diagnostic message, button pressed, app mode, time to failure and the relevant log segment when a test fails, rather than asking for a full device log.

- Label every result as static, mock, simulated or real device verified, and name the checks that still need the user's phone.

- Deliver large packages with a copyable download link in a code block plus filename, exact size and SHA-256, and warn before upload when an approval card may expire.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ship a localization only rollback beside a build with added interface or native code when the risky layer is not yet device verified.

- Request a short filtered crash log segment for the package when static evidence cannot distinguish a signature block, native crash and interface layering failure.

- Prefer an official source build or supported localization route when one exists, because it removes repack signing and entry point uncertainty.
