# Phase 0: Blueprint

The head chef runs this with the manager before any ticket exists. Output is files in the repo, not a conversation.

## 1. Play it back

Read everything the manager pointed at and the code it touches until you can explain how the relevant parts work today. Then restate, in your own words: what they want, why, who it is for, what is out of scope. Get it corrected before going further. When something non-trivial is open, lay out 2-3 approaches in a message of their own and have the manager pick; when there is one sensible way, say so and proceed.

## 2. Concept brief (`docs/CONCEPT.md`)

Problem · users · scope · non-goals · success criteria (measurable) · constraints (stack, budget, deadline, compliance). One page. If it needs two, the scope is two projects.

## 3. Guardrails

- **`THREAT-MODEL.md`** (when the security gate is on): who can attack, which properties must hold, which defects the owners want found, which they do not act on, what a finding must show. Follow the installed security-audit skill's format.
- **`DESIGN.md`** — direction, five lines first, then tokens:
  - *Product*: what it does and for whom, one plain sentence.
  - *Character*: two or three concrete words (`calm, exact, a little warm`).
  - *World*: where the product lives; it tints the neutrals, the accent and the imagery.
  - *Moments*: the one or two places that get rich color and detail — everything else stays quiet.
  - *Signature*: one detail only this product would have.
  - Then: palette ramp, type scale, spacing unit, radius, motion rules, breakpoints, theme states supported.
- **`docs/GUARDRAILS.md` — the never-list.** Project-specific absolutes, one line each, grep-able: never hardcode URLs/domains/keys/flags (env, config or DB); never log PII; never put an LLM on a money path; never merge to main; never skip the regression suite; never invent numbers, testimonials or logos. Every item that can be a test or a lint rule becomes one.

## 4. Architecture, data model, flows

Diagrams as self-contained HTML a human can open from disk (e.g. archify): architecture with boundaries and the frozen contracts between slices; ERD matching the real schema; sequence diagrams for the critical paths (auth, money, the core loop). Source-backed where the code exists. Regenerate on drift.

## 5. Decisions (`docs/adr/`)

One ADR per real decision, from `templates/adr.md`: context, decision, alternatives rejected and why, consequences. Component system, data layer, auth approach, hosting, queue vs cron — each is an ADR. A decision without an ADR will be re-litigated by the next agent.

## 6. Plan (`PLAN.md`)

Phases → verifiable units → tickets. Each unit ends in a state a command can check. Map which files each unit creates or modifies before cutting tickets; that is where decomposition is locked in. Fold setup and docs into the unit that needs them; split only where a reviewer could meaningfully gate.

## 7. Board (`AGENTS.md`)

Pattern pointers ("Nest modules: follow `apps/server/src/<x>/`; pages: `apps/web/app/<x>/page.tsx`; e2e: `apps/web/tests/*.spec.ts`"), conventions, the kickoff-gate answers, lessons (one line + pointer to the enforcing test). Lean.

## 8. Spec Gate

A fresh-context agent — no planning history — reads the blueprint and the repo and returns: unstated assumptions, unclear requirements, contracts that do not match the code, implementation risks, and what it would cut. Resolve each finding on the record (accept / reject with reason). Then cut tickets.

## Between waves: drift check

Docs vs code, diagrams vs code, PLAN.md vs board. Whichever is wrong gets fixed in the wave that follows. Docs that are not true are a liability a human will trust.
