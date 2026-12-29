# Interview story bank

## Story 1: the verifier failed

Situation: the first verifier accepted adversarial answers because the matching logic was too loose.

Action: tightened the matching rules, then found a second weakness where forged-but-exact evidence could still pass because evidence was not authenticated against a canonical source.

Result: moved the design toward explicit provenance binding. The later v3.3 audit included 36/36 affected integration tests and 3,312/3,312 tested deterministic provenance mutations rejected.

Lesson: a trust boundary is only useful if it is tied to something the model cannot simply assert.

## Story 2: a tempting result was wrong

Experiment Zero produced an early signal that looked like future-token influence.

Instead of treating the observation as a discovery, I checked execution shape and matched the controls. The apparent effect disappeared under the corrected comparison.

Lesson: a result that survives skeptical controls is more valuable than an exciting result that does not.

## Story 3: building under a laptop constraint

Vector / Zenith runs on laptop-class hardware. That forces explicit tradeoffs in model size, memory, throughput, caching, and orchestration.

The project goal is therefore measured useful work per unit of time and hardware, not a single benchmark number.

## Story 4: NASA project

For SAR Cosmos, the team needed to combine different remote-sensing modalities while making clear what was actually measured and what was visualization.

That led to explicit tests and a design that kept the scientific pipeline separate from the presentation layer.

## Story 5: teaching

The SEE re-exam mentoring group had 30 students. I taught for 3 hours a day over 3 weeks. All 30 passed the re-exam and at least 80% scored A+.

The useful part of the story is not the number alone. It is that the teaching had a concrete outcome and required adapting explanations to students who were starting from a difficult position.
