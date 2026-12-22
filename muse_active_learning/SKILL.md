# Active Learning When Work Is Blocked or Off Target

Adapted for Muse on 2026-12-19 from `shuo4476-ship-it/muse-active-learning` commit `368da72afaf21b1b34bb2b603318d2a4eac06626` (MIT). The method library lives at `~/memory/scenes/方法.md` so it shares one home with the memory-curator categories.

## Recognize the trigger

- Use this skill when work is blocked, a result does not match the confirmed scope, or the apparent next step is to lower the standard, declare the task impossible, ask the user to pay, or ask for more information.
- Continue the current step when the same problem already has an active-learning pass in progress instead of restarting it.
- Answer non-technical questions directly, and name the exact action only the user can take for login, authorization or payment steps.

## Check confirmed methods before searching outside

- Search memory and read `~/memory/scenes/方法.md` for a method the user already confirmed, was satisfied with and that still applies.
- Follow a promotion index entry to its skill and verify that skill is still available before relying on it.
- Skip a broken index entry for this task, note it for repair and keep looking for another confirmed method.

## Search outside only with sanitized queries

- Start from the most relevant source, such as official documentation, the project repository or its issues.
- Remove secrets, tokens, personal information, internal addresses, private paths and project details from every external query, using only public error codes or sanitized fragments.
- Verify source, applicability, license, required permissions and cost, and stop at one reliable option unless a comparison would change the decision.
- Report which sources were checked and the exact blocker when no suitable option is found, without presenting an unchecked option as proven.

## Confirm, use and accept

- Explain the recommendation, its limits and what it changes before using a new approach.
- Get the user's confirmation before a new approach that changes scope, adds permissions, spends money or sends private data outside.
- Proceed without re-asking when the step is a routine choice inside work the user already authorized.
- Try a qualified alternative only after confirmation when the user rejects an option or a trial fails, and stop or pause when the user says so.
- Verify the result against the last confirmed scope before reporting completion.

## Record only methods the user is satisfied with

- Add or update the entry in `~/memory/scenes/方法.md` only after the user accepts the result.
- Increment the use count and date on each successful reuse, and increment the improvement count only for a verified improvement the user accepts.
- Ask before creating a new memory topic or category.

## Promote a proven method to its own skill

- Propose promotion once when one method has at least 5 successful uses and at least 2 verified improvements, and record the proposal and the user's answer.
- Wait for the user to raise it again or for an agreed review date after a deferral or refusal.
- After approval, record the planned skill name and path, create the skill under `~/workspace/custom-skills/`, register its routing in `~/AGENTS.md`, verify both, then replace the method entry with a one-line index to the skill.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for checking project repositories and issues as external sources.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
