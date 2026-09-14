# Calibration

Two constants approximate the real client's injection cost, and both are
per-model configurable in `models.toml`:

- `overhead_l1` (default **24**) — fixed wrapping overhead added to every
  skill's L1.
- `chars_per_token` (default **4.0**) — the divisor for `claude-approx`.

`ctos calibrate` prints per-layer counts under one model so you can compare
them with what your client actually reports and adjust:

```bash
ctos calibrate --model claude path/to/skill
```

```
ctos calibrate — model: claude

skill: image-gen-retry
  path: skills/image-gen-retry
  L1: 104.5  L2: 3480.25  L3(tok): 12344.75  L3(bytes): 49357
```

## Procedure

1. Pick a real skill and note the token count your client reports for it
   (e.g. Claude Code's `/skills` view, or an API usage dump).
2. Run `ctos calibrate --model <model> <skill-dir>`.
3. Compare the L1/L2 numbers with the client's figure.
4. Adjust the constants in `models.toml` (or your `--models-config` file):

```toml
[models.claude]
source = "claude-approx"
chars_per_token = 3.7      # if the client reports MORE tokens than ctos
overhead_l1 = 30
```

   - client reports **more** tokens → lower `chars_per_token` / raise
     `overhead_l1`;
   - client reports **fewer** → the opposite.
5. Re-run calibrate until they line up. Store calibration samples under
   `calibration/` in a checkout so adjustments are reproducible.

## Why calibration is manual

`ctos` deliberately measures **content**, not client framing: counts use
`add_special_tokens = false` and the only modeling of injection cost is the
two constants above. Real client overhead varies by version, system prompt
shape and message framing — so a fixed "true" number does not exist, and an
automated fit (planned for a future release) would still need your client's
ground truth as input.

---

## 中文摘要

两个常量近似真实客户端的注入成本，均可在 models.toml 按模型调整：`overhead_l1`（默认 24，L1 的固定包装开销）与 `chars_per_token`（默认 4.0，claude-approx 的除数）。校准流程：`ctos calibrate --model <模型> <skill目录>` 打印各层数字 → 与客户端实际报告的 token 数对比 → 客户端报得更多就调低 chars_per_token / 调高 overhead_l1，反之亦然 → 反复迭代对齐，样本存档于 `calibration/` 可复现。ctos 有意只测内容（add_special_tokens=false），客户端框架开销因版本而异，故校准只能手动、以你的客户端为准。
