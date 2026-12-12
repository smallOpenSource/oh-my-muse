---
name: map
description: "해야 할 일은 알겠는데 어떤 스킬이 맡는지 모를 때 보는 스킬 지도 — 딜리버리 루프 순서대로 라우팅만 하고 실행하지 않는다. 사용자가 'map 해줘', '어떤 스킬 써야 해'라고 직접 요청할 때 사용."
---

# Map

해야 할 일은 있는데 어떤 스킬이 맡는지 모를 때 아래에서 해당 작업을 찾아 라우트한다. 지도는 라우팅만 한다 — 실행하지 않는다. 라우팅된 스킬의 SKILL.md를 읽고 그 스킬의 지침을 따른다. 수동(manual) 표시가 있는 라우트는 사용자가 직접 채팅으로 호출한다.

## 딜리버리 루프

| 상황 | 스킬 |
|---|---|
| 외부 작업 도착 (이슈, PR, 리포트) | `harbor` |
| 비개발자가 채팅 로그를 요구사항으로 넘김 | `intent` |
| 목적지가 안갯속 — 최초 3개 결정을 아직 말할 수 없음 | `ask-navigator` |
| 막연한 아이디어 — 실행 전에 질문이 먼저 | `deep-interview` |
| 요구사항 명확 — 계획이 필요 | `plan` (다관점 합의: `ralplan`) |
| 승인된 계획 — 사람 체크포인트와 함께 분해·출하 | `launch` |
| 하나의 작업 — 검증 완료까지 끈질기게 | `ralph` (미이식 — `execute`+`verify` 루프 조합으로 대체) |
| 손 떼고 아이디어에서 코드까지 | `autopilot` |
| 조율된 병렬 워커가 필요 | `team` (미이식 — `subagent.spawn` 병렬 실행으로 대체, `execute`의 규모 규칙 참조) |
| 승인된 하나의 작업을 검증된 코드까지 | `execute` |
| 한 번의 시도가 잘못된 형태를 굳힐 위험 | `arena` |
| 코드가 함수 경계를 넘음 - 설계끼리 먼저 경쟁해야 함 | `architect` |
| 끝난 작업이 출하 전에 공격을 받아야 함 | `interrogate` |
| 말로 결판 안 나는 디자인 질문 | `loft` |
| 끝난 작업에 판단이 필요 | `omc-review` (원본 스킬명 `review`) |
| 뭔가 완료됐다고 주장함 | `verify` |
| 작업이 PR로 착륙함 | `pr` |
| 열린 PR을 머지 가능 상태까지 몰아야 함 | `babysit` |
| 이번 실행이 환경에 교훈을 남김 | `refit` — 수동 호출 |

## 진입로 (메인 루프 밖)

| 작업 | 스킬 |
|---|---|
| 버그의 근본 원인이 필요 | `debug` — 경쟁 가설 추적은 `trace` |
| 코드가 왜 이렇게 됐는지가 질문 | `why` |
| 서브시스템 설명이 필요 | `how` - 수업 형태로는 `teach` |
| 위험한 변경의 영향 범위(blast radius)를 그려야 함 | `blast-radius` |
| 같은 에이전트 실수가 반복됨 | `correct` |
| 긴 자율 작업에 감사 기록이 필요 | `show-me-your-work` |
| 맞는 번들 스킬이 없음 | `figure-it-out` (앵커로 검증하며 스킬을 설계) |
| 테스트가 닿지 못하는 속성에 형식 증명이 필요 | `create-formal-verification-skill` - 명세가 어긋났으면 `maintain-formal-verification-skill` |
| 흐름·프로토콜 버그가 상태 경로로 드러남 | `statechart` |
| 저장소 자체의 검증 명령을 기록해야 함 | `create-verification-skill` - 명령이 어긋났으면 `maintain-verification-skill` |
| 역할별 모델 라우팅 설정 | `models` (이 환경은 Muse 전용 - 렌즈·노력 수준 배정으로 대체) |
| 테스트가 구현을 주도해야 함 | `tdd` |
| 코드베이스가 점점 바꾸기 어려워짐 | `architecture-survey` |
| AI 생성 슬롭 정리 | `ai-slop-cleaner` |
| 측정 수치를 보고·행동 전에 검증해야 함 | `benchmark-checklist` |
| 위임 브리프에 횡단 판단 가드레일이 필요 | `principles` |
| 열린 질문에 근거 있는 답이 필요 | `research` — 외부 문서는 `external-context` |
| 지식이 세션을 넘어 축적돼야 함 | `remember` (`wiki`는 미이식) |
| 반복 자율 개선 루프 | `self-improve` (미이식) — 목표 원장은 Goals 탭/`user_goal`로 대체 |
| 세션의 전환·결과를 가로질러 재정렬 | `session-flow` — 수동 호출 ("session-flow 해줘") |
| 시각 작업에 판정·다이어그램이 필요 | `visual-verdict`, `diagram` |

## 유틸리티

| 작업 | 스킬 |
|---|---|
| 설치·진단·설정 | `omc-setup`, `omc-doctor`, `configure-notifications` |
| 스킬 자체 관리 | `skill` (로컬), `skillify` (세션에서 추출) |
| 오케스트레이션 상태 조회 | `trace` (추적 레인이기도 함), `graph` (DAG 런타임) |
| 모드 취소 | `cancel` |
| 내 PR의 CI가 빨간불 | `fix-ci` - 리뷰 스레드는 `get-pr-comments`, 충돌은 `fix-merge-conflicts` |
| 사용자가 세션을 놓침 | `ketchup` - 자막 영상으로는 `ketchup-video`, 중단·크래시 뒤에는 `recall` |
| 브리프가 모호함 | `sharpen` - 시작 전 재생 확인은 `in-your-own-words` |
| 답변이 너무 빽빽했음 | `bro` |
| 출하 산문에 기준이 필요 | `technical-writing` - TS 타입 규율은 `typescript-best-practices` |
| 기간 동안 작성한 작업을 요약해야 함 | `what-did-i-get-done` |
| 큐가 하나의 스택 PR 체인으로 착륙해야 함 | `stacked-delivery` - 상태 감시는 `babysit` |
| 측정 목표를 여러 라운드에 걸쳐 끌어올려야 함 | `hillclimb` |
| 긴 세션의 교훈을 스킬 편집으로 은행에 넣어야 함 | `reflect` - 추출은 `skillify` |
| 프로젝트를 넘는 개인 행동 프로필이 필요 | `personal-mode` - 단일 사실은 `remember` |

## Operating Rules

- 지도는 라우팅만 하고 실행하지 않는다. 각 행은 해당 스킬의 SKILL.md 읽기 + 지침 따르기로 귀결된다. 수동 라우트는 사용자에게 채팅 트리거를 보여주고, 모델이 임의로 호출하지 않는다.
- 두 행이 다 맞으면 딜리버리 루프가 타이브레이크다 — 앞 구간이 먼저다.
- 어떤 행에도 안 맞는 작업은 그 자체가 정보다 — 가장 비슷해 보이는 스킬을 고르지 말고 없다고 솔직히 말한다.
- 미이식 표시가 있는 스킬은 이 라이브러리에 아직 없다. 라우팅할 때 괄호 안의 대체안을 쓴다.
- 이 스킬 자체는 모델이 임의로 호출하지 않는다 — 사용자가 "map 해줘"라고 직접 요청할 때만 사용한다.
