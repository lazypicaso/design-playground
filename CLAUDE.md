# Project context for Claude

This is a tiny design playground for a UI/UX designer.

- `tokens.css` is the single source of truth for colour, type, spacing and radius.
- `index.html` reads those tokens and renders a style sheet page. Don't hard-code values in it.
- Keep the look calm and minimal. No new dependencies, no build step.
- The person using this is a designer, not an engineer. Explain each terminal step in one plain sentence before running it.
- When you change tokens, tell them what changed and suggest they refresh `index.html`.
