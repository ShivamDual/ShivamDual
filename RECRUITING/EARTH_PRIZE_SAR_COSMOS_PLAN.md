# The Earth Prize 2027 — SAR Cosmos plan

## Target

Use SAR Cosmos as the starting project for The Earth Prize 2027.

Official competition:
https://www.theearthprize.org/competition

## Why this project fits

SAR Cosmos already combines:

- Himalayan glacial lakes
- NISAR radar
- Landsat optical history
- a public interactive prototype
- reproducible software pipelines
- explicit measurement limits
- a clear distinction between observation and illustration

The public project currently tracks six lakes and explains that optical satellite data are limited by monsoon cloud while NISAR radar can observe through cloud.

## Proposed framing

### Problem

Communities and researchers need accessible ways to inspect how high-risk Himalayan glacial lakes change over time, but optical satellite imagery has a major monsoon-season visibility gap.

Do not claim:
- that SAR Cosmos predicts floods
- that it replaces responsible authorities
- that it provides evacuation guidance
- that the current synthetic pipeline is a live operational monitoring service

### Solution

A publicly inspectable monitoring interface that combines published lake histories with a pipeline designed to add Landsat and NISAR observations, making the evidence and its limitations visible in one place.

### Proof of concept

Already available:

- interactive public site
- six lakes
- Landsat and NISAR processing code
- synthetic validation tests
- 41 Python and 84 JavaScript passing tests in the current repository
- published measurement history
- explicit source and limitation labeling

The live Landsat/NISAR pipeline has not yet had its first live run, so this must be stated clearly.

### Problem validation

Current evidence:
- published ICIMOD and Rounce et al. sources
- documented glacial-lake hazard context

Missing evidence to collect:
- conversations with affected stakeholders
- feedback from a local researcher, teacher, practitioner, or relevant organization
- evidence about how current information is accessed and what is difficult about it

Do not fabricate these.

### Next steps

A realistic first phase is:

1. run the real pipelines on the available public data
2. validate the output against published measurements
3. improve the public evidence display
4. collect feedback from relevant people in Nepal
5. determine whether the interface actually improves understanding or monitoring workflow

### Feasibility

Keep the first implementation focused on software, public data, validation, and feedback.

Do not invent a large operational budget.

The financial plan should cover only genuinely needed items such as data processing, hosting if required, local field/communication costs if applicable, and project presentation materials.

### Communication

The strongest story is not "AI predicts glacial floods."

The strongest story is:

**When the monsoon hides the mountains from optical satellites, make the evidence easier to inspect.**

That is concrete, technically defensible, and aligned with what SAR Cosmos actually does.

## Submission checklist

Before submitting:

- register before Jan 10, 2027
- confirm team structure
- complete all seven Blueprint sections
- collect honest stakeholder evidence
- run the live pipelines if feasible
- document what is measured versus simulated
- prepare a short project video
- prepare supporting evidence
- have Claude refine wording only after the factual draft is complete
- perform final source and claim audit
