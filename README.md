# Design Playground

A one-page style sheet that reads from your design tokens.
Open `index.html` in your browser to see it.

**Today's goal:** get this folder onto GitHub without touching Git yourself. Claude does the typing. You do the deciding.

---

## Files

| File | What it is |
|---|---|
| `index.html` | The page. Double-click it to open in your browser. |
| `tokens.css` | Your design tokens: colour, type, spacing, radius. |
| `CLAUDE.md` | Instructions Claude reads automatically when it opens this folder. |
| `README.md` | This file. GitHub shows it on your project's front page. |

---

## Step 1: Open this folder in Claude Code

Either:

- **Claude desktop app** → Code tab → choose this folder, or
- **Terminal** → `cd` into this folder → type `claude`

## Step 2: Paste this prompt

```
Get this folder onto GitHub for me.
1. Check if Git and the GitHub CLI (gh) are installed. If not, install them.
2. Log me into GitHub with gh (I'll finish the login in my browser).
3. Turn this folder into a Git repo and make a first commit.
4. Create a new public GitHub repo called design-playground and push to it.
5. Give me the link.
Explain each step in one sentence before you run it.
```

Approve each step when Claude asks. When it's done you'll get a link to your repo.

## Step 3: Make a design change, ship it

```
Make the palette warmer and switch the accent to a deep green.
Then commit with a clear message and push.
```

Refresh `index.html`, then refresh your GitHub page. That's a full design-to-repo loop.

## Bonus: turn it into a live website

```
Turn on GitHub Pages for this repo and give me the live URL.
```

---

## Stuck?

- **Company laptop blocks installs?** Pair with someone, or ask IT for Git + GitHub CLI.
- **No GitHub account?** Sign up free at github.com, then re-run Step 2.
- **Login asks for a code?** Copy the code from the terminal into the browser window it opens.
