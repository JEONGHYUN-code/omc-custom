---
paths:
  - "docs/knowledge/**"
---

# Research Rule

Build and maintain deep understanding of the codebase(s) in a structured, scalable way. For AI research projects, also capture experimental context and prior results.

## Output
- `docs/knowledge/` — a folder for all research output. You may use multiple files and subfolders.

## Scope
- One repository may contain multiple codebases. Organize by codebase, by domain, or by topic.
- When adding or updating, consider whether new content belongs in an existing file or a new one.

## Research order
1. Map repository topology
2. Identify system entry points (and codebase boundaries if multiple)
3. Trace major runtime execution flows
4. Analyze major module responsibilities
5. Capture important details and unknowns
6. Create or update content under `docs/knowledge/`

Do not start by summarizing random files.

## Parallel Exploration

연구 범위가 넓은 경우, 병렬 에이전트를 활용합니다:
- **researcher** + **explore** 를 동시에 스폰하여 탐색 속도를 높임
- researcher: 깊이 있는 코드 흐름 추적, 의존성 분석
- explore: 파일 구조 매핑, 패턴 검색, 심볼 인덱싱

## Content to capture

### 일반 코드베이스
- Repository purpose and top-level structure
- Entry points and startup paths
- Runtime architecture and major subsystems
- Module responsibilities, data flow
- Interfaces and external dependencies
- Configuration, build, and deployment

### AI/ML 프로젝트 추가 항목
- 모델 아키텍처 및 학습 파이프라인
- 데이터셋 구조, 전처리 파이프라인, train/val/test 분리 방식
- 실험 추적 설정 (wandb/mlflow/tensorboard)
- 하이퍼파라미터 관리 방식 (config files, argparse, hydra 등)
- 기존 실험 결과 및 벤치마크 기록
- 재현성 관련 설정 (seeds, environment, dependencies)

Maintain an index or README in `docs/knowledge/` so readers can find all content.

## Standards
- Prefer depth on critical paths over uniform coverage
- Favor orchestration logic, domain logic, persistence boundaries, and external interfaces
- Keep the knowledge folder structure clear so downstream stages can use it
- For AI projects: prioritize model architecture, training loop, and evaluation pipeline understanding
