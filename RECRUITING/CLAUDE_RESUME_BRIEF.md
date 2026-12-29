# Claude resume editing brief

## Task

Rewrite the supplied resume for serious technical recruiting without changing the factual record.

This candidate is a secondary-school student in Nepal. The goal is to make the existing work easier for a technical reader to understand.

Do not manufacture seniority.

## Desired impression

A technically serious student engineer who builds systems independently, tests them carefully, and works comfortably across AI systems, software engineering, and scientific computing.

Avoid making the candidate sound like:
- a generic AI enthusiast
- a startup founder
- a fake research scientist
- an experienced production engineer
- a marketing persona

## Priority evidence

1. Vector / Zenith
2. SAR Cosmos
3. Shiksha
4. Verifier / provenance work
5. external recognition
6. mentoring and leadership

## Writing rules

- Prefer concrete nouns and verbs.
- Use measured numbers only when the source supports them.
- Preserve uncertainty words such as "historical", "tested", "archived", and "under review".
- Do not replace a specific limitation with promotional language.
- Keep bullets compact.
- Avoid repeated three-part constructions.
- Avoid "not X, but Y" phrasing.
- Avoid "cutting-edge", "revolutionary", "passionate", "innovative", "leveraging", "groundbreaking", and similar filler unless a direct quote requires it.
- Avoid em dashes where a period, comma, colon, or parentheses is clearer.
- Do not use fake quotes.
- Do not add metrics that were not supplied.
- Do not imply professional employment from independent projects.
- Do not say "production" unless the supplied evidence explicitly establishes production use.
- Do not say "deployed" unless the supplied evidence establishes deployment.
- Do not claim a bachelor's degree.
- Do not claim U.S. work authorization.
- Do not claim frontier-model parity.
- Do not claim general security guarantees.
- Do not say verifier v3.3 is merged into main.

## Vector / Zenith treatment

This project is the deepest technical work in the portfolio and should be visible.

Describe it as independent AI systems engineering or AI systems research and engineering.

Use:
- local LLM inference
- llama.cpp
- Qwen3.5-0.8B-Q4_0
- RTX 3050 / laptop-class constraint
- retrieval
- memory
- provenance
- verification
- tool orchestration
- benchmark/evaluation work
- 175.34 tok/s as historical throughput, clearly scoped
- 33 modules / 350 tests
- 36/36 integration tests
- 3,312/3,312 tested mutations rejected

Keep the scope of these results explicit.

## Output

Create:
1. one-page master technical resume
2. AI systems / inference version
3. software / systems version

The three versions should share the same factual backbone but change emphasis, not invent new content.


## Cover letters and application answers

The companion refinement protocol is in `RECRUITING/CLAUDE_REFINEMENT_PROTOCOL.md`. Use it for both resumes and cover letters.
