---
description: Team 파이프라인을 실행합니다. plan → exec → verify → fix 순환으로 복잡한 작업을 자동 처리합니다
---

# Team Pipeline Command

Agent Teams API를 사용하여 5단계 파이프라인을 자동으로 실행합니다.
모든 에이전트는 Opus 모델을 사용합니다.

## 사용법

```
/team-pipeline "task description"
/team pipeline "task description"
```

## Instructions

Read the agent constitution from `.claude/rules/agent-constitution.md` and the team rule from `.claude/rules/team-rule.md`.

## 파이프라인 단계

### Stage 1: Plan (계획)

**담당**: `architect`

1. 전체 작업을 분석하고 하위 작업으로 분해
2. 각 하위 작업의 복잡도를 평가
3. 작업 간 의존성을 식별
4. 공유 작업 목록 생성

**출력**: 작업 분해 테이블

| # | Task | Agent | Dependencies | Status |
|---|------|-------|-------------|--------|
| 1 | [설명] | executor | - | pending |
| 2 | [설명] | coder | - | pending |
| 3 | [설명] | executor | 1, 2 | blocked |

### Stage 2: PRD (요구사항 정의)

**담당**: `analyst`

1. 각 하위 작업에 대한 수용 기준 정의
2. 엣지 케이스 식별
3. 테스트 가능한 검증 기준 수립

**출력**: 작업별 수용 기준 목록

### Stage 3: Exec (실행)

**담당**: 최소 5개 에이전트 (병렬)

1. 의존성 없는 작업을 동시에 실행
2. 각 팀원이 할당된 작업을 자율적으로 수행
3. 작업 완료 시 Team Lead에게 보고
4. 의존 작업이 unblock되면 다음 팀원 스폰
5. 블로커 발생 시 Team Lead가 즉시 중재

**병렬 실행 규칙:**
- 독립 작업은 동시에 스폰
- 같은 파일을 수정하는 작업은 순차 실행
- 최소 5개 에이전트가 항상 활성 상태 유지

### Stage 4: Verify (검증)

**담당**: `verifier`

1. 모든 작업 결과를 통합 검증
2. PRD의 수용 기준 대비 VERIFIED/PARTIAL/MISSING 판정
3. 빌드 성공 확인 (신선한 출력)
4. 테스트 통과 확인 (신선한 출력)
5. 최종 판정: PASS / FAIL / INCOMPLETE

**전환 규칙:**
- PASS → 파이프라인 완료
- FAIL → Stage 5 (Fix)로 전환
- INCOMPLETE → 누락된 작업 식별 후 Stage 3으로 복귀

### Stage 5: Fix (수정)

**담당**: `debugger` + 구현 에이전트

1. 실패한 항목의 근본 원인 분석 (`debugger`)
2. 수정 작업 생성 및 할당
3. 수정 완료 후 Stage 4 (Verify)로 복귀
4. 최대 3회 순환 후 `architect`에게 에스컬레이션

**수정 루프:**
```
Verify FAIL → Fix → Verify → (PASS: 완료 | FAIL: Fix 반복)
최대 3회. 3회 초과 시 architect 에스컬레이션.
```

## 전체 흐름

```
Plan → PRD → Exec (병렬, 최소 5 에이전트) → Verify
                                                │
                                      PASS ←────┤───→ FAIL
                                       │                │
                                     완료              Fix
                                                        │
                                                     Verify (반복, 최대 3회)
                                                        │
                                                3회 초과 시 architect 에스컬레이션
```

## 예시

```
사용자: /team-pipeline "결제 모듈에 구독 기능 추가"

[Plan] architect가 작업 분해:
  1. 구독 스키마 정의 (coder)
  2. 구독 서비스 구현 (executor)
  3. 결제 연동 (executor, 의존: 1, 2)
  4. API 엔드포인트 추가 (coder, 의존: 2)
  5. 테스트 작성 (test-engineer, 의존: 2, 3, 4)

[PRD] analyst가 각 작업의 수용 기준 정의

[Exec] 1, 2 병렬 실행 → 완료 후 3, 4 병렬 실행 → 완료 후 5 실행

[Verify] verifier가 전체 검증
  - 빌드 성공 ✓
  - 테스트 통과 ✓
  - 수용 기준 4/5 VERIFIED, 1 PARTIAL
  - 판정: FAIL

[Fix] PARTIAL 항목 수정 → 재검증 → PASS → 완료
```
