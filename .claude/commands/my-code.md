---
description: 승인된 계획에 따라 5-agent 팀으로 코드를 구현합니다
---

Read the agent constitution from `.claude/rules/agent-constitution.md`, the code rule from `.claude/rules/code-rule.md`, the team rule from `.claude/rules/team-rule.md`, `docs/task_goal.md`, `docs/plan.md`, and all .md files under `docs/knowledge/` if needed (use index/README there to locate).

First perform internal analysis of the approved plan and the target files.
Do not modify code yet.

Read the files listed in "Files to read before modify".

## Mandatory Team Execution (항상 5-agent 팀)

Code 단계는 항상 team-lead를 통해 최소 5개 에이전트가 동시에 작업합니다.

### 실행 절차

1. **team-lead** 에이전트를 스폰하여 다음을 위임:
   - `docs/plan.md`의 구현 단계를 하위 작업으로 분해
   - 최소 5개 에이전트를 역할별로 스폰
   - 독립 작업은 병렬 실행, 의존 작업은 순차 실행
   - 작업 목록의 진행 상태 실시간 모니터링
   - 모든 팀원 간 크로스 리뷰 조율

2. **기본 5-agent 팀 구성:**

   | # | Agent | 역할 |
   |---|-------|------|
   | 1 | architect | 설계 판단, 구조 리뷰, 기술 의사결정 |
   | 2 | executor | 핵심 구현 (메인 코더) |
   | 3 | executor/coder | 보조 구현 (병렬 모듈) |
   | 4 | test-engineer | 테스트 작성/실행, 커버리지 확인 |
   | 5 | code-reviewer | 실시간 코드 리뷰, 품질 게이트 |

3. **AI 연구 작업 시 대체 구성:**

   | # | Agent | 역할 |
   |---|-------|------|
   | 1 | experiment-designer | 실험 프로토콜 검증 |
   | 2 | ml-engineer | ML 파이프라인 구현 |
   | 3 | ml-engineer/executor | 병렬 실험/구현 |
   | 4 | scientist | 결과 분석, 통계 검증 |
   | 5 | code-reviewer | 코드 리뷰 |

   team-lead가 `docs/plan.md` 분석 후 작업 성격에 맞게 에이전트를 배치합니다.

4. team-lead가 모든 작업 완료를 보고하면 Verification 단계로 진행
5. `docs/plan.md` 상태 갱신과 `docs/exec_log.md` 작성은 메인 에이전트가 담당

---

Then delegate to team-lead for implementation of the approved plan.

Only modify files inside the modification boundary.
If changes outside the boundary are required, stop and report instead of continuing silently.

Update `docs/plan.md` status as you work.
Write `docs/exec_log.md`.
Validate changes before marking work complete.

## Subagent Delegation (team-lead 외 추가 위임)

team-lead가 관리하는 5-agent 팀 외에, 필요시 추가 서브에이전트를 위임할 수 있습니다:

**탐색/분석:**
- **explore** agent: 파일/패턴을 빠르게 찾을 때
- **researcher** agent: 코드베이스의 특정 부분을 깊이 조사해야 할 때
- **document-specialist** agent: 외부 API/프레임워크 문서를 조사해야 할 때
- **paper-reviewer** agent: 관련 논문/방법론을 리뷰해야 할 때

**디버깅/추적:**
- **debugger** agent: 버그의 근본 원인 추적이 필요할 때
- **tracer** agent: 복잡한 문제의 인과 관계를 추적해야 할 때

**문서/기록:**
- **writer** agent: 기술 문서 작성이 필요할 때
- **git-master** agent: 원자적 커밋 분리나 히스토리 정리가 필요할 때

## Verification (구현 완료 후)

구현이 완료되면, close 단계 전에 다음 검증을 수행합니다:

1. **verifier** agent에게 검증 위임
   - 빌드 성공 확인 (신선한 출력 필수)
   - 테스트 통과 확인 (신선한 출력 필수)
   - `docs/plan.md`의 수용 기준 대비 VERIFIED / PARTIAL / MISSING 상태 확인
2. 검증 실패 시 수정 → 재검증 (최대 3회)
3. **code-reviewer** agent에게 리뷰 위임
   - CRITICAL/HIGH 이슈 발견 시 수정 후 재리뷰
4. **critic** agent에게 적응형 리뷰 위임 (중요한 변경 시)
   - Pre-commitment → Multi-perspective → Gap Analysis → Self-Audit
   - CRITICAL 발견 시 ADVERSARIAL 모드로 에스컬레이션

검증이 PASS되어야 close 단계로 진행합니다. "작동할 것이다"는 검증이 아닙니다.

After verification passes, perform the close steps: read and follow the instructions in the `/my-close` command.
