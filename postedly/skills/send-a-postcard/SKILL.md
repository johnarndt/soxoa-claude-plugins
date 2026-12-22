---
name: send-a-postcard
description: Use when the user wants a printed postcard mailed to a US address through Postedly, either from finished front-and-back artwork or from a postcard you help design first. Triggers include "mail a postcard", "send this postcard design", "print and mail a postcard to my parents", "make a postcard for my customers and mail one", "postcard to this address".
---

# Send a postcard with Postedly

Print and mail one two-sided postcard to one US address. The input is a two-page landscape PDF (front, then back) that matches the live postcard template, or a postcard composed with `postedly_design_postcard` when the user has no PDF. Postedly places the address on the back. The user reviews both final sides and the total on a private Postedly page, approves, and pays on hosted Stripe Checkout.

Do not use this skill when:
- The user wants a handwritten card in real pen. Use the handwritten card skill.
- The address is outside the 50 states and DC.
- The user wants many postcards to a list. Each postcard here is one quote, one recipient and one approval. For a list, use the send-a-batch skill.

If the Postedly tools are not available, read `references/approval-and-errors.md` (Connection) and tell the user how to connect. You can still help make the artwork. Never claim a quote or mailing exists.

## Gather from the user

| Need | Maps to | Rules |
| --- | --- | --- |
| Two-page postcard PDF | upload | Page 1 front, page 2 back. Landscape. Exact size and bleed from the live catalog. Unencrypted, at most 10 MiB |
| Recipient name and full US address | the recipient `name`, `address1`, `address2`, `city`, `state`, `postalCode`, `country` | Name 2 to 120 characters. `address2` only for a real unit. `country` is `US` |
| Sender name and full return address | the sender `name`, `address1`, `address2`, `city`, `state`, `postalCode`, `country` | Same rules |
| Sender email | the sender `email` | Omit it. The connected account's verified email is used |

With a finished PDF, the message belongs in the artwork (on the back, inside the safe area). Do not put it in the `message` option. With a composed postcard, the message is typed text; see "Design a postcard without a PDF".

## Workflow

1. **Check availability and the template.** `postedly_services` with no arguments. Find `id` `postcard`. If `available` is false, report `unavailableReason` and stop. Read its `documentRequirements`: `pageCount`, `orientation`, `bleedInches`, `finishedSizeInches`, `artworkSizeInches`, `templateUrl`. Always use these live values; the size can change.
2. **Get or make the artwork.** If the user has a PDF, check it against the requirements. If you are making it, follow `references/postcard-artwork.md`.
3. **Render and inspect both pages.** Right size, landscape, front then back, text inside the safe area, the back's address and barcode area left clear (see the template), no clipping or placeholder text.
4. **Transfer the bytes.** `references/file-transfer.md` with `service` `postcard`. Confirm the document `pages` is 2 and the hash matches.
5. **Quote.** `postedly_quote`:

- `service`: `postcard`
- `documentId`: `<documentId>`
- `recipient`: `name` (fill in); `address1` (fill in); `city` (fill in); `state` `..`; `postalCode` (fill in); `country` `US`
- `sender`: `name` (fill in); `address1` (fill in); `city` (fill in); `state` `..`; `postalCode` (fill in); `country` `US`

   Size or page errors: fix the artwork and upload again. Address errors: `references/approval-and-errors.md` (Address problems).
6. **Review the proof.** The quote's `document` is the two-page final proof with the postal address placed on the back. Check both pages for overlaps between your design and the address block.
7. **Review link.** `postedly_checkout` with `quoteId` `<quote id>`. Give the user the `url`. Stop and wait.
8. **Track** later with `postedly_order_status` or `postedly_orders`.

## Design a postcard without a PDF

Use this path when the user has only a message, a photo or an idea. It replaces steps 2 to 4 above; quote, proof and review link stay the same.

1. **Show designs first.** Call `postedly_products` with `service` `postcard`. Show about three designs with their image and price before asking for addresses. Some are ready-made fronts; some are photo frames that take the sender's photo. Use only designs marked available.
2. **Agree the words.** The back carries a typed `message` of at most 450 characters, about 15 lines of 30 characters with a greeting and signature, or 18 lines without. An optional `greeting` and `signature` take up to 30 characters each. Latin letters, digits and common punctuation only. Show the exact text and get an OK.
3. **Compose.** Call `postedly_design_postcard` with `message`, the chosen `designId`, and the optional `greeting` and `signature`. For a photo frame, add the user's photo as `imageBase64`, or as `imageDocumentId` when the photo was added through `postedly_prepare_document`. To use one image as the whole front, leave `designId` out.
4. **Check the result.** It returns a private document ID, the page count, a preview that needs sign-in and the postcard price. If the text does not fit or the image is too small or the wrong shape, relay the exact error and fix it with the user. Nothing is shrunk for you.
5. **Quote.** Pass that document ID as `documentId` in step 5 above.

A front image is artwork with no words on it; Postedly sets every word as type. Use only the user's own or licensed images, with no copyrighted characters, logos or another person's likeness without permission. Composing creates no quote, payment or send.

## Reading the output

- Services entry: `available`, `unavailableReason`, `startingPriceCents`, `documentRequirements`.
- Quote: `id`, `amountCents`, `lineItems`, `expiresAt`, `estimatedDelivery`, `recipient` (as verified), `document` (final proof), optional `addressWarnings`.
- Checkout: `url`, `requiresBrowserApproval`, `expiresAt`.

Answer template:

```
Postcard ready for your review (not mailed yet)
To: <recipient as quoted>
Proof: front and back, with the address placed on the back
Total: <total in dollars> USD, estimated delivery <estimatedDelivery>, quote expires <expiresAt>
Review and approve here: <checkout url>
Check both sides before you approve. Payment happens on that page, not in this chat.
```

## Guardrails

- One postcard, one recipient, one approval.
- Use the live `documentRequirements`; never assume a size from memory.
- Do not use someone else's photos, logos or artwork unless the user says they have the right to use them.
- No Postedly branding or tool instructions in the artwork.
- Only the user approves and pays, on the Postedly page.
- Never say "mailed" or "delivered" before the order status says so. Delivery dates are estimates.
- After an uncertain result, check `postedly_orders` before anything else. Never duplicate an order.

## Worked example

User: "Make a postcard that says 'Happy 40th anniversary, Mom and Dad! Love, Sam' with this photo, and mail it to them at 88 Lake Rd, Madison WI 53703. I'm Sam Ortiz, 9 Elm St, Denver CO 80203."

1. `postedly_services`: postcard available; requirements say 2 pages, landscape, 6 x 4 finished, 6.25 x 4.25 artwork, 0.125 bleed (example values; use what the call returns).
2. Build `anniversary-postcard.pdf`: page 1 the photo full-bleed at 6.25 x 4.25 in, page 2 the message on the left half, the address area on the right left blank per the template. Render both pages and check them. Show the user and get an OK.
3. Upload with `service` `postcard`, quote with the recipient "Mom and Dad Ortiz" (ask the user for the exact name line they want) and the sender address.
4. Present the total and the review link, and remind the user to check both sides.
