---
name: arena
description: "Run N parallel candidates at one brief and synthesize: rubric-first framing, isolated fan-out, an independent cross-judge, criterion-by-criterion pick, hand grafting. When one attempt would lock in the wrong shape."
aliases: []
metadata:
  credits:
    arena-workflow: pstack
    author: Lauren Tan
    url: "https://github.com/cursor/plugins/tree/main/pstack"
    port: pstack-claude
    port-author: Michael Denyer
    port-url: "https://github.com/michael-denyer/pstack-claude"
---

# Arena

N parallel candidates attack the same brief; the best artifact is picked
criterion by criterion and strengthened by grafting. Diversity of candidates
is the mechanism: agreement across independent attempts is high-signal, and
divergence exposes what the brief under-specified.

## When to use

- a design or implementation has more than one defensible shape, and the
  first attempt would lock in the wrong one
- judgment-sensitive work: a migration strategy, an API surface, a data
  structure choice, a subtle algorithm
- the user asks for a bakeoff, a comparison of approaches, or "try a few
  ways and pick"

## When not to use

- mechanical edits, contained one-file changes, or work with an obvious
  single answer — run `execute` instead
- research questions whose deliverable is an answer, not an artifact — run
  `research`

## Phase A — Frame

Every candidate gets the same brief, so the brief is the contract.

1. State the artifact each candidate produces.
2. Derive the rubric: 3-6 concrete, gradeable criteria for this task. The
   rubric is the picker's tool in Phase D; candidates never see it.
3. Seat the candidates: parallel `subagent.spawn` dispatches, one per
   candidate, each given its own output location and a distinct lens or
   approach variation so the candidates genuinely differ. Every seat is a
   Muse backbone subagent; external model families are unavailable in
   this environment, and the model-independence axis is uncovered by
   design - diversity comes from lens and brief variation. Use strongly
   differentiated lenses when the work is judgment-sensitive; near-identical
   briefs N times when it is generation-bound.
4. Give each candidate an exclusive output location — a git worktree when
   possible, otherwise a scratch directory. Candidates must not share
   writable state. Wait for every candidate to reach a terminal state and
   collect its artifact. Keep the worktrees alive through judging and
   grafting; clean them up only in the final cleanup step after
   verification.

## Phase B — Fan out

Spawn all candidates in one message, in the background, each with the brief,
its output location, and instructions to return the artifact plus a short
rationale naming the alternatives it considered and rejected. If a candidate
produces nothing, proceed with N-1 and note the dropout. Keep at least two
candidates: when dropouts leave fewer, spawn replacements with fresh lens
variations until two produce artifacts, and say so.

## Phase C — Cross-judge

After all candidates finish, spawn one read-only judge: a Muse backbone
subagent that produced none of the candidates, briefed only with the rubric
and the candidate paths. The judge shares the candidates' model family by
design in this environment, so treat its scores as an independent read, not
a cross-family check. If the judge cannot run, skip it, pick the base alone
in Phase D, and say so.
The judge sees the rubric and the candidates by path label, scores each
criterion, and recommends a base with rationale. It runs while you read.

## Phase D — Pick

Read every candidate end to end. Score each against the rubric criterion by
criterion, not on holistic feel, and compare with the cross-judge when
Phase C ran one. Agreement
on the base confirms the pick; disagreement means one of you is biased or the
rubric is ambiguous — read both rationales before deciding. Tie-break toward
the smaller API and the cleaner boundary (`minimal-code-discipline`).

## Phase E — Graft

Walk each losing candidate once more for what is worth porting — usually one
or two things, not most of it. Fold grafts in by hand so the result stays
coherent under one mental model. Candidates that converge on one shape are
strong agreement: note it and ship the consensus shape. Candidates that
wildly diverge mean Phase A was under-specified: reframe and rerun rather
than averaging the divergence.

## Phase F — Verify

Verify the synthesized artifact under the `verify` skill protocol — real
command output, fresh evidence. A problem the arena missed means either the
rubric was wrong (reframe and rerun) or a graft was missed (back to Phase E).
Do not paper over it.

## Rules

- Never a default gate: arena runs only when explicitly invoked.
- The lead session owns the result; candidate and judge outputs are inputs,
  not verdicts.
- A later `review` judges the synthesized artifact, not the candidates.

## Muse 환경 적응

- 호출: 채팅에서 "arena 해줘" 또는 /arena으로 받는다. /oh-my-claudecode:arena 슬래시 명령은 이 환경에 없다.
- 모델 독립 축은 설계상 미확보 - 모든 좌석이 Muse 백본 서브에이전트이며, 다양성은 렌즈와 브리프 변형으로 만든다.
