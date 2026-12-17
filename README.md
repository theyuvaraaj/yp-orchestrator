# yp-orchestrator

A Claude Code skill for fanning work out to **visible agent panes** you can
watch, interrupt and type into, instead of hidden background subagents.

Backend-agnostic: it detects [cmux](https://cmux.sh),
[Herdr](https://herdr.dev) or plain tmux and adapts.

```
Use panes. Take these 4 Jira bugs, one worker per bug, 4 at a time,
read-only, report a table when done.
```

You get four panes, each a real `claude` process with its own context, each
sized for its own task, reporting back as it finishes.

## Why panes instead of subagents

Background subagents are invisible. You cannot see one spin, cannot tell a
worker thinking hard from a worker stuck on an approval prompt, and cannot
redirect one mid-run. Panes fix all three, and the user can take over any pane
by typing in it.

## Install

```bash
git clone https://github.com/theyuvaraaj/yp-orchestrator.git
cp -r yp-orchestrator/skills/yp-orchestrator ~/.claude/skills/
```

Or as a plugin, point `/plugin marketplace add` at this repo.

Requires one of: cmux (`CMUX_PANEL_ID` set), Herdr (`HERDR_ENV=1`), or tmux.

## What it does differently

**Sizes each task before spawning.** Effort tiers borrowed from Anthropic's
lead-agent prompt: simple fact-finding is 1 worker and 3-10 tool calls, a
comparison is 2-4 workers at 10-15 calls each, only genuinely divisible work
gets more. Four bugs in one batch can be four different sizes. The failure
being avoided is a 10-minute budget on a 2-minute bug.

**Enforces read-only with `--tools`, not with politeness.** A triage worker
launched with `--tools Read,Grep,Glob` *cannot* write a file, edit code or
commit, however loosely its brief is worded.

**Reports findings as messages, artifacts as files.** A root cause is three
lines: cause, `file:line`, fix. It does not need a 300-line markdown file that
the orchestrator then reads and flattens into one table row. A file is written
when the user asked for one, or when the deliverable is a real artifact (an
HLD, a plan, a patch). Size is a symptom, not the test.

**Knows the difference between working and stuck.** Herdr classifies panes
natively (`working` / `blocked` / `idle` / `done` / `unknown`). cmux does not,
so the skill derives it from the screen. A worker blocked on an approval
nobody answered looks exactly like a worker thinking hard, if all you watch is
elapsed time.

**Slots, not waves.** "4 at a time" means keep 4 alive, refilling each slot as
a worker reports, rather than waiting for the slowest of each four.

**Verifies before reporting.** Every finding gets one `Read` of the `file:line`
it names. A cheap model working alone against a deadline produces confident,
specific, occasionally wrong claims, and they arrive wearing a self-assigned
confidence label.

**Assigns capability, not just scope.** A worker can be given the `Skill` tool
and a named skill: one drafts the HLD text, another gets `system-design` and
produces the diagrams.

**Keeps the MCP stack out of workers.** `--strict-mcp-config` drops every MCP
server. The orchestrator fetches the ticket once and pastes it into the brief,
so workers spend their calls on code rather than re-fetching and carrying a
large tool-definition prefix on every turn.

## Backends

| | cmux | Herdr | tmux |
|---|---|---|---|
| spawn | one command | split, then `agent start` | one command |
| worker status | derived from screen | built in | none |
| worker to orchestrator | push (`agent message`) | pull (you poll) | none |
| orchestrator to worker | hook-delivered, safe mid-run | types + Enter, refuses if blocked | unsafe |
| worktrees | plain git | built in | plain git |

The reporting direction flips between cmux and Herdr, which changes the
supervision loop. The skill writes each worker's brief to match its backend.

## Credits

The effort-scaling tiers, the four-part brief (objective, output format, tool
guidance, boundaries) and the artifact-versus-direct-return distinction come
from Anthropic's
[How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system).
Pane state classification is Herdr's idea.

## License

MIT
