# CLI Reference

```
ctos [PATHS]... [OPTIONS]        # default: count
ctos count <PATHS> [OPTIONS]     # explicit form of the default
ctos check <PATHS> [OPTIONS]     # budget gate for CI
ctos models [--models-config P] [--format F]
ctos calibrate -m <MODEL> <PATH> [--models-config P]
ctos completions <SHELL>         # bash|zsh|fish|powershell|elvish
ctos update [--check] [-y]       # self-update from GitHub Releases
```

`PATHS` accepts multiple files/directories; `-` reads from stdin (use
`--stdin-name <file>` to pick the language for stdin content).

## Exit codes (CI contract)

| Code | Meaning |
|:---:|---|
| `0` | success; in `check`: all skills within budget |
| `1` | a skill is INVALID, over budget, or grew beyond `diff_ratio` |
| `2` | runtime error: missing path, bad config, invalid arguments |

## Common options

| Option | Meaning | Default |
|---|---|---|
| `-m, --model <NAME>` | tokenizer to use; repeatable. `-m all` = every model | `default_models` (ships as `qwen3`) |
| `-a, --all-models` | use every registered model; unbuildable ones are warned & skipped | off |
| `--format <F>` | `table` \| `json` \| `md` \| `csv` | `table` |
| `--style <S>` | table style: `boxed` \| `plain` (cloc-style) | `boxed` |
| `--sort <KEY>` | sort rows by `tokens` \| `bytes` \| `lines` \| `files` \| `name` | `tokens` desc |
| `--summary-cutoff <X:N[%]>` | fold languages below a threshold into `Other` (X = tokens\|files\|lines\|bytes) | off |
| `-o, --output <PATH>` | write to a file instead of stdout | stdout |
| `-v, --verbose` | per-file L3 detail / config fallback notes | off |
| `-q, --quiet` | minimal output (implies `--no-progress`) | off |

### Filtering (cloc parity)

| Option | Meaning |
|---|---|
| `--exclude-dir <D1,D2,...>` | prune directories by name |
| `--include-ext` / `--exclude-ext <e1,...>` | whitelist / blacklist by extension |
| `--include-lang` / `--exclude-lang <L1,...>` | whitelist / blacklist by language |
| `--max-file-size <MB>` | skip larger traversed files (explicit paths exempt) |
| `--no-ignore` | do not honor `.gitignore` |
| `--count-tokenizers` | count vendored tokenizer artifacts (`tokenizer.json`, `tiktoken.model`); skipped by default (model artifacts, not project content; explicit paths always counted; `-v` reports how many were skipped) |

Precedence: `exclude` wins over `include`; a non-empty include list acts as a
whitelist. VCS directories (`.git`, `.svn`, `.hg`) are always skipped — they
are not project content (same as cloc and `ripgrep --hidden`); an explicitly
passed path is exempt.

### Output shaping

| Option | Meaning |
|---|---|
| `--by-file` | per-file tree view instead of language aggregation |
| `--by-file-by-lang` | tree view **and** language aggregation |
| `--hide-rate` | hide elapsed/throughput in the header (deterministic output) |
| `--no-progress` | disable the live progress bar (auto-hidden when stderr is not a terminal) |

### Fast estimate

| Option | Meaning | Default |
|---|---|---|
| `--estimate` | stratified sampling instead of exact encoding; values marked `~` with an error bound | off |
| `--sample-budget <CHARS>` | per-language character budget for sampling | 524288 |

See [Estimate Mode](wiki/Estimate-Mode). `check` refuses `--estimate`.

### Configuration files

| Option | Meaning | Default |
|---|---|---|
| `--budgets <PATH>` | custom `budgets.toml` for `check` | built-in defaults |
| `--models-config <PATH>` | custom `models.toml` registry | built-in defaults |

### Check-specific

| Option | Meaning |
|---|---|
| `--baseline <PATH>` | results JSON from a previous run; skills whose L2 grows more than `diff_ratio` fail unless their SKILL.md contains a `ctos-ok-growth` marker |

## Examples

```bash
ctos .                                  # default model, language table
ctos -m gpt-4o -m claude src/ tests/    # two models, two roots
ctos --by-file --style plain src        # cloc look, per-file tree
cat main.rs | ctos - --stdin-name x.rs  # stdin
ctos --estimate --sample-budget 262144 .# fast estimate, tighter budget
ctos --format json -o report.json .     # machine-readable
ctos check --baseline report.json skills/
ctos -a .                               # every registered model
```

---

## 中文摘要

ctos 有六个子命令：默认 `count`（可省略）、`check`（CI 门禁）、`models`（列出注册表）、`calibrate`（校准）、`completions`（生成补全）、`update`（自更新，`--check` 只报告、`-y` 跳过确认）。退出码契约：0 成功、1 门禁失败/存在 INVALID skill、2 运行错误。常用参数：`-m` 指定模型（可重复，`-m all` 全部，默认 qwen3）、`-a` 全模型容错、`--format table|json|md|csv`、`--by-file` 逐文件树、过滤族（`--exclude-dir/--include-ext/--exclude-ext/--include-lang/--exclude-lang/--max-file-size`）、`--estimate`+`--sample-budget` 快速预估、`--baseline` 增长对比。`.gitignore` 默认被尊重，`.git/.svn/.hg` 永远跳过，`tokenizer.json`/`tiktoken.model` 工件默认跳过（`--count-tokenizers` 恢复）；`-` 读 stdin（`--stdin-name` 指定语言）。
