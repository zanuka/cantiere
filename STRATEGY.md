# Cantiere Strategy

## Vision

<!-- vision: draft -->

`cantiere` exists so that many coding agents can work on one project at once without any of them losing work, touching the primary checkout, or landing a change no person approved.
It serves developers and teams who run Claude Code, Codex, Cursor, and other terminal agents in parallel on their own machines, from a few at a time to a hundred.
It turns a task into an isolated worktree, a supervised agent session, a durable record of what happened, and, after approval, a verified local merge.
It owns exactly one thing: the deterministic runtime contract that isolates, dispatches, supervises, and lands coding-agent work from durable on-disk state, with no model in its control loop.

### Never lose work, isolate first

Every task gets its own git worktree and its own branch, created from a recorded base.
An agent never touches the primary checkout; it is told where the repository is only so that it can leave it alone.
Isolation and durable records come before speed, and no gain in throughput justifies two tasks sharing a worktree.
Cleanup removes a worktree or branch only with positive proof that its work has landed or that a person abandoned it, and a missing proof is a refusal, not a guess.
Uncommitted changes, unmerged commits, and a branch whose base cannot be resolved all block removal.
A crash, a killed agent, or a failed gate leaves the worktree exactly as it was, so a person can inspect what happened.
Never losing work is non-negotiable, and every other principle yields to it.

### The disk is the source of truth

Every task lives under `.cantiere/` as an append-only `events.jsonl` and a `task.json` snapshot derived from it.
Events record what happened; the snapshot can always be rebuilt from them, and when the two disagree the events win.
Appends never interleave or truncate, so many processes may write state at once.
Cantiere reconciles from on-disk records, never from memory, so a restart, a reboot, or a CLI that exited mid-command is a non-event.
Every command runs an idempotent drain that notices what changed while nothing was watching, and the drain stays safe to run concurrently and repeatedly.
State is plain JSON and JSONL described by JSON Schema, readable and diffable with ordinary tools.
A database, an index, or a daemon's memory may speed up reads, but only as a rebuildable cache, never as the source of truth.
`.cantiere/` is git-ignored runtime state that holds task state only, never project knowledge and never secrets.

### No model in the control loop

Cantiere is a deterministic foreman.
A person, a script, or a Maglio plan decides what work exists and in what order; Cantiere enforces the rules that govern how that work runs.
Dispatch, status transitions, gate evaluation, landing, and cleanup are rule-driven, and the same records produce the same decision on every machine.
Agents do the work inside their worktrees, and no agent decides another agent's fate, approves its own landing, or reshapes the runtime's rules.
Harness output may hint at state, but status an agent reports through the runtime wins, and a hint never triggers an irreversible action.
An LLM that plans, triages, or routes work belongs above Cantiere as a caller of its CLI, never inside it.

### Irreversible steps stay behind a gate

Merging, deletion, and anything that cannot be undone stay behind human approval unless a project opts in.
An opt-in is standing consent written into project config, never a default, and the record shows who granted it.
`land` performs a local merge into the base branch after approval and never pushes; publishing stays a separate human step.
Gate commands such as tests and lint are configured per project and run against the task's branch, and a failed gate refuses the landing.
A pull-request flow through a forge is an opt-in mode, never the default path.
Every mutating command has a `--dry-run` that writes nothing and reports exactly what it would do.
Adapters take no part in landing, cleanup, or merging.

### Quiet until a human is needed

Status is sparse: working, blocked, needs decision, done.
Routine progress stays in logs, and only outcomes, blockers, and decisions reach a person.
An agent never speaks to another agent's human; questions and decisions route through one supervisor, so a person faces one queue instead of a hundred terminals.
The Squad stage is daemonless: one detached supervisor wrapper per task launches the agent and records its exit, and the drain reconciles the rest.
Nothing has to be installed, started, or kept alive for Cantiere to be correct.
A long-running supervisor may arrive at the Crew stage as an optional addition that reads the same on-disk state, and it never becomes the only way to see or recover a task.
A person can always attach to an interactive session or read a headless one's log.
Every read command has `--json`, so scripts and supervisors read the same facts a person does.

### No vendor at the center

Claude Code, Codex, Cursor, and any other agent that runs in a terminal plug in through a small adapter, and the runtime is not shaped around any one of them.
An adapter tells the runtime how to start a tool, prepare a worktree for it, and talk to it; it never owns a process, a landing, or a cleanup.
An adapter declares only the capabilities it implements and passes a shared conformance suite before it is trusted, and a scriptable fake agent lets the runtime be tested without any vendor tool.
The adapter interface carries one version number; a breaking change bumps it, and an adapter built for another version is refused with a message naming both.
Every agent starts with the same environment contract naming its task, its worktree, the primary repository, and its event log, and nothing an adapter adds may override it.
Developers mix harnesses, models, and workflows across the tasks of one project, and that choice stays theirs: Cantiere never imposes a prompt style, a planning ritual, or a single way of working with agents.
Credentials pass through from the user's shell and are never logged or written into a worktree.

### Evidence over trust

Every landed change records which agent did it, under which harness, for which task, from which base, and how it was verified.
Gate results are stored with the landing record, and a gate that did not run is recorded as not run, never as passed.
An agent's claim that its work is done is a status, not a proof, and landing waits for the gates the project configured.
Evidence lives in the same durable records as everything else, so it survives restarts and can be read without Cantiere running.

### Local control

Cantiere runs on the user's machine, with their agents, their credentials, and their git.
No hosted control plane, account, or network service is required on any core path, and `land` needs no forge.
Remote or shared supervision, if it ever exists, is an opt-in that reads the same files, never a dependency.
Errors are actionable: they say what went wrong and what to do next, and nothing fails silently.

### Scale by stages

Squad runs several agents, Crew runs ten or more, and Fleet runs thirty to a hundred and beyond.
Each stage must work reliably before the next one is built, and a later stage adds to the guarantees of an earlier one without rewriting them.
Nothing that only makes sense at Fleet scale burdens a Squad user with a service, a dependency, or an extra step.
On-disk formats stay language-neutral, so a later Fleet daemon can be written in another language and read the same records.
The core holds the task model, the store, and git operations with no CLI dependency, so any later supervisor or daemon reuses the same rules instead of reimplementing them.
Scaling pressure is answered with measurement: a cache, an index, or a supervisor arrives when a stage shows a measured need, not before.

### Family seams stay explicit

Maglio defines work plans, stages, and stop conditions; Cantiere runs the tasks a plan produces and reports their outcomes back.
Strumentario is the shared tool server and change journal; Cantiere decides only how agents reach it and passes configuration, never reimplementing its behavior.
Agents share one Strumentario server by default and are attributed through its journal; a task whose deliverable is content that must pass the landing gate gets a per-task stdio server on a worktree-local data directory, so that content is reviewed and landed like code.
Nocciolo holds project memory; Cantiere records task state only and never becomes the place where project decisions live.
Riparo scans are ordinary tasks Cantiere can schedule, with the same isolation, gates, and evidence as any other task.
Integration runs through files, CLIs, and adapters, so each sibling changes on its own schedule without a shared runtime dependency.

### Scope

Cantiere is not a memory system, a tool server, a factory planner, a dependency repair tool, an agent harness, a model router, or a hosted service.
It does not write prompts, choose models, judge code quality, or decide what work is worth doing.
It does not push, publish, or open pull requests by default.
It does not replace git: worktrees, branches, and merges belong to git, and Cantiere records and gates them.
It does not grow a plugin marketplace, a chat channel between agents, or a dashboard that becomes the only view of state.
The CLI stays the primary surface: fast, composable, scriptable, and usable without a TTY.

A change aligns when it makes lost work less possible, makes a restart more of a non-event, keeps every decision in the control loop deterministic and reproducible from disk, strengthens a gate or the evidence behind a landing, lets one more harness run under the same contract without special cases, or lets a stage carry more agents without adding a required service.
A change should be resisted when it lets cleanup act without proof, lets an agent touch the primary checkout or another task's worktree, keeps state anywhere it cannot be rebuilt from disk, puts a model in charge of dispatch, landing, or cleanup, pushes or merges without approval by default, makes a vendor, a hosted service, or a daemon the required path, floods a person with routine progress, or grows Cantiere from a runtime into a planner, a memory, or a tool server that a sibling already owns.
