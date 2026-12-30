# Good Till

Expiry and renewal tracker for small NZ businesses. Owner: Brad (Clarity Engine), learning as he builds.

## Read first
- `docs/handoff.md` for current state and the next task.
- Only the section of `docs/spec.md` for the phase in hand.

## Stack
- Astro site, React for the signed-in app screens, TypeScript throughout.
- Supabase: Postgres, Auth (emailed link), Edge Functions, Cron.
- Resend for email. Stripe Checkout and customer portal for billing.
- Hosted on Cloudflare Pages.
- Confirm current setup steps with Context7 before using any library API.

## Commands
Fill these in during Phase 0, command only, no prose.
- dev:
- typecheck:
- test:
- format:

## Conventions
- User-facing words come from `docs/copy.md` verbatim. Ask before changing any.
- Visual values come from `DESIGN.md` tokens. No one-off colours, sizes or spacing.
- NZ English. No em dashes. No emojis. "We" for the product, "I" for Brad.
- Every table has Row Level Security on, with a test that a second account cannot read the first's rows.
- Schema changes are migration files in `supabase/migrations`. Never edit the database in the dashboard.
- The Supabase service key is used only in Edge Functions, never in browser code.
- Store times in UTC. Display and schedule in Pacific/Auckland.
- Add a dependency only when asked, and say why it is needed.

## Working with Brad
- Plan before writing code. Wait for a yes.
- Explain each change as short bullets: what, how, why, and how it connects to other files.
- If a request is not the best choice, say so plainly and offer the better one with its trade-off.
- At the end of a task: run the checks, update `docs/handoff.md`, add any decision to `docs/decisions.md`, commit.

## Gotchas
- Resend free plan: 100 emails a day. Digests are staggered across weekdays for this reason.
- Supabase free projects pause after a week of low activity. The daily cron keeps it awake. Do not remove it.
- Reminder sends must check `reminders_sent` first. Never send the same reminder twice.
