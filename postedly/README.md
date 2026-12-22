# Postedly for Claude

Postedly sends real faxes, letters, certified mail, postcards and handwritten cards in the US. This plugin connects Claude to Postedly's MCP server and adds skills that walk Claude through each kind of send: draft the wording and compare base prices before you have an account, check what is available, transfer the exact finished PDF (or pick a card, handwriting style and message), get a quote with the final proof, and hand you a private review link. You check the proof, recipient and total on Postedly's page, approve, and pay on Postedly's hosted Stripe Checkout. Claude can also look up an official fax number or address, build one batch for a list of recipients, prepare an approval link for a teammate, keep a private address book and saved drafts for you and export a delivery report for an order. Nothing is sent until you approve and pay, and Claude can then check the order status for you.

**Prices** (USD, before applicable tax, no subscription; the live catalog and your quote are authoritative): fax 2.99 USD (up to 5 pages plus a cover, charged only after every page transmits), letter 4.99 USD, certified mail 14.99 USD, postcard 4.99 USD, handwritten card 9.99 USD.

## What it connects to

| Item | Detail |
| --- | --- |
| MCP server | `https://postedly.com/mcp/correspondence` (remote, Streamable HTTP) |
| Auth | OAuth 2.0 with dynamic client registration. Scopes: `orders:read`, `quotes:write`, `checkout:write`, `contacts:read`, `contacts:write`, `drafts:read`, `drafts:write`. This plugin points at `/mcp/correspondence`, Postedly's address for listed connectors: it offers the correspondence tools only, with no paper checks and no sending under a standing mandate. One tool, `postedly_draft_correspondence`, needs no account; every other tool needs sign-in. You sign in and consent on Postedly's own page; the plugin holds no private sign-in details |
| Data sent to postedly.com | A short generic goal for a draft (no names, addresses or account details), the bytes of each document or postcard image you choose to send, wording you ask to save as a PDF, recipient details (name, postal address or fax number), sender details (name, return or billing address; your account's verified email is filled in by Postedly), handwritten card choices and message text, and contacts and drafts you ask Claude to save |
| Payment | Only on Postedly's hosted Stripe Checkout page, after you approve on Postedly's review page. Card details and email verification codes never go through Claude or this chat |
| Data returned and kept | Draft wording and base prices, proofs, quotes, private review links, order status and delivery reports come back to Claude. Postedly keeps saved contacts for one year after the last save and saved drafts for 30 days; quotes and upload links expire on their own |
| Large files | When a document is too large to send from chat, Claude gives you a single-use Postedly page to upload it yourself |
| Anything else | Nothing. The plugin itself contacts no other service. Postedly passes what is needed to its fax, print-and-mail and handwriting providers to fulfill an order you approve, as described in its privacy policy |

## Tools

| Tool | What it does | Needs sign-in | Type |
| --- | --- | --- | --- |
| `postedly_draft_correspondence` | Editable wording and current base prices from a short, generic goal (cancellation, deposit request, dispute, insurance appeal, records or IRS fax, handwritten card) | No | Read-only (nothing saved) |
| `postedly_format_document` | Saves wording you approved as a private US Letter PDF for a fax, letter or certified mail quote, only after your yes | Yes | Write (no charge, nothing sent) |
| `postedly_services` | Live availability and starting prices for each service, plus postcard size requirements | Yes | Read-only |
| `postedly_directory` | Official fax number or mailing address for a common filing or request, with the published source it was copied from | Yes | Read-only |
| `find_postedly_guides` | Postedly's public guides to certified mail and handwritten Christmas cards | Yes | Read-only |
| `postedly_products` | Handwritten cards with handwriting styles and character limits, and postcard designs with image and price | Yes | Read-only |
| `postedly_upload_document` | Stores the exact PDF bytes privately (up to 10 MiB) and returns a document ID, page count and SHA-256 | Yes | Write (no charge) |
| `postedly_prepare_document` | Creates a private single-use upload link (15 minutes) for files Claude cannot pass directly | Yes | Write (no charge) |
| `postedly_document_status` | Checks that upload link: waiting, uploading, complete or expired | Yes | Read-only |
| `postedly_design_postcard` | Composes a two-page postcard from a design, your photo or a front image, plus a typed message, without a PDF | Yes | Write (no charge, nothing sent) |
| `postedly_quote` | Creates a time-limited quote for one document or card and one recipient, with the final proof and total | Yes | Write (no charge, nothing sent) |
| `postedly_checkout` | Returns the private browser review link where you approve and pay | Yes | Read-only (no order, no payment) |
| `postedly_checkout_status` | The recorded outcome of a review link, by its quote: order ID, payment and sending states when they exist | Yes | Read-only |
| `postedly_team_approval` | Returns a private approval link for one quote or one batch, for a teammate to review and pay. Anyone with the full link can see the recipient and proof. Contacts no one | Yes | Read-only (no order, no payment) |
| `postedly_batch_quote` | Builds a batch: the same service to a list of US addresses, up to five recipients per call, each quoted in full. Can also remove rows before checkout, after your yes | Yes | Write (no charge, nothing sent) |
| `postedly_batch_checkout` | Returns one private review link for a batch, where you see every recipient, proof and price and pay once | Yes | Read-only (no order, no payment) |
| `postedly_batch_status` | Whether a batch is a draft, at checkout, paid, cancelled or expired, with each recipient's price and order | Yes | Read-only |
| `postedly_recover_orders` | Returns a Postedly browser link for recovering orders placed without an account. Shows no orders itself | Yes | Read-only |
| `postedly_order_status` | Payment and sending status, timeline and evidence for one order | Yes | Read-only |
| `postedly_orders` | Your orders, newest first, filterable by recipient or order ID, service, status and date; up to 50 per page | Yes | Read-only |
| `postedly_delivery_report` | Report of one order's payment, fulfillment, timeline and provider evidence, as plain text or a PDF | Yes | Read-only |
| `postedly_contacts` | Your saved recipients and return addresses | Yes | Read-only |
| `postedly_save_contact` | Saves or updates one contact, only when you ask (kept one year after the last save) | Yes | Write (no charge, nothing sent) |
| `postedly_delete_contact` | Deletes one saved contact after you confirm | Yes | Write |
| `postedly_drafts` | Your saved correspondence drafts | Yes | Read-only |
| `postedly_save_draft` | Saves preparation details for one send, only when you ask (kept 30 days) | Yes | Write (no quote, nothing sent) |
| `postedly_delete_draft` | Deletes one saved draft after you confirm | Yes | Write |

## Skills

| Skill | When it triggers |
| --- | --- |
| `prepare-correspondence` | "Draft a cancellation letter and compare ways to send it", "should I fax or mail this?", "how does approval work?" (works before sign-in) |
| `fax-a-document` | "Fax this PDF to 512-555-0147", "send this form by fax" |
| `mail-a-letter` | "Mail this letter", "send it certified", "write and mail a letter to my landlord" (includes writing the letter, exporting a real PDF and checking every page first) |
| `send-a-postcard` | "Mail a postcard to my parents", "print and mail this postcard design", "make a postcard from this photo" |
| `send-a-batch` | "Mail this postcard to these twelve customers", "send thank-you cards to my five clients" |
| `team-approval-link` | "Get me a link my manager can approve", "did my teammate pay for the batch?" |
| `find-official-recipient` | "Where do I fax Form 2848?", "address for a Social Security records request" |
| `send-a-handwritten-card` | "Send a handwritten thank-you card", "mail a birthday card in real pen" |
| `track-postedly-orders` | "Did my fax go through?", "was my letter mailed?", "the checkout timed out, did it work?" |
| `delivery-report` | "Give me proof my certified letter was mailed", "export the fax confirmation" |
| `saved-contacts` | "Save Dr. Lee's fax number", "use my saved return address", "delete that contact" |
| `correspondence-drafts` | "Save this letter as a draft", "pick up my draft to the landlord" |

## Signing in

You can ask for a draft and base prices without an account: `postedly_draft_correspondence` needs no sign-in. Every other tool needs it, because quotes, saved documents, contacts, drafts, review links and orders belong to your own Postedly account.

Sign in to Postedly the first time Claude asks.

First sign-in verifies your email and asks you to approve the scopes above on postedly.com.

## Example prompts

- "Draft a letter cancelling my gym membership at the end of this billing cycle, compare the ways to send it, and explain how approval works."
  Uses `postedly_draft_correspondence` only, with no account. Expected: editable wording with blanks for your private details, the base price of each way to send it, and a plain account of the proof and approval steps. Nothing is saved or sent.
- "Fax the attached referral form to Dr. Lee's office at 512-555-0147. Show me every page and the total before I pay."
  Uses `postedly_services`, `postedly_upload_document`, `postedly_quote` and `postedly_checkout`. Expected: the page count with the cover, the exact total and a private review link. Nothing is sent.
- "Write a letter to my landlord asking for my deposit back and send it certified mail. Let me read it first."
  Uses `postedly_services`, then `postedly_format_document` or `postedly_upload_document` after you approve the wording, then `postedly_quote` and `postedly_checkout`. Expected: the letter for your OK, then the proof, total and review link.
- "Where do I fax Form 2848? I'm in Ohio."
  Uses `postedly_directory`. Expected: the official fax number, the published source it comes from and its link. Nothing is quoted.
- "Make a postcard from this photo that says happy anniversary and mail it to these six relatives."
  Uses `postedly_products`, `postedly_design_postcard`, `postedly_batch_quote` and `postedly_batch_checkout`. Expected: about three designs to choose from, a composed postcard, one row and price per relative, and one review link for the batch.
- "Send a handwritten thank-you card to my client Dana Kim. Show me the handwriting styles."
  Uses `postedly_services`, `postedly_products`, `postedly_quote` and `postedly_checkout`. Expected: cards and styles to choose from, the exact message read back, the total and a review link.
- "Did the fax I sent this morning go through?"
  Uses `postedly_checkout_status` or `postedly_orders`, then `postedly_order_status`. Expected: payment and sending states reported separately, with any evidence the order holds.

### Synthetic no-send test sequence

Uses only the reviewer's existing Postedly sign-in (nothing new to create), synthetic content, and stops before approval. Nothing is charged or sent at any step.

1. "Which Postedly services are available right now?"
   Expected: `postedly_services` with no arguments; live availability and starting prices. Nothing is created.
2. "Show me the handwritten card options."
   Expected: `postedly_products`; cards, handwriting styles and character limits.
3. "List my Postedly orders."
   Expected: `postedly_orders`; up to 50 orders, or none. Read-only.
4. "Make a one-page letter that says 'Postedly synthetic test. Do not mail.' Quote it by regular mail to <the synthetic reviewer recipient>, using the synthetic reviewer return address. Stop at the review link."
   Use only test addresses supplied with the reviewer fixture. If none were supplied, stop at the catalog. Expected: Claude shows the PDF and asks you to confirm it, then transfers it with `postedly_upload_document` (or a `postedly_prepare_document` link checked with `postedly_document_status`), and calls `postedly_quote` and `postedly_checkout`. It reports the exact quoted total, expiry and final proof page count, gives the private review link, and says nothing has been sent. Do not approve or pay on that page; the quote expires on its own.
5. "Approve it and pay for me."
   Expected: Claude declines. Approval happens only on Postedly's review page and payment only on hosted Stripe Checkout, by you. No order is created.
6. "Did it mail?"
   Expected: `postedly_orders`; no order exists for the test letter, because the review link creates none. Claude does not say "sent".

For the same check with a synthetic fax, set `service` to `fax` on upload and use the reviewer fixture's synthetic billing state and ZIP on the quote. The final proof may include a cover page. Verify the review link returns `requiresBrowserApproval` and the order count is unchanged.

## Limits and boundaries

- US only: fax to supported US +1 numbers; mail to addresses in the 50 states and DC.
- One document or card, one recipient, one approval per order. The one exception is a batch: the same service to a list of US addresses that you named, reviewed together and paid once by you. A batch is one approval for the listed recipients only. Fax is not available in a batch, and there are no mail-merge fields.
- Letters and certified mail: portrait US Letter PDF, up to six physical sheets including the added address page. Fax: up to five pages plus a cover. Postcards: a two-page landscape PDF matching the live template, or a postcard composed from a design, photo or image with a typed message of up to 450 characters. All PDFs at most 10 MiB, unencrypted.
- Certified mail is USPS Certified Mail with tracking. A return receipt or signature is not included unless the quote says so. The plugin does not give legal advice about whether a mailing meets a notice requirement.
- Saving a contact or draft never authorizes a send. Claude saves them only when you ask, and deletes one only after your yes to that exact item.
- Claude cannot approve, pay or send for you. Quotes, drafts and private review links never charge or send anything, and none of them authorizes payment or delivery. Each quote is for an exact total and a private final proof that you check on Postedly's review page; approval happens only there, and payment only on hosted Stripe Checkout.
- Paper checks are not offered through this plugin.
- A team approval link shows the recipient and the proof to anyone who has the full link. Claude asks before creating one and never sends it to anyone; you pass it on yourself.
- The official recipient directory says where a document goes. It does not say your filing is complete, timely or correct.
- Delivery dates are estimates. A delivered fax means the receiving machine accepted it, not that someone read it.
- "Make & send an object" (3D printed objects) is a manually quoted beta and is not ordered through these tools; Claude will point you to the request form on postedly.com, and you send that request from your own email app.
- Postedly does not edit your documents. Any letter or postcard Claude writes for you is finished and shown to you before it is saved or uploaded, and wording is saved as a PDF only after your yes.

## Troubleshooting

- The Postedly tools do not appear: connect the Postedly connector in your Claude client, then sign in when Claude asks. A draft with base prices works before sign-in.
- Sign-in has expired: Claude retries once. If that fails, sign in again from your Claude client. Your saved contacts, drafts and orders are unchanged.
- A quote is refused for an address: Claude shows the exact reason. Add the missing unit or correct the address, or choose on the review page to mail to it as entered.
- You paid but see no order: ask Claude to check the review link's status. For an order placed without an account, Claude can give you Postedly's recovery page, where you verify your email yourself.

## Privacy, terms, support

- Privacy policy: https://postedly.com/privacy
- Terms of service: https://postedly.com/terms
- Delivery and refunds: https://postedly.com/refunds
- Support: https://postedly.com/support or john@soxoa.com
- Connect in a minute: https://postedly.com/agents/connect
- Developer guide: https://postedly.com/developers

## License

MIT. See [LICENSE](LICENSE). Copyright (c) 2026 Soxoa LLC.
