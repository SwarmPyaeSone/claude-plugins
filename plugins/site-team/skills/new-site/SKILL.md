---
name: new-site
description: Start a new exam-explainer website. It asks the owner what to build, finds the official exam objectives, drafts the build spec with the owner's decisions, has the site-reviewer check it, drafts the review brief, and sets up the repo. It stops before any lesson is built. After that, every change goes through /site-team:ship-change.
argument-hint: [exam or topic, e.g. "CompTIA Network+"]
disable-model-invocation: true
---

# Start a new site

The topic: **$ARGUMENTS** (if empty, ask for it in step 2)

You are the builder. The `site-reviewer` subagent from this plugin is your reviewer; it may be listed as `site-team:site-reviewer`. The owner is the person running this session. Your job here is to produce a spec good enough to build from, not to build anything. Work through the steps in order, and never push or create anything public without the owner's OK.

## 0. Get ready

- **Check the plugin is current.** Run `claude plugin update site-team@swarm-plugins`. If `claude` isn't on PATH, use the copy bundled with the Claude app. If it updated, tell the owner to run `/reload-plugins` and then start again. If the check fails (offline, no access), say so in one line and carry on with the installed version.
- **Check where you are.**
  - If `docs/build-spec.md` already exists, stop: this site already has a spec. Tell the owner to use `/site-team:ship-change` instead.
  - If the folder isn't empty, list what's in it and ask whether to start here or in a new folder.
  - If it isn't a git repo, run `git init` locally. Don't create any GitHub repo yet.

## 1. Ask the owner what to build

Ask in one round (with a question tool if there is one; at most four questions), each with your recommendation:

1. **The exam or topic**, if `$ARGUMENTS` didn't say: vendor, exam name, and the code if the owner knows it.
2. **Who it's for**, and whether it's public (affects hosting and licences).
3. **Reuse an existing site's engine?** If yes, the local path of that site's repo (read only; you never change it). Recommend yes when one exists: it saves the most work.
4. **Site name and hosting.** Default recommendation: a short name like "<Exam> Explorer", hosted on Vercel Hobby (free, non-commercial use only).

## 2. Get the official objectives

- Find the vendor's **current** official exam objectives document on the vendor's own site. Confirm the exam code, the version, and the dates (launch date, retirement date of the previous version) from the vendor's pages. **Never from memory.**
- If a version change falls within about six months, tell the owner and ask whether to cover both versions, blended with badges and a version switch the way CCNA Explorer does, or only one.
- Download the document into `reference/`. If the download needs a form, a login or is blocked, ask the owner to save it into `reference/` and wait.
- Read it fully: domains, their exam weights, every objective and sub-point. Note the source URLs; they go into the spec.

## 3. If an engine is reused, decide what to take

- Read the source repo's `docs/build-spec.md`, `README.md` and code, **read only**.
- Make two lists:
  - **reusable:** engine, lesson types, kits, libraries, validator, design system, fonts, page chrome
  - **topic-specific:** lessons, catalog, shared network or scenario data, settled accuracy points, exam data
- Recommend what to copy. Copy, don't link, so the two sites can never break each other. The owner decides.

## 4. Draft the spec

Write `docs/build-spec.md` using `build-spec-template.md` in this skill's folder:
- Fill in every section you can from the objectives and the owner's answers.
- **Lesson list:** every objective mapped to at least one lesson, with its lesson type and objective numbers. No objective left unmapped and no lesson without an objective (foundation lessons are marked as such).
- **Titles and summaries in our own words**, never the vendor's wording copied.
- **Settled accuracy points:** leave this empty except for what the official document itself states. Anything you'd normally assume goes under "Open accuracy questions" instead.
- **Design:** if the engine is reused, inherit its design decisions as the default; mark every new visual choice as an open decision.

## 5. Owner gate: decisions

Bring the owner the decisions only they can make, each with your recommendation:
- the site name
- version scope
- lesson grouping into units
- which reused parts to keep
- any new design choices
- anything in the template's "Always ask the owner" list

Keep it short. Then wait, and update the spec with the answers.

## 6. Reviewer check of the spec

Run the `site-reviewer` on the draft and **wait for its result**. Tell it this is a **new-site spec review**: there's no review brief yet, so it reviews against the official objectives in `reference/` and these checks:
- every objective is covered, with the right numbers
- wording is our own
- no fact is asserted that the objectives document or a cited source doesn't support
- open questions are flagged, not guessed
- the "Always ask the owner" section is present
- nothing topic-specific was copied from a reused site (for example, the other exam's objectives or network data)

**CHANGES:** fix and send it back to the same reviewer with SendMessage, three rounds at most. **ASK-OWNER:** go back to the owner gate.

## 7. Draft the review brief

Write `docs/review-brief.md` from `review-brief-template.md` in this skill's folder, filled in from the approved spec: the site, sources of truth, what to check per kind of change, evidence, budgets (mark them "to set after the first live measurement" if there's nothing live yet). The always-ask list points to the spec's section instead of copying it. Show the owner the draft and write it only after they say yes.

## 8. Set up the repo

- `.gitignore` with `.review/`.
- `CLAUDE.md` with: "For any change, use /site-team:ship-change. docs/build-spec.md is the source of truth; docs/review-brief.md says what the reviewer checks. Never push without the owner's OK. Measure loading on HTTP/2 or live, never a local HTTP/1.1 server."
- `.claude/settings.json` with `"permissions": {"ask": ["Bash(git push *)", "Bash(git push)"]}`.
- Keep private files off the live site. On Vercel: a `.vercelignore` listing `docs/`, `.claude/`, `.review/`, `reference/`, `scripts/`, `CLAUDE.md`, `README.md` and any other non-site files. Note in the brief that they must return 404 after the first push.
- If an engine is reused: copy only the parts the owner approved, removing the other site's lessons, catalog, exam data and scenario data. Run its validator if one came with it, to prove the empty shell still passes.
- A short `README.md`: what the site is, and that changes go through `/site-team:ship-change`.
- Commit locally. **Don't create a GitHub repo or push.** Ask the owner whether to create one (private by default) and wait.

## 9. Hand over

Send one short report:
- what you set up, and where the spec and brief are
- the decisions the owner made
- the open accuracy questions
- what the reviewer couldn't verify

Then recommend the first build: a single **pilot lesson** through `/site-team:ship-change`, to settle the look and the engine on one real lesson before building the rest.
