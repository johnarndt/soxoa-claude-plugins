---
name: schema-starters
description: Use when the user wants to see, choose or save an extraction schema in their Dokyumi account, for example "show my Dokyumi schemas", "which account is connected", "is there a starter for purchase orders", "find a ready-made schema for bills of lading", "save that invoice starter to my account", or "which schema should I use for these receipts". Lists the schemas saved in the connected organization, finds ready-made starters by use case or category, and saves one starter only after the user agrees.
---

# Choose or save a schema

A schema is the list of fields Dokyumi pulls from a kind of document, with their types and review checks. This skill uses four tools, all of which need sign-in: `dokyumi_account` shows which account is connected, `dokyumi_list_schemas` lists the schemas saved in that organization, `dokyumi_list_starters` finds ready-made starters, and `dokyumi_save_starter` saves one starter as a schema.

Looking at schemas and starters reads nothing from a document and uses no extraction allowance. Saving a starter changes the account, so it needs the user's yes first.

## When not to use this skill

- The user has no account and wants a schema proposed from pasted text: use `table-preview`. It needs no sign-in.
- The user wants a document processed: use `extract-document` once a schema is chosen.
- The user wants saved results or a spreadsheet: use `review-export`.
- The user wants to edit, rename, replace or remove a saved schema. This connection cannot do that. Point them to the schema page in their Dokyumi workspace.

## If the Dokyumi tools are not available

Ask them to connect the Dokyumi connector in their Claude client and sign in when asked. These four tools need a Dokyumi account. If the user has no account and only wants an idea of the fields, offer the `table-preview` skill, which works without one.

## Inputs to gather

Ask only for what is missing. Never invent a value.

| Ask the user for | Tool argument | Rules |
| --- | --- | --- |
| The kind of document and the fields they need | `query` on `dokyumi_list_starters` | Optional. Up to 100 characters. Use their own words. |
| An industry area, if they name one | `category` on `dokyumi_list_starters` | Optional. Must be one of the categories the tool lists, such as Finance, Logistics, Lending, Insurance, Procurement, Tax or Legal, written exactly as the tool gives it. |
| How many to show | `limit` and `offset` on `dokyumi_list_starters` | Optional. Up to 25 per page, 10 if left out. Use `offset` for the next page. |
| Which starter to save | `workflow_slug` on `dokyumi_save_starter` | Required. Use the exact value a starter result returned. Never guess one. |
| Their agreement to save | `confirm_create` on `dokyumi_save_starter` | Must be true, and only after a yes in this conversation to that exact starter. |

## Workflow

1. **Say why sign-in is needed.** These tools read the user's own organization, so Claude will ask them to sign in to Dokyumi if they have not yet.
2. **Confirm the account.** Call `dokyumi_account` and tell the user which account label is connected. If it is not the one they expected, stop and let them reconnect with the right account.
3. **List saved schemas.** Call `dokyumi_list_schemas`. Show each active schema with its fields in plain words. If one fits the user's document, recommend it and stop here.
4. **Search starters if nothing fits.** Call `dokyumi_list_starters` with the user's words as `query`, and `category` if they named one. Show the closest starters with their fields and review checks.
5. **Keep the two lists apart.** Label saved schemas as "in your account" and starters as "available to save". Sample values shown with a starter are synthetic. They are not the user's data and not proof the starter will read their document correctly.
6. **Ask before saving.** Name the starter and its fields and ask, for example: "Save the supplier invoice starter to your Dokyumi account as a schema? It adds one schema toward your plan's schema limit. No document is processed and no extraction allowance is used." Wait for a clear yes.
7. **Save.** Only after that yes, call `dokyumi_save_starter` with the starter's `workflow_slug` and `confirm_create` set to true.
8. **Read back what was saved.** Show the schema the tool returns. If a schema with the same identifier already existed, the tool reuses it and does not overwrite the fields already saved, so the result may differ from the starter. Say so.

If the user only wants to see their schemas or the starters, stop after step 3 or step 4 and save nothing.

## Reading the results

- `dokyumi_account`: the connected profile, with an account label and a stable opaque id. Use the label when you talk to the user.
- `dokyumi_list_schemas`: active schemas only. An empty list is a valid answer; say there are none yet.
- `dokyumi_list_starters`: starters with fields, review checks and clearly synthetic examples.
- `dokyumi_save_starter`: the created or reused schema. If the plan's schema limit is reached, or the account lacks permission to save schemas, the tool refuses. Report that as given and point the user to the schema page in Dokyumi. Do not try another starter to get around it.

## Output template

```
Connected account: <account label>

In your account:
- <schema title>: <fields in plain words>

Available to save:
- <starter title>: <fields in plain words>. Review checks: <checks>

Suggested: <schema or starter and why it fits>
Saved in this conversation: <schema title, or "nothing">
```

## Guardrails

- Never call `dokyumi_save_starter` without a yes from the user in this conversation to that exact starter. One yes covers one save.
- Never invent a schema, a field list or an identifier. Use only what the tools return.
- Never replace, overwrite or remove a schema to make room for another.
- Do not present starter sample values as extracted data.
- Choosing or saving a schema does not process a document. Extraction needs its own check and its own approval in `extract-document`.
- Only the signed-in organization is visible. Do not speculate about other organizations' schemas.
- Do not ask the user to create an account just to see what fields are possible. Offer `table-preview` for that.

## Worked example

All values are illustrative.

The user asks: "Do I already have a schema for supplier invoices? If not, find me one."

Explain that this reads their Dokyumi organization, so sign-in is needed. Call `dokyumi_account`, which shows the label Northwind Accounts. Call `dokyumi_list_schemas`, which returns one schema, Expense receipts, with merchant, date and total. That does not cover line items, so call `dokyumi_list_starters` with the query supplier invoice. It returns a Supplier invoice starter with invoice number, dates, supplier, line items, subtotal, tax and total, and a check that subtotal plus tax equals the total.

Present both lists under their labels and suggest the starter. Ask whether to save it, stating that it adds one schema toward the plan limit and processes nothing. The user says yes. Call `dokyumi_save_starter` with that starter's `workflow_slug` and `confirm_create` set to true, then read back the saved schema and offer `extract-document` as the next step.
