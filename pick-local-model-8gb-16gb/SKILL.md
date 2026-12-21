---
name: pick-local-model-8gb-16gb
description: Pick a local LLM (model, quantization, context length) that actually fits and performs on an 8 GB or 16 GB GPU. Use when a user asks what model their GPU can run, why a model OOMs or crawls, or whether a dense model, MoE model, or vision model fits their card.
license: MIT
---

# Pick a local model for 8 GB / 16 GB

Goal: one recommendation the user can download and run today — model, quant,
context, expected speed class, and the exact command — not a leaderboard dump.

## 1. Get the real constraints first

- [ ] GPU model and VRAM (8 GB and 16 GB behave like different planets)
- [ ] System RAM (MoE expert offload lives or dies on this; 32 GB is comfortable, 16 GB is tight)
- [ ] The job: chat, coding, agent/tool use, vision (screenshots/documents), writing, or all-in-one
- [ ] Context actually needed (agent work wants 32k+; chat is fine at 8–16k)
- [ ] Refusal tolerance: does the workflow need an uncensored/abliterated build?

Never recommend from parameter count alone. Ask, or state your assumption.

## 2. Budget the VRAM honestly

```
weights (quant file size) + KV cache (grows with context) + vision projector
(mmproj, ~0.9 GB BF16) + runtime/compute buffer (~0.5–1 GB)  <=  VRAM
```

- [ ] Leave headroom. A model that "just fits" OOMs on the first long prompt.
- [ ] KV cache is not free: at 32k context it can cost several GB on dense
      models. If it OOMs, cut context before cutting quant quality.
- [ ] MoE math is different: a 35B-A3B model stores 35B of weights but only
      activates ~3B per token. With expert offload to RAM it runs fast on
      16 GB; without enough RAM it swaps and dies.

## 3. Default picks by tier

**8 GB** — dense 7–9B class at Q4_K_M/Q5, 8–16k context. Vision is possible
but the projector eats budget; prefer text-first, add vision only if needed.

**16 GB** — two good shapes:
- MoE 30–35B-A3B at Q4 with expert offload: the all-in-one sweet spot
  (chat + code + vision with mmproj, 32k context). Measured on a 16 GB
  RTX-class card: ~80 tok/s decode with vision projector loaded, ~91 tok/s
  without. Always quote which condition a speed came from.
- Dense 14–20B at Q4–Q6 when the job is pure reasoning/coding and context
  stays moderate.

**Traps we have measured, not guessed:**
- A 27B dense model "fits" 16 GB only at aggressive quants (Q3-class);
  quality gain over the MoE is small, speed is roughly half. Rarely worth it.
- A 30B dense model benchmarked on 24/32 GB cards will crawl on 16 GB once
  quantized down and partially offloaded. Check what card the benchmark used.
- 100k+ context settings on 16 GB OOM even when the weights fit. 32k is the
  practical agent ceiling; chunk long inputs instead.
- "All-in-one" claims: verify vision is actually in the repo (mmproj file
  present). Some quants of vision models ship text-only.

## 4. Check the source before the download

- [ ] Prefer official, unsloth, ggml-org, or other well-known repos
- [ ] Small/unknown repo = treat as untrusted; run `scan-gguf-before-run`
- [ ] Confirm the exact file: quant name, size, and SHA256 (LFS oid on HF)

## 5. Output format

Give exactly this, then stop:

```
Pick: <model> <quant> (<size> GB)
Why: <one line tied to their job>
Context: <n>k   Vision: yes/no (mmproj <size>)
Expected: ~<x> tok/s decode on <card>, <conditions>
Run: <llama.cpp / Ollama command>
Fallback if OOM: <one step down: smaller quant or shorter context>
```

## Gate

Do not call a model "fits" until weights + KV at the stated context +
projector + buffer fit inside VRAM with headroom. If you cannot verify a
number, label it an estimate.
