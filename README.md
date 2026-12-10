# claude-plugins

Claude Code plugins by SwarmPyaeSone. This repo is a plugin marketplace named `swarm-plugins`.

## site-team

A builder + reviewer workflow for exam-explainer websites.

- **`/site-team:ship-change <what to change>`:** the builder plans, a read-only reviewer checks the plan, the builder builds and gathers screenshots and measurements, the reviewer checks again (up to three rounds), and then it stops for your OK before pushing. After a push it confirms the commit reached GitHub and re-checks the live site.
- **`/site-team:new-site [exam or topic]`:** starts a new site from the private template `SwarmPyaeSone/explorer-template`, so every site has the same design. It asks at most three questions (the exam, who it's for, the name), creates the private repo from the template, finds the official objectives, drafts the spec and review brief with your decisions and a reviewer check, and walks you through linking the repo to Vercel. It builds no lessons, and pushes only after your OK.
- **`site-reviewer` subagent:** reviews independently against the site's `docs/review-brief.md`. It can run checks but never edits files.
- **Each site repo needs** `docs/review-brief.md` (what to check) and a build spec (usually `docs/build-spec.md`). If the brief is missing, the workflow offers to draft one from the template in `plugins/site-team/skills/ship-change/review-brief-template.md`.
- **`review-brief-template.md` exists in both skill folders** (`ship-change/` and `new-site/`), because each skill can only rely on files in its own folder. Keep the two copies the same.

### Use it

In a Claude Code session in the site's repo, describe the change:

```
/site-team:ship-change make the top bar fit on tablets
```

What happens, in order:

1. **Plan:** the builder writes a short plan.
2. **Reviewer:** the `site-reviewer` checks the plan against the site's brief.
3. **Build:** the builder makes the change and commits locally. It never pushes on its own.
4. **Evidence:** screenshots, measurements and the validator output go into `.review/<date>-<slug>/`, with a `report.md`.
5. **Reviewer again:** the same reviewer checks the evidence (up to three rounds).
6. **Report to you:** what changed, the reviewer's verdict, before and after numbers, and what wasn't checked.
7. **Push only after your OK.**
8. **Live check:** it confirms the push landed, then re-checks the live site, and the reviewer looks once more.

It stops and asks you about:
- design or taste choices
- anything on the brief's always-ask list
- disagreements with the reviewer it can't settle
- anything irreversible
- every push

## Install on any machine

In a terminal:

```bash
claude plugin marketplace add SwarmPyaeSone/claude-plugins
claude plugin install site-team@swarm-plugins
```

Then, in a Claude Code session, run `/plugin`, open **Marketplaces**, select `swarm-plugins` and turn on **auto-update**. It's off by default for marketplaces like this one.

No terminal? In the Claude desktop app, open a Claude Code session and ask Claude to install site-team from SwarmPyaeSone/claude-plugins. It can use the copy of Claude Code built into the app.

If the machine has no GitHub SSH key, set `CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1` in your shell profile, so installs and updates from inside a session use HTTPS.

## Set up a new site repo

Run `/site-team:new-site` in an empty folder; it does all of this. That folder becomes the site's repo itself, with no subfolder: the skill creates the private repo on GitHub, then clones it into the folder. New sites start from the private template `SwarmPyaeSone/explorer-template`, which already holds the engine, the design and most of the checklist below.

Before the first run on a Mac:
- `gh` (the GitHub CLI) must be installed and signed in, with an account that can see the private template: run `gh auth login`. Without that, `/site-team:new-site` stops; it never falls back to a new design.
- A Vercel account linked to GitHub. `/site-team:new-site` walks you through importing the repo into Vercel near the end, and records the live URL in the spec and brief. Until a site has a live URL, `/site-team:ship-change` won't ask to push.

The checklist, for reference:

- [ ] `docs/build-spec.md`: the source of truth for the site.
- [ ] `docs/review-brief.md`: what the reviewer checks. If it's missing, the first `/site-team:ship-change` run offers to draft it from the template.
- [ ] `.review/` in `.gitignore`.
- [ ] This line in `CLAUDE.md`: "For any change, use /site-team:ship-change. docs/build-spec.md is the source of truth; docs/review-brief.md says what the reviewer checks. Never push without the owner's OK. Measure loading on HTTP/2 or live, never a local HTTP/1.1 server."
- [ ] `.claude/settings.json` with `"permissions": {"ask": ["Bash(git push *)", "Bash(git push)"]}`, so every push asks first.
- [ ] Keep `docs/`, `.claude/`, `.review/`, `reference/`, `scripts/`, `CLAUDE.md`, `README.md` and other non-site files off the live site. On Vercel, list them in `.vercelignore`. GitHub Pages ignores that file, so publish from a branch or folder without them. After the first push, check that each one returns 404 live.
- [ ] A short `README.md`: what the site is, and that changes go through `/site-team:ship-change`.
- [ ] The repo linked to Vercel (framework Other, no build command, output the repo root), and the live URL in the spec and brief.

## Updating

The plugin has no `version` field on purpose: installs follow the latest commit. Push to `main`, and every machine with auto-update on picks it up at its next session. Run `/reload-plugins` to apply an update mid-session. Without auto-update, run `claude plugin update site-team@swarm-plugins`.

`/site-team:ship-change` checks for a newer version before every change, so auto-update is optional.

If you ever add a `version`, bump it on every change, or machines won't update.

## Public repo rules

Everything here is public. Keep only generic files in it: no company or client detail, no site-specific briefs or specs (those stay in each site's own repo), and no secrets.

## Licence

MIT, see [LICENSE](LICENSE).
