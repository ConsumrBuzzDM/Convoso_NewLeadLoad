# Convoso_NewLeadLoad: re-plan the roadmap

## 1. Why this exists

AgentFlow's propulsion engine found this unit's `docs/ROADMAP.md` is stale - `reviewed` passed `replan_after_days`.
Re-draft it:

- keep every `done` milestone's id, title and `status: done` exactly as they are;
- set `status: draft` and `reviewed: "2026-12-04"` - Robert approves the re-drafted
  roadmap again before the swarm propels it;
- apply `stop_if` ("Convoso auto-loads the next lead natively.") and `revive_if` ("-");
- refresh the active milestone's steps: every step gets `size`, `value`, honest
  `needs`, and at least one `accept` entry; `L` steps are split into S/M steps;
- keep the rest of the file's prose - add or replace only the `yaml roadmap`
  block and the "why" paragraph.

## Rules for this run

- **Write only inside this worktree.** Never `%TEMP%`, never `/tmp`. Scratch goes in `.devin-scratch/`.
- **Do not delete anything.** `rm` is not permitted in a headless run and ends it silently.
- **One shell command at a time.** No `&&` or `;` chains, no `$(...)`, no heredocs, no `cat`
  piped into a command. Each of these ended a real run without a word.
- Commit with a plain single-line message: `git commit -m "one line"`.
- Use the `python` already on PATH. Do not probe for interpreters or create a venv.
- No servers and no long-running processes.
- Never merge, rebase onto, or push to the default branch.
- **If a command is refused, stop immediately** and report Blocked naming the refused
  command. Working around a refusal is what killed every run that died silently; the
  refusal itself is useful information and reporting it is a successful outcome.
- **If the task turns out to be wrong, stop and say so.** This directive was generated
  automatically from a scan, and a scan can be wrong. Reporting "this was a false
  positive, here is why" is a complete and welcome result - do not invent work to do.

## 4. Completion criteria

- [ ] `docs/ROADMAP.md` re-drafted: `status: draft`, `reviewed` = 2026-12-04.
- [ ] Done milestones are unchanged.
- [ ] Report what changed and why.

<!-- queue:start -->
## Queue

| Field | Value |
|---|---|
| Status | Review |
| Assigned to | devin |
| Branch | directive/convoso-newleadload-roadmap-replan-2026-12-04-directive |
| Base branch | - |
| Base commit | 20e87740752c4823665d5cfe011b278ea1b7be82 |
| Head commit | c7e2ad2d41c17de9aeb5a72c6d9fa57b8890ada5 |
| Head remote | consumrbuzzdm/convoso_newleadload |

**Status log**
- 2026-12-04 06:26 · agentflow-tick · none → Queued — roadmap is stale - `reviewed` passed `replan_after_days`
- 2026-12-14 13:42 · claude-app-tower (delegated) · Queued → Approved — lint override: Docs-only roadmap re-draft; proof is the criteria checklist; under delegate.band-normal
- 2026-12-14 17:44 · dispatcher · Approved → In progress — dispatched devin on work-tower in C:\Github\.worktrees\Convoso_NewLeadLoad--convoso-newleadload-roadmap-replan-2026-12-04-directive; lane=default; model=swe-2-1-high; perm=accept-edits; persona=steady-builder; agent_id=01M9VBN7V5J13N08FJV4NARET6
- 2026-12-14 17:45 · dispatcher · launched pid=18692; worktree C:\Github\.worktrees\Convoso_NewLeadLoad--convoso-newleadload-roadmap-replan-2026-12-04-directive; permission-mode=accept-edits (no `## Sandbox needs` — default deny)
- 2026-12-14 17:51 · devin · In progress → Review — [origin] spent: devin 0 min est. n/a
<!-- queue:end -->
