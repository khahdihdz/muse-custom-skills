# Diagnose Android PKCS12 Signing Failures

## Diagnose before you change the workflow

- Add a diagnostic step that decodes the keystore from its secret, opens it with the store password, and lists its alias and key entry before you change any signing setting.

- Compare the decoded keystore size and hash with the expected values, and confirm the file opens with the store password.

- Do not treat a Base64 padding error as the cause when the keystore already decodes to a complete file and opens, because the padding hypothesis was wrong in the observed case and a fix built on it failed identically.

- Record the exact signing error, the decoded size, and whether the key entry is present, so the next run does not repeat the same guess.

## Apply the PKCS12 rule

- Set the key password to the store password for a PKCS12 keystore, because Java ignores the separate key password and the private key is encrypted with the store password.

- Check that the workflow reads the signing secrets the sync actually provides, such as the ANDROID_SIGNING secret names, instead of older secret names the workflow no longer uses.

- Check that the version code and version name in the build match the tag the release checks, and fix a mismatch before you rerun the release.

- Rerun the release workflow after the fix and verify the signed APK name, size, SHA-256 hash and download link before you report success.

## Fix the release trigger

- Add a release published trigger and a manual dispatch trigger when the release workflow only listens for a pushed tag, because a tag created through the GitHub web UI does not trigger it.

- Run the release workflow by manual dispatch after you add the trigger, and confirm it starts instead of assuming the tag will fire it.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for reading workflow runs, release assets and the release workflow file.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user to check the secret values in GitHub Secrets without pasting them in chat when the store password and the key password differ.

- Build a debug APK first when the release workflow has not run before, so a configuration failure shows up before signing is attempted.

- Keep the diagnostic step in the workflow after the fix, so a future signing failure shows the keystore state instead of only the final error.
