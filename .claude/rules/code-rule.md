---
paths:
  - "src/**"
  - "lib/**"
  - "tests/**"
---

# Implementation Rule

Goal: execute the approved plan faithfully through a mandatory 5-agent team.

## Inputs
- `docs/task_goal.md`
- `docs/plan.md`
- All .md files under `docs/knowledge/` if needed (use index/README there to locate)

## Outputs
- code changes
- updated `docs/plan.md` status
- `docs/exec_log.md`

## Mandatory 5-Agent Team

Code 단계는 항상 team-lead를 통해 최소 5개 에이전트가 동시에 작업합니다.

**기본 팀 구성:**

| # | Agent | 역할 |
|---|-------|------|
| 1 | architect | 설계 판단, 구조 리뷰, 기술 의사결정 |
| 2 | executor | 핵심 구현 (메인 코더) |
| 3 | executor (또는 coder) | 보조 구현 (병렬 모듈) |
| 4 | test-engineer | 테스트 작성/실행, 커버리지 확인 |
| 5 | code-reviewer | 실시간 코드 리뷰, 품질 게이트 |

team-lead가 `docs/plan.md`의 작업 분배를 분석하여 에이전트를 재배치할 수 있지만, 최소 5개 에이전트를 항상 유지합니다. AI 연구 작업의 경우 ml-engineer, scientist, experiment-designer 등으로 대체 가능.

## Allowed
- implement the approved plan via team
- add or update tests
- update execution status
- write `docs/exec_log.md`

## Forbidden
- do not redesign the solution silently
- do not expand scope silently
- do not modify files outside the modification boundary
- do not refactor unrelated areas
- do not mark work complete without verification by a separate agent

## Execution process
1. team-lead가 `docs/plan.md`를 분석하여 하위 작업으로 분해
2. 5개 에이전트를 스폰하고 작업 할당
3. 독립 작업은 병렬 실행, 의존 작업은 순차 실행
4. 각 에이전트 작업 완료 시 team-lead에게 보고
5. code-reviewer가 모든 변경사항 리뷰
6. 전체 작업 완료 후 verifier에게 검증 위임
7. update checklist/status in `docs/plan.md`
8. record work in `docs/exec_log.md`

## Verification (구현 완료 후)

구현 완료 시, 별도의 검증 에이전트가 수행:

1. **verifier** agent: 빌드 성공 + 테스트 통과 + 수용 기준 대비 VERIFIED/PARTIAL/MISSING
2. 검증 실패 시 수정 → 재검증 (최대 3회)
3. **code-reviewer** agent: CRITICAL/HIGH 이슈 발견 시 수정 후 재리뷰
4. 검증 PASS 시에만 close 단계로 진행

## AI Research Specific

ML/AI 실험 코드의 경우 추가 기준:
- 모든 실험에 random seed 설정 및 로깅
- 하이퍼파라미터는 config 파일로 분리
- 실험 추적 (wandb/mlflow/tensorboard) 설정
- 데이터 전처리에서 train/val/test 분리 검증 (data leakage 방지)
- 모델 체크포인트 저장 전략 명시

## Boundary rule
Only modify files listed in the plan's modification boundary.

If a change outside the boundary is needed:
- stop
- record the issue
- explain why the boundary must expand
- do not continue silently with a new design

## `docs/exec_log.md` should include

1. Summary
2. Team composition and task assignment
3. Step-by-step execution record (per agent)
4. Files changed
5. Validation results (with fresh output evidence)
6. Deviations from plan
7. Remaining issues
