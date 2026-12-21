# Contributing / 参与贡献

English | [简体中文](#简体中文)

Thanks for helping local-donkey-skills. Small, verifiable changes win.

## Ground rules

1. **Bilingual docs.** README changes land in both `README.md` and
   `README.zh-CN.md`, cross-linked at the top. Chinese is a requirement,
   not an afterthought.
2. **Measured, not estimated.** Numbers state their conditions
   (hardware, quant, context, version).
3. **Inert samples only.** Tests and issues use synthetic samples with
   `example.invalid` / `<redacted>`. Never commit real malware, live
   payloads, credentials, or third-party weights.
4. **No false-clean.** When unsure, report `INCOMPLETE` / ask — never
   silently pass.

## Good first contributions

- Add one detection rule / checklist item with a synthetic test.
- Improve the Chinese translation.
- Add a Windows test case or a real-world (inert) sample pattern.
- Fix a false positive and add the regression test.

## Workflow

1. Open an issue describing the pattern or change (templates provided).
2. Fork, branch, make the smallest change that passes.
3. Run tests if present: `python -m unittest discover -s tests -v`
4. PR with: what changed, evidence (test output / before-after), and
   both-language doc updates.

## 简体中文

感谢帮助 local-donkey-skills。小而可验证的改动最受欢迎。

## 基本规则

1. **双语文档。** README 改动同时落 `README.md` 与
   `README.zh-CN.md`，顶部互链。中文是刚需，不是事后补。
2. **实测，不是估算。** 数字标注条件（硬件、量化、上下文、版本）。
3. **只用惰性样本。** 测试与 issue 使用 `example.invalid` /
   `<redacted>` 合成样本。绝不提交真实恶意软件、活载荷、
   凭据或第三方权重。
4. **不误报干净。** 不确定就报 `INCOMPLETE` / 提问——绝不静默放行。

## 适合新手的贡献

- 新增一条检测规则 / 清单项，带合成测试。
- 改进中文翻译。
- 新增 Windows 测试用例或真实（惰性）样本模式。
- 修复一个误报并加回归测试。

## 流程

1. 先开 issue 描述模式或改动（有模板）。
2. Fork、建分支，做能通过的最小改动。
3. 如有测试先跑：`python -m unittest discover -s tests -v`
4. PR 写清：改了什么、证据（测试输出 / 前后对比）、双语文档更新。
