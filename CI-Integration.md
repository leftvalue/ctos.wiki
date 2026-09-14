# CI Integration

`ctos check` is the gate. Exit codes are a contract:

| Code | Meaning |
|:---:|---|
| `0` | all skills within budget |
| `1` | a skill is over budget / grew too much / is `INVALID` |
| `2` | runtime error (bad path, unparseable config, `--estimate` combined with `check`) |

## budgets.toml

```toml
[global]
l1_max       = 100    # per-skill L1 (metadata) upper bound
l2_max       = 5000   # per-skill L2 (body) upper bound
l1_total_max = 2000   # sum of L1 across all skills (resident capacity)
diff_ratio   = 0.15   # allowed L2 growth vs baseline before it must be justified
```

Pass a custom file via `--budgets <path>`; built-in defaults apply otherwise.

Rules:

- L1 or L2 over the limit → `L1_OVER` / `L2_OVER`.
- With `--baseline`, a skill whose L2 grows more than `diff_ratio` →
  `GROWTH_OVER`, **unless** its SKILL.md contains a `ctos-ok-growth` marker
  (e.g. `<!-- ctos-ok-growth: deliberate expansion -->`) acknowledging the
  growth.
- Approximate tokenizers (claude-approx) get red lines relaxed by ×1.1.
- Resident L1 total over `l1_total_max` fails the run with a note.

## Drop-in GitHub Actions step

```yaml
name: skill-budget
on: [pull_request]
jobs:
  ctos:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install ctos
        run: |
          curl -L https://github.com/leftvalue/ctos/releases/download/v0.2.1/ctos-x86_64-unknown-linux-musl.tar.gz | tar xz
          sudo install -m 755 ctos /usr/local/bin/ctos
      - name: Enforce skill budgets
        run: ctos check ./skills -m gpt-4o
```

(Replace the version with the latest tag; or `cargo install
--git https://github.com/leftvalue/ctos`, or use the Docker image with the
exit code preserved.)

## Catching silent growth with a baseline

Commit a baseline JSON (`ctos --format json ./skills > ctos-baseline.json`)
and diff against it on PRs:

```yaml
      - name: Fetch baseline (from main)
        run: git show origin/main:ctos-baseline.json > baseline.json || echo '{}' > baseline.json
      - name: Check growth
        run: ctos check ./skills -m gpt-4o --baseline baseline.json
```

A skill that quietly doubles in size fails the PR until either it shrinks or a
reviewer accepts a `ctos-ok-growth` marker in its SKILL.md.

## Notes

- `--estimate` cannot be combined with `check` — gates run on exact counts.
- The check report aligns skill rows with baseline values / growth % /
  verdicts; JSON output is available with `--format json`.

---

## 中文摘要

`ctos check` 是 CI 门禁：退出码 0 通过 / 1 超预算·涨幅超限·INVALID / 2 运行错误。budgets.toml 四个参数：l1_max=100、l2_max=5000、l1_total_max=2000、diff_ratio=0.15。判定规则：L1/L2 超限即失败；带 `--baseline` 时 L2 涨幅超过 diff_ratio 失败，除非 SKILL.md 内含 `ctos-ok-growth` 注释显式放行；claude-approx 红线放宽 ×1.1。页面附可直接复制的 GitHub Actions 片段（安装二进制 + 门禁 + baseline 增长检测）。`--estimate` 与 check 互斥——门禁必须用精确计数。
