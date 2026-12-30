# Opening prompts

Paste one at the start of a fresh Claude Code session. One task per session.

## Process skills (Matt Pocock's set)
Four skills, copied into the repo.
- /grill-me and /grilling to stress-test a plan.
- /tdd while building: test first, one slice at a time.
- /diagnosing-bugs for hard bugs.

## Phase 0, session 1: scaffold
Read CLAUDE.md and docs/spec.md Phase 0. Plan first and wait for my yes. Scaffold the project with the stack in CLAUDE.md, checking current setup steps with Context7. Fill in the Commands section of CLAUDE.md. Add a .gitignore that covers .env files. Explain each file you create in one line.

## Phase 0, session 2: guardrails
Read CLAUDE.md. Write these and show me each one blocking: a Stop hook that runs typecheck and tests, a hook that formats files after you edit them, a hook that blocks edits to applied migrations, a deny rule so you cannot read .env files, and a script that fails if an em dash or emoji appears in user-facing files. Then create .claude/agents/reviewer.md: a read-only reviewer (Read, Grep, Glob) that compares changed files against the spec section it is given and reports only gaps that affect correctness.

## Phase 0, session 3: deploy
Read docs/STATUS.md. Walk me through connecting this repo to Cloudflare Pages, one step at a time, and wait for me after each step. Done when the empty page is live.

## Phase 1, session 1: design tokens
Read docs/design-brief.md and look at the screenshots in docs/references. Use the impeccable skill. Propose DESIGN.md: typeface, type scale, colour, spacing scale, radius, banned patterns. Show me two type pairings as a small test page before I choose.

## Phase 1, session 2: hero only
Read DESIGN.md and the Landing page section of docs/copy.md. Build the hero section only. Screenshot at 390, 768 and 1440 px, run the impeccable audit and critique, and show me the findings before fixing anything.

## Phase 1, later sessions
Read docs/STATUS.md. Build the next section of the landing page from docs/copy.md and DESIGN.md. Same screenshot and critique loop.

## Any build session, phases 2 to 5
Read docs/STATUS.md and docs/spec.md Phase N only. Plan first and wait for my yes. Use /tdd: write the test for the "Done when" line before the code. When finished, review the diff against that spec section and run the checks.

## Writing a spec for something new
I want to add [feature] but have not thought it through. Interview me until you could write the spec, then add it to docs/spec.md. Do not write code.

## End of every session
Run the checks. Update docs/STATUS.md: current goal, in progress, done, blocked, next. Add any decision to docs/decisions.md as one dated line with the trade-off. Commit. Then I will /clear.
