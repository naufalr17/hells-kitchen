# The visual gate, in detail

Lessons from waves that passed every mechanical check and still shipped broken screens. All apply to the chef's self-QC and to the head chef's review.

## Axes of the capture script

Drive screenshots from tables, so a new value is one line: `WIDTHS` (at least one mobile, one desktop), `THEMES` (every state the app supports), `WHO` (every audience that sees a different screen). A missing axis is a class of defects you have no artifact for.

- **Themes.** Where the theme is an attribute on `<html>`, expect more states than you think: explicit light, explicit dark, and *absent = follow the OS* — stylesheets often define the explicit and the system case in separate blocks (`:root[data-theme='dark']` vs `:root:not([data-theme='light']):not([data-theme='dark'])` inside a media query), so a token can be right in one branch and wrong in the other. Verifying one theme is not verification; the manager opens the app in their own theme and finds what you never shot.
- **Audiences.** Signed-out is a different screen, not a subset: its own promos, a single sign-in CTA, no account pills, its own layout branch. It is also what every first-time visitor and every stakeholder clicking a demo link sees first.
- **Check the artifact, not the filename.** A `*-390.png` that is 1440 pixels wide proves nothing. Name theme and audience in the filename and assert the image dimensions.

## Before "fixing" dark mode, read the token

An inverted callout (`var(--ink)` on `var(--on-ink)`) is *meant* to paint light-on-dark; correctly tokened controls simply look lighter against pure black. Assert `getComputedStyle` values against the design tokens instead of trusting the eye, or you will fix the design system into a bug.

## Flush is broken too

Overlap checks miss controls stacked with a 0px gap, which read as broken anyway. Measure the gap between consecutive stacked controls and flag `gap <= 0`. Spacing belongs to the container (`gap` on the parent), never `margin:-Npx` on a child. A page root that renders a column of sections needs its own `display:flex; flex-direction:column; gap` — the shell's gap applies between the root and its siblings, not between the root's children. **A page root class with no CSS at all** is the worst instance: every section stacks flush, no max-width, no dock clearance, and the whole screen looks subtly wrong rather than obviously broken in one place. After any re-skin, check every page's root class against the stylesheets first.

## Two traps that corrupt the UI and your own probes

1. **`user === null` means signed-out only once the session has RESOLVED.** An auth store has three states (`loading`, `ready` with user, `ready` without). Treating "don't know yet" as "logged out" flashes the full signed-out UI at a paying member on every navigation ("it logs me out when I switch pages, then it comes back"). Gate signed-out affordances on `status === 'ready'`; hold neutral skeletons until then. This also corrupts screenshot probes: sampling inside the hydration window finds an empty main and null headers, and the obvious conclusion — "my harness is broken" — is wrong. Intermittent, state-dependent probe failures are a symptom to investigate, not noise to route around. Keep a committed check that logs in, navigates several routes, polls through hydration, and fails if a signed-out affordance appears.
2. **A `<button>` transcribed as an `<a>` silently loses UA-stylesheet defaults** — content centring (an avatar initial landing off-centre reads as "the profile picture is broken") and no-underline. Fix once on the class so it holds for any tag, then grep for the other instances; there are always several.

## Report

Attach the shots. State which axes were covered and which were not. "Looked fine" is a claim; a grid of named screenshots is evidence.

## Evidence must be inspectable

A screenshot nobody can read is not evidence. Attach PNGs at native resolution via the board's CLI/file path (`hermes kanban attach <task-id> <file>` on Hermes); base64 tool paths cap around 40 KB and silently degrade to thumbnails. A reviewer who cannot open the full image must re-render, not trust the thumbnail.
