# Local Donkey Skills

English | [简体中文](README.zh-CN.md)

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Skills: 6](https://img.shields.io/badge/skills-6-blue.svg)](#the-skills)
[![GPUs: 8/16 GB](https://img.shields.io/badge/GPUs-8%2F16%20GB-brightgreen.svg)](#the-skills)
[![Dependencies: none](https://img.shields.io/badge/dependencies-none-brightgreen.svg)](#install)

**Agent skills for 8/16 GB local AI — measured, not estimated.**

![Local Donkey Skills terminal demo](assets/demo.svg)

```bash
git clone https://github.com/PixelDonkeyStudio/local-donkey-skills
cp -r local-donkey-skills/scan-gguf-before-run ~/.claude/skills/
```

Six agent skills for people running real work on **8 GB and 16 GB GPUs** —
the sweet spot where local AI is cheap, private, and fast enough to be useful
every day, if you pick and tune it correctly.

By [PixelDonkeyStudio](https://pixeldonkeystudio.com). Every checklist here
comes from running a local model crew on one 16 GB workstation in daily
production: picking models, scanning GGUF files before trusting them, tuning
llama.cpp on Windows, QA-ing Unity packs with a local screen agent, shipping
Roblox assets, and auditing Framer templates for marketplace review.

## The skills

| Skill | One job | Use it when |
|---|---|---|
| [`pick-local-model-8gb-16gb`](pick-local-model-8gb-16gb/SKILL.md) | Choose a model + quant that actually fits and works | "What can my GPU run?" |
| [`scan-gguf-before-run`](scan-gguf-before-run/SKILL.md) | Inspect a GGUF for template injection and hidden payloads | Before running any downloaded model |
| [`tune-llama-cpp-windows`](tune-llama-cpp-windows/SKILL.md) | Get full speed out of llama.cpp on Windows | Model runs, but slowly or unstably |
| [`unity-qa-with-local-agent`](unity-qa-with-local-agent/SKILL.md) | Segmented runtime QA of a Unity project with a local agent | Before submitting to the Asset Store |
| [`roblox-asset-check`](roblox-asset-check/SKILL.md) | Preflight Roblox thumbnails, icons, UI and Luau scripts | Before uploading to Creator Store |
| [`framer-template-audit`](framer-template-audit/SKILL.md) | Audit a Framer template against marketplace approval rules | Before submitting a template |

## Install

Each folder is a self-contained [Agent Skill](https://agentskills.io): copy
the folder into your agent's skills directory (for example
`~/.claude/skills/`, `.agents/skills/`, or your tool's equivalent), or point
your agent at the `SKILL.md` file directly. No dependencies, no scripts to
trust blindly — the skills are checklists, commands, and pass/fail gates.

## Principles

1. **Measured, not estimated.** Numbers in these skills state their
   conditions (quant, context, hardware). A speed without conditions is
   marketing.
2. **Screenshots and files stay local.** The local-agent workflows here are
   designed so images never leave the machine; only text results travel.
3. **Scan before you run.** A model file is code-adjacent. Treat downloads
   from small repos as untrusted until checked.
4. **One skill, one job.** Each skill solves one problem end to end, with a
   gate you can verify, instead of a 300-item dump.


## More from PixelDonkeyStudio

Free tools for the 8/16 GB local-AI sweet spot — measured on real hardware,
not estimated:

- **[gguf-guard](https://github.com/PixelDonkeyStudio/gguf-guard)** — scan a GGUF before you run it (chat_template, trailing bytes, Modelfile)
- **[local-donkey-skills](https://github.com/PixelDonkeyStudio/local-donkey-skills)** — six agent skills for 8/16 GB local AI
- **[Local LLM Fit Checker](https://huggingface.co/spaces/PixelDonkeyStudio/local-llm-fit-checker)** — will it fit your GPU? + GGUF template scan in the browser
- **[gguf-guard on Hugging Face](https://huggingface.co/spaces/PixelDonkeyStudio/gguf-guard)** — paste-and-scan, nothing uploaded
- **[Local Donkey Team](https://pixeldonkeystudio.gumroad.com/l/amyjyh)** — the $19 playbook: run a full local AI work crew on one 16 GB GPU
- **[pixeldonkeystudio.com](https://pixeldonkeystudio.com)** — tools, templates, games & design

## License

MIT. Use them, fork them, ship with them.
