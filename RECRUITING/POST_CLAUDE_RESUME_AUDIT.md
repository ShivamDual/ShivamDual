# Post-Claude Resume Audit

Use this after Claude returns a refined AI-systems resume.

## 1. Identity and status

Verify:
- exact name
- Kathmandu, Nepal
- KMC / Higher Secondary Education / Science (PCM + Computer Science)
- expected graduation August 2027
- no invented university degree
- no invented internship or employment

## 2. Vector / Zenith claims

For every Vector bullet, verify against the canonical fact sheet and public repository.

Check:
- model name and quantization
- llama.cpp
- hardware
- architecture components
- 33 modules / 350 tests / 0 failures / 1 skip
- 36/36 affected integration tests
- 3,312/3,312 deterministic provenance mutations
- 100-seed sweep
- 120 model calls / 32 tasks
- 175.34 tok/s and its limited runtime scope

Reject wording that turns a scoped audit into:
- general security
- universal robustness
- proof of correctness
- frontier-model parity
- general reasoning superiority
- production deployment

## 3. SAR Cosmos

Verify:
- 3-person team
- team-lead role
- six glacial lakes
- NISAR + Landsat
- Python / Google Earth Engine
- NDWI / Otsu
- Three.js
- test suites
- NASA Global Nominee / Galactic Problem Solver
- 4th of 53 only when the Bhaktapur local event is named

Do not imply:
- live operational flood forecasting
- current live satellite pipeline results if the pipeline has only been tested on synthetic data
- measured results that are actually illustrations

## 4. Awards and recognition

Verify exact names and scope:
- NASA Space Apps 2026
- Glocal Top 20 Under 20
- IPhyC 2026
- IYMC 2026
- IYNA Journal invitation / review status

Do not upgrade:
- finalist -> winner
- selected submission -> award winner
- invitation -> publication
- local placement -> global placement

## 5. Skills

Every listed language/framework must be supported by the canonical fact sheet.

Remove anything Claude added solely because it appeared in a target job description.

Especially reject unsupported additions such as:
Rust, Docker, Kubernetes, PyTorch, PostgreSQL, Kafka, Airflow, or production cloud infrastructure.

## 6. Language / naturalness

Read the finished resume once as a skeptical engineer.

Flag:
- polished but empty adjectives
- repeated sentence patterns
- excessive em dashes
- three-part lists in multiple bullets
- "passionate", "innovative", "cutting-edge", "track record"
- unexplained jargon
- claims that sound stronger than the measurements support
- wording a 16-year-old student would not naturally use

Prefer concrete engineering verbs.

## 7. One-page test

The page should give the reader a reason to click Vector within seconds.

If space is tight, preserve:
Vector metrics → SAR Cosmos → education/status → strongest recognition → mentorship → secondary projects.

Do not preserve every project merely because it exists.

## 8. Final verdict

Return exactly:
- SAFE TO USE
- SAFE AFTER EDITS
- HOLD FOR FACT CHECK

Then list every required change.

No claim should survive an uncertainty that the source of truth does not resolve.
