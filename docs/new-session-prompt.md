# Prompt for a new session: build the action plan

Open a fresh session with access to the `good-till-saas-concept` folder in my home folder (`/Users/Admin`), then paste everything below the line.

---

I'm Brad. I'm building a small subscription product called Good Till and I'm learning to build software as I go. All the planning so far is in the `good-till-saas-concept` folder in my home folder. Your job in this session is to turn it into one action plan I can follow. Do not write any application code.

**Step 1. Read, in this order**
1. `good-till-summary-and-strategy.docx`
2. `starter-kit/docs/decisions.md`
3. `starter-kit/docs/spec.md`
4. `starter-kit/CLAUDE.md`, then the rest of `starter-kit/docs/`
5. `good-till-build-strategy.docx` and `good-till-product-concept.docx` for detail only where needed

**Step 2. Tell me what you found**
In short bullets: anything that conflicts between files, anything marked unverified, and anything missing that the plan will need. Verify the stack and every install command against current official docs, and tell me what changed.

**Step 3. Close the open decisions**
Take the Proposed and Open items in `decisions.md` and ask me about them one at a time, with options and your recommendation and its trade-off. Stop when they are all settled or parked. Update `decisions.md` as we go.

**Step 4. Write `starter-kit/docs/action-plan.md`**
- Ordered tasks, each small enough for one session.
- For each task: goal, the files it touches, the check that proves it is done, which skill or command to use, and what I must do by hand (accounts, DNS, keys, approvals).
- Grouped by phase, with the gates from the spec. Nothing in Phase 2 starts before the waiting list gate.
- The first week in full detail. Later phases in outline, to be detailed when we reach them.
- A separate short list: things only I can do, in the order I need to do them.
- A separate short list: risks, with the earliest task that would expose each one.

**Step 5. Check the plan**
Have a fresh reviewer compare the action plan against `spec.md` and report gaps. Fix them. Then update `handoff.md` so the next task is the first item in the plan.

**How to work with me**
- Follow Anthropic's Claude Code best practices: specs in files, one task per session, a check Claude can run for every task, hooks for rules with no exceptions, a fresh reviewer.
- Explain your reasoning in short bullets: what, how, why. If something I've asked for is not the best choice, say so and offer the better one.
- NZ English, no em dashes, no emojis.
- Before replacing any existing file, tell me what you are replacing and why. Never delete a file without asking.
- If you find anything that looks like a key or password, flag it and do not copy it anywhere.
