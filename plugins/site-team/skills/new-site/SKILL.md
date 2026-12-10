---
name: new-site
description: Start a new exam-explainer website from the private explorer template. It asks the owner what to build, creates the site repo from the template, finds the official exam objectives, drafts the build spec with the owner's decisions, has the site-reviewer check it, drafts the review brief, sets up the repo and connects hosting. It stops before any lesson is built. After that, every change goes through /site-team:ship-change.
argument-hint: [exam or topic, e.g. "CompTIA Network+"]
disable-model-invocation: true
---

# Start a new site

The topic: **$ARGUMENTS** (if empty, ask for it in step 1)

You are the builder. The `site-reviewer` subagent from this plugin is your reviewer; it may be listed as `site-team:site-reviewer`. The owner is the person running this session. Your job here is to produce a site repo and a spec good enough to build from, not to build lessons. Work through the steps in order, and never push or create anything public without the owner's OK.

Every site starts from the private template `SwarmPyaeSone/explorer-template` and keeps its design unless the owner says otherwise. The design is never something you ask about.

## 0. Get ready

- **Check the plugin is current.** Run `claude plugin update site-team@swarm-plugins`. If `claude` isn't on PATH, use the copy bundled with the Claude app. If it updated, tell the owner to run `/reload-plugins` and then start again. If the check fails (offline, no access), say so in one line and carry on with the installed version.
- **Check where you are.**
  - If `docs/build-spec.md` already exists, stop: this site already has a spec. Tell the owner to use `/site-team:ship-change` instead.
  - **An empty folder** is the normal start. Continue.
  - **A fresh copy of the template** (it has `TEMPLATE.md` and no `docs/build-spec.md`) is fine too. Continue; step 2 says what to do there.
  - Anything else: list what's in the folder and ask whether to start here or in a new, empty folder.

## 1. Ask the owner what to build

Ask in one round (with a question tool if there is one; at most three questions), each with your recommendation:

1. **The exam or topic**, if `$ARGUMENTS` didn't say: vendor, exam name, and the code if the owner knows it.
2. **Who it's for**, and whether it's public (affects hosting and licences).
3. **The site and repo name.** Recommend `<exam>-explorer` for the repo (for example `netplus-explorer`) and "<Exam> Explorer" for the site.

Don't ask about the design, the engine or the hosting provider: the template settles them.

## 2. Start from the template

In a fresh copy of the template, only note the template commit (below) and run `git config core.hooksPath .githooks`; skip the rest.

- **Check access first:** `gh auth status`, then `gh repo view SwarmPyaeSone/explorer-template`. If gh isn't signed in, or can't see the template, **stop** and say exactly that: the owner needs to run `gh auth login` with an account that has access to the private template `SwarmPyaeSone/explorer-template`. **Never fall back to building a new design.**
- Note the template's current commit for the spec: `gh api repos/SwarmPyaeSone/explorer-template/commits/main --jq .sha`. (A repo made from a template starts with a new commit of its own, so its first hash isn't the template's.)
- With the owner's yes on the repo name (step 1), create the repo on GitHub, then clone it into the current folder, so the folder the owner opened becomes the repo itself (no subfolder). Don't use `--clone`:
  ```bash
  gh repo create <name> --private --template SwarmPyaeSone/explorer-template
  ```
  ```bash
  gh repo clone SwarmPyaeSone/<name> .
  ```
  ```bash
  git config core.hooksPath .githooks
  ```
  The folder must still be empty for the clone. If the clone comes back empty (GitHub can take a few seconds to fill a new repo from a template), wait a moment and run `git pull origin main`.
- Check the copy works before changing anything: `node scripts/validate.mjs` must print OK.

## 3. Get the official objectives

- Find the vendor's **current** official exam objectives document on the vendor's own site. Confirm the exam code, the version, and the dates (launch date, retirement date of the previous version) from the vendor's pages. **Never from memory.**
- If a version change falls within about six months, tell the owner and ask whether to cover both versions or only one. The template supports both: two exams with badges and a version switch, or one exam with neither (see `TEMPLATE.md`, "One exam or two").
- Download the document into `reference/`. If the download needs a form, a login or is blocked, ask the owner to save it into `reference/` and wait.
- Read it fully: domains, their exam weights, every objective and sub-point. Note the source URLs; they go into the spec.

## 4. Read TEMPLATE.md

Read `TEMPLATE.md` in full and follow it:
- **What each site sets:** `data/site.js` (name, page text, storage key, exams, official links, badges, hero), `data/objectives.js`, `data/catalog.js`, `data/plan.js` and `lessons/`.
- **What stays fixed:** the page chrome, CSS, fonts, engine, libraries and scripts. Changing them is an engine change and needs the owner's say-so.
- The fixtures, the kits' vendor wording and the lesson links inside the engine it lists, if the site's lesson types use them.
- **Keep the sample lesson** (`lessons/1.1.js`, and its catalog entry) until the first real lesson exists, so the validator keeps passing and the home page has a Start button. Remove it in the change that adds the first real lesson.

## 5. Draft the spec

Write `docs/build-spec.md` using `build-spec-template.md` in this skill's folder:
- Fill in every section you can from the objectives and the owner's answers.
- **Lesson list:** every objective mapped to at least one lesson, with its lesson type and objective numbers. No objective left unmapped and no lesson without an objective (foundation lessons are marked as such).
- **Titles and summaries in our own words**, never the vendor's wording copied.
- **Settled accuracy points:** leave this empty except for what the official document itself states. Anything you'd normally assume goes under "Open accuracy questions" instead.
- **Design decisions:** write only "Standard explorer template (commit `<hash>`), unchanged", with the hash from step 2. List no design decisions.

## 6. Owner gate: decisions

Bring the owner the decisions only they can make, each with your recommendation:
- version scope (one exam or two)
- lesson grouping into units
- anything in the template's "Always ask the owner" list

Keep it short. Then wait, and update the spec with the answers.

## 7. Reviewer check of the spec

Run the `site-reviewer` on the draft and **wait for its result**. Tell it this is a **new-site spec review**: there's no review brief yet, so it reviews against the official objectives in `reference/` and these checks:
- every objective is covered, with the right numbers
- wording is our own
- no fact is asserted that the objectives document or a cited source doesn't support
- open questions are flagged, not guessed
- the "Always ask the owner" section is present
- the design section names the template commit and adds no design decisions
- nothing from another exam is left in the per-site files (`data/`, `docs/`), apart from the template's sample lesson until the first real one

**CHANGES:** fix and send it back to the same reviewer with SendMessage, three rounds at most. **ASK-OWNER:** go back to the owner gate.

## 8. Draft the review brief

Write `docs/review-brief.md` from `review-brief-template.md` in this skill's folder, filled in from the approved spec: the site, sources of truth, what to check per kind of change, evidence, budgets (mark them "to set after the first live measurement" if there's nothing live yet). The always-ask list points to the spec's section instead of copying it. Show the owner the draft and write it only after they say yes.

## 9. Set up the repo

Most of this is already in the template. Check each item and add or change only what's missing:
- `.gitignore` lists `.review/`.
- `CLAUDE.md` describes this site, not the template, and has the line: "For any change, use /site-team:ship-change. docs/build-spec.md is the source of truth; docs/review-brief.md says what the reviewer checks. Never push without the owner's OK. Measure loading on HTTP/2 or live, never a local HTTP/1.1 server."
- `.claude/settings.json` has `"permissions": {"ask": ["Bash(git push *)", "Bash(git push)"]}`.
- `.vercelignore` keeps private files off the live site: `docs/`, `.claude/`, `.review/`, `reference/`, `scripts/`, `.githooks/`, `CLAUDE.md`, `README.md`, `TEMPLATE.md` and any other non-site files.
- `README.md` describes this site, and says changes go through `/site-team:ship-change`.
- `data/site.js`, `data/objectives.js` and `data/catalog.js` hold this site's name, exams and objectives (the sample lesson stays, step 4). Then run `node scripts/site.mjs && node scripts/hero.mjs && node scripts/preload.mjs && node scripts/validate.mjs`; it must print OK.
- Commit locally. Show the owner the diff, and push only after their yes.

## 10. Connect hosting

Walk the owner through linking the repo to Vercel. They do it in their browser:
1. In Vercel: **Add New → Project**, then **Import** the `<name>` repo (if it isn't listed, use **Adjust GitHub App Permissions** to give Vercel access to it).
2. **Framework Preset:** Other. **Build Command:** none (turn the override on and leave it empty). **Output Directory:** the repo root (`.`). No environment variables.
3. **Deploy**, then send you the live URL.

Wait for the URL. Then check:
- the home page returns 200: `curl -s -o /dev/null -w '%{http_code}' <url>/`
- every private path returns 404: each entry in `.vercelignore` (for example `<url>/docs/build-spec.md`, `<url>/CLAUDE.md`, `<url>/scripts/validate.mjs`, `<url>/TEMPLATE.md`, `<url>/.claude/settings.json`)

If anything private returns 200, stop and tell the owner before anything else is pushed. Record the URL in the spec ("Live site") and in the brief's site line, commit, and include it in the next push the owner approves.

## 11. Hand over

Send one short report:
- what you set up: the GitHub repo, the live URL, and where the spec and brief are
- the template commit the site started from
- the decisions the owner made
- the open accuracy questions
- what the reviewer couldn't verify

Then recommend the first build: the site's first real lesson through `/site-team:ship-change`, replacing the sample lesson.
