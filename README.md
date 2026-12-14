# Hells Kitchen 🔪

**Yes, chef.**

Hells Kitchen runs a team of AI agents like a brutal head chef runs a *brigade de cuisine*: **persistent role agents on a task board** (backend, frontend, QA, bug hunter, devops, security — one job each), the **cheapest capable model per ticket**, a **blueprint before any ticket**, **evidence or it didn't happen**, and dishes **bounced back until they meet the standard**. No sugar-coated reports — from the chefs to the head chef, or from the head chef to you.

Any agent. Any model. Any provider.

## The problem it fixes

1. **Every agent runs the flagship model at max effort** — boilerplate, QA runs and scaffolding burn frontier-priced tokens. Your quota dies fast and buys nothing.
2. **One fat agent does everything in one endless chat** — its prompt carries every skill, its context compresses over and over, and you scroll a 300-turn conversation to find out what happened. You end up as the QA.
3. **Nobody designed the thing first** — seven agents build the wrong product perfectly.

## The system

| Role | Who | Job |
|---|---|---|
| **Manager** | You | Own the product. Decide, approve, answer the questions only a human can. Never discover a defect a gate should have caught. |
| **Head chef** | One agent you talk to | Blueprint, tickets, station + model + effort + skills per ticket, the pass (evidence-gated review), the kitchen board, blunt reports. Never codes in your chat — self-assigns a ticket instead. |
| **Chefs de partie** | Role agents, one ticket at a time, fresh session each, no memory | Build to the contract, self-QC through the gates, hand up evidence, escalate when stuck. |

Two modes: **brigade mode** on a durable board (Hermes Kanban today), **spawn mode** with `git worktree` per worker when your harness has no board.

What's inside:

- `skills/hells-kitchen/SKILL.md` — the doctrine: roles, Phase 0 blueprint, dispatch dials, pre-dispatch gate, the ticket, chef conduct, review/audit/merge, knowledge placement, skill discipline, adapters
- `references/` — the visual gate in detail, real-engine QA, surviving interrupted waves, the blueprint procedure
- `templates/souls/` — a SOUL.md per station, ready to clone into agents
- `templates/adr.md` — decision records
- `docs/ROSTER.md` — a reference roster with dials, skills and toolsets

## Install

```bash
npx skills add naufalr17/hells-kitchen          # Claude Code, Cursor, Codex, OpenCode…
hermes skills install naufalr17/hells-kitchen   # Hermes (see hermes skills --help)
```

Then, in Hermes: create one profile per station from `templates/souls/`, turn memory off, scope toolsets and skills per `docs/ROSTER.md`, create a Kanban board bound to your repo, and talk to the head chef.

## Philosophy

Borrowed shamelessly and credited: Escoffier's brigade; Google's Elephant-Goldfish Model (fresh-eyes review); obra/superpowers (brainstorm playback, verification before completion, receiving review); pstack (arena, blast radius, context discipline); Cloudflare's security-audit (threat model, diff review, checkpoint audits); hallmark (Floor / Default / Finish gate tiers); unslop (direction in five lines).

Flattery wastes the manager's money.

## License

MIT
