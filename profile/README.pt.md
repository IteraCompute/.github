<div align="center">

<p align="center">
  <a href="https://iteracompute.com/pt/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/IteraCompute/.github/main/assets/brand/iteracompute-wordmark-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/IteraCompute/.github/main/assets/brand/iteracompute-wordmark-light.svg">
      <img alt="IteraCompute" src="https://raw.githubusercontent.com/IteraCompute/.github/main/assets/brand/iteracompute-wordmark-light.svg" width="280">
    </picture>
  </a>
</p>

**Infraestrutura de inferência open-weight · IteraBot Assistente IA Desktop · Modelos Abertos (`IteraCoder` & `NVFP4 / MXFP4`) · Ecossistema Auditado**

[English](https://github.com/IteraCompute) · [简体中文](https://github.com/IteraCompute/.github/blob/main/profile/README.zh-CN.md) · [日本語](https://github.com/IteraCompute/.github/blob/main/profile/README.ja.md) · [한국어](https://github.com/IteraCompute/.github/blob/main/profile/README.ko.md) · [Español](https://github.com/IteraCompute/.github/blob/main/profile/README.es.md) · **Português**

[![Modelos e Preços](https://img.shields.io/badge/Modelos_e_Pre%C3%A7os-iteracompute.com-087DFF?style=for-the-badge)](https://iteracompute.com/pt/models/)
[![Documentação API](https://img.shields.io/badge/Docs_API-Compat%C3%ADvel_OpenAI-090D16?style=for-the-badge)](https://iteracompute.com/pt/docs.html)
[![Criar chave API](https://img.shields.io/badge/Criar_Chave_API-Platform-10B981?style=for-the-badge)](https://platform.iteracompute.com/api-keys)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-30_Open_Models-F59E0B?style=for-the-badge&logo=huggingface&logoColor=white)](https://huggingface.co/IteraCompute)
[![Agent Skills & MCP Hub](https://img.shields.io/badge/Skills_%26_MCP-707%2B_Auditados-6366F1?style=for-the-badge)](https://github.com/IteraCompute/agent-skills-mcp)

</div>

---

### 🌐 Família de produtos

| Produto | Função | Acessos |
| --- | --- | --- |
| **IteraCompute** | API unificada compatível com OpenAI para modelos de pesos abertos (**DeepSeek**, **GLM**, **Kimi**, **Qwen**), roteamento Auto e clusters GPU dedicados. | [Modelos](https://iteracompute.com/pt/models/) · [Preços](https://iteracompute.com/pt/pricing/) · [Auto](https://iteracompute.com/pt/auto/) · [Docs API](https://iteracompute.com/pt/docs.html) |
| <img src="https://raw.githubusercontent.com/IteraCompute/.github/main/assets/brand/iterabot-app-icon.svg" width="22" align="absmiddle" alt="IteraBot" /> **IteraBot** | **Assistente IA Desktop** — workspace multiagente local-first com workers paralelos, aprovação humana e suporte nativo a MCP e Skills. | [Microsoft Store](https://apps.microsoft.com/detail/9MT45W3LQC6N) · [Releases no GitHub](https://github.com/IteraCompute/IteraBot-Releases) |
| **Modelos Open-Weight** | Família própria de raciocínio adaptativo **`IteraCoder-Adaptive` (`0.8B / 2B / 4B`)** + **`27`** checkpoints **`NVFP4` & `OCP MXFP4`** verificados no Hugging Face. | [Hugging Face Org](https://huggingface.co/IteraCompute) · [Coleção IteraCoder](https://huggingface.co/collections/IteraCompute/iteracoder-adaptive-release-family-08b-2b-4b-6b18fca94c0b2c3f98c28deb) · [Coleção NVFP4 & MXFP4](https://huggingface.co/collections/IteraCompute/nvfp4-and-mxfp4-open-weight-quantizations-6b17b7402d966c3919ccd775) |

---

### ⚡ Início rápido

```bash
# API compatível com OpenAI (https://api.iteracompute.com/v1)
curl https://api.iteracompute.com/v1/chat/completions \
  -H "Authorization: Bearer $ITERACOMPUTE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"deepseek/deepseek-v4.1-flash","messages":[{"role":"user","content":"Olá da IteraCompute"}]}'

# Instale uma Skill auditada em uma linha (707+ auditados · 115 ameaças bloqueadas)
npx skills add IteraCompute/agent-skills-mcp --skill planning-with-files
```

---

### 🧠 Quantização, pós-treinamento e modelos no Hugging Face

- **[`iteracoder-4b-adaptive`](https://github.com/IteraCompute/iteracoder-4b-adaptive)** — Família **`IteraCoder-Adaptive` (`0.8B / 2B / 4B`)** com `LoRA SFT + ORPO`, preservação bit-a-bit de Vision/MTP e `10` repositórios públicos no Hugging Face ([Coleção](https://huggingface.co/collections/IteraCompute/iteracoder-adaptive-release-family-08b-2b-4b-6b18fca94c0b2c3f98c28deb)).
- **[`qwen4-35b-a3b-quant`](https://github.com/IteraCompute/qwen4-35b-a3b-quant)** — Kit multimodelo de quantização streaming **`NVFP4` & `OCP MXFP4`**, notebooks Colab e validador `SHA256SUMS` com **`27`** checkpoints públicos (`Qwen4-35B-A3B`, `MiniCPM5-15B-A2.5B`, `Lumine2`, `cellgemma-e4b`, `Unlimited-SVG`, `PaddleOCR-VL-1.8`, `prelude-base`, `Nanbeige4.3-3B`, `flung-8b`, `Molmo3-8B` e `IteraCoder` · [Coleção](https://huggingface.co/collections/IteraCompute/nvfp4-and-mxfp4-open-weight-quantizations-6b17b7402d966c3919ccd775)).
- **[`Qwen3.8-27B-NVFP4`](https://huggingface.co/IteraCompute/Qwen3.8-27B-NVFP4)** — Guia de implantação vLLM para RTX 5090 e checkpoint verificado no Hugging Face.
- **[`qwen4-27b-nvfp4`](https://github.com/IteraCompute/qwen4-27b-nvfp4)** — Fluxo comunitário de preparação NVFP4 para um futuro `Qwen4-27B` (para o `Qwen4-35B-A3B` já lançado, use `qwen4-35b-a3b-quant`).

---

### 🧩 Ecossistema Open-Source

| Repositório | O que faz | Destaques |
| --- | --- | --- |
| 🛡️ **[agent-skills-mcp](https://github.com/IteraCompute/agent-skills-mcp)** | **Diretório auditado de 707+ AI Agent Skills e servidores MCP** em 80+ domínios, atualizado diariamente. | Varredura estática + auditoria IA · `115` ameaças bloqueadas · CLI SHA-256 · 4 idiomas |
| 🔌 **[agent-connect](https://github.com/IteraCompute/agent-connect)** | Conector open-source para ligar Claude Code e Codex a qualquer API compatível. | IteraCompute por padrão · interoperável |
| 🖥️ **[IteraBot-Releases](https://github.com/IteraCompute/IteraBot-Releases)** | Instaladores oficiais de desktop e atualizações no aplicativo do **IteraBot**. | [Microsoft Store](https://apps.microsoft.com/detail/9MT45W3LQC6N) + canal oficial |
| 🚀 **[migration-kit](https://github.com/IteraCompute/migration-kit)** | Modelos iniciais em Python, TypeScript e OpenCode. | [Resumo](https://github.com/IteraCompute/migration-kit/tree/main/examples/summarizer) · [OpenCode](https://github.com/IteraCompute/migration-kit/tree/main/examples/opencode) |
| 💰 **[pricing](https://github.com/IteraCompute/pricing)** | Consulte IDs de modelos e preços diretamente no terminal. | CLI leve em Python |

---

### 🤝 Contribuições upstream

[![Vercel AI SDK](https://img.shields.io/badge/Vercel_AI_SDK-PR_%2323439-090D16?style=flat-square&logo=vercel)](https://github.com/vercel/ai/pull/23439)
[![LiteLLM](https://img.shields.io/badge/LiteLLM-PR_%2346837-087DFF?style=flat-square)](https://github.com/BerriAI/litellm/pull/46837)
[![Hugging Face JS](https://img.shields.io/badge/Hugging_Face_JS-PR_%232440-F59E0B?style=flat-square&logo=huggingface&logoColor=white)](https://github.com/huggingface/huggingface.js/pull/2440)
