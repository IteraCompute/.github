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

**开放权重 AI 推理基础设施 · IteraBot 桌面 AI 主助手 · 开源模型矩阵（`IteraCoder` & `NVFP4 / MXFP4`）· 逐文件安全审计 Agent 生态**

[English](https://github.com/IteraCompute) · **简体中文** · [日本語](https://github.com/IteraCompute/.github/blob/main/profile/README.ja.md) · [한국어](https://github.com/IteraCompute/.github/blob/main/profile/README.ko.md) · [Español](https://github.com/IteraCompute/.github/blob/main/profile/README.es.md) · [Português](https://github.com/IteraCompute/.github/blob/main/profile/README.pt.md)

[![模型与价格](https://img.shields.io/badge/%E6%A8%A1%E5%9E%8B%E4%B8%8E%E4%BB%B7%E6%A0%BC-iteracompute.com-087DFF?style=for-the-badge)](https://iteracompute.com/zh/models/)
[![API 文档](https://img.shields.io/badge/API_%E6%96%87%E6%A1%A3-OpenAI_%E5%85%BC%E5%AE%B9-090D16?style=for-the-badge)](https://iteracompute.com/zh/docs/)
[![创建 API 密钥](https://img.shields.io/badge/%E5%88%9B%E5%BB%BA_API_%E5%AF%86%E9%92%A5-Platform-10B981?style=for-the-badge)](https://platform.iteracompute.com/api-keys)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-30_%E6%AC%BE%E5%BC%80%E6%BA%90%E6%A8%A1%E5%9E%8B-F59E0B?style=for-the-badge&logo=huggingface&logoColor=white)](https://huggingface.co/IteraCompute)
[![Skills 与 MCP 精选库](https://img.shields.io/badge/Skills_%26_MCP-707%2B_%E5%AE%89%E5%85%A8%E5%AE%A1%E8%AE%A1-6366F1?style=for-the-badge)](https://github.com/IteraCompute/agent-skills-mcp/blob/main/README.zh-CN.md)

</div>

---

### 🌐 产品矩阵

| 产品 | 定位 | 快速入口 |
| --- | --- | --- |
| **IteraCompute** | 开放权重 AI 模型统一推理平台，提供兼容 OpenAI 与 Anthropic 的统一 API（**DeepSeek**、**GLM**、**Kimi**、**Qwen**）、Auto 智能路由、预留吞吐与单租户专属 GPU 集群。 | [模型库](https://iteracompute.com/zh/models/) · [定价](https://iteracompute.com/zh/pricing/) · [Auto 路由](https://iteracompute.com/zh/auto/) · [专属集群](https://iteracompute.com/zh/dedicated/) · [API 文档](https://iteracompute.com/zh/docs/) |
| <img src="https://raw.githubusercontent.com/IteraCompute/.github/main/assets/brand/iterabot-app-icon.svg" width="22" align="absmiddle" alt="IteraBot" /> **IteraBot** | **桌面 AI 主助手** — 本地优先的多智能体协作桌面工作区，支持并行子任务、人工审批门禁、本地记忆及原生 MCP / Skill 接入。 | [Microsoft Store](https://apps.microsoft.com/detail/9MT45W3LQC6N) · [GitHub 官方发布与安装包](https://github.com/IteraCompute/IteraBot-Releases) |
| **开放权重模型家族** | 自研自适应思考模型 **`IteraCoder-Adaptive`（`0.8B / 2B / 4B`）** + **`27` 套**全量结构校验与 `SHA256SUMS` 核验的 **`NVFP4` / `OCP MXFP4`** 混合精度量化权重（覆盖 `10+` 主流开源架构）。 | [Hugging Face 主页](https://huggingface.co/IteraCompute) · [IteraCoder 合集](https://huggingface.co/collections/IteraCompute/iteracoder-adaptive-release-family-08b-2b-4b-6b18fca94c0b2c3f98c28deb) · [NVFP4 & MXFP4 合集](https://huggingface.co/collections/IteraCompute/nvfp4-and-mxfp4-open-weight-quantizations-6b17b7402d966c3919ccd775) |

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

### 🧠 开放权重后训练、量化与 Hugging Face 发布矩阵

我们持续开源全链路可复现的后训练方案与 `compressed-tensors` `NVFP4` / `OCP MXFP4` 量化权重，所有发布版本均保护关键层原生 BF16 精度，并提供实测逐层重建 SQNR 与完整 `SHA256SUMS` 校验清单：

| 项目 / 合集 | 方向与实测亮点 | 入口 |
| --- | --- | --- |
| **[`iteracoder-4b-adaptive`](https://github.com/IteraCompute/iteracoder-4b-adaptive)** | 自研 **`IteraCoder-Adaptive`（`0.8B / 2B / 4B`）** 两阶段 `LoRA SFT + ORPO` 自适应思考代码与工具调用家族（`10` 个公开 HF 仓库：数据集 + BF16/NVFP4/MXFP4）。旗舰 `4B` 在 36 题评测 Pass@1 提升 `+11.1 pp`（`41.7% → 52.8%`）、`fast` 思考 Token 减少 `32.6%`，且逐比特保留 100% 视觉与 MTP 投机解码层。 | [GitHub](https://github.com/IteraCompute/iteracoder-4b-adaptive) · [HF 合集](https://huggingface.co/collections/IteraCompute/iteracoder-adaptive-release-family-08b-2b-4b-6b18fca94c0b2c3f98c28deb) · [数据集](https://huggingface.co/datasets/IteraCompute/IteraCoder-Adaptive-Agent-SFT-ORPO) |
| **[`qwen4-35b-a3b-quant`](https://github.com/IteraCompute/qwen4-35b-a3b-quant)** | 多模型流式 **`NVFP4` & `OCP MXFP4`** 量化工具仓、一键 Colab Notebook 与产物校验套件，已支撑 Hugging Face 上 **`27` 套**实测量化权重（涵盖 `Qwen4-35B-A3B`、`MiniCPM5-15B-A2.5B`、`Lumine2`、`cellgemma-e4b`、`Unlimited-SVG`、`PaddleOCR-VL-1.8`、`prelude-base`、`Nanbeige4.3-3B`、`flung-8b`、`Molmo3-8B` 与 `IteraCoder`）。 | [GitHub](https://github.com/IteraCompute/qwen4-35b-a3b-quant) · [HF 合集](https://huggingface.co/collections/IteraCompute/nvfp4-and-mxfp4-open-weight-quantizations-6b17b7402d966c3919ccd775) · [Qwen4 NVFP4](https://huggingface.co/IteraCompute/Qwen4-35B-A3B-NVFP4) |
| **[`Qwen3.8-27B-NVFP4`](https://huggingface.co/IteraCompute/Qwen3.8-27B-NVFP4)** | 面向单卡 RTX 5090 的 vLLM 部署优化说明与 SHA-256 校验权重。 | [Hugging Face](https://huggingface.co/IteraCompute/Qwen3.8-27B-NVFP4) |
| **[`qwen4-27b-nvfp4`](https://github.com/IteraCompute/qwen4-27b-nvfp4)** | 面向潜在 `Qwen4-27B` 稠密版本的社区 ModelOpt NVFP4 预研工作流（已发布的 `Qwen4-35B-A3B` 权重与多模型工具请使用 `qwen4-35b-a3b-quant`）。 | [GitHub](https://github.com/IteraCompute/qwen4-27b-nvfp4) |

需要独立吞吐或定制推理引擎调优？了解 [专属 GPU 算力](https://iteracompute.com/zh/dedicated/) 与 [定制模型部署](https://iteracompute.com/zh/custom/)。

---

### 🧩 开源生态与开发者工具

| 仓库 | 核心能力 | 亮点 |
| --- | --- | --- |
| 🛡️ **[agent-skills-mcp](https://github.com/IteraCompute/agent-skills-mcp/blob/main/README.zh-CN.md)** | **经双重安全审计的 707+ AI Agent Skills 与 MCP 服务精选库**，覆盖 80+ 细分领域（编程、前端、视频、3D、数据库、云运维、安全、金融等），每日更新。 | 静态预检 + 逐文件 AI 审计 · 拦截 `115` 项风险 · 零依赖 CLI · 四语同步 · 支持 Fork 为企业白名单 |
| 🔌 **[agent-connect](https://github.com/IteraCompute/agent-connect)** | 开源 API 与 Agent 连接器，在本机一键将 Claude Code、Codex 等编程工具接入所选模型 API。 | 默认适配 IteraCompute · 兼容任意主流模型提供方 |
| 🖥️ **[IteraBot-Releases](https://github.com/IteraCompute/IteraBot-Releases)** | **IteraBot（桌面 AI 主助手）** 官方桌面安装包与应用内更新分发仓库。 | [Microsoft Store](https://apps.microsoft.com/detail/9MT45W3LQC6N) + 官方签名发布通道 |
| 🚀 **[migration-kit](https://github.com/IteraCompute/migration-kit)** | Python、TypeScript 与 OpenCode 入门示例与迁移模板。 | [文本摘要](https://github.com/IteraCompute/migration-kit/tree/main/examples/summarizer) · [OpenCode 示例](https://github.com/IteraCompute/migration-kit/tree/main/examples/opencode) · [示例验证记录](https://github.com/IteraCompute/migration-kit/blob/main/docs/acceptance.md) |
| 💰 **[pricing](https://github.com/IteraCompute/pricing)** | 在命令行实时查询最新模型 ID 与公开定价元数据。 | 轻量 Python CLI |

---

### 🤝 上游开源社区贡献

我们持续向主流 AI 开发框架提交提供方集成与文档改进：

[![Vercel AI SDK](https://img.shields.io/badge/Vercel_AI_SDK-PR_%2323439-090D16?style=flat-square&logo=vercel)](https://github.com/vercel/ai/pull/23439)
[![LiteLLM](https://img.shields.io/badge/LiteLLM-PR_%2346837-087DFF?style=flat-square)](https://github.com/BerriAI/litellm/pull/46837)
[![Hugging Face JS](https://img.shields.io/badge/Hugging_Face_JS-PR_%232440-F59E0B?style=flat-square&logo=huggingface&logoColor=white)](https://github.com/huggingface/huggingface.js/pull/2440)
