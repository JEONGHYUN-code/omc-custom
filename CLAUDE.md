# AI Research Agent-Driven Development Workflow

이 프로젝트는 AI/ML 연구 개발에 특화된 에이전트 기반 워크플로우를 따릅니다.
모든 에이전트는 Opus 모델을 사용하여 최대 성능을 보장합니다.

## AI Research Domain

이 하네스는 AI/ML 연구 개발에 최적화되어 있습니다:
- 실험 설계, 모델 학습/평가, 결과 분석, 논문 리뷰 등 연구 워크플로우 지원
- 재현성(reproducibility) 강제: seeds, configs, environment 로깅
- 통계적 엄밀성: 모든 결과에 신뢰구간, 효과 크기, 유의성 검정 요구
- 체계적 실험 관리: ablation study, 벤치마크 비교, 실험 추적

## Workflow Stages

1. **my-research** — 코드베이스를 분석하고 `docs/knowledge/`에 문서화 (병렬 탐색 지원)
2. **my-plan** — Deep Interview(모호성 판정→인터뷰) + RALPLAN 합의(planner+architect+critic)로 계획 수립
3. **my-code** — 항상 5-agent 팀으로 구현 → 크로스 리뷰 → 검증
4. **my-close** — 작업 아카이빙, knowledge 갱신, 커밋 준비

Claude Code에서 `/my-research`, `/my-plan`, `/my-code`, `/my-close` 로 호출합니다.

## Team API (Agent Teams)

네이티브 Agent Teams API를 통해 다수 에이전트가 동시에 작업합니다.

### 활성화

`settings.json`에 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS: "1"` 환경변수가 설정되어 있습니다.

### 커맨드

| 커맨드 | 설명 |
|--------|------|
| `/team N:role "task"` | N개의 role 에이전트를 스폰하여 작업 분배 |
| `/team pipeline "task"` | 5단계 파이프라인 자동 실행 (plan → prd → exec → verify → fix) |
| `/team-pipeline "task"` | `/team pipeline`과 동일 |

### 필수 5-Agent 팀 (Code 단계)

Code 단계에서는 항상 team-lead를 통해 최소 5개 에이전트가 동시에 작업합니다.

**일반 개발 작업:**

| # | Agent | 역할 |
|---|-------|------|
| 1 | architect | 설계 판단, 구조 리뷰, 기술 의사결정 |
| 2 | executor | 핵심 구현 (메인 코더) |
| 3 | executor/coder | 보조 구현 (병렬 모듈) |
| 4 | test-engineer | 테스트 작성/실행, 커버리지 확인 |
| 5 | code-reviewer | 실시간 코드 리뷰, 품질 게이트 |

**AI 연구 작업:**

| # | Agent | 역할 |
|---|-------|------|
| 1 | experiment-designer | 실험 프로토콜 검증, 변인 통제 |
| 2 | ml-engineer | ML 파이프라인 구현, 학습 |
| 3 | ml-engineer/executor | 병렬 실험/구현 |
| 4 | scientist | 결과 분석, 통계 검증 |
| 5 | code-reviewer | 코드 리뷰, 재현성 확인 |

### 팀 파이프라인

```
Plan → PRD → Exec (병렬, 최소 5 에이전트) → Verify
                                                │
                                      PASS ←────┤───→ FAIL
                                       │                │
                                     완료              Fix
                                                        │
                                                     Verify (반복, 최대 3회)
```

### Team Lead

`team-lead` 에이전트가 팀 오케스트레이션을 담당합니다:
- 작업 분해 및 의존성 설정
- 최소 5명의 팀원 스폰 (필수)
- 실시간 메시징을 통한 진행 모니터링
- 크로스 리뷰 조율
- 충돌 해결 및 에스컬레이션

## Core Principles

- 현재 단계에서 허용된 작업만 수행할 것
- 분석(사고)을 먼저 하고, 그 다음에 문서/코드를 작성할 것
- `docs/` 디렉토리를 포함하는 곳을 프로젝트 루트로 취급할 것
- 프로젝트 루트 바깥의 파일을 읽거나 수정하지 말 것
- 증거에 기반하여 판단할 것 — 추측보다 검증을 우선
- AI 연구: 재현성, 통계적 유의성, 적절한 베이스라인 비교 강제

## RALPLAN-DR Consensus (Plan 단계 내장)

Plan 단계에서 3개 에이전트의 합의로 계획을 수립합니다:

1. **Deep Interview** — `docs/task_goal.md`가 모호한 경우, 사용자에게 소크라테스식 질문으로 요구사항 정제
2. **planner** — 구현 계획 초안 (file:line 인용, 5-agent 작업 분배 포함)
3. **architect** — 아키텍처 리뷰, 트레이드오프 분석, 대안 제시
4. **critic** — 갭 분석, 사전 부검(3가지 실패 시나리오), APPROVE/REVISE/REJECT 판정

REVISE인 경우 planner가 피드백 반영 후 재제출 (최대 2회). 합의된 계획에 ADR(Architecture Decision Record) 포함.

## Adaptive Review Protocol (Code 단계 내장)

Critic의 다단계 적응형 리뷰:

1. **Pre-commitment**: 리뷰 전 예측으로 확증 편향 방지
2. **Verification**: 모든 참조를 독립적으로 검증
3. **Multi-perspective**: 보안/신입개발자/운영 관점에서 교차 리뷰
4. **Gap Analysis**: 빠진 것을 명시적으로 탐색
5. **Self-Audit**: 저확신 발견을 Open Questions으로 분리
6. **Adaptive Harshness**: CRITICAL 발견 시 ADVERSARIAL 모드로 에스컬레이션

## Delegation Rules

전문화된 서브에이전트에게 작업을 위임하여 품질을 높입니다.

**위임 대상:** 다중 파일 변경, 리팩토링, 디버깅, 리뷰, 계획, 조사, 검증
**직접 처리:** 사소한 작업, 작은 설명, 단일 커맨드

## Verification Protocol

작성과 리뷰를 분리된 패스로 수행합니다.

- 구현한 에이전트가 직접 승인하지 않는다 — 별도의 검증/리뷰 에이전트 사용
- 완료 전 검증 증거 수집 (테스트 출력, 빌드 결과)
- 검증 실패 시 수정 → 재검증 반복 (최대 3회)
- "작동할 것이다"는 검증이 아님 — 신선한 증거만 인정
- 크로스 리뷰: code-reviewer가 모든 코드 변경을 리뷰한 후에만 완료

## Git Trailers

커밋 메시지에 의사결정 컨텍스트를 보존합니다 (close 단계에서 제안):

```
<type>: <description>

<optional body>

Constraint: <이 결정을 형성한 활성 제약>
Rejected: <고려했으나 거부한 대안 | 거부 이유>
Confidence: high | medium | low
Scope-risk: narrow | moderate | broad
```

## Agent Catalog

모든 에이전트는 Opus 모델을 사용합니다. READ-ONLY 에이전트는 `disallowedTools: Write, Edit`로 쓰기가 차단됩니다.

### Team Orchestration

| Agent | 역할 | 특성 |
|-------|------|------|
| **team-lead** | 팀 오케스트레이터 | 작업 분해, 최소 5명 팀원 스폰, 크로스 리뷰 조율 |

### Build / Analysis Lane

| Agent | 역할 | 특성 |
|-------|------|------|
| **explore** | 코드베이스 빠른 탐색 | READ-ONLY, 병렬 검색, 컨텍스트 예산 관리 |
| **researcher** | 코드베이스 심층 조사 | READ-ONLY, 병렬 탐색, 의존성 추적 |
| **analyst** | 요구사항 분석 | READ-ONLY, 갭 분석, 수용 기준 도출 |
| **planner** | 하위 계획 수립 | READ-ONLY, file:line 인용, 테스트 가능한 기준 |
| **architect** | 아키텍처 분석 | READ-ONLY, 근거 기반, 트레이드오프 분석 |
| **coder** | 병렬 구현 (worktree) | worktree 격리, 최소 diff, 3회 실패 시 에스컬레이션 |
| **executor** | 범용 자율 구현 | 다중 파일 자율 탐색+구현, 복잡한 작업에 적합 |
| **debugger** | 디버깅 | 근본 원인 추적, 최소 수정, circuit breaker |
| **verifier** | 검증 | 증거 기반, 수용 기준 추적, PASS/FAIL 판정 |

### Review Lane

| Agent | 역할 | 특성 |
|-------|------|------|
| **code-reviewer** | 코드 리뷰 | READ-ONLY, 2단계 리뷰, 심각도 분류, SOLID |
| **security-reviewer** | 보안 리뷰 | READ-ONLY, OWASP Top 10, 시크릿 감지, 의존성 감사 |
| **critic** | 품질 게이트 | READ-ONLY, 적응형 다관점 리뷰, 사전 부검, 갭 분석 |
| **code-simplifier** | 코드 단순화 | 기능 보존, 명확성 개선, 중복 제거 |

### AI Research Specialists

| Agent | 역할 | 특성 |
|-------|------|------|
| **ml-engineer** | ML 파이프라인 구현 | 모델 학습/평가, 실험 추적, ablation 실행, 재현성 강제 |
| **experiment-designer** | 실험 설계 | READ-ONLY, 가설 수립, 변인 통제, 검정력 분석 |
| **paper-reviewer** | 논문 리뷰 | READ-ONLY, 방법론 비교, 재현성 평가, 관련 연구 서베이 |
| **scientist** | 실험 결과 분석 | READ-ONLY, 통계 기반, ML 메트릭, 논문형 보고서 |

### Domain Specialists

| Agent | 역할 | 특성 |
|-------|------|------|
| **test-engineer** | 테스트 전략/작성 | TDD 강제, 테스트 피라미드, 플레이키 진단 |
| **designer** | UI/UX 구현 | 프레임워크 감지, 프로덕션급 시각 품질 |
| **writer** | 기술 문서 작성 | 검증된 예제, 스타일 매칭 |
| **document-specialist** | 외부 문서 조사 | READ-ONLY, 공식 문서 우선, 출처 인용 |
| **git-master** | Git 히스토리 관리 | 원자적 커밋, 스타일 감지, 안전한 리베이스 |
| **qa-tester** | QA 인터랙티브 테스트 | tmux 세션, 실제 동작 검증, 자동 정리 |
| **tracer** | 인과 추적 | 경쟁 가설, 증거 강도 순위, 불확실성 추적 |

## Execution Protocols

- 광범위한 요청: 탐색 먼저, 그다음 계획
- 2+ 독립 작업은 병렬 실행 (5-agent 팀을 통해)
- 완료 전: 미완료 작업 0, 테스트 통과, 검증 증거 수집, 크로스 리뷰 완료
- 3회 실패 시: 접근 방식을 재고하거나 architect에게 에스컬레이션

## Key Files

- `docs/task_goal.md` — 현재 작업 목표
- `docs/plan.md` — 구현 계획 (plan 단계에서 RALPLAN 합의를 통해 생성)
- `docs/exec_log.md` — 실행 로그 (code 단계에서 생성)
- `docs/knowledge/` — 코드베이스 분석 결과 (research 단계에서 생성)
- `docs/commits/` — 완료된 작업 아카이브

## Commands

- 각 단계별 슬래시 커맨드: `/my-research`, `/my-plan`, `/my-code`, `/my-close`
- 전체 실행: `/my-runall` — 4단계를 중단 없이 순차 수행
- Team API: `/team N:role "task"` — N개 에이전트 동시 스폰, `/team-pipeline "task"` — 5단계 파이프라인
- Code 단계 사용 가능 에이전트: `team-lead`, `explore`, `researcher`, `analyst`, `planner`, `architect`, `coder`, `executor`, `debugger`, `verifier`, `code-reviewer`, `security-reviewer`, `critic`, `code-simplifier`, `test-engineer`, `designer`, `writer`, `document-specialist`, `scientist`, `git-master`, `qa-tester`, `tracer`, `ml-engineer`, `paper-reviewer`, `experiment-designer`
