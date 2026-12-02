# Design Playground

A one-page style sheet that reads from shared design tokens.
Open `index.html` in your browser to see it.

---

# 🧮 The Calculator Challenge

**We're one product team building one calculator app.**

- **Jacob is the product owner.** He writes the tickets, reviews the work, and merges it.
- **You're the product team.** You pick up tickets, design and build them, and send them to Jacob as pull requests (PRs).

The goal is to get comfortable with how real teams ship on GitHub: ticket → branch → pull request → review → merge.

You won't type Git commands yourself. Claude does the typing. You do the designing and the deciding.

## The app

It lives in the `calculator/` folder. Double-click `calculator/index.html` to open it in your browser.

| File | What it controls |
|---|---|
| `calculator/index.html` | The structure: display and buttons |
| `calculator/styles.css` | The look: layout, colours, shapes |
| `calculator/app.js` | The behaviour: what each button does |
| `tokens.css` | The shared design tokens everything reads from |

Version 0 works (add, subtract, multiply, divide, decimals, clear) but it's plain on purpose. Making it great is your job.

## How the team works

1. **Tickets are GitHub Issues.** Open the repo on GitHub → **Issues** tab. Each issue is one piece of work.
2. **One ticket per person at a time.** Assign it to yourself so nobody else picks it up.
3. **One ticket = one branch = one PR.** Keep PRs small, so they're quick to review and rarely clash.
4. **Always start from the latest `main`.** Your teammates' work lands there all the time.
5. **Use the tokens.** Colours, type sizes, spacing and radius come from `tokens.css`. Need a new token? That's its own ticket.
6. **Check a ticket's "Start after" line.** Some tickets build on others. Wait until those are merged.

Got an idea that isn't a ticket yet? Open a new issue and pitch it. Jacob decides what goes in.

---

## Before you start

1. Have a free GitHub account (github.com).
2. **Message Jacob your GitHub handle** (your username, e.g. `maya-design`). He'll invite you to the repo.
3. Accept the invite GitHub emails you (or open github.com/mostmojo/design-playground/invitations).

The repo is public, so anyone can clone it. But you can't **push** your branch here (and so can't open your pull request) until step 3 is done.

## Set up (once, about 10 minutes)

Paste this into Claude Code:

```text
1. Check that Git and the GitHub CLI (gh) are installed. Install them if not.
2. Check I'm logged in to GitHub with gh. If not, log me in (I'll finish in my browser).
3. Clone mostmojo/design-playground to my Desktop with gh.
Explain each step in one plain sentence before you run it.
```

Then open the new `design-playground` folder in Claude Code. Either:

- **Claude desktop app** → Code tab → choose `Desktop/design-playground`, or
- **Terminal** → `cd ~/Desktop/design-playground` → type `claude`

Do everything below from inside that folder.

---

## Ship a ticket (about 45 to 60 minutes the first time)

Paste each prompt into Claude Code, one at a time. Read what Claude says before you approve each step.

**Replace anything in `<angle brackets>`** with your own words before you paste, e.g. `<your-first-name>` → `maya`.

### 1. Pick a ticket

```text
List the open issues on this repo that nobody is assigned to yet.
```

Pick one, then:

```text
Assign issue #<number> to me and comment "I'm on it" on it.
```

### 2. Make your branch

A branch is your own copy of the app to work in. `main` stays safe while you experiment.

```text
If I have uncommitted changes, tell me what they are and stop.
Otherwise switch to main, pull the latest changes,
then create a branch called <your-first-name>/<issue-number>-<two-or-three-words> and switch to it.
```

### 3. Design and build it

```text
Read issue #<number> and explain it back to me in two sentences.
Then make the change in the calculator/ folder.
Only use values from tokens.css. Keep the change to what the ticket asks for.
Design direction: <describe what you want, e.g. "bigger, rounder buttons with a soft press effect">.
```

Refresh `calculator/index.html` in your browser. Keep asking Claude for changes until you love it.

### 4. Open your pull request

A commit is a saved snapshot. Pushing sends it to GitHub. A pull request asks Jacob to merge your work into `main`.

```text
First check which branch I'm on. If I'm on main, stop and tell me. Don't commit or push.
Otherwise: commit my change with a clear message, push my branch to GitHub,
and open a pull request into main. Use the issue's title as the PR title.
In the description: write "Closes #<number>", then one or two lines on what changed and why.
Don't fork the repo or create a new repo. If the push is refused, stop and tell me.
Give me the PR link.
```

"Closes #<number>" links your PR to the ticket. When Jacob merges, the ticket closes by itself.

### 5. Respond to review

Jacob reviews every PR. If he asks for changes:

```text
Read all the review comments on my pull request, including inline comments on specific lines
(use the GitHub API if gh pr view doesn't show them). Make the changes, then commit and push to the same branch.
```

The PR updates by itself. No new PR needed.

### 6. Merged? Grab the next ticket

When your PR is merged, you'll see it on GitHub. 🎉 Go back to step 1. Step 2 always pulls the latest `main` first, so you start with everyone's work.

---

## When two people change the same thing

We're all in one app, so sometimes two PRs edit the same lines. GitHub then shows **"This branch has conflicts that must be resolved"** on your PR. That's a merge conflict. It's normal, and nothing is broken.

```text
My pull request has a merge conflict. Pull the latest main into my branch
and walk me through resolving it, one step at a time. Show me both versions before choosing.
```

If you're unsure which version should win, ask Jacob. Product decisions are his call.

## Level up

**Review a teammate's PR.** Real teams review each other's work.

```text
List the open pull requests on this repo. Open <teammate>'s PR in my browser.
```

On the PR page on GitHub:

1. Click **Files changed**
2. Hover a line, click the blue **+**, type one helpful comment
3. Click **Start a review** (not "Add single comment")
4. Click **Review changes** (top right), pick **Comment**, click **Submit review**

Only Jacob's approval unlocks the **Merge** button. Your reviews help the team, but they don't merge anything.

**Pitch a ticket.** Spotted something the app needs?

```text
Open a new issue on this repo titled "<your idea>".
In the description, explain the problem it solves in two sentences.
```

---

## Files

| File | What it is |
|---|---|
| `calculator/` | The team's calculator app |
| `tokens.css` | The shared design tokens: colour, type, spacing, radius |
| `index.html` | The style sheet page. Shows every token. |
| `CLAUDE.md` | Instructions Claude reads automatically when it opens this folder |
| `README.md` | This file. GitHub shows it on the project's front page. |

## Stuck?

- **Push refused (403 or "permission denied")?** You haven't accepted the invite yet. Check your email, or message Jacob your GitHub handle if you haven't. Don't let Claude fork or make a new repo.
- **Can't assign the issue to yourself?** Same cause: accept the invite first.
- **No GitHub account?** Sign up free at github.com, then message Jacob your GitHub handle.
- **Company laptop blocks installs?** Pair with someone, or ask IT for Git + GitHub CLI.
- **Login asks for a code?** Copy the code from the terminal into the browser window it opens.
- **Something looks broken?** Ask Claude: `What's the state of my repo? Explain it simply.`
