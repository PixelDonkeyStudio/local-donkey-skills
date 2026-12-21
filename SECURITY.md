# Security Policy / 安全政策

English | [简体中文](#简体中文)

## Reporting a vulnerability

local-donkey-skills is agent skills for 8/16 GB local AI. If you find a security issue — especially a bypass,
a false `CLEAN` on a malicious sample, or a crash on crafted input —
please report it privately first:

- Email: linapixeldonkey@muse.ai
- Or open a GitHub issue **without** a live payload: describe the pattern
  class, use inert placeholders (`example.invalid`, `<redacted>`).

Please do not attach real malware, live download URLs, or working
payloads to public issues. Synthetic, inert samples are welcome.

We aim to acknowledge within a few days. Fixes ship as a new release
with credit in the release notes unless you prefer anonymity.

## Scope

- In scope: scanner/skill logic, false negatives/positives, unsafe
  instructions in checklists, dependency or CI issues.
- Out of scope: third-party models, loaders, or platforms themselves —
  report those to their maintainers (and tell us if a rule should exist).

## 简体中文

### 报告漏洞

local-donkey-skills 是8/16 GB 本地 AI Agent 技能。如发现安全问题——尤其是绕过、恶意样本误报
`CLEAN`、或构造输入导致崩溃——请先私下报告：

- 邮箱：linapixeldonkey@muse.ai
- 或开 GitHub issue，但**不要**附真实载荷：只描述模式类别，
  使用惰性占位符（`example.invalid`、`<redacted>`）。

请勿在公开 issue 附真实恶意软件、活下载链接或可运行载荷。
合成的惰性样本欢迎。

我们会尽量在数天内确认。修复以新版本发布，发布说明致谢
（除非你希望匿名）。

### 范围

- 在范围内：扫描器/技能逻辑、漏报/误报、清单中的不安全指令、
  依赖或 CI 问题。
- 不在范围内：第三方模型、加载器或平台本身——请报告其维护者
  （若应新增规则，也欢迎告诉我们）。
