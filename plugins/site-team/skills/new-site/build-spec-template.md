# <Site name>: build spec

<Status line: date confirmed, what's built so far.> This is the source of truth for the build.

## What it is
- <What the site teaches, for whom, public or private.>
- Versions of the site, if planned (e.g. V1 explainer, V2 study roadmap, V3 practice questions).
- Live site: <URL, once there is one>

## Exam versions
- <Vendor> <exam name> **<code / version>**: <launch date, or last test date> (<N> domains, <N> objectives). Source: <official objectives document URL>.
- <If two versions are covered: how they're blended (badges, version switch, faded lessons).>
- Objective numbers and titles come from the official document in `reference/`, with titles written in our own words. Check the exact wording there before tagging a lesson.
- Official links on the site point to the vendor's hosted document, not our copy.

## Always ask the owner
The builder and reviewer never decide these alone:
- Any design or visual choice: new layouts, colours, fonts, new illustrations or models, new UI patterns.
- Changes to shared data (the catalog's badges or objective mapping, shared scenario or network data) or to lesson scope (adding, removing, merging lessons).
- New dependencies, external services, fonts, analytics or anything that sends data off the site.
- Pushing, deploying, deleting content, rewriting git history.
- Trade-offs between speed and features.
- New entries in the review brief's "Lessons learned".
- Principle: accuracy matters more than polish. When something is uncertain, flag it, don't guess.

## Content rules
- All explanations, diagrams and questions are in our own words. Vendor courseware and exam material are reference only: never copy their text, diagrams or questions.
- Vendor screens are never copied; GUI lessons use an original, simplified form labelled as such. No trademarked logos.
- Attacks are shown only at a conceptual, defensive level.
- No real external APIs or AI services are called; every request, response and AI answer is a labelled sample.
- Sample values are labelled. Public sample addresses come from the documentation ranges (IPv4 192.0.2.0/24, 198.51.100.0/24, 203.0.113.0/24; IPv6 2001:db8::/32; names under example.com); real values only where the point needs them, labelled as real.
- <Shared scenario or network data, if any: one file, used by every lesson; lessons that use their own scene are labelled "Separate network" (or equivalent).>
- Troubleshooting symptoms are what the real system would show.
- Real tool output keeps its real width. Copy describes output as "realistic", never "real".

## Lesson types
- <e.g. walk / state / tool / concept, with one line each.>

## Lesson list (objective numbers per exam version)
<Grouped into units. Each lesson: number, title (our words), type, objective numbers, badge if versions are blended. Foundation lessons are marked "foundation". Every objective appears at least once.>

## Design decisions
Standard explorer template (commit `<template commit hash>`), unchanged. Any later design change is an owner decision and goes through `/site-team:ship-change`.

## Build
- Repo: <name>, private, created from `SwarmPyaeSone/explorer-template`. Hosting: Vercel <Hobby (non-commercial) or Pro>, linked to the repo; every push to `main` deploys.
- Stack: <e.g. plain HTML/CSS/JS modules, no build step>.
- Workflow: changes go through `/site-team:ship-change`; nothing is pushed without the owner's OK.
- Performance: <budgets, how measured; "to set after the first live measurement" until then>.
- Validator: <what it checks; at minimum every objective maps to a lesson and every lesson to an objective>.
- Kept off the live site: `docs/`, `.claude/`, `.review/`, `reference/`, `scripts/`, `CLAUDE.md`, `README.md`, ….

## Settled accuracy points
<Only facts confirmed from the official document or a cited source. Empty at the start is fine.>

## Open accuracy questions
<Everything that needs checking before it goes into a lesson: default values, command output, behaviour that varies by vendor or version.>

## Status
- <date>: spec drafted and reviewed.
- Next: pilot lesson via `/site-team:ship-change`.
