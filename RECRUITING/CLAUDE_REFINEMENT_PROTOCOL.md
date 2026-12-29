# Claude refinement protocol: resumes, cover letters, and application answers

This file defines the editorial stage of the recruiting workflow.

## Division of work

The source drafts come from a factual evidence pass.

Claude's job is to:
- improve clarity
- tighten wording
- improve structure
- remove repetition
- adjust tone for the target organization
- make the document sound like a real person wrote it
- preserve all factual boundaries

Claude must not invent:
- degrees
- jobs
- internships
- professional experience
- work authorization
- visa status
- production deployments
- users or adoption
- metrics
- publications
- technical ownership
- awards
- dates

## Resume refinement

For every resume:
1. Preserve the factual backbone.
2. Keep the strongest evidence near the top.
3. Cut generic skill claims when a project already demonstrates the skill.
4. Prefer exact verbs and measured results.
5. Keep independent projects clearly labeled as independent projects.
6. Keep limitations where removing them would create a misleading impression.
7. Do not make the candidate sound older or more senior than the evidence supports.

## Cover-letter refinement

A cover letter should answer four things:

1. Why this particular role?
2. Which two or three pieces of work show the fit?
3. What kind of problems does the candidate like solving?
4. Why is the candidate credible despite being early in their career?

The letter should normally be 250 to 400 words unless the application specifies otherwise.

Do not summarize the entire resume.

Do not repeat the job description paragraph by paragraph.

Do not write generic mission worship.

Do not use phrases such as:
- passionate about
- thrilled to apply
- cutting-edge
- world-class
- revolutionary
- leverage / leveraging
- synergize
- game-changing
- deep expertise
- proven track record

Avoid:
- em-dash-heavy sentences
- repeated three-part lists
- "not X, but Y" constructions
- canned introductions
- fake conversational hooks
- exaggerated certainty

A good letter can sound calm and specific.

## Application-answer refinement

For short-answer questions:
- answer the question first
- use one concrete example
- include a result or technical decision
- stop when the evidence is complete
- do not turn every answer into a mini personal statement

## Claude output requirements

Return:
1. revised draft
2. a compact change log
3. a list called "Claims to verify"

The claims-to-verify list must contain any sentence Claude thinks depends on a fact that is not explicit in the supplied evidence.

## Final audit after Claude

Before submission, ChatGPT should check:
- every date
- every number
- every title
- every technology
- every employment/education claim
- every immigration/work-authorization statement
- every claim about deployment or users
- every current-company reference
- whether the letter still sounds like the candidate
- whether the text contains common AI-writing patterns

A polished sentence that is less factual is a regression.
