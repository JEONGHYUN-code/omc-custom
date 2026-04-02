---
description: 작업을 아카이빙하고 knowledge를 갱신한 뒤 커밋을 준비합니다
---

Read the agent constitution from `.claude/rules/agent-constitution.md`, all .md files under `docs/knowledge/`, `docs/plan.md`, and `docs/exec_log.md`.

Update or add .md files under `docs/knowledge/` with any changes or new information learned during this task.

Ensure `docs/commits` exists; create it if not. Create a folder inside it named: current time in KST (e.g. `YYYY-MM-DD_HH-mm-ss`) then an underscore and a very short summary of the task (e.g. `docs/commits/2025-03-10_14-30-00_add-login-api`). Derive the summary from the task goal or plan; keep it brief (a few words). Time zone must be KST (Asia/Seoul). When you need the current time, do not guess.
Use Python to get the current Korea Standard Time (KST, Asia/Seoul).
Example:
```python
from datetime import datetime
from zoneinfo import ZoneInfo

now_kst = datetime.now(ZoneInfo("Asia/Seoul"))
print(now_kst.strftime("%Y-%m-%d %H:%M:%S %Z"))
```

Move `docs/plan.md` and `docs/exec_log.md` and `docs/task_goal.md` into that timestamp folder.

Recreate `docs/task_goal.md` in the `docs/` folder. The recreated file must begin with the heading `# Task Goal` (and may include additional content as needed).

Stage all changes for commit, but for `docs/` stage only `docs/commits/` (exclude the rest of docs from staging). Run:
```
git add -A
git restore --staged docs/
git add -A docs/commits/
```

Do NOT run `git commit`. Only stage the changes. The user will commit manually.

## Suggested Commit Message Format

스테이징 완료 후 사용자에게 아래 형식의 커밋 메시지를 **제안**합니다 (직접 커밋하지 않음).
사소한 커밋(오타, 포맷팅)에서는 trailers를 생략할 수 있습니다.

```
<type>: <description>

<optional body>

Constraint: <이 결정을 형성한 활성 제약>
Rejected: <고려했으나 거부한 대안 | 거부 이유>
Confidence: high | medium | low
Scope-risk: narrow | moderate | broad
```

Types: feat, fix, refactor, docs, test, chore, perf, ci

After completion, summarize what was done and notify the user. In the notice, include:
- The exact name of the newly created folder under `docs/commits/` (format: `timestamp_shortsummary`).
- A short summary in Korean of the work completed, 15 characters or less.
- The suggested commit message (so the user can copy-paste it).

Do not modify code. Do not run `git commit`. Perform only the above steps.
