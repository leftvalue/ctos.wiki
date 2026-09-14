# ctos

**count tokens of skill** — a cloc-style, cross-platform token counter for Agent Skills and source code.

> ⚠️ *not related to Watch Dogs' ctOS.*

`cloc` tells you how many **lines** of code you have. `ctos` tells you how many
**tokens** a directory costs — for any tokenizer you care about — and, when a
directory is an Agent Skill, how those tokens split across the layers that
actually get injected into a model's context.

Because so much code is now written by AI, "how many tokens is this?" is a
first-class question for source trees, not just skills. `ctos` answers both.

```
cloc:  lines of code   → files, blank, comment, code
ctos:  tokens of stuff → files, bytes, tokens   (+ skill L1/L2/L3 layers)
```

## Quick start

```bash
# count tokens of a whole source tree (default model)
ctos ./my-project

# one specific model, cloc-style language table
ctos -m gpt-4o ./src

# a skill directory — code table PLUS L1/L2/L3 layer analysis
ctos ./skills/image-gen-retry

# fast estimate for huge trees (sampling, ~seconds regardless of size)
ctos --estimate ./monorepo

# CI budget gate — exits non-zero when a skill blows its budget
ctos check ./skills
```

## Pages

- [Installation](wiki/Installation) — prebuilt binaries (Linux/macOS/Windows), cargo, Docker, shell completions
- [CLI Reference](wiki/CLI-Reference) — every subcommand, option and exit code
- [Skill Layers](wiki/Skill-Layers) — the L1/L2/L3 model in depth
- [Tokenizer Registry](wiki/Tokenizer-Registry) — builtin / file / tiktoken / claude-approx sources, custom models
- [Estimate Mode](wiki/Estimate-Mode) — fast stratified sampling, accuracy data, tuning
- [CI Integration](wiki/CI-Integration) — budget gate, baselines, workflow snippets
- [Calibration](wiki/Calibration) — aligning ctos with your client's reported numbers
- [Vendoring Tokenizers](wiki/Vendoring-Tokenizers) — offline embedding, checksums, licensing
- [FAQ](wiki/FAQ) — troubleshooting and common questions

## Highlights

- **Multi-tokenizer**: count the same tree under Qwen3, DeepSeek-V3, Kimi-K2, Hunyuan, GPT-4o (o200k) and a Claude approximation — side by side.
- **Skill-aware**: automatic L1 (metadata) / L2 (body) / L3 (assets) breakdown with resident-context and peak-injection totals.
- **cloc-parity ergonomics**: language aggregation, per-file trees, filtering by extension/language/dir, sorting, md/csv output, stdin support.
- **Honest estimates**: `--estimate` samples deterministically per language and marks every estimated number with `~` plus an error bound.
- **Fully offline**: builtin tokenizers are embedded into the binary at build time.
- **CI-ready**: `ctos check` enforces budgets and growth limits with a stable 0/1/2 exit-code contract.

## License

GPL-3.0. See the [repository](https://github.com/leftvalue/ctos) for source and releases.

---

## 中文摘要

ctos（count tokens of skill）是一个 cloc 风格的跨平台 token 统计工具：遍历目录统计所有纯文本文件的 token 数（按语言聚合，二进制只列字节），遇到含 `SKILL.md` 的目录自动附加 L1/L2/L3 三层分析。支持多 tokenizer（qwen3 / deepseek-v3 / kimi-k2 / hunyuan / gpt-4o / claude 近似），`--estimate` 可对超大仓库秒级估算，`ctos check` 提供 CI 预算门禁（退出码 0/1/2）。本页是 wiki 首页，左侧栏可导航到安装、CLI 参考、三层模型、预估模式等全部页面。
