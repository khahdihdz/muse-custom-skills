# Build and Update Termux Shell Tools Without Stale Copies

## Design for Termux before you write

- Put the command, its data and its temporary files under $HOME, such as $HOME/.local/bin for the command and $HOME/.cache/<tool> for temporary files.

- Use only utilities and flags that Termux provides, and test each flag on Termux before you ship it.

- Avoid find -printf because Termux find does not support it, and use find -print with stat to read file details instead.

- Do not use termux-open on a directory because it cannot open one, and show the path with ls and offer the newest file instead.

## Install and update without stale copies

- Delete any old copy in $HOME before you install the new version, because an installer run through curl and bash can copy a stale local file over the fresh download.

- Fetch updates with a cache busting query and a no cache header, because raw.githubusercontent can serve a stale copy for minutes after a push.

- Ask the user to check the installed version with grep APP_VERSION on the installed file, and treat a version that does not change as a stale copy rather than a failed edit.

- Check a cached helper the same way, such as grep APP_VERSION on ~/.local/share/tdm/tvdl.sh, before you conclude which version actually ran.

- Run hash -r after you move or delete a command, because bash remembers the old path in an open Termux window and reports No such file or directory for the new location.

## Search files and storage the Termux way

- Follow storage symlinks with find -L when you search ~/storage/music, because plain find does not follow the symlink and misses files there.

- Search every place files can live, such as ~/music and ~/storage/music, and deduplicate results by real path so one file is not listed twice.

- Use du -shL for sizes under a symlinked directory so the size reflects the real files.

## Handle Android scoped storage and privilege limits

- Diagnose each candidate source separately in the status output and report whether it is missing, empty, readable or present but unreadable.

- Never print a blank source line or a zero count as the whole diagnosis, because that hides whether the folder is absent or Android scoped storage is blocking Termux from reading it.

- Check the parent folders of an app private path such as Android/data for one package, because the app folder can exist while Termux still cannot list inside it.

- Search shared storage with a bounded depth for the expected folder name before you conclude the data is not on the device.

- Design a privilege fallback ladder in order, starting with direct Termux access, then rish through Shizuku, then wireless ADB, then a handoff to an installer or file manager app when the task allows one.

- Prove each rung with a harmless read such as listing the target folder before you copy, move or install anything through it.

- Never claim shell access you do not have, because rish is only the Shizuku shell bridge and shell level access cannot be fabricated inside Termux.

- Keep wireless ADB pairing codes and other secrets out of stored config, and save only the reconnect address with restricted file permissions.

- Report a handoff to another app as a handoff, and count the task as done only after a real success result or a read back of the copied or installed result.

- Mock test the empty source case, the unreadable source case and stub rish and adb backends before delivery, and name the real phone test that still remains.

## Verify writes and terminal output

- After you write a token or config file, read the file back and confirm the expected value is present before you print a success message.

- Test a write with values that contain delimiter and special characters such as slash, ampersand and pipe, and confirm the stored value matches the input exactly.

- Write the new file to a temporary file and replace the old file only after the new content checks out, so a failed edit leaves the previous working file intact.

- Test colored or boxed terminal output under a real pseudo terminal instead of only through a pipe, because colors and escape sequences can behave differently when output is not a terminal.

- Build escape sequences with $'...' ANSI C quoting so the shell stores a real ESC character, and check the captured bytes contain ESC and no literal escape text.

## Diagnose on the device before you claim a fix

- Ask the user for the exact command output and the exact version line before you change code, because the visible version is the only proof of which build ran.

- Name the build you tested and the build the user ran, and do not call a fix verified until the user reports the new version on the device.

- After a fix, ask for one fresh check of the exact flow that failed, such as the menu item or the download that reported failure, and record whether it now works.

- When a download reports failure but the files are complete, check the success test itself before you change the download, because a snapshot check can miss a re-download that overwrites a file with the same name.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user to run a short on-device checklist of version, menu and file location before you start a fix, so the first change targets the build that actually ran.

- Split a Termux tool into a small installer and the tool itself, so an installer change cannot leave a stale tool behind.

- Keep the previous working build available until the new version is confirmed on the device.
