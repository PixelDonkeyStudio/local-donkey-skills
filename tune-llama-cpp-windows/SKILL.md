---
name: tune-llama-cpp-windows
description: Tune llama.cpp (llama-server / llama-cli) on Windows for full speed and stability on 8 GB and 16 GB GPUs. Use when a local model runs slower than benchmarks, OOMs, crashes on first request, or when setting up a persistent local server for an agent.
license: MIT
---

# Tune llama.cpp on Windows

Most "this model is slow" reports on Windows are settings, not silicon.
Work top to bottom; change one thing at a time and re-measure.

## 0. Measure before you tune

- [ ] Record: model + quant, context, tok/s decode (hot, second run — first
      run includes load and cache warmup), VRAM used (`nvidia-smi`).
- [ ] Note conditions with every number. Vision projector loaded vs not is
      a ~10% decode difference on 16 GB; quoting the higher number for the
      vision setup is how people mislead themselves.

## 1. Windows power plan (the silent 40% tax)

- [ ] Set Windows power plan to **High performance**. Balanced can throttle
      a 16 GB setup from ~90 tok/s to the low 50s with no other symptom.
- [ ] If a startup script launches the server, force the plan there so a
      reboot does not quietly undo it:
      ```powershell
      powercfg /setactive SCHEME_MIN   # High performance
      ```

## 2. GPU offload and MoE placement

- [ ] `-ngl 99` (offload everything that fits) as the starting point.
- [ ] MoE models: keep attention/shared layers on GPU, push experts to RAM
      (`-cmoe` / CPU MoE offload flags for your build). This is what makes a
      35B-A3B model fast on 16 GB instead of impossible.
- [ ] Watch RAM: expert offload wants 32 GB system RAM for comfort.
      Swapping = fix placement or pick a smaller model, do not wait it out.
- [ ] Fancy cache flags (`--moe-cache-fit` and friends) are build-specific:
      A/B them hot, same prompt, and keep only what measurably wins. We have
      measured headline flags that lost; trust your stopwatch, not the post.

## 3. Context and KV cache

- [ ] `-c 32768` is the practical ceiling on 16 GB for agent work. 128k
      will OOM even when weights fit. Chunk inputs instead.
- [ ] OOM on long prompts but fine on short ones = KV cache, not weights.
      Cut context first, then quant.
- [ ] Give `max_tokens` generously in API calls; truncated generations look
      like model stupidity and waste a debugging cycle.

## 4. Vision projector

- [ ] `--mmproj <file>` for vision; BF16 projector is ~0.9 GB. Budget it.
- [ ] Confirm the projector actually loaded (server log) before debugging
      "the model can't see". Text-only quant repos are common.
- [ ] Screenshot tasks: downscale before sending (768–960 px wide is the
      speed/accuracy sweet spot for UI reading; full 2560 px is slow).

## 5. Server hygiene (agent setups)

- [ ] One heavyweight at a time on 16 GB: LLM server, ComfyUI, Unity, and
      training do not share. Stop the server to free VRAM for rendering/QA,
      restart after — and verify VRAM actually cleared (`nvidia-smi`)
      before starting the next mode.
- [ ] Bind localhost; if another machine must reach it, use a tunnel/proxy
      plus a bearer key, never a naked port.
- [ ] Health-check after every (re)start before declaring it up:
      `curl http://127.0.0.1:8080/health`
- [ ] Pin a known-good llama.cpp build; upgrade deliberately and re-run
      your speed/quality spot checks. Newer is usually faster (we measured
      +5% class gains), but a bad build crashes on first request — keep the
      old binary until the new one survives a real workload.

## Symptom table

| Symptom | First suspect |
|---|---|
| Half the expected tok/s | Power plan, then partial CPU offload |
| Crash/OOM on first long prompt | Context too large for KV budget |
| Empty output / NaN logits | Corrupt download — verify SHA256 |
| Fast text, blind vision | mmproj missing or not loaded |
| Slow only after reboot | Power plan reset / server started with old flags |
| Great for 10 min, then crawl | RAM swapping from expert offload |

## Gate

Report tuned results as: model, quant, context, projector on/off, hot
decode tok/s, VRAM used. No conditions, no claim.
