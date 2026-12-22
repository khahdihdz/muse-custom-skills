# Verify a Web App Before Delivery

## Decide what to verify before you deliver

- List every behavior the build changed before you open it in a browser.

- Turn each changed behavior into a check you can see or click through in the running app.

- Include the main flow and each new feature end to end rather than only the screen that changed.

- Include the screen sizes the user cares about and any timed behavior such as auto advance or animation.

## Check the build in a live browser

- Open the built app in `browser.browse` and wait for it to load fully before you judge it.

- Look at a screenshot of the running app and read what is actually visible on each screen you changed.

- Click through each new or changed flow with real input and watch the result instead of trusting a code read or a syntax check.

- Watch for console errors and blank or stuck screens while you click through.

- Scroll each screen to find hidden or cut off content.

- Wait in real time for timed behavior to happen and confirm it advances or changes on schedule.

- Check a modal or dialog with the game or app state behind it visible so a setup screen does not hide the result.

## Dispatch the newest unsaved input

- Treat any button that starts work from a form as a dispatch of the current field values, including attachments and selected options, not only of the last saved record. A send control on a saved card and a shared send control for the whole form must follow the same rule.

- Test with unsaved input before delivery. Type or edit new content without saving first, press the send control the user would press, and confirm the work that starts carries that exact new content and its attachments. Testing only a record saved earlier does not cover this path.

- Save before sending when the dispatch needs a stored record. Wait for the save to finish and send the record it returns, and read the newest stored content back when the worker starts from storage. If saving fails, stop and show the failure instead of sending the older version.

- Never run older content silently when the form holds unsaved changes. Either include those changes in the dispatch or block the send with a clear message that points to the control that sends the new content, and keep the typed input intact.

## Verify the deployed copy at phone width

- Apply this skill the same way to a Space, a local build and an externally deployed web app or PWA. A deployment marked ready, passing logic tests and fetching the live HTML or CSS are not layout checks and do not replace looking at the running page.

- Open the actual live address the user will open at a phone width around 360 to 430 pixels and read a screenshot of the first screen and each changed screen before delivery, then do the same at a desktop width. Check the deployed copy itself rather than only the local build, since served assets and caching can differ.

- Inspect the header and navigation first at phone width. Confirm the logo and title keep a readable width and that action buttons wrap or stack below them instead of expanding across the row and squeezing the title into a narrow column or one word or letter per line. Check this with the longest real labels in the language the interface ships in.

- After a layout fix and redeploy, repeat the phone width screenshot on the live address and read it before reporting the fix. Confirming that the updated file is being served is not visual confirmation, and asking the user for another screenshot is not a substitute when you can look yourself.

## Sweep every rendered image after an image or route change

- Treat every existing image as at risk when a change touches routes, thumbnails or banners, share images, an image optimizer or its allowlist, or a cache version. Adding one new image can narrow a shared allowlist and break images the change never named.

- Diff any image configuration before and after the change. Confirm that allowing a new pattern, host or query string did not remove patterns the logo, icons, screenshots and other existing images still use.

- Enumerate the images each affected page actually renders, including the header logo, card icons, screenshots, banners and share images. Request each one through the same address the browser uses, including the optimizer path and query string, and count loaded and failed images per page.

- Do not accept the source file existing, the page returning success, or the new banner loading as proof the rest load. Those checks miss an optimizer that rejects the other images while serving the new one.

- Repeat the count on the deployed copy after release, and bump the cache version when a PWA or service worker could keep serving the broken responses.

## Exercise the deployed cross service path from the real origin

- Inventory every backend the delivered app or bot calls, including signaling, statistics, authentication and other APIs. A page loading, a downstream service answering when you call it directly, passing unit tests with mocked calls and a deployment reporting healthy are each component checks. None of them proves the integrated path the user will trigger.

- Treat a new or changed domain as a change to every backend, not only to the frontend. Add the new origin to the CORS or origin allowlist of each backend the page calls, keep the old origin working unless the user asked to retire it, and do not widen the list to every origin to make the error go away. Redeploy each backend you changed.

- Verify from the new origin itself with a real action that crosses to each backend, such as creating and joining a room, sending the statistics beacon or completing sign in. Loading the page on the new domain does not exercise those calls, and testing from the old domain cannot reveal an allowlist that only names the old origin.

- Do not assume one deployed service can reach another in the same account or platform through its public address. Check the platform rule for service to service calls before you rely on a public fetch, and use the internal connection the platform provides, such as a service binding, when public calls between the services are blocked or routed differently.

- Prove that path by invoking the deployed entry point that triggers the downstream call, such as the live command, webhook or page action, and confirm real downstream data comes back through it. Calling the downstream service yourself from outside bypasses the very hop that can fail.

- When only the user can trigger the entry point, say plainly that the integrated path is still unverified, name the one action that will prove it, and do not report the feature as working on the strength of tests and component health alone.

## Match the reference when rebuilding an existing interface

- Collect reference screenshots before you build and write the fidelity criteria from them, covering stage aspect and scaling, layout geometry, art language, HUD placement and size, typography and icon style. When the user asks for a rebuild of a known interface, visual fidelity to the reference is the specification, not a modern reinterpretation.

- Do not substitute modern patterns such as card grids, emoji icons, a large bottom dock or responsive reflow for the reference patterns unless the user agrees. If the reference is a fixed stage, scale it evenly and check the phone view for cut or overlapping text instead of letting the layout rearrange itself.

- Screenshot each rebuilt screen beside its reference at the same aspect and compare element by element before delivery. Describe only what your screenshot actually shows, and name the remaining deviations plainly instead of describing the layout you intended.

- When the user says the result still does not look like the reference, compare your screenshots against the reference again and ask which detail is most off rather than guessing at another full redo.

## Fix what you find and recheck

- Fix each failure you find and rebuild before you deliver the app.

- Recheck the flow you fixed in the live browser after the rebuild.

- Keep a short list of checks that still fail and do not deliver the app as finished while any of them fail.

## Report only what you actually checked

- Tell the user which flows you saw working in the live browser, which screen sizes you checked and whether those checks ran on the deployed address the user will open.

- Name anything you checked only in code and anything you did not check at all. For a form that launches work, say whether the unsaved input dispatch was exercised for real or only checked up to the save step, since starting the work may have side effects that a sandbox check cannot run. For an image or route change, give the loaded and failed image counts per affected page, and still say plainly when no live screenshot was taken. For a domain or cross service change, name the origin and entry point you exercised, the real action that crossed to each backend and the downstream result it returned, or say that path is still unverified.

- Say which build the user will open and whether a shared public link still serves an older build.

- Ask the user to try the parts you could not reach in the live browser instead of claiming they work.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user to play through one real session when a flow needs a human eye or a real device.

- Split a large build into smaller verifiable steps when one build changes many flows at once.

- Keep the previous working build available until the new build passes its live checks.
