# Surface Limits, Costs and Actions Before the User Commits

## List every cap, cost and prerequisite

- List each cap, cost, prerequisite and blocking condition for every feature you add before you build it.

- Treat a slider maximum, a board limit, a money cost, a reputation gate, a level gate and a required tool or part as the same kind of fact.

- Check the source values for each limit instead of guessing a round number that looks plausible.

- Keep the list beside the feature while you work so a limit you found early does not disappear from the finished screen.

## Show the limit where the control lives

- Put the cap next to the control it limits so the user sees it before moving the control.

- Clamp the control to the real cap instead of letting it travel past a value the system will ignore.

- Explain the cap in one short line and name the upgrade or change that would raise it when one exists.

- Show the step size in use next to the value it changes and confirm the step when the user changes it.

## Show the cost before the user commits

- Show the full estimated cost on the card or screen where the user accepts the job, task or purchase.

- Compare that estimate with the money, points or resources the user has now and show the shortfall in plain numbers.

- Say what happens when the deadline passes or the attempt fails before the user accepts.

- Ask for confirmation when the user is short and name the shortfall and the penalty in the confirmation itself.

- Say plainly when a cost cannot be estimated and why, instead of showing a made up number.

## Give every named job a working action

- Check that every named job, service or task has a button or control that performs it.

- Make the action change the state the job promises to change and clear any earlier test result that the action invalidates.

- Block delivery or completion until the required action is done and say which action is still missing.

- Show the current state of the job on its card, including any penalty or extra condition that is already active.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer a cheaper starter version of a job when the full version costs more than a new user can afford.

- Ask the user which limit matters most when two limits conflict and the choice changes the design.

- Split a feature when its caps, costs and actions cannot all fit clearly on one screen.
