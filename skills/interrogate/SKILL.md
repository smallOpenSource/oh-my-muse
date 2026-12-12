---
name: interrogate
description: "Adversarial pass over a diff or design: three independent reviewers with distinct lenses each try to break it — correctness, security, edge cases — findings merged by severity into a blocking verdict. For contested or high-risk changes."
aliases: []
metadata:
  credits:
    adversarial-panel: pstack
    author: Lauren Tan
    url: "https://github.com/cursor/plugins/tree/main/pstack"
    port: pstack-claude
    port-author: Michael Denyer
    port-url: "https://github.com/michael-denyer/pstack-claude"
---

# Interrogate

Three independent reviewers try to break the work before it ships. Diversity
is the mechanism: reviewers with distinct lenses find different classes of
defects, and agreement across them is high-signal. Every seat is a Muse
backbone subagent in this environment; external model families are
unavailable, and the model-independence axis is uncovered by design. This
is an adversarial lane on top of `review`, not a replacement for it.

## When to use

- a diff or design is contested, high-risk, or security-adjacent
- work is about to ship and a single review pass is not enough evidence
- the user asks to "stress-test", "red-team", or "try to break" a change

## When not to use

- routine changes with passing verification — `review` alone is enough
- the deliverable is an answer, not an artifact under judgment

## Phase 1 — Frame the target

Name exactly what is under interrogation: the diff (default), a design doc,
or an API contract. State the invariants the change must preserve; reviewers
attack those first.

## Phase 2 — Seat the panel

Spawn three reviewers in one message, in the background, each read-only:

- seat the panel as three Muse backbone subagents via `subagent.spawn`,
  one lens per seat, and say which lens each seat got. Role prompts live in
  `~/workspace/custom-skills/local-team/references/agents/` (code-reviewer,
  security-reviewer, critic) - read the prompt file and put it in the spawn
  message with the framed target, the invariants, and the lens
- each reviewer gets the same target by path, the invariants, and one lens:
  correctness, security and trust boundaries, or edge cases and failure modes
- **wait for every reviewer to reach a terminal state and collect its output
  before Phase 3** — reviewers run asynchronously, and merging before they
  finish reports an empty panel; a reviewer that stalls past the stated
  interval is named as missing, not silently dropped. Keep any worktrees
  alive through judging and clean them up only in the final cleanup step
  after verification, as the arena skill sequences it
- instruct each to prove every finding with a run against the real code — a
  failing test, a repro script, or command output that shows the wrong
  behavior; for a design or plan, a prototype or a probe of the current
  tree — and to leave out anything it did not run. No findings is a valid
  result. Findings come back as
  `{severity: blocker|major|minor, claim, evidence, location}` where the
  evidence is the command and the output it printed — a finding without a
  run is dropped

## Phase 3 — Merge

You own the merge. Collect the panels' findings, re-run each finding's
command yourself, and keep only what reproduces and breaks the invariants;
merge findings that share a root cause, and rank the rest by severity. A
claim two reviewers disagree on is a question for the code, not a vote —
resolve it by reading or running. In the reply, say how many findings each
reviewer produced and how many did not survive the rerun, so a clean panel
reads as a result, not a silence.

## Phase 4 — Verdict

- **block**: any blocker finding stands after re-reading the evidence. The
  work goes back to the author lane with the finding list; nothing merges.
- **revise**: only major or minor findings. Fix-forward is safe.
- **pass**: no standing findings. Record the verdict with the reviewers'
  lenses named, in the reply.

The verdict is advisory to `review` and to the human; it never merges or
gates delivery on its own. When interrogation blocks, say what would change
the verdict.

## Phase 5 — Cleanup

After the verdict is delivered, remove any worktrees or scratch directories
created for the panel — on pass, revise, block, and error paths alike.
Reviewer subagents end on their own; nothing panel-created should outlive
the interrogation. Keep the target checkout intact.

## Rules

- Never count your own review as one of the three.
- A reviewer that cannot run (spawn failure, agent limits) is named in the
  verdict as missing; two reviewers still produce a verdict, one does not.
- Findings are about the artifact, not the author; keep the tone clinical.

## Muse 환경 적응

- 호출: 채팅에서 "interrogate 해줘" 또는 /interrogate으로 받는다. /oh-my-claudecode:interrogate 슬래시 명령은 이 환경에 없다.
- 모델 독립 축은 설계상 미확보 - 모든 좌석이 Muse 백본 서브에이전트이며, 다양성은 렌즈와 브리프 변형으로 만든다.
