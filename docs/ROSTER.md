# Reference roster

Seven stations for a Next + Nest + Drizzle + Tailwind shop. Adjust stations, not doctrine. Model names in the "example" column are one provider's mapping; use the class.

| Station | Class / effort | Example (Anthropic) | Baseline skills | Per-ticket skills | Toolsets |
|---|---|---|---|---|---|
| **head-chef** | frontier / high | fable-5-1 → opus-5 | hells-kitchen, sdlc-review, elephant-goldfish-model (whole plugin), archify, project-architecture-planning, plan-driven-fullstack-build, postgres-drizzle, security-audit (threat model), requesting-code-review, github, hermes-agent, ui-brief | — | terminal, files, git, kanban, browser |
| **backend-chef** | mid / medium | sonnet-5 | nestjs, nestjs-feature, nestjs-testing (official), postgres-drizzle, test-driven-development, systematic-debugging, ast-grep, ponytail | nestjs-auth | terminal, files, git |
| **frontend-chef** | mid / medium | sonnet-5 | unslop, vercel-react-best-practices, webapp-testing, playwright-skill, ponytail, test-driven-development | hallmark (landing pages; never with unslop on one ticket), sketch | terminal, files, git, browser |
| **qa-chef** | mid / low | sonnet-5 | sdlc-review, webapp-testing, playwright-skill, dogfood, test-driven-development, blocked-page-recovery | — | terminal, files, git, browser |
| **bug-hunter** | mid / **high** | sonnet-5 | dogfood, playwright-skill, systematic-debugging, webapp-testing, node-inspect-debugger | — | terminal, files, git, browser |
| **devops-chef** | mid / medium | sonnet-5 | nestjs-production, vps-node-deployment, local-dev-server-workflow, github, hermes-agent, docker-compose, docker-management, github-actions, reverse-proxy, ssl-tls-management, postgresql, redis, database-backups | — | terminal, files, git |
| **security-chef** | frontier / high | opus-5 | security-audit, systematic-debugging, github, ≤8 web `hunt-*` skills (IDOR, auth/JWT, OAuth, SSRF, upload, rate-limit) | — | terminal, files, git, browser |

All stations: memory off, user-profile off, no vision/TTS/connectors beyond the toolsets above, a one-line routing description, SOUL from `skills/hells-kitchen/templates/souls/`.

## Why these dials

- Head chef writes little and decides much → frontier at high is affordable.
- Backend and frontend execute frozen contracts → mid at medium; a mid model at medium beats a frontier model at low on implementation.
- QA is mechanical but must read screenshots honestly → mid at low, not the cheapest class: the cheapest tier is the one most prone to rounding "mostly passes" up.
- Bug hunter at low effort finds nothing and reports "no issues" — worse than not running. Effort is where this station earns its keep.
- Security runs seldom and a false negative is the most expensive outcome → frontier at high costs almost nothing in aggregate.

Start here; let the board move the dials. QA bouncing good work → effort too low. Bug hunter finding nothing → raise effort or fix its SOUL. Backend bouncing twice → the ticket was head-chef work.

## Per-project lifecycle

Templates are built once. Each project clones the set (`hermes profile create <project>-<station> --clone-from <station>`), gets a board bound to its repo, and is archived when the project ends. Project knowledge lives in the repo (`AGENTS.md`, `DESIGN.md`, `THREAT-MODEL.md`, `docs/`), never in an agent.

## Skills deliberately not on any station

- Direction-finding and reference libraries (impeccable, popular-web-designs) live with the architect/manager session that writes `DESIGN.md`, not with chefs.
- Full methodology plugins (superpowers, pstack) overlap this skill; their best ideas are absorbed here.
- Anything that fits in one sentence (comment hygiene) is a SOUL line.

## Shakedown findings (first live ticket)

Run one trivial ticket before real work. Ours surfaced three defects no plan would have caught:

1. Tickets default to an empty scratch workspace — `--workspace worktree --branch wt/<slug>` or the chef never sees the repo or the board.
2. A review request without a named reviewer re-dispatches the author as its own reviewer, which exits non-zero and burns the retry budget.
3. Reviewer stations need the bundled `sdlc-review` skill; empty profiles crash on review dispatch.

With those fixed, the pipeline ran clean: build (37s) → review by a fresh head-chef worker that re-ran every acceptance check itself, added a negative-path test and shellcheck, approved, and flagged the earlier dispatcher crashes as not the implementer's fault.
