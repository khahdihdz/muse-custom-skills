# Deliver Large Files as One Original File

This amendment corrects the shipped file hosting skill for large single files, such as a game package or data file around 1 GB or larger. The base skill still supplies general host choice, access control and link verification.

## Agree the shape before uploading

- Keep the delivery as one unsplit file under its original filename by default, and split it into parts or rename it only when the user chooses that shape.

- Put any extracted file that must be imported back into its source under the exact original filename, and separate variants by folder rather than by adding a suffix to the name.

- Check the exact byte size and SHA-256 before choosing the route, and compare the size with the current host limit and with any break point already observed on that host in this environment.

- Treat an observed break point as a warning for this environment rather than a published host limit, because whole file uploads to Gofile broke near 1.1 GB twice here while smaller parts succeeded.

- Offer the host choice before a long upload when the file is past a known break point, naming the one file route, the split route and what each route needs from the user.

- Follow a firm host choice from the user after that warning, and report the bytes sent and the exact failure if the upload breaks instead of splitting, retrying or switching hosts on your own.

## Clear verification before the upload

- Check whether the chosen transfer service needs sender email verification before any bytes move, because SwissTransfer required a sender email and a short lived verification code before it would create a transfer here.

- Ask for the sender email the user approves for that service before starting, and never take an email address from another source or invent one.

- Warn the user when a verification code or an approval card will expire soon, and start that step only when they are ready to answer it.

- Check the destination for a partial or completed copy after a failed upload before any retry, because a large upload can fail mid stream with no usable file at the other end.

## Hand over a copyable result

- Return the download link in a code block with the original filename, exact byte size, SHA-256 and link expiry, so the user can copy it and verify the download without rejoining parts.

- Say plainly when the delivered shape differs from one original file, and give the exact rejoin command and expected hash only for parts the user chose.

## Available connectors

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for a lasting one file copy in the user's own storage when its upload route accepts the size.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [SwissTransfer](https://www.swisstransfer.com/) for a large one file transfer without an account, subject to sender email verification. Carry the exact file, the approved sender email and the chosen expiry into `browser.browse`, and verify the returned link opens as the recipient would see it.

## Alternatives for better results

- Keep the verified local original until the remote copy is checked, so a failed route never becomes the only copy.
