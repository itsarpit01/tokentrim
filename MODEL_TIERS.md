# Model Quality Tiers

This file defines which models qualify for each `(taskType, qualityRequirement)` pair in TokenTrim's deterministic cost engine.

## Quality Tiers (Global Baseline)

- **Tier 1 — Frontier:** Highest reasoning, multi-step reliability, and complex tool use.
  - Models: `GPT-6.3 Astra`, `Claude Fable 5.2`, `Claude Opus 5.5`, `Gemini 4 Carbon`, `Gemini 4 Neon`
  - Sources:
    - Chatbot Arena / Agent Arena rankings (`https://arena.ai`)
    - Artificial Analysis Intelligence Index (`https://artificialanalysis.ai`)
    - OpenAI model positioning ("hardest projects") (`https://openai.com/business/pricing/#api`)
    - Claude model positioning ("long-running agents" / "agentic coding") (`https://www.claude.com/pricing#api`)
    - Gemini 4 Carbon & Neon positioning ("hardest reasoning" / "frontier-level intelligence") (`https://aistudio.google.com/docs/choosing-a-model`)

- **Tier 2 — Mid-tier (Balanced):** High everyday coding, RAG, and structured work at 2x–10x lower cost.
  - Models: `GPT-6.2 Sol`, `Claude Sonnet 5.5`, `Gemini 4 Hydrogen`, `Mistral Large 4`, `DeepSeek V4 Pro`, `Qwen4 Max`, `Beam 1.0 501B A23B`, `Mistral 5 Flash`
  - Sources:
    - Artificial Analysis price-performance Pareto frontier (`https://artificialanalysis.ai`)
    - SWE-bench agentic coding benchmarks (`https://www.swebench.com`)
    - OpenAI GPT-6.2 Sol ("everyday work, from coding to powering agents at scale") (`https://openai.com/business/pricing/#api`)
    - Gemini 4 Hydrogen ("default general-purpose model for everyday coding and tool-using agents") (`https://aistudio.google.com/docs/whats-new-gemini-4-hydrogen`)
    - Mistral Large 4 ("broad reasoning, coding, tool use, and agentic tasks") (`https://docs.mistral.ai/inference/pricing`)
    - DeepSeek V4 Pro & Together AI model cards (`https://api-docs.deepseek.com/quick_start/pricing`, `https://www.together.ai/models/qwen4-max`)

- **Tier 3 — Small / Fast:** High-volume, low-latency tasks (routing, extraction, classification, short summaries).
  - Models: `GPT-6 Luna`, `Claude Haiku 5.5`, `Gemini 3.5 Flash-Lite`, `Mistral 5 Nano`, `DeepSeek Flash`, `GLM-5.3-Flash`
  - Sources:
    - OpenAI GPT-6 Luna ("focused, high-volume tasks") (`https://openai.com/business/pricing/#api`)
    - Claude Haiku 5.5 ("fastest, most cost-efficient model") (`https://www.claude.com/pricing#api`)
    - Gemini 3.5 Flash-Lite ("high-volume classification, routing, simple data extraction") (`https://aistudio.google.com/docs/models/gemini-3.5-flash-lite`)
    - Mistral 5 Nano, DeepSeek Flash, Together GLM-5.3-Flash (`https://docs.mistral.ai/inference/pricing`, `https://api-docs.deepseek.com/quick_start/pricing`, `https://www.together.ai/models/glm-5-3-flash`)

---

## Eligible Minimum Tier by Task Type & Quality Requirement

| Task Type | `must stay frontier` | `good enough is fine` | `cheapest that works` | Rationale & Source |
| :--- | :--- | :--- | :--- | :--- |
| **chat** | Tier 1 | Tier 2 | Tier 3 | General conversational Q&A tolerates Tier 3 small models unless strict tone/reasoning is required (`https://arena.ai`). |
| **classification/extraction** | Tier 2 | Tier 3 | Tier 3 | Deterministic/schema-constrained extraction rarely benefits from Frontier models; Google explicitly recommends `3.5 Flash-Lite` here (`https://aistudio.google.com/docs/whats-new-gemini-4-hydrogen#choosing-between-models`). |
| **summarisation** | Tier 2 | Tier 3 | Tier 3 | Input-heavy compression depends more on context window than Frontier reasoning; Tier 3 models (`Flash-Lite`, `Haiku 5.5`, `Luna`) handle this reliably. |
| **code generation** | Tier 1 | Tier 2 | Tier 2 | Small Tier 3 models hallucinate APIs and multi-file edits; `"cheapest that works"` floors at Tier 2 (`GPT-6.2 Sol`, `DeepSeek V4 Pro`, `Mistral Large 4`, `Beam 1.0`) (`https://www.swebench.com`). |
| **RAG/Q&A** | Tier 1 | Tier 2 | Tier 3 | Grounded retrieval answers tolerate Tier 3 on simple FAQ lookups, while `"good enough"` uses Tier 2 for lower hallucination on dense docs (`https://artificialanalysis.ai`). |
| **agentic/multi-step** | Tier 1 | Tier 2 | Tier 2 | Tool-calling loops compound small errors across steps; `"cheapest that works"` floors at Tier 2 (`Gemini 4 Hydrogen`, `Sonnet 5.5`, `GPT-6.2 Sol`) rather than Tier 3 (`https://aistudio.google.com/docs/choosing-a-model`). |

---

## Where I Had to Use Judgment

1. **Provider flagship vs. global Frontier tier (`Mistral Large 4`, `DeepSeek V4 Pro`, `Qwen4 Max`):**
   Even though these are each provider's flagship models, on global intelligence/agentic leaderboards (`arena.ai`, `artificialanalysis.ai`) they price and position closer to Tier 2 workhorses (`Claude Sonnet 5.5`, `GPT-6.2 Sol`, `Gemini 4 Hydrogen`) than $4–$8/MTok Tier 1 models. Placing them in **Tier 2** prevents TokenTrim from recommending a downgrade that disappoints users who explicitly chose `"must stay frontier"` for hard agentic/coding tasks, while letting them win as huge value recommendations under `"good enough is fine"` and `"cheapest that works"`.
2. **Flooring `code generation` and `agentic/multi-step` at Tier 2:**
   Even when a user picks `"cheapest that works"`, recommending a $0.10/MTok Tier 3 model for multi-step tool calling hurts trust if it fails in production. TokenTrim enforces a Tier 2 floor for those two task types and explains why in the recommendation.
3. **DeepSeek's two-model lineup (`deepseek-v4-pro` and `deepseek-flash`):**
   Because DeepSeek currently serves two core API models with switchable thinking/non-thinking modes rather than three separate model sizes, `DeepSeek Flash` is placed in Tier 3 (representing non-thinking high-throughput usage) and `DeepSeek V4 Pro` in Tier 2.
4. **Routing lever split assumption:**
   For workloads where a user keeps a Tier 1/2 model (or wants hybrid savings), the routing lever assumes **70% of incoming requests** are simple/routine and can route to a Tier 3 model, while **30% hard requests** stay on the current model (documented in `ARCHITECTURE.md` and UI).