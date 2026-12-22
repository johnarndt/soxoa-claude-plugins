---
name: schema-faq-pack
description: Use when the user wants schema markup, FAQ copy or service copy drafted from their own business facts, or wants a public page checked after adding that copy, without a MentionedOn account, for example "generate JSON-LD and FAQ copy from my business facts", "draft schema markup for my WordPress site", "write FAQs for my services page from these facts" or "check whether the fixes we added are visible on the page". Drafts a pack from five facts the owner confirms and rechecks the page against those exact facts.
---

# Draft a schema and FAQ pack, then recheck the page

Two tools, no account. `generate_verified_schema_faq_pack` prepares schema markup, visible FAQs and service copy for the user's site builder from five public facts the owner confirms. `verify_live_website_fixes` later reads the public page and reports, fact by fact, whether those exact confirmed values are visible in the text and in the structured data.

Nothing is published. The user adds the drafts to their own site. A matched fact shows the page carries it. It does not show that any assistant now mentions or cites the business.

## When not to use this skill

- The user has not looked at the page yet and wants to know what is missing: start with `ai-discovery-audit`.
- The user wants the facts and drafts saved in their MentionedOn account for a monitored business: use `website-fixes`.
- The user wants the copy placed on the site for them. No tool here can do that. Give them the drafts and the steps for their site builder.
- The user asks for invented awards, reviews, ratings or prices. Decline and ask for facts they can stand behind.
- The site runs on something other than the four supported site builders. Say so. You may still draft plain FAQ copy yourself, labelled as your own draft and not a MentionedOn pack.

## If the MentionedOn tools are not available

Ask them to connect the MentionedOn connector in their Claude client. These tools need no sign-in. Without them you can collect and tidy the facts, but do not present markup as a MentionedOn pack or claim a page was checked.

## Inputs to gather

Collect everything in one editable draft and show the gaps. Each text value is 2 to 250 characters and may not contain angle brackets.

| Ask the user for | Goes to | Rules |
| --- | --- | --- |
| The public page the pack is for | `website_url` | Required. Public HTTPS. Use the same page again for the recheck. |
| Business name as customers know it | `business_name` | Required. |
| Services offered | `services` | Required. Real services only. |
| Area served | `service_area` | Required. Towns or region really served. |
| Supporting proof | `proof` | Required. A license, qualification or verifiable review evidence, in plain words. |
| How pricing works | `pricing` | Required. As the owner states it. Do not turn "by estimate" into a figure. |
| What sets the business apart | `differentiator` | Required. A claim the owner can support. |
| Site builder | `cms` | Required. WordPress, Webflow, Shopify or Next, passed exactly as the tool lists it. |
| The owner's confirmation | `confirmed` | Must be true, and only after the yes in step 3. |

## Workflow

1. **Gather the facts.** Reuse anything an audit in this conversation already found on the page, marked as "seen on the page, please confirm". Ask for the rest. Leave unknowns blank and visible. Never fill one in.
2. **Check they are public facts.** No private details, no customer names, nothing the owner would not put on the site.
3. **Ask for confirmation of the exact values.** Show the full list and ask: "Are these facts all true, and are you the owner or acting for the owner in confirming they can be published?" Wait for a clear yes. A general "go ahead" from earlier, or the fact that a value appeared on the page, is not confirmation. If the user changes a value, show the list again.
4. **Generate.** Call `generate_verified_schema_faq_pack` with the page address, the confirmed values, the `cms` and `confirmed` set to true.
5. **Return the drafts separately:** the schema markup, the visible FAQs, the service copy, and the steps for their site builder. Say plainly that nothing has been added to the site and that the tool does not independently certify the claims.
6. **Keep the confirmed values.** The recheck needs exactly the same ones. Repeat them at the end of your answer so they stay in the conversation.
7. **Recheck when the user says the copy is live.** Call `verify_live_website_fixes` with the same page address, the same confirmed values and the same `cms`. If this is a new conversation, or any value has changed, show the values and get a fresh yes first.
8. **Report each fact** as matched, missing or could not be checked, for visible text and for structured data. For anything missing, say what to look at in the site editor.

## Reading the results

- The pack is a draft built only from the values sent. It is as accurate as those values.
- The recheck reads the HTML the server sends and does not run page code. Copy that only appears once the page has loaded in a browser may show as missing. Say this when a user insists the copy is there.
- A fetched page says nothing about whether crawlers have indexed it. Do not infer that.
- A match is an exact-value check. If the owner reworded a fact on the site, it can show as missing even though the meaning is the same.

Output template for the pack:

```
Draft pack for <business name> (<site builder>), built only from the facts you confirmed. Nothing has been published.

Schema markup
<markup the tool returns>

Visible FAQs
<questions and answers the tool returns>

Service copy
<copy the tool returns>

How to add it in <site builder>
<steps the tool returns>

Facts used (keep these for the recheck): <the confirmed values>
```

Output template for the recheck:

```
Recheck of <page> on <date>
Visible text: <fact>, <matched or missing or not checkable>
Structured data: <fact>, <matched or missing or not checkable>
Still to fix: <items>
This shows what the page carries. It does not show what any assistant says.
```

## Guardrails

- Never set `confirmed` to true without the owner's yes to these exact values in this conversation. Never infer confirmation.
- Never invent or improve a fact: no awards, ratings, review counts, addresses, years in business or prices the user did not give.
- Never publish, and never say the copy is live because a pack was generated.
- Do not promise mentions, citations or rankings from adding the pack.
- Do not ask the user to sign in for this skill.

## Worked example

After an audit, the owner of a roofing company asks for schema and FAQs for their WordPress site. They give: Rivera Roofing, roof repair and replacement, Fresno and Clovis, a state contractor license, free written estimates, and same-week repairs. Show the six values with the page address and ask whether all are true and may be published. They say yes. Call `generate_verified_schema_faq_pack` with those values, WordPress as `cms` and `confirmed` set to true. Return the markup, the FAQs, the service copy and the WordPress steps as four separate parts, and repeat the facts used.

A week later in the same conversation they say the home page is updated. Call `verify_live_website_fixes` with the same values. Suppose every visible fact matches, and the structured data matches for name, services and area but the license is missing. Report that, suggest they check the markup block was saved in full, and remind them this confirms the page, not AI answers.
