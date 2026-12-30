# Decisions

One line per decision and why. Newest at the bottom of each section.

## Decided
- Product is an expiry and renewal tracker for small NZ businesses. Small to build, earns a monthly fee over time.
- Email reminders only. SMS adds per-message cost and upkeep.
- Free stack: Cloudflare Pages, Supabase, Resend, Stripe. No fixed monthly cost until there is revenue.
- Landing page and waiting list before any app code. 20 sign-ups is the gate.
- 2026-12-31: Plan, execute, verify: Fable plans and reviews, Sonnet or Opus subagents write code. Trade-off: more tokens per task, but every change gets an independent review.
- Good Till never reads an inbox or bank feed. The user's own AI assistant runs a prompt and the results are pasted in.
- No extra context-compression tools on this repo to start. `docs/STATUS.md` instead. Revisit if /usage shows a problem.
- impeccable for design review, not taste-skill. One design voice, with a detector that runs on edits.
- A subset of Matt Pocock's skills drives process: grill-me, grilling, tdd, diagnosing-bugs, copied into the repo and updated by hand.
- 2026-12-30: Pricing is Free 5 items, Solo NZ$15, Crew NZ$39 (up to 15 staff), no GST as Clarity Engine is not GST registered, annual at 10 months. First 50 paying customers get $12 and $29 for 12 months. Trade-off: further from cheap overseas tools and free tiers; not yet tested on real buyers. Research: https://claude.ai/artifact/PSTBQ5NmfZN535RMgYPGb7

## Proposed, Brad to confirm
- Name: Good Till. Domain and trademark not checked.
- Four item categories: Compliance, Insurance, Subscriptions, People. Optional cost field.
- Front end: Astro with React for app screens, TypeScript. To verify in Phase 0.
- Design direction "the register" in design-brief.md.
- Two pages in Phase 1: main page for trades, prompt page for office-based businesses.
- Ticket tracker for the skills: local markdown files, not GitHub issues.

## Open
- Two or three design reference sites.
- Footer sentence: why Brad is building this.
- Whether Codex reviews each phase.
- Which browser tool Claude uses for screenshots.
- Which audience leads if the two pages perform differently.
