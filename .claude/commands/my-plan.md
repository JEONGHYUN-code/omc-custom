---
description: Deep Interview + RALPLAN 합의를 통해 구현 계획(docs/plan.md)을 수립합니다
---

Read the agent constitution from `.claude/rules/agent-constitution.md`, the plan rule from `.claude/rules/plan-rule.md`, `docs/task_goal.md`, and all .md files under `docs/knowledge/` (use index/README there to locate).

## Phase 1: Deep Interview (모호성 판정)

`docs/task_goal.md`를 분석하여 요구사항의 모호성을 판정합니다.

**모호성 판정 기준:**
- 성공 기준이 정량적으로 정의되지 않음
- 구현 범위(스코프)가 불명확함
- 핵심 용어/개념의 정의가 빠져있음
- 기술적 제약이 명시되지 않음

### 모호한 경우: 소크라테스식 인터뷰

사용자에게 핵심 질문을 제시하여 요구사항을 정제합니다:
- 한 번에 2-3개의 핵심 질문만 제시 (사용자 부담 최소화)
- 답변을 바탕으로 후속 질문 생성
- 요구사항이 충분히 명확해질 때까지 반복 (최대 3라운드)
- 정제된 결과를 `docs/task_goal.md`에 반영

### 명확한 경우: Phase 2로 직행

요구사항이 이미 명확하면 인터뷰 없이 바로 계획 수립으로 진행합니다.

## Phase 2: RALPLAN-DR Consensus (3자 합의)

3개 에이전트의 합의로 계획을 수립합니다:

1. **planner** agent를 스폰: 구현 계획 초안 작성
   - file:line 인용, 테스트 가능한 기준, 5-agent 팀 작업 분배 포함
2. **architect** agent를 스폰: 아키텍처 리뷰
   - 구조적 피드백, 트레이드오프 분석, 대안 제시
3. **critic** agent를 스폰: 최종 품질 게이트
   - 갭 분석, 사전 부검 (3가지 실패 시나리오), 리스크 식별
   - 판정: APPROVE / REVISE / REJECT

**합의 프로세스:**
- APPROVE → `docs/plan.md` 출력
- REVISE → planner가 피드백 반영 후 재제출 (최대 2회 반복)
- REJECT → 사용자에게 근본적 문제 보고

## Phase 3: Plan Output

합의된 계획을 `docs/plan.md`로 출력합니다. 반드시 다음을 포함:
- Goal (and non-goals)
- Design options considered → chosen approach (with ADR)
- Modification boundary
- 5-agent team 작업 분배
- Step-by-step implementation plan
- Validation strategy
- Risks and mitigations (critic's pre-mortem 포함)

Do not modify code. Make the plan concrete, reviewable, and bounded.
