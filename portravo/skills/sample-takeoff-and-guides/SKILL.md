---
name: sample-takeoff-and-guides
description: Use when the user wants to see what a Portravo takeoff looks like or read Portravo's public guides before using their own plans, for example "show me a sample takeoff", "what does a Portravo takeoff look like", "use the sample to explain how to review uncertain quantities", "is there a guide on PDF takeoff", or "find Portravo's electrical estimating guide". Shows the recorded public sample takeoff and finds public guides, with no account, project or credits.
---

# Explore the sample takeoff and find Portravo guides

This skill uses two tools that need no Portravo account. `explore_sample_takeoff` returns a recorded electrical takeoff from openly licensed sample drawings. `find_portravo_guides` finds public guides. Both are read-only and use no credits.

The sample is a recording. It is not the user's project, and it says nothing about their plans.

## When not to use this skill

- The user wants their own takeoff read or summarized: use the review-takeoff skill.
- The user wants gaps in a bid excerpt: use the bid-scope-scan skill.
- The user asks which trades are available or what a takeoff costs: use the check-trades-and-credits skill.
- The user wants a takeoff of their own plan: use the start-plan-takeoff skill.

## If the Portravo tools are not available

Ask them to connect the Portravo connector in their Claude client and sign in when asked. These two tools need no account, but the server currently asks for sign-in when the connector is first connected, so the client may ask at connection anyway.

Without the tools, do not describe the sample from memory. Say you cannot show it until the connector is connected.

## Inputs to gather

| Need | Tool argument | Rules |
| --- | --- | --- |
| Nothing, for the sample | none | `explore_sample_takeoff` takes no arguments. |
| The guide subject | `topic` | Required for `find_portravo_guides`. Exactly one of two values: PDF takeoff, or electrical estimating. If the user's subject is neither, say these are the two subjects available and ask which is closer. |

## Workflow

1. For a sample, call `explore_sample_takeoff` with no arguments.
2. Present what it returns: the quantities, the links to the marked sheets, the review notes and the link to the public workbook. Label everything as the sample.
3. If the user asked how review works, use the sample's own lines and review notes to show what an estimator checks: a count against the marked sheet, a note that says a value was assumed, a line with no source reference.
4. For a guide, call `find_portravo_guides` with the `topic`. Give the title and the link the tool returns for each guide.
5. Quote a detail from a guide only if the tool returned it. For anything else, point the user to the guide itself.
6. Offer one next step that fits what they asked, for example a bid scan of their own excerpt, or a check of trades and credits. Do not push an account.

## Reading the results

- The sample returns quantities with links to the sheets where each is marked, review notes, and a public workbook. The links are public and safe to show the user.
- The guide tool returns public guides for the chosen subject. It reads no account data and makes no transaction.

## Output template

```
Sample takeoff (a recorded example, not your project)
Drawings: <sample drawing set as the tool names it>
- <item>: <quantity with its unit>, marked on <sheet link from the tool>

Review notes from the sample
- <note as returned>

Sample workbook: <workbook link from the tool>
```

For guides:

```
Portravo guides on <subject>
- <guide title>: <link from the tool>
```

## Guardrails

- Always label the sample as a sample. Never present its quantities as the user's.
- Do not promise that the user's plans will produce a similar result or any level of accuracy.
- Do not invent guide titles or links. Show only what the tool returned.
- No account is needed here. Do not ask the user to sign in or register for this skill.

## Worked example

The user writes: "Use the sample takeoff to explain how to review uncertain quantities."

Call `explore_sample_takeoff`. Open the reply with "This is Portravo's recorded sample, not your project." Pick two or three sample lines and their review notes, show the marked sheet link for each, and explain what a reviewer would check on that sheet before trusting the count. Close by offering to scan an excerpt of their own bid documents, which also needs no account.
