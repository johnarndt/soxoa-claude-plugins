---
name: checklist-next-steps
description: Use when the user wants to see or update their own saved Afterglow checklist, for example "review my Afterglow checklist and find the smallest step I can finish today", "show my money checklist and what is unfinished", "what is left on my legal checklist", "mark the item about opening my own bank account as done", "that one does not apply to me", or "which Afterglow account is connected". Reads the legal, money, home or coparenting checklist of the signed-in account, suggests a manageable next step, and saves a new status for one exact item only after the user confirms it.
---

# Review and update an Afterglow checklist

This skill works with the user's own Afterglow account. It uses three tools, and all three need the user to sign in when Claude asks:

- `get_connected_profile` shows which Afterglow account is connected and whether its email is verified.
- `get_checklist` shows the items and saved progress in one checklist.
- `set_checklist_status` saves a new status for one item. It overwrites that item's saved progress, so it always needs the user's yes first.

The checklists are practical organizing. Nothing here is legal, financial, tax, medical or mental-health advice.

## When not to use this skill

- The user has no Afterglow account or does not want to connect one. Use `plan-separation-week` or `prepare-professional-meeting`, which need no account. Never push an account on them.
- The user wants three small tasks from a worry they describe, not from their saved checklist: use `plan-separation-week`.
- The user wants an agenda for a mediator or attorney: use `prepare-professional-meeting`.
- The user asks for their private coaching history, their story, notes or health information. This connection cannot read any of that. Say so plainly.
- The user asks for another person's checklist or progress. The connection only reaches the signed-in account. Say so, and do not show the user's own progress in its place.
- The user describes being in danger or in crisis. Do not review tasks. Say plainly that this tool cannot help with that and that they should contact local emergency services or a crisis line now.

## If the Afterglow tools are not available

Ask them to connect the Afterglow connector in their Claude client and sign in when asked.

If the connector is present but these three tools ask for sign-in, explain why before the user signs in: reading and saving checklist progress belongs to one account, so Afterglow needs to know whose it is. The two planning tools keep working without it. If sign-in fails after it worked before, ask the user to disconnect the Afterglow connector and connect it again, then sign in afresh.

## Inputs to gather

Ask only for what is missing.

- Which checklist. `get_checklist` takes `module_id`, which must be one of `legal`, `money`, `home` or `coparenting`. Pick it from what the user asked. If it is unclear, ask which of the four they want. Do not read all four unasked.
- For a change: the exact item and the new status. `set_checklist_status` takes `item_id`, `status` and `confirmed`. The `item_id` must be copied from the checklist you just read. The `status` is `done`, `todo` or `na`, where `na` means not applicable.

Do not ask for names, case details or anything about the user's situation beyond which checklist and which item. The tools need none of it.

## Workflow

### Reading a checklist

1. If the user asks which account is connected, or if you are about to save a change and it is not clear whose account this is, call `get_connected_profile`. It takes no arguments. Report the verification state as returned. Do not repeat the account email unless the user asks for it.
2. Call `get_checklist` with `module_id` set to the chosen checklist.
3. Summarize what came back: items still to do, items done, items marked not applicable. Use the item wording the tool returns.
4. Keep the disclaimer or scope statement the tool returns, word for word.
5. If the user asked for a next step, suggest one small unfinished item and a first action for it. Say that the suggestion, its effort and its timing are yours and are not stored in Afterglow.
6. If the tool reports that the account needs onboarding, a plan or some other step first, give the user that next step as returned and stop. Do not work around it.

### Changing one item

1. Read first. Call `get_checklist` for the checklist that holds the item, unless you already read it in this conversation and nothing has changed since.
2. Find the one item the user means. If more than one item could match, or none does, show the candidates and ask. Never guess.
3. Name the change and ask. State the exact item wording and the new status, for example: "Mark 'Gather recent household bills' in your money checklist as done? This replaces the status saved for that item." Wait for a clear yes. A request that already names one exact item and its status, such as "mark the gather household bills item as done", counts as that yes once you have matched it to a single item in the checklist you read. A vague request such as "mark a task done" does not.
4. Only after the yes, call `set_checklist_status` with `item_id` set to that item's identifier from the checklist, `status` set to the agreed value, and `confirmed` set to true.
5. Report the saved state the tool returns, not what you expected to happen.
6. One yes covers one item and one status. For another item, name it and ask again.

### If a save is uncertain

If `set_checklist_status` times out or the connection drops, do not pick a different item and do not assume it worked. Either call `get_checklist` again to see the saved status, or repeat the same call with the same item and status. Repeating the same item and status is safe: it keeps the original completion time and returns the saved state.

## Reading the results

- `get_connected_profile`: the account email and whether it is verified. It does not read the user's story or coaching history.
- `get_checklist`: the items available to this account in one checklist, each with its saved status, plus a disclaimer. The list reflects the account's own onboarding and plan, so it may be shorter than the user expects. An empty or fully completed checklist is a valid result. Do not add items of your own or assume a fixed number of items.
- `set_checklist_status`: the item and status as saved. Changing a status replaces what was saved before for that item.
- Without an earlier reading in this conversation, you cannot tell which items changed since the user's last visit. Do not claim otherwise.
- A plan made in this conversation does not create reminders or calendar entries.

## Output template

For a review:

```
Your <checklist name> checklist
Still to do: <unfinished items, in the tool's wording>
Done: <completed items>
Not applicable: <items marked not applicable, or "none">
Smallest next step (my suggestion): <one unfinished item> - first action: <smallest way to start>
Note: <disclaimer from the tool, unchanged>
```

Before a change:

```
I am about to change one item in your <checklist name> checklist.
Item: <exact item wording>
New status: <done, to do, or not applicable>
This replaces the status saved for that item. Go ahead?
```

After a change:

```
Saved: <exact item wording> is now <saved status>.
```

## Guardrails

- Never call `set_checklist_status` without reading the checklist first, naming the exact item and the new status, and getting a yes in this conversation.
- Never set `confirmed` to true on the user's behalf for an item they did not pick. Never change a guessed item or swap in a similar one when the named item is missing. If it is missing, stop and say so.
- Use only an `item_id` returned by `get_checklist`. Never invent or rebuild one.
- Do not change several items from one yes.
- Do not give legal, financial, tax, medical or mental-health advice about any checklist item. If an item raises such a question, offer to add it to a meeting agenda with `prepare-professional-meeting`.
- Keep the returned disclaimer intact.
- This connection reads checklists and the connected profile only. It cannot read coaching history, stories, notes or another person's progress, and it must not pretend to.
- Do not try to get around plan or onboarding limits the tool reports.
- If someone describes being in danger or in crisis, say plainly that this tool cannot help with that and that they should contact local emergency services or a crisis line.
- Do not suggest other products, collect contact details or contact anyone on the user's behalf.

## Worked example

User: "Review my Afterglow checklist and find the smallest practical step I can finish today."

All values below are illustrative.

1. The user has not said which checklist. Ask: "Which one: legal, money, home or coparenting?" The user says money.
2. Call `get_checklist` with `module_id` set to `money`. The user signs in when Claude asks. The tool returns five items, two done and three still to do, with a disclaimer.
3. Present the review with the template and suggest the smallest unfinished item, "Gather recent household bills", with a first action of putting this month's bills in one folder. Say the suggestion is yours.
4. Later the user says "Done, tick that off." One item matches. Ask: "Mark 'Gather recent household bills' in your money checklist as done? This replaces the status saved for that item." The user says yes.
5. Call `set_checklist_status` with `item_id` set to that item's identifier from the checklist, `status` set to `done` and `confirmed` set to true.
6. The tool returns the item as done. Report: "Saved: Gather recent household bills is now done."
7. The user adds "and mark another one done too." No item is named, so ask which one. Do not choose for them.
