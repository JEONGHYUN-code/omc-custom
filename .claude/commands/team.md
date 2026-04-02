---
description: Agent Teams을 활용하여 다수 에이전트가 동시에 작업합니다. 형식 - /team N:role "task" 또는 /team pipeline "task"
---

# Team Command

네이티브 Agent Teams API를 사용하여 다수 에이전트를 동시에 스폰하고 조율합니다.
모든 에이전트는 Opus 모델을 사용합니다.

## 사용법

```
/team N:role "task description"
/team pipeline "task description"
```

## 모드

### Direct Mode: `/team N:role "task"`

N개의 role 에이전트를 스폰하여 작업을 분배합니다.

**예시:**
- `/team 3:executor "모든 TypeScript 에러 수정"`
- `/team 2:ml-engineer "모델 학습 파이프라인 구현"`
- `/team 1:architect 2:executor "API 모듈 리팩토링"`

### Pipeline Mode: `/team pipeline "task"`

5단계 파이프라인을 자동으로 실행합니다. 자세한 내용은 `/team-pipeline`을 참조하세요.

## Instructions

Read the agent constitution from `.claude/rules/agent-constitution.md` and the team rule from `.claude/rules/team-rule.md`.

### Direct Mode 실행 절차

1. **작업 분석**: 전체 작업을 독립적인 하위 작업으로 분해
2. **팀원 스폰**: 요청된 에이전트를 Agent Teams로 스폰 (모두 Opus)
3. **작업 분배**: 공유 작업 목록에 하위 작업 등록, 팀원이 셀프 클레임
4. **모니터링**: 팀원 진행 상황 모니터링, 블로커 해결
5. **통합**: 모든 팀원 완료 후 결과 통합 및 검증

### 사용 가능한 에이전트

**Build/Analysis:** `explore`, `researcher`, `analyst`, `planner`, `architect`, `coder`, `executor`, `debugger`, `verifier`
**Review:** `code-reviewer`, `security-reviewer`, `critic`, `code-simplifier`
**Domain:** `test-engineer`, `designer`, `writer`, `document-specialist`, `git-master`, `qa-tester`, `tracer`
**AI Research:** `ml-engineer`, `paper-reviewer`, `experiment-designer`, `scientist`

### 통신 프로토콜

- 작업 완료 시 Team Lead에게 결과 메시지 전송
- 블로커 발생 시 즉시 에스컬레이션
- 같은 파일을 수정하는 작업은 순차 의존성 부여
- 3회 실패 시 architect에게 에스컬레이션

### 예시 워크플로우

```
사용자: /team 3:executor "src/ 디렉토리의 모든 deprecated API 제거"

Team Lead 분석:
1. deprecated-auth.ts 제거 → executor (단일 파일)
2. deprecated-utils.ts 제거 및 호출부 업데이트 → executor (다중 파일)
3. deprecated-api.ts 제거 및 라우터 재설정 → executor (복잡)

스폰: executor × 3 (모두 Opus)
각 팀원이 독립적으로 작업 → 완료 후 통합
```
