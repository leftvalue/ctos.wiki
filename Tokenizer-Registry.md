# Tokenizer Registry

`ctos` resolves a friendly model name to one of four tokenizer sources via
`models.toml`:

| Source | Form | Example | Notes |
|---|---|---|---|
| **builtin** | `builtin:<key>` | `builtin:qwen3` | HF `tokenizer.json` **or** `tiktoken.model` embedded into the binary at build time (fully offline) |
| **file** | `file:<path>` | `file:/opt/models/tok.json` | any local `tokenizer.json` (intranet / long-tail models) |
| **tiktoken** | `tiktoken:<encoding>` | `tiktoken:o200k_base` | OpenAI encodings (`o200k_base`, `cl100k_base`, `p50k_base`, …) |
| **claude-approx** | `claude-approx` | — | `chars / chars_per_token` estimate, marked `~` |

Default registry (`ctos models` to list):

| Model | Source |
|---|---|
| qwen3 | `builtin:qwen3` |
| deepseek-v3 | `builtin:deepseek-v3` |
| kimi-k2 | `builtin:kimi-k2` |
| hunyuan | `builtin:hunyuan` |
| gpt-4o | `tiktoken:o200k_base` |
| claude | `claude-approx` (chars_per_token = 4.0) |

The default model set (used when no `-m` is given) ships as `qwen3`; `-m all`
or `-a/--all-models` selects everything, with unbuildable tokenizers warned
and skipped rather than failing the run.

## models.toml schema

```toml
# optional: which models run when the user passes none
default_models = ["qwen3"]

[models.qwen3]
source = "builtin:qwen3"
overhead_l1 = 24            # fixed L1 wrapping overhead (default 24)

[models.gpt-4o]
source = "tiktoken:o200k_base"

[models.claude]
source = "claude-approx"
chars_per_token = 4.0       # divisor for the approximation (default 4.0)

[models.custom-internal]
source = "file:/opt/models/internal/tokenizer.json"
```

Point `--models-config <path>` at a custom file; when omitted, built-in
defaults are used (announced under `-v`).

## Adding a model

1. **Public HF model**: add `[models.<name>]` with `source = "builtin:<key>"`
   and vendor the file under `tokenizers/<key>/` — see
   [Vendoring Tokenizers](wiki/Vendoring-Tokenizers).
2. **Intranet / private model**: use `file:/abs/path/tokenizer.json` — nothing
   to embed, works with any local file.
3. **OpenAI-style model**: pick the matching tiktoken encoding.

## Model-specific notes

**Kimi-K2** does not publish a HuggingFace `tokenizer.json`; it ships a
`tiktoken.model` BPE vocab plus a custom split pattern. `ctos` loads the vocab
via tiktoken using Kimi's **original** pattern (including the `&&`
set-intersection subclasses), so counts match the model exactly and stay
offline.

**Claude** has no public tokenizer. `claude` is an **approximation**
(`chars / 4.0` by default): its numbers print with a `~` prefix, and `check`
relaxes budget red lines by ×1.1 for approximate models. `ctos` does **not**
claim precise Claude support — see [Calibration](wiki/Calibration) to align it
with your client's reported numbers.

**Hunyuan** ships as an opt-in builtin: its community license carries extra
conditions, so the vendored file is not fetched by default. Run
`scripts/fetch-tokenizers.sh hunyuan` and rebuild if you accept the terms.

---

## 中文摘要

模型注册表把友好名映射到四种 tokenizer 来源：`builtin:<key>`（构建期嵌入二进制，离线可用）、`file:<path>`（任意本地 tokenizer.json，内网模型）、`tiktoken:<encoding>`（OpenAI 系）、`claude-approx`（字符数/4.0 近似，带 ~ 标记、门禁放宽 ×1.1）。默认注册表含 qwen3/deepseek-v3/kimi-k2/hunyuan/gpt-4o/claude，默认模型 qwen3。自定义 `--models-config` 指向 models.toml，可设 `default_models`、`overhead_l1`、`chars_per_token`。Kimi-K2 走 tiktoken.model + 原始分词正则（含 && 交集），精确离线；hunyuan 因许可条款默认不拉取，需 `scripts/fetch-tokenizers.sh hunyuan` 自主启用。
