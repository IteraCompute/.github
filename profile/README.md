<div align="center">

# IteraCompute

**Open-Weight AI Inference Infrastructure & Security-Audited Agent Ecosystem**

**English** · [简体中文](https://github.com/IteraCompute/.github/blob/main/profile/README.zh-CN.md) · [日本語](https://github.com/IteraCompute/.github/blob/main/profile/README.ja.md) · [한국어](https://github.com/IteraCompute/.github/blob/main/profile/README.ko.md) · [Español](https://github.com/IteraCompute/.github/blob/main/profile/README.es.md) · [Português](https://github.com/IteraCompute/.github/blob/main/profile/README.pt.md)

[![Models & Pricing](https://img.shields.io/badge/Models_%26_Pricing-iteracompute.com-2563EB?style=for-the-badge)](https://iteracompute.com/models/)
[![API Docs](https://img.shields.io/badge/API_Docs-OpenAI_Compatible-0F172A?style=for-the-badge)](https://iteracompute.com/docs.html)
[![Get API Key](https://img.shields.io/badge/Get_API_Key-Platform-10B981?style=for-the-badge)](https://platform.iteracompute.com/api-keys)
[![Agent Skills & MCP Hub](https://img.shields.io/badge/Agent_Skills_%26_MCP-650%2B_Audited-7C3AED?style=for-the-badge)](https://github.com/IteraCompute/agent-skills-mcp)

</div>

---

IteraCompute runs inference infrastructure for open-weight AI models. Call **Qwen**, **DeepSeek**, **Kimi**, and other open-weight models through one OpenAI-compatible API — or work with our engineering team on dedicated capacity, model evaluation, inference tuning, and custom deployment.

### ⚡ Quick Start (OpenAI-Compatible API)

Endpoint: `https://api.iteracompute.com/v1`

```bash
curl https://api.iteracompute.com/v1/chat/completions \
  -H "Authorization: Bearer $ITERACOMPUTE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"<MODEL_ID>","messages":[{"role":"user","content":"Hello from IteraCompute"}]}'
```

[Compare models & prices](https://iteracompute.com/models/) · [Create an API key](https://platform.iteracompute.com/api-keys) · [Read the API docs](https://iteracompute.com/docs.html) · [Access & limits](https://iteracompute.com/free/) · [Integrations](https://iteracompute.com/integrations/)

---

### 🧩 Open-Source Ecosystem & Developer Tools

| Repository | What It Does | Highlights |
| --- | --- | --- |
| 🛡️ **[agent-skills-mcp](https://github.com/IteraCompute/agent-skills-mcp)** | **Security-audited directory of 650+ AI Agent Skills & MCP servers**, curated daily across 70+ fine-grained domains (video, design, coding, browser, databases, DevOps, security, finance). | Static + line-by-line AI audit · 4 languages · PRs & Issues welcome |
| 🔌 **[agent-connect](https://github.com/IteraCompute/agent-connect/blob/main/README.en.md)** | Open-source API and agent connector for coding tools such as Claude Code and Codex from your own machine. | IteraCompute by default · interoperable with any provider |
| 🚀 **[migration-kit](https://github.com/IteraCompute/migration-kit)** | Python, TypeScript, and OpenCode starter templates for the IteraCompute API. | [Summarizer](https://github.com/IteraCompute/migration-kit/tree/main/examples/summarizer) · [OpenCode](https://github.com/IteraCompute/migration-kit/tree/main/examples/opencode) · [Validation](https://github.com/IteraCompute/migration-kit/blob/main/docs/acceptance.md) |
| 💰 **[pricing](https://github.com/IteraCompute/pricing)** | Inspect live model IDs and published pricing metadata right from your terminal. | Lightweight Python CLI |
| 🖥️ **[IteraBot-Releases](https://github.com/IteraCompute/IteraBot-Releases)** | Official Windows x64 installers and in-app updates for IteraBot. | Signed desktop distribution channel |

---

### 🧠 Open-Weight Models, Quantization & Dedicated Inference

- **[Qwen3.8-27B NVFP4 · Deployment Edition](https://huggingface.co/IteraCompute/Qwen3.8-27B-NVFP4)** — Maintained deployment guide and original checkpoint distributed under upstream licenses on Hugging Face.
- **[qwen4-27b-nvfp4](https://github.com/IteraCompute/qwen4-27b-nvfp4)** — Community NVFP4 quantization workflow, tooling, and documentation preparing for Qwen4-27B.
- **Dedicated Capacity**: For teams requiring isolated throughput, we benchmark candidate models, tune inference engines, and deploy production configurations matched to your workload.

---

### 🤝 Upstream Open-Source Contributions

We actively contribute provider integrations and documentation upstream to widely used AI SDKs:

[![Vercel AI SDK](https://img.shields.io/badge/Vercel_AI_SDK-PR_%2323439-000000?style=flat-square&logo=vercel)](https://github.com/vercel/ai/pull/23439)
[![LiteLLM](https://img.shields.io/badge/LiteLLM-PR_%2346837-1D4ED8?style=flat-square)](https://github.com/BerriAI/litellm/pull/46837)
[![Hugging Face JS](https://img.shields.io/badge/Hugging_Face_JS-PR_%232440-F59E0B?style=flat-square&logo=huggingface&logoColor=white)](https://github.com/huggingface/huggingface.js/pull/2440)
