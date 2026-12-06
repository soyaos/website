---
title: 自託管 Moon（Mac mini）
description: 在 Mac mini 啟動本機 Studio，視需要連接 Cloud Studio。
order: 3
category: guides
---

在 Mac mini 用一個 `soya` 執行檔啟動 Moon。本機和區域網路模式不需要 Cloud 帳號。Moon 內嵌 PocketBase，資料和 SoyaPack 預設存到本機磁碟。

## 啟動 Moon

在空目錄中執行以下指令。指令會辨識 Apple 晶片或 Intel 晶片，從 [SoyaOS 發行頁](https://github.com/soyaos/soyaos/releases/tag/v0.1.0-alpha.7) 下載對應的執行檔並啟動 Moon。

```sh
(
  case "$(uname -m)" in
    arm64) asset=soya-darwin-arm64 ;;
    x86_64) asset=soya-darwin-amd64 ;;
    *) printf '%s\n' '不支援的晶片架構' >&2; exit 1 ;;
  esac

  curl -fL --retry 3 "https://github.com/soyaos/soyaos/releases/download/v0.1.0-alpha.7/$asset" -o soya.download &&
    chmod +x soya.download &&
    mv soya.download soya &&
    ./soya moon start
)
```

已安裝舊版 Moon 時，先停止程序，再到存放 `soya` 的目錄重跑下載步驟，並用原本的啟動參數重新啟動。沿用同一資料目錄可保留草稿和 Cloud 配對。Cloud Studio 的串流試跑需要 v0.1.0-alpha.7 或更新版本。

開啟 [本機 Studio](http://127.0.0.1:7474/)，輸入終端機顯示的 Moon 管理金鑰。若要讓可信任區域網路的裝置連線，請指定 Mac mini 的私有 IP，例如 `./soya moon start --listen 192.168.1.20:7474`。其他裝置可開啟 `http://192.168.1.20:7474/` 並輸入相同金鑰。

## 建立 Agent

在 Studio 填寫名稱、用途和系統提示詞，儲存草稿。如果已配置模型服務，可以用測試輸入試跑。發布後，Agent 會載入到目前的 Moon，也可從本機 Studio 下載 `.spk`。

### 設定試跑模型

先在啟動 Moon 的終端機按 Ctrl+C 停止程序，再到存放 `soya` 的目錄執行以下指令。範例使用 OpenAI。如果使用其他相容服務，先替換網址和模型名稱，再輸入該服務的金鑰。

儲存草稿和打包不需要模型金鑰。重新啟動後，草稿和已發布的 Agent 會保留在原資料目錄。


```sh
export SOYA_MODEL_BASE_URL='https://api.openai.com/v1'
export SOYA_MODEL_DEFAULT='gpt-4o-mini'
printf '%s ' '輸入模型 API 金鑰'
IFS= read -rs SOYA_MODEL_API_KEY
printf '\n'
export SOYA_MODEL_API_KEY
./soya moon start
```

## 遠端連線

登入 [Cloud Studio](https://developer.soyaos.ai/studio)，建立一次性配對碼。將代碼貼到本機 Studio，再回到 Cloud Studio 選擇在線的 Moon。Moon 主動建立出站 HTTPS 連線，無需公網 IP、自備 DNS 或路由器連接埠轉發。解除綁定會撤銷遠端存取。

本機資料預設放在 `~/.local/share/soyaos/moon`。備份時先停止 Moon，再複製整個資料目錄。這個模式不需要另行安裝 PocketBase、Postgres 或 S3。
