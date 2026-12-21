# Local Donkey Skills（本地驴技能包）

[English](README.md) | 简体中文

[![许可证: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![技能: 6](https://img.shields.io/badge/skills-6-blue.svg)](#技能列表)
[![显卡: 8/16 GB](https://img.shields.io/badge/GPUs-8%2F16%20GB-brightgreen.svg)](#技能列表)
[![依赖: 无](https://img.shields.io/badge/dependencies-none-brightgreen.svg)](#安装)

**面向 8/16 GB 本地 AI 的 Agent 技能——实测，不是估算。**

![本地驴技能包终端演示](assets/demo.svg)

```bash
git clone https://github.com/PixelDonkeyStudio/local-donkey-skills
cp -r local-donkey-skills/scan-gguf-before-run ~/.claude/skills/
```

六个面向 **8 GB 和 16 GB 显卡**真实干活的 Agent 技能——这是本地
AI 的甜点区：便宜、私密、快到能每天用，前提是选型和调优正确。

出品：[PixelDonkeyStudio](https://pixeldonkeystudio.com)。这里每份
清单都来自在一台 16 GB 工作站上日常生产运行本地模型团队的实战：
选模型、信任前扫描 GGUF、在 Windows 上调优 llama.cpp、用本地
屏幕 Agent 做 Unity 包 QA、发布 Roblox 素材、按市场审核规则
审计 Framer 模板。

## 技能列表

| 技能 | 一件事 | 什么时候用 |
|---|---|---|
| [`pick-local-model-8gb-16gb`](pick-local-model-8gb-16gb/SKILL.md) | 选真正装得下、跑得动的模型 + 量化 | “我的显卡能跑什么？” |
| [`scan-gguf-before-run`](scan-gguf-before-run/SKILL.md) | 检查 GGUF 模板注入和隐藏载荷 | 运行任何下载的模型之前 |
| [`tune-llama-cpp-windows`](tune-llama-cpp-windows/SKILL.md) | 在 Windows 上榨干 llama.cpp 速度 | 模型能跑，但慢或不稳 |
| [`unity-qa-with-local-agent`](unity-qa-with-local-agent/SKILL.md) | 用本地 Agent 分段做 Unity 项目运行时 QA | 提交 Asset Store 之前 |
| [`roblox-asset-check`](roblox-asset-check/SKILL.md) | 预检 Roblox 缩略图、图标、UI 和 Luau 脚本 | 上传 Creator Store 之前 |
| [`framer-template-audit`](framer-template-audit/SKILL.md) | 按市场过审规则审计 Framer 模板 | 提交模板之前 |

## 安装

每个文件夹是一个自包含的 [Agent Skill](https://agentskills.io)：
把文件夹复制到你的 Agent 技能目录（例如 `~/.claude/skills/`、
`.agents/skills/` 或你的工具对应目录），或直接让 Agent 指向
`SKILL.md` 文件。无依赖、无需盲目信任的脚本——技能就是清单、
命令和通过/不通过闸门。

## 原则

1. **实测，不是估算。** 技能里的数字都标注条件（量化、上下文、
   硬件）。没有条件的速度是营销。
2. **截图和文件留在本地。** 这里的本地 Agent 工作流设计为图片
   绝不离开机器，只有文字结果传输。
3. **运行前先扫描。** 模型文件是类代码。小仓库的下载在检查前
   一律视为不可信。
4. **一个技能，一件事。** 每个技能端到端解决一个问题，带可验证
   闸门，而不是 300 条堆砌。


## PixelDonkeyStudio 更多工具

面向 8/16 GB 本地 AI 甜点区的免费工具——真机实测，不是估算：

- **[gguf-guard](https://github.com/PixelDonkeyStudio/gguf-guard)** — 运行前扫描 GGUF（chat_template、尾部字节、Modelfile）
- **[local-donkey-skills](https://github.com/PixelDonkeyStudio/local-donkey-skills)** — 六个 8/16 GB 本地 AI Agent 技能
- **[Local LLM Fit Checker](https://huggingface.co/spaces/PixelDonkeyStudio/local-llm-fit-checker)** — 你的显卡装得下吗？+ 浏览器内模板扫描
- **[gguf-guard Hugging Face 版](https://huggingface.co/spaces/PixelDonkeyStudio/gguf-guard)** — 粘贴即扫，不上传
- **[Local Donkey Team](https://pixeldonkeystudio.gumroad.com/l/amyjyh)** — $19 手册：在一块 16 GB 显卡上跑完整本地 AI 团队
- **[pixeldonkeystudio.com](https://pixeldonkeystudio.com)** — 工具、模板、游戏与设计

## 许可证

MIT。随便用、随便 fork、随便带着发布。
