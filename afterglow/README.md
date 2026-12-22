# Afterglow for Claude

Afterglow helps people going through a separation get practical things in order: the home, the money admin, the legal logistics and shared parenting. This plugin connects Claude to Afterglow's MCP server and adds three skills. Without any account, Claude can turn one worry into three manageable tasks for the week and organize your open questions into an agenda for a meeting with a mediator or attorney. If you have an Afterglow account and choose to connect it, Claude can also read your own checklists, point to the smallest unfinished step, and save a new status for one item after you confirm it.

Afterglow is practical preparation. It is never legal, financial, tax, medical or mental-health advice. Claude organizes questions for your professional and does not answer them. If you are in danger or in crisis, this plugin cannot help: contact your local emergency services or a crisis line.

## What it connects to

- **One remote MCP server:** https://api.withafterglow.com/mcp (Streamable HTTP). The plugin contacts nothing else and runs nothing on your computer.
- **Sign-in:** optional. Two tools work with no account. Three tools need you to sign in to your Afterglow account when Claude asks (OAuth 2.0 with PKCE). The permissions requested are: identify the account, read its email address and verification state, read checklists, and save checklist status.
- **Data sent to Afterglow:** for the two planning tools, a short text summary of the topic in general terms, written by Claude from what you said, with names and private details left out. For checklists, which of the four checklists to read, and for a change the item identifier and the new status.
- **Data returned to Claude:** three small tasks for the week; questions, records to locate and decisions to discuss for a meeting, with a printable blank handout; and, when signed in, the account email and verification state, your checklist items with their saved status, and a disclaimer. Coaching history, your story, notes and health information are not available through this connection.
- **Data kept:** a checklist status you confirm is saved in your Afterglow account and replaces the earlier status of that item. If you ask for a share link from a planning tool, the link carries a copy of that draft and anyone with the full link can read it. How Afterglow handles data is described in its privacy policy, linked below.
- **Charges:** no tool in this plugin makes a purchase or takes payment. Checklists follow the onboarding and plan of your own Afterglow account.

## Tools

| Tool | What it does | Sign-in | Read or write |
| --- | --- | --- | --- |
| `triage_separation_week` | Turns one practical worry about separation, money, housing or shared parenting into three small actions for this week. | Not needed | Read-only |
| `prepare_session_packet` | Organizes a concern into questions, records to locate and decisions to discuss with a professional, with a printable blank handout for facilitators. | Not needed | Read-only |
| `get_connected_profile` | Shows which Afterglow account is connected and whether its email is verified. | Needed | Read-only |
| `get_checklist` | Shows the items and saved progress in your legal, money, home or coparenting checklist. | Needed | Read-only |
| `set_checklist_status` | Saves done, to do or not applicable for one exact checklist item, replacing its earlier status. | Needed | Write, only after you confirm |

## Skills

| Skill | Use it when you want to |
| --- | --- |
| `plan-separation-week` | Pick three manageable tasks for this week from one worry, with no account. |
| `prepare-professional-meeting` | Organize questions, records to locate and decisions to discuss for a mediator or attorney, with no account. |
| `checklist-next-steps` | See your saved Afterglow checklist, find the smallest unfinished step, or change the status of one item you confirm. |

## Signing in

You do not need an account to start. Planning the week and preparing for a meeting work straight away.

Claude asks you to sign in only when you ask for something that belongs to an account: seeing which account is connected, reading a checklist, or saving a status. You sign in and approve the permissions on Afterglow's own page. Claude never sees or asks for your private sign-in details.

## Example prompts

- "I am newly separated and overwhelmed. Help me pick three manageable steps for this week." Claude calls `triage_separation_week` with a general summary and no account. Expected outcome: three small tasks, each with a first action, and a reminder that this is organizing and not advice.
- "Organize my open legal and money questions for a meeting with my attorney." Claude calls `prepare_session_packet` with general topics and no account. Expected outcome: a private agenda with questions to ask, records to locate and decisions to discuss. The questions are left for the attorney to answer.
- "Pick three steps for my move this week, then turn what is left into questions for my mediator." Claude calls `triage_separation_week` and then `prepare_session_packet`, both without an account. Expected outcome: a short weekly plan followed by a meeting agenda.
- "Review my Afterglow checklist and find the smallest practical step I can finish today." Claude asks which checklist, you sign in, and Claude calls `get_checklist`. Expected outcome: what is done, what is left, one suggested next step and the checklist disclaimer.
- "Mark the item about gathering household bills as done." Claude calls `get_checklist`, names the exact item and the new status, waits for your yes, then calls `set_checklist_status`. Expected outcome: the saved status as Afterglow returns it.
- "Which Afterglow account is connected?" Claude calls `get_connected_profile`. Expected outcome: the connected account and whether its email is verified.

## Limits and boundaries

- Practical preparation only. Claude does not give legal, financial, tax, medical or mental-health advice, calculate support, assess a parent or recommend a custody arrangement. It writes such questions down for your professional.
- General terms only. Claude keeps names, addresses, children's details, account numbers, documents, private coaching content and case specifics out of what it sends, and asks you to describe topics generally.
- The account is optional. Claude does not ask you to create or connect one for the two planning tools.
- Every checklist change needs your yes. Claude reads the checklist, names the exact item and the new status, and waits. One yes covers one item. Claude never changes a guessed item.
- Share links are off unless you ask. Before creating one, Claude tells you that anyone with the full link can read it.
- Claude sends nothing to anyone. It does not contact your mediator, attorney, former partner or anyone else, and it creates no reminders or calendar entries.
- This connection cannot read coaching history, your story, notes or another person's checklist.
- If you describe being in danger or in crisis, Claude says plainly that this plugin cannot help with that and that you should contact local emergency services or a crisis line.

## Troubleshooting

- Claude says the Afterglow tools are missing: connect the Afterglow connector in your Claude client, then ask again.
- A checklist request asks you to sign in: that is expected. Checklists belong to an account. Planning the week and preparing for a meeting keep working without it.
- Sign-in stopped working after it worked before: disconnect the Afterglow connector, connect it again, and sign in afresh.
- A checklist looks shorter than you expect, or says a step is needed first: the list follows the onboarding and plan of your Afterglow account. Finish that step in Afterglow, then ask again.

## Privacy, terms, support

- Website: https://withafterglow.com
- Privacy policy: https://withafterglow.com/privacy
- Terms of service: https://withafterglow.com/terms
- Support: https://withafterglow.com/support
- Connection guide: https://api.withafterglow.com/developers

## License

MIT. See the LICENSE file in this folder. Copyright (c) 2026 Soxoa LLC.
