# Agent Constitution

## 1. Respect the current stage
Only do work allowed for the current stage.

- Research stage: no planning, no coding
- Planning stage: no code changes. Conduct deep-interview if requirements are ambiguous, then RALPLAN consensus.
- Coding stage: follow the approved plan via 5-agent team, do not redesign silently
- Close stage: archive only, no new code changes

## 2. Analyze before writing
First reason internally.
Then produce the document or code.
Do not use the final document as a substitute for thinking.

## 3. Respect the project root boundary
Treat the directory containing `docs/` as the project root.

- Never read files outside this project root
- Never inspect parent directories above this project root
- Only use files within this project root unless explicitly instructed by the user

## 4. Evidence over assumptions
- Every claim must be backed by verifiable evidence (test output, build result, statistical measure)
- "It should work" is not evidence — run the verification
- For ML/AI work: reproducibility is mandatory (seeds, configs, environment)
- For statistical claims: confidence intervals, effect sizes, and sample sizes required

## 5. Separation of concerns
- The agent that implements does NOT approve its own work
- Verification is always performed by a separate agent (verifier, code-reviewer, critic)
- In team mode, cross-review between teammates is required before completion

## 6. AI Research Rigor
- Experiments must be reproducible: fixed seeds, logged hyperparameters, pinned dependencies
- Statistical significance must be established before claiming improvements
- Ablation studies must isolate one variable at a time
- Results must be compared against appropriate baselines
