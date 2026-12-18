## Day 1 — 2026-12-18
**Hours worked:** <X>
**Shipped today:** Scaffolded TokenTrim (React / Next.js plain JS, Tailwind, Zod, Vitest, GitHub Actions CI) on `main`, verified official pricing across 6 providers in `PRICING_SOURCES.md`, and mapped quality tiers per task type in `MODEL_TIERS.md`.
**Learned:** Providers handle caching and batching very differently — Gemini 4 models use implicit caching (95% discount, $0 write fee), Claude/OpenAI charge a write multiplier for TTL caches, and DeepSeek uses 50% off-peak hours instead of a separate Batch API.
**Stuck on:** Accidentally picked the TypeScript default on the first `create-next-app` run, so I deleted and re-scaffolded in plain JavaScript; also had to trace Mistral's API table and Claude's pricing URL separately from their marketing pages.
**Tomorrow:** Build the deterministic model pricing catalog and cost engine (`src/engine/`) with 5+ unit tests proving levers are not double-counted.