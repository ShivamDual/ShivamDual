# The Earth Prize 2027 — SAR Cosmos Blueprint Draft

Status: evidence-backed draft. Bracketed items require real-world input before submission.

Official structure: The Problem → Dig Deeper → Your Idea → Create → Validate Your Solution → Implementation & Funding → The Pitch.

## 1. The Problem

Himalayan glacial lakes can change over time, yet observing them consistently is difficult. Optical satellite imagery is limited by monsoon cloud, which is especially relevant during the months when glacier melt is active. SAR Cosmos focuses on a practical part of that problem: making lake observations easier to inspect by bringing published measurements and a radar-oriented monitoring pipeline into one public interface.

The project currently focuses on six Himalayan glacial lakes: Imja Tsho, Tsho Rolpa, Thulagi (Dona), Lower Barun, Lumding Tsho, and Hongu (Chamlang South).

Do not claim that the current project forecasts floods or predicts evacuation risk.

## 2. Dig Deeper (Problem Discovery)

### Evidence already available

SAR Cosmos currently uses:

- published lake-area measurements from Rounce et al. (2016)
- ICIMOD and related published hazard context
- Landsat optical history
- NISAR radar data and processing methods
- an observation calendar showing the gap in optical observation during monsoon conditions

The project also labels what is measured and what is illustration.

### Real-world evidence still needed

The submission should add at least one honest account of the current workflow from an affected or knowledgeable person.

Potential conversations:
- a glacial-hazard researcher
- remote-sensing researcher
- hydrology or environmental-science teacher
- local practitioner involved in mountain or disaster planning
- another person who actually uses glacier or lake monitoring information

Record:
- what they currently use
- what is difficult
- what information they wish were easier to inspect
- whether a public interface like SAR Cosmos would help

Do not write this section until the conversation actually happens.

## 3. Your Idea

SAR Cosmos is a public monitoring and evidence interface for Himalayan glacial lakes.

The project combines:

- published historical lake measurements
- Landsat optical data
- a NISAR radar processing pipeline
- a 3D Himalaya interface
- lake timelines and measurement summaries
- source and limitation labels
- printable lake fact sheets

The purpose is to make the evidence easier for students, researchers, educators, and interested members of the public to inspect.

It does not claim to replace scientific monitoring agencies or provide flood forecasts.

## 4. Create

### Existing proof of concept

The current repository contains:

- a public interactive site
- six tracked lakes
- Python and JavaScript code
- Google Earth Engine integration
- NISAR water-extraction code
- NDWI/Otsu processing
- automated tests
- a single-file offline build
- lake metadata and published references
- explicit data-status labeling

Current repository status reports 41 Python and 84 JavaScript tests passing.

### Current limitation

The real Landsat and NISAR processing pipelines have been written and tested on synthetic data, but their first live run has not yet been completed.

The site therefore avoids presenting synthetic pipeline output as measured satellite results.

## 5. Validate Your Solution

### Current validation

The project validates its software behavior with automated tests and compares published measurements against the reference data it uses.

### Validation still needed

Before claiming real-world usefulness, collect:

1. stakeholder feedback from at least one relevant person
2. user feedback from people who can understand or potentially use the interface
3. live pipeline runs on available public data
4. comparison against appropriate published or independently checked measurements

Useful questions:

- Was the evidence easier to understand?
- Did the interface expose something difficult to see elsewhere?
- Did the radar view help during a cloud-obscured period?
- What would make the tool useful in a real workflow?
- What should not be relied upon?

The goal is to learn whether the tool is useful, not to collect compliments.

## 6. Implementation & Funding

### Phase 1

- run and validate the live processing pipelines
- verify the outputs against public reference data
- improve the evidence display
- publish the reproducibility notes
- collect stakeholder feedback

### Phase 2

- improve data refresh and validation
- add clearer change-detection summaries
- improve accessibility and offline distribution
- test the interface with a small group of users

### Phase 3

Only if evidence supports it:
- establish a repeatable update process
- explore partnerships with relevant educators, researchers, or organizations
- determine whether the system should remain a public educational/research interface or become part of a larger monitoring workflow

### Funding

Do not invent a large budget.

Build the first implementation around:
- existing open data
- existing software
- existing hardware
- low-cost hosting only if necessary
- communication and presentation costs only where actually required

Any Earth Prize award allocation should be written after the actual implementation plan and prices are known.

## 7. The Pitch

### Core line

**When the monsoon hides the mountains from optical satellites, make the evidence easier to inspect.**

### 60-second structure

1. Show the Himalaya under monsoon cloud.
2. Explain the observation gap in plain language.
3. Show the same area through the radar view.
4. Show a lake timeline and where the number comes from.
5. Show the source and limitation labels.
6. Explain that the project is deliberately not a flood forecast.
7. End with the next step: making the monitoring evidence easier to validate and use.

### What not to say

- "We predict glacial lake outburst floods."
- "We can warn communities before a flood."
- "Our AI monitors the lakes in real time."
- "We replace satellite experts."
- "Our NISAR results are fully live."

Those statements would exceed the present evidence.

## Submission checklist

Before final submission:

- [ ] registration completed by January 10, 2027
- [ ] parent/guardian consent completed
- [ ] team structure finalized
- [ ] real stakeholder conversation(s) completed
- [ ] live pipeline run completed where feasible
- [ ] source validation completed
- [ ] Blueprint reviewed against all six scoring criteria
- [ ] pitch video recorded
- [ ] Claude refinement completed
- [ ] final factual audit completed
