# Resume: research / independent investigation

## Shivam Prasad Raut
Kathmandu, Nepal | shivamraut421@gmail.com  
https://shivamraut.com.np/ | https://github.com/ShivamDual

### RESEARCH PROFILE

Student engineer conducting independent experiments in AI systems, verification, provenance, neural-state behavior, and scientific computing. Interested in questions that can be turned into controlled experiments with explicit baselines, failure analysis, and reproducible records.

### EDUCATION

**Kathmandu Model College, Kathmandu, Nepal**  
Higher Secondary Education, Science (PCM + Computer Science) | Expected Aug 2027  
SEE GPA 3.67/4.0; KMC scholarship (50%). Intel Institute bridge course: ranked 2nd of 2,200+ students; course fee fully refunded.

### INDEPENDENT RESEARCH / ENGINEERING

**Vector / Zenith**
- Designed a research-oriented local AI system around Qwen3.5-0.8B-Q4_0 and llama.cpp on laptop-class hardware.
- Built evaluation and verification infrastructure covering correctness, provenance, memory, retrieval, tool behavior, and abstention.
- M4 validation: 33 modules, 350 tests, 0 failures, 1 skip.
- Verifier v3.3 audit: 36/36 affected integration tests passed; 3,312/3,312 tested deterministic provenance mutations rejected; 100-seed sweep completed across the archived case families.
- Real-Qwen holdout: 120 model calls across 32 tasks; the tested adaptive verifier converted observed wrong answers into abstentions rather than silently accepting them.
- Experiment Zero investigates token-level state-transition behavior under controlled deletion and tests whether low-order interaction structure could support state repair.
- Retired an early future-token-influence interpretation after identifying execution-shape mismatch, preserving the negative result in the research record.
- Historical throughput measurement: 175.34 tok/s in one local configuration.

**SAR Cosmos — NASA Space Apps 2026**
- Built and tested remote-sensing pipelines combining NISAR radar and Landsat optical history for six Himalayan glacial lakes.
- Used Google Earth Engine, Python, NDWI/Otsu methods, NISAR water extraction, JavaScript, Three.js, and test suites.
- Maintained an explicit distinction between measured data and illustration.

### RECOGNITION

NASA Space Apps Challenge 2026: Global Nominee; Galactic Problem Solver  
Glocal Top 20 Under 20, STEM & Technology Innovation, selected from 791 applicants  
International Physics Competition 2026: selected submission among 15 featured  
International Youth Math Challenge 2026: Pre-Final Round  
IYNA Journal: invited to publish an International Neuroethics Essay Contest essay, under review

### MENTORSHIP

**IAAC Mentorship Program — Technical Mentor and National Ambassador for Nepal**
- Mentored 51+ students in programming, debugging, project development, and problem solving.

**SEE Re-exam Mentoring**
- Taught 30 students for 3 hours a day over 3 weeks; all passed the re-exam and at least 80% scored A+.

### RESEARCH HABITS

- Separate measured results from hypotheses.
- Keep failed experiments and corrections.
- Record hardware, runtime, configuration, raw outputs when safe, and source/version information.
- Prefer controlled comparisons over before/after anecdotes.
