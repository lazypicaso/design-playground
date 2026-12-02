# Design Playground

A one-page style sheet that reads from shared design tokens.
Open `index.html` in your browser to see it.

---

# 🧮 The Calculator Challenge

**Your mission:** design and build your own calculator app, then get it merged into this repo the way real teams ship: branch, commit, push, pull request, review, merge.

You won't type Git commands yourself. Claude does the typing. You do the designing and the deciding.

**Time:** about 60 minutes for Level 1. Each level after that is about 20 to 30 minutes.

## The brief

Your calculator must:

1. Add, subtract, multiply and divide
2. Have a clear button
3. Use the colours, type, spacing and radius from `tokens.css` (no hard-coded values)
4. Work on a phone-sized screen
5. Live in its own folder: `calculators/<your-first-name>/index.html`

Everything else is yours: layout, button shapes, motion, sound, personality. Make it look like you.

**One folder each.** Everyone builds inside their own `calculators/<name>/` folder, so nobody overwrites anyone else's work.

**Rules of the house:** no new libraries, no build step. One HTML file (plus CSS/JS files in your folder if you want).

---

## Before you start

1. Have a free GitHub account (github.com).
2. **Message Jacob your GitHub handle** (your username, e.g. `maya-design`). He'll invite you to the repo.
3. Accept the invite GitHub emails you (or open github.com/mostmojo/design-playground/invitations).

The repo is public, so anyone can clone it. But you can't **push** your branch here (and so can't open your pull request) until step 3 is done.

## Level 1: Ship your first pull request

Paste each prompt into Claude Code, one at a time. Read what Claude says before you approve each step.

**Replace anything in `<angle brackets>`** with your own words before you paste, e.g. `<your-first-name>` → `maya`.

### 1. Get the repo onto your laptop

```text
1. Check that Git and the GitHub CLI (gh) are installed. Install them if not.
2. Check I'm logged in to GitHub with gh. If not, log me in (I'll finish in my browser).
3. Clone mostmojo/design-playground to my Desktop with gh.
Explain each step in one plain sentence before you run it.
```

Then open the new `design-playground` folder in Claude Code. Either:

- **Claude desktop app** → Code tab → choose `Desktop/design-playground`, or
- **Terminal** → `cd ~/Desktop/design-playground` → type `claude`

Do steps 2 to 6 from inside that folder.

### 2. Make your own branch

A branch is your own copy of the project to work in. `main` stays safe while you experiment.

```text
Create a new branch called calc-<your-first-name> and switch to it.
```

### 3. Design and build your calculator

```text
Build a calculator in calculators/<your-first-name>/index.html.
It must add, subtract, multiply, divide and clear, work on a phone-sized screen,
and use only the tokens from tokens.css (link it as ../../tokens.css).
Design direction: <describe your vibe, e.g. "soft, rounded, pastel, big friendly buttons">.
```

Open the file in your browser. Keep asking Claude for changes until you love it.

### 4. Commit, push and open a pull request

A commit is a saved snapshot. Pushing sends it to GitHub. A pull request (PR) asks Jacob to merge your work into `main`.

```text
First check which branch I'm on. If I'm on main, stop and tell me. Don't commit or push.
Otherwise: commit my calculator with a clear message, push my branch to GitHub,
and open a pull request into main. Title it "Calculator: <your-first-name>".
In the description, add a one-line summary of my design idea. Give me the PR link.
Don't fork the repo or create a new repo. If the push is refused, stop and tell me.
```

### 5. Respond to review

Jacob will review your PR on GitHub. If he leaves comments:

```text
Read all the review comments on my pull request, including inline comments on specific lines
(use the GitHub API if gh pr view doesn't show them). Make the changes, then commit and push to the same branch.
```

The PR updates by itself. No new PR needed.

### 6. Celebrate, then sync up

When your PR is merged, you'll see it on GitHub. 🎉 Then:

```text
If I have uncommitted changes, tell me what they are before doing anything.
Otherwise switch back to main and pull the latest changes.
```

Now your laptop has everyone's merged calculators.

---

## Level 2: Add a feature (new branch, new PR)

Pick one and ship it as a second pull request:

- History of past calculations
- Keyboard support (type numbers, Enter to equals)
- Percent and +/- buttons
- A light/dark toggle
- A satisfying button-press animation

**Start Level 2 only after your Level 1 PR is merged and you've done step 6.** Then:

```text
Create a new branch from the latest main called calc-<your-first-name>-<feature>.
```

Then repeat steps 3 to 6 with your feature.

## Level 3: Review a teammate

Real teams review each other's work.

```text
List the open pull requests on this repo. Open <teammate>'s PR in my browser.
```

On the PR page on GitHub:

1. Click **Files changed**
2. Hover a line, click the blue **+**, type one helpful comment
3. Click **Start a review** (not "Add single comment")
4. Click **Review changes** (top right), pick **Comment**, click **Submit review**

## Level 4: Change a shared token (the hard one)

`tokens.css` is shared by everyone. Propose one new token (e.g. `--color-danger` for an error state) in its own PR, and explain why in the description. If two people edit the same line, the PR page on GitHub says **"This branch has conflicts that must be resolved"**. That's a merge conflict. Ask Claude:

```text
My pull request has a merge conflict. Walk me through resolving it, one step at a time.
```

---

## Files

| File | What it is |
|---|---|
| `index.html` | The style sheet page. Double-click to open in your browser. |
| `tokens.css` | The shared design tokens: colour, type, spacing, radius. |
| `calculators/` | Where everyone's calculators live, one folder each. |
| `CLAUDE.md` | Instructions Claude reads automatically when it opens this folder. |
| `README.md` | This file. GitHub shows it on the project's front page. |

## Stuck?

- **Push refused (403 or "permission denied")?** You haven't accepted the invite yet. Check your email, or message Jacob your GitHub handle if you haven't. Don't let Claude fork or make a new repo.
- **No GitHub account?** Sign up free at github.com, then message Jacob your GitHub handle.
- **Company laptop blocks installs?** Pair with someone, or ask IT for Git + GitHub CLI.
- **Login asks for a code?** Copy the code from the terminal into the browser window it opens.
- **Something looks broken?** Ask Claude: `What's the state of my repo? Explain it simply.`
