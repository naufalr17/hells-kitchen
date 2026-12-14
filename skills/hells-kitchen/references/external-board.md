# External team board (Trello, Jira, Linear…)

The kitchen's board (Hermes Kanban or any dispatcher-backed board) is **private to the manager**. When the manager works inside a human team, the team has its own board. The kitchen appears there as one more team member — the head chef — and nothing else leaks.

## Principles

1. **Two boards, two audiences, one writer.** The kitchen board dispatches; the team board informs. Only the head chef writes to the team board, and it never reads the team board unprompted.
2. **No model watches anything.** No poller, no timer. The manager summons the kitchen by handing the head chef a card (URL in chat). If the team board has webhooks, they may wake a *script* — never a model.
3. **Mirror at touchpoints.** The head chef writes to the team board only when it is awake anyway: hand-over, dispatch, block, child completion, verdict. Chef heartbeats never reach humans.
4. **One team card per kitchen parent.** Children (stations, QA, bugs) are a checklist on that card, not separate cards. Evidence (screenshots, test output, PR link) attaches to the card. Status is a list move.
5. **Acceptance or nothing.** A card without an `## Acceptance` section is bounced to the author with what is missing. The head chef does not guess on a human's behalf.
6. **Humans close.** The kitchen moves a card as far as `Review`. A human moves it to `Done`.
7. **Honest identity.** If the kitchen writes with the manager's credentials, every write is prefixed (e.g. `🔪 kitchen —`) so the team can tell the kitchen from the manager.

## Lists

`Backlog → Ready → Ongoing → Review → Done`, plus `Blocked` — where a chef's escalation lands so the team sees a waiting question instead of a stalled card.

## Touchpoint table

| Kitchen event | Team board |
|---|---|
| Manager hands over a card | read; check acceptance; create kitchen cards; move `Ongoing`; comment the plan; checklist one item per child |
| Feature planned in chat | create the team card alongside the kitchen parent; cross-reference ids |
| Chef blocks | move `Blocked`; comment the exact question; mention the human owner |
| Child done | tick checklist item |
| Head-chef verdict | attach evidence + PR; comment what was verified and how; move `Review`; label `qa-pass` if QA approved |
| Shipped | mark due complete; human moves to `Done` |

## Transport

Prefer the board's plain REST API with the manager's token over an MCP server unless the MCP exposes comments, attachments and members — without those three, the mirror cannot carry evidence or the hand-over signal, and a board that says "Done" without evidence is the failure this skill exists to prevent. The transport is a small script in a `trello`/`jira`/`linear` skill on the head chef only; no other station ever sees the team board.
