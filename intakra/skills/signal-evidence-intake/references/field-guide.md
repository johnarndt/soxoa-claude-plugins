# Field guide: writing Intakra evidence

All limits below come from the live tools. Both Intakra tools (`score_buying_signal_evidence` and `prepare_why_now_review`) take the same input. Unknown fields are rejected, so send only these.

## Top level

| Field | Required | Type and limits |
|---|---|---|
| The `name` inside `account` | yes | text, 1 to 200 characters |
| The `offer` inside `vendor` | yes | text, 1 to 1000 characters |
| The `idealCustomerProfile` inside `vendor` | yes | text, 1 to 1000 characters |
| `fitCriteria` | yes | a list of 1 to 8 entries |
| `signals` | yes | a list of 1 to 10 entries |
| `asOfDate` | no | written as `YYYY-MM-DD`; defaults to the current California date |

## Each entry in the fit criteria list

| Field | Required | Rule |
|---|---|---|
| `criterion` | yes | 1 to 240 characters. One trait, phrased as a test: "Fleet of 50 to 500 trucks" |
| `assessment` | yes | `match`, `mismatch`, or `unknown` |
| `evidence` | yes | 1 to 600 characters. The fact behind the assessment. For `unknown`, say what is missing |
| `sourceUrl` | no | up to 2048 characters, secure (TLS) web links with no sign-in details only. Not opened or verified |

## Each entry in the signals list

| Field | Required | Rule |
|---|---|---|
| `kind` | yes | one of the allowed values, see below |
| `evidence` | yes | 1 to 600 characters. The observed event, stated plainly |
| `observedAt` | no | written as `YYYY-MM-DD`. Missing or stale dates reduce the signal's weight |
| `sourceUrl` | no | up to 2048 characters, secure (TLS) web links with no sign-in details only. A link that is not secure is rejected |
| `relevanceToOffer` | yes | 1 to 600 characters. Specific and hedged: why it may matter for this offer |
| `confidence` | yes | `high`, `medium`, `low`. The user's confidence in the observation, not verification |

## Choosing the kind

| Event in the user's material | Kind |
|---|---|
| New executive, team lead, or owner; departure of one | `leadership_change` |
| Job posts, a hiring push, a new team being built | `hiring` |
| Funding round, debt facility, acquisition by an investor | `funding` |
| New product, service line, or major feature released | `product_launch` |
| New office, location, market, region, or facility | `expansion` |
| Switching, adopting, or retiring a system or vendor | `technology_change` |
| New partner, reseller, integration, or alliance | `partnership` |
| New rule, deadline, audit, license, or compliance event | `regulatory_event` |
| Anything else that is a concrete, observable event | `other` |

If an item is not an event at all (for example "they seem frustrated" or "they probably have budget"), it is not a signal. Leave it out and mention it under "Left out".

## Writing the relevance text

Good, hedged, specific:
- "A new operations leader may review dispatch and routing tools in the first months."
- "The new state rule could prompt a review of intake forms, which this offer replaces."

Rejected or weak:
- "They have budget and are ready to buy." The server excludes the signal and adds an unsupported claims entry ("contains an unsupported budget, authority, or buying-intent assertion").
- "Growth." Too vague to explain the link to the offer.

## Dates

- Use the date the material states for the event, not the date the user read it.
- If only a month is known, ask the user. Do not pick a day on their behalf. If they cannot say, leave `observedAt` out.
- Pass `asOfDate` when the user wants a reproducible result (for example re-running a review later). Otherwise leave it out.

## What to keep out

- People's personal data (home addresses, personal emails, phone numbers, health or family details).
- Private CRM notes, deal sizes, pricing quotes, internal forecasts, anything marked confidential.
- Sign-in details, signed or single-use links, sign-in pages.
