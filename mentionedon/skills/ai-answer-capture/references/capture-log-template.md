# Capture log template

Give this to the user as a spreadsheet or a table. The columns match what `summarize_scan_evidence` accepts, so rows convert directly.

## Header block, at the top of the log

```
Business: <business>            Variants counted as a mention: <variants>
Own domain: <domain>            Profiles counted as business citations: <profile pages>
Prompt list frozen on: <date>
Assistants and labels: <labels, written the same way every session>
Account state: <signed out, or signed in with memory off>
Location: <city or "not shown">
Next session: <date>
```

## Columns

| Column | Goes to | Notes |
| --- | --- | --- |
| Assistant label | `sourceLabel` | Same wording every session. |
| Capture method | `surfaceType` | One of the four values the tool lists. |
| Prompt | `prompt` | Exact text. |
| Date and time | `observedAt` | Full ISO 8601 with Z or an offset. |
| Status | `status` | Completed, error or skipped. |
| Named | `businessMentioned` | True or false, completed rows only. |
| Own links cited | `businessCitationUrls` | At most 10, completed rows only. |
| Place in list | `position` | Blank when not a list. |
| Tone | `sentiment` | Blank when not judged. |
| Reason | `reason` | Error or skipped rows only. |
| Notes | not sent | For the user only, for example "listed under other options". |

## Example rows, in words

- ChatGPT app, consumer app capture, "best family dentist in Boise", 18 October 2026 at 10:05 Mountain time, completed, named, the practice's own home page cited, place three, positive.
- Perplexity web, search AI capture, same prompt, four minutes later, completed, not named, no links, note that six other dentists were named.
- Gemini app, consumer app capture, same prompt, skipped, reason: sign-in required on this device.

## Converting rows for the tool

- A completed row sends the label, method, prompt, time, status and whether the business was named, plus the links, place and tone only when filled in.
- An error or skipped row sends only the label, method, prompt, time, status and reason. Any extra detail makes the call fail.
- Leave the notes column out.
- Check every time has a zone.
