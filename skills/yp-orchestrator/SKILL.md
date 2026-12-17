---
name: yp-orchestrator
description: ONLY use when the user explicitly invokes /yp-orchestrator, or names yp-orchestrator in their request. Do NOT use this skill on your own judgement, and do NOT trigger it merely because a request mentions spawning workers, parallel agents, fanning work out, batches of tickets or panes. Without that explicit invocation, handle the request normally. Once invoked: fans work out to visible agent panes on cmux, Herdr or plain tmux.
---

# yp-orchestrator

**Invocation:** this skill runs only when the user asks for it by name
(`/yp-orchestrator`). It does not self-trigger on words like "parallel",
"workers" or "fan out". If you reached it any other way, stop and handle the
request normally.

Workers are real panes the user can see, watch and type into. Each is a separate
`claude` process with its own context.

## Hard rule: do not use the Agent tool

When this skill applies, **never** spawn subagents with the Agent tool, Task,
background agents, or the Workflow tool. Those run inside this session: the user
cannot see them work or intervene, which is the entire reason they asked for
panes. "Spawn a worker" here means a pane, nothing else.

If you have already launched background agents by mistake, say so, stop waiting
on them, and redo the work as panes.

## 1. Detect the backend

```sh
if   [ -n "${CMUX_PANEL_ID:-}" ]; then BACKEND=cmux
elif [ "${HERDR_ENV:-}" = 1 ];   then BACKEND=herdr
elif [ -n "${TMUX:-}" ];         then BACKEND=tmux
else BACKEND=none; fi
```

`none` means no multiplexer: say so and stop, or ask to run tasks serially here.
On cmux, `export CMUX_QUIET=1` silences legacy-alias notices. On Herdr, never
run bare `herdr` (it launches the TUI); run a group name alone for help.

What each backend gives you, and what it does not:

| | cmux | Herdr | tmux |
|---|---|---|---|
| spawn | one command | split, then `agent start` | one command |
| worker status | **derive it** (§5) | built in | none |
| worker -> orchestrator | push, `agent message` | pull, you poll | none |
| orchestrator -> worker | hook-delivered, safe mid-run | types + Enter, refuses if blocked | unsafe, do not |
| worktrees | plain git | built in | plain git |

The two reporting models differ and it changes your loop. cmux workers **push**
a line into your inbox when done. Herdr workers cannot reach you, so **you
poll** status. Write the task file to match (§4).

## 2. Survey before you spawn

Never spawn into an unknown board. Look first, and reuse what is already there:

```sh
cmux tree --all --json          # cmux
herdr agent list                # herdr: names + status
tmux list-panes -a -F '#{pane_id} #{pane_current_command}'
```

Three questions, every time: is a worker for this already running? Is a pane
sitting `blocked` on an approval nobody answered? Is a finished pane holding
results you have not read? Answer those before adding panes. A second worker on
a task that is already running is pure waste, and it is the most common way
these boards rot.

Then check the batch against itself. Before spawning, write down the paths each
task will land in. Two tasks pointing at the same file are one task: merge them,
or run them in sequence. For writing workers this prevents corruption; for
read-only ones it prevents two workers deriving the same answer twice and
reporting it as two findings.

## 3. Size the job

Agents are bad at judging how much effort a task deserves, so you decide, per
task, and write it down. Anthropic's lead-agent prompt uses these tiers:

| Job | Workers | Tool calls each |
|---|---|---|
| simple fact-finding ("what does this flag do") | 1, or none - do it yourself | 3-10 |
| direct comparison / a few independent bugs | 2-4 | 10-15 |
| complex, clearly divisible investigation | more than 4 | open |

Spawn in parallel, not serially. The failure those tiers fixed was spawning 50
workers for a one-worker question; the failure you will hit is giving a
10-minute budget to a 2-minute bug. Size each task on its own: four bugs in one
batch can be four different sizes.

### Model

Opus orchestrates, sonnet is the default worker - that pairing beat single-agent
opus by 90% on Anthropic's eval, at a fraction of the cost. It is a default, not
a rule:

- Give a worker `--model opus` up front when its task is genuinely hard:
  concurrency, data corruption, cross-service design, anything where being wrong
  is expensive.
- A worker may ask to escalate (the task file tells it how). Say yes by default:
  respawning one pane on opus is cheap, being wrong is not.
- Never send a whole batch to opus because one bug in it is hard.

## 4. Write the task to a file

Never put task text inside a `--command` string. Real task text (Jira
descriptions, logs, code) holds quotes, backticks and newlines that nested shell
quoting mangles.

A brief needs four things, or workers duplicate each other and leave gaps: an
**objective**, an **output format**, **which tools and sources to use**, and
**clear boundaries**. Paste in what you already fetched so the worker spends its
calls on code, not on re-fetching.

**Does this task need a file at all?** Only if you are pasting text you fetched
verbatim - a ticket body, a stack trace, a diff - which carries quotes,
backticks and newlines that nested shell quoting will mangle. If the brief is
short and plain, skip the file and inline it:

```sh
cmux new-pane --direction right --focus false \
  --command "claude 'BL-1234: <one-line symptom>. Find the cause in ~/src/foo, name the file:line and the fix, then report with cmux agent message \"<orch>\" \"BL-1234: ...\". Read-only.' $WFLAGS"
```

When you do write a file, paste only the part of the ticket that matters. The
whole description, every comment and the full reproduction steps is usually
three times what the worker needs to find the bug.

```sh
cat > <dir>/TASK-<id>.md <<'TASK'
# <id>: <title>

<ticket body, comments, linked diff - verbatim, prefetched by the orchestrator>

## Objective
<one sentence: the question this worker answers>

## Boundaries
- In scope: <paths / services / layer>
- Out of scope: <what another worker owns, so you two do not collide>
- <Read-only? say: Do not change any file. No Jira writes. No commits.>

## Effort
<"Small: ~10 tool calls. Name the cause and the line, do not map the blast
radius." | "Large: this one is worth 25 minutes.">
Stop when you can answer the Objective. Do not keep going once you have enough:
that is the single most common way these runs waste an hour.
If you hit the limit without an answer, report what you have AND what the next
step would be, so you can be extended rather than restarted.
If this needs a stronger model than you are running, say so and stop.

## Report
<Choose ONE block below, write it, delete the other. See the rule under this
template. Most bug triage is the first; an HLD or anything the user asked to be
written up is the second.>

<A finding - the message IS the deliverable:>
cmux agent message "<orchestrator-title>" "<id>: <cause> | file:line | <fix> | confidence high|med|low"
Do not write a result file. Do not write a scratchpad. Print your reasoning in
this pane for the user to read, and stop.

<An artifact - an HLD, a plan, a patch, a table, or anything the user asked for
as a document:>
Write <dir>/RESULT-<id>.md, then: cmux agent message "<orch>" "<id> done -> RESULT-<id>.md"
TASK
```

**This is a judgment call per task, not a threshold.** Decide it when you write
the brief, the same way you decided the effort estimate. The same batch can mix
both.

A file is earned when:

- **the user asked for one** - a writeup, a doc, something to circulate. This
  outranks everything else here; if they asked, write it even for a small bug.
- **the deliverable is a real artifact**: an HLD, a migration plan, a patch, a
  schema, a table of 20+ rows. Something with structure, that someone opens
  later, that would be destroyed by being flattened into one line.
- **the next worker needs it as input**, in a chained run.
- **it is reference material** the user will come back to after this session.

A file is waste when the answer is a finding: cause, file:line, fix,
confidence. That is three lines. Routing it through markdown costs a write, a
read, and the worker's time padding it out to look like a document. Three bugs
on a real run produced result files of 20, 37 and 76 lines, every one of them a
message that had been inflated into a report.

Size is a symptom, not the test. A 60-line HLD earns a file; a 300-line bug
analysis usually means the worker over-ran its effort estimate and wrote an
essay. Ask what the thing *is*, not how long it came out.

When genuinely unsure, no file. A message you wish were a file costs one
follow-up; a file nobody opens costs the write, the read and the context.

Whichever you choose, write exactly one Report section into the task file.
Leaving both variants in is what produced the wrong behaviour before.

On Herdr or tmux a worker has no way to message you, so its Report section says
instead: print the answer as the LAST thing in the pane, starting with the line
`=== <id> DONE ===`, then stop. You collect it with `herdr agent read <name>
--source recent-unwrapped`. Still no file unless the output is genuinely large.

## 5. Spawn

Default worker flags, overridden per task:

```sh
WFLAGS='--model sonnet --strict-mcp-config --tools Read,Grep,Glob,Bash'
```

`--strict-mcp-config` drops every MCP server (Atlassian, GitHub, memory). That
is startup time plus a large tool-definition prefix on every single turn, and a
worker needs none of it once the task file carries the prefetched text. Add back
the one server a worker truly needs with `--mcp-config`, not all of them.

**Put the prompt before the flags.** `--tools` is variadic, so a prompt written
after it is swallowed as a tool name and the worker dies at startup with
`"<your prompt>..." was read as a value of --tools`. Either order below works,
and prompt-first is what the examples use because it survives every backend:

```sh
claude "<prompt>" --model sonnet --tools "Read,Grep,Glob,Bash"   # prompt first
claude --model sonnet --tools "Read,Grep,Glob,Bash" -- "<prompt>" # or after --
```

Both verified. A pane that dies this way looks like a pane that never booted,
which is what the 30-second boot check in §5 is for.

`--tools` is how read-only is **enforced** rather than requested. A worker
without the `Write` tool cannot create a stray result file, cannot edit code and
cannot commit, however loosely its brief is worded. Pick the set per task:

| Worker | `--tools` |
|---|---|
| triage, review, research (reports by message) | `Read,Grep,Glob,Bash` |
| the same, where you read the pane instead | `Read,Grep,Glob` |
| writing an artifact (HLD, plan, patch) | `Read,Grep,Glob,Bash,Write,Edit` |
| any worker that must invoke a skill | add `Skill` |

**`Bash` and the report channel are linked.** `cmux agent message` is a shell
command, so a worker with no `Bash` cannot report, it can only print into its
pane for you to read. Pick the pair deliberately:

- `Read,Grep,Glob,Bash` + push reporting. The default. The worker messages you
  when it is done.
- `Read,Grep,Glob` + pull reporting. Strictest: no shell at all, so no `echo >
  file` back door either. The brief must then end with "print your answer as the
  last thing in this pane", and you collect it with `read-screen`. This is also
  the only mode that works for a worker you genuinely do not trust with a shell.

Either way `Write` and `Edit` stay out, which is what stops stray result files.
A worker with `Bash` can still write a file if it insists; it is a much smaller
hole than handing it `Write`, not a closed one.

### Assigning a skill to a worker

There is no `--skills` flag. A worker already sees the user's installed skills;
what it needs is permission and a name. To put one on a task, give the worker
`Skill` in `--tools` and name the skill in the brief:

```
## Tools
Use the `system-design` skill for the diagram. Follow it; do not freestyle the
rendering.
```

This is how a complex job gets split by *capability*, not just by scope: one
worker drafts the HLD text with `Read,Grep,Glob`, another gets
`Read,Grep,Glob,Bash,Write,Skill` and the `system-design` skill to produce the
Excalidraw diagrams. Name the skill explicitly. A worker told only "make a
diagram" will not go looking for one.

Only grant `Skill` to workers that need it. It is a large surface and most
triage workers do better without the temptation.

### cmux

```sh
spawn_cmux() {  # $1=id  $2=cwd  $3=right|down  $4=extra flags
  cmux new-pane --direction "$3" --focus false \
    --command "claude \"Read TASK-$1.md and carry it out.\" $WFLAGS $4" \
    | grep -o 'pane:[0-9]*'
}
```

`new-pane` splits relative to the **focused** pane, so four `--direction right`
in a row gives five unreadable columns. Focus the pane you mean to split before
each spawn and build a 2x2:

```sh
ORCH=$(cmux identify --json | python3 -c 'import json,sys;print(json.load(sys.stdin)["caller"]["pane_ref"])')
cmux focus-pane --pane "$ORCH"; C1=$(spawn_cmux <id1> . right "")
cmux focus-pane --pane "$C1";   C2=$(spawn_cmux <id2> . right "")
cmux focus-pane --pane "$C1";   C3=$(spawn_cmux <id3> . down  "")
cmux focus-pane --pane "$C2";   C4=$(spawn_cmux <id4> . down  "--model opus")
cmux focus-pane --pane "$ORCH"                       # always hand focus back
```

**Check they booted.** A returned pane ref means the pane exists, not that
`claude` started in it. A bad flag, an auth hiccup or a missing directory leaves
a dead pane that looks exactly like a slow one. Thirty seconds after spawning,
poll once: anything reading `idle` that early never started. Read that pane
before respawning it, the error is on screen.

Regridding a flat strip without killing workers: `split-off` refuses a pane
holding a single tab, so move the surface in first, then split it back out:

```sh
cmux move-surface --surface <surfaceB> --pane <paneA>
cmux split-off --surface <surfaceB> down
```

### Herdr

Topology and process are two steps. `agent start` needs an existing pane and has
no `--cwd`, so set the directory on the split:

```sh
spawn_herdr() {  # $1=id  $2=cwd  $3=right|down  $4=extra flags
  P=$(herdr pane split --current --direction "$3" --cwd "$2" --no-focus \
      | python3 -c 'import json,sys;print(json.load(sys.stdin)["result"]["pane"]["pane_id"])')
  herdr agent start "w-$1" --kind claude --pane "$P" -- \
    "Read TASK-$1.md and carry it out." $WFLAGS $4
}
```

Agent names must match `[a-z][a-z0-9_-]{0,31}` and be unique among live agents,
so `w-<id>` lowercased. Split leaves focus unchanged by default.

### tmux

```sh
tmux split-window -d -h -c "$cwd" "claude 'Read TASK-$id.md and carry it out.' $WFLAGS $extra"
tmux select-layout tiled
```

## 6. Supervise by status, not by waiting

This is the part that saves hours. A worker is in one of: **working**,
**blocked** (sitting on an approval the user never saw), **idle/done**, or
**unknown**. Blocked looks exactly like working if you only watch the clock.

Herdr classifies panes for you:

```sh
herdr agent list                                     # status per agent
herdr agent wait  w-<id> --until idle --until done --timeout 600000
herdr agent read  w-<id> --source recent-unwrapped --lines 120
```

`unknown` means it cannot classify the pane, **not** that the worker finished.

cmux has no agent status - `agent inbox --state` is message state
(queued/delivered/read/failed), and `tree --json` carries none. Derive it from
the screen:

```sh
status_cmux() {  # $1 = surface ref
  s=$(cmux read-screen --surface "$1" --lines 14 2>/dev/null)
  case "$s" in
    *"esc to interrupt"*)                 echo working ;;
    *"Do you want"*|*"1. Yes"*|*"❯ 1."*)  echo blocked ;;
    *)                                    echo idle ;;
  esac
}
```

Then the loop, every 60-90s:

```sh
cmux agent inbox --json          # cmux: workers push their result line here
for s in $WORKERS; do echo "$s $(status_cmux $s)"; done
```

Act on what you see:

- **blocked** -> tell the user which pane and what it is asking. Do not sit on it.
- **working past its effort estimate** -> ask it, do not kill it:
  `cmux agent message <ref> "Where are you? Report what you have and what is left."`
  Then extend, narrow, or respawn that one task on opus.
- **idle with nothing in the inbox** -> it probably finished and failed to
  report. Read the pane before assuming it crashed.

Poll status, not screens. Read a full screen only to diagnose one worker.

## 7. Talk to a worker

```sh
cmux  agent message <ref-or-title> "Skip the UI, backend only."
herdr agent prompt  w-<id> "Skip the UI, backend only." --wait --timeout 120000
```

cmux delivers through the worker's hooks, never typed into its terminal, so it
cannot land mid-prompt. Herdr's `agent prompt` writes text + Enter and rejects
with `agent_blocked` if the worker is at an approval dialog - that rejection is
information, it means go look at that pane. On tmux there is no safe channel:
tell the user instead of typing into a live agent.

Use `cmux send` / `herdr pane run` only for a plain shell, never an agent pane.

## 8. Isolate, if workers write

One worktree per writing worker, or they corrupt each other. Read-only workers
(analysis, review, triage) share the repo - do not create worktrees for them.

```sh
herdr worktree create --branch <branch> --no-focus    # herdr: built in
git worktree add ../wt-<id> -b <branch>               # cmux / tmux
```

Herdr's `worktree create` opens a **workspace**, not a pane; you still need a
pane in it before `agent start`. Only build that topology if the user asked for
it.

## 9. Verify, then report

A worker's finding is a claim, not a fact. It was produced by a cheaper model
working alone against a deadline, and it arrives wearing a confidence label it
assigned itself. Before any finding goes in your table:

**Open the `file:line` yourself.** One `Read` per finding. You are checking that
the line exists and says what the worker says it says - not redoing the
analysis. This catches the expensive failure, which is a confident, specific,
wrong claim that you then paste into a Jira comment.

Verify harder when the finding names something outside the repo (a PR number, a
ticket, a log) - those are the claims a worker cannot check and will still state
plainly. If you cannot verify one, say so in the table rather than dropping it:
`unverified` is a useful cell, a laundered guess is not.

Anthropic runs a whole separate citation agent for this step. One Read per
finding is the cheap version, and it is worth the four seconds.

One table: id, status, file:line, one-line finding, confidence, verified y/n.
Then:

```sh
cmux  close-surface --surface <ref> --force
herdr pane close <pane_id>
git worktree remove ../wt-<id>
herdr worktree remove --workspace <id>
```

Close only what you created. Leave panes open if the user may still want to read
them; ask first.

## Fan-out rules

- Respect the user's batch size, but run it as **slots, not waves**. "4 at a
  time" means keep 4 alive: the moment one reports, spawn the next task into the
  freed slot. Waiting for all four to finish before starting the next four
  leaves slots idle for as long as the slowest worker in each wave, which on a
  mixed batch is most of the wall clock.
- Two tasks touching the same file are one task. Overlapping writes run serially.
- Fetch once, in the orchestrator. A worker that calls Jira or GitHub itself is a
  bug in the task file.
- Workers commit to their own branch and stop. Never push, never open a PR from a
  worker.
- Read-only means read-only: no file edits, no Jira writes, no commits.
- A worker asking for a stronger model is information, not a failure.
- Keep worker panes in the permission mode the user already runs. Do not weaken
  it from here: a visible pane the user can answer is the point.

## More

`cmux --skill`, `cmux help agents`, `cmux <command> --help`.
Herdr: `herdr agent`, `herdr pane`, https://herdr.dev/tui/docs/cli-reference/
