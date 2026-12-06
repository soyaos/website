---
title: 自托管 Moon（Mac mini）
description: 在 Mac mini 启动本地 Studio，按需连接 Cloud Studio。
order: 3
category: guides
---

用一个 `soya` 可执行文件在 Mac mini 上启动 Moon。本机和局域网模式无需 SoyaOS Cloud 账号。Moon 使用内嵌 PocketBase，结构化数据和打包产物默认写入本机磁盘。

## 在本机启动

在空目录中运行以下命令。脚本会识别 Apple 芯片或 Intel 芯片，从 [SoyaOS 发布页](https://github.com/soyaos/soyaos/releases/tag/v0.1.0-alpha.7) 下载对应的可执行文件并启动 Moon。

```sh
(
  case "$(uname -m)" in
    arm64) asset=soya-darwin-arm64 ;;
    x86_64) asset=soya-darwin-amd64 ;;
    *) printf '%s\n' '不支持的芯片架构' >&2; exit 1 ;;
  esac

  curl -fL --retry 3 "https://github.com/soyaos/soyaos/releases/download/v0.1.0-alpha.7/$asset" -o soya.download &&
    chmod +x soya.download &&
    mv soya.download soya &&
    ./soya moon start
)
```

已安装旧版 Moon 时，先停止进程，再在存放 `soya` 的目录重跑下载步骤，并用原来的启动参数重启。沿用同一数据目录可保留草稿和 Cloud 配对。Cloud Studio 的流式试跑需要 v0.1.0-alpha.7 或更新版本。

打开 [本机 Studio](http://127.0.0.1:7474/)，填入启动终端显示的 Moon 管理密钥。默认仅本机可访问。

## 同一局域网访问

要从可信局域网的另一台电脑访问，在启动参数中指定 Mac mini 的私有 IP。将示例 IP 替换为你的 Mac mini 地址。

```sh
./soya moon start --listen 192.168.1.20:7474
```

在另一台电脑打开 `http://192.168.1.20:7474/`，输入同一个管理密钥。保留节点的 IP 和端口即可，无需自备域名。这个本地入口使用 HTTP，建议只在可信网络内使用。

## 创作并发布 Agent

1. 填写 Agent 名称、用途和系统提示词，保存草稿。
2. 配置模型后输入一条测试消息，点击「试跑」。Moon 在 Mac mini 上调用已配置的模型。
3. 点击「发布」。Agent 会加载到当前 Moon，也可以从本地 Studio 下载打包好的 `.spk`。

### 配置试跑模型

先在启动 Moon 的终端按 Ctrl+C 停止进程，再在存放 `soya` 的目录运行下面的命令。示例使用 OpenAI。如果使用其他兼容服务，先将地址和模型名替换为该服务提供的值，再输入对应的密钥。

保存草稿和打包不需要模型密钥。重启后，草稿和已发布的 Agent 会保留在原数据目录。


```sh
export SOYA_MODEL_BASE_URL='https://api.openai.com/v1'
export SOYA_MODEL_DEFAULT='gpt-4o-mini'
printf '%s ' '输入模型 API 密钥'
IFS= read -rs SOYA_MODEL_API_KEY
printf '\n'
export SOYA_MODEL_API_KEY
./soya moon start
```

## 从外网打开 Studio

1. 打开 [Cloud Studio](https://developer.soyaos.ai/studio)，使用 GitHub 登录。
2. 填写节点名称，获取一次性配对码。
3. 把配对码粘贴到本地 Studio 的「远程访问」区域，点击「连接 Moon」。
4. 在 Cloud Studio 选择在线节点即可编辑草稿、试跑和发布。

Moon 主动发起出站 HTTPS 连接。Mac mini 无需公网 IP、路由器端口转发或用户自备 DNS。Cloud Studio 中的「解除绑定」会撤销远程访问。节点离线时，同一 Mac mini 上的工作数据仍保存在磁盘。

## 本地数据

默认数据目录是 `~/.local/share/soyaos/moon`，可通过 `--data-dir` 指定路径。PocketBase 的数据和 SoyaPack 文件在此目录下保存。备份前停止 Moon，再备份整个目录。这个模式不需要单独安装 PocketBase、Postgres 或 S3。
