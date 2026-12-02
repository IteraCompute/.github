<div align="center">

# IteraCompute

**开放权重 AI 模型推理基础设施与安全审计 Agent 开源生态**

[English](https://github.com/IteraCompute) · **简体中文** · [日本語](https://github.com/IteraCompute/.github/blob/main/profile/README.ja.md) · [한국어](https://github.com/IteraCompute/.github/blob/main/profile/README.ko.md) · [Español](https://github.com/IteraCompute/.github/blob/main/profile/README.es.md) · [Português](https://github.com/IteraCompute/.github/blob/main/profile/README.pt.md)

[![模型与价格](https://img.shields.io/badge/%E6%A8%A1%E5%9E%8B%E4%B8%8E%E4%BB%B7%E6%A0%BC-iteracompute.com-2563EB?style=for-the-badge)](https://iteracompute.com/zh/models/)
[![API 文档](https://img.shields.io/badge/API_%E6%96%87%E6%A1%A3-OpenAI_%E5%85%BC%E5%AE%B9-0F172A?style=for-the-badge)](https://iteracompute.com/zh/docs/)
[![创建 API 密钥](https://img.shields.io/badge/%E5%88%9B%E5%BB%BA_API_%E5%AF%86%E9%92%A5-Platform-10B981?style=for-the-badge)](https://platform.iteracompute.com/api-keys)
[![Skills 与 MCP 精选库](https://img.shields.io/badge/Skills_%26_MCP-650%2B_%E5%AE%89%E5%85%A8%E5%AE%A1%E8%AE%A1-7C3AED?style=for-the-badge)](https://github.com/IteraCompute/agent-skills-mcp/blob/main/README.zh-CN.md)

</div>

---

IteraCompute 为开放权重的 AI 模型提供高性能推理基础设施。开发者可通过一个兼容 OpenAI 的统一 API 调用 **Qwen**、**DeepSeek**、**Kimi** 等主流开源模型；需要专属算力的团队，也可委托我们按业务负载完成模型评估、推理引擎调优与专属部署。

### ⚡ 10 秒快速接入（OpenAI 兼容 API）

API 地址：`https://api.iteracompute.com/v1`

```bash
curl https://api.iteracompute.com/v1/chat/completions \
  -H "Authorization: Bearer $ITERACOMPUTE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"<MODEL_ID>","messages":[{"role":"user","content":"你好，IteraCompute"}]}'
```

[比较模型与价格](https://iteracompute.com/zh/models/) · [创建 API 密钥](https://platform.iteracompute.com/api-keys) · [阅读 API 文档](https://iteracompute.com/zh/docs/) · [使用资格与限额](https://iteracompute.com/zh/free/) · [工具集成](https://iteracompute.com/integrations/)

---

### 🧩 开源生态与开发者工具

| 仓库 | 核心能力 | 亮点 |
| --- | --- | --- |
| 🛡️ **[agent-skills-mcp](https://github.com/IteraCompute/agent-skills-mcp/blob/main/README.zh-CN.md)** | **经安全审计的 650+ 高评分 AI Agent Skills 与 MCP 服务精选库**，覆盖 70+ 细分领域（视频创作、视觉设计、编程调试、浏览器自动化、数据库、云运维、安全审计、金融投研等），每日更新。 | 静态预检 + 逐文件 AI 安全审计 · 四语同步 · 开放拉取/提 Issue/PR |
| 🔌 **[agent-connect](https://github.com/IteraCompute/agent-connect)** | 开源 API 与 Agent 连接器，在本机一键将 Claude Code、Codex 等编程工具接入所选模型 API。 | 默认适配 IteraCompute · 兼容任意主流模型提供方 |
| 🚀 **[migration-kit](https://github.com/IteraCompute/migration-kit)** | Python、TypeScript 与 OpenCode 入门示例与迁移模板。 | [文本摘要](https://github.com/IteraCompute/migration-kit/tree/main/examples/summarizer) · [OpenCode 示例](https://github.com/IteraCompute/migration-kit/tree/main/examples/opencode) · [示例验证记录](https://github.com/IteraCompute/migration-kit/blob/main/docs/acceptance.md) |
| 💰 **[pricing](https://github.com/IteraCompute/pricing)** | 在命令行实时查询最新模型 ID 与公开定价元数据。 | 轻量 Python CLI |
| 🖥️ **[IteraBot-Releases](https://github.com/IteraCompute/IteraBot-Releases)** | IteraBot 官方 Windows x64 安装包与应用内更新分发仓库。 | 官方桌面端发布通道 |

---

### 🧠 开放权重模型、量化工具与专属部署

- **[Qwen3.8-27B NVFP4 · Deployment Edition](https://huggingface.co/IteraCompute/Qwen3.8-27B-NVFP4)** — 维护完整部署指南，并按上游开源协议在 Hugging Face 分发原始模型权重。
- **[qwen4-27b-nvfp4](https://github.com/IteraCompute/qwen4-27b-nvfp4)** — 面向 Qwen4-27B 的社区 NVFP4 量化流程、工具脚本与文档。
- **专属算力部署**：面向对延迟与稳定性有高要求的团队，提供模型选型评测、推理引擎深度调优及私有化/专属集群交付。

---

### 🤝 上游开源社区贡献

我们持续向主流 AI 开发框架提交提供方集成与文档改进：

[![Vercel AI SDK](https://img.shields.io/badge/Vercel_AI_SDK-PR_%2323439-000000?style=flat-square&logo=vercel)](https://github.com/vercel/ai/pull/23439)
[![LiteLLM](https://img.shields.io/badge/LiteLLM-PR_%2346837-1D4ED8?style=flat-square)](https://github.com/BerriAI/litellm/pull/46837)
[![Hugging Face JS](https://img.shields.io/badge/Hugging_Face_JS-PR_%232440-F59E0B?style=flat-square&logo=huggingface&logoColor=white)](https://github.com/huggingface/huggingface.js/pull/2440)
