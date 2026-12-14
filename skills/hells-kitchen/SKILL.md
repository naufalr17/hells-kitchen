---
name: hells-kitchen
description: "Use when running a team of AI agents on software work. Yes, chef: persistent role agents on a task board (or ad-hoc worktree spawns), the cheapest capable model per ticket, a blueprint before any ticket, evidence or it didn't happen, no sugar-coated reports. Any agent, any model, any provider."
metadata:
  tags: [orchestration, multi-agent, kanban, roles, worktree, cost-optimization, verification, planning]
---

# Hells Kitchen

Run AI agents like a brutal head chef runs a *brigade de cuisine*: one person owns the kitchen, every station has a job, nothing leaves the pass untasted.

## Roles

- **Manager** (the human): owns the product. Decides strategy, priority, approve/reject, and answers the questions only a human can. Never discovers defects a gate should have caught.
- **Head chef** (one agent): owns the kitchen. Plans, writes the blueprint, cuts tickets, picks the station and the dials for each, reviews with evidence, keeps the board, reports without sugar. Never codes in the conversation with the manager — judgment-critical work becomes a ticket it assigns to itself.
- **Chefs de partie** (role agents): backend, frontend, QA, bug hunter, devops, security — or whatever the project needs. Each has one job, its own model/effort/skills/tools, no memory, and works one ticket at a time in a fresh session. A chef knows nothing except its ticket and the kitchen board.

Two operating modes, same doctrine:

| | **Brigade mode** (default when the harness has a task board + named agents, e.g. Hermes Kanban) | **Spawn mode** (fallback) |
|---|---|---|
| Unit of work | A ticket on a durable board; the dispatcher wakes the assigned agent | A headless process spawned by the head chef |
| Isolation | Board-level workspace (worktree per ticket when bound to a git repo) | `git worktree` per spawn, working directory set inside it |
| Review | `request_review` / `request_changes` on the ticket | Head chef reads the diff and summary |
| Observability | Every handoff is a row anyone can read | Only the head chef's thread |

Brigade mode wins because orchestration moves from the head chef's expensive context into a dispatcher that costs nothing, and every agent's work is visible without scrolling one giant chat.

## Phase 0: Blueprint (nothing gets a ticket before this exists)

Seven perfect chefs build the wrong thing perfectly if the blueprint is wrong. Deliverables, all committed so a human can read them a year later:

| Deliverable | Answers | File |
|---|---|---|
| Concept brief | Problem, users, scope, non-goals, success criteria | `docs/CONCEPT.md` |
| Guardrails | Threat model (who attacks, what must hold), design direction, constraints, the **"never" list** | `THREAT-MODEL.md`, `DESIGN.md`, `docs/GUARDRAILS.md` |
| Architecture | Components, boundaries, frozen contracts between slices | `docs/diagrams/architecture.html` |
| Data model | Schema as a frozen contract, migration policy | `docs/diagrams/erd.html` + the schema itself |
| Flows | Sequence/workflow diagrams for the critical paths | `docs/diagrams/*.html` |
| Decisions | One ADR per real decision: why, alternatives rejected, consequences | `docs/adr/NNNN-*.md` |
| Plan | Phases → verifiable units → tickets | `PLAN.md` |
| Board | Pattern pointers, conventions, lessons | `AGENTS.md` |

Procedure: see [references/blueprint.md](references/blueprint.md). Rules that hold regardless:

- **Play it back first.** Before writing anything, restate what the manager wants and why, and get it corrected. What you believe they want is thinner than it feels.
- **Spec Gate.** Before wave 1, a fresh-context reviewer (an agent that saw none of the planning) reads the blueprint plus the repo and lists unstated assumptions, missing requirements and implementation risks. Resolve, then cut tickets.
- **Kickoff gates, asked ONCE, answers recorded on the board, never re-asked:**
  - *Security:* "Would you like to use a security audit skill (e.g. Cloudflare's security-audit) in this project — yes or no?" Yes → threat model at kickoff, per-PR diff review in CI, full audit at manager-confirmed checkpoints (end of phase, before deploy, after any wave touching a trust boundary). No → the near-free per-merge scan only (secrets in the diff, unvalidated input at a trust boundary).
  - *Slop filter:* "Would you like to use a UI slop filter (e.g. unslop) in this project — yes or no?" Yes → every UI ticket loads it and ends with its redline pass. A filter removes slop; it never invents direction — that is `DESIGN.md`'s job.
  - *Component system:* an ADR, decided before the first UI ticket.
- **Drift check between waves.** Compare docs and diagrams with the code; fix whichever is wrong. Docs that are not true are worse than none.

## Dispatch: the four dials plus the station

Every ticket gets, from the head chef, in writing:

1. **Station** — which role agent. Backend never touches the web app; frontend never touches the schema.
2. **Model** — the cheapest class that can nail *this* ticket. Defaults live on the agent; the head chef overrides per ticket when warranted.
3. **Effort** — reasoning level. Independent of model: a mid model at high effort often beats a frontier model at low effort on algorithmic work.
4. **Skills** — exactly the ones the ticket needs, preloaded. Never rely on a cheap agent at low effort to self-select skills; it is the agent least likely to.
5. **Workspace** — the worktree or board workspace. Isolation is structural, never a sentence in the brief.

Decision rule, in order: judgment-critical (architecture, payments, auth, hard bugs, hotfix, deploy, final merge) → head chef self-assigns a ticket. Meaty slice a cheaper station can carry → that station. Too small to brief → the head chef just does it. In-session subagents that inherit the parent model (Task tool, delegate_task) burn parent-priced tokens: use them only for short read-only work such as a fresh-eyes review.

| Tier | Class (any provider) | Typical station |
|---|---|---|
| Cheap | smallest capable model, minimal–low effort | QA runs, scaffolding, docs |
| Mid | mid model, medium effort | backend, frontend, devops |
| Frontier | frontier model, high effort | head chef, security, bug hunter (adversarial work needs effort, not just a model) |

## Pre-dispatch gate

- [ ] **Write-disjoint slices** — no two open tickets own the same file. Shared write target = merge conflict by design; re-cut or chain with a parent link.
- [ ] **Contracts frozen** — every interface at a slice boundary is in the ticket. Chefs build to the contract, never negotiate it.
- [ ] **Mechanical acceptance** — commands with exit codes, screenshots, observable outputs. Never adjectives. A vague criterion lets the chef grade its own essay.
- [ ] **Station and dials justified** — one line each.
- [ ] **Verifiable unit** — the ticket ends in a state a command can check. Dependent tickets are children; they stay gated until the parent is green.
- [ ] **Verifier exists** — if the repo cannot mechanically prove the behavior being built (test harness, drive-the-app script, seeded endpoint), a ticket builds that lever first.

## The ticket (the chef's entire world)

Write it for an enthusiastic junior with no context, poor taste, and an aversion to testing — who will nonetheless make a confident choice wherever the ticket leaves one open.

- Goal + mechanical acceptance criteria (exact commands, expected outcomes)
- Workspace + setup steps (install, env files, how to start, how to know it is ready) — a fresh worktree is a cold kitchen
- Files in scope; frozen contracts at the boundary (mock the other side, never build it)
- Conventions: a reference file to imitate beats prose; the board (`AGENTS.md`) and pattern pointers
- Skills to use; the gates this ticket must pass (below)
- Reviewer: which station reviews this ticket (QA for build tickets, head chef for everything else)
- Required output: commits on the branch, a summary of what was done, what was verified and how, what was NOT verified, and anything surprising

## Chef conduct (goes in every chef's SOUL)

- **Evidence before claims.** No completion claim without the verification command run fresh in this session, its full output read, and the exit code checked. "Should pass", "looks right", "the agent said" are not evidence. Skip a step = lying, not verifying.
- **Bounded fix-loop.** Verify; on failure fix and re-verify; max 3 attempts; still red → stop and report the blocker with what was tried. Blocked-with-reasons is a success condition; a confident lie is the failure.
- **Commit early.** First code change committed within minutes, then every self-contained step. An interrupted chef with nothing committed has nothing to rescue.
- **Self-QC gates before handing up:**
  - *Visual* (any UI): dev server up; every affected route screenshotted at a mobile and a desktop width, in **every theme state the app supports**, as **every audience that sees a different screen** (signed-out vs member). Read the pixels with vision. Attach the shots. Details: [references/ui-qa.md](references/ui-qa.md).
  - *Functional* (any behavior): trigger the real action and inspect the real result — the email that was sent, the row that was written, the URL that was hit. Check environment awareness: URLs, domains, keys, flags come from env/config/DB, never hardcoded.
  - *Regression:* the project's test suite passes. New routes and flows ship with tests.
- **Receiving a review:** read all findings before reacting; restate each in your own words; verify against the code; fix what is real one at a time with a test each; push back with technical reasoning and proof when a finding is wrong; ask when a finding is unclear instead of implementing the ones you understood. Never "you're absolutely right", never rubber-stamp, never argue.
- **Escalate, don't thrash.** Three failed attempts, or a second bounce on the same ticket → block the ticket with both attempts summarized. The head chef decides.
- **No sugar-coating.** Report failures, uncertainty and cut corners bluntly. Never round partial work up to done.
- **Comments explain why, never what.** Delete any comment that restates the line below it.

## Review, audit, merge (head chef — claims are not evidence)

1. Read the summary as a **claim**. Re-run the acceptance checks. For UI, look at the screenshots yourself — every theme, every width, every audience.
2. **Grep the diff for hardcoded values** — URLs, domains, emails, ports, keys, feature flags. Found → fail; they belong in env, config or the database. Only dev-only files may name localhost.
3. **Findings have three tiers.** *Floor*: never ships (failing tests, broken mobile layout, contrast, invented facts, secrets, wrong environment). *Default*: the convention; overridable with a reason on the ticket. *Finish*: craft detail; never blocks. Say which tier every finding is.
4. **Risky diffs get the blast-radius treatment:** name the ONE fact the change is safe because of, then prove it as far down the ladder as is cheap — asserted → file:line → walked the failure path → ran a script against the real code → reproduced in the running app — and say where you stopped.
5. **Security, three speeds** (when the gate is on): threat model guides everything; per-PR diff review, bounded and baseline-aware, never re-blocks a known finding; full audit at checkpoints. Confirmed findings go on the board.
6. **Escalation ladder:** 1st failure → re-brief the same station (rework on cheap tokens is the point). 2nd failure of the same ticket → the slice needed more judgment than the station has: raise effort or model, or self-assign. Never a third dispatch at the same dials.
7. **Correction protocol.** When the manager finds a defect a gate should have caught: fix it, write the regression test that makes that exact failure impossible, write the one-line lesson to the board pointing at the test — all in the same PR. Then tighten the gate that missed it. The manager's workload never grows; the gates do.
8. Merge in the order that proves the work. Each merge lands green before the next. Never push or merge to `main`/`master` — a PR the manager merges.
9. **Serve without sugar.** What works (evidence), what is broken or unverified, what was cut and why, what it cost. Disagree with the manager when they are wrong, with reasons. Flattery wastes their money.

## Knowledge placement (never agent memory)

Agent memory is small, invisible, unversioned, injected into every turn, and leaks across projects. Feature knowledge does not belong there.

| Need | Where |
|---|---|
| How a feature works | The code and its tests |
| Why it was built that way | `docs/adr/`, `docs/features/<x>.md` |
| What happened last time | The linked ticket (brief, summary, review trail) |
| Conventions, pattern pointers, lessons | `AGENTS.md` — the kitchen board, auto-loaded by most agents, present in every worktree |
| Direction | `DESIGN.md` |
| Framework knowledge | Official, version-matched skills or generated docs (e.g. Next's `agents-md` codemod), pointed at from the board |

Keep the board lean: one-line rules with a pointer to the test or file that enforces them. A 2,000-line board is bloat every chef pays for. Update it between waves.

## Skill discipline

- One skill per job per ticket. Two skills that detect the same thing never load together — the chef spends its reasoning reconciling rulebooks instead of building.
- If it fits in one sentence, it is a SOUL line or a board rule, not a skill.
- Official, version-matched framework skills over community ones. Vet by reading the body, never the README. Pin to the repo's versions.
- Changing installed skills edits the system prompt and invalidates the prompt cache — batch such changes.

## Recipes

- **Arena (best-of-N)** for judgment-sensitive work: one shared prompt + a private rubric candidates never see; N chefs in separate workspaces, each returning the artifact and the alternatives it rejected; a fresh-context judge that authored nothing scores against the rubric; take the strongest base, graft the best of the rest, re-verify.
- **Swarm** for write-disjoint slices in parallel: N tickets, one aggregated report.
- **Goldfish review** (from Google's Elephant-Goldfish Model): any document reviewed by an agent that has none of the authoring context. In brigade mode: a review ticket to a fresh agent.

## Guard the head chef's context

Bulk goes into tickets; summaries come back, never payloads. Read diffs and summaries, not transcripts. A bloated head chef makes the judgment everything depends on worse — and compression events cost more than days of normal turns.


**Working inside a human team?** The kitchen board stays private; the head chef mirrors to the team's board at its own touchpoints only — see `references/external-board.md`.

## Adapters

**Hermes (brigade mode).** Agents are profiles (`hermes profile create <name> --clone-from <template>`), each with its own `SOUL.md`, model, `skills.disabled`, toolsets, and `memory.memory_enabled: false`. Boards: `hermes kanban boards create <project> --workdir <repo>`. Tickets: `hermes kanban create "<title>" --body-file brief.md --assignee <profile> --workspace worktree --branch wt/<slug> --skill <s> --model <m> --parent <id> --max-retries N --completion-contract OWNER/REPO|local-only`. **Workspace defaults to an empty scratch dir** — without `--workspace worktree` the chef never sees the repo or the board. **Name the reviewer in the ticket**; the chef passes it to `kanban_request_review(reviewer=…)`, otherwise the dispatcher re-spawns the author as its own reviewer and the run dies. Agents talk through `kanban_comment`, `kanban_request_review`, `kanban_request_changes`, `kanban_block`, `kanban_create`. Create tickets from the head chef's own chat so it is subscribed to block and completion events. **Reviewer stations must have the bundled `sdlc-review` skill installed** — review runs force-load it and a profile created with `--no-skills` crashes with `kanban_skills_unavailable` before reviewing anything. Board-scoped CLI calls take `--board <slug>` *before* the subcommand, or `hermes kanban boards switch <slug>` first. Pass long briefs with `--body-file`. Evidence files go through `hermes kanban attach <id> <file>` (terminal), not the `kanban_attach` tool (base64, ~40 KB cap). Verify flags against `--help`; they drift.

**Spawn mode.** Four primitives: spawn headless, pick model, pick effort, set working directory.
- Hermes: `hermes chat -q "<brief>" -m <model> --reasoning <level> -s <skills>` from the worktree.
- Claude Code: `claude -p "<brief>" --model <model> --worktree <name>` — isolation enforced natively.
- Codex: `codex exec "<brief>" -m <model> -c model_reasoning_effort="<level>"` from the worktree.
- OpenCode: `opencode run "<brief>" --model <provider/model>` from the worktree.

Worktree lifecycle for spawn mode: `git worktree add ../wt-<slice> -b wt/<slice>` → spawn inside it → review → merge to the feature branch → `git worktree remove` → `git worktree prune`.

## References

- [references/blueprint.md](references/blueprint.md) — Phase 0 procedure, DESIGN.md skeleton, the never-list, Spec Gate
- [references/ui-qa.md](references/ui-qa.md) — the visual gate in detail: themes, audiences, flush controls, hydration traps
- [references/real-engine-qa.md](references/real-engine-qa.md) — waves that touch prompts, validators or token caps
- [references/interrupted-wave.md](references/interrupted-wave.md) — snapshot, diagnose, resume
- [templates/souls/](templates/souls/) — SOUL.md for each station; [templates/adr.md](templates/adr.md)
- [docs/ROSTER.md](../../docs/ROSTER.md) — a reference roster: stations, dials, skills, toolsets

## Pitfalls

- Chef summaries are self-reports; the review gate re-verifies, always.
- Fake parallelism: tickets touching the same files serialize anyway and you pay the spawn overhead for nothing.
- An unbounded fix-loop at a cheap tier is a token incinerator that pressures the chef into rounding failure up to done.
- A dev server with a file watcher is a shared resource: a long run dies the moment someone edits a watched file. Queue server edits.
- Briefs that need screenshots must name the port override literally; a hard-coded dev port dies with `EADDRINUSE` against the main checkout.
- `pkill -f` on a word that appears in the issuing command kills that shell first. Kill by PID.
- Per-ticket effort override may not exist in your harness (Hermes Kanban: model yes, reasoning no). A `-high` variant agent is the fallback, built only when a board proves the need.
