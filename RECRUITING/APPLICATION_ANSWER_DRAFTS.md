# Application answer templates

These are source drafts for Claude to tailor to the exact application.

## Why this role?

I am most interested in engineering work where the AI system has to do something useful and verifiable, not just generate a good-looking answer. My current project, Vector / Zenith, grew out of that problem. I built it around a small local model and added retrieval, tools, memory, provenance, verification, and resource controls, then started measuring where those pieces actually help.

I am especially interested in this role because it sits close to that same problem: building AI systems that can be tested, integrated into real workflows, and trusted when the model is uncertain.

## Why are you a strong candidate despite being early in your career?

I am early in my formal career, but I have spent a large amount of time building systems independently and testing them against failure modes.

For Vector / Zenith, I have worked through verifier failures, provenance attacks, controlled state experiments, and runtime constraints on laptop hardware. For SAR Cosmos, I led a three-person team combining remote-sensing data pipelines, scientific methods, testing, and a user-facing visualization.

The common thread is that I like taking an unclear technical problem, building a concrete system, finding where it breaks, and tightening the design from there.

## Describe a failure

An early verifier accepted adversarial answers because its matching logic was too loose. After tightening that logic, I found that exact but forged evidence could still pass because the evidence itself was not authenticated against a canonical source.

That changed the design. Provenance had to become part of the trust boundary rather than metadata attached after the fact.

The useful lesson was that a verifier is only as strong as the evidence it is actually capable of authenticating.

## What are you working on now?

Vector / Zenith is the main project. I am building a local-first AI system around Qwen3.5-0.8B-Q4_0 and llama.cpp on an RTX 3050 laptop.

The current work is focused on making the complete execution path measurable: model, controller, policy, retrieval and tools, governed memory, provenance-aware verification, trace, and final response.

The next step is a controlled comparison between raw model performance and progressively stronger system orchestration.

## What makes you different?

I started doing this work without access to large compute, a research lab, or an established engineering team.

That has made me unusually careful about measurement and failure analysis. When an interesting experiment fails, I tend to keep the failure and ask what caused it rather than removing it from the record.

That approach is probably more visible in Vector / Zenith than any single benchmark number.
