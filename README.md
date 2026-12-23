# cn-deploy

中文可跟做部署指南合集（配套开源仓索引）。

上游热门工具缺完整中文部署资料时，这里提供：**实测步骤 + 脚本 + 国内网络说明**。先跑 [cn-deploy-doctor](https://github.com/fisheeplife-beep/cn-deploy-doctor) 体检，再用 [trending-gap-radar](https://github.com/fisheeplife-beep/trending-gap-radar) 找选题；本地推理选型可用 [local-engine-picker](https://github.com/fisheeplife-beep/local-engine-picker)。

## 工具

| 仓库 | 用途 |
|------|------|
| [cn-deploy-doctor](https://github.com/fisheeplife-beep/cn-deploy-doctor) | 国内环境部署体检 |
| [trending-gap-radar](https://github.com/fisheeplife-beep/trending-gap-radar) | 中文部署缺口选题雷达 |
| [local-engine-picker](https://github.com/fisheeplife-beep/local-engine-picker) | 按系统/显卡推荐本地推理引擎（钉版 + 过时命令） |

## 部署配套

| 上游 | 配套仓 | 状态 |
|------|--------|------|
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | [cn-deploy-paperclip](https://github.com/fisheeplife-beep/cn-deploy-paperclip) | CLI 已实测 |
| [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) | [cn-deploy-agent-browser](https://github.com/fisheeplife-beep/cn-deploy-agent-browser) | CLI + Chrome doctor 已实测 |
| [milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot) | [cn-deploy-openmausbot](https://github.com/fisheeplife-beep/cn-deploy-openmausbot) | CLI serve 已实测 |
| [lightpanda-io/browser](https://github.com/lightpanda-io/browser) | [cn-deploy-lightpanda](https://github.com/fisheeplife-beep/cn-deploy-lightpanda) | 二进制 1.0.0 + CDP + Puppeteer 已实测 |
| [JetBrains/thinkrail](https://github.com/JetBrains/thinkrail) | [cn-deploy-thinkrail](https://github.com/fisheeplife-beep/cn-deploy-thinkrail) | CLI stable 0.3.0 安装+host UI 已实测 |
| [melgarafael/DeskcommCRM](https://github.com/melgarafael/DeskcommCRM) | [cn-deploy-deskcommcrm](https://github.com/fisheeplife-beep/cn-deploy-deskcommcrm) | GHCR 探针已验证；VPS install 待有 Docker 的机器实测 |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | [cn-deploy-firecrawl](https://github.com/fisheeplife-beep/cn-deploy-firecrawl) | GHCR pull + Compose 起栈 + readiness 已实测；**/v2/scrape 沙箱桥接未跑通** |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | [cn-deploy-openclaw](https://github.com/fisheeplife-beep/cn-deploy-openclaw) | GHCR pull + 非交互 onboard + Compose 起 Gateway + healthz/Control UI 已实测；**真实模型对话/IM 未验证** |
| [n8n-io/n8n](https://github.com/n8n-io/n8n) | [cn-deploy-n8n](https://github.com/fisheeplife-beep/cn-deploy-n8n) | 钉版本 2.46.4 pull + **SQLite Compose `/healthz`/编辑器已实测**；Postgres+runners 起栈，**桥接 TCP 未跑通**；反代/Webhook/升级清单已文档化 |
| [dsx-ai-factory/nvke](https://github.com/dsx-ai-factory/nvke) | [cn-deploy-nvke](https://github.com/fisheeplife-beep/cn-deploy-nvke) | 钉 v0.23.1：浅克隆 + CAPNICo download + **nvkectl 已实测**；kind/Tilt/mock-NICo 全栈与裸金属 NICo **未验证**（作者机无 Docker，内存头寸不足 12GiB 空闲） |
| [ruvnet/RuView](https://github.com/ruvnet/RuView) | [cn-deploy-ruview](https://github.com/fisheeplife-beep/cn-deploy-ruview) | 钉 v3628 / 镜像 sha-a175477：网络探针 + 浅克隆已实测；**Docker 模拟 / ESP32 CSI / HA MQTT 未验证**（作者机无 Docker、无板子） |
| [openai/codex-security](https://github.com/openai/codex-security) | [cn-deploy-codex-security](https://github.com/fisheeplife-beep/cn-deploy-codex-security) | 钉 npm-v0.9.1 / npm 0.9.1 / GHCR digest sha256:94796146：网络探针 + GHCR 索引 + 浅克隆 + **本地 CLI --version/info 已实测**；**Docker Compose runner 全栈与真实扫描未验证**（作者机无 Docker、无 OpenAI 凭证） |
| [CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot) | [cn-deploy-openbot](https://github.com/fisheeplife-beep/cn-deploy-openbot) | 钉 v1.0.3 / GHCR digest sha256:401e79e56c：网络探针 + GHCR 索引（一体镜像仅 linux/amd64）+ 浅克隆已实测；**Docker 单容器全栈与真实对话未验证**（作者机无 Docker、无 Intelligence / 模型凭证） |
| [getarcaneapp/arcane](https://github.com/getarcaneapp/arcane) | [cn-deploy-arcane](https://github.com/fisheeplife-beep/cn-deploy-arcane) | 钉 v3.0.1 / Manager digest sha256:80a2f71c60bc（GHCR=Docker Hub=Quay）：网络探针 + 多注册表索引（含旧别名 `:latest` 冻在 v2.17.3）+ 浅克隆已实测；**Compose 起栈、v2→v3 真实迁移、远程 Agent、反代 WebSocket 未验证**（作者机无 Docker） |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | [cn-deploy-opensre](https://github.com/fisheeplife-beep/cn-deploy-opensre) | 钉 v0.1.2026.11.21：网络探针 + Release 资产校验 + GHCR `:latest` 冻在 0.1.2026.7.28 + 浅克隆 + **CLI --version / account status 已实测**；**Compose 起栈与 `/health`、真实模型对话未验证**（作者机无 Docker；官方 web 默认听 0.0.0.0，脚本拒绝在宿主机启动） |
| [garrytan/gbrain](https://github.com/garrytan/gbrain) | [cn-deploy-gbrain](https://github.com/fisheeplife-beep/cn-deploy-gbrain) | 钉 v0.60.789.0（当日 `stable` 指向同一 commit）：网络探针 + Release 资产校验 + 无官方镜像 + 浅克隆 + **CLI --version / 无密钥 PGLite init / doctor / 关键词检索 / 回环 `/health` 已实测**；**OpenClaw 全链路、嵌入与托管 gbrain.io 未验证**（作者机无 Docker） |
| [jesdga95/basalt](https://github.com/jesdga95/basalt) | [cn-deploy-basalt](https://github.com/fisheeplife-beep/cn-deploy-basalt) | 钉 v0.7.1：网络探针 + 三平台 Release 资产校验 + 无官方镜像 + 浅克隆 + **linux-x64 解压 / basalt-probe --help / 默认 127.0.0.1 已实测**；**Windows 本机解压、CUDA/`basalt --version`、RTX 5060 Ti GPU 冒烟与真实对话未验证**（作者机无 Docker、无 NVIDIA/CUDA 13） |
| [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) | [cn-deploy-magnitude](https://github.com/fisheeplife-beep/cn-deploy-magnitude) | 钉 @magnitudedev/cli@0.3.20：网络探针 + Release 资产校验 + Docker digest（HTTP）+ 浅克隆 + **Linux CLI-only `--version` / `serve` 回环 `/` 与 `/inference/v1/models` 已实测**；**Windows 安装包执行、Docker pull/Compose、RTX 5060 Ti GPU 冒烟与真实对话未验证**（作者机无 Docker、无 NVIDIA） |
| [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | [cn-deploy-noca](https://github.com/fisheeplife-beep/cn-deploy-noca) | 钉 v0.0.1：网络探针 + Release 资产校验 + ghcr 镜像 digest（HTTP）+ 浅克隆 + 源码构建 + **钉版 install.sh / CLI 命令 / 路由器 127.0.0.1:8090 起停已实测**；**OpenShell 网关、Docker 沙箱、Multipass、SSH 目标、WSL2、模型任务未验证**（作者机无 Docker）；上游 Issue #68 报告 Linux/WSL2 操作端 sandbox link 在 v0.0.1 失败 |

## AI短剧

音频驱动口型 / 长对白说话镜头 / 多人对话 / 成片后期修口型等短剧相关配套：

| 上游 | 配套仓 | 状态 |
|------|--------|------|
| [MeiGen-AI/MultiTalk](https://github.com/MeiGen-AI/MultiTalk) | [cn-deploy-multitalk](https://github.com/fisheeplife-beep/cn-deploy-multitalk) | 预检+浅克隆 layout 已实测；**GPU 推理 Not verified**（作者机无 NVIDIA） |
| [MeiGen-AI/InfiniteTalk](https://github.com/MeiGen-AI/InfiniteTalk) | [cn-deploy-infinitetalk](https://github.com/fisheeplife-beep/cn-deploy-infinitetalk) | 预检+浅克隆 layout 已实测；**GPU 推理 Not verified**（作者机无 NVIDIA） |
| [bytedance/LatentSync](https://github.com/bytedance/LatentSync) | [cn-deploy-latentsync](https://github.com/fisheeplife-beep/cn-deploy-latentsync) | 预检+浅克隆 layout 已实测；**GPU 推理 Not verified**（作者机无 NVIDIA） |

## 原则

1. 先实测再写步骤  
2. 标明上游，不整页搬运 README  
3. 国内镜像 / 代理 / 弱网单独成章  
4. 未验证项明确写出  

## License

各子仓以各自 LICENSE 为准；本索引 MIT。
