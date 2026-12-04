---
title: 自託管 Moon（Mac mini）
description: 在 Mac mini 啟動本機 Studio，視需要連接 Cloud Studio。
order: 3
category: guides
---

在 Mac mini 用一個 `soya` 執行檔啟動 Moon。本機和區域網路模式不需要 Cloud 帳號。Moon 內嵌 PocketBase，資料和 SoyaPack 預設存到本機磁碟。

## 啟動 Moon

從 [SoyaOS 發行頁](https://github.com/soyaos/soyaos/releases/tag/v0.1.0-alpha.6) 下載 macOS 執行檔。Apple 晶片使用 `soya-darwin-arm64`，Intel 晶片使用 `soya-darwin-amd64`。以下以 Apple 晶片為例。

```sh
mv soya-darwin-arm64 soya
chmod +x soya
./soya moon start
```

開啟 [本機 Studio](http://127.0.0.1:7474/)，輸入終端機顯示的 Moon 管理金鑰。若要讓可信任區域網路的裝置連線，請指定 Mac mini 的私有 IP，例如 `./soya moon start --listen 192.168.1.20:7474`。其他裝置可開啟 `http://192.168.1.20:7474/` 並輸入相同金鑰。

## 建立 Agent

在 Studio 填寫名稱、用途和系統提示詞，儲存草稿。如果已配置模型服務，可以用測試輸入試跑。發布後，Agent 會載入到目前的 Moon，也可從本機 Studio 下載 `.spk`。

如需試跑，在啟動 Moon 的 shell 配置 `SOYA_MODEL_API_KEY`、`SOYA_MODEL_BASE_URL` 和 `SOYA_MODEL_DEFAULT`。儲存和打包不需要模型金鑰。

## 遠端連線

登入 [Cloud Studio](https://developer.soyaos.ai/zh-hant/studio)，建立一次性配對碼。將代碼貼到本機 Studio，再回到 Cloud Studio 選擇在線的 Moon。Moon 主動建立出站 HTTPS 連線，無需公網 IP、自備 DNS 或路由器連接埠轉發。解除綁定會撤銷遠端存取。

本機資料預設放在 `~/.local/share/soyaos/moon`。備份時先停止 Moon，再複製整個資料目錄。這個模式不需要另行安裝 PocketBase、Postgres 或 S3。
