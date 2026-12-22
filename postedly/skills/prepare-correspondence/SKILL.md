---
name: prepare-correspondence
description: Use when the user has a goal but no finished document or chosen service yet, for example "draft a cancellation letter and compare ways to send it", "should I fax or mail this records request", "what does certified mail cost", "write a deposit request I can send later", or "how does Postedly approval work". Drafts editable wording with current base prices without an account, explains the proof and approval flow, and can save approved wording as a PDF once the user signs in.
---

# Prepare correspondence with Postedly

Start from a short goal and give the user something usable first: editable wording, the current base prices for the ways to send it, and a plain account of what happens before anything is sent. The first tool here, `postedly_draft_correspondence`, needs no account. Nothing in this skill approves, pays or sends.

Do not use this skill when:
- The user already has a finished PDF and has chosen fax, letter or certified mail. Use the fax or letter skill.
- The user wants a postcard or a handwritten card and already knows it. Use that skill.
- The user asks about an order they already placed. Use track-postedly-orders.
- The user wants a paper check mailed. Paper checks are not offered through this plugin. Say so and stop.

If the Postedly tools are not available: Ask them to connect the Postedly connector in their Claude client and sign in when asked. You can still write the wording yourself. Never claim a price, quote or order exists when no tool ran.

## Gather from the user

| Need | Maps to | Rules |
| --- | --- | --- |
| The goal in a sentence | `brief` | A generic goal only, at most 400 characters. Leave out names, addresses, account identifiers, health details and tax information |
| Tone or deadline, if they care | `brief` | Only what the user said. Do not add facts |
| Which way to send it | decided after the draft | Fax, letter or certified mail. Ask; do not pick a paid service silently |

Private details (names, addresses, account numbers) stay out of the `brief`. Leave blanks in the draft for the user to fill in.

## Workflow

1. **Draft without an account.** Call `postedly_draft_correspondence` with `brief` set to the generic goal. It covers a cancellation, deposit request, dispute, insurance appeal, records or IRS fax, or a handwritten card. It creates no document, quote, payment or send.
2. **Show the wording.** Give the user the full editable draft. Mark every blank they must fill in. Keep their facts and tone, and change wording only as they ask.
3. **Compare base prices.** List the base price the result gives for each way to send it. Say that a base price is before tax and is not the exact total; only a quote gives the exact total.
4. **Explain the flow.** Use the short version under "What to tell the user about approval".
5. **Stop here if they only wanted a draft.** A request to draft or edit never authorizes saving, quoting or sending.
6. **To go on, sign-in is needed.** Say why: quotes, saved documents and private review links belong to the user's own Postedly account. Claude asks for sign-in once; the user completes it on Postedly's page.
7. **Check what is open.** Call `postedly_services` with no arguments and use only a service whose `available` is true.
8. **Save the approved wording as a PDF, only on a yes.** Show the complete final wording, including the closing and the typed name, with no blanks left. Ask "Save this exact wording as a private PDF in your Postedly account?" On a yes, call `postedly_format_document` with `service` set to `letter`, `certified` or `fax`, `text` set to that exact wording (at most 8000 characters), and `confirmed` true. One yes covers one save.
9. **Continue in the matching skill.** Take the document ID the save returns to the quote step of the letter or fax skill. The quote shows the final proof; the saved layout is not the final proof.

For background reading, `find_postedly_guides` with `topic` set to "certified mail" or "handwritten Christmas card" returns Postedly's public guides. It needs sign-in on this connector and uses no account data.

## What to tell the user about approval

- A draft is wording only. A quote is an exact total, a recipient and a final proof. Neither one pays or sends.
- After a quote, Claude gives a private review link. On that Postedly page the user checks every page of the proof, the recipient and the total, then approves and pays there.
- Claude cannot approve or pay. Sign-in gives Claude access to the tools; it is not approval of any send.
- Nothing is sent until the user approves and pays on Postedly's page. A status check afterwards shows what was recorded.

## Reading the output

- Draft result: editable wording and current base prices for the services that fit the goal. Treat prices as starting points.
- Save result: a private document ID, with a page count and a preview that needs sign-in. Service page limits are checked at quote time.
- Guides result: titles and links to public guides. Give the link the tool returns.

Answer template after the draft:

```
Draft for <goal> (nothing saved, nothing sent)
<the editable wording, with blanks marked>
Ways to send it, base price before tax:
- Fax: <base price> USD
- Letter: <base price> USD
- Certified mail: <base price> USD
What happens next: you pick one, I prepare an exact quote and proof, and you approve and pay on Postedly's page.
Still needed from you: <blanks to fill in>
```

## Guardrails

- Never put real names, addresses, account numbers, health details or tax information in the `brief`.
- Never invent facts, dates, amounts or a signature. Leave a blank and ask.
- Never set `confirmed` true without a yes to that exact wording and service in this conversation.
- Do not say whether a letter or certified mail meets a legal notice requirement.
- Do not ask for sign-in before the user has the draft and prices.
- No paper checks, and no pointing to another way to get them.

## Worked example

The user says: "Cancel my gym membership at the end of this billing cycle. Draft a short letter and compare ways to send it." Call `postedly_draft_correspondence` with `brief` "Cancel a gym membership at the end of the current billing cycle, short and polite". Show the wording with blanks for the member name, membership number, gym address and date. List the base prices the result gives for fax, letter and certified mail, and note that certified mail adds tracking. Explain that a quote comes next, that the user checks the proof and total on Postedly's page, and that they approve and pay there. If the user then says "save it and send it certified", ask them to sign in, fill the blanks with them, read the final wording back, get a yes to save, call `postedly_format_document` with `service` `certified`, and continue in the letter skill.
