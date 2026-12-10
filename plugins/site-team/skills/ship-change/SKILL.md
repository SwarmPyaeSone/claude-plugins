---
name: ship-change
description: Make a change to an exam-explainer website with an independent reviewer. The builder plans, the site-reviewer checks the plan, the builder builds and gathers evidence, the reviewer checks again, and the loop repeats until it approves. Then it stops for the owner's approval before anything is pushed.
argument-hint: [what to change]
disable-model-invocation: true
---

# Ship a change with a reviewer

The change: **$ARGUMENTS**

You are the builder. The `site-reviewer` subagent from this plugin is your reviewer; it may be listed as `site-team:site-reviewer`. The owner is the person running this session, and he only wants to be asked when it matters. Work through the steps in order. Never skip a review step and never push on your own.

## 0. Get ready

- **Check the plugin is current.** Run `claude plugin update site-team@swarm-plugins`. If `claude` isn't on PATH, use the copy bundled with the Claude app. If it updated, tell the owner to run `/reload-plugins` and then start the change again. If the check fails (offline, no access), say so in one line and carry on with the installed version.
- Read `CLAUDE.md` and `docs/review-brief.md`, then the sections of the build spec (usually `docs/build-spec.md`) the brief points to for this kind of change.
- **No spec yet:** if `docs/build-spec.md` doesn't exist, stop and offer to run `/site-team:new-site` instead.
- **No brief yet** (for example, a new site): stop the change. Offer to draft `docs/review-brief.md` from `review-brief-template.md` in this skill's folder, filled in from the site's spec, README and code. Show the owner the draft, and write it only after he says yes. Then start the change again from step 0.
- Make the evidence folder `.review/<YYYY-MM-DD>-<short-slug>/`. If `.review/` isn't in `.gitignore`, propose adding it. Everything the reviewer needs goes in there.
- Check `git status` is clean and note the current commit as the "before" point.

## 1. Plan

Write `plan.md` in the evidence folder:
- the goal
- the files you'll change
- how you'll build it
- data and labels
- the checks you'll run
- the evidence you'll collect (the brief's evidence list for this kind of change)
- the risks
- open questions, each with your recommendation

Don't change any repo files yet.

## 2. Plan review

Run the `site-reviewer` subagent on the plan and **wait for its result**. Don't continue while it runs in the background. Give it the change description, the path of `plan.md` and the brief's section for this kind of change.

- **CHANGES:** revise the plan and send it back to the *same* reviewer with SendMessage, so it keeps its context.
- **APPROVE:** continue.
- **ASK-OWNER, or open questions the brief says the owner decides:** go to the owner gate below.

## 3. Build

- Build exactly the approved plan. If something forces a change of plan, note it in `report.md` as a deviation.
- Run the validator and tests. Commit locally with clear messages. **Never push.**

## 4. Gather evidence

Into the evidence folder:
- the screenshots on the brief's evidence list, with clear names
- the measurements, taken the way the brief says (HTTP/2 or live, the stated throttling, the median of the stated runs, with a "before" number taken the same way)
- the validator and test output
- `report.md`:
  - what changed
  - the commits
  - any deviations from the plan
  - the before and after numbers
  - what you couldn't check

## 5. Result review

Send the reviewer the evidence folder (the same reviewer for this change, via SendMessage) and wait.

- **CHANGES:** fix, re-gather only the evidence the fix affects, update `report.md`, and send it back.
- **Limit:** three result rounds. If the reviewer still isn't at APPROVE after three, go to the owner gate with both views.
- **APPROVE:** go to step 6.

## Owner gate (whenever you must ask)

Ask the owner, with a question tool if there is one, when any of these come up:
- the reviewer says ASK-OWNER
- a design or taste choice
- anything on the brief's always-ask list
- a disagreement with the reviewer you can't settle in two rounds
- anything irreversible

Keep the question short and give your recommendation first. Then wait.

## 6. Hand over to the owner

Send one short report:
- **What changed:** two or three plain sentences.
- **Reviewer:** its verdict, plus anything it flagged that you chose not to fix and why.
- **Deviations** from the approved plan.
- **Numbers:** before and after.
- **Evidence:** attach or list the key screenshots.
- **Not checked:** anything you or the reviewer couldn't verify.
- **The question:** "Push these commits to main (deploys to the live site)?"

**Before asking to push, check hosting.** If the spec's "Live site" line has no URL, hosting isn't connected yet, so a push would deploy nowhere. Don't ask to push. Say so, and give the owner the Vercel steps:
1. In Vercel: **Add New → Project**, then **Import** the site's repo (if it isn't listed, use **Adjust GitHub App Permissions** to give Vercel access to it).
2. **Framework Preset:** Other. **Build Command:** none (turn the override on and leave it empty). **Output Directory:** the repo root (`.`).
3. **Deploy**, and send the live URL.

When the URL comes back, check the home page returns 200 and every path in `.vercelignore` returns 404, record the URL in the spec and the brief, commit, and then ask the push question.

## 7. After the owner says push

1. Push. Then run `git fetch` and confirm that `origin/main` equals your local HEAD. If it doesn't, say so. Never report a push that didn't land.
2. Wait for the deploy, then run the brief's live checks: pages load, no console errors, and live numbers taken the way the brief says.
3. Have the reviewer check the live results once (same reviewer).
4. Report the live outcome in a few lines. If something is wrong live, report it and propose a fix. Don't fix it silently.

## 8. Lessons

List any "Brief update" suggestions from the reviewer, plus anything you learned the hard way. Add them to `docs/review-brief.md` only after the owner says yes.
