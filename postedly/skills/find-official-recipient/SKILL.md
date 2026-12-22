---
name: find-official-recipient
description: Use when the user needs the official fax number or mailing address of a government office or similar body before sending through Postedly, for example "where do I fax Form 2848", "what is the IRS fax number for an SS-4", "address for a Social Security records request", "where do I mail a complaint to my state insurance department", or "fax this to the right USCIS office". Looks the recipient up in Postedly's directory of published official sources and passes the entry to a quote.
---

# Find an official recipient

Look up where a common filing or request goes, using `postedly_directory`. Every entry is copied from the organization's own published document, which the result names and links, and is served only while that document is unchanged since Postedly confirmed it. The lookup creates no quote, order or payment.

Do not use this skill when:
- The recipient is a private person or business. Ask the user for the address or fax number.
- The user wants advice on which form to file or whether a filing is valid. That is not something Postedly answers.
- The user wants an address from a saved contact. Use saved-contacts.

If the Postedly tools are not available: Ask them to connect the Postedly connector in their Claude client and sign in when asked. Do not give a fax number or address from memory.

This tool needs sign-in on this connector. It reads no account data.

## Gather from the user

| Need | Maps to | Rules |
| --- | --- | --- |
| What they are sending or asking for | `query` | A few words, for example "IRS power of attorney" |
| A form number, if there is one | `form` | For example "SS-4" or "2848" |
| Where they live or file from | `state` | Two-letter US state or territory code, or XX for outside the United States. Ask; do not guess |
| A topic from an earlier result | `topic` | Only to read one topic again |

## Workflow

1. **Search.** Call `postedly_directory` with `query` or `form`, and `state` when the destination depends on where the user lives or files.
2. **Pick with the user.** Show the entries that apply, taken from `forPlace` when a state was given. If more than one fits, ask which; do not choose for them.
3. **Show the source.** Give the entry's fax number or address, the name of the official document it comes from and the link the tool returns.
4. **Handle a stopped entry.** An entry whose status is stopped has no number or address. Give the official document only and say Postedly is not serving a destination for it right now.
5. **Use it in a quote.** In the fax or letter skill, pass the entry id as `directoryEntryId` to `postedly_quote` and leave `recipient` out. Postedly fills in the official destination and records the source document in the quote. This works for fax, letter and certified mail.
6. **Read the quote back.** Show the recipient exactly as quoted and let the user confirm it is the office they meant before giving the review link.

## Reading the output

- Each entry has an id, the task it covers, a fax number or address, and the official document it was copied from.
- `forPlace` lists the entries that apply to the state given.
- A missing entry means the directory does not cover that task. Say so and ask the user for the destination from the organization's own instructions.

Answer template:

```
Official recipient for <task>
Send to: <fax number or mailing address>
Applies to: <state or "all states">
Source: <official document name>, <link the tool returned>
Check that this matches your form's own instructions. Nothing has been quoted or sent.
```

## Guardrails

- Never give an official fax number or address from memory, and never alter one the directory returned.
- The directory says where a document goes. It does not say the user's filing is complete, timely or correct.
- Do not pass both `directoryEntryId` and `recipient` in one quote.
- A lookup is not a send. The quote, the proof review and the user's own approval and payment on Postedly's page still follow.

## Worked example

The user says: "Where do I fax Form 2848? I'm in Ohio." Call `postedly_directory` with `form` "2848" and `state` "OH". The result's `forPlace` holds one entry for Ohio filers with a fax number and names the IRS instructions it was copied from. Show the number, the document name and the link, and ask whether to prepare the fax. If the user says yes and has the signed form as a PDF, continue in the fax skill and pass that entry id as `directoryEntryId` to `postedly_quote` with no `recipient`, then read the quoted recipient back before the review link.
