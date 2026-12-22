---
name: daily-brief
description: Use when the user asks what to look at today in their Intakra workspace, for example "who is worth a call today?", "what's in my Intakra note?", "any leads today?", or "what should I work on this morning?". Reads today's saved leads and, on request, who to reach. Needs a connected Intakra workspace.
---

# Today's leads from Intakra

Reads the leads in today's Intakra note. Each lead is a dated, linked reason to look at one account on the user's list. Saved records only: no new research.

## Flow

1. Call `get_daily_brief` (no arguments). If no note went out yet today it returns what the next one would hold. An empty result on a quiet day is normal; say so plainly, do not pad it. Keep accounts still waiting for their first check apart from accounts that were checked with no eligible signals.
2. For each lead, show the account, what was found with its date and source link, what it usually means for what the user sells (keep the tool's "usually" or "often" wording), who to reach and why, and the rough time frame.
3. If the user asks who to contact for a lead, call `get_best_contact` with that lead's `opportunity_id` (an id that begins with eop or rh and an underscore). Show the name, role, LinkedIn and work email only as returned. When nobody is named, give the LinkedIn search the tool returns. Follow the contact details rules below.
4. If the user asks what changed on a lead, call `get_project_updates` with its `opportunity_id`.

## Contact details

Whenever the note or `get_best_contact` returns a person, say these three things with it:

- Where the details came from: they are business details from Intakra's saved records for that lead. Repeat the source the tool gives for the name, role or profile. If the tool gives no source, say that it gave none.
- Who can see them: the user in this conversation and the members of the workspace they signed in to. This skill passes them to nobody else.
- What limits them: the grant the user approved at sign-in covers one workspace only, so contacts appear only for leads in that workspace. A work email appears only when Intakra has verified one, and never for EU, EEA or UK companies. Do not fill in a missing email, phone number or name.

A suggested person is the most likely owner of the lead, not a confirmed decision maker. Say so.

## Rules

- A lead is a reason to look, not confirmed need, budget or purchase intent. Never upgrade it to fact.
- Keep the event date separate from the date Intakra recorded it.
- Intakra never writes or sends messages, and neither does this skill. Do not draft or send an email, call opener, sequence or any other outreach here, even when asked. Say that this plugin gives who and why only, and offer to tighten the evidence instead.
- If a tool says the workspace is not connected, ask the user to connect the Intakra connector in their Claude client and sign in. Do not guess at leads.
