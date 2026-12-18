# Pricing Sources

All prices checked on `2026-12-18` in USD per 1M tokens.

## OpenAI
- GPT-6.3 Astra (flagship, ≤272K context): input $8.00 / output $40.00 per 1M tokens — https://openai.com/business/pricing/#api — checked 2026-12-18
- GPT-6.2 Sol (mid-tier, ≤272K context): input $2.00 / output $10.00 per 1M tokens — https://openai.com/business/pricing/#api — checked 2026-12-18
- GPT-6 Luna (smallest): input $0.10 / output $0.50 per 1M tokens — https://openai.com/business/pricing/#api — checked 2026-12-18
- Prompt caching: GPT-6.3 Astra read $0.40 / 30m write $10.00; GPT-6.2 Sol read $0.10 / 30m write $2.50; GPT-6 Luna read $0.01 per 1M tokens (1.25x standard input for 30m cache writes; 1.0x default automatic cache) — https://openai.com/business/pricing/#api — checked 2026-12-18
- Batch pricing: 50% discount on standard input and output tokens (24-hour completion window) — https://openai.com/business/pricing/#api — checked 2026-12-18

## Anthropic
- Claude Fable 5.2 (flagship): input $8.00 / output $40.00 per 1M tokens — https://www.claude.com/pricing#api — checked 2026-12-18
- Claude Opus 5.5 (flagship-alt): input $4.00 / output $20.00 per 1M tokens — https://www.claude.com/pricing#api — checked 2026-12-18
- Claude Sonnet 5.5 (mid-tier): input $2.00 / output $10.00 per 1M tokens — https://www.claude.com/pricing#api — checked 2026-12-18
- Claude Haiku 5.5 (smallest, ≤100K): input $0.10 / output $0.50 per 1M tokens (>100K: $0.50 / $2.50) — https://www.claude.com/pricing#api — checked 2026-12-18
- Prompt caching (5m TTL write): Fable 5.2 write $10.00 / read $0.20; Opus 5.5 write $5.00 / read $0.20; Sonnet 5.5 write $2.50 / read $0.10; Haiku 5.5 (≤100K) write $0.125 / read $0.01 per 1M tokens — https://www.claude.com/pricing#api — checked 2026-12-18
- Batch pricing: 50% discount on input and output tokens (stacks with prompt caching) — https://www.claude.com/pricing#api — checked 2026-12-18

## Google (Gemini)
- Gemini 4 Carbon (flagship): input $4.00 / output $20.00 per 1M tokens — https://aistudio.google.com/docs/whats-new-gemini-4-carbon#pricing — checked 2026-12-18
- Gemini 4 Neon (flagship-fast): input $3.00 / output $15.00 per 1M tokens — https://aistudio.google.com/docs/whats-new-gemini-4-neon#pricing — checked 2026-12-18
- Gemini 4 Hydrogen (mid-tier): input $1.50 / output $7.50 per 1M tokens — https://aistudio.google.com/docs/whats-new-gemini-4-hydrogen#pricing — checked 2026-12-18
- Gemini 3.5 Flash-Lite (smallest): input $0.30 / output $2.50 per 1M tokens — https://aistudio.google.com/docs/models/gemini-3.5-flash-lite#pricing — checked 2026-12-18
- Prompt caching: Carbon read $0.20 / Neon read $0.15 / Hydrogen read $0.075 per 1M tokens (implicit caching, 95% discount, $0 write fee); 3.5 Flash-Lite read $0.03 per 1M tokens (+ $1.00/1M tokens/hour storage) — https://aistudio.google.com/docs/pricing — checked 2026-12-18
- Batch pricing: 50% discount on input, output, and cache read (e.g., Hydrogen $0.75 / $3.75; Flash-Lite $0.15 / $1.25) — https://aistudio.google.com/docs/pricing — checked 2026-12-18

## Mistral
- Mistral Large 4 (flagship): input $0.70 / output $2.10 per 1M tokens — https://docs.mistral.ai/inference/pricing — checked 2026-12-18
- Mistral 5 Flash (mid-tier): input $0.21 / output $0.60 per 1M tokens — https://docs.mistral.ai/inference/pricing — checked 2026-12-18
- Mistral 5 Nano (smallest): input $0.105 / output $0.30 per 1M tokens (also Ministral 3 3B: $0.10 / $0.10) — https://docs.mistral.ai/inference/pricing — checked 2026-12-18
- Prompt caching: Mistral Large 4 read $0.07 / Mistral 5 Flash read $0.025 / Mistral 5 Nano read $0.0125 per 1M tokens ($0 write surcharge listed) — https://docs.mistral.ai/inference/pricing — checked 2026-12-18
- Batch pricing: 50% discount on standard API pricing — https://docs.mistral.ai/capabilities/batch — checked 2026-12-18

## DeepSeek
- DeepSeek V4 Pro (`deepseek-v4-pro`, flagship): Peak input $1.32 / output $3.96 per 1M tokens (Off-peak: $0.66 / $1.98) — https://api-docs.deepseek.com/quick_start/pricing — checked 2026-12-18
- DeepSeek Flash (`deepseek-flash` / `DeepSeek-V4.1-Flash-1214`, mid/fast tier; also serves smallest tier in non-thinking mode): Peak input $0.30 / output $1.20 per 1M tokens (Off-peak: $0.15 / $0.60) — https://api-docs.deepseek.com/quick_start/pricing — checked 2026-12-18
- Prompt caching (automatic): V4 Pro cache hit Peak $0.044 / Off-peak $0.022; Flash cache hit Peak $0.006 / Off-peak $0.003 per 1M tokens ($0 write fee) — https://api-docs.deepseek.com/quick_start/pricing — checked 2026-12-18
- Batch / Async scheduling: No separate Batch API; 50% off-peak discount applies outside 01:00–04:00 and 06:00–10:00 UTC Mon–Fri (used for deferrable 24h traffic) — https://api-docs.deepseek.com/quick_start/pricing — checked 2026-12-18

## Together AI (Hosted Open-Weight)
- Qwen4 Max (flagship): input $1.50 / output $4.50 per 1M tokens — https://www.together.ai/pricing — checked 2026-12-18
- Beam 1.0 501B A23B (mid-tier): input $0.40 / output $1.20 per 1M tokens — https://www.together.ai/pricing — checked 2026-12-18
- GLM-5.3-Flash (smallest): input $0.15 / output $0.50 per 1M tokens — https://www.together.ai/pricing — checked 2026-12-18
- Prompt caching: Qwen4 Max cached $0.075 / Beam 1.0 cached $0.04 / GLM-5.3-Flash cached $0.03 per 1M tokens ($0 write fee listed) — https://www.together.ai/pricing — checked 2026-12-18
- Batch pricing: up to 50% discount on selected serverless models (24h window); unlisted models billed at standard rates — https://www.together.ai/batch-inference — checked 2026-12-18