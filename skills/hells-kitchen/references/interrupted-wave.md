# Surviving an interrupted wave

Chefs commit late, so an interrupt looks worse than it is: zero commits while most of the work sits uncommitted in the workspace.

1. `git status --short` every workspace before concluding anything was lost.
2. Snapshot each one verbatim: `git add -A && git commit -m "wip(<slice>): unreviewed snapshot — <why it stopped>"`.
3. Resume the session rather than re-sending the brief — a resumed chef keeps its context and its files. Tell it plainly the interruption was **not its fault** and name the snapshot as its restore point; otherwise it reasons about its own failure and defensively redoes finished work.
4. Diagnose before re-dispatching: chefs that started at different times but died at the same wall-clock second are one external event (gateway, network) — the same fan-out is safe to retry. Near-identical *durations* with staggered ends is a per-session timeout.

**Require an early commit.** In one wave of three, the two chefs holding ~190 lines each resumed cleanly; the third had spent its first stretch probing the app in a browser, so its snapshot was empty and the resume was a cold start. Brief the cadence explicitly — first code change committed within minutes, then each self-contained step — especially for slices that open with discovery.
