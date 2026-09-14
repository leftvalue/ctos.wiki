# Skill Layers (L1 / L2 / L3)

An Agent Skill is a directory containing `SKILL.md` (YAML frontmatter + body),
optionally with `scripts/`, `references/`, `assets/`, etc. `ctos` splits it
into three layers that mirror **when** each part hits the model context:

```
skill/
├── SKILL.md
│   ├── frontmatter: name + description ─────────────┐
│   └── body (markdown)                              │
├── scripts/…                                        │
└── references/…                                     │
                                                     │
   L1  name + description (+ overhead)   always injected (resident)  ≤ 100 tok
   L2  full frontmatter block + body     injected when the skill fires ≤ 5000 tok
   L3  every other text file             read on demand, never resident
```

## Layer definitions (measurement rules)

- **L1 = tokens(name + description) + `overhead_l1`**
  The always-on cost. The fixed wrapping overhead constant (default `24`,
  configurable per model in `models.toml`) approximates the client-side
  framing the real injector adds. The sum of L1 across all skills is your
  *resident* budget.
- **L2 = tokens(entire frontmatter block + body).**
  *Design choice:* the whole frontmatter block counts toward L2 (not just
  `name`/`description`) — everything a trigger pulls in is body cost. L1 is
  measured purely from `name` + `description` + overhead.
- **L3 = every file in the skill dir except `SKILL.md`**, reported as tokens
  and bytes. Binary assets contribute bytes only. L3 has no hard limit — it is
  displayed for awareness, not gated.

All counts use `add_special_tokens = false`: `ctos` measures raw content, not
client framing (that's what the L1 overhead constant is for).

## Example

```
Skill layers (L1 metadata / L2 body / L3 assets):
┌─────────────────┬─────┬───────┬─────────┬───────────┬────────┐
│ skill           ┆  L1 ┆    L2 ┆ L3(tok) ┆ L3(bytes) ┆ status │
╞═════════════════╪═════╪═══════╪═════════╪═══════════╪════════╡
│ image-gen-retry ┆  92 ┆ 3,412 ┆  12,044 ┆   48.2 KB ┆ OK     │
└─────────────────┴─────┴───────┴─────────┴───────────┴────────┘
resident L1 total: 92 tok  →  peak injection: 3,504 tok
```

The last line is what capacity planning cares about:

- **resident L1 total** — every skill's L1 is *always* in context;
- **peak injection** — resident + the single heaviest L2 a trigger can pull in.

## Budgets (enforced by `ctos check`)

Default `budgets.toml`:

```toml
[global]
l1_max       = 100    # per-skill L1 upper bound
l2_max       = 5000   # per-skill L2 upper bound
l1_total_max = 2000   # sum of L1 across all skills (resident capacity)
diff_ratio   = 0.15   # allowed L2 growth vs a baseline before it must be justified
```

See [CI Integration](wiki/CI-Integration) for gating, baselines and the
`ctos-ok-growth` escape hatch.

## INVALID skills

A skill missing `name`/`description`, with unparseable YAML frontmatter, or
with an unreadable `SKILL.md` is flagged `INVALID`: the row shows the reason,
the rest of the run completes, and the exit code becomes 1.

## In estimate mode

SKILL.md files are **always exactly encoded** — even under
[`--estimate`](wiki/Estimate-Mode) the L1/L2 numbers (which the budget gate
depends on) are exact; only L3 sums may carry estimated values.

---

## 中文摘要

skill 三层模型按“何时进入上下文”划分：L1 = frontmatter 的 name+description token 数 + 固定包装开销常量（默认 24，可在 models.toml 调）——常驻注入，红线 ≤100；L2 = 整个 frontmatter 区块 + 正文——触发时注入，红线 ≤5000（设计选择：整块 frontmatter 计入 L2）；L3 = 目录内其余全部文件——按需读取只展示，无硬上限。输出末尾的“常驻 L1 合计 / 峰值注入”是容量规划的关键数字。缺 name/description 或 YAML 解析失败的 skill 标 INVALID，退出码变 1 但不中断整体。`--estimate` 模式下 SKILL.md 始终精确编码。
