# Good Till spec

Build one phase at a time. Each phase lists what is in, what is out, and how we know it is done.

## Product in one line
One list of every date a small business cannot let lapse, with emails that continue until each one is marked renewed.

## What counts as an item
Anything with a date, a repeat cycle and a person responsible. Four categories ship as templates:

- **Compliance**: WOF, CoF, rego, licences, first aid, site passes, test and tag.
- **Insurance**: public liability, vehicle, contents, professional indemnity.
- **Subscriptions**: software, domains, memberships. Has an optional cost field.
- **People**: performance reviews, probation end dates, contract renewals, visa expiry.

Marketing leads with Compliance. The other three exist so the list holds the whole business.
(Proposed on 19 Dec 2026. Brad to confirm.)

## Out of scope, on purpose
- Good Till reading anyone's inbox, bank or card feed itself. The user's own AI assistant does the looking (see Inbox prompt and import).
- Cancelling subscriptions.
- A Good Till connector so an assistant can write items directly. Later, only if people complain about pasting.
- Performance review forms, notes or scores. Good Till reminds that a review is due. It does not hold the review.
- SMS, mobile app, calendar sync, accounting integrations.
- File uploads (first candidate after launch, Crew plan).

## Data model
- `accounts`: business name, trade, plan, digest weekday.
- `people`: account, name, email.
- `items`: account, name, category, expires_on, cycle_months, owner (person), cost (optional), notes, private (boolean, owner-only visibility for People items), source (manual, template, import), evidence (optional text from an import).
- `reminders_sent`: item, reminder type, sent_at. Unique on item plus type plus expiry date.
- `waitlist`: email, trade, source (main page or prompt page), created_at.

## Inbox prompt and import
The user runs a prompt in their own AI assistant, which is already connected to their work email. It returns a list of recurring costs and renewals as CSV. Good Till never touches the inbox.

- The prompt lives in `docs/copy.md`. It is free and public, and is the offer on the prompt page.
- CSV columns, in order: `name, category, cost, currency, billing_cycle, last_charged, next_renewal, billed_to, confidence, evidence`.
- Import is paste or upload, then a review screen. Nothing is saved until the user confirms.
- Review screen rules: show the evidence for each row. A row with no renewal date cannot be saved until a date is entered. Low-confidence rows start unticked. A name that matches an existing item offers update instead of add. Free accounts choose five and see what Solo would cover.
- The parser is forgiving, and names the row and reason when it cannot read one.
- Copy must never promise it finds everything.

## Phase 0: setup
In: repo, CLAUDE.md commands filled in, plugins, hooks, empty page on Cloudflare Pages.
Done when: the page is live, and the Stop hook blocks a deliberately broken type.

## Phase 1: landing page and waiting list
In: the main page and the prompt page, both built from `docs/copy.md` and `DESIGN.md`. Each has a form that writes email, trade and source to `waitlist`. The prompt page has a copy button for the prompt.
Out: sign-in, pricing checkout, analytics beyond Cloudflare's own.
Done when: a sign-up from a phone creates a row, duplicate emails are handled politely, the page passes the impeccable audit, and it reads well at 390, 768 and 1440 px.

**Gate: 20 waiting list sign-ups before Phase 2. Note which page they came from. It decides who the product speaks to first.**

## Phase 2: sign-in and items
In: emailed sign-in link, trade picker, template list, add, edit and delete items, list sorted by next expiry, overdue first.
Done when: a test proves account B cannot read or change account A's items, and a new user saves a first item in under two minutes.

## Phase 3: reminders
In: daily cron calls `send-reminders`. Emails at 60, 30, 14, 7 and 1 day before, then weekly once overdue. Renewed link with a signed token rolls the date forward by the cycle.
Done when: with seeded test dates each reminder sends exactly once, the Renewed link works while signed out, and an expired or altered token is refused.

## Phase 4: templates, staff, digest
In: full template sets per trade, assign items to a person's email, overdue escalation to the owner, weekly digest on the account's weekday, CSV paste and upload with the review screen.
Done when: a staff address with no account receives a reminder and can mark it renewed, private People items never appear in a staff email, and a pasted CSV with one broken row and one missing date imports the good rows and explains the other two.

## Phase 5: billing
In: Stripe test mode, Checkout for Solo and Crew, customer portal, webhook sets `plan`, limits enforced in the database.
Done when: a test card upgrades, cancelling downgrades at period end, and a sixth item is refused on Free with a clear message.
