# Big Tech Outreach Hooks

These are source drafts for direct technical outreach. They are intentionally short and should be personalized against the recipient's current work before sending.

Do not send any message without verifying the recipient's current role and preferred contact channel. The names below are current-role targets, not verified email addresses.

## OpenAI — Mark Chen / AI research leadership

Why:
- Vector is an AI system built around the model rather than only a model project.
- The project includes verifier failures, provenance binding, evaluation, abstention, and controlled experiments.
- The candidate also has an independent combinatorics preprint submitted to JCTA.

Draft:

Hi Mark,

I'm a secondary-school student in Nepal building and testing a local-first AI system called Vector / Zenith on a Ryzen 7 4800H + RTX 3050 laptop.

Most of the work is around the system around the model: tool execution, retrieval, governed memory, provenance, verification, evals, and debugging failures. One useful failure was a verifier that accepted forged-but-exact evidence; I rebuilt the check around canonical provenance and then ran an offline audit with 3,312/3,312 deterministic mutation cases rejected.

I also recently published a combinatorics preprint and submitted the manuscript to JCTA, so I have been treating the AI work as an experimental research problem rather than only a software project.

Vector: https://github.com/ShivamDual/Vector-Zenith

I'm not asking for a job. I thought the combination of AI systems work and independent mathematical research might be relevant to the kinds of research-and-engineering systems OpenAI is building, and I'd value your technical reaction if the work is interesting.

Best,
Shivam

## NVIDIA — Anima Anandkumar / AI research

Why:
- RTX 3050 constrained hardware
- llama.cpp/local inference
- measurement rather than vague performance claims
- independent scientific and mathematical work

Draft:

Hi Anima,

I'm a secondary-school student in Nepal experimenting with local AI systems on a Ryzen 7 4800H + RTX 3050 laptop.

I built Vector / Zenith around a compact Qwen model and llama.cpp, then built the surrounding controller, retrieval, memory, provenance, verification, traces, and resource controls. A big part of the project is figuring out what can actually be measured on constrained hardware. For example, I recorded 175.34 tok/s in one runtime configuration, while keeping that separate from any claim about reasoning quality.

I also built SAR Cosmos, a satellite-data system, and recently published a combinatorics preprint.

Vector: https://github.com/ShivamDual/Vector-Zenith

I'm not looking for a generic compliment or referral. I'm mainly interested in whether this kind of hardware-constrained systems experimentation is technically interesting to someone working on AI research and compute.

Best,
Shivam

## Google Research — Yossi Matias

Why:
- Current Google Research work on agentic RAG, multi-agent systems, scientific discovery, verification, and engineering overlaps strongly with Vector.
- The candidate's math research gives a second concrete research signal.

Draft:

Hi Yossi,

I'm a secondary-school student in Nepal building a local AI system called Vector / Zenith and testing how much useful, verifiable work can be added around a very small model.

The system uses local Qwen + llama.cpp with retrieval, tool handling, governed memory, provenance, verification, execution traces, and controlled evaluation. I recently audited a verifier after finding concrete failure modes and got 36/36 affected integration tests passing plus 3,312/3,312 deterministic provenance mutations rejected in the archived audit.

Separately, I have a public combinatorics preprint with exact saturation values established by exhaustive search for 7≤n≤10, and the manuscript is currently under review at JCTA.

Vector: https://github.com/ShivamDual/Vector-Zenith
Paper: https://hexagonmath.org/2612.09384v1

I saw Google Research is pushing agentic systems, scientific discovery, and research workflows, so I thought the overlap was unusually close. I'm not asking for a job; I'd be interested in your technical reaction to the direction.

Best,
Shivam

## Microsoft CoreAI — Jay Parikh

Why:
- model + systems + agentic execution
- research and mathematical work
- Microsoft's current university recruiting materials explicitly describe visa sponsorship and relocation, making the company strategically relevant later

Draft:

Hi Jay,

I'm a secondary-school student in Nepal building and testing a small-model AI system rather than starting from a large hosted model.

Vector / Zenith runs Qwen3.5-0.8B locally through llama.cpp and adds the system around it: bounded orchestration, tools, retrieval, governed memory, provenance, verification, execution traces, and resource control. I have been focusing on what happens when the model fails, not just on making demos look good. One verifier failure led to a provenance-binding redesign and a 3,312-case deterministic mutation audit.

I also recently published independent combinatorics research and submitted the manuscript to JCTA.

Vector: https://github.com/ShivamDual/Vector-Zenith
Paper: https://hexagonmath.org/2612.09384v1

I know I'm still outside normal professional recruiting. I'm contacting you because CoreAI's work on end-to-end agent systems and developer platforms is unusually close to what I'm building, and I'd rather show the technical work than send a generic application.

Best,
Shivam

## Meta AI — Ahmad Al-Dahle

Why:
- Llama/open-model ecosystem
- efficiency and accessibility
- agentic AI
- Vector's local model focus

Draft:

Hi Ahmad,

I'm a secondary-school student in Nepal building a local-first AI system around a small Qwen model and llama.cpp on an RTX 3050 laptop.

Vector / Zenith is mostly about the system around the model: retrieval, tools, governed memory, provenance, verification, execution traces, and resource control. The project has gone through real failures too. An early verifier accepted adversarial answers, a later version accepted forged-but-exact evidence, and I rebuilt the evidence path around canonical provenance before running a larger mutation audit.

Vector: https://github.com/ShivamDual/Vector-Zenith

I also have a public combinatorics preprint currently under review at JCTA.

The reason I'm reaching out is that Meta's work around open models, efficiency, and agentic systems is much closer to what I'm experimenting with than generic "AI app" development. I'm not asking for a referral; I'd be interested in your technical reaction if the project is worth a look.

Best,
Shivam

## Personalization rules

Before sending, replace one paragraph with something specifically tied to the recipient's current work.

Do not:
- claim a personal connection that does not exist
- say "your work inspired me" unless true
- attach the resume in the first message
- ask for a referral in the first message
- claim eligibility for a program that requires university enrollment
- mention every award

The first objective is a response or a click on the technical work.

If someone responds positively:
1. send the AI Systems resume
2. offer the research paper if they are interested in the research side
3. answer technical questions directly
4. only then discuss formal opportunities and eligibility
