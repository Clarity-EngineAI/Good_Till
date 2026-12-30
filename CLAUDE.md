# Good Till

Expiry and renewal tracker for small NZ businesses. Owner: Brad (Clarity Engine), learning as he builds.

## Read first
- `CLAUDE.md` and `docs/STATUS.md` first.
- Then only the section of `docs/spec.md` that the plan names.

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

## Workflow
- Plan: the thread model (Fable) writes a short plan with acceptance criteria in `docs/STATUS.md`. It does not write bulk code. Read nothing more until the plan names the files that matter; find code with `rg`.
- Execute: a subagent works to that plan only. Sonnet for routine, well-specified work; Opus for hard logic, debugging and architecture-sensitive changes.
- Verify: Fable reviews the diff and runs the checks before anything is called done.
- Ship: a branch, never `main`. One PR per task. Hooks (format, lint, typecheck, tests) must pass; never `--no-verify`.
- Done means: acceptance criteria checked in the PR; typecheck, lint, tests and build pass with output shown; UI screenshots at mobile and desktop widths; `docs/STATUS.md` updated.
- Lasting decisions go in `docs/decisions.md`, one dated line each with the trade-off.

## Working with Brad
- Explain each change as short bullets: what, how, why, and how it connects to other files.
- If a request is not the best choice, say so plainly and offer the better one with its trade-off.

## Gotchas
- Resend free plan: 100 emails a day. Digests are staggered across weekdays for this reason.
- Supabase free projects pause after a week of low activity. The daily cron keeps it awake. Do not remove it.
- Reminder sends must check `reminders_sent` first. Never send the same reminder twice.
