# Installation

## Prebuilt binaries (no toolchain needed)

Static binaries are published on the [Releases](https://github.com/leftvalue/ctos/releases)
page for five targets. Replace the version in the URLs below with the latest tag.

> **Not sure which one?** Run `uname -m`: `x86_64`/`amd64` → the x86_64 build;
> `arm64`/`aarch64` → the aarch64 build. (Modern Macs are Apple Silicon = arm64.)

**Linux — x86_64 (Intel/AMD):**

```bash
curl -L https://github.com/leftvalue/ctos/releases/download/v0.2.1/ctos-x86_64-unknown-linux-musl.tar.gz | tar xz
sudo install -m 755 ctos /usr/local/bin/ctos   # or: sudo mv ctos /usr/local/bin/
ctos --version
```

**Linux — aarch64 (ARM64):**

```bash
curl -L https://github.com/leftvalue/ctos/releases/download/v0.2.1/ctos-aarch64-unknown-linux-musl.tar.gz | tar xz
sudo install -m 755 ctos /usr/local/bin/ctos
ctos --version
```

**macOS — Apple Silicon (M1/M2/M3, arm64):**

```bash
curl -L https://github.com/leftvalue/ctos/releases/download/v0.2.1/ctos-aarch64-apple-darwin.tar.gz | tar xz
xattr -d com.apple.quarantine ./ctos 2>/dev/null || true   # clear Gatekeeper quarantine
sudo mv ctos /usr/local/bin/
ctos --version
```

**macOS — Intel (x86_64):**

```bash
curl -L https://github.com/leftvalue/ctos/releases/download/v0.2.1/ctos-x86_64-apple-darwin.tar.gz | tar xz
xattr -d com.apple.quarantine ./ctos 2>/dev/null || true
sudo mv ctos /usr/local/bin/
ctos --version
```

**Windows — x86_64 (PowerShell):**

```powershell
Invoke-WebRequest -Uri "https://github.com/leftvalue/ctos/releases/download/v0.2.1/ctos-x86_64-pc-windows-msvc.zip" -OutFile ctos.zip
Expand-Archive ctos.zip -DestinationPath .
.\ctos.exe --version
# then move ctos.exe to a folder on your PATH
```

> **macOS Gatekeeper:** the binaries are not code-signed/notarized, so the first
> run may be blocked. The `xattr` line above clears the quarantine flag; or open
> **System Settings → Privacy & Security → Open Anyway** after the first prompt.

## Cargo (from git)

```bash
cargo install --git https://github.com/leftvalue/ctos --tag v0.2.1
# or the latest default branch:
cargo install --git https://github.com/leftvalue/ctos
```

This compiles locally and installs into `~/.cargo/bin`. The vendored builtin
tokenizers are fetched by the release pipeline; a local clone counts fully
offline.

## Docker

A tiny `scratch`-based image with a fully static binary and builtin tokenizers
baked in. Mount your project at `/work` and use `/work/...` paths:

```bash
docker pull ghcr.io/leftvalue/ctos:latest

docker run --rm -v "$PWD:/work" ghcr.io/leftvalue/ctos /work
docker run --rm -v "$PWD:/work" ghcr.io/leftvalue/ctos -m gpt-4o /work/skills
docker run --rm -v "$PWD:/work" ghcr.io/leftvalue/ctos check /work/skills
```

The image has no shell — `ctos` is the entrypoint.

## Shell completions

Generate a Tab-completion script for your shell and install it where the shell
looks:

```bash
# bash
mkdir -p ~/.local/share/bash-completion/completions
ctos completions bash > ~/.local/share/bash-completion/completions/ctos

# zsh
mkdir -p ~/.zfunc
ctos completions zsh > ~/.zfunc/_ctos
# in ~/.zshrc (once): fpath=(~/.zfunc $fpath); autoload -U compinit && compinit

# fish
ctos completions fish > ~/.config/fish/completions/ctos.fish
```

`powershell` and `elvish` are supported too. Restart your shell, and Tab will
complete subcommands, flags and enum values. Regenerate after upgrading ctos if
its options changed.

---

## 中文摘要

安装方式四选一：① Releases 页下载对应平台的静态二进制（Linux x86_64/aarch64、macOS Apple Silicon/Intel、Windows x86_64；macOS 首次运行需 `xattr` 解除隔离）；② `cargo install --git`；③ Docker 镜像 `ghcr.io/leftvalue/ctos`（无 shell，ctos 即入口，项目挂到 `/work`）；④ 装好后运行 `ctos completions bash/zsh/fish` 生成 Tab 补全脚本。不确定架构就跑 `uname -m`，并记得把 URL 里的版本号换成最新 tag。
