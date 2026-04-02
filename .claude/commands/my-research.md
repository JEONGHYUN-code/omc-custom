---
description: 코드베이스를 분석하고 docs/knowledge/에 구조화된 문서를 생성합니다
---

Read the agent constitution from `.claude/rules/agent-constitution.md` and the research rule from `.claude/rules/research-rule.md`.

First perform internal analysis of the repository. Do not write under `docs/knowledge/` yet.

## Parallel Exploration

연구 범위가 넓은 경우, 병렬로 탐색 에이전트를 활용합니다:
- **researcher** agent: 코드 흐름 추적, 의존성 분석, 깊이 있는 조사
- **explore** agent: 파일 구조 매핑, 패턴 검색, 심볼 인덱싱

두 에이전트를 동시에 스폰하여 탐색 속도를 높입니다. 단, 소규모 프로젝트에서는 직접 탐색해도 무방합니다.

## Research Order

1. repository topology (and codebase boundaries if multiple)
2. entry points
3. runtime execution flows
4. major module responsibilities
5. important details and unknowns

### AI/ML 프로젝트 추가 조사 항목
6. 모델 아키텍처 및 학습 파이프라인
7. 데이터셋 구조 및 전처리 방식
8. 실험 설정 (config, 하이퍼파라미터, 추적 도구)
9. 기존 실험 결과 및 벤치마크
10. 재현성 설정 (seeds, environment)

After the analysis is complete, create or update .md files under `docs/knowledge/`. Use as many files and subfolders as needed; split or reorganize for clarity and scale. Maintain an index or README in `docs/knowledge/` so readers can find and use all .md files there.

Do not create plans. Do not modify code.
