<div align="center">

<p align="center">
  <a href="https://iteracompute.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/IteraCompute/.github/main/assets/brand/iteracompute-wordmark-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/IteraCompute/.github/main/assets/brand/iteracompute-wordmark-light.svg">
      <img alt="IteraCompute" src="https://raw.githubusercontent.com/IteraCompute/.github/main/assets/brand/iteracompute-wordmark-light.svg" width="280">
    </picture>
  </a>
</p>

**Open-Weight AI Inference Infrastructure · IteraBot Desktop AI Assistant · Open-Weight Models (`IteraCoder` & `NVFP4 / MXFP4`) · Security-Audited Agent Ecosystem**

**English** · [简体中文](https://github.com/IteraCompute/.github/blob/main/profile/README.zh-CN.md) · [日本語](https://github.com/IteraCompute/.github/blob/main/profile/README.ja.md) · [한국어](https://github.com/IteraCompute/.github/blob/main/profile/README.ko.md) · [Español](https://github.com/IteraCompute/.github/blob/main/profile/README.es.md) · [Português](https://github.com/IteraCompute/.github/blob/main/profile/README.pt.md)

[![Models & Pricing](https://img.shields.io/badge/Models_%26_Pricing-iteracompute.com-087DFF?style=for-the-badge)](https://iteracompute.com/models/)
[![API Docs](https://img.shields.io/badge/API_Docs-OpenAI_Compatible-090D16?style=for-the-badge)](https://iteracompute.com/docs.html)
[![Get API Key](https://img.shields.io/badge/Get_API_Key-Platform-10B981?style=for-the-badge)](https://platform.iteracompute.com/api-keys)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-30_Open_Models-F59E0B?style=for-the-badge&logo=huggingface&logoColor=white)](https://huggingface.co/IteraCompute)
[![Agent Skills & MCP Hub](https://img.shields.io/badge/Skills_%26_MCP_Hub-707%2B_Audited-6366F1?style=for-the-badge)](https://github.com/IteraCompute/agent-skills-mcp)

</div>

---

### 🌐 Product Family

| Product | Role | Entry Points |
| --- | --- | --- |
| **IteraCompute** | Unified OpenAI & Anthropic-compatible inference API for open-weight models (**DeepSeek**, **GLM**, **Kimi**, **Qwen**) with Auto routing, Reserved throughput, and Dedicated single-tenant GPU clusters. | [Models](https://iteracompute.com/models/) · [Pricing](https://iteracompute.com/pricing/) · [Auto](https://iteracompute.com/auto/) · [Dedicated](https://iteracompute.com/dedicated/) · [API Docs](https://iteracompute.com/docs.html) |
| <img src="https://raw.githubusercontent.com/IteraCompute/.github/main/assets/brand/iterabot-app-icon.svg" width="22" align="absmiddle" alt="IteraBot" /> **IteraBot** | **Desktop AI Assistant** — local-first multi-agent workspace with parallel workers, human-in-the-loop approvals, and native MCP & Skill support. | [Microsoft Store](https://apps.microsoft.com/detail/9MT45W3LQC6N) · [GitHub Releases & Installers](https://github.com/IteraCompute/IteraBot-Releases) |
| **Open-Weight Models** | First-party adaptive-thinking **`IteraCoder-Adaptive` (`0.8B / 2B / 4B`)** models + **`27`** structurally verified **`NVFP4` & `OCP MXFP4`** checkpoints across `10+` frontier open-weight architectures on Hugging Face. | [Hugging Face Org](https://huggingface.co/IteraCompute) · [IteraCoder Family](https://huggingface.co/collections/IteraCompute/iteracoder-adaptive-release-family-08b-2b-4b-6b18fca94c0b2c3f98c28deb) · [NVFP4 & MXFP4 Collection](https://huggingface.co/collections/IteraCompute/nvfp4-and-mxfp4-open-weight-quantizations-6b17b7402d966c3919ccd775) |

---

### ⚡ Quick Start — API & Audited Agent Hub

**1. Call Open-Weight Models via One OpenAI-Compatible API (`https://api.iteracompute.com/v1`):**

```bash
curl https://api.iteracompute.com/v1/chat/completions \
  -H "Authorization: Bearer $ITERACOMPUTE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"deepseek/deepseek-v4.1-flash","messages":[{"role":"user","content":"Hello from IteraCompute"}]}'
```

**2. Install Security-Audited Skills & MCPs (`707+` audited · `115` threats blocked):**

```bash
# Install any audited Skill directly without cloning
npx skills add IteraCompute/agent-skills-mcp --skill planning-with-files
```

[Compare models & pricing](https://iteracompute.com/models/) · [Create an API key](https://platform.iteracompute.com/api-keys) · [Read the API docs](https://iteracompute.com/docs.html) · [Integrations](https://iteracompute.com/integrations/) · [Blocked Threats Report](https://github.com/IteraCompute/agent-skills-mcp/blob/main/SECURITY_FINDINGS.md)

---

### 🧠 Open-Weight Post-Training, Quantization & Hugging Face Releases

We publish fully reproducible post-training pipelines and `compressed-tensors` `NVFP4` / `OCP MXFP4` checkpoints with measured per-layer SQNR, protected native BF16 sensitive modules, and full `SHA256SUMS` manifests:

| Project / Collection | Focus & Verified Highlights | Links |
| --- | --- | --- |
| **[`iteracoder-4b-adaptive`](https://github.com/IteraCompute/iteracoder-4b-adaptive)** | First-party **`IteraCoder-Adaptive` (`0.8B / 2B / 4B`)** two-stage `LoRA SFT + ORPO` SWE/coding/tool-use family (`10` HF repos: dataset + BF16/NVFP4/MXFP4). Flagship `4B` lifts 36-task Pass@1 `+11.1 pp` (`41.7% → 52.8%`) and cuts `fast` `<think>` `-32.6%` while preserving 100% of Vision & MTP tensors bit-exact. | [GitHub](https://github.com/IteraCompute/iteracoder-4b-adaptive) · [HF Collection](https://huggingface.co/collections/IteraCompute/iteracoder-adaptive-release-family-08b-2b-4b-6b18fca94c0b2c3f98c28deb) · [Dataset](https://huggingface.co/datasets/IteraCompute/IteraCoder-Adaptive-Agent-SFT-ORPO) |
| **[`qwen4-35b-a3b-quant`](https://github.com/IteraCompute/qwen4-35b-a3b-quant)** | Multi-model streaming **`NVFP4` & `OCP MXFP4`** quantization toolkit, 1-click Colab notebooks & artifact validator powering **`27`** verified checkpoints across `Qwen4-35B-A3B`, `MiniCPM5-15B-A2.5B`, `Lumine2`, `cellgemma-e4b`, `Unlimited-SVG`, `PaddleOCR-VL-1.8`, `prelude-base`, `Nanbeige4.3-3B`, `flung-8b`, `Molmo3-8B`, and `IteraCoder`. | [GitHub](https://github.com/IteraCompute/qwen4-35b-a3b-quant) · [HF Collection](https://huggingface.co/collections/IteraCompute/nvfp4-and-mxfp4-open-weight-quantizations-6b17b7402d966c3919ccd775) · [Qwen4 NVFP4](https://huggingface.co/IteraCompute/Qwen4-35B-A3B-NVFP4) |
| **[`Qwen3.8-27B-NVFP4`](https://huggingface.co/IteraCompute/Qwen3.8-27B-NVFP4)** | Maintained single-RTX-5090 vLLM deployment edition and SHA-256 verified checkpoint on Hugging Face. | [Hugging Face](https://huggingface.co/IteraCompute/Qwen3.8-27B-NVFP4) |
| **[`qwen4-27b-nvfp4`](https://github.com/IteraCompute/qwen4-27b-nvfp4)** | Community ModelOpt NVFP4 preparation workflow for a prospective `Qwen4-27B` dense release (for shipped `Qwen4-35B-A3B` weights, use `qwen4-35b-a3b-quant`). | [GitHub](https://github.com/IteraCompute/qwen4-27b-nvfp4) |

Need isolated throughput or custom engine tuning? Explore [Dedicated GPU Capacity](https://iteracompute.com/dedicated/) & [Custom Deployment](https://iteracompute.com/custom/).

---

### 🧩 Open-Source Ecosystem & Developer Tools

| Repository | What It Does | Highlights |
| --- | --- | --- |
| 🛡️ **[agent-skills-mcp](https://github.com/IteraCompute/agent-skills-mcp)** | **Security-audited directory of 707+ AI Agent Skills & MCP servers**, curated daily across 80+ fine-grained domains (coding, UI, video, 3D, DB, DevOps, security, finance). | Static + line-by-line AI audit · `115` blocked threats · SHA-256 CLI · 4 languages · Forkable team template |
| 🔌 **[agent-connect](https://github.com/IteraCompute/agent-connect/blob/main/README.en.md)** | Open-source API and agent connector for coding tools such as Claude Code and Codex from your own machine. | IteraCompute by default · interoperable with any provider |
| 🖥️ **[IteraBot-Releases](https://github.com/IteraCompute/IteraBot-Releases)** | Official desktop installers and in-app updates for **IteraBot** (Desktop AI Assistant). | [Microsoft Store](https://apps.microsoft.com/detail/9MT45W3LQC6N) + signed desktop channel |
| 🚀 **[migration-kit](https://github.com/IteraCompute/migration-kit)** | Python, TypeScript, and OpenCode starter templates for the IteraCompute API. | [Summarizer](https://github.com/IteraCompute/migration-kit/tree/main/examples/summarizer) · [OpenCode](https://github.com/IteraCompute/migration-kit/tree/main/examples/opencode) · [Validation](https://github.com/IteraCompute/migration-kit/blob/main/docs/acceptance.md) |
| 💰 **[pricing](https://github.com/IteraCompute/pricing)** | Inspect live model IDs and published pricing metadata right from your terminal. | Lightweight Python CLI |

---

### 🤝 Upstream Open-Source Contributions

We actively contribute provider integrations and documentation upstream to widely used AI SDKs:

[![Vercel AI SDK](https://img.shields.io/badge/Vercel_AI_SDK-PR_%2323439-090D16?style=flat-square&logo=vercel)](https://github.com/vercel/ai/pull/23439)
[![LiteLLM](https://img.shields.io/badge/LiteLLM-PR_%2346837-087DFF?style=flat-square)](https://github.com/BerriAI/litellm/pull/46837)
[![Hugging Face JS](https://img.shields.io/badge/Hugging_Face_JS-PR_%232440-F59E0B?style=flat-square&logo=huggingface&logoColor=white)](https://github.com/huggingface/huggingface.js/pull/2440)
