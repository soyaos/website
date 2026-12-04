---
title: Solo 本地快速上手
description: 下载当前 SoyaOS 预览版，在本机运行内置 echo Agent。
order: 1
category: getting-started
---

你可以下载 SoyaOS 预览版二进制、从源码编译，或通过官方 Homebrew tap 安装 CLI。

## 1. 下载预览版

以下命令将 `v0.1.0-alpha.5` 下载到当前目录，支持 macOS 和 Linux 的 x86-64、ARM64 架构。运行前可查看[发布说明和签名文件](https://github.com/soyaos/soyaos/releases/tag/v0.1.0-alpha.5)。

```bash
case "$(uname -s)-$(uname -m)" in
  Darwin-arm64) asset=soya-darwin-arm64 ;;
  Darwin-x86_64) asset=soya-darwin-amd64 ;;
  Linux-aarch64|Linux-arm64) asset=soya-linux-arm64 ;;
  Linux-x86_64) asset=soya-linux-amd64 ;;
  *) echo "不支持的操作系统或架构" >&2; exit 1 ;;
esac
curl -fL "https://github.com/soyaos/soyaos/releases/download/v0.1.0-alpha.5/$asset" -o soya &&
  chmod +x soya &&
  ./soya version
```

版本输出以 `soya v0.1.0-alpha.5` 开头。下文命令都在二进制所在目录执行。Windows 用户可从同一发布页下载 `soya-windows-amd64.exe` 并保存为 `soya.exe`。目前尚未发布 Scoop bucket。

需要自行编译时，可克隆 [soyaos/soyaos](https://github.com/soyaos/soyaos)，使用 Go 1.23 或更新版本运行 `make build`，产物位于 `bin/soya`。

## 2. 启动 Solo

```bash
./soya start
```

保持终端运行。Solo 在 `127.0.0.1:7474` 提供兼容 OpenAI 的接口，启动时会打印本地开发用 API Key。

## 3. 试用 echo Agent

在另一个终端进入二进制所在目录，执行：

```bash
./soya agent run echo "hello"
```

也可以调用本地 API：

```bash
curl -f http://127.0.0.1:7474/v1/models \
  -H "Authorization: Bearer sk-soya-dev-local"
```

执行 `./soya help` 可查看当前二进制支持的命令。alpha CLI 还支持 `agent create <name>` 和 `pack validate <path>`。

## 使用 Homebrew 安装

```sh
brew install soyaos/soyaos/soyaos
soya version
```

第三方 formula 适用 Homebrew 的 [tap 信任规则](https://docs.brew.sh/Tap-Trust)。
