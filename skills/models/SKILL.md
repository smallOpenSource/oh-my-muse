---
name: models
description: "Interactive setup for role-based routing in Muse: edit team.roleRouting per role (lens, tier, reasoning effort), check panel diversity. Muse-only - external providers are unavailable, diversity comes from lenses."
aliases: []
metadata:
  credits:
    role-model-sheet: pstack
    author: Lauren Tan
    url: "https://github.com/cursor/plugins/tree/main/pstack"
    port: pstack-claude
    port-author: Michael Denyer
    port-url: "https://github.com/michael-denyer/pstack-claude"
---

# Models

Setup wizard for role-based routing, Muse-only edition. Every role runs
on a Muse backbone subagent in this environment; external providers
(Codex, Gemini, Grok, Cursor, Antigravity CLIs) are unavailable and are
never routed to. What this wizard configures per role is the lens the
subagent is briefed with, the tier, and the reasoning effort, recorded in
`team.roleRouting` in the project config (`.claude/omc.jsonc`) or the user
config at `claude-omc/config.jsonc` under the platform config dir -
`$XDG_CONFIG_HOME` (default `~/.config`) on POSIX, `%APPDATA%` on Windows.
Read the config files directly to see effective values before editing
(there is no `omc config` CLI here). This skill reads the current routing,
walks the user through changes, writes the block, and checks panel
diversity. It never edits config silently.

## What is configurable

Per role (canonical names: `orchestrator`, `planner`, `analyst`, `architect`,
`executor`, `debugger`, `critic`, `code-reviewer`, `security-reviewer`,
`test-engineer`, `designer`, `writer`, `code-simplifier`, `explore`,
`document-specialist`):

```jsonc
{
  "team": {
    "roleRouting": {
      "executor": { "provider": "claude", "model": "MEDIUM", "reasoningEffort": "high" },
      "code-reviewer": { "provider": "claude", "lens": "correctness" }
    }
  }
}
```

- `provider`: fixed to `claude` (Muse backbone subagent). Any other
  provider value found in an existing config does not run in this
  environment - the wizard flags it and offers to convert the entry to a
  lens assignment or remove it. `orchestrator` stays model-only as upstream.
- `lens`: the perspective the role's subagent is briefed with (for example
  correctness, security, edge cases). Lens diversity replaces provider
  diversity; the model-independence axis is uncovered by design.
- `model`: tier `HIGH` | `MEDIUM` | `LOW`, or an explicit model ID - the
  **only** key `orchestrator` accepts.
- `reasoningEffort`: `low|medium|high|xhigh|max`.
- unset roles keep their defaults; routing is resolved once at team start
  and frozen for that run.

## Workflow

1. Show current resolution: read the active config file(s) and print each
   configured role with lens/tier/effort, marking defaults and flagging
   any external-provider entries as not runnable here.
2. Ask what to change - one role at a time, offering tiers, effort levels,
   and lens assignments. Confirm each choice before writing.
3. Write the block with a single atomic edit to the project config unless
   the user asks for user scope. Preserve every other key and all comments
   where the format allows.
4. Re-read the file and print the resulting resolution for confirmation.
5. Warn on any external-provider entries left in the config - they fail
   closed at team start in this environment.

## Panel diversity check

Multi-seat panel runs work best when the seats differ. Before such a run,
check the seated panel: if every seat has the same lens and the same tier,
recommend diversifying one seat's lens. Two seats on one lens plus one on
another is acceptable; three identical seats defeats the mechanism and
should be called out before the run starts. Model-family diversity is
uncovered by design - every seat is a Muse backbone subagent.

## Notes

- This skill only writes configuration. It never starts a team, spawns
  agents, or changes routing for an already-running team.
- Upstream `delegationRouting` entries routing to external providers do
  not run in this environment; convert them to lens assignments in
  `team.roleRouting` or remove them.

## Muse 환경 적응

- 호출: 채팅에서 "models 해줘" 또는 /models으로 받는다. /oh-my-claudecode:models 슬래시 명령은 이 환경에 없다.
- 모델 독립 축은 설계상 미확보 - 모든 좌석이 Muse 백본 서브에이전트이며, 다양성은 렌즈와 브리프 변형으로 만든다.
