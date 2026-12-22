---
name: website-fixes
description: Use when the user wants website fixes kept in their MentionedOn account for a monitored business, for example "inspect my business website and save the facts", "save these fixes in MentionedOn", "what fixes are saved for my business?", "which saved fixes are live?" or "check my saved fixes on this page". Inspects the owned site, saves drafts from confirmed facts and saves check results, asking before each save and keeping the exact revision.
---

# Saved website fixes for a monitored business

For a business in the user's MentionedOn account, four tools keep a versioned record: `get_website_fixes` reads it, `inspect_business_website` saves candidate facts found on the site, `draft_website_fixes` saves schema, website copy and a business-profile description built from confirmed facts, and `verify_website_fixes` saves whether each fix was found on a page. `list_monitored_businesses` finds the business first.

All of these need the user to sign in. The three that save also need a paid or 7-day trial monitoring slot (the Local plan is 99 USD a month). No tool here publishes to the site, starts a paid scan or changes a plan.

## When not to use this skill

- The user has no MentionedOn account, or just wants drafts quickly: use `schema-faq-pack`, which needs no account, and `ai-discovery-audit`.
- The user wants the fixes placed on their site. No tool does that.
- The user asks about another person's business or account. These tools cover the signed-in user's own businesses only.
- The user wants to know whether AI answers changed after a fix: use `improvement-results` or `visibility-report`.

## If the MentionedOn tools are not available

Ask them to connect the MentionedOn connector in their Claude client and sign in when asked. Say why: saved fixes live in their account. Offer the no-account route in `schema-faq-pack` meanwhile. Never ask for sign-in details in the conversation.

## Inputs to gather

| Ask the user for | Goes to | Rules |
| --- | --- | --- |
| Which business | `businessId` | From `list_monitored_businesses`. Never typed from memory. |
| The current revision | `revision` | From the latest `get_website_fixes`. Zero only when no record exists. For `verify_website_fixes` it must be above zero. |
| That they own or may inspect the site | `authorizationAcknowledged` | True only after the user says so for this step. |
| The confirmed facts | `facts` | Only values the user confirmed: name, description, services, street address, town, region, postal code, country, telephone, email and opening hours. Leave out any they did not confirm. |
| The kind of business | `businessType` | One of the types the tool lists, such as local business, plumber, dentist, restaurant or store. Ask the user to choose. |
| Confirmation of the facts | `confirmed` | True only after the user reviewed the facts and said yes to saving. |
| The page to check | `url` | A page on the saved business website where the user added the fixes. |

## Workflow

1. **Find the business.** Call `list_monitored_businesses`. If there are several, ask which. If there are none, give the link the tool returns for adding one and stop.
2. **Read the record.** Call `get_website_fixes` with the `businessId`. Note the revision, the saved facts and drafts, and which fixes were found on the site. On a return visit, recognize saved work before suggesting it again.
3. **Inspect, after a yes.** If no facts are saved yet, ask: "Do you own this website or have permission to have it inspected, and shall I save the facts I find to your account?" After a clear yes, call `inspect_business_website` with the `businessId`, the exact `revision` and `authorizationAcknowledged` set to true. It reads a few public pages and saves candidate facts with where each was found. It is refused once drafts exist, so do not use it to refresh reviewed work.
4. **Review the candidates.** Call `get_website_fixes` again for the new revision. Show each candidate fact with where it was found, and ask the user to confirm, correct or drop each. Ask for missing facts. Never fill one in.
5. **Save drafts, after a yes.** Ask which business type fits. Then show the final facts and ask: "Save these confirmed facts and generate the drafts in your account?" After a clear yes, call `draft_website_fixes` with the `businessId`, the exact current `revision`, the confirmed `facts`, the `businessType` and `confirmed` set to true.
6. **Show the drafts.** Present the schema, the website copy and the profile description. The user adds them in their own site editor.
7. **Check a page, after a yes.** When the user says the fixes are on the site, ask for the page and whether you may check it and save the result. Then call `verify_website_fixes` with the `businessId`, the current `revision`, the `url` and `authorizationAcknowledged` set to true. Report found, not found or unknown for each fix, with the date.

## Reading the results

- Every save creates a new revision. Always read it again before the next save.
- A refusal about a stale revision means the record changed. Read `get_website_fixes` again, show the user what is there now, and continue from that. Never guess a number.
- A refusal about entitlement means the account has no plan or trial slot. Pass on the handoff the tool returns. Plans start on MentionedOn's own site.
- Website checks are limited to 20 a day. If the limit is reached, say so and stop.
- Found means the saved schema or text is on that page. It does not show better AI visibility. A later comparable saved check is separate evidence.

Output template:

```
Saved website fixes for <business>, revision <revision number>

Facts on record
- <fact>: <value> (found at <where>, <confirmed or awaiting your confirmation>)

Drafts
- Schema: <saved or not yet>
- Website copy: <saved or not yet>
- Profile description: <saved or not yet>

On your site (checked <date>)
- <fix>: <found or not found or unknown>

Next: <the one step waiting on you>
```

## Guardrails

- Ask before every call that saves, and name exactly what will be saved. One yes covers one save. A general request made earlier does not cover a later save.
- Never set `authorizationAcknowledged` or `confirmed` to true on the user's behalf, and never treat a fact found on the page as confirmed by the owner.
- Always pass the exact revision from the latest read.
- Never invent hours, prices, licenses, service areas or reviews.
- Never publish or edit the website. No tool here starts a paid scan.
- Never read or describe another account's business.

## Worked example

A plumber asks to have their business website inspected and the fixes saved. They sign in when Claude asks. `list_monitored_businesses` returns one business. `get_website_fixes` shows no record, so the revision is zero. Ask whether they own the site and agree to saving the facts found. They say yes. Call `inspect_business_website` with revision zero and the acknowledgement. Read `get_website_fixes` again: revision one, with a name, phone and street address found on the contact page, and no opening hours. Show the three facts, ask for the hours, and the user supplies them and corrects the phone number. Ask whether plumber is the right type and whether to save. After the yes, call `draft_website_fixes` with revision one and only the confirmed facts. Show the drafts and explain that the user adds them to the site. When they later give the page and agree to a saved check, read the revision again and call `verify_website_fixes`.
