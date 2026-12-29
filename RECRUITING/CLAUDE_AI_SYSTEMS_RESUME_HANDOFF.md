# AI Systems Resume — Claude Handoff

Purpose: refine the AI / inference resume for technical readers at AI infrastructure, inference, local-model, and systems companies.

This is an editorial handoff, not a new source of facts. The canonical factual source remains:
RECRUITING/CANONICAL_FACT_SHEET.md
and the factual draft remains:
RECRUITING/RESUME_CLAUDE_SOURCE.md

## Positioning

The candidate is a secondary-school student who has built unusually serious independent AI systems work on constrained hardware.

The resume should make a technical reader understand, within the first third of the page:

1. the candidate is still a student;
2. Vector / Zenith is real hands-on systems work, not a classroom AI project;
3. the work includes implementation, testing, failure analysis, and measurement;
4. the candidate also has a real independent combinatorics research record with a public preprint and a current journal submission.

Do not try to disguise the candidate's age or stage. That contrast is part of the story.

## Primary hierarchy

1. Vector / Zenith
2. independent combinatorics research
3. SAR Cosmos
4. compact recognition section
5. mentoring / leadership
6. skills

Do not let awards occupy more visual space than the strongest engineering or research evidence.

## Research placement

The research preprint is unusually valuable for research-oriented readers.

Use the exact public title:
"Induced saturation of 2C2 in the Boolean lattice: an improved lower bound and exact values up to dimension 10"

Safe status wording:
"Hexagon preprint, Dec. 2026; manuscript submitted to Journal of Combinatorial Theory, Series A, under review."

Do NOT write:
- published in JCTA
- accepted by JCTA
- peer-reviewed by JCTA
- forthcoming in JCTA

The JCTA status is currently user-reported and should be treated as submission/under-review status.

The public Hexagon record says the work proves an improved lower bound, establishes exact values 2n for 7≤n≤10 by exhaustive search, and gives two size-2n families for every n≥7. Keep mathematical claims concise on the one-page resume.

## Vector bullet priorities

Highest value:
- local Qwen + llama.cpp implementation on Ryzen 7 4800H / RTX 3050 hardware
- surrounding execution system: controller, policy/scoped tools, retrieval, governed memory, provenance, verification, traces, resource control
- M4: 33 modules, 350 tests, 0 failures, 1 skip
- verifier audit: 36/36 affected integration tests and 3,312/3,312 deterministic provenance mutations rejected
- Real-Qwen holdout: 120 calls across 32 tasks, with observed wrong answers converted to abstentions in the tested holdout
- historical 175.34 tok/s benchmark, explicitly framed as throughput in one configuration

Lowest priority:
- architectural terminology that does not communicate a concrete implementation
- future features
- broad claims about capability

## Important wording constraints

Prefer:
- built
- implemented
- tested
- audited
- measured
- investigated
- rejected
- abstained
- reproduced
- compared
- proved, only when a mathematical theorem in the source supports it

Avoid:
- pioneered
- revolutionized
- transformed
- state-of-the-art
- production-grade
- enterprise-ready
- highly scalable
- robust security
- autonomous intelligence
unless a specific source proves the claim.

Do not describe the verifier results as proof of general security.
Do not describe 175.34 tok/s as an intelligence or reasoning result.
Do not imply the 3,312 mutation cases cover all possible attacks.
Do not imply the Real-Qwen holdout proves general reliability.
Do not imply Experiment Zero is solved.
Do not turn a JCTA submission into an acceptance or publication.

## One-page cut order

If the page is too long, cut in this order:

1. FoodCheck AI
2. secondary recognition wording
3. detailed mentoring sub-bullets
4. less relevant skills/frameworks

Do NOT cut:
- Vector quantitative evidence
- the research preprint + JCTA submission status
- SAR Cosmos
- education/status
- core links
- the distinction between measured evidence and unproven claims

## Visual target

Aim for a dense but readable technical resume, not a decorative student resume.

Avoid:
- progress bars
- skill percentages
- giant headings
- badge walls
- excessive icons
- multi-column compression that hurts readability
- oversized name treatment

The document should still scan in roughly 15-20 seconds.

## Profile section

Keep it to 1-2 sentences.

The strongest positioning is approximately:
student engineer + independent AI systems + constrained hardware + testing/evaluation + independent combinatorics research.

Do not call the candidate:
- AI expert
- ML engineer with professional experience
- researcher unless the specific context supports the label
- security engineer as a primary identity

## Recognition

Keep the strongest external signals, but compress them.

Highest-priority:
- NASA Space Apps 2026 Global Nominee / Galactic Problem Solver
- Glocal Top 20 Under 20, STEM & Technology Innovation, selected from 791
- IPhyC 2026 selected among 15 featured

IYMC and IYNA can stay only if space allows.

## Skills

Keep only skills that are both supported by the fact sheet and useful for AI systems / software systems roles.

Prefer technical breadth that signals actual implementation:
Python, C/C++, JavaScript, Linux, Git/GitHub, testing/debugging, Node.js, Django, Three.js, OpenCV, YOLOv8, Google Earth Engine.

Do not add tools from a job description just to match keywords.

## Required Claude output

Return:

1. polished one-page resume
2. concise change summary
3. claim audit
4. any claims that need verification before use
5. any facts Claude deliberately removed because of space

Do not silently introduce new factual content.
