# Estimate Mode

`--estimate` answers "roughly how many tokens is this monorepo?" in seconds,
regardless of tree size, by **sampling instead of encoding every file**.

```bash
ctos --estimate .                          # default budget (512K chars / language)
ctos --estimate --sample-budget 262144 .   # smaller = faster, looser
```

## Why sampling works (and how it was designed)

Files are **not** homogeneous: across a mixed tree the chars→token ratio has a
coefficient of variation around 20%, and language means range from ~0.20 to
~0.40 tokens/char — a single global ratio measured from a handful of files
errs by 17-33% (median) in practice.

**Within one language, however, the ratio is stable:**

| Language | within-language CV (measured) |
|---|---|
| JSON | 4.8% |
| YAML | 4.9% |
| Rust | 9.0% |
| TOML | 10.8% |
| Markdown | 11.8% |
| Python | 13.3% |

So sampling is **stratified by language**. There is one catch — the speed
paradox: byte-weighted sampling always picks the big files, which are also
where the encoding time goes (measured: only ~2x speedup). The fix is **head
slicing**: a file's ratio is stable within itself, so huge files only get
their first 64K characters encoded, then extrapolate by their own ratio.

## The algorithm (deterministic, no randomness)

1. Group text files by language; within each, order by size (desc), then path.
2. Walk that order against a per-language character budget (default 524,288):
   - whole file ≤ remaining budget → **Full** (exact);
   - larger file → **Slice(≤64K)**: encode the head, extrapolate
     `tokens_head × chars_full / chars_head`;
   - budget exhausted → **Skip**: estimate with the language ratio
     (Σ encoded tokens / Σ encoded chars).
3. SKILL.md files are always **Full** — L1/L2 stay exact (the budget gate
   depends on them).
4. The sample set depends only on sizes/languages/paths, never on the model —
   multi-model runs share it and each model computes its own ratios.

Work per model = sampled characters → **constant regardless of repo size**.

## Accuracy (measured)

| Corpus | Exact tokens | Estimate | Error | Reported bound |
|---|---|---|---|---|
| ctos repo (8.5M tok, 3 huge vendored tokenizer files; 2.6% of chars encoded) | 8,498,518 | 8,339,183 | 1.9% | ±28.2% |
| cloc repo (1056 files, Perl) | 914,668 | 874,265 | 4.4% | ±6.7% |

The **error bound** is a heuristic: per-language ratio CV weighted by the
share of *estimated* (non-encoded) characters. It only covers what was not
exactly encoded — full sampling reports ±0.0%. Treat it as a worst-case
indicator, not a tight confidence interval; actual errors are typically well
inside it.

## Honest marking

- Table header: `[estimate] sampled 42/1236 files · 3.1% of chars · ±1.8%`
- Every estimated value carries a `~` prefix (per-file in `--by-file` views;
  language/sum rows in aggregate views).
- JSON: an `estimate` object per model (`sampled_files`, `total_files`,
  `sampled_chars`, `total_chars`, `error_bound`) and `"estimated": true` on
  estimated files.
- `check` refuses `--estimate` — a budget gate must not run on estimates.

## Tuning

- `--sample-budget` larger → more chars encoded per language → more accurate,
  slower (linear in the budget, still independent of repo size).
- Very small budgets on tiny repos mostly exercise Slice extrapolation; on
  huge repos the default already encodes only a few percent of the content.

---

## 中文摘要

`--estimate` 用**按语言分层采样**替代全量编码：语言内 chars→token 比例稳定（实测 CV 5-13%），而全局比例误差中位 17-33%。算法完全确定无随机：每语言按大小降序消耗字符预算（默认 512K，`--sample-budget` 可调），大文件只编码 64K 头部切片后按自身比例外推，预算耗尽的文件按语言比例估算；SKILL.md 始终精确（L1/L2 不受影响）；采样集与模型无关，多模型共享。工作量与仓库大小无关——100MB 目录树秒级出结果。实测误差 1.9%（ctos 仓库）/4.4%（cloc 仓库），均在报告的误差界内（界只覆盖未编码部分，全采样报 ±0）。所有预估带 `~` 标记，`check` 拒绝预估模式。
