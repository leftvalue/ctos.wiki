# Vendoring Tokenizers

`builtin:` models embed their tokenizer file **into the binary** at build time
(`build.rs` gzips each file and `include_bytes!` carries it), so release
binaries count tokens **fully offline**.

```
tokenizers/
├── qwen3/tokenizer.json        # HF format
├── deepseek-v3/tokenizer.json
├── kimi-k2/tiktoken.model      # tiktoken BPE vocab + Kimi's original pattern
└── hunyuan/                    # opt-in (license), not fetched by default
```

The directory name is the `builtin:<key>` used in `models.toml`.

## Fetching (pinned + checksummed)

```bash
scripts/fetch-tokenizers.sh          # qwen3 + deepseek-v3 + kimi-k2 (default set)
scripts/fetch-tokenizers.sh hunyuan  # additionally fetch the opt-in Hunyuan model
cargo build --release
```

The script downloads from fixed commit revisions and verifies every file
against `tokenizers/checksums.sha256` — a mismatch aborts the build
preparation. This guards the supply chain: a swapped tokenizer would silently
shift every count.

Manual placement also works: drop `tokenizer.json` (HF) or `tiktoken.model`
under `tokenizers/<key>/` and rebuild.

If a file is **absent**, the build still succeeds; that model reports a clear,
actionable error at runtime (with the list of bundled keys). You can always
fall back to `tiktoken:`, `claude-approx`, or a `file:` source.

## Licensing (important)

Each vendored file is redistributed under **its own model license**, not
ctos's GPL-3.0:

- **qwen3** — Apache-2.0 (cleanest for redistribution)
- **deepseek-v3** — MIT for code; model license applies to weights/config
- **kimi-k2** — Modified MIT
- **hunyuan** — Tencent community license with extra conditions (regional
  restrictions, MAU thresholds) → **opt-in only**, never fetched by default

Embedding a file into a distributed binary is redistribution — see
`THIRD_PARTY_LICENSES/` in the repository for the full license texts and
attribution requirements. Pin the exact revision you vendor: tokenizer
changes shift token counts, which the golden tests are designed to catch.

---

## 中文摘要

`builtin:` 模型的 tokenizer 在构建期由 build.rs gzip 后嵌入二进制（`include_bytes!`），发布版完全离线。获取用 `scripts/fetch-tokenizers.sh`（默认 qwen3+deepseek-v3+kimi-k2；hunyuan 需显式指定）——脚本锁定固定 commit 并按 `tokenizers/checksums.sha256` 校验，防供应链篡改。文件缺失时构建仍成功、运行时给清晰报错，可退回 `tiktoken:`/`claude-approx`/`file:`。许可注意：每个 vendored 文件随各自模型许可再分发（qwen3 Apache-2.0 最干净；hunyuan 社区许可有附加条款故仅 opt-in），嵌入二进制即构成再分发，完整许可文本见仓库 `THIRD_PARTY_LICENSES/`。
