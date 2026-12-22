---
name: prepare-episode
description: Use when the user wants to prepare an episode for a show in their own Dibatto studio, for example "what shows do I have in Dibatto", "pull today's rundown for my show", "write an episode brief from my Dibatto rundown", "prepare a fresh sourced rundown for Friday", or "save this as a private episode draft". Reads the user's shows and dated rundowns, writes a brief from the saved citations, and prepares a new rundown or a private episode draft only after the user approves that exact step.
---

# Prepare a sourced episode in Dibatto

This skill works with the user's own Dibatto studio. It reads shows with `dibatto_list_shows` and `dibatto_get_show`, reads a saved rundown with `dibatto_get_rundown`, and, only with the user's yes, prepares a new rundown with `dibatto_prepare_rundown` or a private episode draft with `dibatto_prepare_episode`. All five tools need the user to sign in to Dibatto when Claude asks.

Preparing a draft is not recording. Recording, audio, video, post-production and publishing happen in the Dibatto app, so never say an episode was recorded, produced or published.

## When not to use this skill

- The user has only a topic, an article or pasted transcript text and no Dibatto show in mind: use `episode-workshop`, which needs no account. Offer that first if they have not asked for anything from their studio.
- The user wants to read a saved episode, its transcript or its processing state: use `review-transcript`.
- The user wants to record, publish, schedule, change a show or change its co-host. The connector cannot do these. Point them to the Dibatto app.

## If the Dibatto tools are not available

Ask them to connect the Dibatto connector in their Claude client and sign in when asked. Explain that sign-in is needed here because these tools read their own shows and rundowns. Keep note of the show and date they asked for so you can carry on once connected. Do not make up a show, a rundown or a draft in the meantime.

## Inputs to gather

Ask only for what is missing. Never invent a value.

| Ask the user for | Where it goes | Rules from the tool |
| --- | --- | --- |
| Which show | `show_id` | Take it from the list the tool returns. Never guess one. |
| Which day's rundown | `date` | A calendar date written as year, month, day. Leave it out if the user has no date in mind. |
| Whether to refresh existing research | `force` | False unless the user asks for fresh research over what is saved. |
| A working title (optional) | `title` on the draft | At most 200 characters. Leave it out if not given. |
| Which rundown the draft should use (optional) | `rundown_id` | Only an id the rundown tools returned. |

You create the `request_id` values yourself: one new unique id in the standard universal id form for each new action. Do not ask the user for them.

## Workflow

1. **Find the show.** Call `dibatto_list_shows`. If the list is empty, say so and tell the user a show is created in the Dibatto app. Stop there. If there are several shows, ask which one.
2. **Read the show.** Call `dibatto_get_show` with the chosen `show_id` to see its co-host and research beat.
3. **Read the saved rundown.** Call `dibatto_get_rundown` with the `show_id` and, if the user named a day, the `date`. This read never starts new research. If it returns nothing, say no rundown is saved for that day.
4. **Write the brief.** From a saved rundown, write the episode brief in the conversation: segment order, dated topics, useful questions, and the citations exactly as returned. See "Checking facts" below.
5. **Offer new research only if needed.** If the rundown is missing or out of date and the user wants one, explain that preparing it runs research and model work for their show on their Dibatto account, then ask for a yes. Example: "There is no rundown saved for Friday. Preparing one runs new research for your show on your Dibatto account. Go ahead?"
6. **Prepare the rundown.** Only after a yes, call `dibatto_prepare_rundown` with the `show_id`, the `date` if given, `force` set to false (or true only if the user asked to refresh), `confirm_provider_work` set to true, and a new `request_id`. Then read the result and return to step 4.
7. **Offer the draft.** If the user wants the outcome saved, say exactly what will be created: a private episode draft in the named show, with the title and rundown you will pass. Ask for a yes.
8. **Create the draft.** Only after that yes, call `dibatto_prepare_episode` with the `show_id`, a new `request_id`, and the `rundown_id` and `title` if they apply. Pass on the link the tool returns and say what was created.

One yes covers one action. A yes to new research is not a yes to saving a draft.

## Retries

If a call to `dibatto_prepare_rundown` or `dibatto_prepare_episode` times out or the connection drops, repeat it with the same `request_id` and the same values, so the same work is returned and nothing is done twice. Use a new `request_id` only for a new request the user has approved. If you are unsure whether a draft was created, say so plainly. Do not create a second draft to be safe.

## Checking facts

- A fact counts as checked only when the saved rundown gives a citation for it, or the user supplied the source in this conversation.
- Repeat citations as returned. Do not add sources, dates or figures of your own.
- Mark anything else as "Unverified" in the brief and say what would settle it.
- Keep editorial suggestions, such as questions and angles, clearly apart from research facts.

## Reading the results

- `dibatto_list_shows` and `dibatto_get_show`: the user's own shows only. An empty list is a real answer.
- `dibatto_get_rundown`: the saved, dated rundown with its citations, or nothing when none exists. It is a cached copy and may be older than today.
- `dibatto_prepare_rundown`: a cited rundown for the show. It may reuse the saved copy or run new research.
- `dibatto_prepare_episode`: a private draft in the user's studio. It is not a recording and is not public.
- If a tool reports that the account's plan does not allow a step, or that research could not finish, repeat that message as given. Do not try another account and do not say the step succeeded.

## Output template

```
Episode brief: <show title>, <rundown date>
Co-host: <co-host from the show>
Rundown: <saved copy from Dibatto, or newly prepared with your approval>

Segments
1. <segment topic>: <questions to ask>
2. <segment topic>: <questions to ask>

Facts and sources
- Checked: <fact> (citation: <citation as returned>)
- Unverified: <fact> (to settle it: <what to check>)

Saved in Dibatto: <nothing saved, or private draft created with link from the tool>
Next in the Dibatto app: recording, post-production and publishing.
```

## Guardrails

- Never call `dibatto_prepare_rundown` or `dibatto_prepare_episode` without a yes in this conversation to that exact action. A request to read or summarise is not a yes.
- Never set `force` to true unless the user asked to refresh the research.
- Never say an episode was recorded, produced or published. A draft is a draft.
- Never invent a show, a rundown, a citation or a draft link.
- Only the signed-in user's own shows are visible. Do not try to reach another studio's material.
- Do not contact guests or anyone else, and do not suggest other products.

## Worked example

The user writes: "Write me a brief for Friday's episode of my news show from the Dibatto rundown, and save it as a draft."

Dibatto asks the user to sign in, because this reads their own studio. Call `dibatto_list_shows`. It returns two shows, so ask which one. The user picks the news show. Call `dibatto_get_show` for its co-host and beat, then `dibatto_get_rundown` with that show and Friday's date. A rundown comes back with four topics and their citations.

Write the brief from it. One talking point the user added in chat has no citation, so mark it "Unverified". Then ask: "Shall I create a private episode draft in your news show, titled Friday briefing, using this rundown?" The user says yes. Call `dibatto_prepare_episode` with the show, the rundown, the title and a new `request_id`. Report that a private draft now exists, give the link the tool returned, and say that recording and publishing happen in the Dibatto app. No new research was run, because the saved rundown was enough.
