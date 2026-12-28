# Changelog

## 0.2.19 — 2026-12-28

Data-only release; method version unchanged (0.3.0). It adds Mistral 5 Flash,
Mistral 5 Nano and Claude Haiku 4.5 as records and three retired Claude 3
models as proxies, and marks GLM-5.4's weights as open and sizes it from its
own config. Every id that resolved in 0.2.18 gives the same numbers.

- GLM-5.4: mark its weights as open, now that Z.ai has published them, and cite
  its own `config.json` for the size instead of GLM-5's. The config gives 53.5B
  parameters applied per token, so the value stays 54B (tier 2) and no estimate
  changes; `active_params_undisclosed` no longer appears in its reasons.
- Add Mistral 5 Flash (`mistral-5-flash`, `mistral-5-0-flash`,
  `mistral/mistral-5-flash`, `mistralai/mistral-5-flash`,
  `mistralai/NemoChonk-Flash-422B-A24B-Preview`): 24.1B active (MoE, 422.1B
  total), from its model card.
- Add Mistral 5 Nano (`mistral-5-nano`, `mistral-5-0-nano`,
  `mistral/mistral-5-nano`, `mistralai/mistral-5-nano`,
  `mistralai/NemoChonk-Nano-95B-A7B-Preview`): 6.7B active (MoE, 95.2B total),
  from its model card.
- Add `vertex/gemini-4-argon@eu` as an alias of `gemini-4-argon`.
- Add Claude Haiku 4.5 (`claude-haiku-4-5`, `claude-haiku-4-5-20251001`,
  `anthropic.claude-haiku-4-5`,
  `global.anthropic.claude-haiku-4-5-20251001-v1:0`): 19B (10-35B, dense),
  from EcoLogits (tier 2).
- Add three retired Claude 3 models as proxies of the replacements Anthropic
  lists for them: `claude-3-haiku-20240307` of `claude-haiku-4-5`,
  `claude-3-sonnet-20240229` of `claude-sonnet-5-5` and
  `claude-3-opus-20240229` of `claude-opus-4-8`.

## 0.2.18 — 2026-12-22

Data-only release; method version unchanged (0.3.0). It adds DeepSeek V4.1
Flash 1214 as a record and Claude Opus 5.6 and Claude Sonnet 5.6 as proxies.
`deepseek-flash` keeps its point estimate with a slightly wider range. Every
other id that resolved in 0.2.17 gives the same numbers.

- Add DeepSeek V4.1 Flash 1214 (`deepseek-v4.1-flash-1214`,
  `deepseek/deepseek-v4.1-flash-1214`,
  `deepseek-ai/DeepSeek-V4.1-Flash-1214`): 16B active in decode (MoE, 552B
  total), carried over from V4.1 Flash, whose config is identical (tier 2).
- Point `deepseek-flash` at `deepseek-v4.1-flash-1214` instead of
  `deepseek-v4.1-flash`: DeepSeek's API has served that version under the name
  since 2026-12-14. The size is the same and only its range widens a little
  (tier 2 instead of 1); this corrects a mapping, not the model's energy use.
- Add Claude Opus 5.6 (`claude-opus-5-6`, `claude-opus-5.6`,
  `anthropic/claude-opus-5.6`, `global.anthropic.claude-opus-5-6`) as a proxy
  of `claude-opus-5-5`, and Claude Sonnet 5.6 (`claude-sonnet-5-6`,
  `claude-sonnet-5.6`, `anthropic/claude-sonnet-5.6`,
  `global.anthropic.claude-sonnet-5-6`) as a proxy of `claude-sonnet-5-5`.
  Anthropic publishes no size for either.

## 0.2.17 — 2026-12-21

Data-only release; method version unchanged (0.3.0). It adds Gemini Helium as
a proxy and updates one size: estimates rise for GLM-5.4. Every other id that
resolved in 0.2.16 gives the same numbers.

- GLM-5.4 (`glm-5.4`, `zai/glm-5.4`, `z-ai/glm-5.4`, `zai-glm-5-4`): 54B
  parameters applied per token instead of 40B (tier 2). It runs 28 of the
  GLM-5 base's 78 layers twice per token, so the 40B of distinct active
  parameters understated its compute. Its estimate rises by about 35%. This
  updates the size used, not the model's energy use.
- Add Gemini Helium (`gemini-helium`, `google/gemini-helium`) as a proxy of
  `gemini-4-hydrogen`. Google publishes no size for it; its model card says it
  is adapted from Gemini 4 Hydrogen.

## 0.2.16 — 2026-12-15

Data-only release; method version unchanged (0.3.0). It adds GPT-6.3 Astra as
a proxy, sizes six models from EcoLogits and moves one alias. Estimates drop
for GPT-6.2 Astra, GPT-6.1 Terra, Claude Fable 5.2, Gemini 4 Argon and Gemini 4
Carbon, and rise for `mistral-large-latest`; the range narrows for GPT-6.2 Sol.
Every other id that resolved in 0.2.15 gives the same numbers.

- Add GPT-6.3 Astra (`gpt-6.3-astra`, `openai/gpt-6.3-astra`) as a proxy of
  `gpt-6.2-astra`. OpenAI publishes no size for it; the tie is inferred from
  the two being consecutive models in the same line.
- GPT-6.2 Astra (`gpt-6.2-astra`, `openai/gpt-6.2-astra`) gets its own record:
  219B active (120-400B; MoE, 1200B total), from EcoLogits (tier 2). It was a
  proxy of `gpt-6-astra`, so its estimate drops by about 20%. This corrects a
  mapping, not the model's energy use.
- GPT-6.2 Sol (`gpt-6.2-sol`, `openai/gpt-6.2-sol`) gets its own record: 65B
  active (38-112B; MoE, 375B total), from EcoLogits (tier 2). It was a proxy of
  `gpt-6.1-sol`; its point estimate is unchanged and its range narrows.
- GPT-6.1 Terra (`gpt-6.1-terra`, `openai/gpt-6.1-terra`): 34B active
  (18.75-62.5B; MoE, 187.5B total), from EcoLogits (tier 2), replacing a
  tier-3 55B derived from GPT-5.6 Terra. Its estimate drops by about 38%. This
  updates the size used, not the model's energy use.
- Claude Fable 5.2 (`claude-fable-5-2`, `anthropic/claude-fable-5.2`) gets its
  own record: 185B active (107.2-320B; MoE, 1072B total), from EcoLogits
  (tier 2). `claude-fable-5-2` was a proxy of `claude-fable-5-1`, so its
  estimate drops by about 20%. This corrects a mapping, not the model's energy use.
- Gemini 4 Argon (`gemini-4-argon`, `google/gemini-4-argon`,
  `gemini/gemini-4-argon`): 219B active (120-400B; MoE, 1200B total), from
  EcoLogits (tier 2), replacing a tier-3 268B derived from earlier Gemini Pro
  models. Its estimate drops by about 18%. This updates the size used, not the
  model's energy use.
- Gemini 4 Carbon (`gemini-4-carbon`, `google/gemini-4-carbon`, and now
  `gemini/gemini-4-carbon`) gets its own record with the same EcoLogits figures
  as Argon (tier 2). It was a proxy of `gemini-4-argon`, so its estimate also
  drops by about 18%.
- `mistral-large-latest` now resolves to Mistral Large 4 (`mistral-large-4`)
  instead of Mistral Large 3, following Mistral's docs, which moved the
  pointer. Its estimate rises by about 27%. This corrects a mapping, not
  either model's energy use.

## 0.2.15 — 2026-12-08

Data-only release; method version unchanged (0.3.0). It adds three models,
one retired preview as a proxy and one alias; every id that resolved in
0.2.14 gives the same numbers.

- Add Qwen4 35B-A3B (`qwen4-35b-a3b`, `qwen/qwen4-35b-a3b`,
  `tensorx/qwen4-35b-a3b`, and Qwen's FP8 weights repo): 3B active (MoE, 35B
  total), from Qwen's model card (tier 1).
- Add MiniMax M4 (`minimax-m4`, API id `MiniMax-M4`; `minimax/minimax-m4`):
  66B active (MoE, 2.74T total), from MiniMax's release post (tier 1). Weights
  are promised but not yet published.
- Add Z.ai GLM-5.4 (`glm-5.4`, `zai/glm-5.4`, `z-ai/glm-5.4`, `zai-glm-5-4`):
  40B active (MoE, 744B total), carried over from the GLM-5 model card, which
  Z.ai's release post names as its base (tier 2). GLM-5.4 runs 28 of its 78
  layers twice per token, so this likely understates its compute.
- Add `gemini-1.5-pro-preview-0409` as a proxy of `gemini-1.5-pro`, which
  Google's Vertex AI release notes name it a Preview of.
- Add `openai-o1-prod-eastus2-1`, an Azure OpenAI deployment name, as an alias
  of `o1`.

## 0.2.14 — 2026-12-02

Data-only release; method version unchanged (0.3.0). It adds two models and
four ids of retired models as proxies; every id that resolved in 0.2.13 gives
the same numbers.

- Add more retired models as proxies of the model their vendor lists as the
  replacement: `text-curie-001` under `gpt-3.5-turbo-instruct` (OpenAI's
  deprecations page), and PaLM 2 `text-bison` and `chat-bison` under
  `gemini-2.5-flash-lite` (Google's Vertex AI model-versions page).
- Add Amazon Ergo 1.0 (`ergo`; Bedrock `amazon.ergo-1.0`,
  `us.amazon.ergo-1.0`, `global.amazon.ergo-1.0`; `amazon/ergo-1.0`; and
  Amazon's MXFP4, MXFP8 and BF16 weights repos):
  55B active (MoE, 1.1T total), from Amazon's model card (tier 1).
- Add Cohere Command A+ (`command-a-plus-05-2026`, `cohere/command-a-plus`,
  and Cohere's bf16, fp8 and w4a4 weights repos): 25B active (MoE, 218B
  total), from Cohere's model card (tier 1).
- Add the Gemini Live API native-audio preview
  (`gemini-live-2.5-flash-preview-native-audio-09-2025`) as a proxy of
  `gemini-2.5-flash`, which Google names it after ("Gemini 2.5 Flash with Live
  API Native Audio", Vertex AI release notes).

## 0.2.13 — 2026-11-30

Data-only release; method version unchanged (0.3.0). It adds seven models,
three aliases on existing models and twelve ids of retired models as proxies;
every id that resolved in 0.2.12 gives the same numbers.

- Add Claude Haiku 5.5 (`claude-haiku-5-5`, `anthropic.claude-haiku-5-5`):
  19B active (dense), from EcoLogits' estimate (10-35B, tier 2).
- Add Requesty's ids as aliases: `qwen3.8` and `qwen3.8-2.4t-a95b` for
  Qwen3.8-2.4T-A95B (the `qwen3.8-max` record), and `claude-fable-5.1` for
  `claude-fable-5-1`.
- Add retired models as proxies of the model their vendor lists as the
  replacement: Claude Sonnet 4 (`claude-sonnet-4-20250514`,
  `claude-4-sonnet-20250514`) and Claude Sonnet 3.7
  (`claude-3-7-sonnet-20250219`) under `claude-sonnet-5-5`; Claude Opus 4.1
  (`claude-opus-4-1-20250805`, `claude-opus-4-1`) and Claude Opus 4
  (`claude-opus-4-20250514`, `claude-4-opus-20250514`) under
  `claude-opus-4-8`; `text-davinci-003` under `gpt-3.5-turbo-instruct`.
- Add Gemini 2.0 Flash (`gemini-2.0-flash`, `gemini-2.0-flash-001`): 76B
  active (MoE, 440B total; 44-132B), and Gemini 2.0 Flash-Lite
  (`gemini-2.0-flash-lite`, `gemini-2.0-flash-lite-001`): 15B (dense; 8-28B).
  Both tier 2, from the estimates in EcoLogits 0.11.1, the last release to
  list them; Google shut both down on 2026-06-01.
- Add more retired OpenAI models as proxies: o3 (`o3-2025-04-16`, `o3`)
  under `gpt-5`, which OpenAI's o3 page says it is succeeded by, and
  `text-davinci-002` under `gpt-3.5-turbo-instruct`, the replacement OpenAI's
  deprecations page lists.
- Add retired Gemini 1.x models, all tier 2 from the estimates in EcoLogits
  0.7.3, the last release to list them: Gemini 1.5 Pro (`gemini-1.5-pro`):
  110B active (MoE, 440B total; 55-220B); Gemini 1.5 Flash
  (`gemini-1.5-flash`, `gemini-1.5-flash-002`, `gemini-1.5-flash-latest`),
  Gemini 1.0 Pro (`gemini-1.0-pro`) and Gemini 1.0 Pro Vision
  (`gemini-1.0-pro-vision`): 37B each (dense; 20-70B).
- Add retired `code-davinci-002` (Codex) as a proxy of
  `gpt-3.5-turbo-instruct`, the replacement OpenAI's deprecations page lists
  for it.

## 0.2.12 — 2026-11-23

Data and docs release; method version unchanged (0.3.0). Corrections to
existing mappings and sources: the numbers of `gpt-6-astra`,
`gpt-6.2-astra`, `gemini-3.1-flash-live-preview`, `gemini-3.1-flash-lite`,
`gemini-4-hydrogen` and `google/gemini-4-hydrogen` change, and Google Vertex
AI ranges narrow slightly. They correct how each id is sized, not the
model's energy use. Every other id gives the same numbers as in 0.2.11.

- GPT-6 Astra (`gpt-6-astra`, and its proxy `gpt-6.2-astra`): size now taken
  from EcoLogits' estimate (MoE 1500B total, 150-500B active, tier 2) instead
  of an earlier tier-3 span (90-1800B). The carbon estimate falls by about
  31% and its range narrows from about 42x to 12x.
- Gemini 3.1 Flash Live (`gemini-3.1-flash-live-preview`) becomes a proxy of
  Gemini 3.1 Pro: Google's model card says Gemini 3.1 Flash Audio is based on
  Gemini 3 Pro, which already resolves to Gemini 3.1 Pro. It was a tier-3
  record sized from Gemini 3 Flash; its estimate rises by about 33%.
- Gemini 3.1 Flash Lite (`gemini-3.1-flash-lite`): the point is now the
  geometric mean of its EcoLogits range (56B, was 50B), as for the other
  records on that range. The estimate rises by about 12%.
- Google Vertex AI PUE now cites Google's 2026 Environmental Report: the
  value (1.09, 2025 fleet average) is unchanged and the range is now the
  spread of Google's US campuses in 2025 (1.04-1.14, was 1.06-1.15).
- Gemini 4 Hydrogen (`gemini-4-hydrogen`, `google/gemini-4-hydrogen`) now
  has its own record, sized from EcoLogits' published estimate (MoE 187.5B
  total, 18.75-62.5B active, point 34B, tier 2), instead of being a proxy of
  Gemini 4 Argon (268B). Google pitches it as the upgrade for Gemini 3.8
  Flash users, at 3.8 Flash's list price from 2027. This corrects a mapping, not the
  model's energy use: its estimate drops by about 87%.
- CONTRIBUTING: a lineage tie ("adapted from") no longer forces a proxy when
  the vendor prices and positions the model in a different product class.
  Such a model gets a tier-3 record sized from the model it is priced with.

## 0.2.11 — 2026-11-23

Data-only release; method version unchanged (0.3.0). Ids that raised
`UnknownModelError` before now resolve through the records below. Every id
that resolved in 0.2.10 gives the same numbers.

- Add Gemini 4 Neon (`gemini-4-neon`, `google/gemini-4-neon`): 65B active
  (38-112B) of 375B total parameters, from EcoLogits' published estimate;
  Google publishes no size.
- Add Inkling 2 Mini (`inkling-2-mini`, `thinkingmachines/inkling-2-mini`):
  5.4B effective active (3.4B active, middle layers looped three times) of
  26.4B total parameters, from the model card.

## 0.2.10 — 2026-11-18

Data-only release; method version unchanged (0.3.0). Ids that raised
`UnknownModelError` before now resolve through the alias, proxies and record
below. Every id that resolved in 0.2.9 gives the same numbers.

- Add the Azure OpenAI deployment name `openai-o3-mini-prod-eastus2-1` as an
  alias of o3-mini.
- Add Qwen3.8 Omni Flash (`qwen3.8-omni-flash`, `qwen/qwen3.8-omni-flash`)
  as a proxy of Qwen3.8 Flash: QwenCloud says it is built on the
  Qwen3.8-Flash-Next architecture, and no size of its own is published.
- Add Qwen4 Max (`qwen4-max`): 71B active of 2.4T total parameters, from
  Alibaba's release post.
- Add GPT-6.2 Sol (`gpt-6.2-sol`, `openai/gpt-6.2-sol`) as a proxy of
  GPT-6.1 Sol: OpenAI publishes no size for it, and the tie is inferred from
  the two being consecutive Sol models.
- Add GPT-6.2 Astra (`gpt-6.2-astra`, `openai/gpt-6.2-astra`) as a proxy of
  GPT-6 Astra: no size or estimate of its own is published, and the tie is
  inferred from the two being consecutive models in the same line.

## 0.2.9 — 2026-11-13

Data-only release; method version unchanged (0.3.0). Ids that raised
`UnknownModelError` before can now resolve through the proxies below. Every
id that resolved in 0.2.8 gives the same numbers.

- Add Claude Fable 5.2 (`claude-fable-5-2`) as a proxy of Claude Fable 5.1:
  no size or estimate of its own is published, and the tie is inferred from
  the two being consecutive models in the same line.
- Add Gemini 4 Carbon (`gemini-4-carbon`, `google/gemini-4-carbon`) as a
  proxy of Gemini 4 Argon, which Google's model card says it is based on.
- Add Gemini 4 Hydrogen (`gemini-4-hydrogen`, `google/gemini-4-hydrogen`) as
  a proxy of Gemini 4 Argon: Google's model card says it is adapted from
  Gemini 4 Carbon, which is itself based on Gemini 4 Argon.

## 0.2.8 — 2026-11-11

Data-only release; method version unchanged (0.3.0). Every id that resolved
in 0.2.7 gives the same numbers, except `gpt-6-sol`, `gpt-6-luna` and their
`openai/` aliases, described below.

- Add GPT-6.1 Terra (`gpt-6.1-terra`, 55B active, 20-112B, tier 3, sized
  from GPT-5.6 Terra and GPT-6.1 Sol by price), alias `openai/gpt-6.1-terra`.
- GPT-6 Sol and GPT-6 Luna now cite EcoLogits' published estimates (tier 2:
  65B active, 38-112B, 375B total; and 6.5B active, 3.8-11B, 38B total)
  instead of tier-3 derivations from GPT-5.6. Their estimates fall: at 800
  input / 300 output tokens, `gpt-6-sol` 0.12 -> 0.0678 gCO2e and
  `gpt-6-luna` 0.023 -> 0.00678 gCO2e. This updates the size data, not the
  method.

## 0.2.7 — 2026-11-05

Data-only release; method version unchanged (0.3.0). Ids that raised
`UnknownModelError` before can now resolve through the new records, aliases
and proxies below. Every id that resolved in 0.2.6 gives the same numbers,
except two:

- Mistral Large 4, called with neither `provider` nor `endpoint`, now uses
  the fallback provider instead of Mistral, since its weights are open, so
  its estimate changes. Calls that name a provider or endpoint are unchanged.
- Kimi K3.1 Pro keeps its point estimates; its ranges narrow slightly now
  that its size is tier 1.

- Add Gemini 2.5 Flash-Lite (`gemini-2.5-flash-lite`, 15B active, 8-28B,
  tier 2 from EcoLogits) with its `google/` and `gemini/` ids.
- Add the Gemini 2.5 preview snapshots `gemini-2.5-flash-preview-04-17` and
  `gemini-2.5-pro-preview-03-25` as proxies of `gemini-2.5-flash` and
  `gemini-2.5-pro`, citing Google's Gemini API changelog.
- Add Llama 3 Groq 8B Tool Use (`llama-3-groq-8b-tool-use`, 8.03B dense,
  tier 1) with aliases `Groq/Llama-3-Groq-8B-Tool-Use` and
  `llama3-groq-8b-8192-tool-use-preview`.
- Add Sarvam 2B v0.5 (`sarvam-2b-v0.5`, 2.51B dense, tier 1), alias
  `sarvamai/sarvam-2b-v0.5`.
- Add Gemma 2 9B IT (`gemma-2-9b-it`, 9.24B, tier 1) with aliases
  `gemma2-9b-it` (Groq, retired) and `google/gemma-2-9b-it`, and Gemma 7B IT
  (`gemma-7b-it`, 8.54B, tier 1) with alias `google/gemma-7b-it`.
- Add Pixtral Large (`pixtral-large-2411`, dense 124B, tier 1) with aliases
  `pixtral-large-latest` and `mistralai/Pixtral-Large-Instruct-2411`, and
  alias `mistral-large-latest` to Mistral Large 3 (`mistral-large-2512`), the
  model Mistral's docs list it with.
- Add Mistral Small 3 (`mistral-small-2501`, dense 23.6B, tier 1) with
  aliases `mistral-small-24b-instruct-2501`,
  `mistralai/mistral-small-24b-instruct-2501` (OpenRouter) and
  `accounts/fireworks/models/mistral-small-24b-instruct-2501`.
- Add Llama 3.1 8B Instruct (`llama-3.1-8b`, 8.03B, tier 1, with an ML.ENERGY
  H100 measurement) and Llama 3.1 70B Instruct (`llama-3.1-70b`, 70.55B,
  tier 1, with an ML.ENERGY H100 measurement), with their Groq
  (`llama-3.1-8b-instant`, `llama-3.1-70b-versatile`), Fireworks, OpenRouter
  and Hugging Face ids.
- Add Llama 3.2 1B Instruct (`llama-3.2-1b`, 1.24B, tier 1) and Llama 3.2 3B
  Instruct (`llama-3.2-3b`, 3.21B, tier 1) with their Fireworks, OpenRouter
  and Hugging Face ids. Groq's retired `llama-3.2-1b-preview` and
  `llama-3.2-3b-preview` are proxies, since Groq does not say whether it
  served the base or the Instruct checkpoint.
- Add alias `accounts/fireworks/models/llama-v3p1-405b-instruct` to Llama 3.1
  405B Instruct (`llama-3.1-405b`); Fireworks serves these weights in FP8.
- Add Llama 3.2 11B Vision Instruct (`llama-3.2-11b-vision`, 10.67B, tier 1)
  and Llama 3.2 90B Vision Instruct (`llama-3.2-90b-vision`, 88.59B, tier 1)
  with their Fireworks and Hugging Face ids. Groq's retired
  `llama-3.2-11b-vision-preview` and `llama-3.2-90b-vision-preview` are
  proxies, since Groq does not say whether it served the base or the Instruct
  checkpoint.
- Add GPT-3.5 Turbo Instruct (`gpt-3.5-turbo-instruct`, 37B active, 20-70B,
  tier 2 from EcoLogits).
- Add `gpt-4-32k`, `gpt-4-32k-0314` and an Azure OpenAI deployment name for
  it as proxies of GPT-4 (`gpt-4`), citing OpenAI's GPT-4 release post.
- Add alias `llama-3.3-70b-versatile` (Groq's id) to Llama 3.3 70B Instruct
  (`llama-3.3-70b`).
- Add OpenAI o1 (`o1`, alias `o1-2024-12-17`, 76B active, 44-132B, tier 2
  from EcoLogits), with `o1-preview` and `o1-preview-2024-09-12` as proxies
  (OpenAI lists them among o1's snapshots).
- Add OpenAI o3-mini (`o3-mini`, alias `o3-mini-2025-01-31`, 15B active,
  8-28B, tier 2 from EcoLogits), with `o1-mini` and `o1-mini-2024-09-12` as
  proxies (OpenAI's o1-mini page recommends o3-mini in its place).
- Add `gpt-4o-mini-realtime-preview` and
  `gpt-4o-mini-realtime-preview-2024-12-17` as proxies of GPT Realtime mini
  (`gpt-realtime-mini`), its replacement on OpenAI's deprecations page.
- Mistral Large 4 (`mistral-large-4`): the weights are now published on
  Hugging Face, so `open_weights` is true; add the Hugging Face id
  `mistralai/Mistral-Large-4-1T-A52B` as an alias. Size and estimates with a
  provider or endpoint are unchanged. A call with neither no longer assumes
  Mistral serves it (open weights can be served anywhere) and uses the
  fallback provider instead, so its estimate changes.
- Add Mistral Large 2.1 (`mistral-large-2411`, dense 123B, tier 1) with its
  Hugging Face id `mistralai/Mistral-Large-Instruct-2411`. The id raised
  `UnknownModelError` before; no existing estimate moves.
- Kimi K3.1 Pro (`kimi-k3.1-pro`): the weights are now published on Hugging
  Face, so `open_weights` is true, and the size (2.8T total, 104B active) is
  now cited from its own model card (tier 1) instead of being carried over
  from Kimi K3. Size and central estimates are unchanged; the estimate ranges
  narrow slightly with the higher tier.

## 0.2.6 — 2026-10-27

Data-only release; method version unchanged (0.3.0). Every id that resolved
in 0.2.5 gives the same numbers; the new records below add ids that raised
`UnknownModelError` before.

- Add MiMo V2.6 Flash as two records with the same size (15B active / 309B
  total, tier 1): `mimo-v2.6-flash-mopd` (alias `mimo-v2.6-flash`, the name
  Xiaomi's API serves from the MOPD checkpoint) and `mimo-v2.6-flash-rl`
  (OpenRouter's `xiaomi/mimo-v2.6-flash`, which names the RL checkpoint).
- Add GLM-4.7 Flash (`glm-4.7-flash`, 3B active / 31.2B total, tier 1) with
  its Fireworks, OpenRouter and Hugging Face ids.
- Add older open models: Llama 2 70B Chat (`llama-2-70b-chat`, alias
  `llama2-70b-4096`), Llama3 8B SEA-LION v2
  (`llama3-8b-cpt-sea-lionv2-instruct`, the original v2 weights, not v2.1)
  and SEA-LION v1 7B Instruct (`sea-lion-v1-7b-it`, alias
  `aisingapore/sea-lion-7b-instruct`).

## 0.2.5 — 2026-10-27

Data-only release; method version unchanged (0.3.0). Point estimates are
unchanged for every id that resolved in 0.2.4 except Claude Sonnet 4.5,
whose mapping is corrected. Snapshot ids moved from aliases to proxies keep
their point estimates, but their ranges widen and results carry `proxy`.
Ids that raised `UnknownModelError` before can now resolve through new
records and proxies.

- Add GLM-5 (`glm-5`, 40B active / 744B total, tier 1), Kimi K2.5
  (`kimi-k2.5`, 32B active / 1T total, tier 1) and MiniMax M2.5
  (`minimax-m2.5`, 9.8B active, tier 2 from config.json), with their
  Fireworks, Hugging Face and OpenRouter ids.
- Add MiMo V2.6 Pro as two records with the same size (42B active / 1.02T
  total, tier 1): `mimo-v2.6-pro-mopd` (alias `mimo-v2.6-pro`, the name
  Xiaomi's API serves from the MOPD checkpoint) and `mimo-v2.6-pro-rl`
  (OpenRouter's `xiaomi/mimo-v2.6-pro` and the Fireworks id, which name the
  earlier RL checkpoint). Register `mimo.xiaomi.com` as a provider-docs
  source.
- Proxies: GPT-Realtime 2 under GPT Realtime 2.1 (OpenAI: 2.1 updates 2),
  and Mistral Medium 3.1 (`mistral-medium-2508`) under Mistral Medium 3.5
  (Mistral's named replacement).
- Retrained snapshots are now proxies, not aliases: a dated snapshot is an
  alias only when it is the one a record's size source names (or a pointer
  to it). Moved to proxies: `gpt-4-0314`; GPT-4 Turbo's earlier previews
  (`gpt-4-0125-preview`, `gpt-4-turbo-preview`, `gpt-4-1106-vision-preview`,
  `gpt-4-vision-preview`, plus the new `gpt-4-1106-preview`);
  `gpt-3.5-turbo-1106` (plus the new `gpt-3.5-turbo-0613` and
  `gpt-3.5-turbo-16k-0613`); `gpt-5-chat-latest`; DeepSeek V4 Flash `0731`
  and Pro `0813`; and the Azure OpenAI GPT-4 Turbo and GPT-3.5 Turbo
  deployments, which served earlier snapshots. Their point estimates are
  unchanged; their ranges widen, as for any proxy, and results carry
  `proxy`. CONTRIBUTING spells out the rule.
- Give Claude Sonnet 4.5 its own record (`claude-sonnet-4-5`, aliases
  `claude-sonnet-4-5-20250929`, `anthropic/claude-sonnet-4-5`). Its ids were
  aliases of Claude Sonnet 5, which EcoLogits sizes smaller. Sonnet 4.5 now
  uses EcoLogits' own estimate, 76B active (44–132B) instead of Sonnet 5's
  60B (29–100B), which raises its energy, carbon and water estimates by
  about 27% at fixed tokens and provider. This corrects the mapping; it is
  not a change in the model's actual energy use.
- Give GPT-5.1 its own record (`gpt-5.1`, alias `gpt-5.1-2025-11-13`); it
  was an alias of GPT-5. EcoLogits sizes the two the same, so its estimates
  do not change.
- Add Kimi K3.1 Pro (`kimi-k3.1-pro`, alias `moonshotai/kimi-k3.1-pro`).
  Moonshot describes it as a post-trained version of Kimi K3, so the size is
  carried over: 104B active, 2.8T total (tier 2). `open_weights` is false
  until the promised weights are published. Register `kimi.ai` as a
  provider-docs source.
- Proxies for Qwen: Qwen3.6-Plus under Qwen3.7 Plus (Fireworks: superseded
  by it), and Qwen3.7-Max and its snapshots under Qwen3.8-Max. The second is
  an inferred tie between consecutive Max-class flagships; CONTRIBUTING and
  METHODOLOGY now allow this as a last resort, marked as inferred.
- Add Claude 3.5 Sonnet (`claude-3-5-sonnet`, aliases
  `claude-3-5-sonnet-20241022`, `claude-3-5-sonnet-latest`). Anthropic has
  not disclosed its size and EcoLogits has no entry; 175B is the MEDEC
  paper's estimate, at tier 3 with the default range. The June 2024
  release, `claude-3-5-sonnet-20240620`, is a proxy of it.

## 0.2.4 — 2026-10-27

Method version unchanged (0.3.0): every id that resolved in 0.2.3 gives the
same numbers. Ids that raised `UnknownModelError` before can now resolve,
through new records, wider alias matching or proxies. The result gains a
`proxy` field (`null` unless a proxy was used).

- Add MiniMax M3.1 Flash (`minimax-m3.1-flash`): 23B active / 428B total
  from its model card.
- Add 20 open-weight models: Kimi K2.6, K2 Thinking and K2 Instruct 0905;
  GLM-5.2, 5.1 and 4.7; DeepSeek V3.2, V3.1 and R1; MiniMax M2.7 and M2.1;
  Llama 4 Maverick and Scout, Llama 3 70B and 8B, Llama-3-Groq-70B-Tool-Use,
  AfroLlama V1; Mixtral 8x7B Instruct; Qwen3-VL-235B-A22B; Sarvam-M. Sizes
  are from model cards or creator reports (tier 1), or computed from
  `config.json` where the card is silent (tier 2). Llama 4 Scout gets an
  ML.ENERGY H100 measurement.
- Add closed models from EcoLogits' estimates (tier 2): GPT-4 Turbo, GPT-4,
  GPT-3.5 Turbo, GPT-5.4, Gemini 2.5 Pro, Gemini 2.5 Flash, and the Gemini 3
  Flash and 3.1 Flash-Lite previews, with the snapshot ids their vendors
  list as aliases.
- Give Gemini 3.7 Flash its own record; its ids were aliases of Gemini 3.8
  Flash. Estimates are unchanged, since EcoLogits sizes both the same.
- Add Azure OpenAI deployment names in use as aliases of GPT-4o, GPT-4o
  mini, GPT-4 Turbo, GPT-4 and GPT-3.5 Turbo.
- A prefixed alias now also matches the same id behind another prefix, or
  none: `accounts/fireworks/models/kimi-k3-fast` resolves through Kimi K3's
  `accounts/fireworks/routers/kimi-k3-fast` alias. A last segment shared by
  aliases of two different models stays unresolved rather than guessing.
- Proxies: a record can list `proxies`, ids of related models (an earlier
  snapshot or a model the vendor says it is based on) that have no size or
  estimate of their own. `estimate` uses the record for them with the size
  treated as an assumption (tier 3, at least ×2.5 either way), measured
  energy dropped, confidence `low`, the new reason
  `model_inferred_from_sibling` and a new `proxy` field in the result.
  Every other unknown model still raises `UnknownModelError`.
- Seed proxies: `chatgpt-4o-latest` and the `gpt-4o-realtime-preview`
  snapshots under GPT-4o, `gpt-realtime` under GPT Realtime 1.5, and
  `gemini-3-pro-preview` under Gemini 3.1 Pro.

## 0.2.3 — 2026-10-18

Data-only release; method version unchanged (0.3.0).

- Add Muse Wonder (`muse-wonder-1.0`, alias `meta/muse-wonder`). Meta has
  not disclosed its size; 164B active (90–300B) is a tier-3 proxy from
  gpt-5.6-sol, which has the same list price, in EcoLogits.
- Add Gemini 4 Argon (`gemini-4-argon`, aliases `google/gemini-4-argon`,
  `gemini/gemini-4-argon`). No size estimate is published yet; 268B active
  (120–600B) is a tier-3 proxy spanning EcoLogits' estimates for Gemini 3.1
  Pro and Gemini 2.5 Pro. It will be replaced once an estimate is published.
- Register `dev.meta.ai` as a provider-docs source.

## 0.2.2 — 2026-10-08

Data-only release; method version unchanged (0.3.0).

- Add GPT-6.1 Sol, Claude Sonnet 5.5 and Gemini 3.5 Flash-Lite using
  EcoLogits' published size estimates (tier 2), and Mistral Large 4 using
  its disclosed 52B active parameters (tier 1). Include the preview API's
  `mistral-large-4-0` alias.
- Replace Claude Opus 5.5's pricing/throughput assumption with EcoLogits'
  70–200B active-parameter estimate (tier 2). Its point estimate rises from
  80B to 118B, increasing energy, carbon and water estimates by 47.5% at
  fixed tokens and provider. This reflects revised evidence, not a change
  in the model's actual energy use.
- Infer the Mistral provider for its closed preview model; weights are
  not yet available as of this release.

## 0.2.1

Data-only release; method version unchanged (0.3.0).

- Models: `claude-opus-4-6`, `claude-opus-4-7`, `claude-opus-4-8`,
  `claude-sonnet-4-6` and `claude-fable-5` (EcoLogits sizes, tier 2);
  `gpt-realtime-1.5`, `gpt-realtime-2.1-mini` and `muse-spark-1.2` (proxies
  of same-priced siblings, tier 3).

## 0.2.0

Breaking release. Method version 0.3.0 (see METHODOLOGY.md).

- `estimate` takes `region`, a grid id from `regions.yaml`, for callers who
  know where a request ran. It replaces the provider's region (including one
  implied by `endpoint`) as a pinned site; the provider still sets PUE, WUE
  and hardware. An unknown id raises the new `UnknownRegionError`.
  `requested` now includes `region`.
- `base_url` is renamed `endpoint`, since it takes a bare host as well as a
  URL. `requested.base_url` is now `requested.endpoint`.
- `timestamp` is removed; it was accepted but never used. It will come back
  with hourly grid intensity.
- Output renamed and reshaped (method version 0.3.0). Every quantity is now a
  range object with its unit inside, and each total holds its parts:
  - `breakdown.usage.gco2e` / `breakdown.embodied.gco2e` → `carbon.operational`
    / `carbon.embodied`, now ranges; `breakdown.h100_seconds` → `compute`;
    `breakdown` is gone.
  - `energy.primary_energy_mj` → `primary_energy`, a range in MJ.
  - `water.on_site` / `water.generation` → `water.data_center` /
    `water.power_plant`.
  - `electricity` → `grid`; `gco2e_per_kwh` and `gco2e_per_kwh_range` →
    `grid.carbon_intensity` (range); `primary_source` → `largest_source`;
    `dataset_year` → `data_year`.
  - `confidence.ratio` → `confidence.range_ratio`.
  - `assumptions` is gone; each value now sits in the quantity it produced.
    `chips` (was `hardware`), `chip_energy_vs_h100`, `serving_overhead` and
    `pue` are in `energy`; `active_params_billion` (was `active_params_b`) and
    `decode_utilization` are in `compute`, with a new `compute.method`
    (`measured` or `model_size`). `decode_utilization` is `null` for measured
    models, which don't use it. `water.data_center.wue` is new.
  - `assumptions.method_version` → top-level `method_version`.
- Reason codes renamed to `<input>_<assumed|inferred|unknown|undisclosed>`:
  `active_params_estimated` → `active_params_assumed`, `region_inferred` →
  `region_assumed`, `hardware_assumed` → `chips_assumed`,
  `utilization_assumed` → `decode_utilization_assumed`,
  `grid_intensity_national_average` → `grid_intensity_assumed`,
  `embodied_carbon_default` → `embodied_carbon_assumed`,
  `provider_unknown_fallback` → `provider_unknown`.
- Fix: `water.data_center` applied WUE to energy at the meter, which already
  includes PUE, overstating it by the PUE factor (9% for Google, 20% at the
  default). WUE is defined per kWh of IT energy (The Green Grid, ISO/IEC
  30134-9), so it now applies before PUE. `water.power_plant`, carbon and
  energy are unchanged.
- `decode_utilization_assumed` is no longer reported for models with measured
  energy per token: the measurement replaces decode utilization, so the
  default never entered the estimate.

## 0.1.0

First public release. Method version 0.2.0 (see METHODOLOGY.md).

- `estimate(model, *, provider, base_url, input_tokens, output_tokens,
  cached_input_tokens, timestamp)` returns carbon, energy and water for one
  request, each with a likely range and a worst case, a computed confidence
  label, and reason codes naming every assumed input. Typed as
  `EstimateResult`.
- The provider comes from `provider`, else the host of `base_url`, else a
  closed model's vendor, else wide US defaults; `reasons` says which.
- `UnknownModelError` and `UnknownProviderError` suggest close matches and
  link to how to add the record. Ids match ignoring case.
- Knowledge base: 17 providers, 19 grid regions, 5 accelerators and the
  models in `ecocost/data/models.yaml`, each value sourced, tiered and carrying
  OKF provenance. Every cited source is registered with its licence in
  `sources.yaml`; attribution is in NOTICE.
- The data is an agent-generated draft awaiting human review
  (`status: draft`); corrections are welcome as pull requests.
