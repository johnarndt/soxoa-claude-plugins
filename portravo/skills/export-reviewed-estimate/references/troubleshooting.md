# Export troubleshooting

| Situation | What happened | What to do |
| --- | --- | --- |
| The user says the link does not work | File links expire after about five minutes. | Call `export_reviewed_estimate` again with the same `project_id` and give the new link. |
| The link stopped working right after the user disconnected Portravo | Disconnecting ends export links. | Ask the user to reconnect, then request a new link. |
| The project is `priced` but the export says review is required | A line was changed after pricing, so the estimate went back to review, or some lines are still open. | Call `get_review_queue`, show what is open, and offer to walk it and price again. |
| `reviewRequired` is false but the export says review is required | No line is pending, but an assembly, an allowance or pricing is not finished. `reviewRequired` only tracks pending lines. | Say the lines are reviewed but the estimate still needs mapping or pricing, and offer the price-reviewed-estimate skill. |
| The project is not found | The id is wrong or the project is in another Portravo account. | Call `list_projects` and let the user choose. If it is missing, they may be signed in with a different account. |
| The sign-in has expired | The connection ended or was revoked. | Ask the user to reconnect and sign in, then retry. |
| Several projects share one project name | The request is ambiguous. | List them with status and last update and ask which one. Only priced or final projects can export. |
| The user wants a CSV | The workbook is XLSX. | Use the accounting-export skill for a QuickBooks, JobTread or generic CSV. |
| There is no marked plans link | The plan set could not be marked up. | Quote the reason the tool gave in `markedPlansNote`. The workbook still lists each line's sheet and region. |
| The user asks Claude to open the workbook and summarize it | The link points to Portravo. Claude has not read the file. | Offer a review-takeoff summary of the reviewed lines instead. Do not describe workbook contents you have not seen. |

## Readiness pre-check

Export is likely to succeed when all of these are true:

- the project is `priced` or `final`
- `get_review_queue` returns no lines and its next step is to export
- every kept line has an assembly or an allowance

Even then, the export call is the final word. If it says review is required, trust it.
