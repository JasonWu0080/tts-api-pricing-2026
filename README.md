# TTS API Pricing 2026 — Direct Provider Cost Benchmark (BYOK)

A clean, open reference dataset comparing **direct pay-as-you-go API pricing** across 5 major AI voice providers (8 model tiers), normalized into real monthly creator workloads so you can compare character-based and minute-based APIs side by side.

- Interactive web calculator (English & Chinese): **[StoryWeave TTS API Cost Calculator](https://storyweave.cloud/en/tools/tts-api-cost-calculator)**
- Unedited side-by-side audio samples: **[5 AI Voice Models Compared](https://storyweave.cloud/en/compare/ai-voice-models)**
- Data verified: **December 2026** (from public provider rate cards)

---

## Direct API Pricing Table (Normalized to Monthly Workloads)

English normalization baseline: **~900 characters per output minute** (Chinese baseline: **~220 characters per output minute**).

| Provider & Model | Billing Basis | Reference Rate | 15 min/mo (Shorts) | 45 min/mo (Weekly) | 150 min/mo (Heavy) | Official Source |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| **Google Gemini 3.8 Flash Lite TTS** (OpenRouter) | Output min | ~$0.009 / min | ~$0.14 | ~$0.41 | ~$1.35 | [OpenRouter](https://openrouter.ai/models/google/gemini-3.8-flash-lite-tts) |
| **Google Gemini 3.8 Flash TTS** (OpenRouter) | Output min | ~$0.014 / min | ~$0.21 | ~$0.63 | ~$2.10 | [OpenRouter](https://openrouter.ai/models/google/gemini-3.8-flash-tts) |
| **Alibaba Cloud Qwen-Audio 3.1 TTS Plus** | Input chars | $0.03 / 1k chars | $0.41 | $1.22 | $4.05 | [Alibaba Cloud](https://www.alibabacloud.com/help/en/model-studio/model-pricing) |
| **ElevenLabs Flash v2.5 / v4 Turbo** | Input chars | ~$0.04 / 1k chars | ~$0.54 | ~$1.62 | ~$5.40 | [ElevenLabs](https://elevenlabs.io/pricing/api) |
| **MiniMax Speech 2.8 Turbo** | Input chars | $0.06 / 1k chars | $0.81 | $2.43 | $8.10 | [MiniMax](https://platform.minimax.io/docs/guides/pricing-paygo) |
| **ElevenLabs Eleven v4 / Multilingual v2** | Input chars | ~$0.08 / 1k chars | ~$1.08 | ~$3.24 | ~$10.80 | [ElevenLabs](https://elevenlabs.io/pricing/api) |
| **MiniMax Speech 2.8 HD** | Input chars | $0.10 / 1k chars | $1.35 | $4.05 | $13.50 | [MiniMax](https://platform.minimax.io/docs/guides/pricing-paygo) |
| **ByteDance Seed Audio 1.0** (OpenRouter) | Output min | $0.15 / min | $2.25 | $6.75 | $22.50 | [OpenRouter](https://openrouter.ai/models/bytedance-seed/seed-audio-1-0) |

> **Note:** All rates are indicative estimates based on public provider documentation as of December 2026. Actual billing depends on your account tier, tokenization/character counting rules, and provider price updates. PRs to update rates or add new TTS providers are welcome!

---

## Practical Cost-Saving Pattern: Two-Stage TTS

When scripting videos or podcasts, you often regenerate a line 5–8 times to dial in pacing:
1. **Draft pass:** Iterate timing and wording on **Gemini 3.8 Flash Lite** (~$0.009/min) or **Qwen-Audio 3.1** ($0.03/1k chars).
2. **Final pass:** Switch to **ElevenLabs v4** (cinematic English + Sound Effects v3) or **MiniMax Speech 2.8 HD** (Chinese/bilingual + explicit emotion tags) for the locked take.

---

## Maintained By

Maintained as part of **[StoryWeave](https://storyweave.cloud/en)** — a local-first, Bring-Your-Own-Key (BYOK) iPhone app for multi-provider AI voiceovers, sound effects, voice cloning, and long-audio transcription.

- [BYOK vs Monthly Subscriptions Breakdown](https://storyweave.cloud/en/compare/byok-vs-subscription)
- [Interactive TTS API Cost Calculator](https://storyweave.cloud/en/tools/tts-api-cost-calculator)
