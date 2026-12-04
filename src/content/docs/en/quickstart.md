---
title: Solo local quickstart
description: Download the current SoyaOS preview and run the built-in echo Agent.
order: 1
category: getting-started
---

Download a SoyaOS alpha binary, build from source, or install the CLI from the official Homebrew tap.

## 1. Download the preview

The commands below download `v0.1.0-alpha.5` into the current directory on macOS or Linux (x86-64 or ARM64). Review the [release and signed assets](https://github.com/soyaos/soyaos/releases/tag/v0.1.0-alpha.5) before running them.

```bash
case "$(uname -s)-$(uname -m)" in
  Darwin-arm64) asset=soya-darwin-arm64 ;;
  Darwin-x86_64) asset=soya-darwin-amd64 ;;
  Linux-aarch64|Linux-arm64) asset=soya-linux-arm64 ;;
  Linux-x86_64) asset=soya-linux-amd64 ;;
  *) echo "Unsupported OS/architecture" >&2; exit 1 ;;
esac
curl -fL "https://github.com/soyaos/soyaos/releases/download/v0.1.0-alpha.5/$asset" -o soya &&
  chmod +x soya &&
  ./soya version
```

The version output starts with `soya v0.1.0-alpha.5`. Run the following commands from the directory containing the binary. On Windows, download `soya-windows-amd64.exe` from the same release page and save it as `soya.exe`. There is no published Scoop bucket yet.

To build from source, clone [soyaos/soyaos](https://github.com/soyaos/soyaos) and run `make build` with Go 1.23 or newer. The output is `bin/soya`.

## 2. Start Solo

```bash
./soya start
```

Leave this terminal running. Solo listens on `127.0.0.1:7474` for OpenAI-compatible requests and prints a local development API key at startup.

## 3. Try the echo Agent

In another terminal, from the directory containing the binary:

```bash
./soya agent run echo "hello"
```

You can also query the local API:

```bash
curl -f http://127.0.0.1:7474/v1/models \
  -H "Authorization: Bearer sk-soya-dev-local"
```

Run `./soya help` for the commands implemented by your binary. The alpha CLI also supports `agent create <name>` and `pack validate <path>`.

## Install with Homebrew

```sh
brew install soyaos/soyaos/soyaos
soya version
```

Homebrew applies its [tap trust policy](https://docs.brew.sh/Tap-Trust) to third-party formulas.
