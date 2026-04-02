---
paths:
  - "docs/plan.md"
---

# Planning Rule

Goal: Assess requirement clarity, refine if needed via deep-interview, then build a consensus-driven implementation plan through RALPLAN-DR (planner + architect + critic).

## Inputs
- `docs/task_goal.md`
- All .md files under `docs/knowledge/` (use index/README there to locate)

## Output
- `docs/plan.md`

Do not modify code.

## Process

### Phase 1: Deep Interview (모호성 판정)

`docs/task_goal.md`를 분석하여 모호성을 판정합니다:

**모호성 판정 기준:**
- 성공 기준이 정량적으로 정의되지 않음
- 구현 범위가 불명확함
- 핵심 용어/개념의 정의가 빠져있음
- 기술적 제약이 명시되지 않음

**모호한 경우:** 사용자에게 소크라테스식 질문으로 요구사항을 정제합니다.
- 한 번에 2-3개의 핵심 질문만 제시
- 답변을 바탕으로 후속 질문 생성
- 요구사항이 충분히 명확해질 때까지 반복
- 정제된 결과를 `docs/task_goal.md`에 반영

**명확한 경우:** Phase 2로 바로 진행합니다.

### Phase 2: RALPLAN-DR Consensus (3자 합의)

3개 에이전트의 합의로 계획을 수립합니다:

1. **planner** agent: 구현 계획 초안 작성 (file:line 인용, 테스트 가능한 기준)
2. **architect** agent: 아키텍처 리뷰, 트레이드오프 분석, 대안 제시
3. **critic** agent: 계획 리뷰 — 갭 분석, 사전 부검(3가지 실패 시나리오), 리스크 식별

**합의 프로세스:**
- planner가 초안을 제출
- architect가 구조적 피드백 제공 (승인/수정 요청/대안 제시)
- critic가 최종 리뷰 (APPROVE / REVISE / REJECT)
- REVISE인 경우: planner가 피드백 반영 후 재제출 (최대 2회)
- 합의된 계획을 `docs/plan.md`로 출력

### Phase 3: ADR (Architecture Decision Record)

주요 설계 결정마다 다음을 `docs/plan.md` 내에 기록:
- 결정 사항
- 고려한 대안들
- 선택 근거
- 트레이드오프

## `docs/plan.md` must include

1. Goal (and non-goals)
2. Relevant context (reference all .md files under `docs/knowledge/`, avoid re-explaining codebase)
3. Design options considered → chosen approach (with ADR)
4. **Modification boundary**: files allowed to change / small edits only / tests
5. Files to read before modify
6. Constraints and invariants
7. Step-by-step implementation plan (with 5-agent team assignment)
8. Validation strategy
9. Risks and mitigations (including critic's pre-mortem scenarios)
10. Execution checklist

- Keep scope bounded; make the plan implementable without redesign.
- Plan must specify how tasks will be distributed across the 5-agent team in the code stage.
