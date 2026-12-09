<div align="center">

<p align="center">
  <a href="https://iteracompute.com/zh/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/IteraCompute/.github/main/assets/brand/iteracompute-wordmark-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/IteraCompute/.github/main/assets/brand/iteracompute-wordmark-light.svg">
      <img alt="IteraCompute" src="https://raw.githubusercontent.com/IteraCompute/.github/main/assets/brand/iteracompute-wordmark-light.svg" width="280">
    </picture>
  </a>
</p>

**开放权重 AI 推理基础设施 · IteraBot 桌面 AI 主助手 · 逐文件安全审计 Agent 生态**

[English](https://github.com/IteraCompute) · **简体中文** · [日本語](https://github.com/IteraCompute/.github/blob/main/profile/README.ja.md) · [한국어](https://github.com/IteraCompute/.github/blob/main/profile/README.ko.md) · [Español](https://github.com/IteraCompute/.github/blob/main/profile/README.es.md) · [Português](https://github.com/IteraCompute/.github/blob/main/profile/README.pt.md)

[![模型与价格](https://img.shields.io/badge/%E6%A8%A1%E5%9E%8B%E4%B8%8E%E4%BB%B7%E6%A0%BC-iteracompute.com-087DFF?style=for-the-badge)](https://iteracompute.com/zh/models/)
[![API 文档](https://img.shields.io/badge/API_%E6%96%87%E6%A1%A3-OpenAI_%E5%85%BC%E5%AE%B9-090D16?style=for-the-badge)](https://iteracompute.com/zh/docs/)
[![创建 API 密钥](https://img.shields.io/badge/%E5%88%9B%E5%BB%BA_API_%E5%AF%86%E9%92%A5-Platform-10B981?style=for-the-badge)](https://platform.iteracompute.com/api-keys)
[![Skills 与 MCP 精选库](https://img.shields.io/badge/Skills_%26_MCP-707%2B_%E5%AE%89%E5%85%A8%E5%AE%A1%E8%AE%A1-6366F1?style=for-the-badge)](https://github.com/IteraCompute/agent-skills-mcp/blob/main/README.zh-CN.md)

</div>

---

### 🌐 产品矩阵

| 产品 | 定位 | 快速入口 |
| --- | --- | --- |
| **IteraCompute** | 开放权重 AI 模型统一推理平台，提供兼容 OpenAI 的统一 API（**DeepSeek**、**GLM**、**Kimi**、**Qwen**）、Auto 智能路由、预留吞吐与单租户专属 GPU 集群。 | [模型库](https://iteracompute.com/zh/models/) · [定价](https://iteracompute.com/zh/pricing/) · [Auto 路由](https://iteracompute.com/zh/auto/) · [专属集群](https://iteracompute.com/zh/dedicated/) · [API 文档](https://iteracompute.com/zh/docs/) |
| <img src="https://raw.githubusercontent.com/IteraCompute/.github/main/assets/brand/iterabot-app-icon.svg" width="22" align="absmiddle" alt="IteraBot" /> **IteraBot** | **桌面 AI 主助手** — 本地优先的多智能体协作桌面工作区，支持并行子任务、人工审批门禁、本地记忆及原生 MCP / Skill 接入。 | [官方桌面端发布与下载](https://github.com/IteraCompute/IteraBot-Releases) |

---

### ⚡ 10 秒快速上手（统一 API & 安全 Agent 精选库）

**1. 兼容 OpenAI 的统一推理 API（`https://api.iteracompute.com/v1`）：**

```bash
curl https://api.iteracompute.com/v1/chat/completions \
  -H "Authorization: Bearer $ITERACOMPUTE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"deepseek/deepseek-v4.1-flash","messages":[{"role":"user","content":"你好，IteraCompute"}]}'
```

**2. 一行安装已审计 AI Agent Skill（`707+` 已审计 · 真实拦截 `115` 项高危暗坑）：**

```bash
# 无需克隆整仓，直接安装带 SHA-256 校验的 Skill
npx skills add IteraCompute/agent-skills-mcp --skill planning-with-files
```

[比较模型与价格](https://iteracompute.com/zh/models/) · [创建 API 密钥](https://platform.iteracompute.com/api-keys) · [阅读 API 文档](https://iteracompute.com/zh/docs/) · [工具集成](https://iteracompute.com/integrations/) · [高危拦截排雷榜](https://github.com/IteraCompute/agent-skills-mcp/blob/main/SECURITY_FINDINGS.md)

---

### 🧩 开源生态与开发者工具

| 仓库 | 核心能力 | 亮点 |
| --- | --- | --- |
| 🛡️ **[agent-skills-mcp](https://github.com/IteraCompute/agent-skills-mcp/blob/main/README.zh-CN.md)** | **经双重安全审计的 707+ AI Agent Skills 与 MCP 服务精选库**，覆盖 80+ 细分领域（编程、前端、视频、3D、数据库、云运维、安全、金融等），每日更新。 | 静态预检 + 逐文件 AI 审计 · 拦截 `115` 项风险 · 零依赖 CLI · 四语同步 · 支持 Fork 为企业白名单 |
| 🔌 **[agent-connect](https://github.com/IteraCompute/agent-connect)** | 开源 API 与 Agent 连接器，在本机一键将 Claude Code、Codex 等编程工具接入所选模型 API。 | 默认适配 IteraCompute · 兼容任意主流模型提供方 |
| 🖥️ **[IteraBot-Releases](https://github.com/IteraCompute/IteraBot-Releases)** | **IteraBot（桌面 AI 主助手）** 官方桌面安装包与应用内更新分发仓库。 | 官方签名发布通道 |
| 🚀 **[migration-kit](https://github.com/IteraCompute/migration-kit)** | Python、TypeScript 与 OpenCode 入门示例与迁移模板。 | [文本摘要](https://github.com/IteraCompute/migration-kit/tree/main/examples/summarizer) · [OpenCode 示例](https://github.com/IteraCompute/migration-kit/tree/main/examples/opencode) · [示例验证记录](https://github.com/IteraCompute/migration-kit/blob/main/docs/acceptance.md) |
| 💰 **[pricing](https://github.com/IteraCompute/pricing)** | 在命令行实时查询最新模型 ID 与公开定价元数据。 | 轻量 Python CLI |

---

### 🧠 开放权重模型量化、后训练与专属推理部署

| 项目 | 方向 |
| --- | --- |
| **[qwen4-35b-a3b-quant](https://github.com/IteraCompute/qwen4-35b-a3b-quant)** | 面向 `Qwen/Qwen4-35B-A3B` 的可复现 **NVFP4 & MXFP4** 量化工具包、Google Colab H100 Notebook 与产物验证套件。 |
| **[iteracoder-4b-adaptive](https://github.com/IteraCompute/iteracoder-4b-adaptive)** | 面向 `Qwen3.5-4B` 的自适应思考 SWE/编码/工具调用后训练（`LoRA SFT + ORPO`）、外科式 VLM/MTP 权重合并、36 项任务评测与 NVFP4/MXFP4 量化管线。 |
| **[Qwen3.8-27B NVFP4 · Deployment Edition](https://huggingface.co/IteraCompute/Qwen3.8-27B-NVFP4)** | 维护完整部署指南，并按上游开源协议在 Hugging Face 分发原始模型权重。 |
| **[qwen4-27b-nvfp4](https://github.com/IteraCompute/qwen4-27b-nvfp4)** | 面向 `Qwen4-27B` 的社区 NVFP4 量化流程与工具脚本。 |

需要独立吞吐或定制推理引擎调优？了解 [专属 GPU 算力](https://iteracompute.com/zh/dedicated/) 与 [定制模型部署](https://iteracompute.com/zh/custom/)。

---

### 🤝 上游开源社区贡献

我们持续向主流 AI 开发框架提交提供方集成与文档改进：

[![Vercel AI SDK](https://img.shields.io/badge/Vercel_AI_SDK-PR_%2323439-090D16?style=flat-square&logo=vercel)](https://github.com/vercel/ai/pull/23439)
[![LiteLLM](https://img.shields.io/badge/LiteLLM-PR_%2346837-087DFF?style=flat-square)](https://github.com/BerriAI/litellm/pull/46837)
[![Hugging Face JS](https://img.shields.io/badge/Hugging_Face_JS-PR_%232440-F59E0B?style=flat-square&logo=huggingface&logoColor=white)](https://github.com/huggingface/huggingface.js/pull/2440)
