# Design brief: landing page

Status: proposal. Not final until Brad adds references and edits this.

## References (Brad to fill in)
1. Site:            What I like:
2. Site:            What I like:
3. Site:            What I like:

Save screenshots in `docs/references/`.

## Proposed direction: "the register"
The page looks like a well-kept paper register, not a software advert. The hero is the product itself: a real-looking list of a small business's expiry dates, set in good type, with one line overdue.

- **Layout**: left-aligned, one strong column, generous margins. The list is the image. No illustration.
- **Type**: one grotesque family with tabular figures for body and headings, plus a monospace for dates only. Candidates to test: Hanken Grotesk, Schibsted Grotesk, IBM Plex Sans with IBM Plex Mono. Avoid Inter, it reads as default.
- **Colour**: warm off-white paper, near-black ink, one signal red used only for overdue. No second accent.
- **Detail**: hairline rules between rows, dates right-aligned, small caps for column labels.
- **Motion**: almost none. At most, the overdue row's date ticks over once on load.

Trade-off: restrained and typographic can read as plain to a tradie audience used to louder sites. Test the hero with two real customers before finishing the page.

## Banned
Gradient hero. Three icon cards in a row. Glass panels. Stock photos of tradies. Invented logos, testimonials or user counts. Purple. Decorative icons. Centred everything. Rounded pill buttons with a glow.

## Process
1. Brad adds references and edits the direction above.
2. Claude writes `DESIGN.md` with tokens from this brief. Brad approves.
3. Build the hero only. Screenshot at 390, 768, 1440 px. Critique. Fix once.
4. Build the remaining sections one at a time with the same loop.
