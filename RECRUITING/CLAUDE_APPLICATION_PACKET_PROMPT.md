# Claude application packet prompt

Use this prompt whenever a real application package is ready.

## Inputs

I will provide:

1. the exact job posting
2. the current resume variant
3. the current cover letter draft
4. RECRUITING/CANONICAL_FACT_SHEET.md
5. RECRUITING/CLAUDE_MASTER_EDITOR_PROMPT.md

## Task

Refine the resume and cover letter for this exact role.

The candidate is a secondary-school student in Nepal. Their strongest evidence is unusually serious independent AI/software systems work.

Do not turn the candidate into an experienced professional.

## Step 1: map the job

Extract:

- 3 must-have qualifications
- 3 strongest preferred qualifications
- 3 concrete responsibilities
- degree requirements
- experience requirements
- location
- age-related or student restrictions if stated
- work authorization / export-control requirements if stated

Separate technical fit from formal eligibility.

## Step 2: evidence map

For each important job requirement, connect it to one or more facts from the canonical fact sheet.

If there is no real evidence, mark the gap.

Do not create a new claim to close a gap.

## Step 3: resume

Select the strongest resume variant.

Then:

- reorder bullets by relevance
- remove weak or duplicated bullets
- make the first third of the page technically specific
- keep it to one page unless the job explicitly benefits from more
- preserve numerical scope
- preserve caveats that affect interpretation

## Step 4: cover letter

Write a role-specific letter.

Use only 2-3 major pieces of evidence.

Do not duplicate the resume.

Make the first paragraph specific to the role.

Make one paragraph about a concrete engineering problem the candidate solved or investigated.

Make the closing honest about the candidate's stage.

If formal eligibility appears closed, output an outreach version instead of a false application version.

## Step 5: naturalness pass

Rewrite any sentence that sounds like a generic AI-written application.

Watch for:

- "passionate"
- "excited to leverage"
- "cutting-edge"
- "innovative"
- "transformative"
- "track record"
- "world-class"
- excessive em dashes
- repeated three-part lists
- "not X, but Y"
- generic company-mission praise
- vague claims about impact

Prefer concrete observations.

## Step 6: integrity audit

Return a table:

| Claim | Source | Safe to use? | Notes |

Flag any claim that is not directly supported.

## Final output

Return:

1. final resume text
2. final cover letter or outreach letter
3. five highest-value changes
4. unsupported-claim warnings
5. remaining eligibility questions

Do not invent an answer for an eligibility question.
