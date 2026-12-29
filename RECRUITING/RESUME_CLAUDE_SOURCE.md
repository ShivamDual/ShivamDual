# Resume source for Claude refinement

This is the factual draft. Claude's job is to refine it, not to invent a stronger candidate.

## Shivam Prasad Raut

Kathmandu, Nepal  
shivamraut421@gmail.com  
https://shivamraut.com.np/  
https://github.com/ShivamDual  
https://linkedin.com/in/spdr7

### PROFILE

Student engineer building and testing AI and software systems independently. Current work focuses on local LLM inference, retrieval, tools, memory, provenance, verification, evaluation, and resource-aware execution on laptop-class hardware. Also conducts independent combinatorics research and builds scientific and computer-vision software.

### EDUCATION

Kathmandu Model College, Kathmandu, Nepal  
Higher Secondary Education, Science (PCM + Computer Science)  
Expected Aug 2027

SEE GPA: 3.67/4.0. KMC scholarship (50%). Intel Institute bridge course: ranked 2nd of 2,200+ students; course fee fully refunded.

### SELECTED TECHNICAL WORK

**Vector / Zenith — Independent AI Systems Engineering**
- Built and experimentally evaluated a local-first AI system around Qwen3.5-0.8B-Q4_0 and llama.cpp on Ryzen 7 4800H / RTX 3050 laptop-class hardware.
- Built the surrounding execution layer: bounded controller, policy and scoped tools, retrieval, governed memory, provenance tracking, verification, execution traces, and resource control.
- M4 local validation: 33 modules, 350 tests, 0 failures, 1 skip. The skipped case required a corpus unavailable in that environment.
- Offline verifier v3.3 audit: 36/36 affected integration tests passed; 3,312/3,312 tested deterministic provenance mutations were rejected; 100-seed sweep completed across the archived case families.
- Real-Qwen verifier holdout: 120 model calls across 32 tasks; in the tested holdout, observed wrong answers were converted to abstentions rather than silently accepted.
- Historical local runtime benchmark: 175.34 tok/s in one configuration. This is reported as throughput, not a reasoning-quality result.
- Investigated cache/state behavior, execution-shape effects, context drift, and hybrid recurrent/attention state transitions under controlled experiments.

**SAR Cosmos — Team Lead, NASA Space Apps 2026**
- Led a 3-person team to build an interactive 3D Himalaya focused on six glacial lakes using NISAR radar and Landsat 5-9 optical history.
- Built Python pipelines using Google Earth Engine, NDWI/Otsu methods, and NISAR radar water extraction, with Python and JavaScript test suites.
- Built the site in JavaScript and Three.js and kept measured data distinct from illustration.
- NASA Space Apps 2026: Global Nominee; Galactic Problem Solver. Bhaktapur local event: 4th of 53 teams.

**Shiksha — Offline STEM Glossary**
- Built an offline-first Nepali-English glossary of 507 STEM terms, served over local Wi-Fi from one school computer with a teacher dashboard; first deployment planned in Karjanha.

**CyberSuraksha**
- Built a consent-based web application for scam prevention, reporting, and case tracking and prepared it for presentation to Nepal's Cyber Bureau.

**FoodCheck AI**
- Built a Django application using YOLOv8 and OpenCV for food-freshness assessment and surplus-food routing.

### RESEARCH

**Induced saturation of 2C2 in the Boolean lattice — Independent Combinatorics Research**
- Authored a Hexagon preprint, hexagon:2612.09384v1 (Dec. 27, 2026), proving an improved lower bound, exact values for 7≤n≤10 by exhaustive search, and two size-2n construction families for every n≥7.
- Manuscript recently submitted to the Journal of Combinatorial Theory, Series A (JCTA); under review.

### RECOGNITION

- NASA Space Apps Challenge 2026: Global Nominee; Galactic Problem Solver
- Glocal Top 20 Under 20, STEM & Technology Innovation; selected from 791 applicants
- International Physics Competition 2026: submission featured among 15 selected
- International Youth Math Challenge 2026: Pre-Final Round
- IYNA Journal: invited to publish an International Neuroethics Essay Contest essay, under review

### EXPERIENCE / LEADERSHIP

**IAAC Mentorship Program — Technical Mentor and National Ambassador for Nepal**  
Sep 2024 – present
- Mentored 51+ students in programming, debugging, project development, and career guidance.

**SEE Re-exam Mentoring — Academic Mentor**  
2026
- Taught 30 students for 3 hours/day over 3 weeks; all 30 passed the re-exam and at least 80% scored A+.

**Coaching Centre, Mirchaiya — Technical Instructor**  
Feb – Apr 2025
- Taught programming, freelancing basics, 3D modeling, and task-automation workflows.

### SKILLS

Python, C, C++, JavaScript, C#, Java, Go, SQL, HTML/CSS, Node.js, React.js, Next.js, Django, Three.js, OpenCV, YOLOv8, Google Earth Engine, Landsat, NISAR, Linux, Git/GitHub, testing, debugging, LaTeX.

## Claude requirements

- Keep to one page.
- Preserve all factual limits.
- Lead with Vector for AI/systems roles, but keep the research preprint visible if space permits.
- Do not call the candidate an AI expert.
- Do not invent professional experience.
- Do not add Rust, Docker, Kubernetes, PyTorch, PostgreSQL, etc. without source evidence.
- Do not call the JCTA manuscript published, accepted, or peer-reviewed beyond its current under-review status.
- Reduce generic adjectives.
- Avoid excessive em dashes and formulaic three-part phrasing.
- Prefer concrete verbs and numbers.
- Return a clean final resume plus a claim audit.
