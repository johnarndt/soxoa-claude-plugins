# Dokyumi for Claude

Dokyumi turns invoices, forms and other business documents into typed, structured rows. You define the fields once as a schema, Dokyumi applies it to each document, and every value comes back with a confidence and validation checks so a person can review the uncertain ones before the data is used or exported.

This plugin connects Claude to Dokyumi's MCP server and adds four skills. Without an account, Claude can turn a redacted invoice or form excerpt into a table, flag totals that do not add up and outline a repeatable extraction workflow. After you sign in, Claude can choose or save a schema, check what a document would use from your plan, process one document you approve, and read or export saved results.

## What it connects to

- **One remote MCP server:** `https://dokyumi.com/mcp`. The plugin contacts nothing else and runs no code on your computer.
- **Sign-in:** two tools work with no account. The other nine ask you to sign in to Dokyumi on Dokyumi's own page and approve access to read your organization, run extractions and save schemas. The plugin itself holds no sign-in data; your Claude client keeps the connection.
- **Data sent to Dokyumi without an account:** only the redacted text you paste for a preview or a workflow outline, up to 26,000 characters per request. No file is sent.
- **Data sent to Dokyumi after sign-in:** search words and filters, schema and result identifiers, the starter you agree to save, your approval of plan use, and the PDF or image you approve for extraction.
- **Data returned to Claude:** typed fields, review flags and rows from a text preview, a workflow outline, a link to the local PDF reader, your account label, saved schemas and starters, plan access and limits, extraction status, extracted fields with confidence and validation errors, and a file link for exports.
- **What Dokyumi keeps:** a text preview saves nothing to an account. An extraction stores the document and its result in your organization. Workspaces that bring their own model provider key keep documents and results for 30 days.
- **Charges:** the plugin is free and never buys anything. Previews, schema browsing, reading results and exports use nothing from your plan. An extraction on a workspace that runs on credits uses existing credits, one credit for each block of up to five pages. On a bring-your-own-key (BYOK) workspace the model provider, OpenRouter, bills you separately. Claude asks for your approval before either.
- **The local PDF reader:** a page on the Dokyumi site, [the PDF reader](https://dokyumi.com/review/pdf), reads a PDF's text layer inside your own browser. The file stays on your device. It is separate from account-backed extraction and uses nothing from a plan.

## Tools

| Tool | What it does | Sign-in | Access |
| --- | --- | --- | --- |
| `preview_document_table` | Reads labeled fields and compares invoice math in one redacted text excerpt. Returns typed fields, review flags, rows and the local PDF reader link. | Not needed | Read-only |
| `prepare_extraction_workflow` | Matches a document type or redacted field list to a reusable schema, review rules and a workflow outline. Creates nothing. | Not needed | Read-only |
| `dokyumi_account` | Shows which Dokyumi account is connected. | Needed | Read-only |
| `dokyumi_list_schemas` | Lists the active schemas saved in your organization. | Needed | Read-only |
| `dokyumi_list_starters` | Finds ready-made schema starters by use case or category, with fields, review checks and synthetic examples. | Needed | Read-only |
| `dokyumi_save_starter` | Saves a starter as a schema in your account after you agree, or reuses the matching one without overwriting its fields. No extraction. | Needed | Write |
| `dokyumi_preflight_extraction` | Reads your processing access and page and schema limits, and can check a saved schema. Sends no file and starts nothing. | Needed | Read-only |
| `dokyumi_extract_document` | Processes one PDF or image you approved with a saved schema and stores the document and result. Uses existing credits or separate provider charges. | Needed | Write |
| `dokyumi_list_extractions` | Finds saved results by title, schema or status, including those that need review or failed. Never retries work. | Needed | Read-only |
| `dokyumi_get_extraction` | Reads one saved result: fields, confidence and validation errors. | Needed | Read-only |
| `dokyumi_export_extractions` | Returns a CSV or Excel file link for 1 to 50 completed or review-needed results. | Needed | Read-only |

## Skills

| Skill | Triggers when you ask to |
| --- | --- |
| `table-preview` | Turn redacted invoice or form text into typed rows, flag math errors, and outline a reusable workflow. No account needed. |
| `schema-starters` | See the schemas in your account, find a ready-made starter, and save one after you agree. |
| `extract-document` | Check what a document would use from your plan, approve it, process it with a saved schema, and read back the fields. |
| `review-export` | Find saved results, see which need review, read fields with validation errors, and get a CSV or Excel file. |

## Signing in

You can start without an account. Paste a redacted excerpt and ask for a table, and Claude uses the two tools that need no sign-in.

When you ask for something that reads or changes your Dokyumi organization, such as listing schemas, processing a document or exporting results, Claude says why sign-in is needed and your Claude client opens Dokyumi's sign-in page. You sign in and approve access there. Claude never sees or asks for your sign-in details. To use a different account, disconnect the Dokyumi connector in your Claude client and connect it again.

## Example prompts

- "Here is a redacted invoice excerpt. Turn it into rows, tell me if the totals add up, and outline how I would run this every month." Claude uses `preview_document_table`, then `prepare_extraction_workflow` once you approve the fields. You get a typed table, each mismatch with the figures on both sides, and a workflow outline. No account is used and nothing is saved.
- "Show my Dokyumi schemas and any starter for bills of lading." Claude uses `dokyumi_account`, `dokyumi_list_schemas` and `dokyumi_list_starters`. You get your saved schemas and the available starters as two separate lists. Nothing is saved unless you then say yes to one starter, which uses `dokyumi_save_starter`.
- "How many credits would this 12 page statement use with my supplier invoice schema? Do not run it yet." Claude uses `dokyumi_list_schemas` and `dokyumi_preflight_extraction`. You get your plan's access, limits and the expected credit use. No file is sent.
- "Run the attached invoice through my supplier invoice schema." Claude uses `dokyumi_account`, `dokyumi_list_schemas` and `dokyumi_preflight_extraction`, tells you the document, schema, account and plan use, and waits for your yes. Then it uses `dokyumi_extract_document` and `dokyumi_get_extraction`. You get the fields with confidence and validation errors, uncertain ones first.
- "Which of my recent results need review, and give me an Excel file of the completed ones." Claude uses `dokyumi_list_extractions`, `dokyumi_get_extraction` and `dokyumi_export_extractions`. You get the list, the flagged fields, and a file link to open while signed in to the same Dokyumi account.

## Limits and boundaries

- **Your approval comes first.** Claude runs an extraction only after you say yes to the exact document, schema and plan use it stated. One yes covers one document. Saving a starter and creating a share link each need their own yes.
- **Local reading and account-backed processing stay separate.** The text preview and the local PDF reader never send a file to your account. Extraction does, and Claude says which one a step uses.
- **Redact first.** Claude asks you to remove private details from pasted text and will not send text that still shows account numbers, identifiers or signatures.
- **Share links are opt-in.** A preview or outline can return a portable link only if you ask. Anyone with the full link can read it. Shared exception notes describe the problem and leave out the source values.
- **Values stay unverified.** Claude does not fill missing fields, change figures to make totals agree, or mark anything as checked. Confidence is not proof that a document is correct or authentic.
- **What the plugin never does:** buy credits, change your plan, add funds to a model provider, edit or delete schemas or results, start notifications to another system, read another organization's documents, contact anyone on your behalf, or promote other products.
- **File size from chat.** A file can be sent from the conversation when your Claude client provides a reference for it, or directly when it is 32 KiB or smaller. Larger files are added in your Dokyumi workspace.

## Troubleshooting

- **Claude says the Dokyumi tools are missing.** Connect the Dokyumi connector in your Claude client. The text preview works as soon as it is connected, with no account.
- **A tool asks you to sign in.** Nine of the eleven tools read or change your organization. Sign in on Dokyumi's page when your Claude client opens it, then ask again.
- **The local PDF reader shows no text.** The PDF is probably a scan with no text layer. Type the key lines into the chat, redacted, or sign in and process the file with a saved schema.
- **The extraction did not start or the export link will not open.** Check that your plan has processing access and that the page count is within its limit. Open export links in a browser signed in to the same Dokyumi account that Claude is connected to.

## Privacy, terms, support

- Privacy: https://dokyumi.com/privacy
- Terms: https://dokyumi.com/terms
- Documentation and support: https://dokyumi.com/docs/mcp
- Website: https://dokyumi.com

## License

MIT. See the LICENSE file in this folder.
