# Signal checklist

How to observe each of the ten values of `signal` for `analyze_discovery_readiness`, and how to choose a `status`. Every present, partial or missing status needs a short `evidence` note, 3 to 500 characters, saying where you looked and what you saw. If you did not look, the status is unknown.

Good evidence notes are specific and checkable.

- Good: "Home page main heading says Rivera Roofing; the page title says Home; the footer says Rivera Roofing LLC."
- Weak: "Branding looks fine." It cannot be checked.
- Not allowed: anything you did not observe and the user did not tell you.

When the user told you a fact you could not see yourself, say so in the note, for example "Per owner: business profile claimed, same phone as the site."

The weights below are the ones the tool reported when this checklist was written. The tool's own result always wins.

## `business_identity`: canonical business identity (weight 12)

Look at the page title, the main heading, the name in the header and footer, the name in any structured data, and the name on profiles the user controls.

- Present: one name used consistently across those places.
- Partial: the name varies in a way that matters (an old or different trading name), or the page title is generic.
- Missing: no clear business name in text, for example a logo image only.

## `service_location`: service and location specificity (weight 14)

Look at the home page, service pages and any service-area or location pages.

- Present: the page says in plain text what the business does and where.
- Partial: services named but no place, a place named only in the footer, or only part of the area named.
- Missing: neither the services nor the place can be read from the page.

## `page_description`: descriptive page copy (weight 10)

Look at the first screen of text on the home page and the about page.

- Present: a self-contained factual description (who, what, for whom, where) that makes sense without the images.
- Partial: some facts, mostly slogans.
- Missing: slogans or images only.

## `contact_details`: accessible contact details (weight 8)

Look at the header, the footer and the contact page.

- Present: phone, email or form, and an address or service area as real text, matching what the user says their profiles show.
- Partial: contact details only inside an image, only behind a form, or different from the profiles.
- Missing: no way to contact the business on the page.

## `structured_data`: structured business data (weight 14)

Look at the structured data blocks in the page source, or a structured data test result the user pastes.

- Present: an organization or local business type, or a more specific one, with a name, address of the site, and contact or location facts that match the visible page.
- Partial: structured data exists but is the wrong type, lacks core facts or disagrees with the visible page.
- Missing: none in the page source.
- Unknown: you only saw the rendered text, or the site may add structured data after the page loads and you could not see that. Say which in the note.

## `corroborating_profiles`: corroborating authoritative profiles (weight 10)

Look at profiles the user controls or that are authoritative for their category, such as map listings, review sites, a licensing board lookup or trade associations. Ask the user which they have. Do not go looking for them unless the user asks.

- Present: several authoritative profiles exist and their name, phone, address and services agree with the site.
- Partial: profiles exist but facts conflict.
- Missing: the user confirms there are none.

## `crawlability`: crawlability and indexability (weight 12)

Look at the robots rules, any no-index instruction the user can show, the canonical address, and whether the page text is present without running page code.

- Present: the page answers normally, is not blocked for crawlers, carries no no-index instruction, and its main text is in the HTML.
- Partial: some crawlers blocked by name, key pages built only in the browser, or a canonical address pointing elsewhere.
- Missing: the whole site blocked, key pages marked no-index, or content only behind a sign-in.
- Blocking particular AI crawlers can be a deliberate business choice. Record it and do not judge it.

## `buyer_faq`: buyer-question coverage (weight 8)

Look at FAQ pages or sections and service pages.

- Present: direct answers to real buyer questions (cost, timing, area, licensing, warranty), specific to this business.
- Partial: a few generic answers, or answers you could not open.
- Missing: no question and answer content.

## `first_party_evidence`: first-party evidence (weight 8)

Look at qualifications, license numbers, insurance, policies, dated case studies and named team members.

- Present: material claims are backed by checkable details on the site.
- Partial: some claims backed, others not.
- Missing: claims with no support, or no claims at all.

## `machine_summary`: machine-readable summary (weight 4)

Look for a short plain-text summary for machines at the root of the site, or a simple facts page with services, area, hours and how pricing works.

- Present: a concise, current summary exists and agrees with the site.
- Partial: it exists but is thin or out of date.
- Missing: none found.
- This carries the smallest weight. Do not oversell it.

## Common mistakes

- Marking a signal missing because you did not check it. Use unknown.
- Copying marketing copy into the note. Describe what you saw.
- Sending the same signal twice. The server refuses duplicates, so combine the notes.
- Writing a note over 500 characters. Trim to the deciding facts.
