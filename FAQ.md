# FAQ

## The progress bar doesn't show up

The two-phase progress line only renders when **stderr is a terminal** —
piped/redirected output and CI logs stay clean automatically. Also check that
you are not using `-q` (implies off) or `--no-progress`. Verify with a direct
terminal run; `ctos . 2>/dev/null` hides it because stderr is redirected.

## Some of my files are not counted

In order of likelihood:

1. **`.gitignore` is honored** (like ripgrep). Use `--no-ignore` to traverse
   everything.
2. **Filters**: check `--include-ext/--exclude-ext/--include-lang/--exclude-lang`
   and `--max-file-size`.
3. **VCS directories** (`.git`, `.svn`, `.hg`) are *always* skipped — they are
   not project content (same as cloc). An explicitly passed path is exempt.
4. **Tokenizer artifacts** (`tokenizer.json`, `tiktoken.model`) are skipped by
   default — vendored model files can dwarf everything else in a tree (one
   vendored tokenizer is typically millions of tokens). Count them with
   `--count-tokenizers`; explicitly passed paths are always counted; `-v`
   reports how many were skipped.
5. **Binary files** are counted in the file/byte totals but never tokenized
   (no meaningful token count) — they show `-` in token columns.

On versions before the VCS fix, `.git` internals inflated the file count; the
workaround is `--exclude-dir=.git`.

## Why do Claude numbers have a `~` prefix?

There is no public Claude tokenizer. The `claude` model is an approximation
(`chars / 4.0`), so its values are explicitly marked as estimates, and `check`
relaxes red lines by ×1.1. See [Calibration](wiki/Calibration) to align the
divisor with your client's real numbers.

## `--estimate` numbers differ from exact counts

That is expected and bounded: sampling error on tested corpora was 1.9-4.4%,
within the reported `±` bound. The bound only covers non-encoded text — full
sampling reports ±0%. If you need exact numbers, drop `--estimate`; if you
need tighter estimates, raise `--sample-budget`. See
[Estimate Mode](wiki/Estimate-Mode).

## `check --estimate` fails with exit code 2

By design: a budget gate must run on exact counts. Estimate mode is for
interactive exploration of huge trees.

## How do I count stdin?

```bash
cat main.rs | ctos - --stdin-name main.rs
git show HEAD:src/lib.rs | ctos - --stdin-name lib.rs
```

`--stdin-name` only picks the language for display; without it stdin is
treated as `Text/Other`.

## The bar showed ~99% for a long time

Older builds measured tokenize progress by file count while a few huge files
(such as vendored `tokenizer.json` or lock files) held most of the work. The
bar is now byte-denominated, shows the file being encoded and an honest ETA.
Upgrade to the latest release.

## Does ctos support my private / intranet model?

If you can get its `tokenizer.json`, yes: add a `[models.<name>]` entry with
`source = "file:/abs/path/tokenizer.json"`. See
[Tokenizer Registry](wiki/Tokenizer-Registry).

## Numbers shifted after a ctos upgrade

Token counts are pinned by `Cargo.lock` and the vendored tokenizer revisions.
If either changed (tokenizer library upgrade, re-vendored file), counts can
legitimately shift — the golden tests exist to catch exactly this. Compare
against the previous binary on a fixture to confirm.

## Windows notes?

`ctos` works on Windows x86_64; use PowerShell for the zip install (see
[Installation](wiki/Installation)). Path separators in output are normalized
to `/`. VCS skipping and `.gitignore` honoring behave the same.

---

## 中文摘要

常见问题速查：进度条不显示→stderr 非 TTY 或 `-q`/`--no-progress`；文件没被统计→`.gitignore`（用 `--no-ignore`）、过滤器、tokenizer 工件默认跳过（`--count-tokenizers` 恢复）、或本就是二进制（只计字节）；`.git/.svn/.hg` 永远跳过（旧版本受 bug 影响可用 `--exclude-dir=.git` 临时解决）；Claude 数值带 `~`→无公开 tokenizer、按 chars/4.0 近似（可校准）；预估与精确有差异→正常且有误差界（1.9-4.4% 实测），调 `--sample-budget` 或去掉 `--estimate`；`check --estimate` 退出码 2 是设计行为；stdin 用 `-` 传入选 `--stdin-name` 定语言；内网模型用 `file:` 来源；升级后数字漂移→Cargo.lock/tokenizer 版本变化所致，golden 测试就是防这个的。
