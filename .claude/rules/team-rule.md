---
paths:
  - "**"
---

# Team Coordination Rule

Agent Teams 환경에서의 팀 조율 규칙. 모든 에이전트는 Opus 모델을 사용합니다.

## 필수 팀 구성 (최소 5 에이전트)

Code 단계에서는 항상 최소 5개 에이전트가 동시에 작업합니다.

- **Team Lead**: 작업 분해, 팀원 스폰, 진행 모니터링, 최종 통합
- **Teammates** (최소 5명): 할당된 작업을 자율적으로 수행

### 기본 팀 구성

| # | Agent | 역할 |
|---|-------|------|
| 1 | architect | 설계 판단, 구조 리뷰 |
| 2 | executor | 핵심 구현 |
| 3 | executor/coder | 병렬 구현 |
| 4 | test-engineer | 테스트 작성/실행 |
| 5 | code-reviewer | 코드 리뷰, 품질 게이트 |

### AI 연구 작업 시 대체 구성

| # | Agent | 역할 |
|---|-------|------|
| 1 | experiment-designer | 실험 설계, 변인 통제 |
| 2 | ml-engineer | ML 파이프라인 구현 |
| 3 | ml-engineer | 병렬 실험 실행 |
| 4 | scientist | 결과 분석, 통계 검증 |
| 5 | code-reviewer | 코드 리뷰 |

team-lead가 작업 성격에 따라 구성을 조정할 수 있지만, 최소 5개는 유지합니다.

## 통신 프로토콜

- 작업 완료 시 Team Lead에게 결과 메시지 전송
- 블로커 발생 시 즉시 Team Lead에게 에스컬레이션
- 팀원 간 직접 메시징은 의존성 있는 작업 간에만 사용
- 브로드캐스트는 전체 팀에 영향을 주는 변경 사항에만 사용
- code-reviewer는 각 팀원의 작업 완료 시 즉시 리뷰 시작

## 작업 분배

- Team Lead가 작업을 생성하고 의존성을 설정
- 팀원은 unassigned + unblocked 작업을 셀프 클레임
- 하나의 작업은 하나의 팀원만 수행 (파일 락킹)
- 작업 완료 시 의존 작업이 자동 unblock

## 파이프라인 단계 전환

1. **plan**: 모든 작업이 정의되고 의존성 설정 완료 → exec으로 전환
2. **exec**: 모든 작업이 completed 상태 → verify로 전환
3. **verify**: PASS → 완료 / FAIL → fix로 전환
4. **fix**: 수정 완료 → verify로 복귀 (최대 3회)

## 충돌 해결

- 같은 파일을 수정하는 작업은 순차 의존성 부여
- 충돌 발생 시 Team Lead가 중재
- 3회 실패 시 architect에게 에스컬레이션

## 크로스 리뷰

팀 작업 완료 전, 다음 크로스 리뷰가 필수입니다:
- code-reviewer가 모든 코드 변경을 리뷰
- architect가 설계 결정을 검증
- test-engineer가 테스트 커버리지를 확인
