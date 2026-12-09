# Review brief: <site name>

What the site-reviewer and /site-team:ship-change need to know about this repo. Keep it short; the detail lives in the build spec. Lessons are added only with the owner's OK.

## The site
- <One or two lines: what the site teaches, which exam and exam versions with their dates, how many lessons, the stack, the live URL and how it deploys.>
- Audience: <who uses it>. Accuracy matters more than polish.

## Source of truth
- `docs/build-spec.md`: the whole build spec.
- <Data files that are authoritative: catalog, objectives, shared scenario or network data.>
- <Reference material: official exam objective documents, approved mockups. Check the exact objective wording before tagging anything.>

## Always ask the owner (never decide alone)
- Any design or visual choice: new layouts, colours, fonts, new illustrations or models, new UI patterns.
- Changes to shared data (the catalog's badges or objective mapping, shared scenario or network data) or to lesson scope (adding, removing, merging lessons).
- New dependencies, external services, fonts, analytics or anything that sends data off the site.
- Pushing, deploying, deleting content, rewriting git history.
- Trade-offs between speed and features (e.g. accepting a slower page).

## What to check, by kind of change

### Lesson content (new or changed lessons)
- Spec sections: <content rules, settled accuracy points, shared data, the lesson's unit>.
- Every command output, symptom, default value and number matches a settled point or a real-system fact you can state. If it's unsure, flag it; don't pass it.
- Troubleshooting symptoms are what the real system would show.
- Sample values are labelled; documentation ranges or example names are used; no copied vendor text, screens or exam questions.
- Objective tags and version chips match the official objective documents.

### Engine or shared code
- Spec sections: <engine patterns, design decisions>.
- Behaviour unchanged in every lesson that uses the code: the validator, plus a sweep of affected lessons.

### UI, layout or styling
- Spec sections: <home page and site chrome, design decisions, themes>.
- Compare with the approved mockup or the previous screenshots. Both themes, 390 px and 1280 px, reduced motion, keyboard focus, AA contrast, no overflow, clipping or overlaps.

### Performance-sensitive changes (fonts, loading, new assets)
- Spec section: <loading and performance>.

## Evidence the builder must collect
- **Any UI change:** screenshots of every affected page at 1280 px and 390 px, light and dark; one reduced-motion shot; the before and after states of interactive parts.
- **Lesson changes:** each changed lesson at 1280 and 390, dark and light, stepped through; the steps whose output changed, close up.
- **Wide or shared changes:** the full sweep (every lesson × 1280/390 × light/dark + reduced motion) with counts of overlaps, overflow, clipping and console errors.
- **Every change:** validator output, `git status`, the commit list.

## Budgets and how to measure
- Measure on HTTP/2: the live site, or a local HTTP/2 server with compression like the host's. **Never** draw conclusions from a local HTTP/1.1 server.
- Setup: 390 px, 4× CPU, Chrome Slow 4G, cache off, median of 5, with a "before" taken the same way.
- Live budgets: <home ≤ x s; lessons no slower than their current values + 0.1 s; list the current numbers>.

## Live checks after a push
- `git fetch`, then confirm `origin/main` equals local HEAD.
- Home and two lessons load with no console errors; every new asset returns 200.
- Live numbers per the budgets above.

## Lessons learned
- A push isn't done until `git fetch` shows it on origin.
- A local HTTP/1.1 server can give the wrong answer on loading questions; only HTTP/2 or live numbers count.
- Search the whole repo before concluding something doesn't exist.
- "I believe" isn't evidence; check what actually happens.
- Mockups contain placeholders. Use real names, counts and paths from the data, and list the placeholders.
- Copy says "realistic" output, never "real".
