# Push Code to GitHub Under the Limited GitHub App

## Plan the push before you push

- Confirm the repository exists before you try to push to it.

- Ask the user to create an empty repository himself when it does not exist, because the GitHub App cannot create repositories and returns 403 Resource not accessible by integration.

- Confirm the target branch and its current head SHA with a read tool before you push, and read the snapshot push reference in the GitHub connector doc before you create a branch or write files.

- Tell the user which files you will push and which route each group will use, so a workflow file or a binary file is never sent through a route that cannot carry it.

## Push text files with the snapshot push

- Use `/opt/hatch/bin/github push-files --owner <owner> --repo <repo> --branch <branch> --message <message> --source-dir <source-dir> --paths-file <paths-file>` for local UTF-8 text files, and let it read the files from disk.

- Keep a snapshot within its limits of at most 2000 files and 16 MiB of UTF-8 content, with no deletions, binary contents, symlinks or file modes.

- Do not send file contents as Base64 in a tool call, because the push tool encodes them again and GitHub then holds Base64 text instead of the real file.

- After the provider confirms success, read back the branch head and the pushed paths and report the confirmed commit SHA and the file count.

## Use browser upload for what the App cannot push

- Upload files under .github/workflows through the GitHub web UI, because the GitHub App lacks the separate Workflows permission and an API push returns 403.

- Upload binary files such as gradle-wrapper.jar through the GitHub web UI, because the API push path cannot carry binary contents.

- Upload a text file larger than 131072 bytes through the GitHub web UI when a tool call rejects it with Argument list too long.

- Do not retry the same API push for a workflow file or a binary file after a 403 or a validation failure, and switch to browser upload instead.

## Handle approvals without stalling

- Tell the user that an approval card needs a direct click on the card, because a chat message saying allow all does not approve it.

- Treat each approval as one time only, and ask for a fresh approval when a new push batch needs one.

- Stop API pushes and switch to browser upload when a per file batch stalls after about 21 to 26 files, instead of retrying the same batch.

- Do not re-push files when an approval card expired unanswered, and wait for the user to tell you to push them again.

- Inspect the current remote state before you retry after a timeout or an uncertain write, because the first attempt may have succeeded.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for repository access, branch checks, file reads and the snapshot push reference.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Split a large push into a text snapshot plus a small browser upload group, so one blocked file does not hold up the rest.

- Ask the user to create the repository and to upload workflow files himself when you cannot reach the web UI, and give him the exact file paths and contents.

- Verify the result with a fresh clone or a file read when the file count matters, instead of trusting a push call that returned no commit SHA.
