# Technical Dossier — Vector / Zenith + Independent Research

Purpose: when a serious technical person asks "what exactly did you build?", send this instead of dumping a giant private archive.

## 1. Vector / Zenith

Vector is the underlying AI platform. Zenith is the AI/entity built on top.

The system runs locally on laptop-class hardware:
- Ryzen 7 4800H
- RTX 3050 Laptop GPU, 4 GB VRAM
- about 8 GB RAM class
- Fedora 44
- llama.cpp
- Qwen3.5-0.8B-Q4_0

The surrounding execution layer includes:
- bounded controller/orchestration
- policy and scoped tools
- retrieval
- continuity/task memory
- governed memory writes
- provenance tracking
- verification
- execution traces
- resource control

## 2. What has actually been measured

M4 local validation:
- 33 modules
- 350 tests
- 0 failures
- 1 skipped because the complete corpus was unavailable

Verifier v2 holdout:
- 120 real-Qwen model calls
- 32 tasks
- observed wrong answers became abstentions in the tested holdout

Verifier v3.3 offline audit:
- 36/36 affected integration tests passed
- 3,312/3,312 tested deterministic provenance mutations rejected
- 100-seed sweep across recorded case families
- v3.3 remains unmerged into protected main

Historical local runtime:
- 175.34 tok/s in one configuration
- throughput only; not a reasoning-quality result

## 3. Failure-driven engineering

The verifier initially accepted adversarial answers because token/entity matching was too loose.

A later version could still accept forged-but-exact evidence.

The fix was to bind evidence to canonical sources and test provenance mutations explicitly.

This is important because the project is being evaluated by failures, not only demos.

## 4. Experiment Zero

Separate research track.

It investigates token-level state transitions in the hybrid Qwen architecture under controlled deletion.

An early apparent future-token-influence result was retired after execution-shape mismatch analysis.

The question remains open.

## 5. Independent mathematical research

Public preprint:
"Induced saturation of 2C2 in the Boolean lattice: an improved lower bound and exact values up to dimension 10"

Hexagon:
https://hexagonmath.org/2612.09384v1

The work:
- proves sat*(n,2C2) ≥ ceil((3n+2)/2) for every n≥3
- establishes sat*(n,2C2)=2n for 7≤n≤10 by exhaustive search
- gives two size-2n families for every n≥7

Status:
- public preprint
- manuscript submitted to Journal of Combinatorial Theory, Series A
- under review

Do not describe it as accepted or published.

## 6. SAR Cosmos

3-person NASA Space Apps 2026 project.

Built:
- interactive 3D Himalaya
- six glacial lakes
- NISAR + Landsat history
- Python / Google Earth Engine pipelines
- NDWI/Otsu
- NISAR radar water extraction
- JavaScript / Three.js site
- Python and JavaScript tests

The satellite processing pipelines are tested on synthetic data and awaiting their first live run.

The site distinguishes measured data from illustration and does not claim flood forecasting.

## 7. What is explicitly not claimed

Do not claim:
- frontier parity
- broad superiority over larger models
- general security
- production scale
- proven VBLC gains
- solved Experiment Zero
- generalization from these tests to all unseen tasks
