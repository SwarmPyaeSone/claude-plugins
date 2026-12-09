# claude-plugins

Claude Code plugins by SwarmPyaeSone. This repo is a plugin marketplace named `swarm-plugins`.

## site-team

A builder + reviewer workflow for exam-explainer websites.

- **`/site-team:ship-change <what to change>`:** the builder plans, a read-only reviewer checks the plan, the builder builds and gathers screenshots and measurements, the reviewer checks again (up to three rounds), and then it stops for your OK before pushing. After a push it confirms the commit reached GitHub and re-checks the live site.
- **`site-reviewer` subagent:** reviews independently against the site's `docs/review-brief.md`. It can run checks but never edits files.
- **Each site repo needs** `docs/review-brief.md` (what to check) and a build spec (usually `docs/build-spec.md`). If the brief is missing, the workflow offers to draft one from the template in `plugins/site-team/skills/ship-change/review-brief-template.md`.

## Install on any machine

In a terminal:

```bash
claude plugin marketplace add SwarmPyaeSone/claude-plugins
claude plugin install site-team@swarm-plugins
```

Then, in a Claude Code session, run `/plugin`, open **Marketplaces**, select `swarm-plugins` and turn on **auto-update**. It's off by default for marketplaces like this one.

No terminal? In the Claude desktop app, open a Claude Code session and ask Claude to install site-team from SwarmPyaeSone/claude-plugins. It can use the copy of Claude Code built into the app.

If the machine has no GitHub SSH key, set `CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1` in your shell profile, so installs and updates from inside a session use HTTPS.

## Updating

The plugin has no `version` field on purpose: installs follow the latest commit. Push to `main`, and every machine with auto-update on picks it up at its next session. Run `/reload-plugins` to apply an update mid-session. Without auto-update, run `claude plugin update site-team@swarm-plugins`.

`/site-team:ship-change` checks for a newer version before every change, so auto-update is optional.

If you ever add a `version`, bump it on every change, or machines won't update.

## Public repo rules

Everything here is public. Keep only generic files in it: no company or client detail, no site-specific briefs or specs (those stay in each site's own repo), and no secrets.

## Licence

MIT, see [LICENSE](LICENSE).
