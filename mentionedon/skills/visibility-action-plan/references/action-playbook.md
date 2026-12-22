# Action playbook

Concrete tasks for each signal, to sit under the action and check text that `build_visibility_action_plan` returns. Use only the tasks that fit the user's site and skills. Everything here is a recommendation for the user to review. Nothing is applied automatically.

The effort notes are a rough guide for a small business site. The tool's own effort level wins when they differ.

## Business identity

- Pick one canonical name, matching the name on the signage and profiles.
- Put it in the page title of the home page, the main heading, the footer and the name in the structured data.
- Update the profiles the owner controls to the same spelling.
- Done when a reader and a parser see the same name everywhere.

## Service and location

- Add one plain sentence near the top of the home page: what you do, for whom and where. Shape: "<business> provides <services> for <customers> in <towns or region>."
- Create or fix one page per main service, and a service-area page naming the real towns served. Do not create near-duplicate pages for towns you do not serve.
- Done when someone who only reads the page text can say what you do and where.

## Page description

- Rewrite the first paragraph on the home and about pages as factual statements: services, customer type, area, years operating if true, what is different.
- Keep slogans, but not in place of facts.
- Done when the description makes sense with images turned off.

## Contact details

- Show phone, email or form, and address or service area as text, not only in an image, in the header or footer and on a contact page.
- Match them exactly to the owner's profiles.
- Done when the contact facts on the site and on each profile agree.

## Structured data

- Draft organization or local business markup, or a more specific type such as plumber, roofing contractor or dentist, using only facts the user confirms: name, site address, telephone, address or area served, links to profiles they control, and opening hours if published. The `schema-faq-pack` skill does this from confirmed facts.
- Add it to the page whose content it describes.
- Validate it with a structured data testing service of the user's choice, then compare each value with the visible page.
- Done when it validates and every value matches the page.

## Corroborating profiles

- List the profiles the owner controls and the ones that matter for the category: map listings, review sites, licensing boards, trade associations.
- Correct name, phone, address, hours and services on each to match the site.
- Link the important ones from the site and in the structured data.
- Done when core facts agree everywhere the user checked.

## Crawlability

- Check the robots rules for anything that blocks the whole site or key pages.
- Check key pages for a no-index instruction and for a canonical address that points to the right page.
- Make sure the main text is in the HTML the server sends, not only added after the page opens in a browser.
- Blocking particular AI crawlers can be a deliberate choice. Present the trade-off and let the owner decide.
- Done when key pages answer normally, can be indexed and show their text without running page code.

## Buyer FAQ

- Collect 5 to 10 questions customers really ask, from calls, emails and reviews.
- Answer each in two to four sentences with facts specific to the business: how pricing works, timing, area, licensing, guarantees, what happens on a visit.
- Put the answers on the relevant service page or an FAQ page as visible text.
- Done when each answer is visible, specific and current.

## First-party evidence

- For each claim on the site (licensed, insured, since a given year, top rated), add the supporting detail: license number and issuer, policy summary, a dated project write-up, named staff with roles.
- Remove superlatives the business cannot support.
- Done when every material claim traces to a current fact on the site.

## Machine summary

- Publish a short plain-text summary for machines at the root of the site, or a simple facts page: name, what you do, area, hours, how pricing works, links to key pages.
- Keep it in step with the site. An out-of-date summary is worse than none.
- Done when the summary agrees with the site as rendered.

## Unknown findings

An action for a finding whose status was unknown is a check to do first. Turn it into something the user, or you if they ask and you can view the page, looks at. After the check, update the finding's status and note and build the plan again.
