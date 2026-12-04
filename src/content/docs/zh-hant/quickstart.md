---
title: Solo 本機快速上手
description: 下載目前的 SoyaOS 預覽版，在本機執行內建 echo Agent。
order: 1
category: getting-started
---

你可以下載 SoyaOS 預覽版執行檔、從原始碼編譯，或透過官方 Homebrew tap 安裝 CLI。

## 1. 下載預覽版

以下指令會將 `v0.1.0-alpha.5` 下載到目前目錄，支援 macOS 和 Linux 的 x86-64、ARM64 架構。執行前可查看[發行說明和簽章檔案](https://github.com/soyaos/soyaos/releases/tag/v0.1.0-alpha.5)。

```bash
case "$(uname -s)-$(uname -m)" in
  Darwin-arm64) asset=soya-darwin-arm64 ;;
  Darwin-x86_64) asset=soya-darwin-amd64 ;;
  Linux-aarch64|Linux-arm64) asset=soya-linux-arm64 ;;
  Linux-x86_64) asset=soya-linux-amd64 ;;
  *) echo "不支援的作業系統或架構" >&2; exit 1 ;;
esac
curl -fL "https://github.com/soyaos/soyaos/releases/download/v0.1.0-alpha.5/$asset" -o soya &&
  chmod +x soya &&
  ./soya version
```

版本輸出以 `soya v0.1.0-alpha.5` 開頭。以下指令都在執行檔所在目錄執行。Windows 使用者可從同一發行頁面下載 `soya-windows-amd64.exe` 並儲存為 `soya.exe`。目前尚未發布 Scoop bucket。

需要自行編譯時，可複製 [soyaos/soyaos](https://github.com/soyaos/soyaos)，使用 Go 1.23 或更新版本執行 `make build`，產物位於 `bin/soya`。

## 2. 啟動 Solo

```bash
./soya start
```

讓終端機保持執行。Solo 在 `127.0.0.1:7474` 提供相容 OpenAI 的介面，啟動時會印出本機開發用 API Key。

## 3. 試用 echo Agent

在另一個終端機進入執行檔所在目錄，執行：

```bash
./soya agent run echo "hello"
```

也可以呼叫本機 API：

```bash
curl -f http://127.0.0.1:7474/v1/models \
  -H "Authorization: Bearer sk-soya-dev-local"
```

執行 `./soya help` 可查看目前執行檔支援的指令。alpha CLI 也支援 `agent create <name>` 和 `pack validate <path>`。

## 使用 Homebrew 安裝

```sh
brew install soyaos/soyaos/soyaos
soya version
```

第三方 formula 適用 Homebrew 的 [tap 信任規則](https://docs.brew.sh/Tap-Trust)。
