# g3stack on Claude Code

When a g3stack skill (`g3stack`, `g3-*`) tells you to read `CODEX.md`, read it
and apply it with these Claude Code substitutions. Its authorization, model,
cost, package-manager and evidence rules apply unchanged.

- Skill invocation: `$g3stack` / `$g3-name` means `/g3stack` / `/g3-name`. A
  bundled skill named in a procedure is read from its real `SKILL.md` path.
- `Task` / `Agent` / Project worker: the `Agent` tool (`general-purpose`, or
  `Explore` for read-only work, with "do not edit files" in the brief). Include
  `skills/g3stack/worker.md` and the relevant `codex/agents/*.md` brief. Omit
  `model` so workers inherit the session model unless the owner authorized a
  change. A same-model serial pass is not a multi-model panel.
- `cloud` / isolated environment: `isolation: "worktree"` only when isolation
  is needed and authorized; name the exact source revision.
- `AskQuestion`: `AskUserQuestion`. Plan Mode: `EnterPlanMode` when offered.
- `/loop`, schedules, cron, remote triggers: available in Claude Code but they
  create unattended or paid runs; use only with explicit owner authorization.
- `.cursor/skills/` maps to project `.claude/skills/`; user skills live in
  `~/.claude/skills/`. Session history is under `~/.claude/projects/`; read it
  only when authorized.
