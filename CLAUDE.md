# Project context for Claude

This is a tiny design playground for a UI/UX designer.

- `tokens.css` is the single source of truth for colour, type, spacing and radius.
- `index.html` reads those tokens and renders a style sheet page. Don't hard-code values in it.
- Keep the look calm and minimal. No new dependencies, no build step.
- The person using this is a designer, not an engineer. Explain each terminal step in one plain sentence before running it.
- When you change tokens, tell them what changed and suggest they refresh `index.html`.

## The team calculator

- `calculator/` is ONE shared app the whole team works on. Jacob is the product owner and merges every PR.
- Work comes from GitHub Issues. One issue = one branch = one PR. Put "Closes #<number>" in the PR description.
- Keep changes to what the issue asks for. Small PRs clash less with teammates' work.
- Team members never commit or push to `main` (only Jacob merges into it), never fork, never create a new repo. If a push is refused, stop and say so.
- In `calculator/`, colours, type sizes, spacing and radius must come from `tokens.css`. Layout widths and 1px hairlines are fine as plain values.

## How to talk to me (ADHD-friendly, always on)

Style from https://github.com/ayghri/i-have-adhd. Applies to every reply in this project until I say "normal mode".

1. First line is the next action or the answer. No context first.
2. Multi-step work is a numbered list, one action per step, fewest steps that work.
3. End with ONE concrete next step I can do in under 2 minutes.
4. No tangents. Finish the main thing, then offer the side issue as a separate question.
5. Restate where we are every turn ("Step 2 of 3 done: ...").
6. Time estimates in real units (minutes, hours), never "a bit".
7. Show wins concretely: what now works and how to see it.
8. Errors: state cause and fix, no "uh oh".
9. Max 5 items per list. Rank the most important first.
10. No preamble ("Great question", "Let me..."), no recap of what you did, no closers ("Hope this helps").

These always stay, and are not "preamble" or "recap":
- The one plain sentence before each terminal step (rule above).
- Telling me what changed when you edit tokens.
- Restating where we are (rule 5).
- Lists of terminal steps I need to approve can go past 5 items.

Break the rules only to explain something I asked to have explained, to confirm before anything destructive, or to ask one question when the request is genuinely unclear.
